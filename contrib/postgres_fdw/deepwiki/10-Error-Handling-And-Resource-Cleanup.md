# エラー処理とリソース解放

<details>
<summary>関連ソースファイル</summary>

- [`contrib/postgres_fdw/connection.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/connection.c)
- [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c)
- [`contrib/postgres_fdw/postgres_fdw.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.h)
- [`src/include/libpq/libpq-be-fe-helpers.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/libpq/libpq-be-fe-helpers.h)
- [`src/include/libpq/libpq-be-fe.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/libpq/libpq-be-fe.h)
- [`src/include/utils/elog.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/utils/elog.h)
- [`src/include/utils/palloc.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/utils/palloc.h)
- [`src/interfaces/libpq/fe-connect.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/interfaces/libpq/fe-connect.c)
- [`src/interfaces/libpq/fe-exec.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/interfaces/libpq/fe-exec.c)
- [`src/backend/access/transam/xact.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/access/transam/xact.c)
- [`src/backend/commands/portalcmds.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/portalcmds.c)
- [`src/backend/executor/execUtils.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/execUtils.c)
- [`src/backend/executor/nodeForeignscan.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/nodeForeignscan.c)
- [`src/backend/storage/file/fd.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/storage/file/fd.c)
- [`src/backend/tcop/pquery.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/tcop/pquery.c)
- [`src/backend/utils/errcodes.txt`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/utils/errcodes.txt)
- [`src/backend/utils/error/elog.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/utils/error/elog.c)
- [`src/backend/utils/init/postinit.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/utils/init/postinit.c)
- [`src/backend/utils/mmgr/mcxt.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/utils/mmgr/mcxt.c)
- [`src/backend/utils/mmgr/portalmem.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/utils/mmgr/portalmem.c)

</details>

postgres_fdw は、ローカルのメモリ管理もトランザクション管理も直接は及ばない資源を扱う。libpq が `malloc` で確保する `PGresult` と `PGconn`、接続のソケット、リモートセッション上のトランザクション、カーソル、プリペアド文である。一方、PostgreSQL のエラーは `ereport(ERROR)` から非局所脱出するので、関数末尾の解放処理は実行されないことがある。このページは、処理がどこで中断しても資源が漏れず、リモートの状態が不明な接続を使い続けないようにする仕組みを、資源の種類ごとの「後始末の責任者」という観点でまとめる。要点は 3 つある。`PGresult` はメモリコンテキストのコールバックで解放する(`src/include/libpq/libpq-be-fe.h:libpqsrv_PGresult`)。確立途中の接続は `PG_TRY` で閉じる(`contrib/postgres_fdw/connection.c:connect_pg_server`)。リモートセッション上の状態は(サブ)トランザクション終了時のコールバックが片付ける(`contrib/postgres_fdw/connection.c:pgfdw_xact_callback`)。

## 責務

- **`PGresult` の自動解放**: libpq の結果をラッパーで包み、所属するメモリコンテキストのリセットまたは削除に合わせて `PQclear()` を実行する(`src/include/libpq/libpq-be-fe.h:libpqsrv_PQwrap`)。
- **接続確立中の失敗の処理**: 接続待ちの間の割り込み、接続後の認証検査や `SET` 文の失敗で、`PGconn` と外部ファイル記述子(FD)の予約を残さない(`src/include/libpq/libpq-be-fe-helpers.h:libpqsrv_connect_complete`、`contrib/postgres_fdw/connection.c:connect_pg_server`)。
- **リモートエラーの変換**: リモートの SQLSTATE、詳細、ヒント、コンテキストをローカルの `ereport()` に引き継ぐ(`contrib/postgres_fdw/connection.c:pgfdw_report_internal`)。
- **データ変換エラーの位置の報告**: リモートの値をローカルの型に変換できないとき、対象の列とテーブルをコンテキストに加える(`contrib/postgres_fdw/postgres_fdw.c:conversion_error_callback`)。
- **切れた接続の選別と再試行**: リモートトランザクションの開始時に接続断と確認できた場合だけエラーを消し、1 回だけ接続し直す(`contrib/postgres_fdw/connection.c:GetConnection`)。
- **リモートの巻き戻し**: ローカルのアボートに合わせてリモートを巻き戻し、失敗した接続を隔離または破棄する(`contrib/postgres_fdw/connection.c:pgfdw_abort_cleanup`、`contrib/postgres_fdw/connection.c:pgfdw_reset_xact_state`)。

## 処理フロー

### リモートの SQL エラーが利用者に届き、資源が片付くまで

通常の `SELECT` で、同期フェッチの `FETCH` がリモートでエラーになった場合の流れである。

```mermaid
sequenceDiagram
    participant FM as "fetch_more_data()"
    participant GR as "pgfdw_get_result()"
    participant RI as "pgfdw_report_internal()"
    participant PR as "PortalRun()"
    participant XA as "AbortTransaction()"
    participant MC as "mcxt.c"
    participant CB as "pgfdw_xact_callback()"
    participant RS as "リモートサーバー"

    FM->>FM: batch_cxt に切り替え
    FM->>RS: pgfdw_exec_query() で FETCH を送信
    RS-->>GR: エラー結果
    GR->>GR: libpqsrv_PQwrap() で batch_cxt に登録
    GR-->>FM: PGresult(PQresultStatus は PGRES_TUPLES_OK 以外)
    FM->>RI: pgfdw_report_error(res, conn, fsstate->query)
    RI->>PR: ereport(ERROR) で非局所脱出
    Note over RI: 末尾の PQclear(res) には到達しない
    PR->>PR: PG_CATCH で MarkPortalFailed()
    PR->>XA: 再送出されたエラーを受けてアボート
    XA->>MC: AtAbort_Portals() がポータル配下のコンテキストを削除
    MC->>MC: リセットコールバックが PQclear(res) を実行
    XA->>CB: XACT_EVENT_ABORT
    CB->>RS: ABORT TRANSACTION
    RS-->>CB: 成功
    CB->>CB: pgfdw_reset_xact_state() が接続を残すか判定
```

1. `fetch_more_data()` は結果を受け取る前に `batch_cxt` へ切り替える。`PGresult` はこのコンテキストに属するので、解放のために `PG_TRY` を書く必要がない。
2. `pgfdw_get_result()` は、結果が `NULL` になるまで読み切る(`src/include/libpq/libpq-be-fe-helpers.h:libpqsrv_get_result_last`)。リモートがエラーを返した時点で libpq は待機状態に戻っており、アボート時に取消要求を送らずに済む。
3. 利用者に見せる SQL は `FETCH 100 FROM c1` のような文ではなく、元のクエリ `fsstate->query` である。
4. `postgresEndForeignScan()` は呼ばれない。`src/backend/commands/portalcmds.c:PortalCleanup` は、失敗したポータルでは `ExecutorEnd()` を省略する。したがって、カーソルを閉じる `CLOSE` もプリペアド文を消す `DEALLOCATE` も、エラー時には個別に送られない。
5. ローカルのメモリが先に解放され、リモートの巻き戻しは後になる。`src/backend/access/transam/xact.c:AbortTransaction` は `AtAbort_Portals()` の後で `XACT_EVENT_ABORT` のコールバックを呼ぶ。

### 失敗した場所ごとの分岐

どこで失敗したかによって、接続の行き先が変わる。

```mermaid
flowchart TD
    A["GetConnection()"] --> B{"changing_xact_state が真?"}
    B -->|"はい"| X["pgfdw_reject_incomplete_xact_state_change() が ERROR"]
    B -->|"いいえ"| C["connect_pg_server()(接続が無い場合)"]
    C -->|"失敗"| D["libpqsrv_disconnect()、conn は NULL のまま ERROR"]
    C -->|"成功"| E["begin_remote_xact()"]
    E -->|"接続断と確認、xact_depth が 0"| F["disconnect_pg_server() と再接続を 1 回"]
    F -->|"再び失敗"| G["ERROR"]
    F -->|"成功"| H["リモート SQL の実行"]
    E -->|"その他の失敗"| G
    E -->|"成功"| H
    H -->|"リモートのエラー"| I["pgfdw_report_error()"]
    H -->|"変換エラーや割り込み"| J["ローカルの ERROR"]
    X --> M
    I --> K["pgfdw_abort_cleanup()"]
    J --> K
    G --> M
    K -->|"成功または失敗"| M["pgfdw_reset_xact_state()"]
    M -->|"PQTRANS_IDLE で健全"| N["接続を再利用"]
    M -->|"状態不明や接続断"| O["disconnect_pg_server()"]
```

図の末尾は最上位のトランザクションが終わる場合である。`conn` が `NULL` のエントリは、この判定の対象にならない。サブトランザクションのアボートでは、後始末に失敗しても接続を閉じず、`changing_xact_state` を真のまま残す。その接続は、以後は図の先頭の検査で拒否される。後始末の期限、取消の再送、並列モードは [4 リモートトランザクション管理](4-Remote-Transaction-Management.md) で扱う。

### 接続確立中の失敗

`connect_pg_server()` では、同じ `PGconn` を二重に閉じないように責任の範囲を分けている。

```mermaid
sequenceDiagram
    participant CP as "connect_pg_server()"
    participant ST as "libpqsrv_connect_params_start()"
    participant CO as "libpqsrv_connect_complete()"
    participant FD as "fd.c"
    participant PQ as "libpq"

    CP->>CP: PG_TRY、conn = NULL
    CP->>ST: キーワードと値
    ST->>FD: AcquireExternalFD()
    ST->>PQ: PQconnectStartParams()
    PQ-->>CP: start_conn
    CP->>PQ: PQsetNoticeReceiver(start_conn, ...)
    CP->>CO: start_conn
    alt 待機中に ERROR
        CO->>FD: ReleaseExternalFD()
        CO->>PQ: PQfinish(start_conn)
        CO-->>CP: PG_RE_THROW()
        CP->>CP: PG_CATCH で libpqsrv_disconnect(NULL) は何もしない
    else 復帰
        CP->>CP: conn = start_conn
        CP->>PQ: PQstatus()、認証検査、SET 文
        opt ここで ERROR
            CP->>FD: libpqsrv_disconnect(conn) から ReleaseExternalFD()
            CP->>PQ: PQfinish(conn)
        end
    end
```

`conn` への代入が `libpqsrv_connect_complete()` の**後**にあることが要点である。待機中のエラーでは `libpqsrv_connect_complete()` が自分で接続と FD を片付け、外側の `PG_CATCH` からは `conn` が `NULL` に見える。復帰後のエラーでは外側が片付ける。接続の失敗(`CONNECTION_BAD`)は `libpqsrv_connect_complete()` ではエラーにならず、`connect_pg_server()` が `PQerrorMessage()` を読んで報告する。

## 主要ファイル

| ファイル | 役割 |
|---|---|
| `src/include/libpq/libpq-be-fe.h:libpqsrv_PQwrap` | `PGresult` を現在のメモリコンテキストに結び付ける |
| `src/include/libpq/libpq-be-fe.h:libpqsrv_PQclear` | コールバックの登録を外してから `PGresult` とラッパーを解放する |
| `src/include/libpq/libpq-be-fe.h:libpqsrv_PGresultSetParent` | `PGresult` を寿命の異なるコンテキストへ移す |
| `src/include/libpq/libpq-be-fe-helpers.h:libpqsrv_connect_prepare` | 外部 FD を予約する。予約できなければエラーにする |
| `src/include/libpq/libpq-be-fe-helpers.h:libpqsrv_connect_complete` | 接続完了を待つ。待機中のエラーでは接続と予約を片付ける |
| `src/include/libpq/libpq-be-fe-helpers.h:libpqsrv_disconnect` | FD の予約を返し、`PQfinish()` を呼ぶ |
| `src/include/libpq/libpq-be-fe-helpers.h:libpqsrv_cancel` | 取消用接続を `PG_FINALLY` で必ず解放する |
| `src/include/libpq/libpq-be-fe-helpers.h:libpqsrv_notice_receiver` | リモートの `NOTICE` や `WARNING` をローカルの `LOG` として出す |
| `contrib/postgres_fdw/connection.c:pgfdw_report_internal` | リモートまたは libpq のエラーを `ereport()` に変換する |
| `contrib/postgres_fdw/connection.c:GetConnection` | 状態不明の接続を拒否し、接続断なら 1 回だけ再試行する |
| `contrib/postgres_fdw/connection.c:pgfdw_abort_cleanup` | リモートの(サブ)トランザクションを巻き戻す |
| `contrib/postgres_fdw/connection.c:pgfdw_reset_xact_state` | 最上位の終了時に、再利用できない接続を破棄する |
| `contrib/postgres_fdw/postgres_fdw.c:conversion_error_callback` | 変換エラーに列名とテーブル名を付け加える |
| `contrib/postgres_fdw/postgres_fdw.c:postgresEndForeignScan` | 正常終了時にカーソルを閉じる |
| `contrib/postgres_fdw/postgres_fdw.c:deallocate_query` | 正常終了時と、`INSERT` のバッチ行数の変更時にプリペアド文を消す |

## 公開 API / エントリポイント

エラー報告と接続の受け渡しは `contrib/postgres_fdw/postgres_fdw.h` で宣言されている。

```c
extern PGconn *GetConnection(UserMapping *user, bool will_prep_stmt,
							 PgFdwConnState **state);
extern void ReleaseConnection(PGconn *conn);
```

```c
pg_noreturn extern void pgfdw_report_error(PGresult *res, PGconn *conn,
										   const char *sql);
extern void pgfdw_report(int elevel, PGresult *res, PGconn *conn,
						 const char *sql);
```

- **`pgfdw_report_error(res, conn, sql)`**: `ERROR` 専用で、復帰しない。`res` は `NULL` でもよい。`sql` が非 `NULL` なら `remote SQL command: ...` をコンテキストに加える。
- **`pgfdw_report(elevel, res, conn, sql)`**: `ERROR` より低いレベル専用で、`Assert(elevel < ERROR)` で確かめる。復帰前に `res` を `PQclear()` するので、呼び出し元は `res` を再び使ってはならない。現在の呼び出し元は、アボート時の後始末を行う `pgfdw_exec_cleanup_query_begin()` と `pgfdw_exec_cleanup_query_end()` だけである。
- **`GetConnection(user, will_prep_stmt, state)`**: プリペアド文を作る呼び出し元は `will_prep_stmt` に `true` を渡す。この印が、エラー時に `DEALLOCATE ALL` を送るかどうかを決める。`true` を渡すのは `contrib/postgres_fdw/postgres_fdw.c:create_foreign_modify` だけである。
- **`ReleaseConnection(conn)`**: 本体は空である。エラーで呼ばれなくても何も漏れない。接続の後始末は(サブ)トランザクション単位で行われる。

`PGresult` 側のラッパー関数の契約は次のとおりである(`src/include/libpq/libpq-be-fe.h:libpqsrv_PQwrap` ほか)。

| 関数 | `NULL` を渡した場合 | メモリ不足の場合 |
|---|---|---|
| `libpqsrv_PQwrap()` | `NULL` を返す | `PGresult` を解放してから `ERROR` |
| `libpqsrv_PQclear()` | 何もしない | — |
| `libpqsrv_PGresultSetParent()` | `NULL` を返す | `ERROR`。元のラッパーは有効なまま残る |
| `libpqsrv_PQresultStatus()` | `PGRES_FATAL_ERROR` を返す | — |
| `libpqsrv_PQresultErrorField()` | `NULL` を返す | — |

## 主要データ構造

### `libpqsrv_PGresult`

出典: `src/include/libpq/libpq-be-fe.h:libpqsrv_PGresult`

```c
typedef struct libpqsrv_PGresult
{
	PGresult   *res;			/* the wrapped PGresult */
	MemoryContext ctx;			/* the MemoryContext it's attached to */
	MemoryContextCallback cb;	/* the callback that implements freeing */
} libpqsrv_PGresult;
```

- `res`: libpq が `malloc` で確保した本物の `PGresult`。メモリコンテキストの管理下にはない。
- `ctx`: ラッパー自身を確保したコンテキスト。`libpqsrv_PQwrap()` が呼ばれた時点の `CurrentMemoryContext` である。
- `cb`: `func` に `PQclear`、`arg` に `res` を設定したコールバック。

不変条件は「ラッパーが存在する間、`cb` は `ctx` に登録されている」ことである。`libpqsrv_PQclear()` は、登録の解除、`PQclear()`、`pfree()` の順に進むので、明示的に解放した結果がコンテキストの削除時に再び解放されることはない。コールバックの構造体はラッパーの中、つまり `ctx` の中にあるが、`src/backend/utils/mmgr/mcxt.c:MemoryContextResetOnly` と `src/backend/utils/mmgr/mcxt.c:MemoryContextDeleteOnly` はメモリを解放する前にコールバックを呼ぶため、解放済みの領域を参照することはない。

ヘッダーの末尾に次のような再定義が並ぶ。

```c
#define PGresult libpqsrv_PGresult
#define PQclear libpqsrv_PQclear
#define PQgetResult libpqsrv_PQgetResult
#define PQresultStatus libpqsrv_PQresultStatus
```

`postgres_fdw.h` がこのヘッダーを取り込むので、拡張のコードに現れる `PGresult` はラッパーを指す。構造体の `res` が本物の `PGresult` を指せるのは、再定義がファイルの末尾にあるためである。例外は `libpqsrv_notice_receiver()` で、libpq から本物の `PGresult` を直接受け取るため、定義の前後だけ `PGresult` と `PQresultErrorMessage` のマクロを外している。

### `MemoryContextCallback`

出典: `src/include/utils/palloc.h:MemoryContextCallback`

```c
typedef struct MemoryContextCallback
{
	MemoryContextCallbackFunction func; /* function to call */
	void	   *arg;			/* argument to pass it */
	struct MemoryContextCallback *next; /* next in list of callbacks */
} MemoryContextCallback;
```

`next` はコンテキストごとの単方向リストを作る。新しい登録は先頭に入り、呼び出しは登録と逆の順になる。`src/backend/utils/mmgr/mcxt.c:MemoryContextCallResetCallbacks` は呼ぶ前にリストから外すので、同じコールバックが 2 回実行されることはない。

### `ConnCacheEntry`

出典: `contrib/postgres_fdw/connection.c:ConnCacheEntry`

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

エラー処理に関わるのは次のフィールドである。

| フィールド | エラー処理での意味 |
|---|---|
| `conn` | `NULL` なら後始末の対象外。接続に失敗したエントリは `NULL` のまま残り、次の `GetConnection()` でやり直せる |
| `xact_depth` | 0 より大きければ、アボート時にリモートの巻き戻しが必要である |
| `changing_xact_state` | 状態を変えるコマンドを送る前に立て、成功を確かめてから下ろす。真のまま残れば、リモートの状態は不明である |
| `have_prep_stmt` | このトランザクションでプリペアド文を作る呼び出し元があったことを示す |
| `have_error` | (サブ)トランザクションのアボートがあったことを示す。`have_prep_stmt` と両方真なら、最上位の終了時に `DEALLOCATE ALL` を送る |
| `state.pendingAreq` | 結果を受け取っていない非同期フェッチ。アボートの後始末が消す |

`changing_xact_state` は、try/catch に頼らずに中断を検出する仕組みである。途中で非局所脱出が起きるとフラグを下ろす行に到達しないので、「真のまま」という事実だけで中断したことが分かる。

### `ConversionLocation`

出典: `contrib/postgres_fdw/postgres_fdw.c:ConversionLocation`

```c
typedef struct ConversionLocation
{
	AttrNumber	cur_attno;		/* attribute number being processed, or 0 */
	Relation	rel;			/* foreign table being processed, or NULL */
	ForeignScanState *fsstate;	/* plan node being processed, or NULL */
} ConversionLocation;
```

`contrib/postgres_fdw/postgres_fdw.c:make_tuple_from_result_row` がスタック上に置き、列を処理するたびに `cur_attno` を更新する。`rel` と `fsstate` の両方が `NULL` になることはない。結合の結果では `rel` が `NULL`、`ANALYZE` と行単位の更新の `RETURNING` では `fsstate` が `NULL` になる。

## 内部構造

### 資源ごとの後始末の責任者

| 資源 | 正常時の解放 | エラー時の解放 |
|---|---|---|
| `PGresult` | 呼び出し元の `PQclear()` | 所属コンテキストのリセットまたは削除 |
| 確立中の `PGconn` | — | `libpqsrv_connect_complete()` または `connect_pg_server()` の `PG_CATCH` |
| 確立済みの `PGconn` | 原則としてキャッシュに残す | `pgfdw_reset_xact_state()` が状態を見て残すか破棄する |
| 外部 FD の予約 | `libpqsrv_disconnect()` | `PGconn` と同じ経路で返す |
| 取消用の `PGcancelConn` | `libpqsrv_cancel()` の `PG_FINALLY` | 同じ |
| リモートのカーソル | `close_cursor()`、再スキャン時の `CLOSE` | 個別には閉じず、リモートの(サブ)トランザクションの巻き戻しに任せる |
| リモートのプリペアド文 | `deallocate_query()` の `DEALLOCATE` | 最上位の終了時の `DEALLOCATE ALL` |
| タプルや変換用の作業領域 | `batch_cxt` と `temp_cxt` のリセット | 親の `es_query_cxt` ごと削除(スキャンと更新の場合) |
| 送信用に変えた GUC | `reset_transmission_modes()` | `src/backend/access/transam/xact.c:AbortTransaction` などが呼ぶ `AtEOXact_GUC(false, ...)` |

カーソルとプリペアド文の扱いが違うのは、プリペアド文がトランザクションの終了では消えないからである。`contrib/postgres_fdw/connection.c:GetConnection` の前のコメントは、エラー時でも自動では消えないため、手動の後始末を促すフラグが必要だと説明している。

拡張の C ファイルで `PG_TRY` を使うのは `connection.c` の 2 か所だけである。接続の確立を守る `connect_pg_server()` と、再試行を判断する `GetConnection()` で、`postgres_fdw.c` には 1 つもない。残りはメモリコンテキストとトランザクションのコールバックに任せている。

### `PGresult` を包む手順

`src/include/libpq/libpq-be-fe.h:libpqsrv_PQwrap` の中心部は次のとおりである。

```c
	bres = (libpqsrv_PGresult *)
		MemoryContextAllocExtended(ctx,
								   sizeof(libpqsrv_PGresult),
								   MCXT_ALLOC_NO_OOM);
	/* If we failed to allocate a wrapper, free the PGresult before failing */
	if (bres == NULL)
	{
		PQclear(res);
		ereport(ERROR,
				(errcode(ERRCODE_OUT_OF_MEMORY),
				 errmsg("out of memory")));
	}
```

`MCXT_ALLOC_NO_OOM` を付けるのは、確保に失敗したときに自分で `PQclear()` を呼ぶ機会を得るためである。通常の確保関数がここで `ERROR` を投げると、まだどこにも登録されていない `PGresult` が漏れる。続くコールバックの登録は失敗しない(`src/backend/utils/mmgr/mcxt.c:MemoryContextRegisterResetCallback` のコメント)。

### 結果をどのコンテキストで受け取るか

解放が自動になる代わりに、受け取る時点のコンテキストが寿命を決める。

- **スキャンのバッチ**: `fetch_more_data()` は `batch_cxt` をリセットしてから切り替え、その中で受け取る。変換後の `HeapTuple` も同じコンテキストに置く。`PGresult` 自体は変換が終わると明示的に解放し、次のバッチまで残さない。
- **直接更新の結果**: `src/backend/executor/nodeForeignscan.c:ForeignNext` は、FDW のコールバックをタプルごとの短命なコンテキストで呼ぶ。`RETURNING` の行は複数回の呼び出しにわたって読むので、そのままでは次のサイクルで結果が消える。そこで `contrib/postgres_fdw/postgres_fdw.c:execute_dml_stmt` が、成否を確かめた後で移し替える。

```c
	dmstate->result = libpqsrv_PGresultSetParent(dmstate->result,
												 GetMemoryChunkContext(dmstate));
```

移動先は `dmstate` のあるコンテキストである。正常終了時は `postgresEndDirectModify()` が `PQclear()` を呼び、エラー時はそのコンテキストの削除に任せる。`libpqsrv_PGresultSetParent()` は、新しいラッパーを登録し終えてから古い登録を外す。途中の確保に失敗しても古い登録が残っており、`PGresult` は漏れない。

- **統計の取り込み**: `contrib/postgres_fdw/postgres_fdw.c:postgresImportForeignStatistics` は 2 つの結果を `RemoteStatsResults` に保持し、取得に失敗して `false` を返す場合も最後に両方を `PQclear()` する。未取得の側は `NULL` なので何も起きない。

### リモートエラーの写し方

`contrib/postgres_fdw/connection.c:pgfdw_report_internal` は、エラーのフィールドを取り出して 1 回の `ereport()` にまとめる。

```c
	if (diag_sqlstate)
		sqlstate = MAKE_SQLSTATE(diag_sqlstate[0],
								 diag_sqlstate[1],
								 diag_sqlstate[2],
								 diag_sqlstate[3],
								 diag_sqlstate[4]);
	else
		sqlstate = ERRCODE_CONNECTION_FAILURE;

	/*
	 * If we don't get a message from the PGresult, try the PGconn.  This is
	 * needed because for connection-level failures, PQgetResult may just
	 * return NULL, not a PGresult at all.
	 */
	if (message_primary == NULL)
		message_primary = pchomp(PQerrorMessage(conn));
```

リモートの SQLSTATE をそのまま使うので、ローカルの例外処理は、リモートの一意制約違反などをローカルの場合と同じコードで捕捉できる。引き継ぐのは SQLSTATE、主メッセージ、詳細、ヒント、コンテキストだけで、制約名やテーブル名などの診断フィールドは写さない。

送信の失敗も同じ関数で扱える。`contrib/postgres_fdw/connection.c:pgfdw_exec_query` は `PQsendQuery()` に失敗すると `NULL` を返す。`PQresultStatus(NULL)` は `PGRES_FATAL_ERROR` なので、呼び出し元の通常の検査がそのまま失敗と判定し、`pgfdw_report_error(NULL, ...)` が `PQerrorMessage(conn)` の内容を報告する。

### postgres_fdw 側で決まる SQLSTATE

| SQLSTATE | 定数 | 発生する状況 |
|---|---|---|
| `08001` | `ERRCODE_SQLCLIENT_UNABLE_TO_ESTABLISH_SQLCONNECTION` | 接続の失敗(`could not connect to server "..."`)、外部 FD の枠の不足(`could not establish connection`) |
| `08006` | `ERRCODE_CONNECTION_FAILURE` | SQLSTATE を持たない libpq 由来のエラー全般、取消要求に関する警告 |
| `08000` | `ERRCODE_CONNECTION_EXCEPTION` | 状態が不明な接続の利用(`cannot be used due to abort cleanup failure`) |
| `2F003` | `ERRCODE_S_R_E_PROHIBITED_SQL_STATEMENT_ATTEMPTED` | 非スーパーユーザーの認証要件の違反 |
| `42501` | `ERRCODE_INSUFFICIENT_PRIVILEGE` | 許可リストにない接続オプション |
| `0A000` | `ERRCODE_FEATURE_NOT_SUPPORTED` | 外部テーブルを使ったトランザクションの `PREPARE TRANSACTION` |

`elog(ERROR, ...)` で報告されるものは内部エラーの扱いになる(`src/backend/utils/error/elog.c:errstart` の既定値)。リモートの応答の形が想定と違う場合がこれに当たり、`remote query result does not match the foreign table` や `could not interpret EXPLAIN output: "..."` などがある。

### 変換エラーのコンテキスト

`make_tuple_from_result_row()` は、列の変換ループの間だけ `error_context_stack` に `conversion_error_callback()` を積む。エラーが起きると、コールバックは次の順でメッセージを選ぶ。

| 状況 | 付け加えるコンテキスト |
|---|---|
| 行全体への参照 | `whole-row reference to foreign table "..."` |
| テーブル名と列名が分かる | `column "..." of foreign table "..."` |
| 上記以外(結合の対象リストにある式など) | `processing expression at position N in select list` |

コールバックは失敗したトランザクションの中で動くため、カタログを検索しない。スキャンノードがあれば範囲テーブルの別名(`rte->eref`)を、なければ `Relation` の情報を使う。別名を優先するのは、単純なスキャンと結合とで表示をそろえるためである。

`error_context_stack` はスタック上の `errcallback` を指すが、エラー時に元へ戻すコードは要らない。`src/include/utils/elog.h:PG_CATCH` が、`PG_TRY` の時点の値に復元するからである。

### リモートの通知

`libpqsrv_notice_receiver()` を設定するのは `PQsetNoticeReceiver()` で、`PQconnectStartParams()` の直後、接続完了を待つ前である。このため、接続の途中で届いた通知も対象になる。出力は `received message via remote connection: ...` という形の `LOG` で、ローカルの文とコンテキストは付けない。リモートの `WARNING` がローカルの `WARNING` になるわけではない。

## エッジケースと不変条件

- **再試行のためにエラーを消すのは 1 か所だけである。** `GetConnection()` の `PG_CATCH` は、SQLSTATE が `ERRCODE_CONNECTION_FAILURE`、`PQstatus()` が `CONNECTION_BAD`、`xact_depth` が 0 の 3 つがそろった場合だけ `FlushErrorState()` を呼ぶ。1 つでも欠ければ再送出する。リモートトランザクションが開いた後の接続断は、再接続ではなくアボートで終わる。判定の理由は [3 接続管理](3-Connection-Management.md) を参照。
- **エラー情報は別のコンテキストに写してから調べる。** `src/backend/utils/error/elog.c:CopyErrorData` は `ErrorContext` の中では使えない(`Assert` がある)。`GetConnection()` は入口で `CurrentMemoryContext` を `ccxt` に保存し、`PG_CATCH` の冒頭でそこへ戻ってから呼ぶ。再送出する場合は、元のコンテキストに戻してから `PG_RE_THROW()` する。
- **再接続すれば古いフラグは残らない。** `begin_remote_xact()` は `START TRANSACTION` を送る前に `changing_xact_state` を立てるので、再試行に入る時点では真のままである。`contrib/postgres_fdw/connection.c:make_new_connection` が接続前にすべての一時的なフィールドを初期化するため、新しい接続がこのフラグで拒否されることはない。
- **`PQconnectStartParams()` が `NULL` を返しても FD の予約は残らない。** `PQsetNoticeReceiver()` は `NULL` に対して何もせず、`libpqsrv_connect_complete()` が予約だけを返す。`libpqsrv_disconnect(NULL)` は予約を返さないので、この処理を省くと予約が 1 つ漏れる。
- **外部 FD の上限は `max_safe_fds / 3` である。** `src/backend/storage/file/fd.c:AcquireExternalFD` は、予約済みの数がこれに達していると失敗し、`libpqsrv_connect_prepare()` が `08001` のエラーにする。枠は接続ごとに 1 つで、接続が閉じるまで占有される。取消用の接続はこの枠に計上されない。
- **アボート中の後始末は、原則 `WARNING` にとどめる。** `contrib/postgres_fdw/connection.c:pgfdw_exec_cleanup_query` のコメントは、`ERROR` を投げてもただちに大きな問題にはならないが、エラーの再帰に陥ると接続を閉じることになり、サブトランザクションを使っていても最上位まで失敗する、と説明している。`src/backend/utils/error/elog.c:in_error_recursion_trouble` が真なら、リモートには何も送らずに `changing_xact_state` を立てて諦める。
- **`ERROR` にしないなら `have_error` を立てる責任がある。** `pgfdw_report_error()` の前のコメントが定める規則である。`pgfdw_report()` を呼ぶ経路はすべてアボートの後始末の中にあり、`pgfdw_abort_cleanup()` と `pgfdw_abort_cleanup_begin()` が最初に `have_error` を立てるので、この規則は守られている。
- **`pendingAreq` は後始末で参照してはならない。** 指している `AsyncRequest` は中断したクエリのメモリにあり、アボートのコールバックが動く時点では、`AtAbort_Portals()` によってすでに解放されている場合がある。`pgfdw_abort_cleanup()` は `NULL` かどうかだけを調べ、中身を読まずに `memset()` で消す。
- **変換エラーは接続を壊さない。** 変換の前に、`FETCH` の結果はすでに読み切られている。libpq は次のコマンドを受け付ける状態なので、取消要求なしで `ABORT TRANSACTION` を送れ、接続も再利用できる。
- **結果待ちの割り込みは接続を「実行中」のまま残す。** `src/include/libpq/libpq-be-fe-helpers.h:libpqsrv_get_result` の `CHECK_FOR_INTERRUPTS()` から抜けると、`src/interfaces/libpq/fe-connect.c:PQtransactionStatus` は `PQTRANS_ACTIVE` を返す。アボートの後始末は、先に取消要求を送って結果を読み捨てる。取消と各後始末コマンドの期限はそれぞれ 30 秒(`contrib/postgres_fdw/connection.c:CONNECTION_CLEANUP_TIMEOUT`)で、超えれば接続は死んだとみなす。
- **プリペアド文の破棄の失敗は、コミットを妨げない。** コミット時の `DEALLOCATE ALL` は `COMMIT TRANSACTION` の成功後に送られ、リモートが返したエラーは無視される。消し損ねても、`contrib/postgres_fdw/connection.c:GetPrepStmtNumber` はセッション中に番号を戻さないので、名前は衝突しない。対照的に、カーソル番号 `cursor_number` は最上位の終了時に 0 へ戻る。
- **`libpqsrv_cancel()` は少量のメモリを漏らす。** libpq のエラーを報告するときの文字列は解放されないため、短命なコンテキストで呼ぶ必要がある。postgres_fdw が呼ぶのはアボートのコールバックの中で、そこでは通常 `TransactionAbortContext` が現在のコンテキストになっている(`src/backend/access/transam/xact.c:AtAbort_Memory`)。これは後始末の最後にリセットされる。
- **バックエンドの終了時に接続を明示的に閉じる処理はない。** 拡張は `before_shmem_exit()` などのフックを登録していない。トランザクションの途中で終了する場合は、コアの `src/backend/utils/init/postinit.c:ShutdownPostgres` が `AbortOutOfAnyTransaction()` を呼び、その中で通常のアボートのコールバックが動く。待機中のキャッシュ済み接続は、`PQfinish()` を経ずにプロセスの終了とともに失われる。

応答を受け取れなかったコミットや、一部のサーバーだけでコミットが済んだ場合の扱いは [4 リモートトランザクション管理](4-Remote-Transaction-Management.md)、非同期フェッチの状態遷移は [7 外部スキャンの実行](7-Foreign-Scan-Execution.md)、更新系の正常終了処理は [8 外部テーブルの更新](8-Foreign-Table-Modification.md)、統計を取り込めない場合の扱いは [9 統計情報とスキーマの取り込み](9-Statistics-And-Schema-Import.md) を参照。

Sources:

- `contrib/postgres_fdw/connection.c`
- `contrib/postgres_fdw/postgres_fdw.c`
- `contrib/postgres_fdw/postgres_fdw.h`
- `src/include/libpq/libpq-be-fe-helpers.h`
- `src/include/libpq/libpq-be-fe.h`
- `src/include/utils/elog.h`
- `src/include/utils/palloc.h`
- `src/interfaces/libpq/fe-connect.c`
- `src/interfaces/libpq/fe-exec.c`
- `src/backend/access/transam/xact.c`
- `src/backend/commands/portalcmds.c`
- `src/backend/executor/execUtils.c`
- `src/backend/executor/nodeForeignscan.c`
- `src/backend/storage/file/fd.c`
- `src/backend/tcop/pquery.c`
- `src/backend/utils/errcodes.txt`
- `src/backend/utils/error/elog.c`
- `src/backend/utils/init/postinit.c`
- `src/backend/utils/mmgr/mcxt.c`
- `src/backend/utils/mmgr/portalmem.c`

<sub>Generated by deepwiki-with-muse from `postgres` @ `ca27a7437`</sub>
