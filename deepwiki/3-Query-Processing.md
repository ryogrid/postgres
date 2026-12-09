# クエリ処理

<details>
<summary>関連ソースファイル</summary>

- [`src/backend/parser/parser.c`](src/backend/parser/parser.c)
- [`src/backend/parser/analyze.c`](src/backend/parser/analyze.c)
- [`src/backend/rewrite/rewriteHandler.c`](src/backend/rewrite/rewriteHandler.c)
- [`src/backend/optimizer/plan/planner.c`](src/backend/optimizer/plan/planner.c)
- [`src/backend/executor/execMain.c`](src/backend/executor/execMain.c)
- [`src/backend/tcop/postgres.c`](src/backend/tcop/postgres.c)
- [`src/backend/tcop/pquery.c`](src/backend/tcop/pquery.c)
- [`src/include/nodes/parsenodes.h`](src/include/nodes/parsenodes.h)
- [`src/include/nodes/plannodes.h`](src/include/nodes/plannodes.h)
- [`src/include/executor/execdesc.h`](src/include/executor/execdesc.h)

</details>

クエリ処理は、クライアントから届いた SQL 文字列を、実行可能なプランツリーへ段階的に変換し、最後に実行して結果タプルを返すまでの一連のパイプラインです。入力は `src/backend/tcop/postgres.c` のドライバ（簡易クエリプロトコルや拡張クエリプロトコルの処理）が受け取るクエリ文字列で、各文は「生のパースツリー（`RawStmt`）→ 意味解析済みの `Query` → リライト済みの `Query` リスト → `PlannedStmt`」という形で姿を変えていきます。出力は `src/backend/tcop/pquery.c` の Portal 機構を通じて実行され、結果タプルは `DestReceiver` へ流れるか、ユーティリティ文であればコマンドタグが返ります。

変換の各段は独立したサブシステムになっており、段と段の間はノードツリー（`Node` の木）だけが受け渡されます。特に字句・構文解析の段はテーブルアクセスを一切行わないため、中断されたトランザクション内でも動作できるという性質が全体の前提になっています（`src/backend/parser/parser.c` のファイル冒頭コメント）。

## コンポーネント

- 字句解析と構文解析 — flex 製スキャナと bison 文法で SQL 文字列を生のパースツリー（`RawStmt` のリスト）に変換する段。[3.1 字句解析と構文解析](3-Query-Processing/3.1-Lexer-Parser.md)
- 意味解析 — 名前解決・型解決を行い、生のパースツリーを `Query` ノードに変換する段。[3.2 意味解析](3-Query-Processing/3.2-Semantic-Analysis.md)
- リライトとルールシステム — ビューの展開やルールの適用で `Query` を書き換え、1 文を複数文に展開することもある段。[3.3 リライトとルールシステム](3-Query-Processing/3.3-Rewrite-Rules.md)
- クエリプランナー — `Query` からコスト見積もりに基づく実行プラン `PlannedStmt` を生成する段。[3.4 クエリプランナー](3-Query-Processing/3.4-Query-Planner.md)
- エグゼキュータ — `PlannedStmt` を `PlanState` ツリーに初期化し、タプルを 1 行ずつ引き出す火山型（Volcano）実行を行う段。[3.5 エグゼキュータ](3-Query-Processing/3.5-Executor.md)
- ノード表現とコピー・比較・入出力 — 全段が共有する `Node` 基盤と、ツリーの複製・等値比較・文字列化の仕組み。[3.6 ノード表現とコピー・比較・入出力](3-Query-Processing/3.6-Node-Representation.md)

## サブシステム図

```mermaid
flowchart TD
    TCOP["tcop/postgres.c ドライバ"] -->|"クエリ文字列"| PARSE["parser/parser.c raw_parser"]
    PARSE -->|"RawStmt のリスト"| ANALYZE["parser/analyze.c parse_analyze_fixedparams"]
    ANALYZE -->|"Query"| REWRITE["rewrite/rewriteHandler.c pg_rewrite_query"]
    REWRITE -->|"Query のリスト"| PLAN["optimizer/plan/planner.c planner"]
    PLAN -->|"PlannedStmt"| PORTAL["tcop/pquery.c PortalStart / PortalRun"]
    PORTAL -->|"QueryDesc"| EXEC["executor/execMain.c ExecutorStart / ExecutorRun"]
    EXEC -->|"結果タプル"| DEST["DestReceiver 結果送信"]
    ANALYZE -.->|"カタログ参照"| CAT["システムカタログ"]
    REWRITE -.->|"ルール・ビュー定義"| CAT
    PLAN -.->|"統計・カタログ参照"| CAT
    EXEC -.->|"タプル読み書き"| STO["ストレージ層"]
```

## データフロー

簡易クエリ 1 文の主要経路は次のとおりです。

1. `src/backend/tcop/postgres.c:pg_parse_query` がクエリ文字列を受け取り、`raw_parser` を呼んで文ごとに分割された `RawStmt` のリストを得ます。
2. `src/backend/parser/parser.c:raw_parser` が `scanner_init` で flex スキャナを初期化し、`base_yyparse`（bison 文法）を駆動して生のパースツリーを構築します。この段ではテーブルアクセスを行いません。
3. `src/backend/tcop/postgres.c:pg_analyze_and_rewrite_fixedparams` がまず `src/backend/parser/analyze.c:parse_analyze_fixedparams` を呼び、内部の `transformTopLevelStmt` が名前解決・型解決を行って `Query` を生成します。
4. 続いて `src/backend/tcop/postgres.c:pg_rewrite_query` が `src/backend/rewrite/rewriteHandler.c` のリライタを適用します。ビュー展開などにより、1 つの `Query` が複数の `Query` のリストになることがあります。
5. `src/backend/tcop/postgres.c:pg_plan_query` が `src/backend/optimizer/plan/planner.c:planner` を呼び、`standard_planner` がパス探索とプラン構築を行って `PlannedStmt` を返します。ユーティリティ文（`commandType == CMD_UTILITY`）はプランを持たず、`pg_plan_query` は NULL を返します。
6. `src/backend/tcop/pquery.c:PortalStart` が `PlannedStmt` リストから Portal を構築し、`CreateQueryDesc` で実行用の `QueryDesc` を作ります。
7. `src/backend/tcop/pquery.c:PortalRun` が文の種類に応じて分岐し、通常のクエリでは `ProcessQuery` 経由で `src/backend/executor/execMain.c:ExecutorStart` → `ExecutorRun` → `ExecutorFinish` → `ExecutorEnd` の順に実行します。`ExecutorStart` 内では `ExecInitNode` が `Plan` ツリーを `PlanState` ツリーへ初期化し、`ExecutorRun` 内の `ExecutePlan` がタプルを繰り返し引き出します。

```mermaid
sequenceDiagram
    participant DRV as "tcop/postgres.c"
    participant PRS as "parser"
    participant ANZ as "analyze"
    participant RWR as "rewrite"
    participant PLN as "planner"
    participant PTL as "tcop/pquery.c Portal"
    participant EXE as "executor"
    DRV->>PRS: pg_parse_query で文字列を渡す
    PRS-->>DRV: RawStmt のリスト
    DRV->>ANZ: pg_analyze_and_rewrite_fixedparams
    ANZ-->>DRV: Query
    DRV->>RWR: pg_rewrite_query
    RWR-->>DRV: Query のリスト
    DRV->>PLN: pg_plan_query から planner を呼ぶ
    PLN-->>DRV: PlannedStmt
    DRV->>PTL: PortalStart と PortalRun
    PTL->>EXE: ExecutorStart と ExecutorRun（QueryDesc を渡す）
    EXE-->>PTL: 結果タプルを DestReceiver へ送信
```

## 共有データ型

段と段を結ぶ「語彙」は、`Node` を基底とするツリー構造です。ここでは入口と出口の 2 つを引用します。

`RawStmt` は構文解析の出力で、文法が作った生のパースツリーに、元の文字列内での位置（文の分割とエラー位置報告のため）を添えたものです（`src/include/nodes/parsenodes.h:RawStmt`）。

```c
typedef struct RawStmt
{
	pg_node_attr(no_query_jumble)

	NodeTag		type;
	Node	   *stmt;			/* raw parse tree */
	ParseLoc	stmt_location;	/* start location, or -1 if unknown */
	ParseLoc	stmt_len;		/* length in bytes; 0 means "rest of string" */
} RawStmt;
```

中間の `Query`（`src/include/nodes/parsenodes.h:Query`）は意味解析の出力でありプランナーへの入力です。`commandType` が文種を表し、`rtable`（レンジテーブル）、`jointree`（FROM/WHERE の結合木）、`targetList` などを保持します。`utilityStmt` が非 NULL の場合はユーティリティ文であり、通常のプランニング対象になりません。プランナーの出力 `PlannedStmt`（`src/include/nodes/plannodes.h:PlannedStmt`）は `Query` から `commandType` や `queryId` を引き継ぎ、実行木である `planTree`（`Plan` ノードの木）と、確定した `rtable`、`subplans` などを保持します。

`QueryDesc` は実行段への入力で、`CreateQueryDesc` が用意するフィールドと `ExecutorStart` が埋めるフィールドが分かれている点が不変条件です（`src/include/executor/execdesc.h:QueryDesc`）。

```c
typedef struct QueryDesc
{
	/* These fields are provided by CreateQueryDesc */
	CmdType		operation;		/* CMD_SELECT, CMD_UPDATE, etc. */
	PlannedStmt *plannedstmt;	/* planner's output (could be utility, too) */
	const char *sourceText;		/* source text of the query */
	Snapshot	snapshot;		/* snapshot to use for query */
	Snapshot	crosscheck_snapshot;	/* crosscheck for RI update/delete */
	DestReceiver *dest;			/* the destination for tuple output */
	ParamListInfo params;		/* param values being passed in */
	QueryEnvironment *queryEnv; /* query environment passed in */
	int			instrument_options; /* OR of InstrumentOption flags */
	int			query_instr_options;	/* OR of InstrumentOption flags for
									 * query_instr */

	/* These fields are set by ExecutorStart */
	TupleDesc	tupDesc;		/* descriptor for result tuples */
	EState	   *estate;			/* executor's query-wide state */
	PlanState  *planstate;		/* tree of per-plan-node state */

	/* This field is set by ExecutePlan */
	bool		already_executed;	/* true if previously executed */

	/* This field is allocated by ExecutorStart if needed */
	struct Instrumentation *query_instr;	/* query level instrumentation */

	/* Private state of extensions; see GetQueryDescExtensionId() */
	void	  **extension_state;
	int			extension_state_allocated;
} QueryDesc;
```

重要なフィールドは `plannedstmt`（実行対象のプラン）、`snapshot`（このクエリが見えるデータの版）、`dest`（結果タプルの送り先）、`params`（外から渡されるパラメータ値）です。`estate` と `planstate` は実行開始までは未設定であり、呼び出し側が触れてはいけません。

## 主要な設計判断

- **構文解析はテーブルアクセスをしない。** 文法段は生のパースツリーしか作らず、意味解析を分離したことで、中断済みトランザクションの中でもパースだけは安全に実行できます（`src/backend/parser/parser.c` 冒頭コメント）。
- **1 文が複数文に展開されうる。** 意味解析とリライトの結果は `Query` のリストであり、後段はすべてリストを前提に処理します（`src/backend/tcop/postgres.c:pg_analyze_and_rewrite_fixedparams`）。
- **プランナーは入力の `Query` を書き換える。** `standard_planner` は入力ツリーに直接書き込むため、同じ `Query` を再プランニングしたい場合は事前にコピーが必要です（`src/backend/optimizer/plan/planner.c` の `planner` 前コメント）。
- **ユーティリティ文はプランを持たない。** DDL などは `PlannedStmt` の `utilityStmt` として Portal 経由で直接実行され、エグゼキュータの対象外です（`src/backend/tcop/pquery.c:PortalRunUtility`）。
- **主要段にはフックが用意されている。** `planner_hook`（`src/backend/optimizer/plan/planner.c:planner`）や `ExecutorStart_hook` など（`src/backend/executor/execMain.c`）により、拡張が標準処理の前後に割り込めます。

Sources:
- src/backend/parser/parser.c
- src/backend/parser/analyze.c
- src/backend/rewrite/rewriteHandler.c
- src/backend/optimizer/plan/planner.c
- src/backend/executor/execMain.c
- src/backend/tcop/postgres.c
- src/backend/tcop/pquery.c
- src/include/nodes/parsenodes.h
- src/include/nodes/plannodes.h
- src/include/executor/execdesc.h

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
