# 全文検索と正規表現

<details>
<summary>関連ソースファイル</summary>

- [`src/backend/regex/regcomp.c`](src/backend/regex/regcomp.c)
- [`src/backend/tsearch/ts_utils.c`](src/backend/tsearch/ts_utils.c)
- [`src/backend/utils/adt/tsvector.c`](src/backend/utils/adt/tsvector.c)
- [`src/include/tsearch/ts_type.h`](src/include/tsearch/ts_type.h)
- [`src/include/tsearch/ts_utils.h`](src/include/tsearch/ts_utils.h)
- [`src/include/regex/regguts.h`](src/include/regex/regguts.h)

</details>

このサブシステムは、文字列に対する2種類の高度な検索機能を提供します。1つは全文検索で、自然言語テキストを語彙素（レキシーム）と出現位置の集合である `tsvector` に変換し、`tsquery` で表現した検索条件と照合します。もう1つは正規表現で、パターンをコンパイルしてテキストに照合するエンジンです。どちらも入力は通常のSQLのテキスト値であり、出力は `tsvector` / `tsquery` という専用のvarlena型の値、あるいはマッチ成否やマッチ位置といった照合結果としてクエリ処理側へ返ります。

全文検索側は `src/backend/tsearch/` が変換と照合の本体を持ち、`src/backend/utils/adt/tsvector.c` などのデータ型サポートが入出力や演算子を担います。正規表現側は `src/backend/regex/` がエンジン本体であり、`src/backend/utils/adt/regexp.c` のSQL関数群がコンパイル結果のキャッシュを持ってエンジンを呼び出します。

## コンポーネント

- [11.1 全文検索エンジン](11-Text-Search/11.1-Full-Text-Search.md) — テキストをパーサでトークンに分割し、辞書で正規化して `tsvector` を構築し、`tsquery` と照合する中核処理（`src/backend/tsearch/`）。
- [11.2 全文検索のデータ型サポート](11-Text-Search/11.2-TS-Types.md) — `tsvector` / `tsquery` の入出力、比較、演算子、集約などのデータ型サポート（`src/backend/utils/adt/tsvector.c` ほか）。
- [11.3 正規表現エンジン](11-Text-Search/11.3-Regex-Engine.md) — Henry Spencer 由来の正規表現エンジンで、パターンをNFAへコンパイルしDFAで実行する（`src/backend/regex/`）。

## サブシステム図

```mermaid
flowchart TD
    SQL["SQLのテキスト入力"]
    TO["to_tsany.c to_tsvector()"]
    WP["wparser.c / ts_parse.c 構文解析"]
    DICT["dict.c 辞書による正規化"]
    TSV["tsvector.c TSVector構築"]
    PQ["tsquery.c parse_tsquery()"]
    TSQ["TSQuery"]
    EXE["ts_utils.h TS_execute() 照合"]
    GIN["GiST / GIN インデックス"]
    RE["regexp.c RE_compile_and_cache()"]
    RC["regcomp.c pg_regcomp()"]
    NFA["regc_nfa.c NFA構築"]
    RX["regexec.c pg_regexec()"]
    DFA["rege_dfa.c DFA実行"]

    SQL -->|"文書テキスト"| TO
    TO --> WP
    WP -->|"トークン列"| DICT
    DICT -->|"レキシームと位置"| TSV
    SQL -->|"検索条件テキスト"| PQ
    PQ --> TSQ
    TSV --> EXE
    TSQ --> EXE
    TSV --> GIN
    SQL -->|"パターンと対象文字列"| RE
    RE --> RC
    RC --> NFA
    RE --> RX
    NFA --> RX
    RX --> DFA
```

## データフロー

全文検索の索引付け経路は次のとおりです。

1. `src/backend/tsearch/to_tsany.c:to_tsvector` が設定（`pg_ts_config`）を受け取り、文書テキストの変換を開始する。
2. `src/backend/tsearch/ts_parse.c` と `src/backend/tsearch/wparser.c` がテキストをトークンへ分割し、トークン種別を付ける。
3. `src/backend/tsearch/dict.c` 経由で辞書（`src/backend/tsearch/dict_simple.c`、`dict_ispell.c`、`dict_synonym.c`、`dict_thesaurus.c`）がトークンをレキシームへ正規化する。ストップワードの読み込みと二分探索には `src/backend/tsearch/ts_utils.c:readstoplist` と `src/backend/tsearch/ts_utils.c:searchstoplist` が使われる。
4. レキシームと位置が集約され、`src/include/tsearch/ts_type.h:TSVectorData` 形式の `tsvector` ができる。テキスト表現からの変換は `src/backend/utils/adt/tsvector.c:tsvectorin`、テキスト表現への変換は `src/backend/utils/adt/tsvector.c:tsvectorout` が担う。

検索経路は次のとおりです。

1. `src/backend/utils/adt/tsquery.c:parse_tsquery` が検索条件テキストを後置記法の `src/include/tsearch/ts_type.h:TSQueryData` へ変換する。
2. `src/include/tsearch/ts_utils.h:TS_execute` が `QueryItem` 列を評価し、`tsvector` 側のレキシームと位置に対して演算子（AND、OR、NOT、フレーズ演算子）を適用する。
3. インデックス検索では GiST / GIN が候補行を絞り込み、必要に応じて `TS_execute` による再チェックが行われる。

正規表現の経路は次のとおりです。

1. `src/backend/utils/adt/regexp.c:RE_compile_and_cache` がパターンをコンパイルし、同一パターンの再利用に備えてキャッシュする。
2. `src/backend/regex/regcomp.c:pg_regcomp` がパターンを字句解析・構文解析し、`src/backend/regex/regc_nfa.c` でNFAを構築して最適化する。
3. `src/backend/regex/regexec.c:pg_regexec` がコンパイル済みパターンを対象文字列に照合し、内部では `src/backend/regex/rege_dfa.c` のDFA実行が使われる。

```mermaid
sequenceDiagram
    participant Q as "SQL関数 regexp.c"
    participant C as "regcomp.c pg_regcomp"
    participant E as "regexec.c pg_regexec"
    Q->>C: パターン文字列とフラグと照合順序を渡す
    C-->>Q: コンパイル済み regex_t を返す
    Q->>E: コンパイル済みパターンと対象文字列を渡す
    E-->>Q: マッチ成否と部分マッチ位置を返す
```

## 共有データ型

全文検索のコンポーネント間で受け渡される中心的な語彙は、`tsvector` の物理表現である `WordEntry` と `TSVectorData`、および `tsquery` の物理表現である `TSQueryData` です。いずれも `src/include/tsearch/ts_type.h` で定義されます。

`src/include/tsearch/ts_type.h:WordEntry`:

```c
typedef struct
{
	uint32
				haspos:1,
				len:11,			/* MAX 2Kb */
				pos:20;			/* MAX 1Mb */
} WordEntry;
```

`WordEntry` はレキシーム1件分の索引です。`haspos` は位置情報を持つかどうか、`len` はレキシーム文字列のバイト長（最大2KB）、`pos` は `WordEntry` 配列の終端からレキシーム文字列までのバイトオフセット（最大1MB）を保持します。

`src/include/tsearch/ts_type.h:TSVectorData`:

```c
typedef struct
{
	int32		vl_len_;		/* varlena header (do not touch directly!) */
	int32		size;			/* number of entries[] items */
	WordEntry	entries[FLEXIBLE_ARRAY_MEMBER];
	/* lexemes follow the entries[] array */
} TSVectorData;
```

`TSVectorData` は varlena ヘッダの後ろにレキシーム件数 `size` と `WordEntry` 配列を持ち、配列の直後にレキシーム文字列と位置データが続きます。不変条件として、`WordEntry` 配列は `tsCompareString()`（レキシーム文字列の memcmp）順にソートされていなければならず、各レキシームの位置は0でなく、ソート済みで重複がありません。この整列があるため、検索時はレキシームを二分探索できます。

`src/include/tsearch/ts_type.h:TSQueryData`:

```c
typedef struct
{
	int32		vl_len_;		/* varlena header (do not touch directly!) */
	int32		size;			/* number of QueryItems */
	char		data[FLEXIBLE_ARRAY_MEMBER];	/* data starts here */
} TSQueryData;
```

`TSQueryData` は `QueryItem`（被演算子 `QueryOperand` と演算子 `QueryOperator` の共用体）の後置記法配列と、その後ろに置かれた被演算子文字列から成ります。`QueryOperand` はレキシーム文字列そのものではなく、そのCRC（`valcrc`）と重みマスク、前方一致フラグを保持し、照合時に `WordEntry` 側と対応付けられます。

## 主要な設計判断

- **レキシームの整列と位置の同梱**: `tsvector` はレキシームをソート済みに保ち、位置と重みを同じ datum 内に格納します。これにより照合はインデックスなしでも二分探索で開始でき、フレーズ検索も位置情報だけで完結します。
- **パーサと辞書の差し替え可能性**: トークン分割（パーサ）と正規化（辞書）はカタログで設定される差し替え可能な部品であり、言語ごとに異なる形態素処理を同じ `tsvector` / `tsquery` の枠組みで扱えます。辞書設定ファイルのパス解決は `src/backend/tsearch/ts_utils.c:get_tsearch_config_filename` が担い、パス名攻撃を防ぐためファイル名に使える文字を制限しています。
- **正規表現はコンパイルと実行の分離**: `src/backend/regex/regcomp.c:pg_regcomp` がパターンをNFAへコンパイルし、`src/backend/regex/regexec.c:pg_regexec` が実行します。SQL層の `src/backend/utils/adt/regexp.c:RE_compile_and_cache` がコンパイル結果をキャッシュするため、行ごとの評価でもコンパイルは原則1回です。
- **照合順序への依存**: 正規表現エンジンはコンパイル時に `src/backend/regex/regcomp.c:pg_regcomp` 内で照合順序（コレーション）を固定します（`pg_set_regex_collation()`）。文字クラスや大文字小文字の扱いはロケール依存であり、同じパターンでも照合順序が変われば結果が変わり得ます。

## 関連セクション

- [3 クエリ処理](3-Query-Processing.md) — 全文検索の述語や正規表現演算子が評価される実行の文脈。
- [6 アクセスメソッド](6-Access-Methods.md) — `tsvector` を対象とする GiST / GIN インデックス。
- [10 データ型と組み込み関数](10-Data-Types.md) — `tsvector` / `tsquery` を含む組み込み型と関数の全体像。

Sources:

- src/backend/regex/regcomp.c
- src/backend/regex/regexec.c
- src/backend/regex/regc_nfa.c
- src/backend/regex/rege_dfa.c
- src/backend/tsearch/dict.c
- src/backend/tsearch/to_tsany.c
- src/backend/tsearch/ts_parse.c
- src/backend/tsearch/ts_utils.c
- src/backend/tsearch/wparser.c
- src/backend/utils/adt/regexp.c
- src/backend/utils/adt/tsquery.c
- src/backend/utils/adt/tsvector.c
- src/include/tsearch/ts_type.h
- src/include/tsearch/ts_utils.h
- src/include/regex/regguts.h

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
