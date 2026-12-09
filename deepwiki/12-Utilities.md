# 共通基盤ユーティリティ

<details>
<summary>関連ソースファイル</summary>

- [`src/backend/utils/mmgr/mcxt.c`](src/backend/utils/mmgr/mcxt.c)
- [`src/backend/utils/cache/relcache.c`](src/backend/utils/cache/relcache.c)
- [`src/backend/utils/error/elog.c`](src/backend/utils/error/elog.c)
- [`src/backend/utils/misc/guc.c`](src/backend/utils/misc/guc.c)
- [`src/include/nodes/memnodes.h`](src/include/nodes/memnodes.h)
- [`src/include/utils/elog.h`](src/include/utils/elog.h)
- [`src/include/utils/guc_tables.h`](src/include/utils/guc_tables.h)
- [`src/include/utils/palloc.h`](src/include/utils/palloc.h)

</details>

共通基盤ユーティリティは、`src/backend/utils` 配下に集められた、特定のクエリ処理段階に属さない横断的な基盤層です。メモリ確保、エラー報告とログ出力、設定パラメータ（GUC）、システムカタログのキャッシュ、実行時統計、ソート、文字コード変換など、パーサ・プランナ・エグゼキュータ・ストレージ層のすべてが日常的に呼び出す部品がここにあります。制御は関数呼び出しとして入り、結果はプロセス内メモリ上の状態――メモリコンテキストの木、カタログキャッシュ、GUC 変数の現在値――として保持され、同じバックエンドプロセス内の後続処理から参照されます。共有メモリを介して他プロセスとやり取りするのは統計収集（`src/backend/utils/activity/pgstat.c`）など一部に限られ、大部分はプロセス内完結です。

この層の中心的な考え方は「寿命の管理を呼び出し側から取り上げる」ことです。メモリは確保した断片ごとに解放するのではなく、処理フェーズに対応したメモリコンテキストごと一括解放します。エラーは戻り値で伝播させるのではなく、`ereport` が `ErrorData` を構築して大域ジャンプで捕捉側へ制御を戻します。カタログ情報は毎回ページを読み直すのではなく、プロセス内にキャッシュし、他バックエンドの DDL とは無効化メッセージで整合を取ります。

## コンポーネント

- メモリ管理 — メモリコンテキストの木と `palloc` による確保、`MemoryContextReset`/`MemoryContextDelete` による一括解放を担う基盤中の基盤。[12.1 メモリ管理](12-Utilities/12.1-Memory-Management.md)
- カタログキャッシュとプランキャッシュ — リレーション記述子（`relcache.c`）、システムカタログ検索（`syscache.c`、`catcache.c`）、準備済みプランの保持（`plancache.c`）。[12.2 カタログキャッシュとプランキャッシュ](12-Utilities/12.2-Caches.md)
- 設定システム GUC — `postgresql.conf`、起動オプション、`SET` コマンドを単一の変数テーブルに統合し、文脈ごとの変更可否を管理する。[12.3 設定システム GUC](12-Utilities/12.3-GUC.md)
- エラー処理とログ出力 — `ereport`/`elog` による構造化エラー報告、サーバログとクライアントへの振り分け、エラー状態の捕捉と再送出。[12.4 エラー処理とログ出力](12-Utilities/12.4-Error-Logging.md)
- 実行時統計情報の収集 — テーブル・インデックス・関数などのアクセス統計とバックエンド状態を共有メモリ経由で集計する。[12.5 実行時統計情報の収集](12-Utilities/12.5-Runtime-Statistics.md)
- 拡張統計 — 複数列の相関を表す多変量統計の定義と、プランナによる利用。[12.6 拡張統計](12-Utilities/12.6-Extended-Statistics.md)
- ソートとタプルストア — 外部マージソート（`tuplesort.c`）と、作業用タプル集合の保持（`tuplestore.c`）。[12.7 ソートとタプルストア](12-Utilities/12.7-Sort-Tuplestore.md)
- 文字コード変換とロケール — クライアント／サーバ間の符号化変換と、照合順序・文字分類などのロケール依存処理。[12.8 文字コード変換とロケール](12-Utilities/12.8-Encoding-Locale.md)
- 共通データ構造と雑ユーティリティ — 動的ハッシュ表（`dynahash.c`）など、各層が共有する小さなデータ構造と補助関数群。[12.9 共通データ構造と雑ユーティリティ](12-Utilities/12.9-Common-Data-Structures.md)
- JITコンパイル基盤 — 式評価やタプル変形を LLVM でコンパイルするための基盤と、プロバイダの差し替え機構。[12.10 JITコンパイル基盤](12-Utilities/12.10-JIT.md)

## サブシステム図

```mermaid
flowchart TD
    UPPER["バックエンド各層（パーサ、プランナ、エグゼキュータ、ストレージ）"]
    MCXT["メモリ管理 src/backend/utils/mmgr/mcxt.c"]
    ASET["確保方式の実装 aset.c / generation.c / slab 相当（utils/mmgr）"]
    ELOG["エラー処理 src/backend/utils/error/elog.c"]
    GUC["設定 GUC src/backend/utils/misc/guc.c"]
    RELCACHE["リレーションキャッシュ src/backend/utils/cache/relcache.c"]
    SYSCACHE["カタログキャッシュ syscache.c / catcache.c"]
    PLANCACHE["プランキャッシュ src/backend/utils/cache/plancache.c"]
    PGSTAT["統計収集 src/backend/utils/activity/pgstat.c"]
    SORT["ソート src/backend/utils/sort/tuplesort.c と tuplestore.c"]
    MB["文字コード変換 src/backend/utils/mb/mbutils.c"]
    HASH["動的ハッシュ表 src/backend/utils/hash/dynahash.c"]

    UPPER -->|"palloc / pfree"| MCXT
    MCXT -->|"methods 仮想表で委譲"| ASET
    UPPER -->|"ereport / elog"| ELOG
    ELOG -->|"ErrorData を ErrorContext に構築"| MCXT
    UPPER -->|"GetConfigOption などで現在値を参照"| GUC
    UPPER -->|"RelationIdGetRelation"| RELCACHE
    RELCACHE -->|"カタログ行の検索"| SYSCACHE
    RELCACHE -->|"記述子を CacheMemoryContext に保持"| MCXT
    PLANCACHE -->|"無効化コールバックを登録"| RELCACHE
    UPPER -->|"統計カウンタの更新"| PGSTAT
    UPPER -->|"ソートと作業集合"| SORT
    UPPER -->|"符号化変換"| MB
    SYSCACHE -->|"ハッシュ表を土台に使用"| HASH
    RELCACHE -->|"ハッシュ表を土台に使用"| HASH
```

## データフロー

主要な経路を、呼び出しの順にたどります。

1. **メモリ確保** — バックエンドの任意のコードが `src/backend/utils/mmgr/mcxt.c:palloc` を呼ぶと、現在の `CurrentMemoryContext` の `methods` 仮想表を通じて実装（アロケーションセット等）に委譲され、確保されます。フェーズ終了時には `src/backend/utils/mmgr/mcxt.c:MemoryContextReset` または `src/backend/utils/mmgr/mcxt.c:MemoryContextDelete` が、そのコンテキストと子コンテキストの確保分をまとめて解放します。コンテキストの切り替えは `src/include/utils/palloc.h:MemoryContextSwitchTo` で行います。
2. **エラー報告** — `ereport(ERROR, ...)` は `src/backend/utils/error/elog.c:errstart` で `ErrorData` の構築を始め、`errmsg` などがメッセージを積み、`src/backend/utils/error/elog.c:errfinish` が `src/backend/utils/error/elog.c:EmitErrorReport` でサーバログとクライアントへ振り分けて出力します。`ERROR` 以上では出力後に捕捉側（`PG_TRY`/`PG_CATCH`）へ大域ジャンプで制御が戻り、通常の戻り値としては返りません。再送出は `src/backend/utils/error/elog.c:pg_re_throw` が担います。
3. **リレーション記述子の取得** — エグゼキュータ等が `src/backend/utils/cache/relcache.c:RelationIdGetRelation` を呼ぶと、キャッシュにあれば参照カウントを増やして返し、なければ `src/backend/utils/cache/relcache.c:RelationBuildDesc` がシステムカタログを走査して記述子を構築し、`CacheMemoryContext` 上に登録します。他バックエンドの DDL による無効化は `src/backend/utils/cache/relcache.c:RelationCacheInvalidateEntry` で該当エントリを破棄させます。起動時の初期化は `src/backend/utils/cache/relcache.c:RelationCacheInitialize` から段階的に行われます。
4. **設定の初期化と参照** — 起動時に `src/backend/utils/misc/guc.c:InitializeGUCOptions` が変数テーブルを既定値で初期化し、設定ファイルの読み込み（`ProcessConfigFile` 系）が値を上書きします。実行中の `SET` は `src/backend/utils/misc/guc.c:set_config_option` を通り、文脈（`PGC_POSTMASTER`、`PGC_SIGHUP`、`PGC_USERSET` 等）に応じた変更可否の検査を受けます。各層は `src/backend/utils/misc/guc.c:GetConfigOptionByName` などで現在値を参照しますが、頻出パラメータは型付きのグローバル変数として直接参照されるのが通例です。

エラー報告は要求／応答に近い流れを持つため、時系列でも示します。

```mermaid
sequenceDiagram
    participant CALLER as "呼び出し元コード"
    participant ELOG as "elog.c"
    participant OUT as "サーバログとクライアント"
    CALLER->>ELOG: ereport で errstart を呼び ErrorData を構築開始
    CALLER->>ELOG: errmsg や errdetail で項目を追加
    CALLER->>ELOG: errfinish で確定
    ELOG->>OUT: EmitErrorReport でレベルに応じて出力
    ELOG-->>CALLER: ERROR 以上では大域ジャンプで捕捉側へ制御を戻す
```

## 共有データ型

このサブシステムの「語彙」となる中心的な型を 3 つ示します。いずれも utils の外の層からも直接参照されます。

### MemoryContextData（メモリコンテキスト）

`src/include/nodes/memnodes.h:MemoryContextData`

```c
typedef struct MemoryContextData
{
	pg_node_attr(abstract)		/* there are no nodes of this type */

	NodeTag		type;			/* identifies exact kind of context */
	/* these two fields are placed here to minimize alignment wastage: */
	bool		isReset;		/* T = no space allocated since last reset */
	bool		allowInCritSection; /* allow palloc in critical section */
	Size		mem_allocated;	/* track memory allocated for this context */
	const MemoryContextMethods *methods;	/* virtual function table */
	MemoryContext parent;		/* NULL if no parent (toplevel context) */
	MemoryContext firstchild;	/* head of linked list of children */
	MemoryContext prevchild;	/* previous child of same parent */
	MemoryContext nextchild;	/* next child of same parent */
	const char *name;			/* context name */
	const char *ident;			/* context ID if any */
	MemoryContextCallback *reset_cbs;	/* list of reset/delete callbacks */
} MemoryContextData;
```

`methods` が確保・解放・リセットの実装（アロケーションセット、世代別、スラブ等）を切り替える仮想表で、`mcxt.c` の共通処理はこの表越しに実装へ委譲します。`parent`／`firstchild`／`prevchild`／`nextchild` でコンテキスト同士が木をなし、親の削除が子へ再帰する構造を支えます。`isReset` は「前回リセット以降なにも確保されていない」ことを示し、無駄なリセット処理を省くための印です。最上位の `TopMemoryContext`、エラー処理専用の `ErrorContext`、キャッシュ専用の `CacheMemoryContext` はいずれもこの型のインスタンスで、`src/backend/utils/mmgr/mcxt.c:MemoryContextInit` で初期化されます。

### ErrorData（エラー情報）

`src/include/utils/elog.h:ErrorData`

```c
typedef struct ErrorData
{
	int			elevel;			/* error level */
	bool		output_to_server;	/* will report to server log? */
	bool		output_to_client;	/* will report to client? */
	bool		hide_stmt;		/* true to prevent STATEMENT: inclusion */
	bool		hide_ctx;			/* true to prevent CONTEXT: inclusion */
	const char *filename;		/* __FILE__ of ereport() call */
	int			lineno;			/* __LINE__ of ereport() call */
	const char *funcname;		/* __func__ of ereport() call */
	const char *domain;			/* message domain */
	const char *context_domain; /* message domain for context message */
	int			sqlerrcode;		/* encoded ERRSTATE */
	char	   *message;		/* primary error message (translated) */
	char	   *detail;			/* detail error message */
	char	   *detail_log;		/* detail error message for server log only */
	char	   *hint;			/* hint message */
	char	   *context;			/* context message */
	char	   *backtrace;		/* backtrace */
	const char *message_id;		/* primary message's id (original string) */
	char	   *schema_name;	/* name of schema */
	char	   *table_name;		/* name of table */
	char	   *column_name;	/* name of column */
	char	   *datatype_name;	/* name of datatype */
	char	   *constraint_name;	/* name of constraint */
	int			cursorpos;		/* cursor index into query string */
	int			internalpos;	/* cursor index into internalquery */
	char	   *internalquery;	/* text of internally-generated query */
	int			saved_errno;	/* errno at entry */

	/* context containing associated non-constant strings */
	struct MemoryContextData *assoc_context;
} ErrorData;
```

`elevel` が重大度、`sqlerrcode` が SQLSTATE を符号化したエラーコード、`message`／`detail`／`hint`／`context` が表示項目です。末尾の `assoc_context` が重要で、非定数の文字列はすべてこのメモリコンテキスト上に確保されます。つまり `ErrorData` の寿命は `assoc_context` の寿命と一致し、捕捉側が `src/backend/utils/error/elog.c:CopyErrorData` で複製しない限り、コンテキストのリセットとともに内容は失われます。

### config_generic（GUC 変数の共通表現）

`src/include/utils/guc_tables.h:config_generic`

```c
struct config_generic
{
	/* constant fields, must be set correctly in initial value: */
	const char *name;			/* name of variable */
	GucContext	context;		/* context required to set the variable */
	enum config_group group;	/* to help organize variables by function */
	const char *short_desc;		/* short desc. of this variable's purpose */
	const char *long_desc;		/* long desc. of this variable's purpose */
	int			flags;			/* flag bits, see guc.h */
	enum config_type vartype;	/* type of variable */
	/* variable fields, initialized at runtime: */
	int			status;			/* status bits, see below */
	GucSource	source;			/* source of the current actual value */
	GucSource	reset_source;	/* source of the reset_value */
	GucContext	scontext;		/* context that set the current value */
	GucContext	reset_scontext; /* context that set the reset value */
	Oid			srole;			/* role that set the current value */
	Oid			reset_srole;	/* role that set the reset value */
	GucStack   *stack;			/* stacked prior values */
	void	   *extra;			/* "extra" pointer for current actual value */
	void	   *reset_extra;
	dlist_node	nondef_link;	/* list link for variables that have source
								 * different from PGC_S_DEFAULT */
	slist_node	stack_link;		/* list link for variables that have non-NULL
								 * stack */
	slist_node	report_link;	/* list link for variables that have the
								 * GUC_NEEDS_REPORT bit set in status */
	char	   *last_reported;	/* if variable is GUC_REPORT, value last sent
								 * to client (NULL if not yet sent) */
	char	   *sourcefile;		/* file current setting is from (NULL if not
								 * set in config file) */
	int			sourceline;		/* line in source file */

	/* fields for specific variable types */
	union
	{
		struct config_bool _bool;
		struct config_int _int;
		struct config_real _real;
		struct config_string _string;
		struct config_enum _enum;
	};
};
```

前半の定数部（`name`、`context`、`group`、説明文、`vartype`）は変数の定義そのもので、静的テーブルに並びます。後半の実行時部は現在値の出所（`source`、設定した文脈 `scontext` とロール `srole`）と、トランザクションやセッションで局所的に上書きされた旧値を積む `stack` を保持します。型ごとの実値（既定値・現在値・リセット値・検査フック等）は末尾の共用体に型別構造体として格納され、`guc.c` は `vartype` で分岐してこれを操作します。変数の検索は `src/backend/utils/misc/guc.c:find_option` がこの構造体へのポインタを返し、以降の読み書きはすべてこの表現を介して行われます。

## 主要な設計判断

- **メモリ解放はコンテキスト単位が原則** — 個別の `pfree` は存在しますが、寿命管理の基本は「フェーズに対応するコンテキストを作り、終わったら丸ごとリセット／削除する」ことです。メモリリーク対策とエラー時の後片付け（エラー回復時に作業用コンテキストをリセットすればよい）はこの前提に依存しています。
- **エラーは大域ジャンプで伝播する** — `ereport(ERROR)` は戻りません。捕捉しないエラーはトランザクション中断とプロセスのクリーンアップに直結するため、基盤層のコードは「途中でジャンプされても壊れない」よう、共有状態の更新順序に注意して書かれています。
- **キャッシュはプロセス内に置き、無効化で整合を取る** — リレーションキャッシュもシステムカタログキャッシュも共有メモリではなく各バックエンドの私有メモリにあり、他バックエンドの DDL とは共有無効化メッセージで同期します。キャッシュエントリの寿命は `CacheMemoryContext` に紐づきます。
- **設定は単一テーブルに一元化され、出所を常に記録する** — GUC 変数は組み込み・拡張とも同じ `config_generic` 表現で管理され、現在値が設定ファイル・コマンドライン・`SET` のどれ由来かを保持します。変更可否は値ではなく文脈（いつ・誰が設定するか）で決まります。
- **基盤層は上位層を知らない** — utils のコードはパーサやエグゼキュータの都合を直接参照せず、コールバック（無効化コールバック、リセットコールバック、GUC の検査・代入フック）で拡張点だけを提供します。この方向の依存が保たれることで、全層から安全に呼び出せる土台になっています。

Sources:

- src/backend/utils/mmgr/mcxt.c
- src/backend/utils/cache/relcache.c
- src/backend/utils/error/elog.c
- src/backend/utils/misc/guc.c
- src/include/nodes/memnodes.h
- src/include/utils/elog.h
- src/include/utils/guc_tables.h
- src/include/utils/palloc.h

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
