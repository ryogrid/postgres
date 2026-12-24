# リモートサーバーのバージョン互換性と制約

<details>
<summary>関連ソースファイル</summary>

- [`contrib/postgres_fdw/connection.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/connection.c)
- [`contrib/postgres_fdw/deparse.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/deparse.c)
- [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c)
- [`contrib/postgres_fdw/postgres_fdw.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.h)
- [`contrib/postgres_fdw/shippable.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/shippable.c)
- [`doc/src/sgml/postgres-fdw.sgml`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/doc/src/sgml/postgres-fdw.sgml)
- [`src/backend/commands/analyze.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/analyze.c)
- [`src/backend/commands/portalcmds.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/portalcmds.c)
- [`src/backend/optimizer/util/plancat.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/util/plancat.c)
- [`src/backend/statistics/attribute_stats.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/statistics/attribute_stats.c)
- [`src/backend/statistics/relation_stats.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/statistics/relation_stats.c)
- [`src/backend/tcop/pquery.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/tcop/pquery.c)
- [`src/include/access/transam.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/access/transam.h)
- [`src/include/catalog/pg_attribute.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/catalog/pg_attribute.h)
- [`src/interfaces/libpq/fe-connect.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/interfaces/libpq/fe-connect.c)
- [`src/interfaces/libpq/fe-exec.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/interfaces/libpq/fe-exec.c)
- [`src/interfaces/libpq/libpq-fe.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/interfaces/libpq/libpq-fe.h)

</details>

postgres_fdw は、自分とは異なるメジャーバージョンの PostgreSQL にも接続できる。そのための仕組みは、互換層のようなまとまったモジュールではない。接続後に libpq の `PQserverVersion()` を呼び、その整数値で送る SQL や設定値を切り替える判定が、`connection.c` と `postgres_fdw.c` に散らばっている。一方、プランニングと SQL の生成(`deparse.c`、`shippable.c`)はリモートのバージョンを一切見ない。このページは、拡張に存在するバージョン判定をすべて列挙し、判定が**ない**ために起きる失敗と、バージョンによらない機能上の制約をまとめる。

## 責務

- **セッション設定の切り替え。** `contrib/postgres_fdw/connection.c:configure_remote_session` は、`intervalstyle` を 8.4 以降にだけ送り、`extra_float_digits` を 9.0 以降なら 3、それより古ければ 2 にする。
- **トランザクション特性の切り替え。** `contrib/postgres_fdw/connection.c:begin_remote_xact` は、`DEFERRABLE` を 9.1 以降にだけ付ける。
- **再スキャン方法の切り替え。** `contrib/postgres_fdw/postgres_fdw.c:postgresReScanForeignScan` は、15 未満ならカーソルを巻き戻し、15 以降なら閉じて作り直す。
- **ANALYZE の抽出方式の切り替え。** `contrib/postgres_fdw/postgres_fdw.c:postgresAcquireSampleRowsFunc` は、9.5 未満に `TABLESAMPLE` を送らない。
- **統計インポートの可否と SQL の切り替え。** `contrib/postgres_fdw/postgres_fdw.c:fetch_remote_statistics` と `contrib/postgres_fdw/postgres_fdw.c:fetch_attstats` は、9.1、9.2、12、14、17 を境に挙動を変える。
- **スキーマ取り込みのカタログ問い合わせの切り替え。** `contrib/postgres_fdw/postgres_fdw.c:postgresImportForeignSchema` は、9.1、10、12 を境に参照する列を変える。
- **対応できない組み合わせの扱い。** 判定の結果は、機能を黙って省く、代替手段を使う、`WARNING` を出してサンプリングに切り替える、`ERROR` にする、のいずれかになる。判定がない箇所では、リモートが返したエラーがそのままローカルのエラーになる。

## 処理フロー

### バージョン番号の取得と利用

バージョン番号を得るための専用の問い合わせはない。サーバーが接続時に通知する `server_version` パラメータを libpq が整数に変換して `PGconn` に保存し、postgres_fdw は必要になるたびに読み出す。

```mermaid
sequenceDiagram
    participant EX as "postgres_fdw.c"
    participant CN as "connection.c"
    participant LP as "libpq"
    participant RS as "リモートサーバー"
    EX->>CN: GetConnection()
    opt キャッシュに接続がない
        CN->>LP: connect_pg_server() から接続開始
        LP->>RS: 接続と認証
        RS-->>LP: server_version の通知
        LP->>LP: pqSaveParameterStatus() が sversion を設定
        CN->>LP: configure_remote_session() で PQserverVersion()
        CN->>RS: SET search_path, timezone, datestyle
        opt 80400 以上
            CN->>RS: SET intervalstyle = postgres
        end
        CN->>RS: SET extra_float_digits = 3 または 2
    end
    opt リモートトランザクションが未開始
        CN->>LP: begin_remote_xact() で DEFERRABLE 時だけ PQserverVersion()
        CN->>RS: START TRANSACTION, 90100 以上なら DEFERRABLE も可
    end
    CN-->>EX: PGconn
    EX->>LP: 処理ごとに PQserverVersion()
    EX->>RS: バージョンに応じた SQL
```

1. `src/interfaces/libpq/fe-exec.c:pqSaveParameterStatus` は `server_version` の文字列を `sscanf` で分解する。3 要素の `9.6.1` は `(100 * 9 + 6) * 100 + 1` で `90601`、2 要素で先頭が 10 以上の `10.1` は `100001`、`10devel` のような 1 要素は `100000` になる。どの形にも合わなければ 0(不明)である。
2. `src/interfaces/libpq/fe-connect.c:PQserverVersion` はこの値を返す。接続が `NULL` か `CONNECTION_BAD` のときは 0 を返す。
3. `configure_remote_session` が呼ばれるのは新しい接続を作ったときだけである。`begin_remote_xact` は `GetConnection` のたびに呼ばれるが、`START TRANSACTION` を組み立てるのはリモートトランザクションがまだ開いていないときに限られる。バージョンを読むのも、その中でローカルのトランザクションが `DEFERRABLE` のときだけである。
4. 以後の判定は、スキャンの再開、`ANALYZE`、`IMPORT FOREIGN SCHEMA` という実行時の処理の中で行われる。

### 判定の一覧

拡張内の `PQserverVersion` の呼び出しは 8 か所で、`connection.c` に 2 か所、`postgres_fdw.c` に 6 か所ある。得た値との比較を境界の古い順に並べると、次の表になる。

| 境界値 | 関数 | 境界以上 | 境界未満 |
| --- | --- | --- | --- |
| `80400`(8.4) | `configure_remote_session` | `SET intervalstyle = postgres` を送る | 送らない |
| `90000`(9.0) | `configure_remote_session` | `SET extra_float_digits = 3` | `SET extra_float_digits = 2` |
| `90100`(9.1) | `begin_remote_xact` | ローカルが `DEFERRABLE` なら同じ指定を付ける | 指定を黙って省く |
| `90100`(9.1) | `fetch_remote_statistics` | 列統計を取得する | `WARNING` を出してサンプリングに切り替える |
| `90100`(9.1) | `postgresImportForeignSchema` | `import_collate` の指定に従う | `import_collate` を強制的に `false` にする |
| `90200`(9.2) | `fetch_attstats` | 要素統計の 3 列を取得する | 3 列とも `NULL` にする |
| `90500`(9.5) | `postgresAcquireSampleRowsFunc` | `TABLESAMPLE` を使える | `auto` は `random()` になり、`system` / `bernoulli` の明示は `ERROR` |
| `100000`(10) | `postgresImportForeignSchema` | `LIMIT TO` でなければパーティションを除外する | `relispartition` を参照しない |
| `120000`(12) | `fetch_attstats` | `attname COLLATE "C"` | `attname::text COLLATE "C"` |
| `120000`(12) | `postgresImportForeignSchema` | `attgenerated` を取得する | その位置に `NULL` を置く |
| `140000`(14) | `fetch_remote_statistics` | `reltuples` が -1 なら未解析とみなす | `reltuples` が 0 なら未解析とみなす |
| `150000`(15) | `postgresReScanForeignScan` | `CLOSE` してカーソルを作り直す | `MOVE BACKWARD ALL` で巻き戻す |
| `170000`(17) | `fetch_attstats` | 範囲型の統計 3 列を取得する | 3 列とも `NULL` にする |

`deparse.c`、`shippable.c`、`option.c` にはバージョン判定が 1 つもない。最も新しい境界は 17 で、それより新しいリモートを特別扱いする箇所はない。

### 再スキャン: 14 以前と 15 以降の違い

入れ子ループの内側などで外部スキャンが再開されるとき、`postgresReScanForeignScan` は次のように分岐する。

```mermaid
flowchart TD
    A["postgresReScanForeignScan()"] --> B{"cursor_exists?"}
    B -->|"いいえ"| Z["何もしない"]
    B -->|"はい"| C{"chgParam が NULL でない?"}
    C -->|"はい"| D["CLOSE cN, cursor_exists = false"]
    C -->|"いいえ"| E{"fetch_ct_2 > 1?"}
    E -->|"いいえ"| F["next_tuple = 0: 手元の行を再利用"]
    E -->|"はい"| G{"PQserverVersion() < 150000?"}
    G -->|"はい"| H["MOVE BACKWARD ALL IN cN"]
    G -->|"いいえ"| D
    D --> I["pgfdw_exec_query()、手元の行を破棄"]
    H --> I
    I --> J["postgresIterateForeignScan()"]
    J -->|"cursor_exists が false"| K["create_cursor()"]
    J -->|"cursor_exists が true"| L["fetch_more_data()"]
    K --> L
```

バージョンを見るのは、パラメータが変わっておらず、かつ 2 回以上 `FETCH` した場合だけである。関数内のコメントは理由をこう説明する。14 以前なら巻き戻しで足りる。それより新しいサーバーで巻き戻せるのはスクロール可能なカーソルに限られ、postgres_fdw にはそれを調べる手段がないので、常に作り直す。

カーソルの宣言は `DECLARE cN CURSOR FOR ...` で、`SCROLL` も `NO SCROLL` も付けない(`contrib/postgres_fdw/postgres_fdw.c:create_cursor`)。このスナップショットのサーバーは、行ロックがなく、プランが逆方向の走査に対応している場合だけスクロール可能とする(`src/backend/commands/portalcmds.c:PerformCursorOpen`)。スクロール不可のカーソルを進んだ後に巻き戻すと、`src/backend/tcop/pquery.c:DoPortalRewind` が `cursor can only scan forward` のエラーにする。

このため、同じクエリでも、リモートが 15 以降で結果が 1 回の `FETCH` に収まらなければ、再スキャンのたびにリモートのクエリが新しいカーソルで実行し直される。スキャンの状態遷移の全体は [7 外部スキャンの実行](7-Foreign-Scan-Execution.md) で扱う。

### ANALYZE: 統計インポートからサンプリングまで

`ANALYZE` は 2 段構えである。`src/backend/commands/analyze.c:analyze_rel` はまず `ImportForeignStatistics` を呼び、`false` が返れば `AnalyzeForeignTable` によるサンプリングに進む。リモートが古いために統計を取り込めない場合も、`ANALYZE` 自体は失敗しない。

```mermaid
flowchart TD
    A["analyze_rel()"] --> B["postgresImportForeignStatistics()"]
    B -->|"import_stats が有効"| C["fetch_remote_statistics()"]
    B -->|"無効(既定)"| S["postgresAcquireSampleRowsFunc()"]
    C --> D{"reltuples > 0 で対象列がある?"}
    D -->|"はい"| E{"90100 未満?"}
    D -->|"いいえ"| G{"未解析を表す値?"}
    E -->|"はい"| W["WARNING を出して false"]
    E -->|"いいえ"| F["fetch_attstats(): 90200, 120000, 170000 で SQL を変更"]
    G -->|"140000 未満で 0、以降で -1"| W
    G -->|"それ以外"| R["リレーション統計だけ取り込む"]
    F --> I["import_fetched_statistics()"]
    R --> I
    W --> S
    S --> T{"SYSTEM / BERNOULLI 指定で 90500 未満?"}
    T -->|"はい"| X["ERROR"]
    T -->|"いいえ"| U["抽出方式を決めて deparseAnalyzeSql()"]
```

図ではバージョンに関係する分岐だけを示した。relkind、継承、エンコーディングの検査や、列統計が欠けている場合の扱いは [9 統計情報とスキーマの取り込み](9-Statistics-And-Schema-Import.md) を参照されたい。

## 主要ファイル

| ファイル | 役割 |
| --- | --- |
| `contrib/postgres_fdw/connection.c` | セッション設定の `contrib/postgres_fdw/connection.c:configure_remote_session`、トランザクション開始の `contrib/postgres_fdw/connection.c:begin_remote_xact`、`DEALLOCATE ALL` を送り、`PREPARE TRANSACTION` を拒否する `contrib/postgres_fdw/connection.c:pgfdw_xact_callback` |
| `contrib/postgres_fdw/postgres_fdw.c` | 再スキャン、`ANALYZE`、統計インポート、スキーマ取り込みのバージョン判定。`WITH TIES` を送らない判断は `contrib/postgres_fdw/postgres_fdw.c:add_foreign_final_paths` |
| `contrib/postgres_fdw/deparse.c` | バージョンを見ずに SQL を生成する。古いリモートへの言及は `contrib/postgres_fdw/deparse.c:deparseLockingClause` と `contrib/postgres_fdw/deparse.c:deparseAnalyzeSizeSql` のコメントにある |
| `contrib/postgres_fdw/shippable.c` | 組み込みオブジェクトを無条件に送信可とする `contrib/postgres_fdw/shippable.c:is_builtin` |
| `src/interfaces/libpq/fe-exec.c` | `server_version` を整数に変換する `src/interfaces/libpq/fe-exec.c:pqSaveParameterStatus` |
| `src/interfaces/libpq/fe-connect.c` | 値を返す `src/interfaces/libpq/fe-connect.c:PQserverVersion` |
| `doc/src/sgml/postgres-fdw.sgml` | 対応バージョンの公式な説明。「Cross-Version Compatibility」の節 |

## 公開 API / エントリポイント

バージョン判定そのものを外部に公開する関数はない。判定に使う値は libpq の次の関数から得る(`src/interfaces/libpq/libpq-fe.h:PQserverVersion`)。

```c
extern int	PQserverVersion(const PGconn *conn);
```

判定を含む処理に入る口は以下のとおりである。

| 入口 | 呼ばれる契機 | 関係する境界 |
| --- | --- | --- |
| `GetConnection` | リモートへのアクセス全般 | 8.4、9.0、9.1 |
| `postgresReScanForeignScan` | 外部スキャンの再開 | 15 |
| `postgresAcquireSampleRowsFunc` | `ANALYZE` のサンプリング | 9.5 |
| `postgresImportForeignStatistics` | `import_stats` が有効な `ANALYZE` | 9.1、9.2、12、14、17 |
| `postgresImportForeignSchema` | `IMPORT FOREIGN SCHEMA` | 9.1、10、12 |

内部関数のうち、バージョン番号を引数で受け取るのは `contrib/postgres_fdw/postgres_fdw.c:fetch_attstats` だけである。

```c
static PGresult *
fetch_attstats(PGconn *conn, int server_version_num,
			   const char *remote_schemaname, const char *remote_relname,
			   const char *column_list)
```

## 主要データ構造

リモートのバージョンを長期間保持する構造体はない。接続キャッシュのエントリ `contrib/postgres_fdw/connection.c:ConnCacheEntry` にも、プランニング情報の `contrib/postgres_fdw/postgres_fdw.h:PgFdwRelationInfo` にもバージョンのフィールドはなく、値の所在は `PGconn` である。例外は、統計インポートの間だけ使われる次の構造体である。

### RemoteStatsResults

`contrib/postgres_fdw/postgres_fdw.c:RemoteStatsResults`

```c
/* Results that are returned from a foreign statistics scan */
typedef struct
{
	int			version;		/* version of remote server */
	BlockNumber relpages;		/* # of pages in remote table */
	double		reltuples;		/* # of tuples in remote table */
	PGresult   *rel;			/* result for relation stats query */
	PGresult   *att;			/* result for attribute stats query */
} RemoteStatsResults;
```

- `version`: `fetch_remote_statistics` が接続直後に `PQserverVersion` の値を入れる。`contrib/postgres_fdw/postgres_fdw.c:import_fetched_statistics` は、これをコアの `import_attribute_statistics` と `import_relation_statistics` の `version` 引数に渡す。ただしコア側のコメントによれば、この引数は現時点では無視され、将来、古い統計を正しく解釈するために使う余地として残されている(`src/backend/statistics/attribute_stats.c:import_attribute_statistics`、`src/backend/statistics/relation_stats.c:import_relation_statistics`)。
- `reltuples`: 意味が `version` に依存する。14 以降は -1 が未解析、0 が空のテーブルを表す。14 未満の 0 は未解析か空かを区別できないため、未解析とみなす。
- `rel` / `att`: リモートの結果である。`att` は、列統計の取得まで進まなかった場合は `NULL` のままになる。

### AttStatsColumns

`contrib/postgres_fdw/postgres_fdw.c:AttStatsColumns` は、列統計の問い合わせ結果の列位置を定める。

```c
/* Column order in attribute stats query */
enum AttStatsColumns
{
	ATTSTATS_ATTNAME = 0,
	ATTSTATS_NULL_FRAC,
	ATTSTATS_AVG_WIDTH,
	ATTSTATS_N_DISTINCT,
	ATTSTATS_MOST_COMMON_VALS,
	ATTSTATS_MOST_COMMON_FREQS,
	ATTSTATS_HISTOGRAM_BOUNDS,
	ATTSTATS_CORRELATION,
	ATTSTATS_MOST_COMMON_ELEMS,
	ATTSTATS_MOST_COMMON_ELEM_FREQS,
	ATTSTATS_ELEM_COUNT_HISTOGRAM,
	ATTSTATS_RANGE_LENGTH_HISTOGRAM,
	ATTSTATS_RANGE_EMPTY_FRAC,
	ATTSTATS_RANGE_BOUNDS_HISTOGRAM,
	ATTSTATS_NUM_FIELDS,
};
```

不変条件は、**リモートのバージョンによらず結果の列数が `ATTSTATS_NUM_FIELDS`(14)になる**ことである。`ATTSTATS_MOST_COMMON_ELEMS` からの 3 列は 9.2 未満で、`ATTSTATS_RANGE_LENGTH_HISTOGRAM` からの 3 列は 17 未満で `NULL` になる。`fetch_attstats` は列数を検査し、違えば `unexpected result from fetch_attstats query` のエラーにする。

### PgFdwSamplingMethod

`contrib/postgres_fdw/postgres_fdw.h:PgFdwSamplingMethod` は、`ANALYZE` のサンプリング方式である。

```c
/*
 * Method used by ANALYZE to sample remote rows.
 */
typedef enum PgFdwSamplingMethod
{
	ANALYZE_SAMPLE_OFF,			/* no remote sampling */
	ANALYZE_SAMPLE_AUTO,		/* choose by server version */
	ANALYZE_SAMPLE_RANDOM,		/* remote random() */
	ANALYZE_SAMPLE_SYSTEM,		/* TABLESAMPLE system */
	ANALYZE_SAMPLE_BERNOULLI,	/* TABLESAMPLE bernoulli */
} PgFdwSamplingMethod;
```

`ANALYZE_SAMPLE_AUTO` は `deparseAnalyzeSql` に渡る前に必ず別の値に解決される。コメントは「サーバーのバージョンで選ぶ」とだけ書くが、実際にはリモートのリレーションの種別と `reltuples` も見る。`TABLESAMPLE` に対応しない種別なら `ANALYZE_SAMPLE_RANDOM` に、`reltuples` が 0 以下か目標行数以下なら `ANALYZE_SAMPLE_OFF` に変わる。

## 内部構造

### 判定結果の扱い方

境界の片側で機能が使えないときの扱いは、箇所ごとに異なる。

| 扱い | 該当箇所 | 利用者に見えるもの |
| --- | --- | --- |
| 黙って省く | `intervalstyle`、`DEFERRABLE`、`import_collate`、`attgenerated`、`relispartition` | 何も通知されない |
| `NULL` で埋める | `fetch_attstats` の要素統計と範囲型統計 | 何も通知されない |
| 代替手段を使う | `extra_float_digits`、`auto` のサンプリング、再スキャン | 何も通知されない |
| `WARNING` を出して切り替える | 9.1 未満での列統計の取得、未解析のテーブル | `could not import statistics for foreign table ...` |
| `ERROR` にする | 9.5 未満で `system` / `bernoulli` を明示 | `remote server does not support TABLESAMPLE feature` |

最後の 2 つの差は、利用者の指定の強さに対応する。`auto` は最善の方式を任せる指定なので切り替えてよく、`system` や `bernoulli` は明示的な要求なので失敗させる。

`import_collate` については注意が要る。`IMPORT FOREIGN SCHEMA` で `import_collate 'true'` と明示しても、9.1 未満のリモートでは `false` に上書きされ、通知もない。

### 結果の形を揃える

`postgresImportForeignSchema` と `fetch_attstats` は同じ方針で書かれている。リモートにない列の位置に `NULL` を置き、結果を読む側ではバージョンを意識しない。`postgresImportForeignSchema` の問い合わせは常に 8 列を返し、`attgenerated` は 12 未満で、照合順序の 2 列は `import_collate` が `false` のとき `NULL` になる。

```c
	/* Generated columns are supported since Postgres 12 */
	if (PQserverVersion(conn) >= 120000)
		appendStringInfoString(&buf,
							   "  attgenerated, ");
	else
		appendStringInfoString(&buf,
							   "  NULL, ");
```

一方、`WHERE` 句の `relkind` のリストは固定で、マテリアライズドビューやパーティション表の種別も、バージョンを見ずに常に含まれる。`relkind` の値との比較にすぎないので、該当する種別がないサーバーでは一致する行がないだけである。

パーティションの除外も、10 以降かつ `LIMIT TO` でないときだけ条件に加わる。

```c
	/* Partitions are supported since Postgres 10 */
	if (PQserverVersion(conn) >= 100000 &&
		stmt->list_type != FDW_IMPORT_SCHEMA_LIMIT_TO)
		appendStringInfoString(&buf, " AND NOT c.relispartition ");
```

`attgenerated` を取得できても、`GENERATED ALWAYS AS (...) STORED` を出力するのは値が `ATTRIBUTE_GENERATED_STORED` の列だけである。`src/include/catalog/pg_attribute.h:ATTRIBUTE_GENERATED_VIRTUAL` の列は、`import_generated` が有効でも生成式のない列として取り込まれる。`import_default` を有効にしても、`attgenerated` が空でない列に `DEFAULT` は付かない。`postgres-fdw.sgml` の `import_generated` の説明は、この区別に触れていない。

### プランニング時にはバージョンが分からない

`contrib/postgres_fdw/postgres_fdw.c:add_foreign_final_paths` は、`FETCH FIRST ... WITH TIES` を常にローカルで処理する。

```c
	if (parse->limitOption == LIMIT_OPTION_WITH_TIES)
		return;
```

直前のコメントは、`ORDER BY` を送れるなら 13 以降のリモートには `WITH TIES` も安全に送れるが、リモートにアクセスせずにバージョンを調べる手段がないので無効にしている、と説明する。プランニングの経路では、`use_remote_estimate` が有効でない限りリモートに接続する必要がない。バージョンを調べるためだけに接続することは避けられている。

この制約はプランニングの全体に及ぶ。プッシュダウンの可否は、どのバージョンのサーバーに対しても同じ基準で決まる。実行時のバージョン判定が `postgres_fdw.c` の実行系と `ANALYZE`、`IMPORT` に限られているのは、そこでは必ず接続を持っているためである。

### 組み込みオブジェクトはリモートにもあると仮定する

`contrib/postgres_fdw/shippable.c:is_shippable` は、組み込みオブジェクトなら無条件に真を返す。組み込みかどうかは、OID だけで判定する。

```c
bool
is_builtin(Oid objectId)
{
	return (objectId < FirstGenbkiObjectId);
}
```

`src/include/access/transam.h:FirstGenbkiObjectId` は 10000 で、手で割り当てられた OID だけが組み込みとみなされる。ここで見ているのは**ローカル**の OID であり、リモートに同じ関数や演算子、型があるかは調べない。コメントもこれを問題点(`XXX`)として認め、組み込みオブジェクトの追加をバージョンごとに追跡するのは大がかりすぎるとしている。

その結果、リモートのリリースより後に追加された組み込み関数が `WHERE` 句にあると、古いリモートに送られてエラーになる。ドキュメントは回避策として、外部テーブルの参照を `OFFSET 0` 付きの副問い合わせに入れて最適化の障壁とし、問題の関数や演算子をその外側に置く方法を挙げている。

```sql
-- new_builtin() はリモートに存在しない組み込み関数とする
SELECT * FROM (SELECT * FROM ft OFFSET 0) AS s WHERE new_builtin(s.c1);
```

拡張のオブジェクトには別の前提がある。サーバーの `extensions` オプションに挙げた拡張は、互換性のあるバージョンが両側に入っていることを利用者が保証しなければならない。postgres_fdw はリモートの拡張のバージョンを調べない。判定の詳細は [6 プッシュダウン安全性とリモート SQL の生成](6-Shippability-And-SQL-Deparsing.md) を参照されたい。

### 型の OID を送らない

型の OID がローカルとリモートで一致することは前提にしていない。`create_cursor` は `PQsendQueryParams` の `paramTypes` に `NULL` を渡し、代わりに SQL の中で各パラメータを型名で明示的にキャストする。更新用のプリペアドステートメントも型を指定せず、リモートに推論させる(`contrib/postgres_fdw/postgres_fdw.c:prepare_foreign_modify`)。値はテキスト形式で送受信し、日付、間隔、浮動小数点の書式は `configure_remote_session` と `contrib/postgres_fdw/postgres_fdw.c:set_transmission_modes` で両側を揃える。

ローカル側の `set_transmission_modes` は `extra_float_digits` を 3 以上にする。9.0 未満のリモートだけは 2 で動くので、リモートから返る浮動小数点の桁数はローカルが送る値の設定とは一致しない。

### 判定のない SQL

次の SQL は、リモートのバージョンを確かめずに送られる。

| 送られる SQL | 生成元 | 受け付けないリモートでの結果 |
| --- | --- | --- |
| `INSERT ... ON CONFLICT DO NOTHING` | `contrib/postgres_fdw/deparse.c:deparseInsertSql` | リモートのエラー。ドキュメントは 9.5 以降が必要としている |
| 集約の `FILTER`、`WITHIN GROUP`、`VARIADIC` | `contrib/postgres_fdw/deparse.c:deparseAggref` | リモートのエラー |
| `TRUNCATE ... RESTART IDENTITY` / `CONTINUE IDENTITY` | `contrib/postgres_fdw/deparse.c:deparseTruncateSql` | リモートのエラー |
| `DECLARE ... FOR UPDATE` / `FOR SHARE` | `contrib/postgres_fdw/deparse.c:deparseLockingClause` | コメントによれば 8.3 より前では使えない |
| `DEALLOCATE ALL` | `pgfdw_xact_callback` など | コメントによれば 8.3 以降にしかない。エラーは無視する |

`deparseLockingClause` は、`FOR NO KEY UPDATE` を `FOR UPDATE` に、`FOR KEY SHARE` を `FOR SHARE` に強めて送る。理由の 1 つは、`KEY` の指定が古いリモートでは動かないことである。`NOWAIT` も送らない。ここではバージョンで分岐せず、古いサーバーでも通じる構文に常に揃えている。

## エッジケースと不変条件

### 対応バージョンの下限

ドキュメントは、8.3 以降のリモートに対応し、読み取りだけなら 8.1 まで使えるとしている。この下限は**コードで検査されていない**。`connect_pg_server` も `configure_remote_session` も、古すぎるサーバーを拒否しない。下限の根拠は、必要な SQL が使えるかどうかにある。

- **8.1**: `deparseAnalyzeSizeSql` のコメントによれば、`ANALYZE` で使う `pg_relation_size()` が 8.1 以降にある。
- **8.3**: `DEALLOCATE ALL` と、カーソルでの `FOR UPDATE` が 8.3 以降にある。前者のエラーは無視するので、それより古いサーバーではプリペアドステートメントを残したまま動き続ける。`pgfdw_xact_callback` のコメントは、8.3 より前への更新操作はもともと対応外だとしている。

### 不変条件と境界での振る舞い

- **バージョンが不明なら最も古いサーバーとして扱う。** `PQserverVersion` が 0 を返すと、すべての比較が「境界未満」に倒れる。新しいサーバーを 0 と誤認した場合、再スキャンは `MOVE BACKWARD ALL` を選ぶ。
- **`fetch_attstats` は 9.1 以上を前提とする。** 関数の先頭の `Assert(server_version_num >= 90100)` がこれを表す。保証するのは呼び出し元の `fetch_remote_statistics` である。
- **9.1 未満でも統計インポートが成功する場合がある。** 9.1 の検査は、`reltuples` が正で、かつ対象列が 1 つ以上あるときにだけ行われる。対象列がなければ、リレーション統計だけを取り込んで成功する。
- **空のテーブルの扱いは 14 を境に変わる。** 解析済みの空のテーブルは、14 以降ではリレーション統計だけを取り込む。14 未満では未解析と区別できず、毎回 `WARNING` を出してサンプリングに切り替わる。
- **`TABLESAMPLE` の検査は `reltuples` を調べる前に行う。** 9.5 未満で `system` か `bernoulli` を明示していると、テーブルが小さくて間引きが不要な場合でもエラーになる。
- **`DEFERRABLE` は警告なしに失われる。** 9.1 未満のリモートでは、ローカルの `DEFERRABLE` の指定は伝わらない。`READ ONLY` と分離レベルはバージョンを問わず送る。
- **リモートのエラーは SQLSTATE を保って再送出される。** 判定のない SQL が古いリモートで失敗すると、`contrib/postgres_fdw/connection.c:pgfdw_report_internal` がリモートのメッセージと SQLSTATE をそのまま使い、文脈に `remote SQL command: ...` を付ける。どの SQL が受け付けられなかったかは、この文脈行で分かる。詳細は [10 エラー処理とリソース解放](10-Error-Handling-And-Resource-Cleanup.md) を参照されたい。

### バージョンによらない機能上の制約

次の制約は、リモートがどのバージョンでも変わらない。

| 制約 | 検出箇所 | 結果 |
| --- | --- | --- |
| `ON CONFLICT` は、推論指定のない `DO NOTHING` だけを使える | `src/backend/optimizer/util/plancat.c:infer_arbiter_indexes`、`postgresPlanForeignModify` | 推論指定があると、外部テーブルにはインデックスがないため、オプティマイザが `there is no unique or exclusion constraint matching the ON CONFLICT specification` で拒否する |
| 二相コミットの準備ができない | `pgfdw_xact_callback` | `cannot PREPARE a transaction that has operated on postgres_fdw foreign tables` |
| `READ COMMITTED` を再現できない | `begin_remote_xact` | リモートは常に `REPEATABLE READ` か `SERIALIZABLE` になり、1 つのローカルトランザクションの中では同じスナップショットを見続ける |
| `UPDATE` による行移動の移動先が、同じ文で後から更新されるパーティションであってはならない | `contrib/postgres_fdw/postgres_fdw.c:postgresBeginForeignInsert` | `cannot route tuples into foreign table to be updated` |
| `ONLY` は効かない | `deparse.c` は `ONLY` を出力しない | リモートの継承先やパーティションも対象になる |
| 1 つの文のパラメータは 65535 個まで | `contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignModifyBatchSize` | `src/interfaces/libpq/libpq-fe.h:PQ_QUERY_PARAM_MAX_LIMIT` に収まるよう `batch_size` を縮める |
| `WITH TIES` を送らない | `add_foreign_final_paths` | `LIMIT` の処理がローカルに残る |
| ローカルに拡張統計オブジェクトがあると統計を取り込めない | `postgresImportForeignStatistics` | `WARNING` を出してサンプリングに切り替える |
| 継承されている(またはされたことがある)リモートのテーブルの統計を取り込めない | `fetch_remote_statistics` | 同上 |
| SCRAM パススルーをサブスクリプションの接続に使えない | `contrib/postgres_fdw/connection.c:postgres_fdw_connection` | `SCRAM pass-through authentication is not supported for subscription connections` |

これらの詳細は、それぞれ [4 リモートトランザクション管理](4-Remote-Transaction-Management.md)、[8 外部テーブルの更新](8-Foreign-Table-Modification.md)、[3 接続管理](3-Connection-Management.md) などの各セクションで扱う。

### 混同しやすい「バージョン」

`contrib/postgres_fdw/connection.c:pgfdwVersion` の `PGFDW_V1_1` と `PGFDW_V1_2` は、リモートサーバーのバージョンとは関係がない。ローカルに導入された**拡張のバージョン**が古いまま新しい共有ライブラリを使う場合に、`postgres_fdw_get_connections` の旧形式の SQL 定義を支えるための区別である。[2 拡張の構成とオプション](2-Extension-Structure.md) を参照されたい。

### ドキュメントとコードの差

- `postgres-fdw.sgml` は、リモートの `timezone` を `UTC` に設定すると書く。実際に送るのは `SET timezone = 'GMT'` である。`configure_remote_session` のコメントは、`GMT` は `pg_tzset()` に組み込まれているので、リモートのタイムゾーンデータベースによらず使えると説明している(少なくとも 9.2 以降、という但し書きが付く)。
- 同じ節は `intervalstyle` を `postgres` に設定するとだけ書き、8.4 未満には送らないことに触れていない。

Sources:

- `contrib/postgres_fdw/connection.c`
- `contrib/postgres_fdw/deparse.c`
- `contrib/postgres_fdw/postgres_fdw.c`
- `contrib/postgres_fdw/postgres_fdw.h`
- `contrib/postgres_fdw/shippable.c`
- `doc/src/sgml/postgres-fdw.sgml`
- `src/backend/commands/analyze.c`
- `src/backend/commands/portalcmds.c`
- `src/backend/optimizer/util/plancat.c`
- `src/backend/statistics/attribute_stats.c`
- `src/backend/statistics/relation_stats.c`
- `src/backend/tcop/pquery.c`
- `src/include/access/transam.h`
- `src/include/catalog/pg_attribute.h`
- `src/interfaces/libpq/fe-connect.c`
- `src/interfaces/libpq/fe-exec.c`
- `src/interfaces/libpq/libpq-fe.h`

<sub>Generated by deepwiki-with-muse from `postgres` @ `ca27a7437`</sub>
