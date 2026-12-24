# 拡張の構成とオプション

<details>
<summary>関連ソースファイル</summary>

- [`contrib/postgres_fdw/postgres_fdw.control`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.control)
- [`contrib/postgres_fdw/postgres_fdw--1.0.sql`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw--1.0.sql)
- [`contrib/postgres_fdw/postgres_fdw--1.0--1.1.sql`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw--1.0--1.1.sql)
- [`contrib/postgres_fdw/postgres_fdw--1.1--1.2.sql`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw--1.1--1.2.sql)
- [`contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql)
- [`contrib/postgres_fdw/option.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/option.c)
- [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c)
- [`contrib/postgres_fdw/postgres_fdw.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.h)
- [`contrib/postgres_fdw/connection.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/connection.c)
- [`contrib/postgres_fdw/deparse.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/deparse.c)
- [`contrib/postgres_fdw/shippable.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/shippable.c)
- [`doc/src/sgml/postgres-fdw.sgml`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/doc/src/sgml/postgres-fdw.sgml)
- [`src/include/foreign/fdwapi.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/foreign/fdwapi.h)
- [`src/include/foreign/foreign.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/foreign/foreign.h)
- [`src/include/nodes/parsenodes.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/nodes/parsenodes.h)
- [`src/backend/foreign/foreign.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/foreign/foreign.c)
- [`src/backend/commands/extension.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/extension.c)
- [`src/backend/commands/foreigncmds.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/foreigncmds.c)
- [`src/backend/commands/tablecmds.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/tablecmds.c)
- [`src/backend/access/common/reloptions.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/access/common/reloptions.c)
- [`src/backend/catalog/pg_proc.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/catalog/pg_proc.c)
- [`src/backend/optimizer/util/plancat.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/util/plancat.c)
- [`src/backend/executor/nodeForeignscan.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/nodeForeignscan.c)
- [`src/backend/utils/fmgr/dfmgr.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/utils/fmgr/dfmgr.c)

</details>

`postgres_fdw` がサーバー本体と接する部分は、大きく 3 つに分かれる。SQL オブジェクトを定義する `postgres_fdw.control` と SQL スクリプト、コールバック表 `FdwRoutine` を返すハンドラ関数 `contrib/postgres_fdw/postgres_fdw.c:postgres_fdw_handler`、そして `OPTIONS (...)` を検査するバリデータ関数 `contrib/postgres_fdw/option.c:postgres_fdw_validator` である。このセクションでは、拡張がどのように登録され、コアからどう呼び出され、利用者の設定がどの経路で実際の処理に届くのかを扱う。

制御の入り口は 3 種類ある。`CREATE EXTENSION` と `ALTER EXTENSION` はスクリプトを、外部サーバーなどを作る DDL はバリデータを、外部テーブルを使うクエリはハンドラを起動する。それぞれの結果は、カタログの行と `FdwRoutine` の関数ポインタとして残る。以後のプランニング、実行、接続の各コードは、利用者の設定をカタログから読む。例外は GUC に置かれる `postgres_fdw.application_name` である。

## コンポーネント

- [2.1 FDW ハンドラと FdwRoutine コールバック](2-Extension-Structure/2.1-FDW-Handler-And-Callbacks.md) — ハンドラが登録する 37 個のコールバックとコア側の呼び出し元の対応、関数表の解決とキャッシュ、NULL のまま残す 9 個の欄の意味。
- [2.2 SQL スクリプトのバージョン管理とビルド](2-Extension-Structure/2.2-SQL-Scripts-Versioning-And-Build.md) — 1.0 から 1.3 までの SQL スクリプトの適用順、SQL 関数と C シンボルの対応、古い SQL 定義との互換性、Make と Meson によるビルドと配置。
- [2.3 オプションの検証と優先順位](2-Extension-Structure/2.3-Option-Validation-And-Precedence.md) — 指定できるオプションの一覧、値と権限の検査、サーバー・テーブル・ユーザーマッピング・GUC の間の優先順位。

## サブシステム図

```mermaid
flowchart TD
    subgraph INS["インストール (2.2)"]
        CTL["postgres_fdw.control"]
        SQL["postgres_fdw--1.0.sql と差分 3 本"]
        EXT["commands/extension.c"]
    end
    subgraph OPT["オプション (2.3)"]
        DDL["commands/foreigncmds.c, tablecmds.c"]
        VAL["option.c"]
    end
    subgraph HND["ハンドラ (2.1)"]
        FGN["foreign/foreign.c"]
        HDL["postgres_fdw.c"]
    end
    CAT["include/catalog/ の pg_foreign_server.h など (カタログ)"]
    CORE["optimizer, executor, commands"]
    CON["connection.c"]
    DEP["deparse.c"]
    SHP["shippable.c"]
    LPQ["interfaces/libpq"]

    CTL -->|"既定バージョンとライブラリ名"| EXT
    SQL --> EXT
    EXT -->|"CREATE / ALTER FOREIGN DATA WRAPPER"| DDL
    DDL -->|"変更後の全オプション"| VAL
    DDL -->|"検証を通った定義"| CAT
    CAT --> FGN
    CORE -->|"関数表を要求"| FGN
    FGN -->|"fdwhandler を呼ぶ"| HDL
    CORE -->|"FdwRoutine のコールバック"| HDL
    FGN -->|"options リスト"| HDL
    HDL -->|"extensions を OID に変換"| VAL
    HDL --> DEP
    DEP -->|"shippable_extensions で判定"| SHP
    HDL -->|"UserMapping"| CON
    CON -->|"libpq オプションの抽出"| VAL
    CON -->|"キーワードと値の配列"| LPQ
```

`option.c` には矢印が 3 本入る。DDL 時の検証だけでなく、計画時の拡張名の変換と、接続時の libpq オプションの抽出もこのファイルの関数が担うためである。`deparse.c` と `connection.c` も `foreign.c` を直接呼んで列やサーバーのオプションを読むが、図では省いた。

## データフロー

次の図は、拡張のインストールから最初の `SELECT` までに、3 つのコンポーネントがどの順で関わるかを示す。

```mermaid
sequenceDiagram
    participant U as "利用者"
    participant EX as "extension.c"
    participant FC as "foreigncmds.c"
    participant OP as "option.c"
    participant CO as "プランナとエグゼキュータ"
    participant FG as "foreign.c"
    participant PF as "postgres_fdw.c"
    participant CN as "connection.c"
    U->>EX: CREATE EXTENSION postgres_fdw
    EX->>FC: 1.0 のスクリプトが CREATE FOREIGN DATA WRAPPER を実行
    FC->>OP: postgres_fdw_validator(空の配列)
    EX->>FC: 1.3 への差分が CONNECTION 関数を設定
    U->>FC: CREATE SERVER / USER MAPPING / FOREIGN TABLE
    FC->>OP: postgres_fdw_validator(全オプション, カタログ OID)
    OP-->>FC: 問題がなければ戻る
    U->>CO: SELECT
    CO->>FG: GetFdwRoutineForRelation()
    FG->>PF: postgres_fdw_handler()
    PF-->>FG: FdwRoutine
    FG-->>CO: FdwRoutine
    CO->>PF: GetForeignRelSize コールバック
    PF->>FG: GetForeignTable(), GetForeignServer()
    PF->>PF: apply_server_options(), apply_table_options()
    CO->>PF: BeginForeignScan コールバック
    PF->>CN: GetConnection(user)
    CN->>OP: ExtractConnectionOptions(サーバー, ユーザーマッピング)
    CN->>CN: application_name を加えて libpq で接続
```

1. **インストール。** `src/backend/commands/extension.c:CreateExtensionInternal` が control の `default_version` を目標に選ぶ。目標の版を直接インストールするスクリプトはないので、`src/backend/commands/extension.c:find_install_path` が 1.0 からの経路を求め、基底スクリプトと差分 3 本を順に実行する。C 関数を作るたびに `src/backend/catalog/pg_proc.c:fmgr_c_validator` が共有ライブラリとシンボルの存在を確かめるので、欠落はこの時点で判明する。
2. **ライブラリの初期化。** バックエンドが共有ライブラリを最初にロードすると、`src/backend/utils/fmgr/dfmgr.c:internal_load_library` が `contrib/postgres_fdw/option.c:_PG_init` を呼び、GUC `postgres_fdw.application_name` が定義される。
3. **FDW の登録。** `contrib/postgres_fdw/postgres_fdw--1.0.sql` の末尾の文がハンドラとバリデータを、`contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql` が接続文字列関数を FDW に結び付ける。3 つの関数の OID は `pg_foreign_data_wrapper` の 1 行にまとまる(`src/backend/commands/foreigncmds.c:CreateForeignDataWrapper`、`src/backend/commands/foreigncmds.c:AlterForeignDataWrapper`)。
4. **オプションの保存。** サーバー、ユーザーマッピング、外部テーブルの作成とオプション変更、列のオプション設定は、すべて `src/backend/commands/foreigncmds.c:transformGenericOptions` を通る。この関数が変更後の全オプションをバリデータに渡し、エラーにならなければ `名前=値` 形式のテキスト配列がカタログに入る。
5. **関数表の取得。** 計画時には `src/backend/optimizer/util/plancat.c:get_relation_info`、実行時には `src/backend/executor/nodeForeignscan.c:ExecInitForeignScan` が、`foreign.c` の `GetFdwRoutine` 系の関数を通じて `FdwRoutine` を得る。以後、コアは関数ポインタだけを使って `postgres_fdw` を呼ぶ。
6. **オプションの利用。** コールバックは必要に応じて `src/backend/foreign/foreign.c:GetForeignTable` などでカタログを読み、使うオプションを名前で探す。スキャン計画用の値は `contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignRelSize` が `PgFdwRelationInfo` にまとめ、接続用の値は `contrib/postgres_fdw/connection.c:construct_connection_params` が libpq に渡す配列へ並べる。

`CREATE SUBSCRIPTION ... SERVER` は `FdwRoutine` を経由しない。`src/backend/foreign/foreign.c:ForeignServerConnectionString` が `fdwconnection` の指す `contrib/postgres_fdw/connection.c:postgres_fdw_connection` を直接呼び、接続文字列を受け取る。

### オプションが効く場所

利用者が指定したオプションの多くは、このセクションではなく、後続のセクションで扱う処理に影響する。

| オプション | 影響する処理 | 参照先 |
|---|---|---|
| libpq の接続オプション、`password_required`、`use_scram_passthrough`、`keep_connections` | 接続の確立、認証の検査、接続の再利用 | [3 接続管理](3-Connection-Management.md) |
| `parallel_commit`、`parallel_abort` | リモートトランザクションの終了 | [4 リモートトランザクション管理](4-Remote-Transaction-Management.md) |
| `use_remote_estimate`、`fdw_startup_cost`、`fdw_tuple_cost` | 行数とコストの見積もり | [5 外部スキャンのプランニング](5-Foreign-Scan-Planning.md) |
| `extensions`、`schema_name`、`table_name`、`column_name` | 式を送れるかどうかの判定、リモート SQL 中の名前 | [6 プッシュダウン安全性とリモート SQL の生成](6-Shippability-And-SQL-Deparsing.md) |
| `fetch_size`、`async_capable` | カーソルから 1 回に取得する行数、非同期実行 | [7 外部スキャンの実行](7-Foreign-Scan-Execution.md) |
| `updatable`、`truncatable`、`batch_size` | 更新と TRUNCATE の可否、まとめて挿入する行数 | [8 外部テーブルの更新](8-Foreign-Table-Modification.md) |
| `analyze_sampling`、`import_stats` | ANALYZE の標本抽出、統計情報の取り込み | [9 統計情報とスキーマの取り込み](9-Statistics-And-Schema-Import.md) |

## 共有データ型

### カタログ定義を表す構造体

3 つのコンポーネントは、次の 4 つの構造体が表すカタログ行を介してつながっている。

```c
typedef struct ForeignDataWrapper
{
	Oid			fdwid;			/* FDW Oid */
	Oid			owner;			/* FDW owner user Oid */
	char	   *fdwname;		/* Name of the FDW */
	Oid			fdwhandler;		/* Oid of handler function, or 0 */
	Oid			fdwvalidator;	/* Oid of validator function, or 0 */
	Oid			fdwconnection;	/* Oid of connection string function, or 0 */
	List	   *options;		/* fdwoptions as DefElem list */
} ForeignDataWrapper;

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

typedef struct ForeignTable
{
	Oid			relid;			/* relation Oid */
	Oid			serverid;		/* server Oid */
	List	   *options;		/* ftoptions as DefElem list */
} ForeignTable;
```

出典: `src/include/foreign/foreign.h:ForeignDataWrapper`、`src/include/foreign/foreign.h:ForeignServer`、`src/include/foreign/foreign.h:UserMapping`、`src/include/foreign/foreign.h:ForeignTable`

- `fdwhandler`、`fdwvalidator`、`fdwconnection` は、SQL スクリプトが登録した 3 つの関数の OID である。バージョン 1.2 以前の定義のままなら `fdwconnection` は 0 で、サブスクリプションには使えない。
- テーブルからハンドラへは `ForeignTable.serverid`、`ForeignServer.fdwid`、`ForeignDataWrapper.fdwhandler` の順にたどれる。1 つの外部テーブルが属するサーバーは 1 つだけである。
- `UserMapping` はサーバーとローカルユーザー(または PUBLIC)の組に対応し、テーブルからは参照されない。`src/backend/foreign/foreign.c:GetUserMapping` に渡すユーザーはコールバックが決める。
- `options` はどれも `DefElem` のリストである。列のオプションにはこうした構造体がなく、`src/backend/foreign/foreign.c:GetForeignColumnOptions` がリストを直接返す。

### DefElem

オプション 1 個を表す構文木ノードで、DDL の解析からカタログの読み出しまで共通に使われる。

```c
typedef enum DefElemAction
{
	DEFELEM_UNSPEC,				/* no action given */
	DEFELEM_SET,
	DEFELEM_ADD,
	DEFELEM_DROP,
} DefElemAction;

typedef struct DefElem
{
	NodeTag		type;
	char	   *defnamespace;	/* NULL if unqualified name */
	char	   *defname;
	Node	   *arg;			/* typically Integer, Float, String, or
								 * TypeName */
	DefElemAction defaction;	/* unspecified action, or SET/ADD/DROP */
	ParseLoc	location;		/* token location, or -1 if unknown */
} DefElem;
```

出典: `src/include/nodes/parsenodes.h:DefElemAction`、`src/include/nodes/parsenodes.h:DefElem`

- `defname` がオプション名、`arg` が値である。カタログから読み出したときは `src/backend/access/common/reloptions.c:untransformRelOptions` が値を `String` ノードにするので、数値や真偽値は使う側が毎回文字列から変換する。
- `defaction` は `ALTER ... OPTIONS (ADD / SET / DROP ...)` の区別を表す。`transformGenericOptions` が既存のリストに適用した時点で役目を終え、バリデータには適用後の結果だけが届く。

### FdwRoutine

ハンドラが返す関数表である。先頭と末尾だけを示す。全体の定義は [2.1](2-Extension-Structure/2.1-FDW-Handler-And-Callbacks.md) にある。

```c
typedef struct FdwRoutine
{
	NodeTag		type;

	/* Functions for scanning foreign tables */
	GetForeignRelSize_function GetForeignRelSize;
	GetForeignPaths_function GetForeignPaths;
	GetForeignPlan_function GetForeignPlan;
	BeginForeignScan_function BeginForeignScan;
	IterateForeignScan_function IterateForeignScan;
	ReScanForeignScan_function ReScanForeignScan;
	EndForeignScan_function EndForeignScan;

	/*
	 * Remaining functions are optional.  Set the pointer to NULL for any that
	 * are not provided.
	 */
	/* ... */
	/* Support functions for asynchronous execution */
	IsForeignPathAsyncCapable_function IsForeignPathAsyncCapable;
	ForeignAsyncRequest_function ForeignAsyncRequest;
	ForeignAsyncConfigureWait_function ForeignAsyncConfigureWait;
	ForeignAsyncNotify_function ForeignAsyncNotify;
} FdwRoutine;
```

出典: `src/include/foreign/fdwapi.h:FdwRoutine`(途中の欄は省略)

`type` は `makeNode(FdwRoutine)` が設定するノードタグで、ほかの欄はこのとき NULL に初期化される。`src/backend/foreign/foreign.c:GetFdwRoutine` は、戻り値が NULL でないことと、このタグが正しいことだけを確かめる。先頭の 7 個は必須、残りは任意で、NULL の欄はその機能を提供しないことを意味する。

## 主要な設計判断

- **拡張のバージョンと共有ライブラリは別々に更新される。** 新しいライブラリを配置しても、`ALTER EXTENSION postgres_fdw UPDATE` を実行するまでデータベース内の SQL 定義は古いままである。`contrib/postgres_fdw/connection.c:postgres_fdw_get_connections` のように、古い定義が参照する C シンボルを残しているのはこのためである。
- **検証は DDL の時点で行い、利用時には繰り返さない。** `contrib/postgres_fdw/postgres_fdw.c:apply_server_options` などは `parse_int` や `parse_real` の戻り値を捨てる。値の検査を追加するなら、使う側ではなく `postgres_fdw_validator` に置くのが既存の流儀である。例外は接続オプションのキーワードで、`contrib/postgres_fdw/connection.c:connect_pg_server` が接続の直前にもう一度検査する。
- **接続オプションの一覧はソースに書かれていない。** `contrib/postgres_fdw/option.c:InitPgFdwOptions` が実行時に libpq へ問い合わせ、`postgres_fdw` 固有のオプションと結合する。指定できる名前は、リンクしている libpq のバージョンによって変わりうる。
- **`user` とパスワード類はサーバーに置けない。** `user` と、libpq がパスワード欄として扱うオプションは、ユーザーマッピングだけに指定できる。`password_required 'false'` と、ユーザーマッピングの `sslcert`、`sslkey` を設定できるのはスーパーユーザーに限られる。
- **優先順位を解決する共通関数はない。** テーブルとサーバーの両方に指定できるオプションではテーブル側が優先されるが、その順序は読み手の関数がそれぞれ実装している。オプションを追加するときは `non_libpq_options` への登録と検証に加え、読み手の処理も書く必要がある。計画用のオプションでは、`contrib/postgres_fdw/postgres_fdw.c:merge_fdw_options` で結合時の合成規則も決める。
- **サーバーやユーザーマッピングの変更は、既存の接続にも及ぶ。** `contrib/postgres_fdw/connection.c:pgfdw_inval_callback` がカタログの変更を受けて該当する接続を破棄する。使用中の接続は現在のトランザクションが終わるまで残る。次に接続を使うときは、新しい設定で接続し直す。一方、GUC `postgres_fdw.application_name` を変更しても、確立済みの接続の名前は変わらない。

Sources:

- `contrib/postgres_fdw/postgres_fdw.control`
- `contrib/postgres_fdw/postgres_fdw--1.0.sql`
- `contrib/postgres_fdw/postgres_fdw--1.0--1.1.sql`
- `contrib/postgres_fdw/postgres_fdw--1.1--1.2.sql`
- `contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql`
- `contrib/postgres_fdw/option.c`
- `contrib/postgres_fdw/postgres_fdw.c`
- `contrib/postgres_fdw/postgres_fdw.h`
- `contrib/postgres_fdw/connection.c`
- `contrib/postgres_fdw/deparse.c`
- `contrib/postgres_fdw/shippable.c`
- `doc/src/sgml/postgres-fdw.sgml`
- `src/include/foreign/fdwapi.h`
- `src/include/foreign/foreign.h`
- `src/include/nodes/parsenodes.h`
- `src/backend/foreign/foreign.c`
- `src/backend/commands/extension.c`
- `src/backend/commands/foreigncmds.c`
- `src/backend/commands/tablecmds.c`
- `src/backend/access/common/reloptions.c`
- `src/backend/catalog/pg_proc.c`
- `src/backend/optimizer/util/plancat.c`
- `src/backend/executor/nodeForeignscan.c`
- `src/backend/utils/fmgr/dfmgr.c`

<sub>Generated by deepwiki-with-muse from `postgres` @ `ca27a7437`</sub>
