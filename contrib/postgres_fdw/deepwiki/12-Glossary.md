# 用語集

<details>
<summary>関連ソースファイル</summary>

- [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c)
- [`contrib/postgres_fdw/postgres_fdw.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.h)
- [`contrib/postgres_fdw/connection.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/connection.c)
- [`contrib/postgres_fdw/deparse.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/deparse.c)
- [`contrib/postgres_fdw/option.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/option.c)
- [`contrib/postgres_fdw/shippable.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/shippable.c)
- [`contrib/postgres_fdw/postgres_fdw--1.0.sql`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw--1.0.sql)
- [`contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql)
- [`doc/src/sgml/postgres-fdw.sgml`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/doc/src/sgml/postgres-fdw.sgml)
- [`src/include/foreign/fdwapi.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/foreign/fdwapi.h)
- [`src/include/foreign/foreign.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/foreign/foreign.h)
- [`src/include/nodes/plannodes.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/nodes/plannodes.h)
- [`src/include/nodes/pathnodes.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/nodes/pathnodes.h)
- [`src/include/nodes/execnodes.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/nodes/execnodes.h)
- [`src/include/access/transam.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/access/transam.h)
- [`src/interfaces/libpq/libpq-fe.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/interfaces/libpq/libpq-fe.h)
- [`src/backend/foreign/foreign.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/foreign/foreign.c)
- [`src/backend/executor/nodeForeignscan.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/nodeForeignscan.c)
- [`src/backend/executor/execMain.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/execMain.c)
- [`src/backend/access/transam/xact.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/access/transam/xact.c)

</details>

このページは、postgres_fdw のソースコード、`EXPLAIN` 出力、エラーメッセージ、そしてこの Wiki の各ページに出てくる用語の意味を、定義箇所とともにまとめた索引である。対象は 3 種類ある。(1) `remote_conds` や `xact_depth` のような識別子そのものが用語になっているもの、(2) 「プッシュダウン」「直接更新」のような機構の呼び名、(3) EPQ や RTE のような、コアのプランナー・エグゼキュータから持ち込まれた略語である。定義はすべて実装から取り、詳しい動作は各項目に付けたページ番号のリンク先に譲る。

## 責務

- **用語と実装の対応付け。** 各用語について、それを定める構造体、関数、マクロを `path:Symbol` の形で示す。
- **詳細ページへの案内。** 「ページ」欄の番号はこの Wiki のページ番号で、その用語を最も詳しく扱うページにリンクしている。
- **紛らわしい語の区別。** `fdw_private` のように同じ名前で中身が違うもの、`startup_cost` と `rel_startup_cost` のように名前が似ていて意味が違うものを[まとめて対比する](#紛らわしい用語の対比)。

用語は[内部構造](#内部構造)に分野別の表で並べた。分野と主な参照先は次のとおりである。

| 分野 | 主な参照先 |
| --- | --- |
| [拡張の構成とオプション](#拡張の構成とオプションの用語) | [2 拡張の構成とオプション](2-Extension-Structure.md) |
| [接続](#接続の用語) | [3 接続管理](3-Connection-Management.md) |
| [リモートトランザクション](#リモートトランザクションの用語) | [4 リモートトランザクション管理](4-Remote-Transaction-Management.md) |
| [プランニング](#プランニングの用語) | [5 外部スキャンのプランニング](5-Foreign-Scan-Planning.md) |
| [安全性判定と SQL 生成](#安全性判定と-sql-生成の用語) | [6 プッシュダウン安全性とリモート SQL の生成](6-Shippability-And-SQL-Deparsing.md) |
| [スキャンの実行](#スキャンの実行の用語) | [7 外部スキャンの実行](7-Foreign-Scan-Execution.md) |
| [更新](#更新の用語) | [8 外部テーブルの更新](8-Foreign-Table-Modification.md) |
| [統計情報とスキーマの取り込み](#統計情報とスキーマの取り込みの用語) | [9 統計情報とスキーマの取り込み](9-Statistics-And-Schema-Import.md) |
| [コア由来の略語](#コア由来の略語) | 各項目を参照 |

全体像は [1 postgres_fdw の概要とアーキテクチャ](1-Overview.md)、エラーと後始末は [10 エラー処理とリソース解放](10-Error-Handling-And-Resource-Cleanup.md)、バージョン差は [11 リモートサーバーのバージョン互換性と制約](11-Cross-Version-Compatibility-And-Limitations.md) を参照。

## 処理フロー

用語の多くは、1 本の `SELECT` を処理する間の決まった時点で現れる。まず計画時の流れを示す。矢印は関数呼び出し、または次に呼ばれるコールバックへの受け渡しである。

```mermaid
flowchart TD
  RS["postgresGetForeignRelSize()<br/>fpinfo を作る"]
  CC["classifyConditions()<br/>remote_conds と local_conds に分ける"]
  IE["is_foreign_expr()<br/>リモートで評価してよい式か"]
  FW["foreign_expr_walker()<br/>照合順序の状態を追跡"]
  SH["is_shippable()<br/>オブジェクト単位の判定"]
  EC["estimate_path_cost_size()<br/>行数とコスト"]
  RE["get_remote_estimate()<br/>リモート EXPLAIN"]
  FP["postgresGetForeignPaths()<br/>ForeignPath を追加"]
  JP["postgresGetForeignJoinPaths()<br/>結合リレーション"]
  JO["foreign_join_ok()<br/>pushdown_safe を決める"]
  UP["postgresGetForeignUpperPaths()<br/>上位リレーション"]
  GP["postgresGetForeignPlan()<br/>ForeignScan を作る"]
  DS["deparseSelectStmtForRel()<br/>リモート SQL と params_list"]
  RS --> CC --> IE
  IE --> FW --> SH
  RS --> EC
  EC -->|"use_remote_estimate が真"| RE
  RS -->|"fdw_private で引き継ぐ"| FP
  FP -->|"同じサーバーの結合"| JP
  JP --> JO
  JO --> IE
  FP --> UP
  JP --> UP
  FP --> GP
  JP --> GP
  UP -->|"選ばれた ForeignPath"| GP
  GP --> DS
```

次に、その計画を実行してコミットするまでに、リモートへ何が送られるかを示す。`c1` や `s2` といった名前の由来も、この流れの中にある。

```mermaid
sequenceDiagram
  participant EX as "nodeForeignscan.c"
  participant PF as "postgres_fdw.c"
  participant CN as "connection.c"
  participant RM as "リモートサーバー"
  participant XA as "xact.c"
  EX->>PF: postgresBeginForeignScan()
  PF->>CN: GetConnection()
  opt 接続キャッシュに使える接続が無い
    CN->>RM: 接続し、configure_remote_session() の SET を送る
  end
  CN->>RM: START TRANSACTION ISOLATION LEVEL REPEATABLE READ
  opt ローカルがサブトランザクションの中
    CN->>RM: SAVEPOINT s2 (xact_depth を合わせる)
  end
  CN-->>PF: PGconn と PgFdwConnState
  EX->>PF: postgresIterateForeignScan()
  PF->>RM: DECLARE c1 CURSOR FOR リモート SQL
  loop eof_reached になるまで
    PF->>RM: FETCH 100 FROM c1 (fetch_size 行)
    RM-->>PF: PGresult を retrieved_attrs に従いタプルへ変換
  end
  EX->>PF: postgresEndForeignScan()
  PF->>RM: CLOSE c1
  XA->>CN: pgfdw_xact_callback(XACT_EVENT_PRE_COMMIT)
  CN->>RM: COMMIT TRANSACTION
  Note over CN: 破棄の条件に当たらなければ接続はキャッシュに残る
```

`FETCH` の行数 100 は `fetch_size` の既定値である。ローカルの分離レベルが `SERIALIZABLE` のときは、`REPEATABLE READ` の代わりに `SERIALIZABLE` が送られる(`contrib/postgres_fdw/connection.c:begin_remote_xact`)。

## 主要ファイル

用語がどのファイルに属するかを知っていると、検索先を絞りやすい。

| ファイル | そこで定義される主な用語 |
| --- | --- |
| [`contrib/postgres_fdw/postgres_fdw.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.h) | fpinfo(`contrib/postgres_fdw/postgres_fdw.h:PgFdwRelationInfo`)、接続ごとの追加状態(`contrib/postgres_fdw/postgres_fdw.h:PgFdwConnState`)、サンプリング方式(`contrib/postgres_fdw/postgres_fdw.h:PgFdwSamplingMethod`) |
| [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c) | `fdw_private` の配置(`contrib/postgres_fdw/postgres_fdw.c:FdwScanPrivateIndex` など)、実行状態(`contrib/postgres_fdw/postgres_fdw.c:PgFdwScanState`、`contrib/postgres_fdw/postgres_fdw.c:PgFdwModifyState`、`contrib/postgres_fdw/postgres_fdw.c:PgFdwDirectModifyState`)、コスト定数 |
| [`contrib/postgres_fdw/connection.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/connection.c) | 接続キャッシュ(`contrib/postgres_fdw/connection.c:ConnCacheEntry`)、`read_only_level`、クリーンアップの期限(`contrib/postgres_fdw/connection.c:CONNECTION_CLEANUP_TIMEOUT`) |
| [`contrib/postgres_fdw/deparse.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/deparse.c) | 照合順序の状態(`contrib/postgres_fdw/deparse.c:FDWCollateState`)、デパース文脈(`contrib/postgres_fdw/deparse.c:deparse_expr_cxt`)、別名の接頭辞(`contrib/postgres_fdw/deparse.c:REL_ALIAS_PREFIX` など) |
| [`contrib/postgres_fdw/shippable.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/shippable.c) | shippable、組み込みオブジェクト(`contrib/postgres_fdw/shippable.c:is_builtin`)、判定キャッシュ(`contrib/postgres_fdw/shippable.c:ShippableCacheEntry`) |
| [`contrib/postgres_fdw/option.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/option.c) | オプションの許可リスト(`contrib/postgres_fdw/option.c:PgFdwOption`)、`postgres_fdw.application_name` |
| [`src/include/foreign/fdwapi.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/foreign/fdwapi.h) | コールバック表(`src/include/foreign/fdwapi.h:FdwRoutine`)と各コールバックの型 |
| [`src/include/nodes/plannodes.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/nodes/plannodes.h) | プランノード `src/include/nodes/plannodes.h:ForeignScan` の `fdw_exprs`、`fdw_scan_tlist`、`fdw_recheck_quals` |
| [`doc/src/sgml/postgres-fdw.sgml`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/doc/src/sgml/postgres-fdw.sgml) | 利用者向けのオプション名と SQL 関数の説明 |

## 公開 API / エントリポイント

`contrib/postgres_fdw` 内の他のファイルからも呼ばれ、用語の意味を実質的に決めている関数は次のものである(`contrib/postgres_fdw/postgres_fdw.h` より抜粋)。

```c
extern PGconn *GetConnection(UserMapping *user, bool will_prep_stmt,
							 PgFdwConnState **state);
/* ... */
extern void classifyConditions(PlannerInfo *root,
							   RelOptInfo *baserel,
							   PgFdwRelationInfo *fpinfo,
							   List *input_conds,
							   List **remote_conds,
							   List **local_conds);
extern bool is_foreign_expr(PlannerInfo *root,
							RelOptInfo *baserel,
							PgFdwRelationInfo *fpinfo,
							Expr *expr);
extern bool is_foreign_param(PlannerInfo *root,
							 RelOptInfo *baserel,
							 Expr *expr);
/* ... */
extern bool is_shippable(Oid objectId, Oid classId, PgFdwRelationInfo *fpinfo);
```

| 関数 | 決めている用語 | ページ |
| --- | --- | --- |
| `contrib/postgres_fdw/connection.c:GetConnection` | 接続キャッシュの利用、リモートトランザクションの開始 | [3.1](3-Connection-Management/3.1-Connection-Cache-Lifecycle.md) |
| `contrib/postgres_fdw/deparse.c:classifyConditions` | `remote_conds` と `local_conds` の境界 | [6.1](6-Shippability-And-SQL-Deparsing/6.1-Expression-Safety-And-Collation.md) |
| `contrib/postgres_fdw/deparse.c:is_foreign_expr` | 「リモートで評価して安全な式」 | [6.1](6-Shippability-And-SQL-Deparsing/6.1-Expression-Safety-And-Collation.md) |
| `contrib/postgres_fdw/deparse.c:is_foreign_param` | foreign param(パラメータとして送るしかない式) | [5.6](5-Foreign-Scan-Planning/5.6-Aggregate-And-Grouping-Pushdown.md) |
| `contrib/postgres_fdw/shippable.c:is_shippable` | shippable なオブジェクト | [6.2](6-Shippability-And-SQL-Deparsing/6.2-Shippable-Object-Cache.md) |

## 主要データ構造

用語の多くは、次の型のフィールド名である。ここでは用語に関わる部分を示し、全体の解説は各ページに譲る。

### PgFdwRelationInfo(通称 fpinfo)

外部テーブルが関わるプランナーのリレーションごとに作られ、`RelOptInfo.fdw_private` に置かれる。コード中の変数名から **fpinfo** と呼ぶ。`contrib/postgres_fdw/postgres_fdw.h:PgFdwRelationInfo` からの抜粋である。

```c
typedef struct PgFdwRelationInfo
{
	/*
	 * True means that the relation can be pushed down. Always true for simple
	 * foreign scan.
	 */
	bool		pushdown_safe;

	/*
	 * Restriction clauses, divided into safe and unsafe to pushdown subsets.
	 * All entries in these lists should have RestrictInfo wrappers; that
	 * improves efficiency of selectivity and cost estimation.
	 */
	List	   *remote_conds;
	List	   *local_conds;

	/* Actual remote restriction clauses for scan (sans RestrictInfos) */
	List	   *final_remote_exprs;

	/* Bitmap of attr numbers we need to fetch from the remote server. */
	Bitmapset  *attrs_used;

	/* True means that the query_pathkeys is safe to push down */
	bool		qp_is_pushdown_safe;
	/* ... */
	double		retrieved_rows;
	Cost		rel_startup_cost;
	Cost		rel_total_cost;
	/* ... */
	List	   *joinclauses;	/* List of RestrictInfo */
	/* ... */
	List	   *grouped_tlist;
	/* ... */
	Relids		lower_subquery_rels;	/* all relids appearing in lower
										 * subqueries */
	Relids		hidden_subquery_rels;	/* relids, which can't be referred to
										 * from upper relations, used
										 * internally for equivalence member
										 * search */
	/* ... */
	int			relation_index;
} PgFdwRelationInfo;
```

`remote_conds` と `local_conds` は重ならず、分類対象の条件はどちらか一方に入る。上のリレーションをプッシュダウンできるかは、下のリレーションの `pushdown_safe` と、`local_conds` が空であることに懸かっている(`contrib/postgres_fdw/postgres_fdw.c:foreign_join_ok`、`contrib/postgres_fdw/postgres_fdw.c:foreign_grouping_ok`)。各フィールドの設定時期は [5.1](5-Foreign-Scan-Planning/5.1-Base-Relation-Size-And-PgFdwRelationInfo.md) を参照。

### ForeignScan

計画の結果はコアのプランノードに入る。`fdw_` で始まるフィールドが postgres_fdw の用語としても使われる(`src/include/nodes/plannodes.h:ForeignScan`)。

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
	/* original quals not in scan.plan.qual */
	List	   *fdw_recheck_quals;
	/* base+OJ RTIs generated by this scan */
	Bitmapset  *fs_relids;
	/* base RTIs generated by this scan */
	Bitmapset  *fs_base_relids;
	/* true if any "system column" is needed */
	bool		fsSystemCol;
} ForeignScan;
```

- `scan.scanrelid` は、外部テーブル 1 つのスキャンではその RT インデックス、結合・上位リレーションでは 0 になる(`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignPlan`)。実行側はこの値で両者を見分ける。
- `operation` が `CMD_SELECT` 以外なら直接更新である(`contrib/postgres_fdw/postgres_fdw.c:postgresPlanDirectModify`)。
- `fdw_exprs` は `params_list`、つまり `$1`、`$2` … に渡す式を順に並べたものである。詳細は [5.8](5-Foreign-Scan-Planning/5.8-ForeignScan-Plan-And-fdw-private.md)。

### ConnCacheEntry と PgFdwConnState

接続とリモートトランザクションの用語は、ほぼすべてこの 2 つのフィールドである(`contrib/postgres_fdw/connection.c:ConnCacheEntry`、`contrib/postgres_fdw/postgres_fdw.h:PgFdwConnState`)。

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

`conn` が `NULL` なら残りのフィールドに意味はない。`xact_depth` は、リモートで開いているトランザクションの深さをローカルのネストの深さと比べるための値である。`pendingAreq` は 1 接続に 1 つしかなく、これが「1 本の接続で同時に進む `FETCH` は 1 つだけ」という制約を表す。詳細は [3.1](3-Connection-Management/3.1-Connection-Cache-Lifecycle.md)、[4.1](4-Remote-Transaction-Management/4.1-Starting-Transactions-And-Savepoints.md)、[7.4](7-Foreign-Scan-Execution/7.4-Asynchronous-Execution.md)。

### FDWCollateState

式に現れる照合順序がどこから来たかを表す 3 つの状態である(`contrib/postgres_fdw/deparse.c:FDWCollateState`)。

```c
typedef enum
{
	FDW_COLLATE_NONE,			/* expression is of a noncollatable type, or
								 * it has default collation that is not
								 * traceable to a foreign Var */
	FDW_COLLATE_SAFE,			/* collation derives from a foreign Var */
	FDW_COLLATE_UNSAFE,			/* collation is non-default and derives from
								 * something other than a foreign Var */
} FDWCollateState;
```

式全体の状態が `FDW_COLLATE_UNSAFE` なら、`contrib/postgres_fdw/deparse.c:is_foreign_expr` はその式を送らない。詳細は [6.1](6-Shippability-And-SQL-Deparsing/6.1-Expression-Safety-And-Collation.md)。

## 内部構造

### 拡張の構成とオプションの用語

| 用語 | 意味 | ページ |
| --- | --- | --- |
| 外部データラッパー(FDW) | 外部データへの接続方法をまとめたカタログオブジェクト。ハンドラ、バリデータ、接続関数の OID を持つ(`src/include/foreign/foreign.h:ForeignDataWrapper`)。`CREATE EXTENSION postgres_fdw` で同名のものが 1 つ作られる。 | [2.2](2-Extension-Structure/2.2-SQL-Scripts-Versioning-And-Build.md) |
| ハンドラ | `FdwRoutine` を返す SQL 関数。postgres_fdw では `contrib/postgres_fdw/postgres_fdw.c:postgres_fdw_handler`。 | [2.1](2-Extension-Structure/2.1-FDW-Handler-And-Callbacks.md) |
| `FdwRoutine` | プランナーとエグゼキュータが呼ぶコールバックの表。提供しないものは `NULL` のままにする(`src/include/foreign/fdwapi.h:FdwRoutine`)。 | [2.1](2-Extension-Structure/2.1-FDW-Handler-And-Callbacks.md) |
| バリデータ | `OPTIONS (...)` を DDL の時点で検査する SQL 関数。未知の名前や不正な値をエラーにする(`contrib/postgres_fdw/option.c:postgres_fdw_validator`)。 | [2.3](2-Extension-Structure/2.3-Option-Validation-And-Precedence.md) |
| 外部サーバー | 接続先 1 つを表すオブジェクト。`host` などの接続オプションと、`fetch_size` などの動作オプションを持つ(`src/include/foreign/foreign.h:ForeignServer`)。 | [2.3](2-Extension-Structure/2.3-Option-Validation-And-Precedence.md) |
| ユーザーマッピング | ローカルユーザーと外部サーバーの組に認証情報を結び付けるオブジェクト(`src/include/foreign/foreign.h:UserMapping`)。`src/backend/foreign/foreign.c:GetUserMapping` は、本人用が無ければ `PUBLIC` 用を探す。 | [2.3](2-Extension-Structure/2.3-Option-Validation-And-Precedence.md) |
| 外部テーブル | リモートの表やビューに対応するローカルのリレーション。`schema_name` と `table_name` オプションでリモート側の名前を指定する(`contrib/postgres_fdw/deparse.c:deparseRelation`)。 | [6.5](6-Shippability-And-SQL-Deparsing/6.5-Target-Lists-And-Column-References.md) |
| `optcontext` | そのオプションを書けるオブジェクトの種類を、カタログの OID で表したもの。同じ名前が複数の種類で許される場合は、許可リストに複数行ある(`contrib/postgres_fdw/option.c:PgFdwOption`)。 | [2.3](2-Extension-Structure/2.3-Option-Validation-And-Precedence.md) |
| libpq オプション | `is_libpq_opt` が真のオプション。接続時にそのまま libpq へ渡る。残りは postgres_fdw 自身が解釈する(`contrib/postgres_fdw/option.c:ExtractConnectionOptions`)。 | [3.2](3-Connection-Management/3.2-Connection-Parameters-And-Session-Setup.md) |
| `postgres_fdw.application_name` | リモート接続の `application_name` を指定する GUC。サーバーオプションより優先され、`%a`、`%u` などのエスケープを使える(`contrib/postgres_fdw/option.c:process_pgfdw_appname`)。 | [3.2](3-Connection-Management/3.2-Connection-Parameters-And-Session-Setup.md) |
| 接続関数 | 外部サーバーの設定から接続文字列を作る SQL 関数。拡張 1.3 で加わり、サブスクリプションが使う(`contrib/postgres_fdw/connection.c:postgres_fdw_connection`)。 | [3.5](3-Connection-Management/3.5-Subscription-Connection-Support.md) |
| `pgfdwVersion` | SQL 関数の宣言の世代を区別する列挙型。サーバーのバージョンでも、拡張のバージョン全般でもない(`contrib/postgres_fdw/connection.c:pgfdwVersion`)。 | [2.2](2-Extension-Structure/2.2-SQL-Scripts-Versioning-And-Build.md) |

### 接続の用語

| 用語 | 意味 | ページ |
| --- | --- | --- |
| 接続キャッシュ | `PGconn` をバックエンド内に保持するハッシュ表 `contrib/postgres_fdw/connection.c:ConnectionHash`。キーはユーザーマッピングの OID で、`PUBLIC` 用のマッピングを使うローカルユーザー同士は接続を共有する。 | [3.1](3-Connection-Management/3.1-Connection-Cache-Lifecycle.md) |
| 無効化(`invalidated`) | 使用中の接続の元になったサーバーまたはマッピングの定義が変わったという印。トランザクションの終了時に接続を閉じる。使用中でなければ、印を付けずにその場で閉じる(`contrib/postgres_fdw/connection.c:pgfdw_inval_callback`)。 | [3.1](3-Connection-Management/3.1-Connection-Cache-Lifecycle.md) |
| `keep_connections` | 偽にすると、トランザクションの終了ごとに接続を閉じる。既定は真(`contrib/postgres_fdw/connection.c:pgfdw_reset_xact_state`)。 | [3.1](3-Connection-Management/3.1-Connection-Cache-Lifecycle.md) |
| リモートセッションの初期化 | 接続直後に 1 回だけ送る `SET`。`search_path` を `pg_catalog` だけにし、日付や浮動小数点数の出力形式を固定する(`contrib/postgres_fdw/connection.c:configure_remote_session`)。 | [3.2](3-Connection-Management/3.2-Connection-Parameters-And-Session-Setup.md) |
| `password_required` | 非スーパーユーザーにパスワード等の提示を求めるかを決める、マッピングのオプション。既定は真。偽にできるのはスーパーユーザーだけである(`contrib/postgres_fdw/connection.c:UserMappingPasswordRequired`)。 | [3.3](3-Connection-Management/3.3-Authentication-Checks-And-SCRAM-Pass-Through.md) |
| GSSAPI の委譲された資格情報 | クライアントが GSSAPI 認証でサーバーに委譲した資格情報。これで接続した場合は、非スーパーユーザーでもパスワードが要らない(`contrib/postgres_fdw/connection.c:pgfdw_security_check`)。 | [3.3](3-Connection-Management/3.3-Authentication-Checks-And-SCRAM-Pass-Through.md) |
| SCRAM パススルー | ローカルへの接続で得た SCRAM の鍵を使ってリモートに認証する方式。`use_scram_passthrough` で有効にし、平文のパスワードを保存せずに済む(`contrib/postgres_fdw/connection.c:UseScramPassthrough`)。 | [3.3](3-Connection-Management/3.3-Authentication-Checks-And-SCRAM-Pass-Through.md) |
| 接続の「使用中」 | `xact_depth > 0`、つまり現在のトランザクションで使ったこと。`used_in_xact` 列が示す状態で、この間は `contrib/postgres_fdw/connection.c:postgres_fdw_disconnect` でも閉じられない。 | [3.4](3-Connection-Management/3.4-Connection-SQL-Functions.md) |
| `closed` | リモートがソケットを閉じたかを示す、`postgres_fdw_get_connections` の列。検査を要求しないか、検査できないプラットフォームでは `NULL`。検査自体が失敗したときも真になる(`contrib/postgres_fdw/connection.c:pgfdw_conn_check`)。 | [3.4](3-Connection-Management/3.4-Connection-SQL-Functions.md) |
| カスタム待機イベント | リモート待ちを `pg_stat_activity` で見分けるための名前。接続中は `PostgresFdwConnect`、結果待ちは `PostgresFdwGetResult`(`contrib/postgres_fdw/connection.c:GetConnection`、`contrib/postgres_fdw/connection.c:connect_pg_server`)。 | [3.6](3-Connection-Management/3.6-Query-Execution-And-Wait-Events.md) |

### リモートトランザクションの用語

| 用語 | 意味 | ページ |
| --- | --- | --- |
| リモートトランザクション | ローカルのトランザクションが使った接続ごとに、リモートで開くトランザクション。分離レベルは最低でも `REPEATABLE READ` で、1 つのクエリ内の複数のスキャンに同じスナップショットを見せる(`contrib/postgres_fdw/connection.c:begin_remote_xact`)。 | [4.1](4-Remote-Transaction-Management/4.1-Starting-Transactions-And-Savepoints.md) |
| `xact_depth` | リモートで開いている深さ。0 はトランザクションなし、1 は最上位、2 以上はセーブポイントあり。 | [4.1](4-Remote-Transaction-Management/4.1-Starting-Transactions-And-Savepoints.md) |
| `s2`、`s3` … | リモートのセーブポイント名。番号は対応するローカルのネストの深さなので、`s1` は存在しない(`contrib/postgres_fdw/connection.c:begin_remote_xact`)。 | [4.1](4-Remote-Transaction-Management/4.1-Starting-Transactions-And-Savepoints.md) |
| `read_only_level` | 読み取り専用になっている最も外側のローカル(サブ)トランザクションの深さ。0 なら読み書き可能。接続ごとではなく、バックエンドに 1 つの変数である(`contrib/postgres_fdw/connection.c:read_only_level`)。 | [4.1](4-Remote-Transaction-Management/4.1-Starting-Transactions-And-Savepoints.md) |
| プリコミット | ローカルのコミットが確定する前の段階。リモートの `COMMIT TRANSACTION` はここで送る(`contrib/postgres_fdw/connection.c:pgfdw_xact_callback`)。 | [4.2](4-Remote-Transaction-Management/4.2-Transaction-Callbacks.md) |
| `changing_xact_state` | リモートのトランザクション状態を変えるコマンドの実行中を示す印。立ったまま残っていれば途中で失敗したということなので、以後の利用を拒み、最上位の終了時に接続を捨てる(`contrib/postgres_fdw/connection.c:pgfdw_reject_incomplete_xact_state_change`)。 | [4.3](4-Remote-Transaction-Management/4.3-Abort-Cleanup-And-Cancel.md) |
| アボートクリーンアップ | ローカルのアボート時に、実行中のクエリを取り消し、リモートをアボートし、プリペアド文を片付ける一連の処理(`contrib/postgres_fdw/connection.c:pgfdw_abort_cleanup`)。 | [4.3](4-Remote-Transaction-Management/4.3-Abort-Cleanup-And-Cancel.md) |
| `have_prep_stmt` / `have_error` | プリペアド文を作った可能性と、エラーがあった可能性。両方が真のときに限り、最上位の終了時に `DEALLOCATE ALL` を送る(`contrib/postgres_fdw/connection.c:pgfdw_xact_callback`)。 | [4.2](4-Remote-Transaction-Management/4.2-Transaction-Callbacks.md) |
| 並列コミット / 並列アボート | 終了コマンドを各接続へ先に送り、後からまとめて応答を回収する方式。`parallel_commit` と `parallel_abort` で有効にする。並列ワーカーとは無関係で、2 相コミットでもない(`contrib/postgres_fdw/connection.c:pgfdw_finish_pre_commit_cleanup`)。 | [4.4](4-Remote-Transaction-Management/4.4-Parallel-Commit-And-Abort.md) |

### プランニングの用語

| 用語 | 意味 | ページ |
| --- | --- | --- |
| プッシュダウン | 条件の評価、結合、集約、ソート、`LIMIT` などを、ローカルではなくリモート SQL の一部として実行させること。 | [5](5-Foreign-Scan-Planning.md) |
| `pushdown_safe` | そのリレーションの処理全体をリモートに任せられるかを示す fpinfo の印。ベースリレーションでは常に真(`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignRelSize`)。 | [5.1](5-Foreign-Scan-Planning/5.1-Base-Relation-Size-And-PgFdwRelationInfo.md) |
| ベース / 結合 / 上位リレーション | スキャンする表、表同士の結合、結合より後の処理(集約、最終ソート、`LIMIT` など)を表す `RelOptInfo` の区分。`src/include/nodes/pathnodes.h:IS_SIMPLE_REL`、`IS_JOIN_REL`、`IS_UPPER_REL` で見分ける。 | [5](5-Foreign-Scan-Planning.md) |
| 段階(`stage`) | 上位リレーションの処理の種類。postgres_fdw が対応するのは `UPPERREL_GROUP_AGG`、`UPPERREL_ORDERED`、`UPPERREL_FINAL` の 3 つ(`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignUpperPaths`)。 | [5.7](5-Foreign-Scan-Planning/5.7-Final-Sort-And-Limit-Pushdown.md) |
| `ForeignPath` | 外部スキャンの実行方法の候補。`add_path` でローカルの候補と競わせる(`src/include/nodes/pathnodes.h:ForeignPath`)。 | [5.2](5-Foreign-Scan-Planning/5.2-Parameterized-And-Sorted-Paths.md) |
| パラメータ化パス | 結合相手の列の値を、リモートの `WHERE` にパラメータとして渡すパス。`use_remote_estimate` が真のときだけ作る(`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignPaths`)。 | [5.2](5-Foreign-Scan-Planning/5.2-Parameterized-And-Sorted-Paths.md) |
| ソート済みパス | リモートに `ORDER BY` を実行させるパス。クエリ全体の並び順がすべて送れるか、リモート見積もりを使う場合にマージ結合に役立ちそうな 1 列の並び順で作る(`contrib/postgres_fdw/postgres_fdw.c:get_useful_pathkeys_for_relation`)。 | [5.2](5-Foreign-Scan-Planning/5.2-Parameterized-And-Sorted-Paths.md) |
| `qp_is_pushdown_safe` | クエリ全体の並び順(`query_pathkeys`)をリモートに任せられるか。後の最終ソートの判定で再利用する(`contrib/postgres_fdw/postgres_fdw.c:add_foreign_ordered_paths`)。 | [5.7](5-Foreign-Scan-Planning/5.7-Final-Sort-And-Limit-Pushdown.md) |
| リモート見積もり | `use_remote_estimate` が真のとき、実際に送る SQL に `EXPLAIN` を付けて送り、最上位ノードのコスト・行数・幅を読む方式(`contrib/postgres_fdw/postgres_fdw.c:get_remote_estimate`)。 | [5.3](5-Foreign-Scan-Planning/5.3-Cost-Estimation-And-Remote-Explain.md) |
| ローカル見積もり | `use_remote_estimate` が偽(既定)のとき、ローカルに保存した統計情報とコストパラメータから計算する方式(`contrib/postgres_fdw/postgres_fdw.c:estimate_path_cost_size`)。 | [5.3](5-Foreign-Scan-Planning/5.3-Cost-Estimation-And-Remote-Explain.md) |
| `fdw_startup_cost` / `fdw_tuple_cost` | 接続の準備と、1 行の転送にかかる手間を表す加算コスト。どちらの見積もり方式でも最後に足す。 | [5.3](5-Foreign-Scan-Planning/5.3-Cost-Estimation-And-Remote-Explain.md) |
| `retrieved_rows` | リモートから届く行数の見積もり。`local_conds` で絞った後の行数は `rows` である。 | [5.3](5-Foreign-Scan-Planning/5.3-Cost-Estimation-And-Remote-Explain.md) |
| セミジョイン | `EXISTS` や `IN` に由来し、内側に一致する行があるかだけを見る結合。リモートでは `EXISTS (SELECT NULL FROM ...)` として書く(`contrib/postgres_fdw/deparse.c:deparseFromExprForRel`)。 | [5.4](5-Foreign-Scan-Planning/5.4-Join-And-Semi-Join-Pushdown.md) |
| 関数 RTE | `FROM` 句に書いた関数。条件を満たせば、内部結合の相手としてリモートの `FROM` 句に埋め込む(`contrib/postgres_fdw/postgres_fdw.c:function_rte_pushdown_ok`)。 | [5.5](5-Foreign-Scan-Planning/5.5-Function-RTE-Pushdown.md) |
| スタブ fpinfo | fpinfo を持たない関数 RTE のために、結合相手の設定を写して作る代用品。関数側ではなく、結合リレーションの fpinfo に置く(`contrib/postgres_fdw/postgres_fdw.c:init_func_stub_fpinfo`)。 | [5.5](5-Foreign-Scan-Planning/5.5-Function-RTE-Pushdown.md) |
| `grouped_tlist` | 集約をプッシュダウンするとき、リモートの `SELECT` に並べる列のリスト(`contrib/postgres_fdw/postgres_fdw.c:foreign_grouping_ok`)。 | [5.6](5-Foreign-Scan-Planning/5.6-Aggregate-And-Grouping-Pushdown.md) |
| EPQ 用パス | 結合をプッシュダウンした `ForeignPath` に添える、ローカルで結合をやり直すためのパス。`UPDATE`、`DELETE`、行ロックのあるクエリで必要になり、見つからなければ結合を送らない(`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignJoinPaths`)。 | [5.4](5-Foreign-Scan-Planning/5.4-Join-And-Semi-Join-Pushdown.md) |
| `relation_name` | `EXPLAIN` の `Relations` に出す文字列の元。計画時には RT インデックスの数字で書いておき、印字時に名前へ置き換える(`contrib/postgres_fdw/postgres_fdw.c:postgresExplainForeignScan`)。 | [7.3](7-Foreign-Scan-Execution/7.3-Explain-Output.md) |

### 安全性判定と SQL 生成の用語

| 用語 | 意味 | ページ |
| --- | --- | --- |
| shippable | 関数・演算子・型などのオブジェクトを、リモートにも同じものがあると見なして送れること。組み込みオブジェクトか、`extensions` に挙げた拡張のメンバーが該当する(`contrib/postgres_fdw/shippable.c:is_shippable`)。 | [6.2](6-Shippability-And-SQL-Deparsing/6.2-Shippable-Object-Cache.md) |
| 組み込みオブジェクト | OID が `FirstGenbkiObjectId`(10000)未満のもの。`information_schema` のオブジェクトは含まない(`contrib/postgres_fdw/shippable.c:is_builtin`)。 | [6.2](6-Shippability-And-SQL-Deparsing/6.2-Shippable-Object-Cache.md) |
| `extensions` オプション | 両方のサーバーに互換バージョンが入っていると利用者が保証する拡張のリスト。postgres_fdw はリモート側の有無を確かめない(`contrib/postgres_fdw/option.c:ExtractExtensionList`)。 | [6.2](6-Shippability-And-SQL-Deparsing/6.2-Shippable-Object-Cache.md) |
| 安全な式(foreign expr) | リモートで評価しても結果が変わらないと見なせる式。対応するノードだけでできていて、オブジェクトが shippable で、照合順序が外部テーブルの列に由来し、可変な(volatile または stable の)関数を含まないこと(`contrib/postgres_fdw/deparse.c:is_foreign_expr`)。 | [6.1](6-Shippability-And-SQL-Deparsing/6.1-Expression-Safety-And-Collation.md) |
| foreign Var | 処理中の外部リレーションに属する列の参照。それ以外の `Var` は、送るとすればパラメータになる(`contrib/postgres_fdw/deparse.c:deparseVar`)。 | [6.1](6-Shippability-And-SQL-Deparsing/6.1-Expression-Safety-And-Collation.md) |
| foreign param | 式の最上位が `Param` か、foreign Var でない `Var` であるもの。集約をプッシュダウンするとき、リモートの `SELECT` や `GROUP BY` の列にそのままでは置けない(`contrib/postgres_fdw/deparse.c:is_foreign_param`)。 | [5.6](5-Foreign-Scan-Planning/5.6-Aggregate-And-Grouping-Pushdown.md) |
| デパース | プランナーの内部表現を SQL の文字列に戻すこと。`ruleutils.c` とは別に、送れるノードだけを扱う専用の実装を持つ(`contrib/postgres_fdw/deparse.c:deparseExpr`)。 | [6.6](6-Shippability-And-SQL-Deparsing/6.6-Expression-Constant-And-Param-Deparsing.md) |
| `params_list` | デパース中に見つけたパラメータ式のリスト。n 番目の要素が `$n` になり、同じ式は 1 つにまとめる。`NULL` を渡すと `EXPLAIN` 用のモードになる(`contrib/postgres_fdw/deparse.c:deparseParam`)。 | [6.6](6-Shippability-And-SQL-Deparsing/6.6-Expression-Constant-And-Param-Deparsing.md) |
| プレースホルダ | `EXPLAIN` 用のモードで `$n` の代わりに書く `((SELECT null::型)::型)`。値が不明な定数としてリモートに計画させる(`contrib/postgres_fdw/deparse.c:printRemotePlaceholder`)。 | [6.6](6-Shippability-And-SQL-Deparsing/6.6-Expression-Constant-And-Param-Deparsing.md) |
| `attrs_used` | ベースリレーションで取得する列の集合。出力に要る列と `local_conds` で使う列からなる(`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignRelSize`)。 | [6.5](6-Shippability-And-SQL-Deparsing/6.5-Target-Lists-And-Column-References.md) |
| `retrieved_attrs` | リモートの結果の各列が、ローカルのタプルの何番目に入るかを並べた整数リスト。外部テーブル 1 つのスキャンでは属性番号、結合や集約では 1 からの連番になる(`contrib/postgres_fdw/deparse.c:deparseTargetList`、`contrib/postgres_fdw/deparse.c:deparseExplicitTargetList`)。 | [6.5](6-Shippability-And-SQL-Deparsing/6.5-Target-Lists-And-Column-References.md) |
| `r1`、`s4`、`f3`、`c2` | リモート SQL で使う別名。`r` は外部テーブル、`s` はサブクエリ、`f` は関数 RTE、`c` はサブクエリや関数の出力列を表す(`contrib/postgres_fdw/deparse.c:REL_ALIAS_PREFIX`、`contrib/postgres_fdw/deparse.c:SUBQUERY_REL_ALIAS_PREFIX`、`contrib/postgres_fdw/deparse.c:FUNCTION_REL_ALIAS_PREFIX`、`contrib/postgres_fdw/deparse.c:SUBQUERY_COL_ALIAS_PREFIX`)。 | [6.4](6-Shippability-And-SQL-Deparsing/6.4-From-Clause-Joins-And-Subqueries.md) |
| `relation_index` | サブクエリの別名 `s<番号>` に使う番号。ベースリレーションでは RT インデックス、結合では範囲テーブルの長さに `join_rel_list` 内の位置を足した値なので、重ならない(`contrib/postgres_fdw/postgres_fdw.c:foreign_join_ok`)。 | [6.4](6-Shippability-And-SQL-Deparsing/6.4-From-Clause-Joins-And-Subqueries.md) |
| `lower_subquery_rels` | 下位のサブクエリの中に入ったリレーションの集合。その列は `s<番号>.c<番号>` で参照する(`contrib/postgres_fdw/deparse.c:is_subquery_var`)。 | [6.4](6-Shippability-And-SQL-Deparsing/6.4-From-Clause-Joins-And-Subqueries.md) |
| `hidden_subquery_rels` | セミジョインの内側にあり、`EXISTS` の外からは参照できないリレーションの集合(`contrib/postgres_fdw/postgres_fdw.c:foreign_join_ok`)。 | [6.4](6-Shippability-And-SQL-Deparsing/6.4-From-Clause-Joins-And-Subqueries.md) |

### スキャンの実行の用語

| 用語 | 意味 | ページ |
| --- | --- | --- |
| リモート SQL | リモートへ送る文。`EXPLAIN VERBOSE` では `Remote SQL` として表示される。スキャンでは、実際に送るときに `DECLARE ... CURSOR FOR` が前に付く(`contrib/postgres_fdw/postgres_fdw.c:create_cursor`)。 | [7.3](7-Foreign-Scan-Execution/7.3-Explain-Output.md) |
| `c1`、`c2` … | リモートのカーソル名。番号は全接続を通した連番で、最上位のトランザクションが終わると 0 に戻る(`contrib/postgres_fdw/connection.c:GetCursorNumber`)。 | [7.1](7-Foreign-Scan-Execution/7.1-Scan-Lifecycle-And-Cursor-Fetching.md) |
| `fetch_size` | 1 回の `FETCH` で取る行数。既定は 100。結合では両側の大きいほうを使う(`contrib/postgres_fdw/postgres_fdw.c:merge_fdw_options`)。 | [7.1](7-Foreign-Scan-Execution/7.1-Scan-Lifecycle-And-Cursor-Fetching.md) |
| `eof_reached` | カーソルを読み切ったという印。届いた行数が `fetch_size` より少なければ真になる(`contrib/postgres_fdw/postgres_fdw.c:fetch_more_data`)。 | [7.1](7-Foreign-Scan-Execution/7.1-Scan-Lifecycle-And-Cursor-Fetching.md) |
| `fetch_ct_2` | `FETCH` の回数を 2 で頭打ちにした値。1 以下なら、これまでに受け取った行がすべてメモリに残っているので、パラメータが変わらない再スキャンでは何も送らない(`contrib/postgres_fdw/postgres_fdw.c:postgresReScanForeignScan`)。 | [7.1](7-Foreign-Scan-Execution/7.1-Scan-Lifecycle-And-Cursor-Fetching.md) |
| 転送モード | 値を曖昧さのないテキストにするため、`DateStyle` などを一時的に固定すること。必ず `contrib/postgres_fdw/postgres_fdw.c:set_transmission_modes` と `contrib/postgres_fdw/postgres_fdw.c:reset_transmission_modes` を対にして使う。 | [7.2](7-Foreign-Scan-Execution/7.2-Parameter-Transmission-And-Tuple-Conversion.md) |
| `ConversionLocation` | 受け取った値の変換に失敗したとき、どの列だったかをエラーの文脈に出すための情報(`contrib/postgres_fdw/postgres_fdw.c:ConversionLocation`)。 | [7.2](7-Foreign-Scan-Execution/7.2-Parameter-Transmission-And-Tuple-Conversion.md) |
| 非同期実行 | `FETCH` を送った後、応答を待たずに `Append` や `MergeAppend` の他の子を進める方式。`async_capable` で有効にし、既定は偽(`contrib/postgres_fdw/postgres_fdw.c:postgresIsForeignPathAsyncCapable`)。 | [7.4](7-Foreign-Scan-Execution/7.4-Asynchronous-Execution.md) |
| `requestor` / `requestee` | 非同期実行で行を求める側(`Append` など)と、求められる側(`ForeignScan`)(`src/include/nodes/execnodes.h:AsyncRequest`)。 | [7.4](7-Foreign-Scan-Execution/7.4-Asynchronous-Execution.md) |
| `pendingAreq` | その接続で `FETCH` を送信済み、結果は未受信の要求。同じ接続で別の SQL を送る前に、`contrib/postgres_fdw/postgres_fdw.c:process_pending_request` で結果を受け取る。 | [7.4](7-Foreign-Scan-Execution/7.4-Asynchronous-Execution.md) |

### 更新の用語

| 用語 | 意味 | ページ |
| --- | --- | --- |
| 行単位の更新 | ローカルの `ModifyTable` が渡す行ごとに、リモートのプリペアド文を実行する方式。`UPDATE` と `DELETE` では、対象の行を `ctid` で指定する(`contrib/postgres_fdw/postgres_fdw.c:execute_foreign_modify`)。 | [8.2](8-Foreign-Table-Modification/8.2-Row-Level-Modify-Execution.md) |
| 直接更新 | `UPDATE` や `DELETE` の全体を 1 本のリモート SQL として実行し、行をローカルに取り寄せない方式。ローカルで評価する条件が残っていると使えない(`contrib/postgres_fdw/postgres_fdw.c:postgresPlanDirectModify`)。 | [8.4](8-Foreign-Table-Modification/8.4-Direct-Modify-Planning.md) |
| `ctid` | リモートの行の物理位置。行単位の更新のために、下位プランの出力に隠し列(resjunk 列)として加える(`contrib/postgres_fdw/postgres_fdw.c:postgresAddForeignUpdateTargets`)。 | [8.1](8-Foreign-Table-Modification/8.1-Updatability-And-Modify-Planning.md) |
| `pgsql_fdw_prep_<番号>` | リモートのプリペアド文の名前。番号はカーソル番号と違い、セッション中は戻らない(`contrib/postgres_fdw/postgres_fdw.c:prepare_foreign_modify`、`contrib/postgres_fdw/connection.c:GetPrepStmtNumber`)。 | [8.2](8-Foreign-Table-Modification/8.2-Row-Level-Modify-Execution.md) |
| バッチ挿入 | 複数行を 1 本の `INSERT ... VALUES (...), (...)` で送る方式。行数は `batch_size` で決め、既定の 1 はバッチなしを意味する(`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignModifyBatchSize`)。 | [8.3](8-Foreign-Table-Modification/8.3-Batch-Insert-And-Tuple-Routing.md) |
| `values_end_len` | 生成した `INSERT` 文の先頭から、最初の行の `VALUES` の終わりまでの長さ。ここに 2 行目以降を継ぎ足す(`contrib/postgres_fdw/deparse.c:rebuildInsertSql`)。 | [6.7](6-Shippability-And-SQL-Deparsing/6.7-DML-Statement-Deparsing.md) |
| タプルルーティング | パーティション表に入れた行を、該当するパーティションへ振り分けること。外部テーブルのパーティションへの挿入文は、実行時に作る(`contrib/postgres_fdw/postgres_fdw.c:postgresBeginForeignInsert`)。 | [8.3](8-Foreign-Table-Modification/8.3-Batch-Insert-And-Tuple-Routing.md) |
| `aux_fmstate` | `UPDATE` の対象でもある外部テーブルへ、同じ文で行を移して挿入するための予備の実行状態(`contrib/postgres_fdw/postgres_fdw.c:PgFdwModifyState`)。 | [8.3](8-Foreign-Table-Modification/8.3-Batch-Insert-And-Tuple-Routing.md) |
| `set_processed` | 直接更新で、更新した行数をコマンド全体の件数 `es_processed` に足すかどうか(`contrib/postgres_fdw/postgres_fdw.c:postgresIterateDirectModify`)。 | [8.5](8-Foreign-Table-Modification/8.5-Direct-Modify-Execution.md) |
| `updatable` / `truncatable` | 更新と `TRUNCATE` を許すかのオプション。既定は真。リモートを調べた結果ではなく、ローカルの宣言である(`contrib/postgres_fdw/postgres_fdw.c:postgresIsForeignRelUpdatable`、`contrib/postgres_fdw/postgres_fdw.c:postgresExecForeignTruncate`)。 | [8.1](8-Foreign-Table-Modification/8.1-Updatability-And-Modify-Planning.md)、[8.6](8-Foreign-Table-Modification/8.6-Foreign-Truncate.md) |

### 統計情報とスキーマの取り込みの用語

| 用語 | 意味 | ページ |
| --- | --- | --- |
| リモートサンプリング | `ANALYZE` の標本をリモート側で間引いてから送らせること。方式は `analyze_sampling` で選び、既定は `auto`(`contrib/postgres_fdw/postgres_fdw.c:postgresAcquireSampleRowsFunc`)。 | [9.1](9-Statistics-And-Schema-Import/9.1-Analyze-And-Remote-Sampling.md) |
| `sample_frac` | リモートで抽出する割合。目標行数をリモートの `reltuples` で割った値(`contrib/postgres_fdw/postgres_fdw.c:postgresAcquireSampleRowsFunc`)。 | [9.1](9-Statistics-And-Schema-Import/9.1-Analyze-And-Remote-Sampling.md) |
| 貯水池サンプリング | 届いた行から目標行数の標本を選ぶローカルの処理。リモートで間引いた場合も必ず通る(`contrib/postgres_fdw/postgres_fdw.c:analyze_row_processor`)。 | [9.1](9-Statistics-And-Schema-Import/9.1-Analyze-And-Remote-Sampling.md) |
| 統計情報のインポート | `import_stats` が真のとき、行を読まずにリモートの統計情報を写すこと。写せないときはサンプリングに戻る(`contrib/postgres_fdw/postgres_fdw.c:postgresImportForeignStatistics`)。 | [9.2](9-Statistics-And-Schema-Import/9.2-Remote-Statistics-Import.md) |
| `RemoteAttributeMapping` | ローカルの列と、対応するリモートの列、その統計が結果の何行目にあるかをまとめたもの(`contrib/postgres_fdw/postgres_fdw.c:RemoteAttributeMapping`)。 | [9.2](9-Statistics-And-Schema-Import/9.2-Remote-Statistics-Import.md) |
| `IMPORT FOREIGN SCHEMA` | リモートのスキーマから `CREATE FOREIGN TABLE` 文を生成する SQL コマンド。作るのは定義だけで、データは写さない(`contrib/postgres_fdw/postgres_fdw.c:postgresImportForeignSchema`)。 | [9.3](9-Statistics-And-Schema-Import/9.3-Import-Foreign-Schema.md) |

### コア由来の略語

| 略語 | 意味 | postgres_fdw での現れ方 |
| --- | --- | --- |
| RTE | 範囲テーブルエントリ(`RangeTblEntry`)。クエリに現れる表、関数などの 1 項目。 | `RTE_RELATION` か `RTE_FUNCTION` かで SQL の書き方が変わる(`contrib/postgres_fdw/deparse.c:deparseRangeTblRef`)。 |
| RT インデックス(RTI) | 範囲テーブル内の 1 から始まる番号。 | 別名 `r1` の番号。計画後にずれるので、実行側は最小値の差から補正する(`contrib/postgres_fdw/postgres_fdw.c:postgresBeginForeignScan`)。→ [5.8](5-Foreign-Scan-Planning/5.8-ForeignScan-Plan-And-fdw-private.md) |
| EC / EM | 同値クラス(`EquivalenceClass`)とそのメンバー。等しいと分かっている式の集まり。 | `ORDER BY` に使える式を、同じ EC の中から探す(`contrib/postgres_fdw/postgres_fdw.c:find_em_for_rel`)。→ [5.2](5-Foreign-Scan-Planning/5.2-Parameterized-And-Sorted-Paths.md) |
| pathkey | パスの出力の並び順を表す要素。1 つの EC と、演算子族や昇順・降順の指定を持つ。 | `ORDER BY` として送れるかを `contrib/postgres_fdw/deparse.c:is_foreign_pathkey` で調べる。→ [6.3](6-Shippability-And-SQL-Deparsing/6.3-Select-Statement-Assembly.md) |
| EPQ | EvalPlanQual。`READ COMMITTED` で行の新しい版が条件を満たすかを調べ直す仕組み(`src/backend/executor/execMain.c:EvalPlanQual`)。 | 単一の表では `fdw_recheck_quals`、結合ではローカルの結合プランで調べ直す(`contrib/postgres_fdw/postgres_fdw.c:postgresRecheckForeignScan`)。→ [5.4](5-Foreign-Scan-Planning/5.4-Join-And-Semi-Join-Pushdown.md) |
| PHV | `PlaceHolderVar`。外部結合で `NULL` になり得る式を、決まった位置で評価するための印。 | 結合ツリーの途中で評価が必要なものがあれば、結合を送らない(`contrib/postgres_fdw/postgres_fdw.c:foreign_join_ok`)。→ [5.4](5-Foreign-Scan-Planning/5.4-Join-And-Semi-Join-Pushdown.md) |
| SRF | 集合を返す関数。 | `SELECT` リストにあれば、最終ソートと `LIMIT` を送らない(`contrib/postgres_fdw/postgres_fdw.c:add_foreign_final_paths`)。→ [5.7](5-Foreign-Scan-Planning/5.7-Final-Sort-And-Limit-Pushdown.md) |
| 行全体参照 | 表の 1 行をまとめて表す、`varattno` が 0 の `Var`。 | 全列を取得する。関数 RTE では `ROW(f3.c1, ...)` の形で書く(`contrib/postgres_fdw/deparse.c:deparseColumnRef`)。→ [6.5](6-Shippability-And-SQL-Deparsing/6.5-Target-Lists-And-Column-References.md) |

### 紛らわしい用語の対比

**4 か所の `fdw_private`。** 名前は同じだが、置き場所によって中身がまったく違う。

| 置き場所 | 中身 | 作る関数 |
| --- | --- | --- |
| `RelOptInfo.fdw_private` | fpinfo(`PgFdwRelationInfo *`) | `contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignRelSize` など |
| `ForeignPath.fdw_private` | `NIL`、または最終ソートと `LIMIT` の有無を示す真偽値 2 つ(`contrib/postgres_fdw/postgres_fdw.c:FdwPathPrivateIndex`) | `contrib/postgres_fdw/postgres_fdw.c:add_foreign_ordered_paths`、`contrib/postgres_fdw/postgres_fdw.c:add_foreign_final_paths` |
| `ForeignScan.fdw_private` | SQL、`retrieved_attrs`、`fetch_size` など 6 要素(`contrib/postgres_fdw/postgres_fdw.c:FdwScanPrivateIndex`)。直接更新では別の 6 要素に差し替わる(`contrib/postgres_fdw/postgres_fdw.c:FdwDirectModifyPrivateIndex`) | `contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignPlan`、`contrib/postgres_fdw/postgres_fdw.c:postgresPlanDirectModify` |
| `ModifyTable.fdwPrivLists` の各要素 | 行単位の更新の SQL、対象列など 5 要素(`contrib/postgres_fdw/postgres_fdw.c:FdwModifyPrivateIndex`) | `contrib/postgres_fdw/postgres_fdw.c:postgresPlanForeignModify` |

**そのほかの対。**

| 組 | 違い |
| --- | --- |
| shippable / 安全な式 | shippable はオブジェクト 1 つ、安全な式は式全体についての判定である。関数が shippable でも、可変な関数なら式は安全でない。 |
| `remote_conds` / `joinclauses` | 結合の fpinfo では、前者は結合後の `WHERE` に、後者は `ON`(セミジョインでは `EXISTS` の中)に入る。内部結合では区別が不要なので、すべて `joinclauses` に移し、`remote_conds` は空にする(`contrib/postgres_fdw/postgres_fdw.c:foreign_join_ok`)。 |
| `remote_conds` / `final_remote_exprs` | 後者は `RestrictInfo` の包みを外した、実際にプランに使った条件である。パラメータ化パスの結合句も含む。直接更新の計画で使う(`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignPlan`)。 |
| `startup_cost` / `rel_startup_cost` | 後者は `fdw_startup_cost` や `fdw_tuple_cost` など、接続と転送のコストを足す前の値で、上の段階の見積もりに再利用するために残す(`contrib/postgres_fdw/postgres_fdw.c:estimate_path_cost_size`)。`total_cost` と `rel_total_cost` も同じ関係である。 |
| `fetch_size` / `batch_size` | 前者は読み取り時に 1 回で受け取る行数(既定 100)、後者は挿入時に 1 文で送る行数(既定 1)である。 |
| `invalidated` / `changing_xact_state` | 前者は設定が古くなっただけで、現在のトランザクションでは使い続けられる。後者が残った接続は状態が不明なので、使おうとするとエラーになる。 |
| 非同期実行 / 並列コミット | どちらも送信と受信を分けるが、前者はスキャンの `FETCH`、後者はトランザクションの終了コマンドが対象で、オプションも別である。 |
| foreign param / `Param` ノード | foreign param は `Param` に限らず、他の表の `Var` も含む。どちらもリモート SQL では `$n` になる。 |
| `lower_subquery_rels` / `hidden_subquery_rels` | 前者は「別名を変えれば参照できる」、後者は「上からは参照できない」リレーションである。 |

## エッジケースと不変条件

用語の定義に含まれる境界値と、名前やコメントだけで判断すると誤る点を挙げる。

### 用語に結び付いた定数

| 定数・既定値 | 値 | 意味 |
| --- | --- | --- |
| `contrib/postgres_fdw/postgres_fdw.c:DEFAULT_FDW_STARTUP_COST` | 100.0 | `fdw_startup_cost` の既定値 |
| `contrib/postgres_fdw/postgres_fdw.c:DEFAULT_FDW_TUPLE_COST` | 0.2 | `fdw_tuple_cost` の既定値 |
| `contrib/postgres_fdw/postgres_fdw.c:DEFAULT_FDW_SORT_MULTIPLIER` | 1.2 | ローカル見積もりで、リモートのソートを 20% 増しと仮定する係数 |
| `contrib/postgres_fdw/connection.c:CONNECTION_CLEANUP_TIMEOUT` | 30000 ミリ秒 | アボートクリーンアップの 1 手順を待つ上限。超えると接続が死んだと見なす |
| `contrib/postgres_fdw/connection.c:RETRY_CANCEL_TIMEOUT` | 1000 ミリ秒 | 取消要求を再送するまでの時間 |
| `src/interfaces/libpq/libpq-fe.h:PQ_QUERY_PARAM_MAX_LIMIT` | 65535 | 1 文のパラメータ数の上限。`batch_size` × 列数がこれを超えないように、バッチの行数を減らす |
| `src/include/access/transam.h:FirstGenbkiObjectId` | 10000 | 組み込みオブジェクトと見なす OID の上限(この値は含まない) |

### 不変条件

- **1 ユーザーマッピングに 1 接続。** 同じマッピングを使うスキャンはすべて同じ接続を通るので、1 つのクエリの中で同じスナップショットを共有する。逆に、同じ外部サーバーでもマッピングが違えば接続もリモートトランザクションも別になる(`contrib/postgres_fdw/connection.c:ConnCacheKey`)。
- **`xact_depth` はローカルの深さを超えない。** 使用時に `SAVEPOINT` を積んで合わせ、サブトランザクションの終了時に 1 つ減らす。深いまま残っていれば `missed cleaning up remote subtransaction` のエラーになる(`contrib/postgres_fdw/connection.c:pgfdw_subxact_callback`)。
- **`pushdown_safe` が偽の fpinfo には「検討済み」の意味がある。** 結合や上位リレーションでは、判定の前に偽のまま fpinfo を置く。`fdw_private` が `NULL` でないこと自体が、同じ判定を繰り返さないための印になる(`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignJoinPaths`、`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignUpperPaths`)。
- **負のコストは「未計算」。** `retrieved_rows`、`rel_startup_cost`、`rel_total_cost` の初期値 -1 は番兵であり、見積もりではない。
- **`fetch_size` と行数の一致は終端を意味しない。** 残りがちょうど `fetch_size` 行だと `eof_reached` は偽のままなので、続きが要求されれば 0 行を返す `FETCH` がもう 1 回送られる(`contrib/postgres_fdw/postgres_fdw.c:postgresIterateForeignScan`)。

### 名前やコメントと実装のずれ

- **`ReleaseConnection` は接続を解放しない。** 直前のコメントは参照カウントを減らすと述べるが、本体は空で、後始末はトランザクション単位で行う(`contrib/postgres_fdw/connection.c:ReleaseConnection`)。
- **`have_error` は「サブトランザクションがアボートした」だけではない。** フィールドのコメントはそう説明するが、最上位のアボートでもクリーンアップの開始時に真になる(`contrib/postgres_fdw/connection.c:pgfdw_abort_cleanup`)。
- **`use_remote_estimate` が真でも、`LIMIT` の見積もりはローカルで行うことがある。** 最終ソートを伴わない `LIMIT` では、`EXPLAIN` の往復を省くため、このフラグを一時的に偽にする(`contrib/postgres_fdw/postgres_fdw.c:add_foreign_final_paths`)。
- **`FdwScanPrivateFunctions` の添字は、最小の RT インデックスからの相対値ではない。** `contrib/postgres_fdw/postgres_fdw.c:get_functions_data` のコメントは相対値だと述べ、各要素を `Integer` 2 つと説明する。実装は 0 番から順に詰めるので、添字は計画時の RT インデックスそのものであり、要素も関数の OID を加えた 3 つである。読み出し側もこの前提で補正している(`contrib/postgres_fdw/postgres_fdw.c:get_tupdesc_for_join_scan_tuples`)。詳細は [5.5](5-Foreign-Scan-Planning/5.5-Function-RTE-Pushdown.md)。
- **`foreign_grouping_ok` が結果を書き込む先は、集約リレーションの fpinfo である。** 関数の直前のコメントは入力リレーションに保存すると述べているが、`grouped_tlist` も `pushdown_safe` も `grouped_rel` 側に設定する(`contrib/postgres_fdw/postgres_fdw.c:foreign_grouping_ok`)。

Sources:

- `contrib/postgres_fdw/postgres_fdw.c`
- `contrib/postgres_fdw/postgres_fdw.h`
- `contrib/postgres_fdw/connection.c`
- `contrib/postgres_fdw/deparse.c`
- `contrib/postgres_fdw/option.c`
- `contrib/postgres_fdw/shippable.c`
- `contrib/postgres_fdw/postgres_fdw--1.0.sql`
- `contrib/postgres_fdw/postgres_fdw--1.2--1.3.sql`
- `doc/src/sgml/postgres-fdw.sgml`
- `src/include/foreign/fdwapi.h`
- `src/include/foreign/foreign.h`
- `src/include/nodes/plannodes.h`
- `src/include/nodes/pathnodes.h`
- `src/include/nodes/execnodes.h`
- `src/include/access/transam.h`
- `src/interfaces/libpq/libpq-fe.h`
- `src/backend/foreign/foreign.c`
- `src/backend/executor/nodeForeignscan.c`
- `src/backend/executor/execMain.c`
- `src/backend/access/transam/xact.c`

<sub>Generated by deepwiki-with-muse from `postgres` @ `ca27a7437`</sub>
