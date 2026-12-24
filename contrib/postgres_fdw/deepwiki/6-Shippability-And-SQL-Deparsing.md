# プッシュダウン安全性とリモート SQL の生成

<details>
<summary>関連ソースファイル</summary>

- [`contrib/postgres_fdw/deparse.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/deparse.c)
- [`contrib/postgres_fdw/postgres_fdw.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.h)
- [`contrib/postgres_fdw/shippable.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/shippable.c)
- [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c)
- [`contrib/postgres_fdw/option.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/option.c)
- [`contrib/postgres_fdw/connection.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/connection.c)
- [`src/backend/optimizer/plan/createplan.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/plan/createplan.c)
- [`src/backend/optimizer/util/clauses.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/util/clauses.c)

</details>

postgres_fdw は、ローカルのプランナが持つ式やリレーションを SQL の文字列に戻し、リモートサーバーに実行させる。このセクションが扱うのは、その前後 2 つの段階である。前半は「この式をリモートで評価しても結果が変わらないか」の判定で、入口は `contrib/postgres_fdw/deparse.c:is_foreign_expr`、オブジェクト単位の判定は `contrib/postgres_fdw/shippable.c:is_shippable` が受け持つ。後半は判定を通ったものを SQL に書き出すデパースで、`SELECT` は `contrib/postgres_fdw/deparse.c:deparseSelectStmtForRel`、更新文は `contrib/postgres_fdw/deparse.c:deparseInsertSql` などの操作別の関数が作る。

入力は `contrib/postgres_fdw/postgres_fdw.c` の FDW コールバックから届く。`RelOptInfo` とそれに付随する `PgFdwRelationInfo`、条件句、パスキー、ターゲットリストである。出力は 3 つある。リモートへ送る SQL 文字列、実行時に値を送るべき式のリスト `params_list`、受信した列をローカルの列に対応づける整数リスト `retrieved_attrs` である。これらはプランノードに格納され、実行側([7 外部スキャンの実行](7-Foreign-Scan-Execution.md)、[8 外部テーブルの更新](8-Foreign-Table-Modification.md))に渡る。このセクションのコード自身は、リモートサーバーと通信しない。

## コンポーネント

安全性の判定:

- [6.1 式の安全性判定と照合順序の追跡](6-Shippability-And-SQL-Deparsing/6.1-Expression-Safety-And-Collation.md) — 式ツリーをたどってノード種別・照合順序・関数の揮発性を調べ、条件句を `remote_conds` と `local_conds` に分ける。
- [6.2 オブジェクトの shippable 判定とキャッシュ](6-Shippability-And-SQL-Deparsing/6.2-Shippable-Object-Cache.md) — 関数・演算子・型などの OID が、組み込みか `extensions` オプションに挙げた拡張のメンバーかを調べ、結果をバックエンド内のハッシュ表に保存する。

SQL の生成:

- [6.3 SELECT 文の組み立てと WHERE・GROUP BY・ORDER BY・LIMIT・行ロック句](6-Shippability-And-SQL-Deparsing/6.3-Select-Statement-Assembly.md) — `deparseSelectStmtForRel` が句を並べる順序と、各句を出力する条件を扱う。
- [6.4 FROM 句の結合とサブクエリ別名の生成](6-Shippability-And-SQL-Deparsing/6.4-From-Clause-Joins-And-Subqueries.md) — 結合の木を `JOIN ... ON`、括弧付きのサブクエリ、`EXISTS` のいずれかに書き分け、衝突しない別名を付ける。
- [6.5 ターゲットリストと列・リレーション名の生成](6-Shippability-And-SQL-Deparsing/6.5-Target-Lists-And-Column-References.md) — 取得する列を決めて `retrieved_attrs` を作り、列名とテーブル名をオプションに従ってリモートの名前へ置き換える。
- [6.6 式・定数・パラメータのデパース](6-Shippability-And-SQL-Deparsing/6.6-Expression-Constant-And-Param-Deparsing.md) — `deparseExpr` が式ノードを SQL の断片に変換し、実行時まで値の決まらない部分を `$n` に置き換える。
- [6.7 INSERT・UPDATE・DELETE・RETURNING 文のデパース](6-Shippability-And-SQL-Deparsing/6.7-DML-Statement-Deparsing.md) — `ctid` で 1 行を指定する行単位の文と、式や条件ごと送る直接更新の文を作る。

`deparse.c` には、ほかに `ANALYZE` 用(`contrib/postgres_fdw/deparse.c:deparseAnalyzeSql` など)と `TRUNCATE` 用(`contrib/postgres_fdw/deparse.c:deparseTruncateSql`)の文を作る関数もある。前者は [9 統計情報とスキーマの取り込み](9-Statistics-And-Schema-Import.md)、後者は [8 外部テーブルの更新](8-Foreign-Table-Modification.md)で扱う。

## サブシステム図

矢印は関数呼び出しまたは値の受け渡しを表す。

```mermaid
flowchart TD
    OPT["option.c<br/>ExtractExtensionList()"] -->|"拡張 OID のリスト"| PLAN
    PLAN["postgres_fdw.c<br/>計画用コールバック"]
    subgraph SAFE["安全性の判定"]
        CC["deparse.c<br/>classifyConditions()"] --> FE["deparse.c<br/>is_foreign_expr()"]
        FE -->|"OID, カタログ OID"| SH["shippable.c<br/>is_shippable()"]
        FE -->|"揮発性の検査"| CL["clauses.c<br/>contain_mutable_functions()"]
    end
    subgraph GEN["SQL の生成"]
        SEL["deparse.c<br/>deparseSelectStmtForRel()"]
        DIR["deparse.c<br/>deparseDirectUpdateSql() など"]
        ROW["deparse.c<br/>deparseInsertSql() など"]
        FROM["deparse.c<br/>deparseFromExprForRel()"]
        EXPR["deparse.c<br/>deparseExpr()"]
        SEL --> FROM
        SEL --> EXPR
        DIR --> FROM
        DIR --> EXPR
        FROM -->|"入力をサブクエリにするとき"| SEL
        FROM -->|"ON 条件"| EXPR
    end
    PLAN -->|"条件句のリスト"| CC
    PLAN -->|"個々の式"| FE
    PLAN -->|"SELECT"| SEL
    PLAN -->|"直接更新"| DIR
    PLAN -->|"行単位の更新"| ROW
    GEN -->|"SQL, params_list, retrieved_attrs"| EXEC["postgres_fdw.c<br/>実行用コールバック"]
    EXEC -->|"SQL とパラメータ値"| LIBPQ["libpq<br/>PQsendQueryParams() など"]
```

行単位の更新文だけは `deparseExpr` を通らない。`VALUES` と `SET` に並ぶのは `$n` か `DEFAULT` で、式の評価は送信前にローカルで済んでいるからである。

## データフロー

外部テーブルに対する `SELECT` を例に、計画の開始から実行までをたどる。

```mermaid
sequenceDiagram
    participant PF as "postgres_fdw.c 計画"
    participant SA as "deparse.c 安全性判定"
    participant SH as "shippable.c"
    participant DP as "deparse.c SQL 生成"
    participant EX as "postgres_fdw.c 実行"
    participant RS as "リモートサーバー"
    PF->>SA: classifyConditions に baserestrictinfo を渡す
    SA->>SH: is_shippable で関数や型の OID を照会
    SH-->>SA: true または false
    SA-->>PF: remote_conds と local_conds
    opt use_remote_estimate が有効
        PF->>DP: deparseSelectStmtForRel, params_list は NULL
        DP-->>PF: ダミー値を埋めた SELECT
        PF->>RS: EXPLAIN を付けて送信
        RS-->>PF: 行数とコスト
    end
    PF->>DP: deparseSelectStmtForRel, params_list は非 NULL
    DP-->>PF: SQL, params_list, retrieved_attrs
    PF->>EX: ForeignScan の fdw_private と fdw_exprs
    EX->>RS: DECLARE CURSOR と、テキスト化した値
    RS-->>EX: 結果の行
    EX->>EX: retrieved_attrs に従って列を対応づける
```

1. **判定の前提をそろえる。** `contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignRelSize` が `PgFdwRelationInfo` を作る。`contrib/postgres_fdw/postgres_fdw.c:apply_server_options` は、サーバーの `extensions` オプションを `contrib/postgres_fdw/option.c:ExtractExtensionList` で OID のリストに変え、`shippable_extensions` に入れる。shippable の判定はこのリストに依存するので、条件の分類より先に行う。
2. **条件を分類する。** `contrib/postgres_fdw/deparse.c:classifyConditions` が条件句ごとに `is_foreign_expr` を呼び、`remote_conds` と `local_conds` に振り分ける。続いて、出力に要る列と `local_conds` が使う列を `attrs_used` に集める。リモートで評価する条件だけが使う列は取得しない。
3. **上位の処理でも同じ判定を使う。** 結合は `contrib/postgres_fdw/postgres_fdw.c:foreign_join_ok`、集約は `contrib/postgres_fdw/postgres_fdw.c:foreign_grouping_ok`、`LIMIT` は `contrib/postgres_fdw/postgres_fdw.c:add_foreign_final_paths` が、それぞれ `is_foreign_expr` を呼んで可否を決める。結合と集約では、その結果として `outerrel`・`joinclauses`・`grouped_tlist` などが `PgFdwRelationInfo` に残り、後のデパースの材料になる([5 外部スキャンのプランニング](5-Foreign-Scan-Planning.md))。
4. **必要ならリモートに見積もらせる。** `use_remote_estimate` が有効なら、`contrib/postgres_fdw/postgres_fdw.c:estimate_path_cost_size` が `params_list` に `NULL` を渡して `SELECT` を作り、`EXPLAIN` を付けて送る。
5. **実行用の SQL を作る。** 選ばれたパスに対し、`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignPlan` が `deparseSelectStmtForRel` を呼ぶ。この関数は `SELECT` リスト、`FROM`、`WHERE`、`GROUP BY`、`HAVING`、`ORDER BY`、`LIMIT`/`OFFSET`、行ロック句の順に、1 つの `StringInfo` へ追記する。式が現れる箇所では、どの句でも `contrib/postgres_fdw/deparse.c:deparseExpr` に行き着く。
6. **プランに格納する。** SQL 文字列と `retrieved_attrs` は `ForeignScan` の `fdw_private` に、`params_list` は `fdw_exprs` に入る。式を `fdw_private` に置かないのは、後段のプランナ処理の対象から外れてしまうためである。
7. **更新なら文を差し替える。** `UPDATE`・`DELETE` では、まず `contrib/postgres_fdw/postgres_fdw.c:postgresPlanDirectModify` が直接更新を試みる。ローカルで評価する条件が無く、代入式がすべて `is_foreign_expr` を通れば、手順 6 の `SELECT` を直接更新の文で置き換える。採用できなければ `contrib/postgres_fdw/postgres_fdw.c:postgresPlanForeignModify` が行単位の文を別に作り、`SELECT` は対象行の取得に使われる。試す順序と、行トリガーなどがあれば直接更新を試さないという条件は、`src/backend/optimizer/plan/createplan.c:make_modifytable` が決めている。
8. **実行する。** `contrib/postgres_fdw/postgres_fdw.c:create_cursor` が `fdw_exprs` の値をテキストにして `PQsendQueryParams` に渡し、`contrib/postgres_fdw/postgres_fdw.c:make_tuple_from_result_row` が `retrieved_attrs` を見て、受信した列をタプルに組み立てる。

## 共有データ型

### `PgFdwRelationInfo`

リレーションごとの計画情報で、`RelOptInfo` の `fdw_private` に置かれる。安全性の判定が結果を書き込み、デパーサがそれを読む、両者の接点である。このセクションに関わるフィールドを抜粋する(`/* ... */` は省略)。全体は [5 外部スキャンのプランニング](5-Foreign-Scan-Planning.md)の配下で扱う。

`contrib/postgres_fdw/postgres_fdw.h:PgFdwRelationInfo`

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
	/* ... */
	List	   *shippable_extensions;	/* OIDs of shippable extensions */
	/* ... */
	ForeignServer *server;
	/* ... */
	/* Join information */
	RelOptInfo *outerrel;
	RelOptInfo *innerrel;
	JoinType	jointype;
	/* joinclauses contains only JOIN/ON conditions for an outer join */
	List	   *joinclauses;	/* List of RestrictInfo */
	/* ... */
	/* Grouping information */
	List	   *grouped_tlist;

	/* Subquery information */
	bool		make_outerrel_subquery; /* do we deparse outerrel as a
										 * subquery? */
	bool		make_innerrel_subquery; /* do we deparse innerrel as a
										 * subquery? */
	Relids		lower_subquery_rels;	/* all relids appearing in lower
										 * subqueries */
	Relids		hidden_subquery_rels;	/* relids, which can't be referred to
										 * from upper relations, used
										 * internally for equivalence member
										 * search */

	/*
	 * Index of the relation.  It is used to create an alias to a subquery
	 * representing the relation.
	 */
	int			relation_index;
} PgFdwRelationInfo;
```

| フィールド | 書き込む側 | 使われ方 | 詳細 |
| --- | --- | --- | --- |
| `shippable_extensions`、`server` | オプションの解析、結合・上位リレーションへの引き継ぎ | `is_shippable` の判定材料とキャッシュキー | 6.2 |
| `remote_conds`、`local_conds` | `classifyConditions`、`foreign_join_ok`、`foreign_grouping_ok` | 前者は SQL の条件になり、後者はローカルで評価される | 6.1、6.3 |
| `final_remote_exprs` | `postgresGetForeignPlan` | 直接更新の `WHERE` に再利用される | 6.7 |
| `attrs_used`、`grouped_tlist` | `postgresGetForeignRelSize`、`foreign_grouping_ok` | ベースリレーションと集約の `SELECT` リスト | 6.5 |
| `outerrel`、`innerrel`、`jointype`、`joinclauses` | `foreign_join_ok` | `FROM` 句の結合の木と `ON` 条件 | 6.4 |
| `make_*_subquery`、`lower_subquery_rels`、`relation_index` | `foreign_join_ok`(`relation_index` はベースリレーションにも設定) | サブクエリ化の指示と `s<番号>` 別名 | 6.4、6.5 |

読むときに注意が要る点が 2 つある。

- `outerrel` は結合の外側だけでなく、集約などの上位リレーションでは入力リレーションを指す。上位リレーション自身の `relids` には意味のある値が入らないので、判定もデパースも `outerrel` をたどって「自分の列」を見分ける。
- `remote_conds` が SQL のどこに現れるかは、リレーションの種類で変わる。文全体を表すリレーションがベースリレーション・外部結合・セミジョインなら `WHERE`、集約なら `HAVING` である。内部結合では `foreign_join_ok` が `joinclauses` へ移すので `ON` に現れ、`remote_conds` は空になる。`joinclauses` のコメントは外部結合の条件だけと書いているが、実際には内部結合とセミジョインの条件も入る。

### `deparse_expr_cxt`

デパース中の再帰関数に渡される文脈で、`deparse.c` の中だけで使われる。

`contrib/postgres_fdw/deparse.c:deparse_expr_cxt`

```c
typedef struct deparse_expr_cxt
{
	PlannerInfo *root;			/* global planner state */
	RelOptInfo *foreignrel;		/* the foreign relation we are planning for */
	RelOptInfo *scanrel;		/* the underlying scan relation. Same as
								 * foreignrel, when that represents a join or
								 * a base relation. */
	StringInfo	buf;			/* output buffer to append to */
	List	  **params_list;	/* exprs that will become remote Params */
} deparse_expr_cxt;
```

- `foreignrel` は文全体が表すリレーション、`scanrel` は `FROM` に現れるリレーションである。両者が異なるのは集約の場合だけで、`scanrel` は `outerrel` になる。
- `scanrel->relids` が、`Var` の書き方を決める。要素が複数なら列名を別名で修飾し、`Var` がこの集合に属さなければパラメータとして扱う(`contrib/postgres_fdw/deparse.c:deparseVar`)。
- `params_list` はリストへのポインタで、`NULL` かどうかが生成モードを表す。非 `NULL` なら実行用で、式を登録してその位置を `$n` の番号にする。`NULL` なら `EXPLAIN` 用で、`((SELECT null::型)::型)` というダミーを書く。サブクエリの生成でも同じポインタを引き継ぐため、番号は 1 つの SQL の中で通しになる。

### `retrieved_attrs`

専用の型ではなく整数の `List` だが、要素の意味が作り方によって変わる。ベースリレーションの `SELECT` ではローカルの属性番号、結合・集約では `fdw_scan_tlist` の中の位置(1 起点)である。前者は `contrib/postgres_fdw/deparse.c:deparseTargetList`、後者は `contrib/postgres_fdw/deparse.c:deparseExplicitTargetList` が作る。

## 主要な設計判断

- **許可したものだけを送る。** `contrib/postgres_fdw/deparse.c:foreign_expr_walker` は、列挙したノード種別以外を `default` で拒否する。拒否された条件はローカルで評価されるので、判定が厳しすぎても結果は正しく、転送量が増えるだけである。逆に、緩すぎると誤った結果や実行時エラーにつながる。
- **判定とデパースは対で保守する。** `deparseExpr` は、`foreign_expr_walker` が受け入れるノードをすべて文字列にできなければならない。判定だけを広げると、計画中に `unsupported expression type for deparse` のエラーになる。逆に、安全とみなすノードの分だけデパース処理を書けばよく、`deparse.c` 冒頭のコメントはこれを利点に挙げている。
- **デパーサは原則として可否を判断し直さない。** 送ってよいかはパスの作成時や計画時に決まり、結果は `PgFdwRelationInfo` とパスに残る。デパーサはそれに従って文字列を作り、矛盾を見つけたときは `Assert` か `elog(ERROR)` で止まる。
- **shippable は宣言であって、検証ではない。** 組み込みオブジェクト(OID が `FirstGenbkiObjectId` 未満)と、`extensions` に挙げた拡張のメンバーを、リモートにも同じものがあるとみなす。実際に存在するかは問い合わせない。そのため、リモートが古くて組み込み関数を持たない場合などは、リモートでの実行時に初めて失敗する。
- **shippable だけでは足りない。** `is_shippable` は揮発性も照合順序も見ない。`IMMUTABLE` でない関数は `src/backend/optimizer/util/clauses.c:contain_mutable_functions` が別に拒否し、照合順序は `foreign_expr_walker` が外部テーブルの列に由来するかを追跡する。`COLLATE` 句は、リモートに同名の照合順序があるとは限らないため、決して送らない。
- **OID ではなく名前で伝える。** 型や関数の OID が両サーバーで一致するとは仮定しない。パラメータには `$1::integer` のように型名を必ず付け、`PQsendQueryParams` には型 OID を渡さない。
- **リモートの `search_path` は `pg_catalog` だけと仮定する。** `contrib/postgres_fdw/connection.c:configure_remote_session` が接続時にそう設定する。`deparse.c` はこれを前提に、`pg_catalog` の外にある名前をスキーマ修飾する。テーブル名は常に修飾する。
- **別名は番号から機械的に作る。** 結合に加わるテーブルは `r<番号>`、サブクエリは `s<番号>`、結合に取り込んだ関数は `f<番号>` となる。引き上げられたサブクエリなどで元の名前が重複しても、衝突しない。
- **定数は環境に依存しない形で書く。** 条件・`ORDER BY`・`LIMIT`・直接更新の `SET` は、`contrib/postgres_fdw/postgres_fdw.c:set_transmission_modes` で `datestyle` や `extra_float_digits` などを固定してから書く。ただし、`SELECT` リストと `FROM` 句の関数の引数はこの対象になっておらず、そこに含まれる定数はローカルセッションの設定に従った表記になる。

Sources:

- `contrib/postgres_fdw/deparse.c`
- `contrib/postgres_fdw/postgres_fdw.h`
- `contrib/postgres_fdw/shippable.c`
- `contrib/postgres_fdw/postgres_fdw.c`
- `contrib/postgres_fdw/option.c`
- `contrib/postgres_fdw/connection.c`
- `src/backend/optimizer/plan/createplan.c`
- `src/backend/optimizer/util/clauses.c`

<sub>Generated by deepwiki-with-muse from `postgres` @ `ca27a7437`</sub>
