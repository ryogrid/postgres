# 外部スキャンの実行

<details>
<summary>関連ソースファイル</summary>

- [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c)
- [`contrib/postgres_fdw/postgres_fdw.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.h)
- [`contrib/postgres_fdw/connection.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/connection.c)
- [`src/backend/executor/nodeForeignscan.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/nodeForeignscan.c)
- [`src/backend/executor/execAsync.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/execAsync.c)
- [`src/backend/executor/nodeAppend.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/nodeAppend.c)
- [`src/backend/executor/nodeMergeAppend.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/nodeMergeAppend.c)
- [`src/backend/commands/explain.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/explain.c)
- [`src/include/executor/execScan.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/executor/execScan.h)
- [`src/include/foreign/fdwapi.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/foreign/fdwapi.h)
- [`src/include/nodes/execnodes.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/nodes/execnodes.h)
- [`src/interfaces/libpq/fe-exec.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/interfaces/libpq/fe-exec.c)

</details>

このセクションは、プランナーが作った `ForeignScan` ノードを postgres_fdw がどう実行するかを扱う。入口はコアの `src/backend/executor/nodeForeignscan.c` で、`FdwRoutine` に登録された関数ポインタ(`contrib/postgres_fdw/postgres_fdw.c:postgres_fdw_handler`)を通じて `BeginForeignScan`、`IterateForeignScan`、`ReScanForeignScan`、`EndForeignScan` などを呼ぶ。入力は、プランの `fdw_private` に入ったリモート SQL、取得列の番号リスト、`fetch_size` と、`fdw_exprs` に入ったパラメータ式である。postgres_fdw はこの SQL をリモートのカーソルとして宣言し、`FETCH` で受け取ったテキスト形式の行を `HeapTuple` に変換して、1 行ずつスキャンスロットに載せて返す。

SQL の組み立てとプッシュダウンの判断は、実行前に終わっている([5 外部スキャンのプランニング](5-Foreign-Scan-Planning.md)、[6 プッシュダウン安全性とリモート SQL の生成](6-Shippability-And-SQL-Deparsing.md))。接続とリモートトランザクションは `connection.c` が用意する([3 接続管理](3-Connection-Management.md)、[4 リモートトランザクション管理](4-Remote-Transaction-Management.md))。同じ `ForeignScan` ノードでも `operation` が `CMD_SELECT` 以外のもの(直接更新)は `IterateDirectModify` 側へ分岐するので、[8 外部テーブルの更新](8-Foreign-Table-Modification.md) で説明する。

## コンポーネント

- [7.1 スキャンのライフサイクルとカーソルによるフェッチ](7-Foreign-Scan-Execution/7.1-Scan-Lifecycle-And-Cursor-Fetching.md) — 実行状態の構築、カーソルの遅延作成、`fetch_size` 行単位の `FETCH`、終端の検出、再スキャンの方法の選択、終了時の `CLOSE`。
- [7.2 パラメータ送信と結果行のタプル変換](7-Foreign-Scan-Execution/7.2-Parameter-Transmission-And-Tuple-Conversion.md) — `$1`、`$2` … に渡す値のテキスト化、結果行を入力関数で `HeapTuple` にする処理、変換エラーの位置の報告。
- [7.3 EXPLAIN 出力の生成](7-Foreign-Scan-Execution/7.3-Explain-Output.md) — `Relations`、`Remote SQL`、`Batch Size` の印字。スキャンだけでなく更新系の `EXPLAIN` コールバックもここで扱う。
- [7.4 Append による非同期実行](7-Foreign-Scan-Execution/7.4-Asynchronous-Execution.md) — `FETCH` の送信と受信を分け、`Append` / `MergeAppend` の複数の子でリモートの処理時間を重ねる仕組みと、1 本の接続を取り合うときの調停。

コアの呼び出し元と、実装、担当ページの対応は次のとおりである。コールバックの型は `src/include/foreign/fdwapi.h:FdwRoutine` にまとめられている。

| `FdwRoutine` のメンバー | 実装(`postgres_fdw.c`) | コア側の呼び出し元 | ページ |
| --- | --- | --- | --- |
| `BeginForeignScan` | `postgresBeginForeignScan` | `ExecInitForeignScan` | 7.1、7.2 |
| `IterateForeignScan` | `postgresIterateForeignScan` | `ForeignNext` | 7.1 |
| `RecheckForeignScan` | `postgresRecheckForeignScan` | `ForeignRecheck` | 7.1 |
| `ReScanForeignScan` | `postgresReScanForeignScan` | `ExecReScanForeignScan` | 7.1 |
| `EndForeignScan` | `postgresEndForeignScan` | `ExecEndForeignScan` | 7.1 |
| `ExplainForeignScan` | `postgresExplainForeignScan` | `show_foreignscan_info` | 7.3 |
| `ForeignAsyncRequest` | `postgresForeignAsyncRequest` | `ExecAsyncForeignScanRequest` | 7.4 |
| `ForeignAsyncConfigureWait` | `postgresForeignAsyncConfigureWait` | `ExecAsyncForeignScanConfigureWait` | 7.4 |
| `ForeignAsyncNotify` | `postgresForeignAsyncNotify` | `ExecAsyncForeignScanNotify` | 7.4 |

`FdwRoutine` には並列スキャン用のメンバー(`IsForeignScanParallelSafe`、`InitializeDSMForeignScan` など)と `ShutdownForeignScan` もあるが、postgres_fdw は登録していない。

## サブシステム図

実線は関数呼び出し、点線はデータの受け渡しを表す。postgres_fdw 側の処理はほぼすべて `postgres_fdw.c` にあるため、担当する関数ごとに箱を分けた。

```mermaid
flowchart TD
    subgraph CORE["コアのエグゼキュータと EXPLAIN"]
        APP["nodeAppend.c / nodeMergeAppend.c"]
        EAS["execAsync.c"]
        NFS["nodeForeignscan.c"]
        EXP["explain.c"]
    end
    subgraph FDW["contrib/postgres_fdw/postgres_fdw.c"]
        PLAN["postgresGetForeignPlan()"]
        LIFE["7.1 Begin / Iterate / ReScan / End"]
        CUR["7.1 create_cursor() / fetch_more_data()"]
        PAR["7.2 process_query_params()"]
        TUP["7.2 make_tuple_from_result_row()"]
        XPL["7.3 postgresExplainForeignScan()"]
        ASY["7.4 postgresForeignAsync 系 / fetch_more_data_begin()"]
    end
    CON["connection.c"]
    LPQ["src/interfaces/libpq/fe-exec.c"]

    APP --> EAS
    EAS --> NFS
    APP --> NFS
    NFS --> LIFE
    NFS --> ASY
    EXP --> XPL
    PLAN -.->|"fdw_private, fdw_exprs"| LIFE
    PLAN -.->|"fdw_private"| XPL
    LIFE --> CUR
    ASY --> CUR
    CUR --> PAR
    CUR --> TUP
    LIFE -->|"GetConnection()"| CON
    CUR -->|"pgfdw_exec_query()"| CON
    CUR -->|"PQsendQueryParams()"| LPQ
    ASY -->|"PQsendQuery()"| LPQ
    CON -->|"送信と結果の受信"| LPQ
```

## データフロー

同期スキャンの主要な経路を番号順にたどる。

1. **開始。** `src/backend/executor/nodeForeignscan.c:ExecInitForeignScan` がスロット、射影、ローカル条件を用意し、`BeginForeignScan` を呼ぶ。`contrib/postgres_fdw/postgres_fdw.c:postgresBeginForeignScan` は `contrib/postgres_fdw/connection.c:GetConnection` で接続を得て、`fdw_private` の値を `PgFdwScanState` に写し、行変換とパラメータの準備をする。カーソルはまだ作らない。
2. **行の要求。** 上位ノードが行を求めると、`src/backend/executor/nodeForeignscan.c:ExecForeignScan` が汎用の `ExecScan` を通じて `ForeignNext` を呼び、そこから `contrib/postgres_fdw/postgres_fdw.c:postgresIterateForeignScan` に入る。
3. **カーソルの作成。** 初回、またはカーソルを閉じた再スキャンの後なら、`contrib/postgres_fdw/postgres_fdw.c:create_cursor` が `contrib/postgres_fdw/postgres_fdw.c:process_query_params` でパラメータ値を文字列にし、`DECLARE cN CURSOR FOR ...` と一緒に送る。
4. **バッチの取得。** 手元の行が尽きていて、終端も検出していなければ、`contrib/postgres_fdw/postgres_fdw.c:fetch_more_data` が `FETCH` を送る。返った全行を `contrib/postgres_fdw/postgres_fdw.c:make_tuple_from_result_row` でその場で変換し、配列 `tuples` に置く。
5. **行の返却。** 配列から 1 行をスロットに載せて返す。リモートに送れなかった条件と射影は、コアの `src/include/executor/execScan.h:ExecScanExtended` がローカルで適用する。条件に合わなければ、そのまま次の行を要求する。
6. **再スキャン。** `contrib/postgres_fdw/postgres_fdw.c:postgresReScanForeignScan` が、手元の行の使い回し、カーソルの巻き戻し、`CLOSE` して作り直し、のいずれかを選ぶ。
7. **終了。** `contrib/postgres_fdw/postgres_fdw.c:postgresEndForeignScan` が、開いているカーソルを `CLOSE` する。接続とリモートトランザクションは開いたままで、トランザクション単位で後始末される。

```mermaid
sequenceDiagram
    participant EX as "nodeForeignscan.c"
    participant FD as "postgres_fdw.c"
    participant CN as "connection.c"
    participant RS as "リモートサーバー"
    EX->>FD: BeginForeignScan
    FD->>CN: GetConnection, GetCursorNumber
    CN->>RS: 必要なら接続しトランザクションを開始
    loop 行が要求されるたび
        EX->>FD: IterateForeignScan
        opt カーソルが未作成
            FD->>RS: DECLARE cN CURSOR FOR リモート SQL (パラメータ付き)
            RS-->>FD: PGRES_COMMAND_OK
        end
        opt 手元の行が尽き, 終端も未検出
            FD->>CN: pgfdw_exec_query
            CN->>RS: FETCH fetch_size FROM cN
            RS-->>FD: PGRES_TUPLES_OK (テキスト形式の行)
            FD->>FD: 全行を HeapTuple に変換
        end
        FD-->>EX: 1 行を載せたスロット, または空スロット
    end
    EX->>FD: EndForeignScan
    FD->>RS: CLOSE cN
```

この経路から外れるのは次の 2 つである。

- **非同期実行。** `Append` または `MergeAppend` が `src/backend/executor/execAsync.c:ExecAsyncRequest` を通じて行を要求する。手元に行がなく、終端でもなく、接続も空いていれば、`contrib/postgres_fdw/postgres_fdw.c:fetch_more_data_begin` が(必要ならカーソルを同期的に作ってから)`FETCH` を送り、応答を待たずに戻る。結果は、ソケットが読み取り可能になった後で `contrib/postgres_fdw/postgres_fdw.c:postgresForeignAsyncNotify` が手順 4 と同じ `fetch_more_data` で受け取る。行を取り出す部分は手順 2 と 5 の関数をそのまま使う。
- **`ANALYZE` なしの `EXPLAIN`。** `postgresBeginForeignScan` は `EXEC_FLAG_EXPLAIN_ONLY` を見て何もせずに戻り、`fdw_state` は `NULL` のままになる。`contrib/postgres_fdw/postgres_fdw.c:postgresExplainForeignScan` はプランの `fdw_private` だけを読むので、実行状態も接続も必要としない。

## 共有データ型

ここに挙げる型は複数の子ページにまたがって現れる。プランナーからは `FdwScanPrivateIndex` の並びで値が渡り、実行中の状態は `ForeignScanState.fdw_state` が指す `PgFdwScanState` に集まる。接続を共有するスキャンどうしは `PgFdwConnState` を介して互いの存在を知り、非同期の要求は `AsyncRequest` で表される。

### `FdwScanPrivateIndex`

出典: `contrib/postgres_fdw/postgres_fdw.c:FdwScanPrivateIndex`

```c
enum FdwScanPrivateIndex
{
	/* SQL statement to execute remotely (as a String node) */
	FdwScanPrivateSelectSql,
	/* Integer list of attribute numbers retrieved by the SELECT */
	FdwScanPrivateRetrievedAttrs,
	/* Integer representing the desired fetch_size */
	FdwScanPrivateFetchSize,

	/*
	 * String describing join i.e. names of relations being joined and types
	 * of join, added when the scan is join
	 */
	FdwScanPrivateRelations,

	/*
	 * List of per-RTE function metadata, indexed by base RTI offset.  Each
	 * element is either NULL (for non-RTE_FUNCTION rels in this scan) or a
	 * list of three-element lists (funcid, funcrettype, funccollation) -- one
	 * inner list per function in the RTE.  Allows the executor to rebuild
	 * TupleDesc entries for whole-row references to function RTEs.
	 */
	FdwScanPrivateFunctions,

	/*
	 * Integer node: minimum base RT index covered by the scan, used to
	 * translate scan-local indexes to estate-rtable indexes after setrefs.c
	 * flattens rtables.
	 */
	FdwScanPrivateMinRTIndex,
};
```

`fdw_private` リストの位置の意味を定める。`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignPlan` が、必ずこの順序で 6 要素を並べる。

- `FdwScanPrivateSelectSql`: リモート SQL。実行時はカーソルの本体になり、`EXPLAIN (VERBOSE)` では `Remote SQL` として印字される。
- `FdwScanPrivateRetrievedAttrs`: `SELECT` リストの各列に対応するローカルの属性番号。
- `FdwScanPrivateFetchSize`: 1 回の `FETCH` で要求する行数。
- `FdwScanPrivateRelations`: `EXPLAIN` 専用の文字列。結合・上位リレーション以外では `NULL` を入れ、後続の位置を保つ。
- `FdwScanPrivateFunctions`、`FdwScanPrivateMinRTIndex`: 結合に吸収された関数 RTE の情報と、範囲テーブルの番号のずれを補正するための最小番号。

### `ForeignScanState`

出典: `src/include/nodes/execnodes.h:ForeignScanState`

```c
typedef struct ForeignScanState
{
	ScanState	ss;				/* its first field is NodeTag */
	ExprState  *fdw_recheck_quals;	/* original quals not in ss.ps.qual */
	Size		pscan_len;		/* size of parallel coordination information */
	ResultRelInfo *resultRelInfo;	/* result rel info, if UPDATE or DELETE */
	/* use struct pointer to avoid including fdwapi.h here */
	struct FdwRoutine *fdwroutine;
	void	   *fdw_state;		/* foreign-data wrapper can keep state here */
} ForeignScanState;
```

コア側のノード状態で、すべてのスキャン用コールバックの引数になる(非同期用のコールバックは `AsyncRequest.requestee` 経由で受け取る)。`ss` にスキャンスロット、ローカル条件、`chgParam`、`async_capable` が入る。`fdw_recheck_quals` は EvalPlanQual の再検査で使う条件である。`fdw_state` は `SELECT` なら `PgFdwScanState` を指す。直接更新では別の構造体を指すので、`operation` を確かめずにキャストしてはならない。

### `PgFdwScanState`

出典: `contrib/postgres_fdw/postgres_fdw.c:PgFdwScanState`

```c
typedef struct PgFdwScanState
{
	Relation	rel;			/* relcache entry for the foreign table. NULL
								 * for a foreign join scan. */
	TupleDesc	tupdesc;		/* tuple descriptor of scan */
	AttInMetadata *attinmeta;	/* attribute datatype conversion metadata */

	/* extracted fdw_private data */
	char	   *query;			/* text of SELECT command */
	List	   *retrieved_attrs;	/* list of retrieved attribute numbers */

	/* for remote query execution */
	PGconn	   *conn;			/* connection for the scan */
	PgFdwConnState *conn_state; /* extra per-connection state */
	unsigned int cursor_number; /* quasi-unique ID for my cursor */
	bool		cursor_exists;	/* have we created the cursor? */
	int			numParams;		/* number of parameters passed to query */
	FmgrInfo   *param_flinfo;	/* output conversion functions for them */
	List	   *param_exprs;	/* executable expressions for param values */
	const char **param_values;	/* textual values of query parameters */

	/* for storing result tuples */
	HeapTuple  *tuples;			/* array of currently-retrieved tuples */
	int			num_tuples;		/* # of tuples in array */
	int			next_tuple;		/* index of next one to return */

	/* batch-level state, for optimizing rewinds and avoiding useless fetch */
	int			fetch_ct_2;		/* Min(# of fetches done, 2) */
	bool		eof_reached;	/* true if last fetch reached EOF */

	/* for asynchronous execution */
	bool		async_capable;	/* engage asynchronous-capable logic? */

	/* working memory contexts */
	MemoryContext batch_cxt;	/* context holding current batch of tuples */
	MemoryContext temp_cxt;		/* context for per-tuple temporary data */

	int			fetch_size;		/* number of tuples per fetch */
} PgFdwScanState;
```

| フィールド | 保持するもの | ページ |
| --- | --- | --- |
| `query`、`retrieved_attrs`、`fetch_size` | `fdw_private` から取り出した値。実行中は変わらない | 7.1、7.2 |
| `conn`、`conn_state` | 接続と、同じ接続を使うスキャンが共有する状態 | 7.1、7.4 |
| `cursor_number`、`cursor_exists` | カーソル名 `cN` の番号と、それがリモートで開いているか | 7.1 |
| `numParams`、`param_*` | 送信パラメータの式、出力関数、文字列化した値 | 7.2 |
| `rel`、`tupdesc`、`attinmeta` | 結果行の形と入力関数。`rel` は結合などのスキャンでは `NULL` | 7.2 |
| `tuples`、`num_tuples`、`next_tuple` | 現在のバッチと、次に返す行の添字 | 7.1、7.4 |
| `fetch_ct_2`、`eof_reached` | `FETCH` の回数(2 で頭打ち)と、終端に達したか | 7.1 |
| `async_capable` | 行が尽きたときに自分で `FETCH` するか(偽)、空スロットを返すだけか(真) | 7.4 |
| `batch_cxt`、`temp_cxt` | 1 バッチ分の行の置き場と、1 行の変換ごとにリセットする作業領域 | 7.1、7.2 |

子ページを読むうえで押さえておくべき不変条件は 2 つある。

- `next_tuple < num_tuples` なら、通信せずに返せる行がある。そうでなく `eof_reached` も真なら、スキャンは終わっている。
- `tuples` の行は `batch_cxt` にあり、次の `fetch_more_data` がコンテキストごと解放する。スロットは行を所有しない。

### `PgFdwConnState`

出典: `contrib/postgres_fdw/postgres_fdw.h:PgFdwConnState`

```c
typedef struct PgFdwConnState
{
	AsyncRequest *pendingAreq;	/* pending async request */
} PgFdwConnState;
```

接続ごとに 1 つあり、`GetConnection` がそのアドレスを返す。`pendingAreq` が非 `NULL` なら、この接続には送信済みで結果を受け取っていない `FETCH` がある。設定するのは `fetch_more_data_begin`、正常系で消すのは `fetch_more_data` である。

### `AsyncRequest`

出典: `src/include/nodes/execnodes.h:AsyncRequest`

```c
typedef struct AsyncRequest
{
	PlanState  *requestor;		/* Node that wants a tuple */
	PlanState  *requestee;		/* Node from which a tuple is wanted */
	int			request_index;	/* Scratch space for requestor */
	bool		callback_pending;	/* Callback is needed */
	bool		request_complete;	/* Request complete, result valid */
	TupleTableSlot *result;		/* Result (NULL or an empty slot if no more
								 * tuples) */
} AsyncRequest;
```

親ノード(`requestor`)が子の `ForeignScan`(`requestee`)に 1 行を求める要求である。postgres_fdw は要求を処理するたびに、結果を `result` に入れて完了(`request_complete`)とするか、後で通知を受ける保留(`callback_pending`)とするかを決めて返す。`request_index` は親ノードが使う領域で、postgres_fdw は触らない。

## 主要な設計判断

- **結果はストリームではなくカーソルで受け取る。** 1 回のやり取りがバッチごとに完結するので、同じ接続を使う複数の `ForeignScan` が交互に読み進められ、ローカルのメモリに載る行もスキャンごとに 1 バッチ分で済む。引き換えに、結果を読み切るスキャンには `DECLARE`、1 回以上の `FETCH`、`CLOSE` の往復が必要になる。
- **接続は早く、カーソルは遅く。** `GetConnection` は `Begin` の時点で呼ばれるので、行が一度も要求されないノードでもリモートトランザクションは始まる。一方、カーソルの作成とパラメータの評価は最初の行の要求まで遅らせる。ネステッドループの内側に置かれ、パラメータが変わるたびに再スキャンされる場合も、同じ遅延作成の仕組みで新しい値を送り直す。
- **値はすべてテキストで、型はローカルの宣言で決まる。** パラメータの型 OID は送らず、SQL に付けた明示的なキャストに任せる。結果はローカルの列型の入力関数で読む。両サーバーで型の OID が一致している必要はない。
- **リモートの分離レベルは `REPEATABLE READ` 以上に固定する。** リモートトランザクションの開始時に決まる(`contrib/postgres_fdw/connection.c:begin_remote_xact`)。そのため、同じ接続を使う複数のスキャンの間でも、カーソルを作り直した前後でも、他のトランザクションが後からコミットした変更は見えない。代わりに、ローカルが `READ COMMITTED` でもその動作は再現できない。
- **1 接続に進行中の `FETCH` は 1 つ。** 接続へ別の文を送る前には、`pendingAreq` があれば `contrib/postgres_fdw/postgres_fdw.c:process_pending_request` で結果を先に受け取る。同期スキャンの経路でも、`GetConnection`、`create_cursor`、`pgfdw_exec_query` がこの検査をする。新しく文を送るコードを足すときも、この規則を守る必要がある。
- **非同期モードの空スロットは終端とは限らない。** `postgresIterateForeignScan` は `async_capable` が真なら、バッチが尽きただけでも空スロットを返す。終端かどうかは、呼び出し側の `contrib/postgres_fdw/postgres_fdw.c:produce_tuple_asynchronously` が `eof_reached` を見て決める。
- **変換と受け渡しの関数は更新系や `ANALYZE` と共用される。** `process_query_params` は直接更新が、`make_tuple_from_result_row` は `RETURNING` と `ANALYZE` のサンプリングが、`close_cursor` は `ANALYZE` が使う。変更するときは [8 外部テーブルの更新](8-Foreign-Table-Modification.md) と [9 統計情報とスキーマの取り込み](9-Statistics-And-Schema-Import.md) への影響も確かめること。
- **エラー時の後始末はスキャンの仕事ではない。** エラーが起きたときのカーソルや応答待ちの `FETCH` の片付けは、`connection.c` のトランザクションコールバックが担う([10 エラー処理とリソース解放](10-Error-Handling-And-Resource-Cleanup.md))。

Sources:

- `contrib/postgres_fdw/postgres_fdw.c`
- `contrib/postgres_fdw/postgres_fdw.h`
- `contrib/postgres_fdw/connection.c`
- `src/backend/executor/nodeForeignscan.c`
- `src/backend/executor/execAsync.c`
- `src/backend/executor/nodeAppend.c`
- `src/backend/executor/nodeMergeAppend.c`
- `src/backend/commands/explain.c`
- `src/include/executor/execScan.h`
- `src/include/foreign/fdwapi.h`
- `src/include/nodes/execnodes.h`
- `src/interfaces/libpq/fe-exec.c`

<sub>Generated by deepwiki-with-muse from `postgres` @ `ca27a7437`</sub>
