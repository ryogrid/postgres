# 用語集

<details>
<summary>関連ソースファイル</summary>

- [`src/backend/access/transam/xlog.c`](src/backend/access/transam/xlog.c)
- [`src/backend/catalog/pg_class.c`](src/backend/catalog/pg_class.c)
- [`src/backend/executor/execMain.c`](src/backend/executor/execMain.c)
- [`src/backend/optimizer/plan/planner.c`](src/backend/optimizer/plan/planner.c)
- [`src/backend/storage/buffer/bufmgr.c`](src/backend/storage/buffer/bufmgr.c)

</details>

このページは、PostgreSQL バックエンドの各ページで繰り返し現れる中核用語を、定義の出典となるソースファイルとともに整理した用語集です。用語は「クエリ処理」「ストレージとバッファ」「トランザクションと WAL」「カタログ」の4分野に分け、各用語について、それが指す実体・値の範囲・他用語との関係を、対象ファイル中の関数・型・定数への `path:Symbol` 形式の引用つきで説明します。個別サブシステムの詳細は [1 PostgreSQL バックエンド概要](1-Overview.md)、[3 クエリ処理](3-Query-Processing.md)、[4 ストレージ層](4-Storage.md)、[5 トランザクションとWAL](5-Transactions-WAL.md)、[8 カタログとDDL](8-Catalog-DDL.md) を参照してください。

## 責務

- バックエンド全体で共有される中核用語（プラン、タプル、バッファ、ピン、LSN、チェックポイント、relkind など）の意味を一箇所に集約する。
- 各用語の定義を、実際にその概念を実装するファイル・関数・型へ結びつける。
- 同じ言葉が文脈で異なる実体を指す場合（例:「フラッシュ」と「書き出し」の違い）の区別を明示する。
- 他ページへの入口として、各分野の代表ページへのリンクを提供する。

## 処理フロー

用語同士の関係は、1本のクエリがプランナから WAL までを通過する実行経路でつかむのが最も分かりやすいです。

```mermaid
flowchart TD
    Q["Query 解析済み問い合わせツリー"] -->|"planner()"| PS["PlannedStmt 実行計画"]
    PS -->|"ExecutorStart / ExecutorRun"| EX["実行器 EState と PlanState"]
    EX -->|"ReadBuffer"| PIN["バッファをピンする"]
    PIN --> CHG["ページを変更する"]
    CHG -->|"XLogInsertRecord"| WAL["WAL レコードを WAL バッファへ挿入"]
    CHG -->|"MarkBufferDirty"| DTY["バッファがダーティになる"]
    DTY -->|"置換またはチェックポイント"| FL["XLogFlush でページ LSN まで WAL をフラッシュ"]
    FL --> WR["データページをディスクへ書き出す"]
    WAL -->|"チェックポイント"| CKPT["REDO ポイントが前進する"]
```

出典: `src/backend/optimizer/plan/planner.c:planner`、`src/backend/executor/execMain.c:ExecutorStart`、`src/backend/storage/buffer/bufmgr.c:ReadBuffer`、`src/backend/storage/buffer/bufmgr.c:MarkBufferDirty`、`src/backend/access/transam/xlog.c:XLogInsertRecord`、`src/backend/access/transam/xlog.c:XLogFlush`。

## 主要ファイル

| ファイル | 役割 |
|---|---|
| `src/backend/optimizer/plan/planner.c:planner` | プランナの外部インタフェース。`Query` を受け取り `PlannedStmt` を返す。用語面では Path、Plan、コストの定義域 |
| `src/backend/executor/execMain.c:ExecutorStart` | 実行器の外部インタフェース（Start / Run / Finish / End の4手続き）。QueryDesc、EState、EPQ の定義域 |
| `src/backend/storage/buffer/bufmgr.c:ReadBuffer` | バッファマネージャのインタフェース。ピン、ダーティ、usage_count の定義域 |
| `src/backend/access/transam/xlog.c:StartupXLOG` | WAL の起動・チェックポイント調整と WAL バッファ管理。LSN、REDO ポイント、制御ファイルの定義域 |
| `src/backend/catalog/pg_class.c:errdetail_relkind_not_supported` | `pg_class` リレーション操作の補助。relkind の値と意味の列挙箇所 |

## 公開 API / エントリポイント

用語の定義に直結する代表的なエントリポイントです。

- `src/backend/optimizer/plan/planner.c:planner` — `PlannedStmt *planner(Query *parse, const char *query_string, int cursorOptions, ParamListInfo boundParams)`。プランニングの最上位入口で、内部で `standard_planner` を呼ぶ。
- `src/backend/executor/execMain.c:ExecutorStart` / `ExecutorRun` / `ExecutorFinish` / `ExecutorEnd` — 実行器の外部インタフェース4手続き。いずれも引数に QueryDesc を取る。ExecutorStart は計画実行の開始時に必須、ExecutorEnd は終了時に必須（エラーで中断した場合を除く）。
- `src/backend/storage/buffer/bufmgr.c:ReadBuffer` — 指定ページを含むバッファを探すか作り、ピンして返す。
- `src/backend/storage/buffer/bufmgr.c:ReleaseBuffer` — ピンを外す。
- `src/backend/storage/buffer/bufmgr.c:MarkBufferDirty` — ピン中のバッファをダーティと印す。実書き出しは置換時かチェックポイント時まで遅延される。
- `src/backend/access/transam/xlog.c:XLogInsertRecord` — WAL レコードを WAL バッファへ挿入する。多くの呼び出し側は直接呼ばず、`xloginsert.c` の構築用関数を使う。
- `src/backend/access/transam/xlog.c:XLogFlush` — 指定 LSN までの WAL をディスクへ強制的に書き出す（フラッシュする）。
- `src/backend/access/transam/xlog.c:StartupXLOG` — スタートアッププロセスの主入口。WAL リカバリと通常運転への遷移を調整する。
- `src/backend/catalog/pg_class.c:errdetail_relkind_not_supported` — 未対応の relkind に対する `errdetail()` を返す。

## 主要データ構造

### XLogCtlInsert — WAL 挿入の共有状態

`src/backend/access/transam/xlog.c:XLogCtlInsert`（403〜452行）:

```c
typedef struct XLogCtlInsert
{
	slock_t		insertpos_lck;	/* protects CurrBytePos and PrevBytePos */

	/*
	 * CurrBytePos is the end of reserved WAL. The next record will be
	 * inserted at that position. PrevBytePos is the start position of the
	 * previously inserted (or rather, reserved) record - it is copied to the
	 * prev-link of the next record. These are stored as "usable byte
	 * positions" rather than XLogRecPtrs (see XLogBytePosToRecPtr()).
	 */
	uint64		CurrBytePos;
	uint64		PrevBytePos;

	/*
	 * Make sure the above heavily-contended spinlock and byte positions are
	 * on their own cache line. In particular, the RedoRecPtr and full page
	 * write variables below should be on a different cache line. They are
	 * read on every WAL insertion, but updated rarely, and we don't want
	 * those reads to steal the cache line containing Curr/PrevBytePos.
	 */
	char		pad[PG_CACHE_LINE_SIZE];

	/*
	 * fullPageWrites is the authoritative value used by all backends to
	 * determine whether to write full-page image to WAL. This shared value,
	 * instead of the process-local fullPageWrites, is required because, when
	 * full_page_writes is changed by SIGHUP, we must WAL-log it before it
	 * actually affects WAL-logging by backends.  Checkpointer sets at startup
	 * or after SIGHUP.
	 *
	 * To read these fields, you must hold an insertion lock. To modify them,
	 * you must hold ALL the locks.
	 */
	XLogRecPtr	RedoRecPtr;		/* current redo point for insertions */
	bool		fullPageWrites;

	/*
	 * runningBackups is a counter indicating the number of backups currently
	 * in progress. lastBackupStart is the latest checkpoint redo location
	 * used as a starting point for an online backup.
	 */
	int			runningBackups;
	XLogRecPtr	lastBackupStart;

	/*
	 * WAL insertion locks.
	 */
	WALInsertLockPadded *WALInsertLocks;
} XLogCtlInsert;
```

- `CurrBytePos` / `PrevBytePos`: 予約済み WAL の末尾と直前レコードの開始位置。XLogRecPtr そのものではなく「使用可能バイト位置」で保持され、`insertpos_lck` スピンロックで保護される。
- `RedoRecPtr`: 挿入側から見た現在の REDO ポイント。フルページライト要否の判定基準になる。
- `fullPageWrites`: 全バックエンド共通の権威あるフルページライト有効フラグ。読むには挿入ロックのいずれか、変更するには全挿入ロックの保持が必要、という非対称な規律が不変条件である。
- `WALInsertLocks`: 固定数の WAL 挿入ロック配列へのポインタ。

### WALInsertLock — WAL 挿入ロック

`src/backend/access/transam/xlog.c:WALInsertLock`（374〜379行）:

```c
typedef struct
{
	LWLock		lock;
	pg_atomic_uint64 insertingAt;
	XLogRecPtr	lastImportantAt;
} WALInsertLock;
```

- `insertingAt`: そのロックで進行中の挿入が到達している位置。WAL をフラッシュする側はこの値を見て、書き出そうとする領域への挿入が完了したかだけを待ち、後方への挿入は待たない。これにより、WAL バッファ追い出しのためにフラッシュが必要な挿入側同士のデッドロックを避ける。
- `lastImportantAt`: そのロックで挿入された最後の「重要な」レコードの LSN。`XLOG_MARK_UNIMPORTANT` 付きの挿入では更新されない。チェックポイント等の処理を「前回以降に重要な WAL 活動があったか」で省略判断するために使われる。

### XLogwrtRqst / XLogwrtResult — 書き出し要求と結果

`src/backend/access/transam/xlog.c:XLogwrtRqst`、`src/backend/access/transam/xlog.c:XLogwrtResult`（326〜336行）:

```c
typedef struct XLogwrtRqst
{
	XLogRecPtr	Write;			/* last byte + 1 to write out */
	XLogRecPtr	Flush;			/* last byte + 1 to flush */
} XLogwrtRqst;

typedef struct XLogwrtResult
{
	XLogRecPtr	Write;			/* last byte + 1 written out */
	XLogRecPtr	Flush;			/* last byte + 1 flushed */
} XLogwrtResult;
```

「書き出し（write）」は OS へ渡した位置、「フラッシュ（flush）」は fsync まで完了した位置を指し、両者は別々に進む。共有側の現在値は `logWriteResult` / `logFlushResult` として原子的に保持され、各バックエンドは私的コピー `LogwrtResult` を都合のよい時点で更新する。

### PrivateRefCountData — バックエンド私的ピン数

`src/backend/storage/buffer/bufmgr.c:PrivateRefCountData`（102〜114行）:

```c
typedef struct PrivateRefCountData
{
	/*
	 * How many times has the buffer been pinned by this backend.
	 */
	int32		refcount;

	/*
	 * Is the buffer locked by this backend? BUFFER_LOCK_UNLOCK indicates that
	 * the buffer is not locked.
	 */
	BufferLockMode lockmode;
} PrivateRefCountData;
```

ピンは共有側の参照数とは別に、各バックエンドが私的テーブル（`PrivateRefCountEntry` の配列／ハッシュ）でも数える。`refcount` は当該バックエンドがそのバッファをピンした回数、`lockmode` は保持中のバッファロックの種別で、`BUFFER_LOCK_UNLOCK` は未ロックを表す。

## 内部構造

### 用語:クエリ処理

| 用語 | 意味 |
|---|---|
| Query | 構文解析・解析済みの問い合わせツリー。プランナへの入力（`src/backend/optimizer/plan/planner.c:planner` の引数） |
| Path | 結合順序や走査方法など実行方式の候補。コストが付けられ、関係（リレーション）ごとに最安のものが残される。`set_cheapest` が最安 Path を確定させる（`src/backend/optimizer/plan/planner.c:set_cheapest`） |
| Plan | Path から変換された、実行器がそのまま実行できる計画ノードツリー |
| PlannedStmt | Plan に文種別や関係範囲表などを束ねた、プランナの最終成果物 |
| コスト | Path / Plan の推定実行費用。`startup_cost`（最初の行を返すまでの費用）と `total_cost`（全行の総費用）の2値で表される（`src/backend/optimizer/plan/planner.c:standard_planner`） |
| PlannerInfo | 1つの Query のプランニング中の状態（慣例的に `root` と呼ばれる）。`subquery_planner` が Query ごとに作る |
| PlannerGlobal | 文全体にまたがるプランニング状態。サブプランの一覧などを保持し、`subquery_planner` に渡される |
| QueryDesc | 実行の記述子。PlannedStmt、パラメータ、結果のタプル記述子、実行状態へのポインタを束ね、実行器の4手続きすべての引数になる（`src/backend/executor/execMain.c:ExecutorStart`） |
| EState | 実行器の実行状態。結果リレーション情報やスナップショットを保持する |
| PlanState | Plan ノードごとの実行状態ツリー。EState からぶら下がる |
| タプル / TupleTableSlot | 実行器内部での行の表現。ノード間では TupleTableSlot の形で受け渡される |
| DestReceiver | 結果タプルの送り先（クライアント送信、テーブルへの挿入など）を抽象化したインタフェース |
| EPQ（EvalPlanQual） | READ COMMITTED で、更新対象行が他トランザクションに更新された場合に、最新版の行で資格条件を再評価する仕組み。再チェック用の部分計画を実行する（`src/backend/executor/execMain.c:EvalPlanQual`） |
| スナップショット | ある時点のデータベースの見え方を定める可視性基準。実行器は EState 経由でスナップショットを使う |

### 用語:ストレージとバッファ

| 用語 | 意味 |
|---|---|
| ページ / ブロック | 関係ファイルの固定長（通常 8KB）の入出力単位。バッファはページを1つ保持する |
| 共有バッファ | 共有メモリ上のページキャッシュ。`ReadBuffer` がここを探し、無ければ読み込む（`src/backend/storage/buffer/bufmgr.c:ReadBuffer`） |
| ローカルバッファ | 一時リレーション専用の、バックエンド私的バッファ。共有バッファとは管理構造が異なる |
| ピン（pin） | 使用中バッファが置換・破棄されないよう保持すること。ピン数は私的側（`PrivateRefCountData:refcount`）と共有側の双方で数えられ、`ReleaseBuffer` で解放する。ピン中バッファは置換対象にならない |
| ダーティ（dirty） | メモリ上のページ内容がディスクと異なる状態。`MarkBufferDirty` で印され、実書き出しはバッファ置換時かチェックポイント時まで遅延される |
| usage_count | バッファの最近の利用度を表すカウンタ。初回ピン時に増え、上限 `BM_MAX_USAGE_COUNT` がある。置換（クロックスイープ）時にこの値が大きいバッファは追い出しを免れやすい |
| アクセス戦略 | 順次走査や一括コピーなど、通常の置換方針を乱さないための読み書き方針。デフォルト戦略では初回ピン時に usage_count を上げるが、戦略指定時は上げないことがある |
| smgr | ストレージマネージャ層。バッファマネージャの下で実際のファイル入出力を担う（`storage/smgr.h`） |
| テーブルスペース | 関係ファイルの配置先。チェックポイント時にはテーブルスペースごとに書き出し進捗を追う（`src/backend/storage/buffer/bufmgr.c:CkptTsStatus`） |

### 用語:トランザクションと WAL

| 用語 | 意味 |
|---|---|
| WAL（Write-Ahead Log、先行書き込みログ） | データページを変更する前に、その変更を先に記録するログ。機能は `xlog.c`（起動・チェックポイント・WAL バッファ管理）、`xloginsert.c`（レコード構築）、`xlogreader.c`（読み取り）、`xlogrecovery.c`（リカバリとスタンバイ）、`xlogutils.c`（redo 用補助）に分割される（`src/backend/access/transam/xlog.c` 冒頭コメント） |
| LSN（Log Sequence Number） | WAL 上のバイト位置を表す `XLogRecPtr` 型の値。レコードやページの変更時点の同定に使う。「〜までフラッシュ済み」のような境界はすべて LSN で表される |
| WAL レコード | 1つの変更を表す WAL の単位。`XLogInsertRecord` で WAL バッファへ挿入され、前のレコードへの prev リンクで鎖状につながる |
| WAL バッファ | 共有メモリ上の WAL 蓄積領域。ページ単位で管理され、ページの差し替えには `WALBufMappingLock` が必要（`src/backend/access/transam/xlog.c:XLogCtlData` 周辺コメント） |
| WAL セグメント | WAL を格納する固定長ファイル。番号は `XLogSegNo` 型で表され、不要になったセグメントは削除または再利用される（`lastRemovedSegNo`） |
| フラッシュ / 書き出し | 書き出しは WAL バッファを OS へ渡すこと、フラッシュは fsync まで終えること。両者の到達位置は `XLogwrtResult` の `Write` / `Flush` で別々に追跡される |
| REDO ポイント（RedoRecPtr） | リカバリを開始すべき LSN。チェックポイント作成時にその時点の挿入状態から決まり、挿入側のフルページライト判定にも使われる |
| チェックポイント | ダーティページを書き出してディスク上の状態を前進させ、REDO ポイントを進める処理。実行統計は `CheckpointStats` に集められ、チェックポインタか単独バックエンドだけが行う。WAL 量が上限を超えると `RequestCheckpoint(CHECKPOINT_CAUSE_XLOG)` で要求される |
| リカバリ（REDO） | 起動時に REDO ポイント以降の WAL レコードを再生し、コミット済み変更を再適用すること。`StartupXLOG` が調整する |
| フルページイメージ（FPI）/ full_page_writes | チェックポイント後、そのページへの最初の変更で、差分ではなくページ全体のイメージを WAL に記録する設定と仕組み。書き込み途中で電源断が起きたページ（部分書き込みページ）を修復するために必要。状態変化は `XLOG_FPW_CHANGE` レコードとして記録される |
| 制御ファイル（pg_control） | システム識別子や minRecoveryPoint など、起動に必要な全体状態を保持するファイル。読み書きには `ControlFileLock` が必要で、内容は `ControlFileData` 構造体に保持される |
| minRecoveryPoint | 一貫した状態へリカバリするために最低限再生が必要な LSN。スタンバイ側で制御ファイルに記録され、後退させることはない |
| WAL 挿入ロック | WAL への同時挿入を許す固定数の軽量ロック群（`WALInsertLock`）。挿入側はいずれか1つを持てばよく、全挿入を止めたい場合だけ全てを取得する |
| 非同期コミット | コミット時に WAL フラッシュを待たない設定。最新の非同期コミット／アボートの LSN は `asyncXactLSN` で追跡される |
| フェイク LSN | 非ログリレーション用に払い出される、実 WAL 位置と対応しない LSN カウンタ（`unloggedLSN`） |

### 用語:カタログ

| 用語 | 意味 |
|---|---|
| pg_class | テーブル、インデックス、シーケンスなどリレーションごとに1行を持つシステムカタログ。`src/backend/catalog/pg_class.c` はその操作補助ルーチンを置く |
| リレーション | テーブルやインデックスなど、pg_class に行を持つ対象の総称 |
| relkind | リレーションの種別を表す1文字のコード。値と意味は下表のとおりで、`errdetail_relkind_not_supported` が操作未対応時の文言を種別ごとに切り替える |
| TOAST | 大きな列値を本体行の外へ退避する仕組み。退避先は TOAST テーブルとして relkind を持つ |

relkind の値（`src/backend/catalog/pg_class.c:errdetail_relkind_not_supported` の分岐より）:

| 定数 | 対象 |
|---|---|
| `RELKIND_RELATION` | テーブル |
| `RELKIND_INDEX` | インデックス |
| `RELKIND_SEQUENCE` | シーケンス |
| `RELKIND_TOASTVALUE` | TOAST テーブル |
| `RELKIND_VIEW` | ビュー |
| `RELKIND_MATVIEW` | マテリアライズドビュー |
| `RELKIND_COMPOSITE_TYPE` | 複合型 |
| `RELKIND_FOREIGN_TABLE` | 外部テーブル |
| `RELKIND_PARTITIONED_TABLE` | パーティション表 |
| `RELKIND_PARTITIONED_INDEX` | パーティションインデックス |

## エッジケースと不変条件

- **WAL の先行原則**: データページをディスクへ書き出す前に、そのページの変更を表す WAL がページ LSN までフラッシュ済みでなければならない。バッファ書き出し経路は書き出し前に `XLogFlush` を呼んでこれを保証する（`src/backend/storage/buffer/bufmgr.c:FlushBuffer` 内、`src/backend/storage/buffer/bufmgr.c:XLogFlush` 呼び出し箇所）。
- **ピンの対称性**: `ReadBuffer` でピンしたバッファは必ず `ReleaseBuffer` で解放する。ピンが残るとそのバッファは置換できず、漏れが蓄積するとバッファ枯渇に至る。
- **部分書き込みページ**: ページ書き出し途中の電源断では、ページが新旧混在の状態になりうる。これを修復できるのは、そのページのフルページイメージが WAL に残っている場合だけであり、`full_page_writes` が無効だと修復できない。ヒントビット更新のような軽微な変更でも、部分書き込み対策として `XLOG_FPI_FOR_HINT` レコードを書くことがある（`src/backend/storage/buffer/bufmgr.c` 内コメント）。
- **挿入ロックの読み書き非対称**: `XLogCtlInsert:fullPageWrites` などは、読むだけなら挿入ロックのいずれか1つ、変更するには全ロックの保持が必要。この規律を破ると、SIGHUP による `full_page_writes` 変更の WAL 記録と各バックエンドの挙動変更の順序が崩れる。
- **未知の relkind**: `errdetail_relkind_not_supported` は、既知の relkind のいずれにも一致しない値に対して `elog(ERROR, "unrecognized relkind")` で処理を中断する。黙って既定の扱いに落とすことはない。
- **ExecutorEnd の必須性**: 実行器は ExecutorStart で始めた計画について、エラー中断の場合を除き ExecutorEnd を必ず呼ばなければならない。ExecutorFinish は最後の ExecutorRun の後、ExecutorEnd の前に呼ぶ（EXPLAIN の場合のみ両者を省略できる）。

Sources:

- src/backend/access/transam/xlog.c
- src/backend/catalog/pg_class.c
- src/backend/executor/execMain.c
- src/backend/optimizer/plan/planner.c
- src/backend/storage/buffer/bufmgr.c

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
