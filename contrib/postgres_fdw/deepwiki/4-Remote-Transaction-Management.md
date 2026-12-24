# リモートトランザクション管理

<details>
<summary>関連ソースファイル</summary>

- [`contrib/postgres_fdw/connection.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/connection.c)
- [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c)
- [`contrib/postgres_fdw/postgres_fdw.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.h)
- [`doc/src/sgml/postgres-fdw.sgml`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/doc/src/sgml/postgres-fdw.sgml)
- [`src/backend/access/transam/xact.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/access/transam/xact.c)
- [`src/include/access/xact.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/access/xact.h)
- [`src/include/libpq/libpq-be-fe-helpers.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/libpq/libpq-be-fe-helpers.h)

</details>

postgres_fdw は、ローカルのトランザクションが使った接続(ユーザーマッピングごとに 1 本)のそれぞれでリモートトランザクションを開き、その開始、ネストの深さ、終了をローカルに追従させる。実装はすべて `contrib/postgres_fdw/connection.c` にあり、制御は 2 か所から入る。1 つは、外部スキャンや更新が接続を得るために呼ぶ `contrib/postgres_fdw/connection.c:GetConnection` で、ここで `START TRANSACTION` と `SAVEPOINT` が送られる。もう 1 つは、コアの `src/backend/access/transam/xact.c` が(サブ)トランザクションの終了時に呼ぶ 2 つのコールバックで、ここで `COMMIT TRANSACTION`、`ABORT TRANSACTION`、`RELEASE SAVEPOINT` などが送られる。

出ていくのは、libpq の接続に載せる制御コマンドと、実行中のクエリを止める取消要求である。両方の入口をつなぐ状態は、接続キャッシュのエントリ `contrib/postgres_fdw/connection.c:ConnCacheEntry` に置かれる。スキャンや更新のコードはトランザクションの後始末を意識しない。`contrib/postgres_fdw/connection.c:ReleaseConnection` の中身が空なのも、後始末をすべて(サブ)トランザクション単位で行うためである。

## コンポーネント

- [4.1 リモートトランザクションの開始とセーブポイント・読み取り専用の伝播](4-Remote-Transaction-Management/4.1-Starting-Transactions-And-Savepoints.md) — `begin_remote_xact` が、分離レベルと `DEFERRABLE` を決めてリモートトランザクションを開始し、深さと読み取り専用モードをローカルに合わせる仕組み。
- [4.2 コミット・アボートとサブトランザクションのコールバック](4-Remote-Transaction-Management/4.2-Transaction-Callbacks.md) — `pgfdw_xact_callback` と `pgfdw_subxact_callback` が呼ばれる時点、イベントごとの分岐、失敗時にローカルとリモートに残る結果。
- [4.3 アボート時のクエリ取消とタイムアウト付きクリーンアップ](4-Remote-Transaction-Management/4.3-Abort-Cleanup-And-Cancel.md) — `pgfdw_abort_cleanup` を中心に、実行中クエリの取消、アボートコマンド、`DEALLOCATE ALL` を期限付きで行う後始末。
- [4.4 並列コミットと並列アボート](4-Remote-Transaction-Management/4.4-Parallel-Commit-And-Abort.md) — サーバーオプション `parallel_commit` と `parallel_abort` により、全接続へ先に送信してから結果を回収する経路。

## サブシステム図

リモートサーバーを除く各ノードは、実在するファイルまたはその中の関数に対応する。

```mermaid
flowchart TD
    FDW["postgres_fdw.c<br/>スキャン、更新、TRUNCATE、統計、インポート"]
    XACT["src/backend/access/transam/xact.c<br/>CommitTransaction / AbortTransaction ほか"]
    subgraph CONN["contrib/postgres_fdw/connection.c"]
        GC["GetConnection"]
        BR["4.1 begin_remote_xact"]
        HASH["ConnectionHash<br/>ConnCacheEntry"]
        CB["4.2 pgfdw_xact_callback<br/>pgfdw_subxact_callback"]
        AC["4.3 pgfdw_abort_cleanup"]
        PF["4.4 pgfdw_abort_cleanup_begin<br/>pgfdw_finish_* 関数"]
        RST["pgfdw_reset_xact_state"]
    end
    LPQ["src/interfaces/libpq と libpq-be-fe-helpers.h<br/>PQsendQuery / libpqsrv_get_result_last / libpqsrv_cancel"]
    RS["リモートの PostgreSQL サーバー"]

    FDW -->|"接続を要求"| GC
    GC -->|"エントリを検索、作成"| HASH
    GC -->|"初回にコールバックを登録"| XACT
    GC --> BR
    BR -->|"ネストレベルを問い合わせ"| XACT
    BR -->|"深さとモードを更新"| HASH
    BR -->|"START TRANSACTION, SAVEPOINT"| LPQ
    XACT -->|"XactEvent / SubXactEvent"| CB
    CB -->|"エントリを走査"| HASH
    CB -->|"COMMIT, RELEASE SAVEPOINT"| LPQ
    CB -->|"直列のアボート"| AC
    CB -->|"並列の送信と回収"| PF
    AC -->|"取消要求、ABORT"| LPQ
    PF --> LPQ
    CB --> RST
    PF --> RST
    RST -->|"深さを戻す、接続を破棄"| HASH
    LPQ --> RS
```

隣接するサブシステムとの境界は次のとおりである。

- 接続の確立、認証、キャッシュの無効化は [3 接続管理](3-Connection-Management.md) が扱う。このセクションは、接続が得られた後のトランザクション状態だけを対象にする。
- `GetConnection` を呼ぶ側は、[7 外部スキャンの実行](7-Foreign-Scan-Execution.md)、[8 外部テーブルの更新](8-Foreign-Table-Modification.md)、[9 統計情報とスキーマの取り込み](9-Statistics-And-Schema-Import.md) で説明する。リモートでコストを見積もる場合は、[5 外部スキャンのプランニング](5-Foreign-Scan-Planning.md) の段階でも呼ばれる。
- エラー報告と資源の解放の全体像は [10 エラー処理とリソース解放](10-Error-Handling-And-Resource-Cleanup.md) にまとめている。

## データフロー

次の図は、読み書き可能な `READ COMMITTED` のトランザクションで、外部テーブルのスキャン、セーブポイント内での更新、巻き戻し、コミットを順に行った場合の全体像である。更新はリモートで直接実行される形(`contrib/postgres_fdw/postgres_fdw.c:postgresBeginDirectModify`)とし、並列オプションは既定の無効とする。

```mermaid
sequenceDiagram
    participant US as ローカルのセッション
    participant XA as xact.c
    participant CN as connection.c
    participant RS as リモートサーバー
    US->>XA: BEGIN
    Note over XA,RS: リモートには何も送らない
    US->>CN: SELECT のスキャン開始で GetConnection
    CN->>RS: START TRANSACTION ISOLATION LEVEL REPEATABLE READ
    RS-->>CN: COMMAND_OK, xact_depth = 1
    US->>XA: SAVEPOINT a
    XA->>CN: SUBXACT_EVENT_START_SUB は無視される
    US->>CN: UPDATE の開始で GetConnection
    CN->>RS: SAVEPOINT s2
    RS-->>CN: COMMAND_OK, xact_depth = 2
    US->>XA: ROLLBACK TO a
    XA->>CN: SUBXACT_EVENT_ABORT_SUB
    CN->>RS: ROLLBACK TO SAVEPOINT s2, RELEASE SAVEPOINT s2
    RS-->>CN: COMMAND_OK, xact_depth = 1
    US->>XA: COMMIT
    XA->>CN: SUBXACT_EVENT_PRE_COMMIT_SUB
    Note over CN: xact_depth が 2 未満なので送信しない
    XA->>CN: XACT_EVENT_PRE_COMMIT
    CN->>RS: COMMIT TRANSACTION
    RS-->>CN: COMMAND_OK, xact_depth = 0
    XA->>XA: RecordTransactionCommit
```

1. **接続の取得**: `contrib/postgres_fdw/connection.c:GetConnection` は `xact_got_connection` を立て、ユーザーマッピングの OID で `ConnectionHash` を引く。前の状態変更が中断した接続なら `contrib/postgres_fdw/connection.c:pgfdw_reject_incomplete_xact_state_change` がエラーにし、未完了の非同期フェッチがあれば先に完了させる。
2. **開始と追従**: `contrib/postgres_fdw/connection.c:begin_remote_xact` が、`src/backend/access/transam/xact.c:GetCurrentTransactionNestLevel` の値に `xact_depth` が届くまでコマンドを送る。すでに一致していれば何も送らない。詳細は [4.1](4-Remote-Transaction-Management/4.1-Starting-Transactions-And-Savepoints.md)。
3. **サブトランザクションの終了**: `src/backend/access/transam/xact.c:CommitSubTransaction` と `src/backend/access/transam/xact.c:AbortSubTransaction` の通知を受け、`contrib/postgres_fdw/connection.c:pgfdw_subxact_callback` が、現在のレベルのセーブポイントを開いている接続だけを処理する。
4. **コミット**: `src/backend/access/transam/xact.c:CommitTransaction` は、遅延トリガーの発火とポータルのクローズを終えてから `XACT_EVENT_PRE_COMMIT` を通知する。`contrib/postgres_fdw/connection.c:pgfdw_xact_callback` が開いているリモートトランザクションをすべてコミットし、その後に `src/backend/access/transam/xact.c:RecordTransactionCommit` がローカルのコミットを確定する。詳細は [4.2](4-Remote-Transaction-Management/4.2-Transaction-Callbacks.md)。
5. **アボート**: 順序はコミットと逆になる。`src/backend/access/transam/xact.c:AbortTransaction` は、`src/backend/access/transam/xact.c:RecordTransactionAbort` でローカルのアボートを記録した後に `XACT_EVENT_ABORT` を通知する。`contrib/postgres_fdw/connection.c:pgfdw_abort_cleanup` は、実行中のクエリがあれば `src/include/libpq/libpq-be-fe-helpers.h:libpqsrv_cancel` で取り消してから `ABORT TRANSACTION` を送る。詳細は [4.3](4-Remote-Transaction-Management/4.3-Abort-Cleanup-And-Cancel.md)。
6. **並列経路**: 4 と 5、および対応するサブトランザクションの処理で、オプションが有効な接続には送信だけを行う。結果の回収と状態の初期化は、走査後に `contrib/postgres_fdw/connection.c:pgfdw_finish_pre_commit_cleanup`、`contrib/postgres_fdw/connection.c:pgfdw_finish_pre_subcommit_cleanup`、`contrib/postgres_fdw/connection.c:pgfdw_finish_abort_cleanup` が行う。詳細は [4.4](4-Remote-Transaction-Management/4.4-Parallel-Commit-And-Abort.md)。
7. **状態の初期化**: `contrib/postgres_fdw/connection.c:pgfdw_reset_xact_state` が深さとモードを戻す。最上位の終了時には、再利用できない接続と保持しない設定の接続をここで切断する。

## 共有データ型

### ConnCacheEntry

ユーザーマッピングごとに 1 つある接続キャッシュのエントリで、4 つの子ページすべてがこの構造体を読み書きする(`contrib/postgres_fdw/connection.c:ConnCacheEntry`)。

```c
typedef struct ConnCacheEntry
{
	ConnCacheKey key;			/* hash key (must be first) */
	PGconn	   *conn;			/* connection to foreign server, or NULL */
	/* Remaining fields are invalid when conn is NULL: */
	int			xact_depth;		/* 0 = no xact open, 1 = main xact open, 2 =
								 * one level of subxact open, etc */
	bool		xact_read_only; /* xact r/o state */
	bool		have_prep_stmt; /* have we prepared any stmts in this xact? */
	bool		have_error;		/* have any subxacts aborted in this xact? */
	bool		changing_xact_state;	/* xact state change in process */
	bool		parallel_commit;	/* do we commit (sub)xacts in parallel? */
	bool		parallel_abort; /* do we abort (sub)xacts in parallel? */
	bool		invalidated;	/* true if reconnect is pending */
	bool		keep_connections;	/* setting value of keep_connections
									 * server option */
	Oid			serverid;		/* foreign server OID used to get server name */
	uint32		server_hashvalue;	/* hash value of foreign server OID */
	uint32		mapping_hashvalue;	/* hash value of user mapping OID */
	PgFdwConnState state;		/* extra per-connection state */
} ConnCacheEntry;
```

| フィールド | 変更する側 | 参照する側での意味 |
|---|---|---|
| `xact_depth` | 開始側が増やし、`pgfdw_reset_xact_state` が減らすか 0 に戻す | 閉じるべきものの有無と、リモートのセーブポイント番号 |
| `xact_read_only` | 開始側とコミット側が立て、`pgfdw_reset_xact_state` が下ろす | リモートの現在の(サブ)トランザクションが読み取り専用か |
| `changing_xact_state` | 状態変更コマンドの送信前に立て、成功後に下ろす | 真のまま残れば、リモートの状態は不明である |
| `have_prep_stmt`、`have_error` | `GetConnection` とアボート側が立て、最上位の終了処理が下ろす | 両方が真なら `DEALLOCATE ALL` を送る |
| `parallel_commit`、`parallel_abort` | 接続の作成時にサーバーオプションから写す | 結果を待たずに次の接続へ進むか |
| `invalidated`、`keep_connections` | 無効化コールバック、接続の作成時 | 最上位の終了後に接続を破棄するか |
| `state` | 非同期フェッチの開始と完了 | 未完了の要求の有無。アボートの成功後にゼロクリアする |

全体を貫く不変条件は、開始処理や終了処理が済んだ時点で `changing_xact_state` が偽なら、`xact_depth` がリモートで開いている(サブ)トランザクションの深さと一致することである。深さを変えるコマンドは必ずこの印を立ててから送るので、途中で失敗すれば印が残り、深さを信用できないことが後続の処理に伝わる。

### PgFdwConnState

接続に付随する追加の状態である(`contrib/postgres_fdw/postgres_fdw.h:PgFdwConnState`)。

```c
typedef struct PgFdwConnState
{
	AsyncRequest *pendingAreq;	/* pending async request */
} PgFdwConnState;
```

`pendingAreq` は、`FETCH` を送ったまま結果を受け取っていない非同期要求を指す(`contrib/postgres_fdw/postgres_fdw.c:fetch_more_data_begin`)。同じ接続を複数のスキャンが共有するため、別のコマンドを送る前に完了させる必要がある。

### XactEvent と SubXactEvent

コアからコールバックに渡されるイベントの種別である(`src/include/access/xact.h:XactEvent`、`src/include/access/xact.h:SubXactEvent`)。

```c
typedef enum
{
	XACT_EVENT_COMMIT,
	XACT_EVENT_PARALLEL_COMMIT,
	XACT_EVENT_ABORT,
	XACT_EVENT_PARALLEL_ABORT,
	XACT_EVENT_PREPARE,
	XACT_EVENT_PRE_COMMIT,
	XACT_EVENT_PARALLEL_PRE_COMMIT,
	XACT_EVENT_PRE_PREPARE,
} XactEvent;
```

```c
typedef enum
{
	SUBXACT_EVENT_START_SUB,
	SUBXACT_EVENT_COMMIT_SUB,
	SUBXACT_EVENT_ABORT_SUB,
	SUBXACT_EVENT_PRE_COMMIT_SUB,
} SubXactEvent;
```

リモートの状態を実際に変えるのは、`PRE_COMMIT` 系と `ABORT` 系だけである。`XACT_EVENT_PRE_PREPARE` は、開いたリモートトランザクションがあればエラーにする。`PARALLEL` の付くイベントはパラレルワーカーのトランザクションを指し、`parallel_commit` や `parallel_abort` とは関係がない。

### バックエンド全体の静的変数

接続ごとではなくトランザクション全体に 1 つだけ持つ状態は、`connection.c` の静的変数に置かれる。

```c
/* tracks whether any work is needed in callback functions */
static bool xact_got_connection = false;

/*
 * tracks the topmost read-only local transaction's nesting level determined
 * by GetTopReadOnlyTransactionNestLevel()
 */
static int	read_only_level = 0;
```

- `contrib/postgres_fdw/connection.c:xact_got_connection`: 偽なら、両コールバックは接続を走査せずに戻る。
- `contrib/postgres_fdw/connection.c:read_only_level`: 最も外側の読み取り専用(サブ)トランザクションのネストレベル。0 は、読み取り専用でないか未検出であることを表す。

## 主要な設計判断

- **開始は遅延し、終了は即時に同期する。** ローカルの `BEGIN` や `SAVEPOINT` ではリモートに何も送らず、次の `GetConnection` で不足分をまとめて積む。外部テーブルに触れないトランザクションは、リモートとの往復を生まない。
- **リモートは常に `REPEATABLE READ` 以上である。** 1 つのクエリが同じサーバーを何度走査しても、一貫したスナップショットを見せるためである。その代償として、ローカルが `READ COMMITTED` でも、同じトランザクションの後続クエリはリモートでの並行更新を見ない(`doc/src/sgml/postgres-fdw.sgml` の「Transaction Management」節)。
- **照合の鍵はネストの深さである。** コールバックはサブトランザクション ID を使わず、`xact_depth` と現在のネストレベルを比べる。リモートのセーブポイント名も `s<深さ>` で決まるため、ローカルの名前との対応表を持たない。
- **複数サーバーにまたがるコミットは原子的ではない。** 二相コミットを使わず、ローカルのコミットを確定する前にリモートを順にコミットする。途中で失敗すれば、一部のサーバーだけがコミット済みで残りうる。`parallel_commit` を有効にすると、結果を確認できない接続が増えうる。外部テーブルを使ったトランザクションの `PREPARE TRANSACTION` は拒否される。
- **コミットの失敗は `ERROR`、アボートの失敗は原則 `WARNING` である。** コミット前処理は、エラーを投げればまだローカルをアボートに切り替えられる。アボート中に `ERROR` を重ねるとエラーの再帰に陥りかねないため、後始末の関数は警告を出し、`changing_xact_state` を残して失敗を伝える。
- **状態が不明な接続は、修復せずに隔離する。** 再接続するとスナップショットが変わり、済んだ書き込みも失われるので、その接続の再取得と、その接続に開いたリモート(サブ)トランザクションのコミットをエラーにし、最上位の終了時に切断する。`contrib/postgres_fdw/connection.c:pgfdw_reject_incomplete_xact_state_change` のコメントが理由を述べている。
- **アボートの待ち時間には上限があり、コミットにはない。** 取消と後始末コマンドの待機は、それぞれ `contrib/postgres_fdw/connection.c:CONNECTION_CLEANUP_TIMEOUT`(30000 ミリ秒)で打ち切る。上限は段階ごと、接続ごとに数えるので、アボート全体が 30 秒以内に終わるとは限らない。
- **並列化はワーカーを使わない。** 1 つのバックエンドが、送信と結果の回収を分けるだけである。オプションは外部サーバー単位で指定し、どちらも既定は `false` である。

Sources:

- `contrib/postgres_fdw/connection.c`
- `contrib/postgres_fdw/postgres_fdw.c`
- `contrib/postgres_fdw/postgres_fdw.h`
- `doc/src/sgml/postgres-fdw.sgml`
- `src/backend/access/transam/xact.c`
- `src/include/access/xact.h`
- `src/include/libpq/libpq-be-fe-helpers.h`

<sub>Generated by deepwiki-with-muse from `postgres` @ `ca27a7437`</sub>
