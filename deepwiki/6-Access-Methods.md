# アクセスメソッド

<details>
<summary>関連ソースファイル</summary>

- [`src/backend/access/heap/heapam.c`](src/backend/access/heap/heapam.c)
- [`src/backend/access/heap/heapam_handler.c`](src/backend/access/heap/heapam_handler.c)
- [`src/backend/access/index/indexam.c`](src/backend/access/index/indexam.c)
- [`src/backend/access/table/tableam.c`](src/backend/access/table/tableam.c)
- [`src/backend/access/table/tableamapi.c`](src/backend/access/table/tableamapi.c)
- [`src/include/access/amapi.h`](src/include/access/amapi.h)
- [`src/include/access/tableam.h`](src/include/access/tableam.h)

</details>

アクセスメソッド（AM）は、テーブルとインデックスの物理的な格納・検索方法を、エグゼキュータやプランナなどの上位層から切り離すための抽象化層であり、`src/backend/access/` 配下に実装されています。テーブル側は `TableAmRoutine` という関数ポインタテーブルで抽象化され、組み込みの実装はヒープ（`src/backend/access/heap/heapam_handler.c:heapam_methods`）だけです。インデックス側は `IndexAmRoutine` で抽象化され、B-tree、GiST、SP-GiST、GIN、ハッシュ、BRIN の6種類の実装がぶら下がります。

制御の入口は2つあります。テーブルについては `src/include/access/tableam.h` の `table_*` ラッパー関数群（多くはインライン関数）が `Relation->rd_tableam` 経由でコールバックを呼びます。インデックスについては `src/backend/access/index/indexam.c` の `index_*` 関数群が `Relation->rd_indam` 経由で各AMのコールバックを呼びます。データは下位のストレージ層（バッファマネージャ／ページ）との間でやり取りされ、可視性判定やロックはトランザクション層と連携します。

## コンポーネント

- [6.1 テーブルアクセスメソッドとヒープ](6-Access-Methods/6.1-Table-AM-Heap.md) — `TableAmRoutine` のラッパー層と、唯一の組み込みテーブルAMであるヒープ（挿入・更新・削除・スキャン、HOT、TOAST連携）の実装。
- [6.2 インデックスAM基盤とタプル共通処理](6-Access-Methods/6.2-Index-AM-Common.md) — `index_*` ディスパッチ、汎用スキャン（genam）、インデックスタプルやスキャンキーの共通処理。
- [6.3 B-tree インデックス](6-Access-Methods/6.3-Btree.md) — 順序付き検索・一意制約・範囲検索を担うデフォルトのインデックスAM（`src/backend/access/nbtree/`）。
- [6.4 GiST と SP-GiST](6-Access-Methods/6.4-GiST-SPGiST.md) — バランス木の汎用枠組み GiST と、分割木向けの SP-GiST。拡張データ型のインデックス基盤。
- [6.5 GIN インデックス](6-Access-Methods/6.5-GIN.md) — 配列・全文検索・jsonb など「1行に複数のキー」を持つ値のための転置インデックス。
- [6.6 ハッシュインデックスとBRIN](6-Access-Methods/6.6-Hash-BRIN.md) — 等値検索専用のハッシュと、物理配置と値の相関を利用するブロック範囲インデックス BRIN。
- [6.7 シーケンスとテーブルサンプル](6-Access-Methods/6.7-Sequence-Tablesample.md) — シーケンスオブジェクトの実装と、`TABLESAMPLE` のためのサンプリング用コールバック。

## サブシステム図

```mermaid
flowchart TD
    EX["エグゼキュータ / プランナ"] -->|"table_* ラッパー"| TAM["src/backend/access/table/tableam.c と tableam.h"]
    EX -->|"index_* 関数"| IAM["src/backend/access/index/indexam.c"]
    TAM -->|"rd_tableam 経由でコールバック"| TH["src/backend/access/heap/heapam_handler.c の heapam_methods"]
    TH --> HEAP["src/backend/access/heap/heapam.c"]
    IAM -->|"rd_indam 経由でコールバック"| BT["src/backend/access/nbtree/"]
    IAM --> GIST["src/backend/access/gist/ と spgist/"]
    IAM --> GIN["src/backend/access/gin/"]
    IAM --> HB["src/backend/access/hash/ と brin/"]
    HEAP --> BUF["ストレージ層（バッファ / ページ）"]
    BT --> BUF
    GIST --> BUF
    GIN --> BUF
    HB --> BUF
    AMAPI["src/backend/access/table/tableamapi.c の GetTableAmRoutine"] -.->|"ハンドラ解決"| TH
    IAM -.->|"GetIndexAmRoutine"| BT
```

## データフロー

主要な経路を順にたどります。

1. **テーブルスキャン**: エグゼキュータが `src/include/access/tableam.h:table_beginscan` を呼ぶと、`Relation->rd_tableam->scan_begin` がディスパッチされ、ヒープでは `src/backend/access/heap/heapam.c:heap_beginscan` が `TableScanDesc` を返します。以後の行取得は `tableam.h:table_scan_getnextslot` → `scan_getnextslot` コールバックの繰り返しです。
2. **タプル挿入**: `tableam.h:table_tuple_insert` → `tuple_insert` コールバック → `src/backend/access/heap/heapam.c:heap_insert` がヒープにタプルを書き込み、続いて各インデックスに対して `src/backend/access/index/indexam.c:index_insert` が呼ばれ、`rd_indam->aminsert` がインデックスタプルを追加します。
3. **インデックススキャン**: `src/backend/access/index/indexam.c:index_beginscan` が `IndexScanDesc` を作り、AM の `ambeginscan` を呼びます。条件は `amrescan` 経由でスキャンキーとして渡され、`amgettuple`（1件ずつ）または `amgetbitmap`（ビットマップ）で結果が返ります。終了は `indexam.c:index_endscan` です。
4. **一括削除（VACUUM連携）**: `src/backend/access/index/indexam.c:index_bulk_delete` が AM の `ambulkdelete` を呼び、不要なインデックスタプルをまとめて取り除きます。事後処理は `indexam.c:index_vacuum_cleanup` → `amvacuumcleanup` です。
5. **AMハンドラの解決**: リレーションを開く際、`pg_am` カタログの `amhandler` から `src/backend/access/table/tableamapi.c:GetTableAmRoutine`（テーブル）や `src/include/access/amapi.h:GetIndexAmRoutine`（インデックス）がルーチン表を取得し、`Relation` の `rd_tableam` / `rd_indam` にキャッシュします。

```mermaid
sequenceDiagram
    participant EX as "エグゼキュータ"
    participant TAM as "tableam.h の table_tuple_insert"
    participant HEAP as "heapam.c の heap_insert"
    participant IAM as "indexam.c の index_insert"
    participant BT as "nbtree の aminsert"
    EX->>TAM: "タプルを挿入"
    TAM->>HEAP: "tuple_insert コールバック"
    HEAP-->>TAM: "挿入したタプルの TID"
    TAM->>IAM: "各インデックスへ index_insert"
    IAM->>BT: "aminsert コールバック"
    BT-->>IAM: "挿入完了"
    IAM-->>EX: "完了"
```

## 共有データ型

### `TableAmRoutine`（テーブルAMのAPI表）

`src/include/access/tableam.h:TableAmRoutine`（322行目〜881行目）。コメントを除いても150行を超える大きな構造体のため、ここでは冒頭（スロットとテーブルスキャンのコールバック群）を一字一句そのまま引用し、残りのコールバック群は後述の一覧で示します。

```c
typedef struct TableAmRoutine
{
	/* this must be set to T_TableAmRoutine */
	NodeTag		type;


	/* ------------------------------------------------------------------------
	 * Slot related callbacks.
	 * ------------------------------------------------------------------------
	 */

	/*
	 * Return slot implementation suitable for storing a tuple of this AM.
	 */
	const TupleTableSlotOps *(*slot_callbacks) (Relation rel);


	/* ------------------------------------------------------------------------
	 * Table scan callbacks.
	 * ------------------------------------------------------------------------
	 */

	/*
	 * Start a scan of `rel`.  The callback has to return a TableScanDesc,
	 * which will typically be embedded in a larger, AM specific, struct.
	 *
	 * If nkeys != 0, the results need to be filtered by those scan keys.
	 *
	 * pscan, if not NULL, will have already been initialized with
	 * parallelscan_initialize(), and has to be for the same relation. Will
	 * only be set coming from table_beginscan_parallel().
	 *
	 * `flags` is a bitmask indicating the type of scan (ScanOptions's
	 * SO_TYPE_*, currently only one may be specified), options controlling
	 * the scan's behaviour (ScanOptions's SO_ALLOW_*, several may be
	 * specified, an AM may ignore unsupported ones), whether the snapshot
	 * needs to be deallocated at scan_end (ScanOptions's SO_TEMP_SNAPSHOT),
	 * and any number of the other ScanOptions values.
	 */
	TableScanDesc (*scan_begin) (Relation rel,
								 Snapshot snapshot,
								 int nkeys, ScanKeyData *key,
								 ParallelTableScanDesc pscan,
								 uint32 flags);

	/*
	 * Release resources and deallocate scan. If TableScanDesc.temp_snap,
	 * TableScanDesc.rs_snapshot needs to be unregistered.
	 */
	void		(*scan_end) (TableScanDesc scan);

	/*
	 * Restart relation scan.  If set_params is set to true, allow_{strat,
	 * sync, pagemode} (see scan_begin) changes should be taken into account.
	 */
	void		(*scan_rescan) (TableScanDesc scan, ScanKeyData *key,
								bool set_params, bool allow_strat,
								bool allow_sync, bool allow_pagemode);

	/*
	 * Return next tuple from `scan`, store in slot.
	 */
	bool		(*scan_getnextslot) (TableScanDesc scan,
									 ScanDirection direction,
									 TupleTableSlot *slot);
```

引用範囲の後に続くコールバック群は、TID範囲スキャン（`scan_set_tidrange`、`scan_getnextslot_tidrange`）、並列スキャン、タプルの挿入・更新・削除・ロック、インデックス構築用スキャン、VACUUM、ANALYZE、プランナ向け・エグゼキュータ向けの補助関数などです。重要な不変条件は次のとおりです。

- 先頭の `type` は必ず `T_TableAmRoutine` でなければならず、`src/backend/access/table/tableamapi.c:GetTableAmRoutine` が必須コールバックの充足を検証します。
- この構造体はサーバ生存期間にわたって有効な割り当て（通常は静的 `const`）でなければならず、ヒープの実体は `src/backend/access/heap/heapam_handler.c:heapam_methods` です。
- コールバックを直接呼ばず、`table_*` ラッパー経由で呼ぶのが原則です（`tableam.h` の構造体直前のコメント）。

### `IndexAmRoutine`（インデックスAMのAPI表）

`src/include/access/amapi.h:IndexAmRoutine`（233行目〜326行目）。全体を一字一句そのまま引用します。

```c
typedef struct IndexAmRoutine
{
	NodeTag		type;

	/*
	 * Total number of strategies (operators) by which we can traverse/search
	 * this AM.  Zero if AM does not have a fixed set of strategy assignments.
	 */
	uint16		amstrategies;
	/* total number of support functions that this AM uses */
	uint16		amsupport;
	/* opclass options support function number or 0 */
	uint16		amoptsprocnum;
	/* does AM support ORDER BY indexed column's value? */
	bool		amcanorder;
	/* does AM support ORDER BY result of an operator on indexed column? */
	bool		amcanorderbyop;
	/* does AM support hashing using API consistent with the hash AM? */
	bool		amcanhash;
	/* do operators within an opfamily have consistent equality semantics? */
	bool		amconsistentequality;
	/* do operators within an opfamily have consistent ordering semantics? */
	bool		amconsistentordering;
	/* does AM support backward scanning? */
	bool		amcanbackward;
	/* does AM support UNIQUE indexes? */
	bool		amcanunique;
	/* does AM support multi-column indexes? */
	bool		amcanmulticol;
	/* does AM require scans to have a constraint on the first index column? */
	bool		amoptionalkey;
	/* does AM handle ScalarArrayOpExpr quals? */
	bool		amsearcharray;
	/* does AM handle IS NULL/IS NOT NULL quals? */
	bool		amsearchnulls;
	/* can index storage data type differ from column data type? */
	bool		amstorage;
	/* can an index of this type be clustered on? */
	bool		amclusterable;
	/* does AM handle predicate locks? */
	bool		ampredlocks;
	/* does AM support parallel scan? */
	bool		amcanparallel;
	/* does AM support parallel build? */
	bool		amcanbuildparallel;
	/* does AM support columns included with clause INCLUDE? */
	bool		amcaninclude;
	/* does AM use maintenance_work_mem? */
	bool		amusemaintenanceworkmem;
	/* does AM store tuple information only at block granularity? */
	bool		amsummarizing;
	/* OR of parallel vacuum flags.  See vacuum.h for flags. */
	uint8		amparallelvacuumoptions;
	/* type of data stored in index, or InvalidOid if variable */
	Oid			amkeytype;

	/*
	 * If you add new properties to either the above or the below lists, then
	 * they should also (usually) be exposed via the property API (see
	 * IndexAMProperty at the top of the file, and utils/adt/amutils.c).
	 */

	/* interface functions */
	ambuild_function ambuild;
	ambuildempty_function ambuildempty;
	aminsert_function aminsert;
	aminsertcleanup_function aminsertcleanup;	/* can be NULL */
	ambulkdelete_function ambulkdelete;
	amvacuumcleanup_function amvacuumcleanup;
	amcanreturn_function amcanreturn;	/* can be NULL */
	amcostestimate_function amcostestimate;
	amgettreeheight_function amgettreeheight;	/* can be NULL */
	amoptions_function amoptions;
	amproperty_function amproperty; /* can be NULL */
	ambuildphasename_function ambuildphasename; /* can be NULL */
	amvalidate_function amvalidate;
	amadjustmembers_function amadjustmembers;	/* can be NULL */
	ambeginscan_function ambeginscan;
	amrescan_function amrescan;
	amgettuple_function amgettuple; /* can be NULL */
	amgetbitmap_function amgetbitmap;	/* can be NULL */
	amendscan_function amendscan;
	ammarkpos_function ammarkpos;	/* can be NULL */
	amrestrpos_function amrestrpos; /* can be NULL */

	/* interface functions to support parallel index scans */
	amestimateparallelscan_function amestimateparallelscan; /* can be NULL */
	aminitparallelscan_function aminitparallelscan; /* can be NULL */
	amparallelrescan_function amparallelrescan; /* can be NULL */

	/* interface functions to support planning */
	amtranslate_strategy_function amtranslatestrategy;	/* can be NULL */
	amtranslate_cmptype_function amtranslatecmptype;	/* can be NULL */
} IndexAmRoutine;
```

前半の `amcan*` フラグ群はAMの能力宣言であり、プランナはこれを見てインデックススキャンやインデックスオンリースキャンの可否を判断します。後半は関数ポインタで、`amgettuple` と `amgetbitmap` のようにどちらか一方だけを実装するAMもあり、NULL可のコールバックが明示されています。ヘッダのコメントにあるとおり、AMはこの構造体を静的に割り当てる前提で、コアコードはコピーも解放も行いません。

## 主要な設計判断

- **抽象化は関数ポインタテーブルのみで行う。** テーブル・インデックスとも、AMの差し替えは `TableAmRoutine` / `IndexAmRoutine` の実装差し替えに閉じており、上位層は `Relation->rd_tableam` / `rd_indam` を経由する以外、具体的な格納形式を知りません。
- **テーブルAMの組み込み実装はヒープだけ。** 拡張として独自テーブルAMを追加できる設計ですが、コア同梱の実体は `src/backend/access/heap/heapam_handler.c:heapam_methods` の1つだけです。
- **ラッパー層が共通の前後処理を持つ。** インデックス側の `src/backend/access/index/indexam.c` は、ディスパッチ前に `RELATION_CHECKS` マクロで再構築中（REINDEX中）のインデックスへのアクセスを禁止するなど、AM個別では担保しにくい不変条件を共通層で守ります。
- **能力はフラグで宣言し、プランナが消費する。** `IndexAmRoutine` の `amcanunique`、`amcanorderbyop`、`amsummarizing`（BRINのようにブロック粒度でしか情報を保持しないAMを示す）などが、実行計画の選択肢を直接左右します。
- **スキャンの状態は記述子に閉じる。** テーブルは `TableScanDesc`、インデックスは `IndexScanDesc` がスキャン状態を持ち、再開（`scan_rescan` / `amrescan`）や位置の保存（`ammarkpos` / `amrestrpos`）もこの記述子を介して行います。

Sources:

- src/backend/access/heap/heapam.c
- src/backend/access/heap/heapam_handler.c
- src/backend/access/index/indexam.c
- src/backend/access/table/tableam.c
- src/backend/access/table/tableamapi.c
- src/include/access/amapi.h
- src/include/access/tableam.h

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
