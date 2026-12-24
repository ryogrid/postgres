# 外部テーブルの更新

<details>
<summary>関連ソースファイル</summary>

- [`contrib/postgres_fdw/postgres_fdw.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/postgres_fdw.c)
- [`contrib/postgres_fdw/deparse.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/deparse.c)
- [`contrib/postgres_fdw/connection.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/contrib/postgres_fdw/connection.c)
- [`src/backend/optimizer/plan/createplan.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/plan/createplan.c)
- [`src/backend/optimizer/util/appendinfo.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/optimizer/util/appendinfo.c)
- [`src/backend/parser/parse_merge.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/parser/parse_merge.c)
- [`src/backend/executor/nodeModifyTable.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/nodeModifyTable.c)
- [`src/backend/executor/nodeForeignscan.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/nodeForeignscan.c)
- [`src/backend/executor/execPartition.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/execPartition.c)
- [`src/backend/executor/execMain.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/executor/execMain.c)
- [`src/backend/commands/copyfrom.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/copyfrom.c)
- [`src/backend/commands/tablecmds.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/backend/commands/tablecmds.c)
- [`src/include/foreign/fdwapi.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/foreign/fdwapi.h)
- [`src/include/nodes/plannodes.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/nodes/plannodes.h)
- [`src/include/nodes/execnodes.h`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/include/nodes/execnodes.h)
- [`src/interfaces/libpq/fe-exec.c`](https://github.com/ryogrid/postgres/blob/ca27a74376fc369e225056e04757442d7049c099/src/interfaces/libpq/fe-exec.c)

</details>

このサブシステムは、ローカルの `INSERT` / `UPDATE` / `DELETE` / `COPY FROM` / `TRUNCATE` を、リモートサーバーで実行する SQL に変える。入口は `contrib/postgres_fdw/postgres_fdw.c:postgres_fdw_handler` が `FdwRoutine` に登録したコールバックである。コアのプランナ、`ModifyTable` ノード、`COPY`、`TRUNCATE` の各処理がこれらを呼ぶ。出口は libpq で送るリモート SQL であり、影響行数と `RETURNING` の行が逆向きに戻ってくる。

リモートへの書き込み方は大きく 2 つに分かれる。1 つはローカルの `ModifyTable` ノードが行を受け取り、プリペアド文で送る**行単位の更新**で、`INSERT` では複数行を 1 文にまとめるバッチ化もできる。もう 1 つは `UPDATE` / `DELETE` 全体を 1 本の文としてリモートに任せる**直接更新**(direct modify)である。どちらになるかは、プラン作成時に対象テーブルごとに決まる。`TRUNCATE` はこのどちらも通らない、独立した経路である。

## コンポーネント

- [8.1 更新可否の判定と ModifyTable の計画](8-Foreign-Table-Modification/8.1-Updatability-And-Modify-Planning.md) — 行を特定する `ctid` 列の登録、行単位の更新に使う DML 文の生成、`updatable` オプションによる可否判定。
- [8.2 プリペアド文による行単位の更新実行](8-Foreign-Table-Modification/8.2-Row-Level-Modify-Execution.md) — 実行状態の作成、遅延 `PREPARE`、1 行ごとの実行、`RETURNING` の取り込み、`DEALLOCATE`。
- [8.3 バッチ挿入とパーティションルーティング・COPY](8-Foreign-Table-Modification/8.3-Batch-Insert-And-Tuple-Routing.md) — 計画のない挿入の初期化、`batch_size` の決定、行数に合わせた `INSERT` 文の作り直し。
- [8.4 直接更新の計画と適用条件](8-Foreign-Table-Modification/8.4-Direct-Modify-Planning.md) — コアと postgres_fdw の 2 段の判定と、`ForeignScan` ノードの書き換え。
- [8.5 直接更新の実行と RETURNING の処理](8-Foreign-Table-Modification/8.5-Direct-Modify-Execution.md) — 1 回だけの文の送信、行数の報告、結合を更新したときの行の復元。
- [8.6 外部テーブルの TRUNCATE](8-Foreign-Table-Modification/8.6-Foreign-Truncate.md) — サーバー単位の一括 `TRUNCATE` と `truncatable` オプション。

## サブシステム図

実線は呼び出し、破線はプランノードを介したデータの受け渡しを表す。`postgres_fdw.c` は 1 つのファイルだが、担当する子ページごとに箱を分けた。

```mermaid
flowchart TD
    subgraph CORE["コア"]
        AI["appendinfo.c"]
        CP["createplan.c"]
        NM["nodeModifyTable.c"]
        EX["execMain.c"]
        EP["execPartition.c"]
        CF["copyfrom.c"]
        FS["nodeForeignscan.c"]
        TC["tablecmds.c"]
    end
    subgraph PGFDW["contrib/postgres_fdw"]
        P1["postgres_fdw.c: 8.1 可否判定と計画"]
        P4["postgres_fdw.c: 8.4 直接更新の計画"]
        P3["postgres_fdw.c: 8.3 バッチとルーティング"]
        P2["postgres_fdw.c: 8.2 行単位の実行"]
        P5["postgres_fdw.c: 8.5 直接更新の実行"]
        P6["postgres_fdw.c: 8.6 TRUNCATE"]
        DP["deparse.c"]
        CN["connection.c"]
    end
    LQ["src/interfaces/libpq"]
    AI -->|"行識別列"| P1
    CP -->|"先に打診"| P4
    CP -->|"直接更新しないとき"| P1
    P1 -.->|"ModifyTable.fdwPrivLists"| NM
    P4 -.->|"書き換えた ForeignScan"| FS
    NM --> EX
    EX -->|"updatable の確認"| P1
    NM -->|"行ごと"| P2
    NM -->|"INSERT のバッチ"| P3
    NM --> EP
    CF --> EP
    EP --> P3
    CF --> P3
    NM -->|"下位プラン"| FS
    FS --> P5
    TC --> P6
    P1 & P3 & P4 & P6 -->|"SQL 生成"| DP
    P3 -->|"execute_foreign_modify"| P2
    P2 & P5 & P6 -->|"GetConnection"| CN
    P2 & P5 & CN -->|"PQsend 系関数"| LQ
```

SQL の組み立ては [6 プッシュダウン安全性とリモート SQL の生成](6-Shippability-And-SQL-Deparsing.md)、接続とリモートトランザクションは [3 接続管理](3-Connection-Management.md) と [4 リモートトランザクション管理](4-Remote-Transaction-Management.md) が受け持つ。更新対象の行を読み出すスキャンは [7 外部スキャンの実行](7-Foreign-Scan-Execution.md) の仕組みそのものである。

## データフロー

リモートへ届く文の形で経路を見分けると、全体を把握しやすい。

| 経路 | SQL を作る時点 | 実行コールバック | リモートへ送る文 |
|---|---|---|---|
| 行単位の `UPDATE` / `DELETE` | 計画時 | `ExecForeignUpdate` / `ExecForeignDelete` | `UPDATE ... WHERE ctid = $1`、`DELETE ... WHERE ctid = $1` |
| 外部テーブルへの直接の `INSERT` | 計画時(行数が変われば実行時に再構築) | `ExecForeignInsert` / `ExecForeignBatchInsert` | `INSERT ... VALUES (...)`、バッチなら `VALUES (...), (...)` |
| ルーティングされた行、`COPY FROM` | 実行時 | 同上 | 同上 |
| 直接更新の `UPDATE` / `DELETE` | 計画時 | `IterateDirectModify` | 代入式や `WHERE` 句を含む `UPDATE` / `DELETE` 全体 |
| `TRUNCATE` | 実行時 | `ExecForeignTruncate` | 同じサーバーの表を並べた `TRUNCATE` |

### 計画から実行まで

1. **行識別列を加える。** `UPDATE` / `DELETE` では、`src/backend/optimizer/util/appendinfo.c:add_row_identity_columns` が `contrib/postgres_fdw/postgres_fdw.c:postgresAddForeignUpdateTargets` を呼び、`ctid` をスキャンの出力に含める。
2. **方式を選ぶ。** `src/backend/optimizer/plan/createplan.c:make_modifytable` は対象ごとに前提条件を調べ、満たせば `contrib/postgres_fdw/postgres_fdw.c:postgresPlanDirectModify` に打診する。`true` なら直接更新に決まる。前提条件を満たさないか `false` が返れば、`contrib/postgres_fdw/postgres_fdw.c:postgresPlanForeignModify` が行単位の計画を作る。`INSERT` は必ず後者になる。
3. **更新可否を確認する。** 実行開始時に `src/backend/executor/nodeModifyTable.c:ExecInitModifyTable` が `src/backend/executor/execMain.c:CheckValidResultRel` を呼び、`updatable` が偽ならここでエラーになる。検査は方式によらず行われる。
4. **実行状態を作る。** 行単位なら `contrib/postgres_fdw/postgres_fdw.c:postgresBeginForeignModify`、直接更新なら下位プランの初期化の中で `contrib/postgres_fdw/postgres_fdw.c:postgresBeginDirectModify` が接続を取得する。
5. **リモート文を実行する。** 行単位では `contrib/postgres_fdw/postgres_fdw.c:execute_foreign_modify` が行またはバッチごとに、直接更新では `contrib/postgres_fdw/postgres_fdw.c:execute_dml_stmt` が 1 回だけ文を送る。

同じ `UPDATE` でも、2 つの方式ではリモートとの往復がまったく異なる。

```mermaid
sequenceDiagram
    participant MT as "nodeModifyTable.c"
    participant FS as "nodeForeignscan.c"
    participant PF as "postgres_fdw.c"
    participant RS as "リモートサーバー"
    alt 行単位の更新
        loop 対象の各行
            MT->>FS: 次の行を要求
            FS->>PF: postgresIterateForeignScan
            PF->>RS: 必要なときだけ DECLARE CURSOR や FETCH
            PF-->>MT: ctid と旧行を含む行
            MT->>PF: postgresExecForeignUpdate
            PF->>RS: 初回だけ PREPARE、続いて ctid を指定して実行
            RS-->>PF: 影響行数または RETURNING の行
            PF-->>MT: 更新後のスロット、対象なしなら NULL
        end
    else 直接更新
        MT->>FS: 最初の行を要求
        FS->>PF: postgresIterateDirectModify
        PF->>RS: UPDATE 文全体を 1 回だけ送信
        RS-->>PF: 影響行数または RETURNING の全行
        PF-->>MT: RETURNING の行、なければ空のスロット
    end
```

図の行単位の側は、下位プランが対象の外部テーブルをそのまま読む `ForeignScan` である場合を示した。ローカルの結合が挟まるときは、その結合ノードが間に入る。

### 計画を持たない経路

- **パーティションルーティングと `COPY FROM`。** 振り分けられた行の挿入先になる外部パーティションと `COPY FROM` の対象には、`INSERT` 用に `PlanForeignModify` で作った計画がない。`src/backend/executor/execPartition.c:ExecInitRoutingInfo` または `src/backend/commands/copyfrom.c:CopyFrom` が `contrib/postgres_fdw/postgres_fdw.c:postgresBeginForeignInsert` を呼び、その場で `INSERT` 文と実行状態を作る。以後の送信は `execute_foreign_modify` に合流する。
- **`TRUNCATE`。** ユーティリティ文なので計画も `ModifyTable` も使わない。`src/backend/commands/tablecmds.c:ExecuteTruncateGuts` が外部テーブルをサーバーごとにまとめ、`contrib/postgres_fdw/postgres_fdw.c:postgresExecForeignTruncate` をサーバーにつき 1 回呼ぶ。

## 共有データ型

### FdwRoutine の更新系コールバック

コアとの境界となる型である。本セクションに関わる部分を抜粋する(`src/include/foreign/fdwapi.h:FdwRoutine`)。

```c
	/* Functions for updating foreign tables */
	AddForeignUpdateTargets_function AddForeignUpdateTargets;
	PlanForeignModify_function PlanForeignModify;
	BeginForeignModify_function BeginForeignModify;
	ExecForeignInsert_function ExecForeignInsert;
	ExecForeignBatchInsert_function ExecForeignBatchInsert;
	GetForeignModifyBatchSize_function GetForeignModifyBatchSize;
	ExecForeignUpdate_function ExecForeignUpdate;
	ExecForeignDelete_function ExecForeignDelete;
	EndForeignModify_function EndForeignModify;
	BeginForeignInsert_function BeginForeignInsert;
	EndForeignInsert_function EndForeignInsert;
	IsForeignRelUpdatable_function IsForeignRelUpdatable;
	PlanDirectModify_function PlanDirectModify;
	BeginDirectModify_function BeginDirectModify;
	IterateDirectModify_function IterateDirectModify;
	EndDirectModify_function EndDirectModify;
	/* ... */
	/* Support functions for TRUNCATE */
	ExecForeignTruncate_function ExecForeignTruncate;
```

FDW API ではどれも任意だが、postgres_fdw はすべてを実装している。名前の `ForeignModify` は行単位、`ForeignInsert` を含む `Begin` / `End` は計画のない挿入、`DirectModify` は直接更新を指す。

### ModifyTable と ResultRelInfo

計画時の決定を実行時へ運ぶコア側の型である。`src/include/nodes/plannodes.h:ModifyTable` の関係するフィールドは次の 3 つである。

```c
	/* integer list of RT indexes */
	List	   *resultRelations;
	/* ... */
	/* per-target-table FDW private data lists */
	List	   *fdwPrivLists;
	/* indices of FDW DM plans */
	Bitmapset  *fdwDirectModifyPlans;
```

`fdwPrivLists` は `resultRelations` と同じ順序と長さを持つ。`fdwDirectModifyPlans` は直接更新に決まった要素の位置の集合で、その位置の `fdwPrivLists` は `NIL` になる。直接更新の SQL は `ModifyTable` ではなく、下位の `ForeignScan` の `fdw_private` にある。

実行時には、対象テーブルごとの `src/include/nodes/execnodes.h:ResultRelInfo` が状態を持つ。

```c
	/* FDW callback functions, if foreign table */
	struct FdwRoutine *ri_FdwRoutine;

	/* available to save private state of FDW */
	void	   *ri_FdwState;

	/* true when modifying foreign table directly */
	bool		ri_usesFdwDirectModify;

	/* batch insert stuff */
	/* ... */
	int			ri_BatchSize;	/* max slots inserted in a single batch */
	TupleTableSlot **ri_Slots;	/* input tuples for batch insert */
```

- `ri_usesFdwDirectModify` が真なら `BeginForeignModify` / `EndForeignModify` は呼ばれず、行単位の処理も行われない。
- `ri_FdwState` には行単位の実行状態 `PgFdwModifyState` が入る。直接更新の状態 `PgFdwDirectModifyState` は、代わりに `ForeignScanState.fdw_state` に置かれる。
- `ri_BatchSize` は 1 回に送る最大行数で、`INSERT` の対象では 1 以上になる。2 以上のとき、`ModifyTable` は行を `ri_Slots` に溜めてから FDW に渡す。

### 2 種類の fdw_private

計画側と実行側は、型のない `List` で情報を受け渡す。その並びを決める列挙型が方式ごとにあり、互いに互換性はない。

| 方式 | 列挙型 | 要素 | 定義の説明 |
|---|---|---|---|
| 行単位 | `contrib/postgres_fdw/postgres_fdw.c:FdwModifyPrivateIndex` | SQL、送信する列番号、`VALUES` の終端位置、`HasReturning`、取得する列番号 | [8.2](8-Foreign-Table-Modification/8.2-Row-Level-Modify-Execution.md) |
| 直接更新 | `contrib/postgres_fdw/postgres_fdw.c:FdwDirectModifyPrivateIndex` | SQL、`HasReturning`、取得する列番号、行数を加算するか、関数 RTE の情報、最小の RT インデックス | [8.4](8-Foreign-Table-Modification/8.4-Direct-Modify-Planning.md) |

どちらの `HasReturning` も `retrieved_attrs != NIL` で決まる。これは「リモートから取得する列があるか」を表し、ローカルの文に `RETURNING` があるかどうかとは一致しない。

### PgFdwModifyState

[8.2](8-Foreign-Table-Modification/8.2-Row-Level-Modify-Execution.md) と [8.3](8-Foreign-Table-Modification/8.3-Batch-Insert-And-Tuple-Routing.md) が共有する実行状態である。主なフィールドを抜粋する(`contrib/postgres_fdw/postgres_fdw.c:PgFdwModifyState`)。

```c
typedef struct PgFdwModifyState
{
	Relation	rel;			/* relcache entry for the foreign table */
	/* ... */
	PGconn	   *conn;			/* connection for the scan */
	/* ... */
	char	   *p_name;			/* name of prepared statement, if created */

	/* extracted fdw_private data */
	char	   *query;			/* text of INSERT/UPDATE/DELETE command */
	char	   *orig_query;		/* original text of INSERT command */
	List	   *target_attrs;	/* list of target attribute numbers */
	/* ... */
	AttrNumber	ctidAttno;		/* attnum of input resjunk ctid column */
	int			p_nums;			/* number of parameters to transmit */
	/* ... */
	int			num_slots;		/* number of slots to insert */
	/* ... */
} PgFdwModifyState;
```

`p_name` が `NULL` でない間、リモートには `query` を `PREPARE` した文があり、`INSERT` ではそれが `num_slots` 行分の文になっている。`p_nums` は 1 行あたりのパラメータ数である。`orig_query` は 1 行分の `INSERT` 文の控えで、行数が変わるとここから作り直す。

## 主要な設計判断

- **直接更新はコスト比較では選ばれない。** 下位プランが完成した後の `make_modifytable` で、条件を満たせば必ず採用される。`postgresPlanDirectModify` は `false` を返す場合に `ForeignScan` へ手を加えないので、そのまま行単位の計画に戻れる。
- **行ごとのローカル処理が必要なら行単位になる。** その操作の行トリガー、格納生成列、親ビューの `WITH CHECK OPTION`、`RETURNING` の OLD/NEW 参照、遷移表のどれかがあると、コアは直接更新を打診しない。ローカルの結合が挟まる場合や、リモートで評価できない条件式や代入式が残る場合は、postgres_fdw 側が断る。
- **行の同一性は `ctid` だけに頼る。** 主キーは使わない。行を読んでから更新するまでの間は、対象のスキャンに付く `FOR UPDATE`(`contrib/postgres_fdw/deparse.c:deparseLockingClause`)と、`REPEATABLE READ` 以上で始まるリモートトランザクション(`contrib/postgres_fdw/connection.c:begin_remote_xact`)が保護する。
- **ローカルの後処理はリモートに入った値を見る。** 挿入と更新では、リモートのトリガーなどが値を変えうる。そのため、ローカルの `AFTER ROW` トリガーと `WITH CHECK OPTION` に必要な列も、リモート文の `RETURNING` で取り戻す(`contrib/postgres_fdw/deparse.c:deparseReturningList`)。ローカルの文に `RETURNING` がなくても、リモート文には付くことがある。
- **バッチ化は `INSERT` だけに効く。** `batch_size` が 2 以上でも、`RETURNING`、`WITH CHECK OPTION`、行レベルの `INSERT` トリガーのいずれかがあれば 1 行ずつになる(`contrib/postgres_fdw/postgres_fdw.c:postgresGetForeignModifyBatchSize`)。
- **`updatable` と `truncatable` は独立している。** 前者は `INSERT` / `UPDATE` / `DELETE` を、後者は `TRUNCATE` だけを制御する。どちらも既定値は真で、テーブルの設定がサーバーの設定に優先する。
- **対応しない構文がある。** `MERGE` は構文解析時、またはパーティションとして含まれる場合にはプラン作成時に拒否される(`src/backend/parser/parse_merge.c:transformMergeStmt`)。`ON CONFLICT` は、競合対象を指定しない `DO NOTHING` だけが使える(`contrib/postgres_fdw/postgres_fdw.c:postgresPlanForeignModify`)。
- **行移動には制限がある。** パーティションキーの `UPDATE` で、同じ文の更新対象でもある外部パーティションへ行が移ると、`postgresBeginForeignInsert` がエラーにする。

リモートのバージョンによる違いと全体的な制約は [11 リモートサーバーのバージョン互換性と制約](11-Cross-Version-Compatibility-And-Limitations.md)、エラー時に残るプリペアド文の片付けは [10 エラー処理とリソース解放](10-Error-Handling-And-Resource-Cleanup.md) を参照。

Sources:

- contrib/postgres_fdw/postgres_fdw.c
- contrib/postgres_fdw/deparse.c
- contrib/postgres_fdw/connection.c
- src/backend/optimizer/plan/createplan.c
- src/backend/optimizer/util/appendinfo.c
- src/backend/parser/parse_merge.c
- src/backend/executor/nodeModifyTable.c
- src/backend/executor/nodeForeignscan.c
- src/backend/executor/execPartition.c
- src/backend/executor/execMain.c
- src/backend/commands/copyfrom.c
- src/backend/commands/tablecmds.c
- src/include/foreign/fdwapi.h
- src/include/nodes/plannodes.h
- src/include/nodes/execnodes.h
- src/interfaces/libpq/fe-exec.c

<sub>Generated by deepwiki-with-muse from `postgres` @ `ca27a7437`</sub>
