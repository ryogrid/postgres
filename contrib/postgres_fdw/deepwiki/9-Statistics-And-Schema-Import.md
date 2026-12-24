# 統計情報とスキーマの取り込み

<details>
<summary>関連ソースファイル</summary>

- [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c)
- [`contrib/postgres_fdw/postgres_fdw.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.h)
- [`contrib/postgres_fdw/deparse.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/deparse.c)
- [`contrib/postgres_fdw/connection.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/connection.c)
- [`contrib/postgres_fdw/option.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/option.c)
- [`doc/src/sgml/postgres-fdw.sgml`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/doc/src/sgml/postgres-fdw.sgml)
- [`src/backend/commands/analyze.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/analyze.c)
- [`src/backend/commands/foreigncmds.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/foreigncmds.c)
- [`src/backend/commands/vacuum.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/vacuum.c)
- [`src/backend/postmaster/autovacuum.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/postmaster/autovacuum.c)
- [`src/backend/statistics/attribute_stats.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/statistics/attribute_stats.c)
- [`src/backend/statistics/relation_stats.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/statistics/relation_stats.c)
- [`src/backend/catalog/heap.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/catalog/heap.c)
- [`src/backend/foreign/foreign.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/foreign/foreign.c)
- [`src/backend/optimizer/util/plancat.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/util/plancat.c)
- [`src/backend/tcop/utility.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/tcop/utility.c)
- [`src/include/foreign/fdwapi.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/foreign/fdwapi.h)
- [`src/include/nodes/parsenodes.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/nodes/parsenodes.h)

</details>

このサブシステムは、リモートテーブルに関するメタデータをローカルのシステムカタログに写す。対象は 2 種類ある。1 つは**統計情報**で、`ANALYZE` を入口とし、結果はローカルの `pg_class` と `pg_statistic` に入る。もう 1 つは**テーブル定義**で、`IMPORT FOREIGN SCHEMA` を入口とし、結果はローカルの外部テーブルになる。どちらもコアが `FdwRoutine` のコールバックを通じて postgres_fdw を呼び、postgres_fdw がリモートに `SELECT` やカーソルの文を送って材料を集める。

統計情報の経路はさらに 2 つに分かれる。既定では行の標本を取り寄せ、統計値はローカルで計算する。`import_stats` オプションを有効にすると、リモートが既に持っている統計値を読み取って書き込み、それができないときは標本方式に切り替える。取り込んだ値は、以後ローカルのプランナが読む。定義の取り込みと統計の取り込みは独立しており、`IMPORT FOREIGN SCHEMA` が統計情報まで運ぶことはない。

## コンポーネント

- [9.1 ANALYZE とリモートサンプリング](9-Statistics-And-Schema-Import/9.1-Analyze-And-Remote-Sampling.md) — ページ数の問い合わせ、`analyze_sampling` による抽出方式の決定、カーソルでの取得とローカルのリザーバサンプリング。
- [9.2 リモート統計情報の取得とインポート](9-Statistics-And-Schema-Import/9.2-Remote-Statistics-Import.md) — `import_stats` が有効なときの、リモートの `pg_class` と `pg_stats` の取得、列の対応付け、ローカルカタログへの反映、標本方式に切り替える条件。
- [9.3 IMPORT FOREIGN SCHEMA](9-Statistics-And-Schema-Import/9.3-Import-Foreign-Schema.md) — リモートのカタログの読み取りと `CREATE FOREIGN TABLE` 文の生成、コアによる絞り込みと実行。

## サブシステム図

実線は呼び出し、破線はカタログやプランナのデータ構造を介した値の受け渡しを表す。`postgres_fdw.c` は 1 つのファイルだが、担当する子ページごとに箱を分けた。

```mermaid
flowchart TD
    subgraph CORE["コア"]
        AN["analyze.c"]
        UT["utility.c"]
        FC["foreigncmds.c"]
        FO["foreign.c"]
        AS["attribute_stats.c"]
        RS["relation_stats.c"]
        PC["plancat.c"]
    end
    subgraph PGFDW["contrib/postgres_fdw"]
        P1["postgres_fdw.c: 9.1 標本取得"]
        P2["postgres_fdw.c: 9.2 統計のインポート"]
        P3["postgres_fdw.c: 9.3 スキーマ取り込み"]
        PL["postgres_fdw.c: サイズ見積もり"]
        DP["deparse.c"]
        CN["connection.c"]
    end
    LQ["src/interfaces/libpq"]
    AN -->|"先に ImportForeignStatistics"| P2
    AN -->|"false なら AnalyzeForeignTable"| P1
    P2 -->|"列統計"| AS
    P2 -->|"relpages, reltuples"| RS
    UT --> FC
    FC -->|"ImportForeignSchema"| P3
    FC -->|"LIMIT TO / EXCEPT"| FO
    FC -->|"生成文を ProcessUtility"| UT
    P1 & P2 & P3 -->|"SQL の部品"| DP
    P1 & P2 & P3 -->|"GetConnection, pgfdw_exec_query"| CN
    CN --> LQ
    AN -.->|"pg_class"| PC
    RS -.->|"pg_class"| PC
    PC -.->|"RelOptInfo の pages, tuples"| PL
```

接続の確立と再利用は [3 接続管理](3-Connection-Management.md)、リモートトランザクションの開始と終了は [4 リモートトランザクション管理](4-Remote-Transaction-Management.md) が受け持つ。取り込んだ統計を使うのは [5 外部スキャンのプランニング](5-Foreign-Scan-Planning.md) である。

## データフロー

3 つの経路の違いを先にまとめる。

| 観点 | 標本取得(9.1) | 統計のインポート(9.2) | スキーマの取り込み(9.3) |
|---|---|---|---|
| 入口 | `ANALYZE` | `ANALYZE` | `IMPORT FOREIGN SCHEMA` |
| 使う条件 | 既定。またはインポートが `false` を返したとき | `import_stats` が真 | コマンドの実行 |
| リモートから読むもの | テーブルの行、サイズ、`pg_class` | `pg_class`、`pg_stats` | `pg_namespace`、`pg_class`、`pg_attribute` など |
| 転送量の目安 | 標本の行数。間引かなければ全行 | `pg_class` の 1 行と、対象列ごとに 1 行 | 列ごとに 1 行 |
| 接続に使うユーザーマッピング | 外部テーブルの所有者 | 外部テーブルの所有者 | コマンドの実行ユーザー |
| カタログへ書く側 | コア(`do_analyze_rel`) | postgres_fdw がコアの取り込み関数を呼ぶ | コア(`ProcessUtility`) |

### ANALYZE から統計情報の更新まで

1. **インポートを試す。** `src/backend/commands/analyze.c:analyze_rel` は、対象が外部テーブルならまず `contrib/postgres_fdw/postgres_fdw.c:postgresImportForeignStatistics` を呼ぶ。`import_stats` が偽(既定)なら、リモートに触れずに `false` が返る。
2. **成功すれば終わる。** `contrib/postgres_fdw/postgres_fdw.c:fetch_remote_statistics` が統計を集め、`contrib/postgres_fdw/postgres_fdw.c:import_fetched_statistics` が反映する。`true` が返れば、そのテーブル自身を対象とする `do_analyze_rel` は省かれる。
3. **できなければ標本方式に移る。** `contrib/postgres_fdw/postgres_fdw.c:postgresAnalyzeForeignTable` がリモートのページ数を調べ、標本取得関数をコアに渡す。
4. **標本を集める。** `src/backend/commands/analyze.c:do_analyze_rel` が必要な行数を決めて `contrib/postgres_fdw/postgres_fdw.c:postgresAcquireSampleRowsFunc` を呼ぶ。この関数はできるだけリモート側で行を間引き、届いた行を目標行数以下に絞る。
5. **計算して書き込む。** 列統計の計算と、`pg_statistic` および `pg_class` の更新は、通常のテーブルと同じくコアが行う。

```mermaid
sequenceDiagram
    participant AN as "analyze.c"
    participant PF as "postgres_fdw.c"
    participant RS as "リモートサーバー"
    AN->>PF: postgresImportForeignStatistics
    alt import_stats が真で、取り込みに成功
        PF->>RS: pg_class と pg_stats を SELECT
        RS-->>PF: 計算済みの統計値
        PF->>PF: import_fetched_statistics がローカルカタログへ反映
        PF-->>AN: true
    else import_stats が偽、または取り込めない
        PF-->>AN: false
        AN->>PF: postgresAnalyzeForeignTable
        PF->>RS: SELECT pg_relation_size
        RS-->>PF: ページ数
        PF-->>AN: 標本取得関数とページ数
        AN->>PF: postgresAcquireSampleRowsFunc
        PF->>RS: 必要なら pg_class を SELECT、続いて DECLARE CURSOR と FETCH
        RS-->>PF: 標本の候補となる行
        PF-->>AN: 標本と総行数
        AN->>AN: do_analyze_rel が統計を計算して書き込む
    end
```

外部テーブルをパーティションや継承の子に持つ親の `ANALYZE` では、`src/backend/commands/analyze.c:acquire_inherited_sample_rows` が子ごとに `AnalyzeForeignTable` だけを呼ぶ。手順 1 と 2 は通らず、`import_stats` の設定にかかわらず標本方式になる。

### IMPORT FOREIGN SCHEMA から外部テーブルの作成まで

1. **権限を確かめる。** `src/backend/commands/foreigncmds.c:ImportForeignSchema` が、外部サーバーの `USAGE` 権限と、作成先スキーマの存在および `CREATE` 権限を検査する。
2. **定義を読む。** `contrib/postgres_fdw/postgres_fdw.c:postgresImportForeignSchema` がリモートスキーマの存在を確かめ、続く 1 本の `SELECT` で、対象となる全リレーションの列定義を取得する。
3. **文を作る。** リレーションごとに `CREATE FOREIGN TABLE` 文の文字列を組み立て、`List` にして返す。
4. **実行する。** コアが各文字列を構文解析し、`src/backend/foreign/foreign.c:IsImportableForeignTable` で絞り込み、作成先スキーマを上書きしてから `src/backend/tcop/utility.c:ProcessUtility` で実行する。

## 共有データ型

### FdwRoutine のコールバック

コアとの境界となる部分を抜粋する(`src/include/foreign/fdwapi.h:FdwRoutine`)。

```c
	/* Support functions for ANALYZE */
	AnalyzeForeignTable_function AnalyzeForeignTable;
	ImportForeignStatistics_function ImportForeignStatistics;

	/* Support functions for IMPORT FOREIGN SCHEMA */
	ImportForeignSchema_function ImportForeignSchema;
```

それぞれの型と、標本取得関数の型は次のとおりである(`src/include/foreign/fdwapi.h:AcquireSampleRowsFunc`、`src/include/foreign/fdwapi.h:ImportForeignStatistics_function`)。

```c
typedef int (*AcquireSampleRowsFunc) (Relation relation, int elevel,
									  HeapTuple *rows, int targrows,
									  double *totalrows,
									  double *totaldeadrows);

typedef bool (*AnalyzeForeignTable_function) (Relation relation,
											  AcquireSampleRowsFunc *func,
											  BlockNumber *totalpages);

typedef bool (*ImportForeignStatistics_function) (Relation relation,
												  List *va_cols,
												  int elevel);

typedef List *(*ImportForeignSchema_function) (ImportForeignSchemaStmt *stmt,
											   Oid serverOid);
```

- `AnalyzeForeignTable` は標本を返さない。`func` に設定した関数を、コアが目標行数を決めた後で呼ぶ 2 段構えである。`totalpages` は `pg_class.relpages` の値になるほか、親テーブルの分析では子ごとの標本数の配分に使われる。
- `ImportForeignStatistics` の戻り値は「統計をすべて反映したか」を表す。`va_cols` は `ANALYZE` に指定された列名のリストで、`NIL` なら全列である。`AnalyzeForeignTable` と `AcquireSampleRowsFunc` には列の指定が渡らないため、標本方式は列を絞った `ANALYZE` でも全列を取り寄せる。
- `ImportForeignSchema` が返す `List` の要素は SQL 文字列である。

### RelStatsColumns

[9.1](9-Statistics-And-Schema-Import/9.1-Analyze-And-Remote-Sampling.md) と [9.2](9-Statistics-And-Schema-Import/9.2-Remote-Statistics-Import.md) は、リモートの `pg_class` を読む問い合わせ `contrib/postgres_fdw/deparse.c:deparseAnalyzeInfoSql` を共用する。その結果の列番号を表すのが `contrib/postgres_fdw/postgres_fdw.c:RelStatsColumns` である。

```c
/* Column order in relation stats query */
enum RelStatsColumns
{
	RELSTATS_RELPAGES = 0,
	RELSTATS_RELTUPLES,
	RELSTATS_RELKIND,
	RELSTATS_RELHASSUBCLASS,
	RELSTATS_NUM_FIELDS,
};
```

| 列 | 標本取得での用途 | インポートでの用途 |
|---|---|---|
| `relpages` | 使わない(ページ数は `pg_relation_size` で別に求める) | ローカルの `relpages` に写す。リモートがパーティションテーブルなら `0` にする |
| `reltuples` | 抽出率の計算。リモートで間引いた場合は総行数としても報告する | ローカルの `reltuples` に写す。未解析かどうかの判定にも使う |
| `relkind` | `TABLESAMPLE` を使えるかどうかの判定 | 統計を持てる種別かどうかの判定 |
| `relhassubclass` | 使わない | 継承の親を対象外にする判定 |

`RELSTATS_NUM_FIELDS` は、両方の経路で問い合わせ結果の列数の検査に使われる。

### ImportForeignSchemaStmt

`IMPORT FOREIGN SCHEMA` の構文木は、コアと postgres_fdw の両方が読む(`src/include/nodes/parsenodes.h:ImportForeignSchemaStmt`)。

```c
typedef struct ImportForeignSchemaStmt
{
	NodeTag		type;
	char	   *server_name;	/* FDW server name */
	char	   *remote_schema;	/* remote schema name to query */
	char	   *local_schema;	/* local schema to create objects in */
	ImportForeignSchemaType list_type;	/* type of table list */
	List	   *table_list;		/* List of RangeVar */
	List	   *options;		/* list of options to pass to FDW */
} ImportForeignSchemaStmt;
```

`remote_schema` と `options` は postgres_fdw が、`server_name` と `local_schema` はコアが使う。`list_type` と `table_list`(`LIMIT TO` / `EXCEPT` の内容)は両方が見る。

### 各ページで説明する型

| 型 | 役割 | 説明 |
|---|---|---|
| `contrib/postgres_fdw/postgres_fdw.h:PgFdwSamplingMethod` | 標本の抽出方式。`postgres_fdw.c` が決め、`deparse.c` が SQL に反映する | [9.1](9-Statistics-And-Schema-Import/9.1-Analyze-And-Remote-Sampling.md) |
| `contrib/postgres_fdw/postgres_fdw.c:PgFdwAnalyzeState` | 1 回の標本取得の作業領域 | [9.1](9-Statistics-And-Schema-Import/9.1-Analyze-And-Remote-Sampling.md) |
| `contrib/postgres_fdw/postgres_fdw.c:RemoteStatsResults` | 取得した統計の一式。取得側から反映側へ渡る | [9.2](9-Statistics-And-Schema-Import/9.2-Remote-Statistics-Import.md) |
| `contrib/postgres_fdw/postgres_fdw.c:RemoteAttributeMapping` | ローカル列、リモート列、結果行の対応 | [9.2](9-Statistics-And-Schema-Import/9.2-Remote-Statistics-Import.md) |

## 主要な設計判断

- **外部テーブルの統計は自動では更新されない。** 自動解析の対象は通常のテーブルとマテリアライズドビューに限られ(`src/backend/postmaster/autovacuum.c:do_autovacuum`)、テーブル名を省いた `ANALYZE` の対象一覧にも外部テーブルは入らない(`src/backend/commands/vacuum.c:get_all_vacuum_rels`)。外部テーブル自身の統計は、名前を指定した `ANALYZE` で更新する。
- **取り込んだ直後の外部テーブルは統計を持たない。** 新しいリレーションの `reltuples` は -1 で始まる(`src/backend/catalog/heap.c:AddNewRelationTuple`)。`src/backend/optimizer/util/plancat.c:estimate_rel_size` は外部テーブルについて `pg_class` の値をそのまま返し、`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignRelSize` は、`use_remote_estimate` が無効で値が負なら 10 ページと仮定する。`IMPORT FOREIGN SCHEMA` の後に `ANALYZE` を実行する意味はここにある。
- **統計のインポートは最適化であり、標本方式が受け皿になる。** リモートの種別やバージョンなど、想定済みの理由で取り込めない場合は `WARNING` を出して標本方式に移る。一方、リモートへの問い合わせ自体の失敗は `ERROR` になり、切り替えは起きない。
- **速さと鮮度は交換関係にある。** インポートは行を転送しない代わりに、リモートの統計が古ければ古い値を写す。鮮度の確保は利用者の責任とされる(`doc/src/sgml/postgres-fdw.sgml` の `import_stats`)。標本方式でもリモートで間引いた場合、列統計は実際に読んだ行から計算されるが、総行数にはリモートの `reltuples` がそのまま入る。
- **定義の取り込みではカタログに直接書かない。** postgres_fdw は SQL 文字列を返すだけで、コアは `CREATE FOREIGN TABLE` 以外の文を拒否する。絞り込みの最終判断もコアにあり、リモートの `WHERE` 句に書く条件は無駄な処理を省くためのものである。ただし、パーティションを除外する条件は postgres_fdw だけが付ける。
- **名前の対応はオプションに残す。** 取り込んだ外部テーブルには、必ず `schema_name`、`table_name`、`column_name` が付く。そのためローカルで改名しても対応は切れない。この名前は、後の `ANALYZE` が送る SQL にも使われる(`contrib/postgres_fdw/deparse.c:deparseRelation`、`contrib/postgres_fdw/deparse.c:deparseAnalyzeSql`)。
- **オプションの置き場所が異なる。** `analyze_sampling` と `import_stats` はサーバーまたは外部テーブルに保存され、テーブル側の指定が優先する(`contrib/postgres_fdw/option.c:InitPgFdwOptions`)。`import_collate`、`import_default`、`import_generated`、`import_not_null` は `IMPORT FOREIGN SCHEMA` 文の `OPTIONS` にだけ書け、保存されない。`import_stats` は名前が似ているが前者であり、文のオプションに書くとエラーになる。

オプション全般は [2 拡張の構成とオプション](2-Extension-Structure.md)、リモートのバージョンによる違いは [11 リモートサーバーのバージョン互換性と制約](11-Cross-Version-Compatibility-And-Limitations.md)、途中で失敗したときの後始末は [10 エラー処理とリソース解放](10-Error-Handling-And-Resource-Cleanup.md) を参照。

Sources:

- contrib/postgres_fdw/postgres_fdw.c
- contrib/postgres_fdw/postgres_fdw.h
- contrib/postgres_fdw/deparse.c
- contrib/postgres_fdw/connection.c
- contrib/postgres_fdw/option.c
- doc/src/sgml/postgres-fdw.sgml
- src/backend/commands/analyze.c
- src/backend/commands/foreigncmds.c
- src/backend/commands/vacuum.c
- src/backend/postmaster/autovacuum.c
- src/backend/statistics/attribute_stats.c
- src/backend/statistics/relation_stats.c
- src/backend/catalog/heap.c
- src/backend/foreign/foreign.c
- src/backend/optimizer/util/plancat.c
- src/backend/tcop/utility.c
- src/include/foreign/fdwapi.h
- src/include/nodes/parsenodes.h

<sub>Generated by deepwiki-with-muse from `postgres` @ `ca27a7437`</sub>
