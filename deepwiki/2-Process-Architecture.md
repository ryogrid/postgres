# プロセスアーキテクチャ

<details>
<summary>関連ソースファイル</summary>

- [`src/backend/main/main.c`](src/backend/main/main.c)
- [`src/backend/postmaster/postmaster.c`](src/backend/postmaster/postmaster.c)
- [`src/backend/tcop/postgres.c`](src/backend/tcop/postgres.c)
- [`src/backend/libpq/pqcomm.c`](src/backend/libpq/pqcomm.c)

</details>

PostgreSQL は「1接続1プロセス」のマルチプロセス構成を取る。単一の `postgres` 実行ファイルが、起動方法に応じてポストマスター、クライアント接続を処理するバックエンド、補助プロセス、シングルユーザバックエンド、ブートストラッププロセスのいずれかとして振る舞い、その振り分けは `src/backend/main/main.c:main` が最初の引数（`--boot`、`--single`、`--forkchild` など）を見て行う。通常起動では `src/backend/postmaster/postmaster.c:PostmasterMain` が共有メモリと待受ソケットを用意し、接続が来るたびに子プロセスを fork する。子プロセスは認証を済ませたのちバックエンドとなり、`src/backend/tcop/postgres.c:PostgresMain` のコマンド処理ループでクライアントからのメッセージを処理する。

制御とデータの入口は2つある。ひとつはポストマスターが受け付ける新規接続（TCP ソケットと Unix ドメインソケット）で、もうひとつは確立済み接続上のフロントエンド/バックエンドプロトコルのメッセージであり、後者は `src/backend/libpq/pqcomm.c` の入出力バッファ経由で読み書きされる。バックエンドが解釈したクエリはクエリ処理層（パーサ、プランナ、エグゼキュータ）へ渡り、結果は同じソケットを通じてクライアントへ返る。ポストマスター自身はクエリ処理を一切行わず、子プロセスの起動・監視・異常時のリセットに専念する。

## コンポーネント

- [2.1 ポストマスターとバックエンド起動](2-Process-Architecture/2.1-Postmaster-Startup.md) — `main.c` のディスパッチ、`PostmasterMain` の初期化と `ServerLoop`、接続ごとの子プロセス起動。
- [2.2 補助プロセス群](2-Process-Architecture/2.2-Auxiliary-Processes.md) — チェックポインタ、バックグラウンドライタ、WAL ライタ、自動バキューム、ロガーなどの常駐プロセス。
- [2.3 コマンド処理ループ](2-Process-Architecture/2.3-Command-Loop.md) — バックエンドの `PostgresMain` がメッセージを受け取り、単純クエリ／拡張クエリプロトコルを実行する主ループ。
- [2.4 フロントエンド/バックエンドプロトコルと認証](2-Process-Architecture/2.4-Protocol-Auth.md) — `pqcomm.c` のメッセージ入出力、スタートアップパケット処理と `pg_hba.conf` に基づく認証。

## サブシステム図

```mermaid
flowchart TD
    CL["クライアント (フロントエンド)"]
    MAIN["main/main.c: main() ディスパッチ"]
    PM["postmaster/postmaster.c: PostmasterMain / ServerLoop"]
    LAUNCH["postmaster/launch_backend.c: postmaster_child_launch"]
    AUX["postmaster/auxprocess.c: 補助プロセス群"]
    BS["tcop/backend_startup.c: BackendMain 認証"]
    PG["tcop/postgres.c: PostgresMain コマンドループ"]
    PQ["libpq/pqcomm.c: メッセージ入出力"]
    QP["クエリ処理 parser / optimizer / executor"]

    MAIN -->|"通常起動"| PM
    CL -->|"接続要求"| PM
    PM -->|"接続ごとに fork"| LAUNCH
    PM -->|"常駐プロセス起動"| AUX
    LAUNCH -->|"クライアント接続"| BS
    BS -->|"認証成功"| PG
    PG <-->|"pq_getmessage / pq_putmessage"| PQ
    PQ <-->|"FE/BE プロトコル"| CL
    PG -->|"解析木とプラン"| QP
    QP -->|"実行結果"| PG
```

## データフロー

接続確立からクエリ応答までの主要な経路は次のとおりである。

1. `src/backend/main/main.c:main` がプロセス種別を判定し、通常起動では `src/backend/postmaster/postmaster.c:PostmasterMain` を呼ぶ。`PostmasterMain` は共有メモリを作成し、待受ソケットを開いて `src/backend/postmaster/postmaster.c:ServerLoop` に入る。
2. `ServerLoop` が `WaitEventSetWait` で接続を受け付けると、`src/backend/postmaster/postmaster.c:BackendStartup` が `AssignPostmasterChildSlot` で子プロセス枠を確保し、`src/backend/postmaster/launch_backend.c:postmaster_child_launch` で子プロセスを起動する（通常は fork、EXEC_BACKEND ビルドでは exec）。
3. 子プロセス側では `src/backend/tcop/backend_startup.c:BackendMain` がスタートアップパケットを `ProcessStartupPacket` で読み、`database_name` や `user_name` を `Port` に格納し、`pg_hba.conf` に基づく認証を行う。認証に失敗した接続はここで終了する。
4. 認証成功後、`src/backend/tcop/postgres.c:PostgresMain` が `InitPostgres` でデータベースへ接続し、コマンド処理ループに入る。ループは `src/backend/tcop/postgres.c:ReadCommand` でメッセージ種別（先頭1バイト）を読み、種類ごとに分岐する。
5. 単純クエリ（`PqMsg_Query`）は `src/backend/tcop/postgres.c:exec_simple_query` が受け、解析・計画・実行までを一括で行う。拡張クエリプロトコルの Parse は `src/backend/tcop/postgres.c:exec_parse_message`、Bind・Describe・Execute はそれぞれ対応する `exec_*_message` 関数が処理する。
6. 入出力はすべて `src/backend/libpq/pqcomm.c` を通る。受信は `pq_recvbuf` がソケットから入力バッファへ読み込み、`pq_getmessage` が長さワード付きメッセージを取り出す。送信は `pq_putmessage` が出力バッファへ積み、適宜フラッシュされる。
7. バックエンドが異常終了すると、ポストマスターの `src/backend/postmaster/postmaster.c:process_pm_child_exit` がそれを検知し、必要に応じて共有メモリをリセットして全バックエンドを再起動する（クラッシュリカバリ）。

```mermaid
sequenceDiagram
    participant CL as "クライアント"
    participant PM as "ポストマスター ServerLoop"
    participant BE as "バックエンド PostgresMain"
    CL->>PM: TCP または Unix ソケットへ接続
    PM->>BE: postmaster_child_launch で子プロセスを起動
    CL->>BE: スタートアップパケット（データベース名、ユーザ名）
    BE->>BE: ProcessStartupPacket と認証（pg_hba.conf）
    BE->>CL: AuthenticationOk と ReadyForQuery
    CL->>BE: Query メッセージ
    BE->>BE: exec_simple_query で解析、計画、実行
    BE->>CL: DataRow 群、CommandComplete、ReadyForQuery
    CL->>BE: Terminate メッセージ
```

## 共有データ型

このサブシステムの語彙となる型は、プロセスの種別を示す `BackendType`、ポストマスターが子プロセスを管理する `PMChild`、接続ごとの状態を保持する `Port` の3つである。

`BackendType` は、すべての子プロセスが「自分が何者か」を知るための列挙型で、各プロセスのグローバル変数 `MyBackendType` に保持される。定義は `src/include/miscadmin.h:BackendType`。

```c
typedef enum BackendType
{
	B_INVALID = 0,

	/* Backends and other backend-like processes */
	B_BACKEND,
	B_DEAD_END_BACKEND,
	B_AUTOVAC_LAUNCHER,
	B_AUTOVAC_WORKER,
	B_BG_WORKER,
	B_WAL_SENDER,
	B_SLOTSYNC_WORKER,

	B_STANDALONE_BACKEND,
```

（中略。続いて補助プロセス用の `B_ARCHIVER`、`B_BG_WRITER`、`B_CHECKPOINTER`、`B_IO_WORKER`、`B_STARTUP`、`B_WAL_RECEIVER`、`B_WAL_SUMMARIZER`、`B_WAL_WRITER`、チェックサム用ワーカー、`B_LOGGER` が並ぶ）

通常のバックエンド系（`B_BACKEND` など）と補助プロセス系（`B_CHECKPOINTER` など）の区別が重要で、後者は PGPROC エントリを持つが特定のデータベースに接続せず、トランザクションを実行できない。補助プロセスは IO ワーカーを除き各種1つだけが同時に動く。

`PMChild` はポストマスターが全子プロセス分を保持する管理エントリで、定義は `src/include/postmaster/postmaster.h:PMChild`。

```c
typedef struct
{
	pid_t		pid;			/* process id of backend */
	int			child_slot;		/* PMChildSlot for this backend, if any */
	BackendType bkend_type;		/* child process flavor, see above */
	struct RegisteredBgWorker *rw;	/* bgworker info, if this is a bgworker */
	bool		bgworker_notify;	/* gets bgworker start/stop notifications */
	dlist_node	elem;			/* list link in ActiveChildList */
} PMChild;
```

`pid` と `bkend_type` で「どのプロセスが何をしているか」を識別し、`child_slot` は共有メモリ上の PMChildFlags 配列へのインデックスとして使われる。接続を拒否するためだけに起動される「デッドエンド」子プロセスにも PMChild エントリが割り当てられるが、`child_slot` は 0（無効）である。`elem` により全エントリが `ActiveChildList` に連結され、ポストマスターはシグナル送信や終了回収をこのリスト経由で行う。

`Port` は接続1本分の状態であり、ポストマスター子プロセスが作成し、認証を経てバックエンドが引き継ぐ。定義は `src/include/libpq/libpq-be.h:Port`（冒頭部分を抜粋）。

```c
typedef struct Port
{
	pgsocket	sock;			/* File descriptor */
	bool		noblock;		/* is the socket in non-blocking mode? */
	ProtocolVersion proto;		/* FE/BE protocol version */
	SockAddr	laddr;			/* local addr (postmaster) */
	SockAddr	raddr;			/* remote addr (client) */
	char	   *remote_host;	/* name (or ip addr) of remote host */
	char	   *remote_hostname;	/* name (not ip addr) of remote host, if
								 * available */
	int			remote_hostname_resolv; /* see above */
	int			remote_hostname_errcode;	/* see above */
	char	   *remote_port;	/* text rep of remote port */

	/* local_host is filled only if needed (see log_status_format) */
	char		local_host[64]; /* ip addr of local socket for client conn */

	/*
	 * Information that needs to be saved from the startup packet and passed
	 * into backend execution.  "char *" fields are NULL if not set.
	 * guc_options points to a List of alternating option names and values.
	 */
	char	   *database_name;
	char	   *user_name;
	char	   *cmdline_options;
	List	   *guc_options;
```

（以降、認証用の `HbaLine *hba`、TCP キープアライブ設定、SCRAM や GSSAPI、SSL の状態が続く）

不変条件として、`database_name`、`user_name`、`guc_options` はスタートアップパケットから得た値が認証・初期化を経てバックエンド実行へそのまま渡されること、`hba` は認証期間中だけ意味を持つことが挙げられる。バックエンド側ではグローバル変数 `MyProcPort` からこの構造体を参照する。

## 主要な設計判断

- **ポストマスターは共有メモリに触らない。** `postmaster.c` 冒頭の設計方針どおり、ポストマスターは共有メモリを作成するが自身は PGPROC 配列に参加せず、ロックマネージャの操作も行わない。これにより、バックエンドが共有メモリを壊してクラッシュしてもポストマスターは生き残り、システム全体をリセットできる。
- **認証は fork した子プロセス側で行う。** 接続を受けたら即座に fork し、認証は子プロセスが担当する。SSL や PAM のようなマルチスレッドでないライブラリがブロックしても、他のクライアントへのサービス拒否にならない。
- **接続ごとに独立したプロセスを使い、スレッドは使わない。** バックエンド同士の状態共有は共有メモリとシグナル（`storage/pmsignal.h` の PMSignal）に限定され、障害の影響範囲がプロセス単位で閉じる。
- **ポストマスターはクライアント通信でブロックしない。** 待受と子プロセス管理に専念し、フロントエンドとのメッセージ交換はすべてバックエンド側で行う。fork 失敗時にクライアントへエラーを返す処理（`report_fork_failure_to_client`）すら、ノンブロッキングで1回だけ試みる専用コードになっている。
- **単一バイナリの多重人格。** `main.c` のディスパッチにより、ポストマスター、バックエンド、ブートストラップ、シングルユーザモードがすべて同じ `postgres` 実行ファイルを共有する。Windows のような fork のない環境では `--forkchild` と exec で子プロセスを再起動する（EXEC_BACKEND）。

Sources:

- `src/backend/main/main.c`
- `src/backend/postmaster/postmaster.c`
- `src/backend/postmaster/launch_backend.c`
- `src/backend/postmaster/auxprocess.c`
- `src/backend/tcop/postgres.c`
- `src/backend/tcop/backend_startup.c`
- `src/backend/libpq/pqcomm.c`
- `src/include/miscadmin.h`
- `src/include/postmaster/postmaster.h`
- `src/include/libpq/libpq-be.h`

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
