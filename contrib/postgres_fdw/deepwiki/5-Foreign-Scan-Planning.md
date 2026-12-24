# 外部スキャンのプランニング

<details>
<summary>関連ソースファイル</summary>

- [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c)
- [`contrib/postgres_fdw/postgres_fdw.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.h)
- [`src/backend/optimizer/path/allpaths.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/path/allpaths.c)
- [`src/backend/optimizer/path/joinpath.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/path/joinpath.c)
- [`src/backend/optimizer/plan/createplan.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/plan/createplan.c)
- [`src/backend/optimizer/plan/planner.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/plan/planner.c)
- [`src/backend/optimizer/util/pathnode.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/util/pathnode.c)
- [`src/backend/optimizer/util/plancat.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/util/plancat.c)
- [`src/backend/optimizer/util/relnode.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/util/relnode.c)
- [`src/include/foreign/fdwapi.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/foreign/fdwapi.h)
- [`src/include/nodes/pathnodes.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/nodes/pathnodes.h)

</details>

外部テーブルを含む問い合わせを計画するとき、コアプランナーは処理段階ごとに `FdwRoutine`(`src/include/foreign/fdwapi.h:FdwRoutine`)のコールバックを呼び、postgres_fdw に「この段階までをリモートで済ませるとしたら、何行をいくらで返せるか」を尋ねる。postgres_fdw は、スキャン、結合、集約、最終ソート、`LIMIT` の各段階でリモート実行の可否を判定し、可能なら行数とコストを付けた `ForeignPath` を候補に加える。コアがそのうち 1 つを選ぶと、最後のコールバックがそれを、リモートへ送る `SELECT` 文を抱えた `ForeignScan` プランノードに変換する。

入口はコア側の `src/backend/optimizer/path/allpaths.c`、`src/backend/optimizer/path/joinpath.c`、`src/backend/optimizer/plan/planner.c`、`src/backend/optimizer/plan/createplan.c` にある 5 種類のコールバック呼び出しで、受け手はすべて `contrib/postgres_fdw/postgres_fdw.c` にある。出口は `ForeignScan` ノードで、[7 外部スキャンの実行](7-Foreign-Scan-Execution.md)がこれを読む。式を送れるかどうかの判定と SQL の文字列化は[6 プッシュダウン安全性とリモート SQL の生成](6-Shippability-And-SQL-Deparsing.md)に任せており、本セクションはそれを呼び出す側を扱う。

## コンポーネント

- [5.1 ベースリレーションのサイズ見積もりと PgFdwRelationInfo](5-Foreign-Scan-Planning/5.1-Base-Relation-Size-And-PgFdwRelationInfo.md) — `postgresGetForeignRelSize` がオプションを解決し、`WHERE` 条件をリモート用とローカル用に分け、取得列と行数を決める。以後の全段階が読む `PgFdwRelationInfo` はここで生まれる。
- [5.2 パラメータ化パスとソート済みパスの生成](5-Foreign-Scan-Planning/5.2-Parameterized-And-Sorted-Paths.md) — `postgresGetForeignPaths` が基本パスに加え、リモートに `ORDER BY` を任せるパスと、結合相手の値をパラメータとして渡すパスを作る。
- [5.3 コスト見積もりとリモート EXPLAIN](5-Foreign-Scan-Planning/5.3-Cost-Estimation-And-Remote-Explain.md) — `estimate_path_cost_size` が、リモートの `EXPLAIN` またはローカルの簡易モデルで行数・幅・コストを求める。他のコンポーネントが共通に使う計算部品である。
- [5.4 結合・セミジョインのプッシュダウン判定と EvalPlanQual 対応](5-Foreign-Scan-Planning/5.4-Join-And-Semi-Join-Pushdown.md) — `postgresGetForeignJoinPaths` と `foreign_join_ok` が、結合種別と条件を調べて結合全体を 1 つのパスにする。行の再評価用にローカル結合パスも確保する。
- [5.5 関数 RTE を含む結合のプッシュダウン](5-Foreign-Scan-Planning/5.5-Function-RTE-Pushdown.md) — 外部テーブルと `FROM` 句の関数との内部結合を扱う。`function_rte_pushdown_ok` が関数を検査し、`init_func_stub_fpinfo` が関数側の代役となる `PgFdwRelationInfo` を作る。
- [5.6 集約とグルーピングのプッシュダウン計画](5-Foreign-Scan-Planning/5.6-Aggregate-And-Grouping-Pushdown.md) — `add_foreign_grouping_paths` と `foreign_grouping_ok` が、`GROUP BY`、集約関数、`HAVING` を検査し、リモートへ要求する列 `grouped_tlist` を組み立てる。
- [5.7 最終ソートと LIMIT のプッシュダウン計画](5-Foreign-Scan-Planning/5.7-Final-Sort-And-Limit-Pushdown.md) — `add_foreign_ordered_paths` と `add_foreign_final_paths` が、最上位の `ORDER BY`、`LIMIT`/`OFFSET`、行ロック句までをリモートで済ませるパスを作る。
- [5.8 ForeignScan プランの作成と fdw_private](5-Foreign-Scan-Planning/5.8-ForeignScan-Plan-And-fdw-private.md) — `postgresGetForeignPlan` が、選ばれたパスから実行用 SQL を確定し、実行器へ渡す情報を `ForeignScan` に詰める。

## サブシステム図

実線は呼び出しまたはデータの受け渡しを表す。コアの各ファイルが段階ごとに postgres_fdw のコールバックを呼び、どの段階も `estimate_path_cost_size` で見積もる。

```mermaid
flowchart TD
    subgraph CORE["コアプランナー src/backend/optimizer"]
        AP["path/allpaths.c"]
        JP["path/joinpath.c"]
        PL["plan/planner.c"]
        CR["plan/createplan.c"]
    end
    subgraph FDW["contrib/postgres_fdw/postgres_fdw.c"]
        RS["postgresGetForeignRelSize() (5.1)"]
        GP["postgresGetForeignPaths() (5.2)"]
        GJ["postgresGetForeignJoinPaths() (5.4, 5.5)"]
        GU["postgresGetForeignUpperPaths() (5.6, 5.7)"]
        ES["estimate_path_cost_size() (5.3)"]
        FP["postgresGetForeignPlan() (5.8)"]
        BS["postgresBeginForeignScan() (7)"]
    end
    DP["deparse.c と shippable.c (6)"]
    CN["connection.c (3)"]
    AP -->|"GetForeignRelSize"| RS
    AP -->|"GetForeignPaths"| GP
    AP -->|"結合順の探索"| JP
    JP -->|"GetForeignJoinPaths"| GJ
    PL -->|"GetForeignUpperPaths"| GU
    RS --> ES
    GP --> ES
    GJ --> ES
    GU --> ES
    ES -->|"use_remote_estimate が真"| CN
    ES -->|"EXPLAIN 用 SQL"| DP
    PL -->|"選ばれたパス"| CR
    CR -->|"GetForeignPlan"| FP
    FP -->|"実行用 SQL"| DP
    FP -->|"ForeignScan"| BS
```

図では省いたが、`deparse.c` は SQL 生成のほかに、式がリモートで評価できるかを答える `is_foreign_expr` でも使われる。サイズ見積もり、パス生成、結合、集約、最終処理、プラン作成のすべてがこの関数、またはこれを使う `classifyConditions` を呼ぶ。

## データフロー

結合、集約、`ORDER BY`、`LIMIT` をすべて含み、対象の外部テーブルが同じサーバーに属する `SELECT` を例に、呼び出し順にたどる。該当する句がなければ、その段階の呼び出しは起きないか、何も追加せずに戻る。

```mermaid
sequenceDiagram
    participant CORE as "コアプランナー"
    participant FDW as "postgres_fdw.c"
    participant RM as "リモートサーバー"
    CORE->>FDW: GetForeignRelSize (外部テーブルごと)
    opt use_remote_estimate が真
        FDW->>RM: EXPLAIN SELECT ...
        RM-->>FDW: 行数、幅、コスト
    end
    FDW-->>CORE: baserel->rows と fdw_private
    CORE->>FDW: GetForeignPaths (外部テーブルごと)
    FDW-->>CORE: add_path() でスキャンのパス
    CORE->>FDW: GetForeignJoinPaths (結合の組ごと)
    FDW-->>CORE: 送れるなら結合のパス
    CORE->>FDW: GetForeignUpperPaths (UPPERREL_GROUP_AGG)
    FDW-->>CORE: 送れるなら集約のパス
    CORE->>FDW: GetForeignUpperPaths (UPPERREL_ORDERED)
    FDW-->>CORE: 送れるなら最終ソートのパス
    CORE->>FDW: GetForeignUpperPaths (UPPERREL_FINAL)
    FDW-->>CORE: 送れるなら LIMIT 込みのパス
    CORE->>CORE: get_cheapest_fractional_path() で 1 つ選ぶ
    CORE->>FDW: GetForeignPlan (選ばれた ForeignPath)
    FDW-->>CORE: ForeignScan
    Note over FDW,RM: use_remote_estimate が真なら、パスを作る各段階でも EXPLAIN を送ることがある
```

1. **サイズ見積もり。** `src/backend/optimizer/path/allpaths.c:make_one_rel` は、パスを作る前に全ベースリレーションのサイズを決める。外部テーブルの `fdwroutine` は、カタログを読む `src/backend/optimizer/util/plancat.c:get_relation_info` が先に設定している。サイズを決める `src/backend/optimizer/path/allpaths.c:set_foreign_size` は `GetForeignRelSize` を呼び、`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignRelSize` が `PgFdwRelationInfo` を作って `baserel->fdw_private` に置く([5.1](5-Foreign-Scan-Planning/5.1-Base-Relation-Size-And-PgFdwRelationInfo.md))。
2. **スキャンのパス。** 続いて `src/backend/optimizer/path/allpaths.c:set_foreign_pathlist` が `GetForeignPaths` を呼ぶ。`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignPaths` は、手順 1 の見積もりをそのまま使う基本パスを登録し、ソート済みパスと、`use_remote_estimate` が真ならパラメータ化パスを追加する([5.2](5-Foreign-Scan-Planning/5.2-Parameterized-And-Sorted-Paths.md))。
3. **結合のパス。** 結合リレーションを作るとき、`src/backend/optimizer/util/relnode.c:set_foreign_rel_properties` が両側のサーバーと実行ユーザーを照合し、合えば `fdwroutine` を引き継ぐ(片側が関数 RTE の場合も引き継ぐ)。`src/backend/optimizer/path/joinpath.c:add_paths_to_joinrel` は、ローカルの結合パスを作った後に `GetForeignJoinPaths` を呼ぶ。`contrib/postgres_fdw/postgres_fdw.c:foreign_join_ok` が真を返せばパスが加わる([5.4](5-Foreign-Scan-Planning/5.4-Join-And-Semi-Join-Pushdown.md)、[5.5](5-Foreign-Scan-Planning/5.5-Function-RTE-Pushdown.md))。
4. **集約のパス。** 全テーブルの結合が終わると `src/backend/optimizer/plan/planner.c:grouping_planner` に戻る。`src/backend/optimizer/plan/planner.c:create_ordinary_grouping_paths` は、ローカルの集約パスを作った後に `UPPERREL_GROUP_AGG` で `GetForeignUpperPaths` を呼び、`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignUpperPaths` が `contrib/postgres_fdw/postgres_fdw.c:add_foreign_grouping_paths` へ振り分ける([5.6](5-Foreign-Scan-Planning/5.6-Aggregate-And-Grouping-Pushdown.md))。
5. **最終ソートと `LIMIT` のパス。** 同じコールバックが、`src/backend/optimizer/plan/planner.c:create_ordered_paths` から `UPPERREL_ORDERED` で、`grouping_planner` の末尾から `UPPERREL_FINAL` で呼ばれる。それぞれ `contrib/postgres_fdw/postgres_fdw.c:add_foreign_ordered_paths` と `contrib/postgres_fdw/postgres_fdw.c:add_foreign_final_paths` が受ける([5.7](5-Foreign-Scan-Planning/5.7-Final-Sort-And-Limit-Pushdown.md))。
6. **パスの選択。** 最上位の問い合わせでは、`src/backend/optimizer/plan/planner.c:standard_planner` が `UPPERREL_FINAL` のリレーションから `get_cheapest_fractional_path` でパスを 1 つ選び、`create_plan` に渡す。
7. **プラン化。** 選ばれたパスの木に `ForeignPath` があれば、`src/backend/optimizer/plan/createplan.c:create_foreignscan_plan` が `GetForeignPlan` を呼ぶ。`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignPlan` は実行用 SQL を生成し、`ForeignScan` を返す。コスト、実行ユーザー、サーバー OID などはコアが後から埋める([5.8](5-Foreign-Scan-Planning/5.8-ForeignScan-Plan-And-fdw-private.md))。
8. **後続への引き渡し。** 実行の開始時に `contrib/postgres_fdw/postgres_fdw.c:postgresBeginForeignScan` がこのノードを読む。ただし `UPDATE` と `DELETE` では、計画の段階で `contrib/postgres_fdw/postgres_fdw.c:postgresPlanDirectModify` が、可能なら同じ `ForeignScan` を更新文を直接送るノードに書き換える。その場合の実行は別のコールバックが担う([8 外部テーブルの更新](8-Foreign-Table-Modification.md))。

どの段階でも、行数とコストは `contrib/postgres_fdw/postgres_fdw.c:estimate_path_cost_size` が計算する([5.3](5-Foreign-Scan-Planning/5.3-Cost-Estimation-And-Remote-Explain.md))。ただし、`LIMIT` がなく行ロック句だけの最終処理では、既存の `ForeignPath` のコストを写すので呼ばれない。

## 共有データ型

### PgFdwRelationInfo

コンポーネント間の受け渡しの中心は、`RelOptInfo.fdw_private` に置かれる `PgFdwRelationInfo` である。複数の段階で共有されるフィールドを、定義から抜粋する(`contrib/postgres_fdw/postgres_fdw.h:PgFdwRelationInfo`)。全体の定義とフィールドごとの設定時期は [5.1](5-Foreign-Scan-Planning/5.1-Base-Relation-Size-And-PgFdwRelationInfo.md) に載せている。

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
	/* ... */

	/* True means that the query_pathkeys is safe to push down */
	bool		qp_is_pushdown_safe;
	/* ... */

	/* Estimated size and cost for a scan, join, or grouping/aggregation. */
	double		rows;
	int			width;
	int			disabled_nodes;
	Cost		startup_cost;
	Cost		total_cost;

	/*
	 * Estimated number of rows fetched from the foreign server, and costs
	 * excluding costs for transferring those rows from the foreign server.
	 * These are only used by estimate_path_cost_size().
	 */
	double		retrieved_rows;
	Cost		rel_startup_cost;
	Cost		rel_total_cost;

	/* Options extracted from catalogs. */
	bool		use_remote_estimate;
	/* ... */

	/* Join information */
	RelOptInfo *outerrel;
	RelOptInfo *innerrel;
	JoinType	jointype;
	/* joinclauses contains only JOIN/ON conditions for an outer join */
	List	   *joinclauses;	/* List of RestrictInfo */
	/* ... */

	/* Upper relation information */
	UpperRelationKind stage;

	/* Grouping information */
	List	   *grouped_tlist;
	/* ... */
} PgFdwRelationInfo;
```

- `pushdown_safe`: このリレーションまでをリモートで実行できるか。次の段階は、入力のこの値を最初に確認する。
- `remote_conds` と `local_conds`: 条件の振り分け結果。前者はリモート SQL に入り、後者は取得後にローカルで評価される。`local_conds` が空でないと、上に載せられる処理が制限される。
- `qp_is_pushdown_safe`: パス生成時に `query_pathkeys` 全体を送れると判定した印。最終ソートの段階が、ベースまたは結合の入力についてこの結果を流用する。
- `rows` から `total_cost` までは転送コスト込みの見積もり、`rel_startup_cost` と `rel_total_cost` は転送コストを除いた値である。上位の処理をリモートで行うときのコストは後者を土台に組み立てる。
- `outerrel` と `innerrel`: 入力リレーションへのポインタ。上位リレーションは `outerrel` だけを使う。ここをたどると、下位の段階の `PgFdwRelationInfo` に到達できる。
- `stage`: 上位リレーションの段階。`grouped_tlist` は `UPPERREL_GROUP_AGG` でだけ設定される。

生成場所はリレーションの種類で異なる。

| リレーション | 生成する関数 | `pushdown_safe` の初期値 | 真にする場所 |
|---|---|---|---|
| ベース | `postgresGetForeignRelSize` | `true` | (常に真) |
| 結合 | `postgresGetForeignJoinPaths` | `false` | `foreign_join_ok` |
| 上位(集約) | `postgresGetForeignUpperPaths` | `false` | `foreign_grouping_ok` |
| 上位(最終ソート) | `postgresGetForeignUpperPaths` | `false` | `add_foreign_ordered_paths` |
| 上位(最終処理) | `postgresGetForeignUpperPaths` | `false` | `add_foreign_final_paths` |

### ForeignPath

各段階の成果物であり、パス生成からプラン作成へ渡るコアのノードである(`src/include/nodes/pathnodes.h:ForeignPath`)。

```c
typedef struct ForeignPath
{
	Path		path;
	Path	   *fdw_outerpath;
	List	   *fdw_restrictinfo;
	List	   *fdw_private;
} ForeignPath;
```

- `path`: 行数、コスト、並び順(`pathkeys`)、パラメータ化の情報を持つ共通部分。`path.parent` が、プラン作成時に読む `PgFdwRelationInfo` を決める。
- `fdw_outerpath`: EvalPlanQual(同時更新された行の再評価)で使うローカル結合パス。結合のパスだけが持ちうる。
- `fdw_restrictinfo`: 結合に適用される条件。`createplan.c` が疑似定数条件を取り出すために使う。
- `fdw_private`: 最終ソートと `LIMIT` のフラグ。それらを載せないパスでは `NIL` である。

`fdw_private` に入る 2 つの真偽値の並びは、次の列挙型で決まる(`contrib/postgres_fdw/postgres_fdw.c:FdwPathPrivateIndex`)。`RelOptInfo`、`ForeignPath`、`ForeignScan` はいずれも `fdw_private` という名のフィールドを持つが、中身は別物である。`ForeignScan` の側の並びは `FdwScanPrivateIndex` が決める([5.8](5-Foreign-Scan-Planning/5.8-ForeignScan-Plan-And-fdw-private.md))。

```c
enum FdwPathPrivateIndex
{
	/* has-final-sort flag (as a Boolean node) */
	FdwPathPrivateHasFinalSort,
	/* has-limit flag (as a Boolean node) */
	FdwPathPrivateHasLimit,
};
```

### PgFdwPathExtraData

最終ソートや `LIMIT` を載せたパスの見積もりを頼むときに、`estimate_path_cost_size` へ渡す追加情報である(`contrib/postgres_fdw/postgres_fdw.c:PgFdwPathExtraData`)。スキャン、結合、集約の見積もりでは `NULL` を渡す。

```c
typedef struct
{
	PathTarget *target;
	bool		has_final_sort;
	bool		has_limit;
	double		limit_tuples;
	int64		count_est;
	int64		offset_est;
} PgFdwPathExtraData;
```

`target` は最終的な出力列、`has_final_sort` と `has_limit` はリモート SQL に `ORDER BY` と `LIMIT`/`OFFSET` を含めるかどうかを表す。残りの 3 つは、コアが計算した `LIMIT`/`OFFSET` の推定値(`src/include/nodes/pathnodes.h:FinalPathExtraData`)の写しである。

## 主要な設計判断

- **安全性は下から順に積み上がる。** 結合は両側の、上位処理は入力の `pushdown_safe` が真でなければ検討されない(関数 RTE の側だけはスタブで補う)。途中の段階が送れなければ、それより上も送れない。postgres_fdw が受け付けない `UPPERREL_WINDOW` や `UPPERREL_DISTINCT` では `fdw_private` が作られないので、ウィンドウ関数や `DISTINCT` を含む問い合わせの最終ソートと `LIMIT` もリモートには送られない。
- **`local_conds` は上位のプッシュダウンを止める。** ローカルで評価すべき条件が残ると、結合、集約、`LIMIT` は条件より先に実行できない。送れない条件が 1 つあるだけで、上位の処理がまとめてローカルに戻ることがある。最終ソートは行数を変えないので、この検査を受けない。
- **postgres_fdw は候補を出すだけで、選ぶのはコアである。** 結合と上位処理では、コアがローカルのパスを先に作ってから FDW を呼ぶ。プッシュダウンが可能でも、`src/backend/optimizer/util/pathnode.c:add_path` 以降の比較で負ければ採用されない。結合で呼び出しが後になることは、EvalPlanQual 用のローカル結合パスを既存のパスから探せる理由でもある。
- **`use_remote_estimate` は精度だけでなく候補の数も変える。** 既定値は偽で、このとき計画中にリモートへは接続しない。真にすると、原則としてパスを見積もるたびにリモートの `EXPLAIN` が往復する(最終ソートを伴わない `LIMIT` は例外で、既知のコストから計算する)。その代わり、パラメータ化パスとマージ結合向けのソート済みパスも候補に加わる。
- **判定は 1 つのリレーションにつき 1 回だけである。** 結合でも上位処理でも、`fdw_private` が設定済みなら直ちに戻る。失敗した場合も `pushdown_safe` が偽の構造体が残り、検討済みの印になる。
- **プラン作成が見るのはベース、結合、集約の 3 種類だけである。** 最終ソートと `LIMIT` のパスは `path.parent` に `ordered_rel` や `final_rel` ではなく下位のリレーションを指定し、違いを `ForeignPath.fdw_private` のフラグで伝える。そのため `postgresGetForeignPlan` は、下位のリレーションの `PgFdwRelationInfo` から SQL 全体を組み立てられる。
- **見積もりと実行は同じ SQL 生成関数を使う。** リモート `EXPLAIN` の対象も実行用 SQL も `contrib/postgres_fdw/deparse.c:deparseSelectStmtForRel` が作る。異なるのは、見積もりでは `params_list` に `NULL` を渡し、パラメータをダミー値に置き換える点である。

Sources:

- `contrib/postgres_fdw/postgres_fdw.c`
- `contrib/postgres_fdw/postgres_fdw.h`
- `src/backend/optimizer/path/allpaths.c`
- `src/backend/optimizer/path/joinpath.c`
- `src/backend/optimizer/plan/createplan.c`
- `src/backend/optimizer/plan/planner.c`
- `src/backend/optimizer/util/pathnode.c`
- `src/backend/optimizer/util/plancat.c`
- `src/backend/optimizer/util/relnode.c`
- `src/include/foreign/fdwapi.h`
- `src/include/nodes/pathnodes.h`

<sub>Generated by deepwiki-with-muse from `postgres` @ `ca27a7437`</sub>
