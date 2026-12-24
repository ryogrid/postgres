# postgres_fdw の概要とアーキテクチャ

<details>
<summary>関連ソースファイル</summary>

- [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c)
- [`contrib/postgres_fdw/postgres_fdw.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.h)
- [`contrib/postgres_fdw/connection.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/connection.c)
- [`contrib/postgres_fdw/deparse.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/deparse.c)
- [`contrib/postgres_fdw/shippable.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/shippable.c)
- [`contrib/postgres_fdw/option.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/option.c)
- [`contrib/postgres_fdw/postgres_fdw.control`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.control)
- [`contrib/postgres_fdw/postgres_fdw--1.0.sql`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw--1.0.sql)
- [`contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql)
- [`doc/src/sgml/postgres-fdw.sgml`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/doc/src/sgml/postgres-fdw.sgml)
- [`src/include/foreign/fdwapi.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/foreign/fdwapi.h)
- [`src/include/nodes/plannodes.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/nodes/plannodes.h)
- [`src/backend/foreign/foreign.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/foreign/foreign.c)
- [`src/backend/optimizer/path/allpaths.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/path/allpaths.c)
- [`src/backend/optimizer/plan/createplan.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/plan/createplan.c)
- [`src/backend/optimizer/util/plancat.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/util/plancat.c)
- [`src/backend/executor/nodeForeignscan.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/nodeForeignscan.c)
- [`src/backend/executor/nodeModifyTable.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/nodeModifyTable.c)
- [`src/backend/commands/analyze.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/analyze.c)
- [`src/backend/commands/foreigncmds.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/foreigncmds.c)
- [`src/backend/commands/tablecmds.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/tablecmds.c)
- [`src/backend/access/transam/xact.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/access/transam/xact.c)

</details>

`postgres_fdw` は、別の PostgreSQL サーバーにあるテーブルを、ローカルの外部テーブルとして読み書きするための外部データラッパー(FDW)である。独自のプランナやエグゼキュータは持たない。コアが定める関数ポインタの表 `src/include/foreign/fdwapi.h:FdwRoutine` をハンドラ関数 `contrib/postgres_fdw/postgres_fdw.c:postgres_fdw_handler` で埋め、コアから呼び返される形で動く。やっていることを一言でまとめれば、プランの一部を SQL 文字列に戻して libpq でリモートに送り、返ってきたテキストをローカルのタプルに変換することである。

制御は主に 4 か所から入る。外部テーブルを使うクエリや `ANALYZE`、`TRUNCATE`、`IMPORT FOREIGN SCHEMA` は `FdwRoutine` のコールバックを呼ぶ。`CREATE SERVER` などの DDL は、オプションの検査のために `contrib/postgres_fdw/option.c:postgres_fdw_validator` を呼ぶ。ローカルの(サブ)トランザクションの終了は、`connection.c` が登録したコールバックに届く。利用者が直接呼ぶ `postgres_fdw_disconnect` などの SQL 関数もある。どの入口から入っても、リモートへ送る SQL はすべて `contrib/postgres_fdw/connection.c:GetConnection` が管理する接続を通る。唯一の例外はサブスクリプションで、拡張は接続文字列を返すだけで、接続自体はコアが行う。

## コンポーネント

この Wiki は、次のセクションに分かれている。

- [2 拡張の構成とオプション](2-Extension-Structure.md) — ハンドラが登録するコールバックの一覧、SQL スクリプトのバージョン、`OPTIONS (...)` の検証と優先順位。
- [3 接続管理](3-Connection-Management.md) — ユーザーマッピングごとの接続キャッシュ、接続パラメータと認証の検査、クエリの送信と結果待ち、接続を操作する SQL 関数。
- [4 リモートトランザクション管理](4-Remote-Transaction-Management.md) — リモートのトランザクションとセーブポイントをローカルの進行に合わせる仕組み、アボート時の後始末、並列コミット。
- [5 外部スキャンのプランニング](5-Foreign-Scan-Planning.md) — スキャン、結合、集約、ソート、`LIMIT` のプッシュダウンの判定、コスト見積もり、`ForeignScan` の作成。
- [6 プッシュダウン安全性とリモート SQL の生成](6-Shippability-And-SQL-Deparsing.md) — 式をリモートで評価してよいかの判定と、SQL 文字列の組み立て。
- [7 外部スキャンの実行](7-Foreign-Scan-Execution.md) — カーソルによるフェッチ、パラメータの送信、タプルへの変換、`EXPLAIN`、非同期実行。
- [8 外部テーブルの更新](8-Foreign-Table-Modification.md) — 行単位の更新、バッチ挿入、直接更新、`TRUNCATE`。
- [9 統計情報とスキーマの取り込み](9-Statistics-And-Schema-Import.md) — `ANALYZE` のリモートサンプリング、リモートの統計値の取り込み、`IMPORT FOREIGN SCHEMA`。
- [10 エラー処理とリソース解放](10-Error-Handling-And-Resource-Cleanup.md) — リモートのエラーの変換と、中断時に `PGresult` や接続を漏らさない仕組み。
- [11 リモートサーバーのバージョン互換性と制約](11-Cross-Version-Compatibility-And-Limitations.md) — リモートのバージョンによる分岐の一覧と、機能上の制約。
- [12 用語集](12-Glossary.md) — この Wiki に出てくる用語の定義。

### ソースファイルとの対応

拡張の C コードは 5 つの `.c` ファイルと 1 つの共有ヘッダーからなる。セクションの区切りは機能によるもので、ファイルの区切りとは一致しない。

| ファイル | 行数 | 役割 | 主に扱うセクション |
|---|---|---|---|
| `contrib/postgres_fdw/postgres_fdw.c` | 9,426 | ハンドラと全コールバックの実装。計画、コスト、実行、更新、`ANALYZE`、インポート | 2、5、7、8、9 |
| `contrib/postgres_fdw/deparse.c` | 4,430 | 式の安全性の判定と、リモート SQL の生成 | 6 |
| `contrib/postgres_fdw/connection.c` | 2,826 | 接続キャッシュ、認証の検査、リモートトランザクション、クエリの送受信、SQL 関数 | 3、4、10 |
| `contrib/postgres_fdw/option.c` | 598 | オプションの一覧と検証、libpq オプションの抽出、GUC の定義 | 2、3 |
| `contrib/postgres_fdw/postgres_fdw.h` | 274 | ファイル間で共有する型と関数の宣言 | 全体 |
| `contrib/postgres_fdw/shippable.c` | 206 | 関数、演算子、型などをリモートに送れるとみなすかの判定とそのキャッシュ | 6 |

### 目的別の読み始め

- **`SELECT` が何をリモートに送るのかを知りたい**: 5 で段階ごとの判定を、6 で条件が送られない理由を確かめる。実際に送られる SQL は `EXPLAIN VERBOSE` の `Remote SQL` に出る(7)。
- **接続や認証、リモートに残るトランザクションを調べたい**: 3 から始め、4、10 の順に進む。
- **更新が遅い、または更新できない**: 8 の、行単位の更新と直接更新の違いから読む。
- **コードを変更したい**: 2 でコールバックの全体を見てから、対象のセクションへ進む。古いリモートへの影響は 11 で確かめる。

## サブシステム図

矢印は関数呼び出し、または矢印のラベルに示すデータの受け渡しを表す。`postgres_fdw.c` は担当する処理ごとに箱を分けた。

```mermaid
flowchart TD
    subgraph CORE["コア src/backend"]
        DDL["commands/foreigncmds.c"]
        OPT["optimizer/path, optimizer/plan"]
        EXE["executor/nodeForeignscan.c, nodeModifyTable.c"]
        CMD["commands/analyze.c, tablecmds.c"]
        XACT["access/transam/xact.c"]
        FGN["foreign/foreign.c"]
    end
    subgraph FDW["contrib/postgres_fdw"]
        HND["postgres_fdw.c: ハンドラ (2)"]
        PLN["postgres_fdw.c: 計画 (5, 8)"]
        RUN["postgres_fdw.c: 実行と更新 (7, 8)"]
        IMP["postgres_fdw.c: ANALYZE とインポート (9)"]
        VAL["option.c (2, 3)"]
        DEP["deparse.c (6)"]
        SHP["shippable.c (6)"]
        CON["connection.c (3, 4, 10)"]
    end
    LPQ["src/interfaces/libpq"]
    RS["リモートの PostgreSQL サーバー"]

    DDL -->|"オプションの検証"| VAL
    DDL -->|"IMPORT FOREIGN SCHEMA"| IMP
    FGN -->|"FdwRoutine を取得"| HND
    OPT --> PLN
    EXE --> RUN
    CMD -->|"ANALYZE"| IMP
    CMD -->|"TRUNCATE"| RUN
    PLN -->|"判定と SQL 生成"| DEP
    DEP --> SHP
    PLN -->|"ForeignScan, ModifyTable"| EXE
    PLN -->|"リモート EXPLAIN"| CON
    RUN --> DEP
    IMP --> DEP
    RUN --> CON
    IMP --> CON
    XACT -->|"終了時のコールバック"| CON
    CON -->|"接続オプションの抽出"| VAL
    CON --> LPQ
    RUN -->|"PQsendQueryParams など"| LPQ
    LPQ --> RS
```

図では 3 つの経路を省いた。`foreign.c` は、FDW 側のコードがサーバー、テーブル、ユーザーマッピングの定義を読むときにも呼ばれる。`postgres_fdw.c` は、`extensions` オプションの変換に `option.c` を、並べ替えに使う演算子族の判定に `shippable.c` を直接呼ぶ。`CREATE SUBSCRIPTION ... SERVER` は `FdwRoutine` を使わず、`src/backend/foreign/foreign.c:ForeignServerConnectionString` から `contrib/postgres_fdw/connection.c:postgres_fdw_connection` を呼ぶ([3 接続管理](3-Connection-Management.md))。

## データフロー

### 読み取り

既定の設定(`use_remote_estimate` が偽、同期実行)で、1 つの外部テーブルを読む `SELECT` の流れである。

```mermaid
sequenceDiagram
    participant PL as "コアのプランナ"
    participant PF as "postgres_fdw.c"
    participant DP as "deparse.c"
    participant EX as "nodeForeignscan.c"
    participant CN as "connection.c"
    participant RS as "リモートサーバー"
    PL->>PF: GetForeignRelSize
    PF->>DP: classifyConditions で条件を分類
    PL->>PF: GetForeignPaths
    PL->>PF: GetForeignPlan
    PF->>DP: deparseSelectStmtForRel
    DP-->>PF: SQL, retrieved_attrs, params_list
    PF-->>PL: ForeignScan
    EX->>PF: BeginForeignScan
    PF->>CN: GetConnection
    CN->>RS: 必要なら接続と SET 文
    CN->>RS: START TRANSACTION ISOLATION LEVEL REPEATABLE READ
    CN-->>PF: PGconn
    loop 行が尽きるまで
        EX->>PF: IterateForeignScan
        opt 初回だけ
            PF->>RS: DECLARE c1 CURSOR FOR ...
        end
        opt 手元の行がなく、終端も未検出
            PF->>RS: FETCH 100 FROM c1
            RS-->>PF: テキスト形式の行
        end
        PF-->>EX: タプルを 1 行
    end
    EX->>PF: EndForeignScan
    PF->>RS: CLOSE c1
    Note over CN,RS: ローカルのコミット直前に COMMIT TRANSACTION
```

1. **関数表の取得。** 計画の準備で `src/backend/optimizer/util/plancat.c:get_relation_info` が `src/backend/foreign/foreign.c:GetFdwRoutineForRelation` を呼び、必要ならハンドラが実行される。結果は relcache に保存される。
2. **条件の分類と見積もり。** `contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignRelSize` がオプションを読み、`contrib/postgres_fdw/deparse.c:classifyConditions` で `WHERE` 条件をリモート用とローカル用に分け、行数とコストを見積もる。結果は `PgFdwRelationInfo` に入る。
3. **パスの追加。** 基本のスキャンのほか、結合、集約、最終ソート、`LIMIT` までリモートに任せるパスを、段階ごとのコールバックが候補に加える。どれを使うかはコアがコストで決める([5](5-Foreign-Scan-Planning.md))。
4. **プランの作成。** `contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignPlan` が、選ばれたパスの SQL を `contrib/postgres_fdw/deparse.c:deparseSelectStmtForRel` で作り、`ForeignScan` に格納する。ここまで、既定の設定ではリモートに接続しない。
5. **接続とトランザクション。** `contrib/postgres_fdw/postgres_fdw.c:postgresBeginForeignScan` が `GetConnection` を呼ぶ。接続がなければ `contrib/postgres_fdw/connection.c:connect_pg_server` が作り、`contrib/postgres_fdw/connection.c:begin_remote_xact` がリモートのトランザクションをローカルと同じ深さまで開く。
6. **フェッチと変換。** 最初の行を求められた時点で `contrib/postgres_fdw/postgres_fdw.c:create_cursor` がカーソルを宣言する。`contrib/postgres_fdw/postgres_fdw.c:fetch_more_data` は `fetch_size` 行(既定は 100)ずつ取り寄せ、全行を `HeapTuple` に変換しておく。要求より少ない行が返れば終端とみなす([7](7-Foreign-Scan-Execution.md))。
7. **トランザクションの終了。** `src/backend/access/transam/xact.c:CommitTransaction` がローカルのコミットを記録する前にコールバックを呼び、`contrib/postgres_fdw/connection.c:pgfdw_xact_callback` がリモートをコミットする。接続は既定では閉じずに、次のトランザクションで使い回す([4](4-Remote-Transaction-Management.md))。

### 更新

`src/backend/optimizer/plan/createplan.c:make_modifytable` が、対象テーブルごとに 2 つの方式のどちらかを選ぶ([8](8-Foreign-Table-Modification.md))。

1. **直接更新。** 行トリガーなど行ごとのローカル処理がなければ、コアは `contrib/postgres_fdw/postgres_fdw.c:postgresPlanDirectModify` に打診する。`UPDATE` か `DELETE` で、ローカルに残る条件がなく、代入式もすべてリモートで評価できるなら、下位の `ForeignScan` を更新文そのものに書き換える。実行時は `contrib/postgres_fdw/postgres_fdw.c:execute_dml_stmt` が 1 回だけ文を送る。
2. **行単位の更新。** それ以外では `contrib/postgres_fdw/postgres_fdw.c:postgresPlanForeignModify` が、`$1` などのパラメータを持つ文を作る。`contrib/postgres_fdw/postgres_fdw.c:execute_foreign_modify` が最初の実行時に `PREPARE` し、行ごとに実行する。`UPDATE` と `DELETE` の対象行は、先にスキャンで取得した `ctid` で指定する。`INSERT` は `batch_size` に応じて複数行を 1 文にまとめられる。

### 計画を経ないコマンド

| コマンド | コアの呼び出し元 | 拡張の入口 | リモートに送るもの |
|---|---|---|---|
| `TRUNCATE` | `src/backend/commands/tablecmds.c:ExecuteTruncateGuts` | `contrib/postgres_fdw/postgres_fdw.c:postgresExecForeignTruncate` | サーバーごとに 1 本の `TRUNCATE` |
| `ANALYZE` | `src/backend/commands/analyze.c:analyze_rel` | `contrib/postgres_fdw/postgres_fdw.c:postgresImportForeignStatistics`、続いて `contrib/postgres_fdw/postgres_fdw.c:postgresAnalyzeForeignTable` | 統計カタログの問い合わせ(`import_stats` が有効な場合)、または標本行を取る `SELECT` |
| `IMPORT FOREIGN SCHEMA` | `src/backend/commands/foreigncmds.c:ImportForeignSchema` | `contrib/postgres_fdw/postgres_fdw.c:postgresImportForeignSchema` | カタログの問い合わせ。返すのは `CREATE FOREIGN TABLE` 文の文字列で、実行はコアが行う |

## 共有データ型

セクションをまたいで現れる型は、計画側の `PgFdwRelationInfo`、計画と実行をつなぐ `ForeignScan`、接続側の `ConnCacheEntry` と `PgFdwConnState` の 4 つである。コアとの契約である `FdwRoutine` は [2 拡張の構成とオプション](2-Extension-Structure.md) で扱う。`postgres_fdw` は 46 個のコールバック欄のうち 37 個を埋め、残りは `NULL` のままにする。

### PgFdwRelationInfo

リレーション(ベース、結合、上位処理)ごとの計画情報で、`RelOptInfo.fdw_private` に置かれる。安全性の判定、コスト見積もり、SQL 生成は、すべてこの構造体を介してつながる。骨格となるフィールドを抜粋する。全体は [5.1](5-Foreign-Scan-Planning/5.1-Base-Relation-Size-And-PgFdwRelationInfo.md) にある。

出典: `contrib/postgres_fdw/postgres_fdw.h:PgFdwRelationInfo`

```c
typedef struct PgFdwRelationInfo
{
	/* ... */
	bool		pushdown_safe;
	/* ... */
	List	   *remote_conds;
	List	   *local_conds;
	/* ... */
	/* Options extracted from catalogs. */
	bool		use_remote_estimate;
	Cost		fdw_startup_cost;
	Cost		fdw_tuple_cost;
	List	   *shippable_extensions;	/* OIDs of shippable extensions */
	bool		async_capable;

	/* Cached catalog information. */
	ForeignTable *table;
	ForeignServer *server;
	UserMapping *user;			/* only set in use_remote_estimate mode */
	/* ... */
	/* Join information */
	RelOptInfo *outerrel;
	RelOptInfo *innerrel;
	JoinType	jointype;
	/* ... */
} PgFdwRelationInfo;
```

- `pushdown_safe`: このリレーションまでをリモートで済ませられるか。結合や集約は、入力側のこの値が真でなければ検討されない(結合相手が `FROM` 句の関数の場合は例外で、[5](5-Foreign-Scan-Planning.md) で扱う)。
- `remote_conds` / `local_conds`: 条件の分類結果。前者はリモート SQL に入り、後者は取得した行に対してローカルで評価される。
- `use_remote_estimate` から `async_capable` まで: サーバーとテーブルのオプションを解決した値。
- `user`: `use_remote_estimate` が真のときだけ設定される。実行時のユーザーマッピングは、これとは別に実行開始時に引き直す。
- `outerrel` / `innerrel`: 入力リレーション。たどると下位の `PgFdwRelationInfo` に届くので、SQL を木構造から再帰的に組み立てられる。

### ForeignScan

プランナの出力で、実行側が受け取るコアのノードである。FDW に関わる部分を抜粋する。

出典: `src/include/nodes/plannodes.h:ForeignScan`

```c
typedef struct ForeignScan
{
	Scan		scan;
	/* SELECT/INSERT/UPDATE/DELETE */
	CmdType		operation;
	/* direct modification target's RT index */
	Index		resultRelation;
	/* user to perform the scan as; 0 means to check as current user */
	Oid			checkAsUser;
	/* OID of foreign server */
	Oid			fs_server;
	/* expressions that FDW may evaluate */
	List	   *fdw_exprs;
	/* private data for FDW */
	List	   *fdw_private;
	/* optional tlist describing scan tuple */
	List	   *fdw_scan_tlist;
	/* ... */
} ForeignScan;
```

- `operation`: `CMD_SELECT` なら通常のスキャン、それ以外なら直接更新である。`src/backend/executor/nodeForeignscan.c:ForeignNext` はこの値で呼ぶコールバックを切り替える。
- `fdw_private`: リモート SQL、取得する列、`fetch_size` などを並べたリスト。位置の意味は `contrib/postgres_fdw/postgres_fdw.c:FdwScanPrivateIndex` が、直接更新では `contrib/postgres_fdw/postgres_fdw.c:FdwDirectModifyPrivateIndex` が決める。両者に互換性はない。
- `fdw_exprs`: リモートへパラメータとして送る式。プランナの後処理を受ける必要があるため、`fdw_private` には入れない。
- `scan.scanrelid`: 結合や集約をリモートに任せたスキャンでは 0 になり、行の形は `fdw_scan_tlist` が表す。

### ConnCacheEntry と PgFdwConnState

接続 1 本分の状態で、ユーザーマッピングの OID をキーとするバックエンド内のハッシュ表 `contrib/postgres_fdw/connection.c:ConnectionHash` に置かれる。

出典: `contrib/postgres_fdw/connection.c:ConnCacheEntry`、`contrib/postgres_fdw/postgres_fdw.h:PgFdwConnState`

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

```c
typedef struct PgFdwConnState
{
	AsyncRequest *pendingAreq;	/* pending async request */
} PgFdwConnState;
```

- `xact_depth`: リモートで開いている(サブ)トランザクションの深さ。`GetConnection` から戻った時点では、ローカルのネストレベルと一致する。
- `changing_xact_state`: トランザクション制御コマンドを送る前に立て、成功したら下ろす。残っていればリモートの状態は不明であり、その接続は使用を拒否され、トランザクションの終了時に破棄される。
- `invalidated` / `keep_connections`: 前者が真、または後者が偽なら、トランザクションの終了時に接続を閉じる。
- `state.pendingAreq`: 送信済みで結果を受け取っていない非同期の `FETCH`。同じ接続に別のコマンドを送る前に、必ず片付ける。

## 主要な設計判断

- **接続はユーザーマッピングごとに 1 本である。** 1 つのクエリの中のすべてのスキャンが同じリモートスナップショットを見るための選択である。その代わり、1 本の接続を複数のスキャンが交代で使うことになる。カーソルを使い、`pendingAreq` で調停するのはこのためである。
- **リモートの分離レベルは `REPEATABLE READ` 以上に固定される。** ローカルが `SERIALIZABLE` なら `SERIALIZABLE`、それ以外は `REPEATABLE READ` になる。ローカルが `READ COMMITTED` でも、同じトランザクションの後続のクエリは、リモートでの他者の更新を見ない(`doc/src/sgml/postgres-fdw.sgml` の「Transaction Management」)。
- **分散コミットは原子的ではない。** 二相コミットは使わない。ローカルのコミットを記録する前にリモートを順にコミットするため、途中で失敗すると一部のサーバーだけがコミット済みになりうる。外部テーブルを使ったトランザクションの `PREPARE TRANSACTION` は、エラーになる。
- **送ってよいと分かるものだけを送る。** 送れない条件はローカルで評価すれば結果は正しいので、判定は安全側に倒す。組み込みのオブジェクトは無条件に、それ以外は `extensions` オプションに挙げた拡張のメンバーだけを、リモートにもあるとみなす(`contrib/postgres_fdw/shippable.c:is_shippable`)。そのうえで、`IMMUTABLE` でない関数を含む式などを除く(`contrib/postgres_fdw/deparse.c:is_foreign_expr`)。リモートに存在するかを確かめるわけではないので、古いリモートでは実行時に失敗することがある。
- **ローカルに残った条件は、上位の処理も引き止める。** 結合、集約、`LIMIT` は、ローカルで評価する条件より先にリモートで実行できない。送れない条件が 1 つあるだけで、転送量が大きく変わることがある。
- **OID ではなく、名前とテキストでやり取りする。** 型 OID は送らず、SQL に明示したキャストに任せる。結果は、ローカルの列の型の入力関数で読む。リモートセッションの `search_path` などは `contrib/postgres_fdw/connection.c:configure_remote_session` が接続時に固定し、`deparse.c` は `search_path` が `pg_catalog` だけであることを前提に名前を修飾する。
- **後始末はトランザクション単位である。** `contrib/postgres_fdw/connection.c:ReleaseConnection` は空の関数で、参照カウントはない。エラー時に残ったカーソルや実行中のクエリは、(サブ)トランザクションのコールバックがまとめて片付ける。
- **パラレルクエリには対応しない。** `IsForeignScanParallelSafe` を登録していないので、`src/backend/optimizer/path/allpaths.c:set_rel_consider_parallel` は外部テーブルを並列スキャンの対象にしない。代わりに、`async_capable` による非同期実行が、1 つのバックエンドの中で複数のリモートの処理時間を重ねる。
- **1 つの共有ライブラリが、複数のバージョンの SQL 定義を支える。** 既定の拡張バージョンは `1.3` だが、`postgres_fdw_get_connections` のように、古い定義が参照する C 関数も残している。

Sources:

- `contrib/postgres_fdw/postgres_fdw.c`
- `contrib/postgres_fdw/postgres_fdw.h`
- `contrib/postgres_fdw/connection.c`
- `contrib/postgres_fdw/deparse.c`
- `contrib/postgres_fdw/shippable.c`
- `contrib/postgres_fdw/option.c`
- `contrib/postgres_fdw/postgres_fdw.control`
- `contrib/postgres_fdw/postgres_fdw--1.0.sql`
- `contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql`
- `doc/src/sgml/postgres-fdw.sgml`
- `src/include/foreign/fdwapi.h`
- `src/include/nodes/plannodes.h`
- `src/backend/foreign/foreign.c`
- `src/backend/optimizer/path/allpaths.c`
- `src/backend/optimizer/plan/createplan.c`
- `src/backend/optimizer/util/plancat.c`
- `src/backend/executor/nodeForeignscan.c`
- `src/backend/executor/nodeModifyTable.c`
- `src/backend/commands/analyze.c`
- `src/backend/commands/foreigncmds.c`
- `src/backend/commands/tablecmds.c`
- `src/backend/access/transam/xact.c`

<sub>Generated by deepwiki-with-muse from `postgres` @ `ca27a7437`</sub>
