# PostgreSQL バックエンド概要

<details>
<summary>関連ソースファイル</summary>

- [`README.md`](README.md)
- [`src/backend/main/main.c`](src/backend/main/main.c)
- [`src/backend/postmaster/postmaster.c`](src/backend/postmaster/postmaster.c)
- [`src/backend/tcop/postgres.c`](src/backend/tcop/postgres.c)
- [`src/backend/tcop/backend_startup.c`](src/backend/tcop/backend_startup.c)
- [`src/include/libpq/libpq-be.h`](src/include/libpq/libpq-be.h)
- [`src/include/tcop/backend_startup.h`](src/include/tcop/backend_startup.h)

</details>

PostgreSQL は、トランザクション、外部キー、サブクエリ、トリガ、ユーザ定義型・関数を含む SQL 標準の拡張サブセットをサポートするオブジェクトリレーショナルデータベース管理システムです（`README.md`）。そのサーバ本体が `src/backend/` 配下のコードであり、単一の `postgres` 実行ファイルが、起動方法に応じてポストマスター、バックエンド、ブートストラッププロセスなど複数の役割（incarnation）を演じ分けます。

データと制御の入口は2つあります。第一に、クライアントは TCP ソケットまたは Unix ドメインソケットでポストマスターに接続し、フロントエンド/バックエンドプロトコルのメッセージを送ります。第二に、運用者はコマンドライン引数と設定ファイル（GUC）でサーバ全体の挙動を制御します。出口は、クエリ結果を同じプロトコルでクライアントへ返すこと、および共有メモリとディスク上のデータファイル・WAL への永続化です。接続ごとに専属のバックエンドプロセスが fork され、そのプロセスが認証からクエリ実行までを一貫して担当する「接続あたり1プロセス」モデルが全体の骨格です。

## コンポーネント

このページはバックエンド全体の入口だけを扱います。各サブシステムの詳細は以下のセクションページを参照してください。

- [2 プロセスアーキテクチャ](2-Process-Architecture.md) — ポストマスター、バックエンド、補助プロセス群の生成・監視・再起動。
- [3 クエリ処理](3-Query-Processing.md) — パーサ、リライタ、プランナ、エグゼキュータによる SQL の変換と実行。
- [4 ストレージ層](4-Storage.md) — バッファプール、ページ、ファイル管理などの物理ストレージ基盤。
- [5 トランザクションとWAL](5-Transactions-WAL.md) — トランザクション管理、先行書き込みログ、リカバリ。
- [6 アクセスメソッド](6-Access-Methods.md) — テーブルアクセスメソッドとインデックスアクセスメソッド。
- [7 並行制御とプロセス間連携](7-Concurrency.md) — ロック、LWLock、共有メモリ、プロセス間シグナル。
- [8 カタログとDDL](8-Catalog-DDL.md) — システムカタログと DDL コマンドの処理。
- [9 レプリケーションとバックアップ](9-Replication-Backup.md) — WAL 送信/受信、物理・論理レプリケーション、ベースバックアップ。
- [10 データ型と組み込み関数](10-Data-Types.md) — 組み込みデータ型、その入出力関数と演算子。
- [11 全文検索と正規表現](11-Text-Search.md) — 全文検索（tsvector/tsquery）と正規表現エンジン。
- [12 共通基盤ユーティリティ](12-Utilities.md) — メモリコンテキスト、エラー報告、GUC など全層共通の基盤。
- [13 用語集](13-Glossary.md) — 本 Wiki で使う用語の定義。

入口を構成するファイルは次の3つです。`src/backend/main/main.c:main` が全プロセス共通の起動処理と役割への振り分けを行い、`src/backend/postmaster/postmaster.c:PostmasterMain` が接続受付と子プロセス管理を担い、`src/backend/tcop/postgres.c:PostgresMain` が各バックエンドのメインループ（いわゆる「トラフィックコップ」）としてクライアントメッセージを捌きます。

## サブシステム図

```mermaid
flowchart TD
    MAIN["main.c: main 起動と振り分け"]
    PM["postmaster.c: PostmasterMain"]
    SL["postmaster.c: ServerLoop 接続受付"]
    BS["postmaster.c: BackendStartup"]
    BM["backend_startup.c: BackendMain"]
    PG["postgres.c: PostgresMain メインループ"]
    PARSER["parser 構文解析"]
    PLAN["optimizer プランナ"]
    EXEC["executor 実行"]
    UTIL["tcop/utility.c ProcessUtility DDL"]
    STORE["storage / access ストレージとアクセスメソッド"]
    CLIENT["クライアント libpq 接続"]

    MAIN -->|"DISPATCH_POSTMASTER"| PM
    MAIN -->|"DISPATCH_SINGLE"| PG
    PM --> SL
    SL -->|"accept するたび"| BS
    BS -->|"fork と起動データ"| BM
    BM -->|"認証後に接続先 DB 名とユーザ名を渡す"| PG
    CLIENT -->|"ソケット接続"| SL
    CLIENT -->|"FE/BE プロトコルメッセージ"| PG
    PG -->|"pg_parse_query"| PARSER
    PG -->|"pg_plan_queries"| PLAN
    PLAN --> EXEC
    PG -->|"ユーティリティ文"| UTIL
    EXEC --> STORE
    UTIL --> STORE
```

## データフロー

サーバ起動からクエリ応答までの主要な経路は次のとおりです。

1. **起動と役割の決定** — すべてのサーバプロセスは `src/backend/main/main.c:main` から始まります。`main` はメモリ管理とロケールを初期化し、root 実行を禁止したうえで、最初の引数が `--boot`、`--single`、`--check`、`--describe-config`、`--forkchild` のいずれかを見て `BootstrapModeMain`、`PostgresSingleUserMain`、`GucInfoMain`、`SubPostmasterMain` のいずれかへ、そうでなければ `src/backend/postmaster/postmaster.c:PostmasterMain` へ振り分けます（`src/backend/main/main.c:parse_dispatch_option`）。
2. **ポストマスターの初期化** — `src/backend/postmaster/postmaster.c:PostmasterMain` は設定を読み、共有メモリとセマフォのプールを作成し、待ち受けソケットを開いて、チェックポインタや WAL ライタなどの補助プロセスを起動します。ポストマスター自身は共有メモリを原則として触りません（後述の設計判断を参照）。
3. **接続受付と fork** — `src/backend/postmaster/postmaster.c:ServerLoop` が接続を受け付けるたびに `src/backend/postmaster/postmaster.c:BackendStartup` を呼びます。`BackendStartup` は子プロセス用スロットを先に確保してから `postmaster_child_launch` で子プロセスを起動し、受け付けたソケット（`ClientSocket`）と起動データ（`BackendStartupData`）を子へ渡します。
4. **認証とデータベース接続** — 子プロセスでは `src/backend/tcop/backend_startup.c:BackendMain` が `src/backend/tcop/backend_startup.c:BackendInitialize` を呼び、スタートアップパケットの読み取りと認証を行います。続いて `InitProcess` で自プロセスの `PGPROC` を共有メモリに作り、`src/backend/tcop/postgres.c:PostgresMain` に接続先データベース名とユーザ名を渡します。`PostgresMain` 内の `InitPostgres` が対象データベースへの接続を完了させます。
5. **メッセージループ** — `src/backend/tcop/postgres.c:PostgresMain` は `src/backend/tcop/postgres.c:ReadCommand` でフロントエンド/バックエンドプロトコルのメッセージを1件ずつ読み、先頭バイトで処理を振り分けます。単純クエリ（`PqMsg_Query`）は `src/backend/tcop/postgres.c:exec_simple_query` へ、拡張クエリの Parse/Bind/Execute は `src/backend/tcop/postgres.c:exec_parse_message`、`src/backend/tcop/postgres.c:exec_bind_message`、`src/backend/tcop/postgres.c:exec_execute_message` へ進みます。
6. **クエリ処理パイプライン** — `exec_simple_query` は `pg_parse_query` で構文木（RawStmt）のリストを得て、各文について `pg_analyze_and_rewrite_fixedparams` で解析・書き換えを行い、`pg_plan_queries` で実行計画（PlannedStmt）に変換し、`CreatePortal`、`PortalStart`、`PortalRun` の順に実行します。ユーティリティ文（DDL 等）はこの途中で `ProcessUtility` へ分岐します。結果行は DestReceiver 経由でクライアントへ送られ、最後に ReadyForQuery メッセージが返ります。

```mermaid
sequenceDiagram
    participant CL as "クライアント"
    participant PM as "ポストマスター"
    participant BE as "バックエンド"
    CL->>PM: "TCP または Unix ソケットで接続"
    PM->>BE: "fork し ClientSocket と BackendStartupData を渡す"
    CL->>BE: "スタートアップパケット（DB 名とユーザ名）"
    BE->>CL: "認証要求と応答の往復"
    BE->>CL: "BackendKeyData と ReadyForQuery"
    CL->>BE: "Query メッセージ（SQL 文字列）"
    BE->>BE: "pg_parse_query から PortalRun まで実行"
    BE->>CL: "DataRow 群、CommandComplete、ReadyForQuery"
```

## 共有データ型

ポストマスターからバックエンドへ接続を引き継ぐ際の「語彙」が、`ClientSocket` と `BackendStartupData` です。

`src/include/libpq/libpq-be.h:ClientSocket`（定義は同ファイル 248 行目付近）:

```c
typedef struct ClientSocket
{
	pgsocket	sock;			/* File descriptor */
	SockAddr	raddr;			/* remote addr (client) */
} ClientSocket;
```

- `sock` は accept 済みのソケットのファイルディスクリプタです。ポストマスターはこのソケットでデータの読み書きはせず、そのまま子プロセスへ渡します。
- `raddr` は接続元クライアントのアドレスで、認証（HBA の照合）や接続ログに使われます。
- 不変条件: この構造体は「受け付けたが、まだ1バイトも読んでいない」接続を表します。スタートアップパケットの読み取りは子の `BackendInitialize` 側で行われます。

`src/include/tcop/backend_startup.h:BackendStartupData`（定義は同ファイル 44 行目付近）:

```c
typedef struct BackendStartupData
{
	CAC_state	canAcceptConnections;

	/*
	 * Time at which the connection client socket is created. Only used for
	 * client and wal sender connections.
	 */
	TimestampTz socket_created;

	/*
	 * Time at which the postmaster initiates process creation -- either
	 * through fork or otherwise. Only used for client and wal sender
	 * connections.
	 */
	TimestampTz fork_started;
} BackendStartupData;
```

- `canAcceptConnections` は、接続を受け付けた時点でポストマスターが判定した受付可否の状態（`CAC_state` 列挙型: `CAC_OK`、`CAC_RECOVERY`、`CAC_TOOMANY` など）です。子プロセスはこの値を基に、接続を継続するか、エラーを返して切断するかを決めます。なおポストマスターが `CAC_OK` を渡しても、その後の事情で接続が失敗することはあります。
- `socket_created` と `fork_started` は接続確立にかかった時間の計測専用で、処理の分岐には使われません。
- 子側では `src/backend/tcop/backend_startup.c:BackendMain` が `startup_data_len == sizeof(BackendStartupData)` を検証してからこの構造体を読みます。

子プロセス内では、`BackendInitialize` が `ClientSocket` から接続状態 `Port`（`src/include/libpq/libpq-be.h:Port`）を構築し、認証後は `MyProcPort` としてバックエンド全体から参照されます。`Port` はソケット、プロトコルバージョン、接続先データベース名・ユーザ名、認証結果などを保持する接続単位の中心的な構造体です。

## 主要な設計判断

- **接続あたり1プロセス（fork モデル）** — スレッドではなくプロセスで接続を分離します。バックエンドがクラッシュしても他の接続へ波及せず、認証コードもシングルスレッド前提で書けます。`src/backend/postmaster/postmaster.c` のファイル冒頭コメントが、fork を即座に行う理由として SSL や PAM のような非マルチスレッドライブラリのブロッキングが他クライアントへの DoS にならない点を挙げています。
- **ポストマスターは共有メモリに触らない** — ポストマスターは共有メモリを作成しますが、原則としてその内容を読み書きせず、`PGPROC` 配列のメンバーにもなりません。ロックマネージャ等の操作に参加しないことで、バックエンドのクラッシュに巻き込まれず、共有メモリをリセットしてシステムを復旧できる立場を保ちます（同ファイル冒頭コメント）。
- **認証は fork 後の子プロセスが行う** — ポストマスターは接続を受け付けるだけで、スタートアップパケットの解釈と認証は子側の `BackendInitialize` が行います。ポストマスター自身がクライアント入力でブロックすることはありません。
- **単一バイナリの多重人格** — `postgres` 実行ファイルは最初の引数でポストマスター、シングルユーザバックエンド、ブートストラップ、設定記述モードに切り替わります（`src/backend/main/main.c:DispatchOptionNames`）。ブートストラップモードは `initdb` 時にシステムカタログの初期内容を作るためのものです。
- **root 実行の禁止** — `src/backend/main/main.c:check_root` が、root（実効ユーザ ID 0）での起動をセキュリティ上の理由で拒否します。`--help`、`--version`、`--describe-config`、`-C` のような読み取り専用の呼び出しだけが例外です。
- **「トラフィックコップ」としての tcop** — バックエンドのメインループはプロトコルメッセージの振り分けに専念し、解析・計画・実行は下位サブシステムへ委譲します。単純クエリプロトコルと拡張クエリプロトコル（Parse/Bind/Describe/Execute/Sync）で経路が分かれる点が、この層の中心的な構造です。

Sources:
- `README.md`
- `src/backend/main/main.c`
- `src/backend/postmaster/postmaster.c`
- `src/backend/tcop/postgres.c`
- `src/backend/tcop/backend_startup.c`
- `src/include/libpq/libpq-be.h`
- `src/include/tcop/backend_startup.h`

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
