# ストレージ層

<details>
<summary>関連ソースファイル</summary>

- [`src/backend/storage/buffer/bufmgr.c`](src/backend/storage/buffer/bufmgr.c)
- [`src/backend/storage/file/fd.c`](src/backend/storage/file/fd.c)
- [`src/backend/storage/smgr/smgr.c`](src/backend/storage/smgr/smgr.c)
- [`src/include/storage/buf_internals.h`](src/include/storage/buf_internals.h)
- [`src/include/storage/smgr.h`](src/include/storage/smgr.h)
- [`src/include/storage/fd.h`](src/include/storage/fd.h)

</details>

ストレージ層は、ディスク上のリレーションファイルと、クエリ処理が操作するメモリ上のページとの橋渡しをするサブシステムです。上位のアクセスメソッドやヒープ層は、ページ単位の読み書きをバッファマネージャに依頼し、実ファイルのパス名、セグメント分割、OS のファイルディスクリプタ管理といった物理的な事情はこの層より下に隠蔽されます。制御は上位層からのページ読み取り要求として入り、データは共有メモリ上のバッファプールを経て、最終的に `src/backend/storage/smgr/md.c` が開く実ファイルへ出ていきます。

この層は下位方向にもう 1 つの顔を持ちます。チェックポインタやバックグラウンドライタはダーティバッファの書き出しをこの層に依頼し、WAL（[5 トランザクションとWAL](5-Transactions-WAL.md)）との連携として、ページを書き出す前にそのページの LSN までの WAL を先にフラッシュする規律（WAL 先行書き込み）をバッファマネージャ自身が担います。

## コンポーネント

- **バッファマネージャ** — 共有メモリ上のバッファプールを管理し、ページの読み込み、ピン留め、ダーティ化、書き戻しを行う中心コンポーネント。詳細は [4.1 バッファマネージャ](4-Storage/4.1-Buffer-Manager.md)
- **ストレージ管理とファイルI/O** — `smgr` 層がリレーション単位の読み書きインターフェースを提供し、その下で仮想ファイルディスクリプタ（VFD）が OS の fd 上限を回避する。詳細は [4.2 ストレージ管理とファイルI/O](4-Storage/4.2-Storage-Manager-Files.md)
- **非同期I/Oとリードストリーム** — 読み込み開始と完了待ちを分離し、複数ブロックの先読みや非同期 I/O を可能にする仕組み。詳細は [4.3 非同期I/Oとリードストリーム](4-Storage/4.3-Async-IO.md)
- **空き領域管理とラージオブジェクト** — 空き領域マップ（FSM）による挿入先ページの管理と、ラージオブジェクトの分割格納。詳細は [4.4 空き領域管理とラージオブジェクト](4-Storage/4.4-Free-Space-Large-Objects.md)

## サブシステム図

```mermaid
flowchart TD
    AM["アクセスメソッド / ヒープ層"] -->|"ReadBuffer など"| BM["buffer/bufmgr.c バッファマネージャ"]
    CP["チェックポインタ / bgwriter"] -->|"BufferSync / BgBufferSync"| BM
    BM -->|"置換犠牲の選択"| FL["buffer/freelist.c"]
    BM -->|"タグ引き当て"| BT["buffer/buf_table.c"]
    BM -->|"smgrreadv / smgrwritev"| SM["smgr/smgr.c ストレージ管理スイッチ"]
    SM -->|"smgrsw テーブル経由"| MD["smgr/md.c マグネティックディスク実装"]
    MD -->|"PathNameOpenFile / File"| FD["file/fd.c 仮想ファイルディスクリプタ"]
    FD -->|"open / read / write"| OS["OS の実ファイル"]
    BM -->|"XLogFlush で WAL 先行"| WAL["WAL xlog"]
    AIO["aio 非同期I/O基盤"] -->|"smgrstartreadv"| SM
```

## データフロー

ページ読み取りの主要経路は次のとおりです。

1. 上位層が `src/backend/storage/buffer/bufmgr.c:ReadBufferExtended` を呼び、リレーション、フォーク番号、ブロック番号を指定します（`src/backend/storage/buffer/bufmgr.c:ReadBuffer` はメインフォーク専用の短縮形です）。
2. 共通処理 `src/backend/storage/buffer/bufmgr.c:ReadBuffer_common` が `src/backend/storage/buffer/bufmgr.c:StartReadBuffer` を呼びます。バッファプール内に該当ページがあればそのままピン留めして返し、なければ置換犠牲を選んで読み込みを開始します。
3. ディスク読み込みが必要な場合、開始と完了待ちが分離されており、`src/backend/storage/buffer/bufmgr.c:WaitReadBuffers` が完了を待ちます。この分離が複数ブロックのまとめ読みや非同期 I/O への接続点になります。
4. 実際の読み込みは `src/backend/storage/smgr/smgr.c:smgrreadv`（非同期版は `src/backend/storage/smgr/smgr.c:smgrstartreadv`）が受け、関数ポインタテーブル経由で `md.c` の実装へディスパッチされます。
5. `md.c` はリレーションファイルを 1 GB セグメント単位で扱い、`src/backend/storage/file/fd.c:PathNameOpenFile` で得た仮想ファイルディスクリプタ経由で OS のファイルを読みます。

書き戻しの経路は次のとおりです。

1. ページを変更したバックエンドは `src/backend/storage/buffer/bufmgr.c:MarkBufferDirty` でバッファをダーティと印付けするだけで、その場では書きません。
2. チェックポイント時や bgwriter の巡回時に `src/backend/storage/buffer/bufmgr.c:BufferSync` / `src/backend/storage/buffer/bufmgr.c:BgBufferSync` がダーティバッファを列挙し、`src/backend/storage/buffer/bufmgr.c:FlushBuffer` を呼びます。
3. `FlushBuffer` はまずページの LSN まで `XLogFlush` で WAL をフラッシュし（WAL 先行書き込み）、その後 `src/backend/storage/smgr/smgr.c:smgrwritev` の系譜にある書き込み経路でページを `md.c` へ渡します。

```mermaid
sequenceDiagram
    participant AM as "アクセスメソッド"
    participant BM as "bufmgr.c"
    participant SM as "smgr.c"
    participant MD as "md.c"
    participant FD as "fd.c"
    AM ->> BM: "ReadBufferExtended でページ要求"
    BM ->> BM: "プール内を BufferTag で検索"
    alt "プールに無い場合"
        BM ->> SM: "smgrreadv で読み込み"
        SM ->> MD: "smgrsw 経由で mdreadv"
        MD ->> FD: "File 経由で実ファイル読み取り"
        FD -->> BM: "ページデータ"
    end
    BM -->> AM: "ピン留めした Buffer を返す"
```

## 共有データ型

このサブシステムの語彙は、ページを一意に指す `BufferTag`、プール内の各枠を記述する `BufferDesc`、物理リレーションを表す `SMgrRelationData` の 3 つです。

`BufferTag` はバッファプールのハッシュキーであり、pg_class を引かなくても書き戻し先が決まるよう、物理識別子だけで構成されます。定義は `src/include/storage/buf_internals.h:BufferTag` です。

```c
typedef struct buftag
{
	Oid			spcOid;			/* tablespace oid */
	Oid			dbOid;			/* database oid */
	RelFileNumber relNumber;	/* relation file number */
	ForkNumber	forkNum;		/* fork number */
	BlockNumber blockNum;		/* blknum relative to begin of reln */
} BufferTag;
```

- `spcOid` / `dbOid`: テーブルスペースとデータベースの OID で、ファイルパスを組み立てるための情報です。
- `relNumber`: リレーションのファイル番号です。カタログの OID ではなく物理ファイル名に対応します。
- `forkNum` / `blockNum`: フォーク（メインフォーク、FSM、VM、init）の種別と、そのフォーク内でのブロック番号です。

`BufferDesc` はバッファプールの各枠のヘッダで、ページ実体（別配列）とは分離して共有メモリに置かれます。定義は `src/include/storage/buf_internals.h:BufferDesc` です。

```c
typedef struct BufferDesc
{
	/*
	 * ID of page contained in buffer. The buffer header spinlock needs to be
	 * held to modify this field.
	 */
	BufferTag	tag;

	/*
	 * Buffer's index number (from 0). The field never changes after
	 * initialization, so does not need locking.
	 */
	int			buf_id;

	/*
	 * State of the buffer, containing flags, refcount and usagecount. See
	 * BUF_* and BM_* defines at the top of this file.
	 */
	pg_atomic_uint64 state;

	/*
	 * Backend of pin-count waiter. The buffer header spinlock needs to be
	 * held to modify this field.
	 */
	int			wait_backend_pgprocno;

	PgAioWaitRef io_wref;		/* set iff AIO is in progress */

	/*
	 * List of PGPROCs waiting for the buffer content lock. Protected by the
	 * buffer header spinlock.
	 */
	proclist_head lock_waiters;
} BufferDesc;
```

- `tag`: その枠が現在保持しているページの識別子です。変更にはバッファヘッダのスピンロックが必要です。
- `state`: フラグ、参照カウント（ピン数）、使用カウントを 1 つのアトミックな 64 ビット値に詰めたもので、置換アルゴリズム（クロックスイープ）はこの使用カウントを見て犠牲を選びます。
- `io_wref`: 非同期 I/O が進行中のときだけ設定され、完了待ちに使われます。
- 不変条件として、ピン数が 0 でないバッファは置換対象にならず、内容を変更できるのはピン留めしたバックエンドだけです。

`SMgrRelationData` は開いている物理リレーションを表し、バッファ層とファイル層の間で受け渡されます。定義は `src/include/storage/smgr.h:SMgrRelationData` です。

```c
typedef struct SMgrRelationData
{
	/* rlocator is the hashtable lookup key, so it must be first! */
	RelFileLocatorBackend smgr_rlocator;	/* relation physical identifier */

	/*
	 * The following fields are reset to InvalidBlockNumber upon a cache flush
	 * event, and hold the last known size for each fork.  This information is
	 * currently only reliable during recovery, since there is no cache
	 * invalidation for fork extension.
	 */
	BlockNumber smgr_targblock; /* current insertion target block */
	BlockNumber smgr_cached_nblocks[MAX_FORKNUM + 1];	/* last known size */

	/* additional public fields may someday exist here */

	/*
	 * Fields below here are intended to be private to smgr.c and its
	 * submodules.  Do not touch them from elsewhere.
	 */
	int			smgr_which;		/* storage manager selector */

	/*
	 * for md.c; per-fork arrays of the number of open segments
	 * (md_num_open_segs) and the segments themselves (md_seg_fds).
	 */
	int			md_num_open_segs[MAX_FORKNUM + 1];
	struct _MdfdVec *md_seg_fds[MAX_FORKNUM + 1];

	/*
	 * Pinning support.  If unpinned (ie. pincount == 0), 'node' is a list
	 * link in list of all unpinned SMgrRelations.
	 */
	int			pincount;
	dlist_node	node;
} SMgrRelationData;
```

- `smgr_rlocator`: ハッシュテーブルの検索キーであり、構造体の先頭に置かなければならないという不変条件があります。同じロケータで `src/backend/storage/smgr/smgr.c:smgropen` を 2 回呼ぶと同じオブジェクトへの参照が返ります。
- `smgr_cached_nblocks`: フォークごとの最終既知サイズのキャッシュです。コメントにあるとおり、フォーク拡張に対する無効化がないため、信頼できるのはリカバリ中だけです。
- `md_seg_fds`: `md.c` 私有のフィールドで、フォークごとに開いているセグメントファイルの `File` を保持します。
- `pincount`: 0 のエントリはトランザクション終了時に破棄され得ます。リレーションキャッシュが保持する参照はピン留めされ、破棄を防ぎます。

なお `File` は `src/include/storage/fd.h:File` で `int` の typedef であり、OS の実 fd ではなく VFD キャッシュへの添字です。実 fd は LRU で開閉されるため、`File` の値と実 fd の対応は時間とともに変わります。

## 主要な設計判断

- **すべてのファイルアクセスは smgr 経由に統一されています。** `src/backend/storage/smgr/smgr.c` の冒頭コメントが述べるとおり、リレーションに対するファイルシステム操作はすべてこの層のルーチンを経由します。実装は関数ポインタテーブル `src/backend/storage/smgr/smgr.c:smgrsw` で差し替え可能ですが、現在登録されているのは `md.c`（magnetic disk）の 1 実装だけです。
- **バッファのダーティ書き込みは遅延され、WAL が先行します。** `MarkBufferDirty` は印付けのみで、実際の書き出しは置換時かチェックポイント時です。書き出し時には `FlushBuffer` がページ LSN までの WAL フラッシュを強制し、WAL より先にデータページだけが永続化される事態を防ぎます。
- **ページ実体とヘッダは分離されています。** `BufferDesc` の配列はキャッシュライン境界に揃えられ、`state` にピン数と使用カウントをアトミックに保持することで、ヘッダ競合を抑えながらクロックスイープ置換を行います。
- **OS の fd 上限は VFD で回避します。** `src/backend/storage/file/fd.c` は仮想ファイルディスクリプタの LRU プールを管理し、実 fd は必要に応じて開閉されます。このためサーバ内のコードは原則として `open(2)` や `fopen(3)` を直接呼ばず、fd.c のインターフェースを使う必要があります。
- **SMgrRelation はバックエンドローカルなキャッシュです。** ハッシュテーブルで同一リレーションへの重複オープンを避け、サイズなどの情報をキャッシュしますが、共有メモリではなく各バックエンドが個別に保持します。補助プロセス（チェックポインタや WAL 再生を行うスタートアッププロセス）はリレーションキャッシュを経由しないため、smgr を直接開いてアクセスします。
- **読み込みは開始と完了待ちが分離されています。** `StartReadBuffer` / `StartReadBuffers` と `WaitReadBuffers` の分離により、複数ブロックのまとめ読み、先読み（`src/backend/storage/smgr/smgr.c:smgrprefetch`）、非同期 I/O（`src/backend/storage/smgr/smgr.c:smgrstartreadv`）が同じ枠組みで扱えます。

Sources:

- `src/backend/storage/buffer/bufmgr.c`
- `src/backend/storage/file/fd.c`
- `src/backend/storage/smgr/smgr.c`
- `src/include/storage/buf_internals.h`
- `src/include/storage/smgr.h`
- `src/include/storage/fd.h`

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
