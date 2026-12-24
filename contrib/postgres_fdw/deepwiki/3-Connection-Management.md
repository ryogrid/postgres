# 接続管理

<details>
<summary>関連ソースファイル</summary>

- [`contrib/postgres_fdw/connection.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/connection.c)
- [`contrib/postgres_fdw/option.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/option.c)
- [`contrib/postgres_fdw/postgres_fdw.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.h)
- [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c)
- [`contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql)
- [`doc/src/sgml/postgres-fdw.sgml`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/doc/src/sgml/postgres-fdw.sgml)
- [`src/include/libpq/libpq-be-fe-helpers.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/libpq/libpq-be-fe-helpers.h)
- [`src/include/foreign/foreign.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/foreign/foreign.h)
- [`src/backend/foreign/foreign.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/foreign/foreign.c)
- [`src/backend/replication/libpqwalreceiver/libpqwalreceiver.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/replication/libpqwalreceiver/libpqwalreceiver.c)

</details>

接続管理は、ローカルのユーザーマッピングをリモートサーバーへの libpq 接続(`PGconn`)に対応付け、その接続を使い回し、安全に閉じるまでを受け持つサブシステムである。実装の中心は `contrib/postgres_fdw/connection.c` で、オプションの選別と `application_name` の展開を `contrib/postgres_fdw/option.c` が、割り込みに応答できる接続と結果待ちを `src/include/libpq/libpq-be-fe-helpers.h` のインライン関数が補う。

主な入口は `contrib/postgres_fdw/connection.c:GetConnection` である。スキャン、更新、リモート見積もり、`ANALYZE`、スキーマ取り込みなどの処理が `UserMapping` を渡すと、現在のローカル(サブ)トランザクションと同じ深さまでリモートトランザクションを開いた `PGconn *` が返る。呼び出し元はその接続に対して `contrib/postgres_fdw/connection.c:pgfdw_exec_query` などで SQL を送り、`PGresult` を受け取る。接続を閉じるのは呼び出し元ではなく、主にトランザクション終了、カタログ変更、SQL 関数のいずれかを契機に動く `connection.c` 側の処理である。これとは別に、サブスクリプション向けに接続文字列だけを返す入口 `contrib/postgres_fdw/connection.c:postgres_fdw_connection` もある。

## コンポーネント

- **[3.1 接続キャッシュの取得・無効化・切断](3-Connection-Management/3.1-Connection-Cache-Lifecycle.md)**: `GetConnection` が `ConnectionHash` から接続を引き当てる手順、切れた接続の張り直し、`pgfdw_inval_callback` による無効化、`pgfdw_reset_xact_state` による破棄判定。
- **[3.2 接続パラメータの構築と application_name・リモートセッション初期化](3-Connection-Management/3.2-Connection-Parameters-And-Session-Setup.md)**: `construct_connection_params` が作るキーワード/値の配列とその優先順位、`process_pgfdw_appname` のエスケープ展開、`configure_remote_session` が送る `SET` 文。
- **[3.3 接続時の認証検査と SCRAM パススルー](3-Connection-Management/3.3-Authentication-Checks-And-SCRAM-Pass-Through.md)**: 接続前の `check_conn_params` と接続後の `pgfdw_security_check`、クライアントのログイン時に得た SCRAM 鍵をリモート認証に使う仕組み。
- **[3.4 接続の監視と切断を行う SQL 関数](3-Connection-Management/3.4-Connection-SQL-Functions.md)**: `postgres_fdw_get_connections`、`postgres_fdw_disconnect`、`postgres_fdw_disconnect_all` の仕様と、`pgfdw_conn_check` による切断検知。
- **[3.5 サブスクリプション向け接続文字列の提供](3-Connection-Management/3.5-Subscription-Connection-Support.md)**: `CREATE SUBSCRIPTION ... SERVER` から呼ばれる `postgres_fdw_connection` と、コア側の `ForeignServerConnectionString` との分担。
- **[3.6 リモートクエリの送信・結果待ちと待機イベント](3-Connection-Management/3.6-Query-Execution-And-Wait-Events.md)**: `pgfdw_exec_query`、`pgfdw_get_result`、`do_sql_command` の送受信経路、リモートエラーの変換、`PostgresFdwConnect` など 3 つの待機イベント。

## サブシステム図

```mermaid
flowchart TD
    PF["postgres_fdw.c (スキャン、更新、見積もり、ANALYZE)"]
    FN["foreign.c: GetUserMapping()"]
    subgraph CN["connection.c"]
        GC["GetConnection()"]
        CH["ConnectionHash (ConnCacheEntry)"]
        CS["connect_pg_server()"]
        CP["construct_connection_params() / check_conn_params()"]
        SC["pgfdw_security_check()"]
        RS["configure_remote_session()"]
        BX["begin_remote_xact()"]
        QX["pgfdw_exec_query() / do_sql_command()"]
        XC["pgfdw_xact_callback() / pgfdw_subxact_callback()"]
        IV["pgfdw_inval_callback()"]
        SF["postgres_fdw_get_connections() / postgres_fdw_disconnect()"]
        PC["postgres_fdw_connection()"]
    end
    OP["option.c: ExtractConnectionOptions() / process_pgfdw_appname()"]
    HL["libpq-be-fe-helpers.h: libpqsrv_*()"]
    FC["foreign.c: ForeignServerConnectionString()"]
    WR["libpqwalreceiver.c: libpqrcv_connect()"]

    PF -->|"実行ユーザーとサーバー"| FN
    PF -->|"UserMapping"| GC
    GC -->|"umid で検索、作成"| CH
    GC -->|"conn が NULL"| CS
    CS --> CP
    CP --> OP
    CS -->|"接続を開始、完了待ち"| HL
    CS --> SC
    CS --> RS
    RS --> QX
    GC --> BX
    BX --> QX
    PF -->|"SQL"| QX
    QX --> HL
    XC -->|"状態の更新、終了時の破棄判定"| CH
    XC -->|"COMMIT など"| QX
    IV -->|"切断または invalidated"| CH
    SF -->|"一覧、切断"| CH
    FC -->|"userid と serverid"| PC
    PC --> CP
    FC -->|"接続文字列"| WR
```

- `postgres_fdw.c` から `GetConnection` に入る経路が外部テーブル用、`ForeignServerConnectionString` から始まる経路がサブスクリプション用である。両者は `construct_connection_params` 以下のパラメータ構築を共有するが、後者は自分では接続せず、`ConnectionHash` を使わない。
- `pgfdw_xact_callback` と `pgfdw_subxact_callback` はトランザクション管理の入口でもある。送る SQL とその順序は [4 リモートトランザクション管理](4-Remote-Transaction-Management.md) で扱う。
- `connect_pg_server` に渡るオプションが DDL の時点でどう検証されるかは [2 拡張の構成とオプション](2-Extension-Structure.md) を参照。

## データフロー

次の図は、同じセッションで外部テーブルを 2 つのトランザクションから順に参照したときの流れである。1 回目は接続を張り、2 回目は使い回す。

```mermaid
sequenceDiagram
    participant PF as "postgres_fdw.c"
    participant GC as "GetConnection()"
    participant CE as "ConnCacheEntry"
    participant CS as "connect_pg_server()"
    participant XC as "pgfdw_xact_callback()"
    participant RS as "リモートサーバー"
    PF->>GC: UserMapping
    GC->>CE: umid で検索, 無ければ conn = NULL で作成
    GC->>CS: make_new_connection() 経由
    CS->>CS: パラメータ構築と接続前の検査
    CS->>RS: 接続を確立
    CS->>CS: pgfdw_security_check()
    CS->>RS: SET search_path などを送信
    CS-->>CE: conn に代入
    GC->>RS: START TRANSACTION
    GC-->>PF: PGconn と PgFdwConnState
    PF->>RS: DECLARE CURSOR, FETCH
    RS-->>PF: PGresult
    XC->>RS: PRE_COMMIT で COMMIT TRANSACTION
    XC->>CE: xact_depth = 0, 破棄条件に当たらなければ conn を残す
    Note over PF,CE: 次のトランザクション
    PF->>GC: 同じ umid の UserMapping
    GC->>RS: START TRANSACTION (接続の生死の確認を兼ねる)
    alt 接続が切れていた
        GC->>CS: 切断して一度だけ張り直す
        GC->>RS: START TRANSACTION
    end
    GC-->>PF: PGconn
```

1. **ユーザーマッピングの決定**: `contrib/postgres_fdw/postgres_fdw.c:postgresBeginForeignScan` などの呼び出し元が `src/backend/foreign/foreign.c:GetUserMapping` を呼ぶ。ユーザー個別のマッピングが無ければ PUBLIC のマッピングに切り替わり、どちらも無ければエラーになる。
2. **キャッシュの検索**: `contrib/postgres_fdw/connection.c:GetConnection` が `UserMapping.umid` をキーに `ConnectionHash` を引く。ハッシュ表とコールバックは、セッションで最初にこの関数が呼ばれたときに用意される。
3. **接続の確立**: `conn` が `NULL` なら `contrib/postgres_fdw/connection.c:make_new_connection` が `contrib/postgres_fdw/connection.c:connect_pg_server` を呼ぶ。処理順は、パラメータ構築(`contrib/postgres_fdw/connection.c:construct_connection_params`、末尾で `check_conn_params`)、オプション名の許可リスト検査(`libpqsrv_is_valid_proxy_option`)、接続(`src/include/libpq/libpq-be-fe-helpers.h:libpqsrv_connect_params_start` と `src/include/libpq/libpq-be-fe-helpers.h:libpqsrv_connect_complete`)、接続後の検査(`contrib/postgres_fdw/connection.c:pgfdw_security_check`)、`SET` 文の送信(`contrib/postgres_fdw/connection.c:configure_remote_session`)である。
4. **リモートトランザクションの開始**: `contrib/postgres_fdw/connection.c:begin_remote_xact` が `START TRANSACTION` と、ローカルの深さに合わせた `SAVEPOINT` を送る。すでに同じ深さまで開いていれば、通常は何も送らない。
5. **クエリの実行**: 呼び出し元が `contrib/postgres_fdw/connection.c:pgfdw_exec_query` を呼ぶか、`PQsendQueryParams` などと `contrib/postgres_fdw/connection.c:pgfdw_get_result` を組み合わせて使う。どちらも待機は `src/include/libpq/libpq-be-fe-helpers.h:libpqsrv_get_result` に行き着く。
6. **トランザクション終了**: `contrib/postgres_fdw/connection.c:pgfdw_xact_callback` がリモートトランザクションを閉じ、`contrib/postgres_fdw/connection.c:pgfdw_reset_xact_state` が接続を残すか捨てるかを決める。既定では残る。
7. **トランザクション終了以外の切断**: `contrib/postgres_fdw/connection.c:pgfdw_inval_callback` は `pg_foreign_server` か `pg_user_mapping` の変更を受けて、`contrib/postgres_fdw/connection.c:disconnect_cached_connections` は SQL 関数から呼ばれて接続を閉じる。どちらも使用中の接続は閉じない。前者は `invalidated` を立ててトランザクション終了時の破棄に回し、後者は WARNING を出すだけである。

サブスクリプションの場合は手順が異なる。`src/backend/foreign/foreign.c:ForeignServerConnectionString` が外部データラッパーに登録された関数として `postgres_fdw_connection` を呼び、返された接続文字列を使ってコアの `src/backend/replication/libpqwalreceiver/libpqwalreceiver.c:libpqrcv_connect` が接続する。

## 共有データ型

### `UserMapping` と `ForeignServer`

このサブシステムへの入力である。出典は `src/include/foreign/foreign.h:ForeignServer` と `src/include/foreign/foreign.h:UserMapping`。

```c
typedef struct ForeignServer
{
	Oid			serverid;		/* server Oid */
	Oid			fdwid;			/* foreign-data wrapper */
	Oid			owner;			/* server owner user Oid */
	char	   *servername;		/* name of the server */
	char	   *servertype;		/* server type, optional */
	char	   *serverversion;	/* server version, optional */
	List	   *options;		/* srvoptions as DefElem list */
} ForeignServer;

typedef struct UserMapping
{
	Oid			umid;			/* Oid of user mapping */
	Oid			userid;			/* local user Oid */
	Oid			serverid;		/* server Oid */
	List	   *options;		/* useoptions as DefElem list */
} UserMapping;
```

- `umid`: 接続キャッシュのキー。PUBLIC のマッピングを使うユーザーどうしでは同じ値になる。
- `userid`: マッピングを引いたローカルユーザーの OID。PUBLIC のマッピングに切り替わった場合も、`InvalidOid` ではなく呼び出し時のユーザーが入る。認証検査は、このユーザーがスーパーユーザーかどうかを見る。
- `serverid`: `make_new_connection` が `ForeignServer` を引くのに使う。
- `options`: サーバー側とマッピング側の両方が接続パラメータの材料になる。`keep_connections` や `password_required` のような postgres_fdw 固有の設定も同じリストに入っている。

### `ConnCacheEntry`

接続 1 本分の状態で、`connection.c` の各コンポーネントが共有する。出典は `contrib/postgres_fdw/connection.c:ConnCacheEntry`。

```c
typedef Oid ConnCacheKey;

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

子ページを読む前に押さえておきたいフィールドは次のとおりである。

- `conn`: `NULL` なら「接続なし」で、`key` 以外のフィールドは意味を持たない。切断してもエントリは残り、`conn` だけが `NULL` に戻る。
- `xact_depth`: リモートで開いている(サブ)トランザクションの深さ。0 より大きければ「使用中」であり、トップレベルのトランザクションが終わるまで接続を閉じられない。
- `changing_xact_state`: トランザクション制御コマンドの送信前に立て、成功後に下ろす。残っていればリモートの状態が不明であることを示し、`GetConnection` はその接続の使用をエラーで拒否する。
- `invalidated`: 使用中に定義が変更され、トランザクション終了時に閉じるべき接続であることを示す。
- `server_hashvalue` / `mapping_hashvalue`: 無効化メッセージと照合し、関係する接続だけを対象にするための値。

トランザクション関連の残りのフィールドは [4 リモートトランザクション管理](4-Remote-Transaction-Management.md)、全フィールドの一覧は [3.1](3-Connection-Management/3.1-Connection-Cache-Lifecycle.md) を参照。

### `PgFdwConnState`

`GetConnection` が第 3 引数で呼び出し元に渡す、接続ごとの付加状態である。出典は `contrib/postgres_fdw/postgres_fdw.h:PgFdwConnState`。

```c
typedef struct PgFdwConnState
{
	AsyncRequest *pendingAreq;	/* pending async request */
} PgFdwConnState;
```

- `pendingAreq`: この接続に `FETCH` を送信済みで、結果をまだ受け取っていない非同期リクエスト。`ConnCacheEntry.state` に埋め込まれているため、同じ接続を使うすべてのスキャンと更新から見える。別のクエリを送る側は、先に `process_pending_request` でこれを片付ける。非同期実行の全体は [7 外部スキャンの実行](7-Foreign-Scan-Execution.md) で扱う。

## 主要な設計判断

- **接続はユーザーマッピングごとに 1 本である。** 1 つのクエリが同じマッピングで何度スキャンを行っても、同じ接続と同じリモートスナップショットを使う。代わりに、1 本の接続では一度に 1 つのコマンドしか実行できず、`pendingAreq` の調停が必要になる。
- **PUBLIC のマッピングは接続も共有させる。** キーがマッピングの OID なので、同じセッション内で異なるロールが 1 本の接続を使うことがある。認証検査は接続を張るときにしか行われず、使い回しの際に再検査はない([3.3](3-Connection-Management/3.3-Authentication-Checks-And-SCRAM-Pass-Through.md))。
- **参照カウントは無い。** `contrib/postgres_fdw/connection.c:ReleaseConnection` は空の関数であり、接続の後始末はすべて(サブ)トランザクション単位で行われる。
- **使用中の接続は張り直さない。** 張り直せばスナップショットが変わり、済んだ書き込みも失われる。そのため再接続は `xact_depth` が 0 の場合に一度だけ試み、状態が不明になった接続はトランザクション全体をアボートさせる。
- **生死の確認に専用の問い合わせを使わない。** `begin_remote_xact` が送る `START TRANSACTION` の成否で判断するので、正常時に余分な往復は生じない。
- **資格情報の検査は接続の前後に 2 回ある。** 接続前は「非スーパーユーザーの資格情報が渡されているか」、接続後は「それが実際に使われたか」を見る。目的は、非スーパーユーザーが PostgreSQL サーバーの OS ユーザーの `.pgpass` や信頼関係を使って接続するのを防ぐことである。
- **結果待ちはラッチとソケットを同時に待つ。** `PQexec` の代わりに `PQsendQuery` と `libpqsrv_get_result_last` を使い、応答を待つ間もキャンセルや終了の要求に応じる。例外として、送信そのものはブロッキングであり、`pgfdw_exec_query` のコメントはその間に割り込みを処理できないことを認めている。
- **キャッシュはバックエンドごとに独立している。** `ConnectionHash` は `connection.c` の静的変数なので、SQL 関数で見えるのも閉じられるのも自セッションの接続だけである。既定ではトランザクション後も接続が残るため、リモート側の接続数はローカルのセッション数とマッピング数に応じて増えうる。抑えるにはサーバーオプション `keep_connections` を `off` にするか、`postgres_fdw_disconnect` などで閉じる(`doc/src/sgml/postgres-fdw.sgml` の「Connection Management」)。

アボート時のキャンセルやタイムアウトの扱いは [10 エラー処理とリソース解放](10-Error-Handling-And-Resource-Cleanup.md)、リモートの版による分岐は [11 リモートサーバーのバージョン互換性と制約](11-Cross-Version-Compatibility-And-Limitations.md) を参照。

Sources:

- `contrib/postgres_fdw/connection.c`
- `contrib/postgres_fdw/option.c`
- `contrib/postgres_fdw/postgres_fdw.h`
- `contrib/postgres_fdw/postgres_fdw.c`
- `contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql`
- `doc/src/sgml/postgres-fdw.sgml`
- `src/include/libpq/libpq-be-fe-helpers.h`
- `src/include/foreign/foreign.h`
- `src/backend/foreign/foreign.c`
- `src/backend/replication/libpqwalreceiver/libpqwalreceiver.c`

<sub>Generated by deepwiki-with-muse from `postgres` @ `ca27a7437`</sub>
