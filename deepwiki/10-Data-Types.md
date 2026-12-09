# データ型と組み込み関数

<details>
<summary>関連ソースファイル</summary>

- [`src/backend/utils/adt/datum.c`](src/backend/utils/adt/datum.c)
- [`src/backend/utils/adt/numeric.c`](src/backend/utils/adt/numeric.c)
- [`src/backend/utils/fmgr/fmgr.c`](src/backend/utils/fmgr/fmgr.c)
- [`src/include/fmgr.h`](src/include/fmgr.h)
- [`src/include/postgres.h`](src/include/postgres.h)

</details>

このサブシステムは、PostgreSQL のすべての値がバックエンド内部で行き交うときの共通表現である `Datum` と、その値に対する演算・入出力・変換を実装する組み込みデータ型群（`src/backend/utils/adt/` 配下の約120ファイル）、そして型固有の関数や演算子を統一された呼び出し規約でディスパッチする関数マネージャ（fmgr、`src/backend/utils/fmgr/fmgr.c`）から構成されます。エグゼキュータやプランナが式を評価するとき、値の受け渡しは常に `Datum` で行われ、実際の処理は fmgr 経由で各型の C 関数（`pg_proc` カタログに登録された関数）へ委譲されます。

入力側では、クライアントから届いたテキスト表現が型ごとの入力関数で `Datum` に変換され、ストレージ層からはタプルから取り出された列値が `Datum` として渡されます。出力側では、演算結果の `Datum` がそのまま次の演算子の入力になるか、型ごとの出力関数でテキスト化されてクライアントへ返されます。型のメタ情報（`typlen`、`typbyval`、入出力関数の OID など）は `pg_type` カタログが保持し、`Datum` の解釈は常にそのメタ情報と対で行われます。

## コンポーネント

- [10.1 基本スカラー型とDatum表現](10-Data-Types/10.1-Scalar-Types.md) — `Datum` の表現規約と、`bool`・整数・浮動小数点など値渡し型の実装（`src/backend/utils/adt/datum.c`、`int.c`、`float.c` など）。
- [10.2 文字列と日時型](10-Data-Types/10.2-Text-Datetime.md) — `text`/`varchar` 等の可変長型と `date`/`timestamp` 系の実装（`src/backend/utils/adt/varchar.c`、`date.c`、`timestamp.c` など）。
- [10.3 JSON・JSONBとJSONPath](10-Data-Types/10.3-JSON.md) — `json`/`jsonb` の格納形式と JSONPath 実行（`src/backend/utils/adt/jsonb.c`、`jsonpath_exec.c` など）。
- [10.4 配列・範囲型・多重範囲型](10-Data-Types/10.4-Array-Range.md) — 配列型、範囲型、多重範囲型の表現と演算（`src/backend/utils/adt/arrayfuncs.c`、`rangetypes.c` など）。
- [10.5 ネットワーク型・幾何型・その他の型](10-Data-Types/10.5-Network-Geo-Misc.md) — `inet`/`cidr`、幾何型、`numeric` をはじめとするその他の組み込み型（`src/backend/utils/adt/network.c`、`geo_ops.c`、`numeric.c` など）。
- [10.6 関数マネージャ](10-Data-Types/10.6-Function-Manager.md) — `FmgrInfo` の構築、呼び出し規約、言語ハンドラへの分岐（`src/backend/utils/fmgr/fmgr.c`）。

## サブシステム図

```mermaid
flowchart TD
    EX["エグゼキュータ・プランナ（式評価）"] -->|"FmgrInfo と Datum で呼び出し"| FM["fmgr.c 関数マネージャ"]
    FM -->|"組み込み関数の高速検索"| BT["fmgrtab.h 組み込み関数表"]
    FM -->|"pg_proc を検索"| CAT["pg_proc カタログ"]
    FM -->|"C 関数を呼び出し"| ADT["adt 配下の型別関数群"]
    ADT --> SCALAR["int.c / float.c / bool.c など"]
    ADT --> NUM["numeric.c"]
    ADT --> TEXT["varchar.c / date.c / timestamp.c"]
    ADT --> JSON["jsonb.c / jsonpath_exec.c"]
    ADT --> ARR["arrayfuncs.c / rangetypes.c"]
    ADT --> MISC["network.c / geo_ops.c"]
    ADT -->|"Datum のコピー・比較・直列化"| DATUM["datum.c"]
    IO["クライアントとの入出力"] -->|"入力関数・出力関数経由"| FM
```

## データフロー

型の関数が1回呼ばれるまでの主要な経路は次のとおりです。

1. 呼び出し側は関数の OID から `src/backend/utils/fmgr/fmgr.c:fmgr_info` を呼び、`FmgrInfo` を初期化します。同じ関数を繰り返し呼ぶ場合、この検索は1回だけ行い `FmgrInfo` を再利用します。
2. `src/backend/utils/fmgr/fmgr.c:fmgr_info_cxt_security` は、まず `src/backend/utils/fmgr/fmgr.c:fmgr_isbuiltin` で組み込み関数表を引く高速パスを試し、ヒットすれば `pg_proc` を参照せずに `fn_addr` を設定します。
3. 組み込み表にない場合は `pg_proc` のシステムキャッシュを検索し、`prolang` に応じて分岐します。C 言語関数は `src/backend/utils/fmgr/fmgr.c:fmgr_info_C_lang` が共有ライブラリをロードして関数ポインタを解決し、SQL 関数は `fmgr_sql`、その他の言語は言語ハンドラ経由（`src/backend/utils/fmgr/fmgr.c:fmgr_info_other_lang`）となります。`prosecdef` などが設定されている場合は `src/backend/utils/fmgr/fmgr.c:fmgr_security_definer` がラッパとして差し込まれます。
4. 実際の呼び出しは `src/include/fmgr.h:FunctionCallInvoke` マクロで行われ、`FunctionCallInfo`（引数の `Datum` 配列、NULL フラグ、照合順序を含む）を引数に `fn_addr` が指す C 関数が実行され、戻り値として `Datum` が返ります。`strict` な関数については、引数に NULL があれば呼び出し自体が省略され NULL が返ります。
5. テキスト入出力も同じ経路を通ります。`src/backend/utils/fmgr/fmgr.c:InputFunctionCall` が型の入力関数を呼び文字列を `Datum` 化し、`src/backend/utils/fmgr/fmgr.c:OutputFunctionCall` が型の出力関数を呼び `Datum` を文字列化します。
6. `Datum` のコピーや等値判定が必要な場面では `src/backend/utils/adt/datum.c:datumCopy`、`src/backend/utils/adt/datum.c:datumIsEqual` が使われ、プロセス間転送では `src/backend/utils/adt/datum.c:datumSerialize` と `src/backend/utils/adt/datum.c:datumRestore` が使われます。
7. 個別の型関数は `Datum` を型固有の表現に変換して演算します。たとえば `numeric` では `src/backend/utils/adt/numeric.c:numeric_in` が文字列を `NumericData` に変換し、`src/backend/utils/adt/numeric.c:numeric_add` が加算を行い、`src/backend/utils/adt/numeric.c:numeric_out` が表示用文字列に戻します。

```mermaid
sequenceDiagram
    participant EX as "エグゼキュータ"
    participant FM as "fmgr.c"
    participant CAT as "pg_proc カタログ"
    participant TF as "型別 C 関数"
    EX->>FM: "fmgr_info で FmgrInfo を構築する"
    FM->>CAT: "関数 OID で pg_proc を検索する"
    CAT-->>FM: "prolang や strict などの属性"
    FM-->>EX: "fn_addr を設定した FmgrInfo"
    EX->>FM: "FunctionCallInvoke に Datum 配列を渡す"
    FM->>TF: "fn_addr の関数を実行する"
    TF-->>EX: "結果の Datum と isnull"
```

## 共有データ型

### Datum

すべての値の汎用キャリアです。定義は `src/include/postgres.h:Datum` にあります。

```c
typedef uint64_t Datum;
```

64ビット値そのものには型情報が含まれません。解釈は `pg_type` の `typbyval` と `typlen` によって決まります。`src/backend/utils/adt/datum.c` 冒頭の規約では次の4通りが定められています。

- `typbyval` が真の型: 値そのものが `Datum` の中に格納され、`typlen` は 0 より大きく `sizeof(Datum)` 以下です。
- 値渡しでなく `typlen > 0` の型: `Datum` は固定長バイト列へのポインタです。
- 値渡しでなく `typlen == -1` の型: `Datum` は可変長型 `varlena` へのポインタで、実長は varlena ヘッダが保持します。TOAST された値もこの形であり、`datum.c` のルーチンは TOAST 済み `Datum` を特別扱いしません（圧縮データや TOAST 参照そのものをコピー・比較します）。
- 値渡しでなく `typlen == -2` の型: `Datum` は NUL 終端 C 文字列へのポインタです。

NULL は `Datum` の値では表現されず、呼び出し側が別途 NULL フラグ（後述の `NullableDatum` やタプルの NULL ビットマップ）で保持します。

### FmgrInfo と FunctionCallInfoBaseData

関数呼び出しの「検索済み情報」と「1回の呼び出しの引き渡し」を分担する2つの構造体で、いずれも `src/include/fmgr.h` で定義されます。`src/include/fmgr.h:FmgrInfo` は次のとおりです。

```c
typedef struct FmgrInfo
{
	PGFunction	fn_addr;		/* pointer to function or handler to be called */
	Oid			fn_oid;			/* OID of function (NOT of handler, if any) */
	short		fn_nargs;		/* number of input args (0..FUNC_MAX_ARGS) */
	bool		fn_strict;		/* function is "strict" (NULL in => NULL out) */
	bool		fn_retset;		/* function returns a set */
	unsigned char fn_stats;		/* collect stats if track_functions > this */
	void	   *fn_extra;		/* extra space for use by handler */
	MemoryContext fn_mcxt;		/* memory context to store fn_extra in */
	Node	   *fn_expr;		/* expression parse tree for call, or NULL */
} FmgrInfo;
```

`fn_addr` が実際の呼び出し先、`fn_oid` が対象関数の OID（ハンドラの OID ではない）です。`fn_extra` は呼び出された関数やハンドラがキャッシュ等に使う自由領域で、その確保先メモリコンテキストが `fn_mcxt` です。不変条件として、`fmgr_info_cxt_security` は `fn_oid` を**最後に**設定します。一部のコードが「`fn_oid` が有効なら構造体全体が有効」と仮定するためです。

`src/include/fmgr.h:FunctionCallInfoBaseData` は呼び出しごとに用意される側です。

```c
typedef struct FunctionCallInfoBaseData
{
	FmgrInfo   *flinfo;			/* ptr to lookup info used for this call */
	Node	   *context;		/* pass info about context of call */
	Node	   *resultinfo;		/* pass or return extra info about result */
	Oid			fncollation;	/* collation for function to use */
#define FIELDNO_FUNCTIONCALLINFODATA_ISNULL 4
	bool		isnull;			/* function must set true if result is NULL */
	short		nargs;			/* # arguments actually passed */
#define FIELDNO_FUNCTIONCALLINFODATA_ARGS 6
	NullableDatum args[FLEXIBLE_ARRAY_MEMBER];
} FunctionCallInfoBaseData;
```

引数は末尾のフレキシブル配列 `args` に `NullableDatum`（`Datum` と NULL フラグの組）として並びます。呼び出された関数は `isnull`（と必要に応じて `resultinfo` の指す先）だけを設定し、それ以外のフィールドや引数配列を変更してはならない、というのが規約です。再呼び出し時に同じ引数が使い回されるためです。

### NumericData

可変長型の格納形式の代表例として、`src/backend/utils/adt/numeric.c:NumericData` を示します。

```c
struct NumericData
{
	int32		vl_len_;		/* varlena header (do not touch directly!) */
	union NumericChoice choice; /* choice of format */
};
```

先頭は varlena ヘッダで、`choice` の先頭ワード（`n_header`）の高位ビットが形式を判別します。`NUMERIC_SHORT` なら2バイトヘッダの短形式（符号・表示スケール・重みをヘッダに詰め込む）、`NUMERIC_POS`/`NUMERIC_NEG` なら長形式、`NUMERIC_SPECIAL` なら NaN や Infinity を表します。桁は基数 `NBASE` の `NumericDigit` 配列として続き、先行・末尾のゼロ桁は除去された形で格納されます（値ゼロは桁を持ちません）。

## 主要な設計判断

- **値はすべて `Datum` に統一される。** 型ごとに異なる C 表現を持たず、汎用コード（エグゼキュータ、ソート、ハッシュ等）は `Datum` と `pg_type` のメタ情報だけで動作します。型固有の知識は各型の関数の中に閉じ込められます。
- **検索と呼び出しの分離。** `pg_proc` の検索と関数ポインタ解決は `fmgr_info` で1回だけ行い、`FmgrInfo` を使い回すことで、行ごとに繰り返される式評価のオーバーヘッドを避けています。組み込み関数については `fmgr_isbuiltin` によるカタログ検索なしの高速パスがあります。
- **NULL は `Datum` の外で管理する。** 値そのものに NULL 表現を持たせず、`strict` 関数の短絡（NULL 入力なら呼ばずに NULL を返す）も含め、NULL の伝播は fmgr と呼び出し側の規約で処理します。
- **拡張はカタログ登録で完結する。** 新しい型や関数は `pg_type`/`pg_proc` への登録と C 関数の実装で追加でき、fmgr 自体の変更は不要です。C 言語以外の言語も `prolang` ごとのハンドラ経由で同じ呼び出し規約に乗ります。
- **`numeric` は二進浮動小数点ではなく十進の桁配列で保持する。** 精度を落とさない代わりに演算はソフトウェア実装となり、`NumericVar` という作業用表現へ変換して計算する設計になっています。

Sources:

- src/backend/utils/adt/datum.c
- src/backend/utils/adt/numeric.c
- src/backend/utils/fmgr/fmgr.c
- src/include/fmgr.h
- src/include/postgres.h

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
