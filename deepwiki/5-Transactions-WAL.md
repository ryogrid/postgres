# トランザクションとWAL

<details>
<summary>関連ソースファイル</summary>

- [`src/backend/access/transam/xact.c`](src/backend/access/transam/xact.c)
- [`src/backend/access/transam/xlog.c`](src/backend/access/transam/xlog.c)
- [`src/backend/access/transam/xlogrecovery.c`](src/backend/access/transam/xlogrecovery.c)

</details>

このサブシステムは、トランザクションの開始・コミット・アボートと、その変更履歴である WAL（Write-Ahead Log、先行書き込みログ）を一体で扱います。入口は2つあります。通常運用ではクエリ処理側からトランザクションコマンドが入り、`src/backend/access/transam/xact.c:StartTransactionCommand` がトランザクションを開始し、各サブシステムが変更を加えるたびに WAL レコードが生成されて共有 WAL バッファへ挿入され、最終的に `src/backend/access/transam/xact.c:CommitTransaction` がコミットレコードのフラッシュ完了をもってコミットを確定します。もう1つの入口は起動時で、`src/backend/access/transam/xlog.c:StartupXLOG` が制御ファイルとチェックポイント位置を起点に `src/backend/access/transam/xlogrecovery.c:PerformWalRecovery` を呼び、WAL を再生してデータファイルをクラッシュ直前の状態へ戻してから通常運用へ移行します。

出口も2方向です。WAL はディスク上の `pg_wal` セグメントへ書き出されると同時に、アーカイブやレプリケーション（[9 レプリケーションとバックアップ](9-Replication-Backup.md)）へ渡されます。逆方向では、ストレージ層（[4 ストレージ層](4-Storage.md)）のデータページは「対応する WAL が先に永続化されている」ことを前提に初めて書き出せます。この write-ahead の原則が、トランザクションの原子性と耐久性を支えています。

## コンポーネント

- トランザクション管理とスナップショット — トランザクション状態のスタック、XID の割り当て、コミット／アボート処理とスナップショットの基礎を担います。[5.1 トランザクション管理とスナップショット](5-Transactions-WAL/5.1-Transaction-Manager.md)
- コミットログとSLRU — トランザクションのコミット状態を保持する CLOG と、それを支える SLRU の仕組みを説明します。[5.2 コミットログとSLRU](5-Transactions-WAL/5.2-CLOG-SLRU.md)
- WALの記録と挿入 — WAL レコードの組み立て、共有バッファへの挿入、書き出しとフラッシュを行います。[5.3 WALの記録と挿入](5-Transactions-WAL/5.3-WAL-Insert.md)
- リカバリとWALリプレイ — 起動時のクラッシュリカバリとスタンバイでの継続リプレイを担います。[5.4 リカバリとWALリプレイ](5-Transactions-WAL/5.4-Recovery-Replay.md)
- WALアーカイブ・バックアップ連携と2相コミット — WAL のアーカイブ、オンラインバックアップ、分散トランザクションの準備状態を扱います。[5.5 WALアーカイブ・バックアップ連携と2相コミット](5-Transactions-WAL/5.5-Archive-Twophase.md)
- リソースマネージャとWAL記述子 — WAL レコードを種類ごとに振り分けるリソースマネージャ表と、レコードのデコード基盤を説明します。[5.6 リソースマネージャとWAL記述子](5-Transactions-WAL/5.6-Resource-Managers.md)

## サブシステム図

```mermaid
flowchart TD
    QP["クエリ処理と各アクセスメソッド"] -->|"変更とトランザクションコマンド"| XACT["xact.c トランザクション管理"]
    XACT -->|"コミット状態の記録と参照"| CLOG["clog.c と slru.c コミットログ"]
    XACT -->|"コミット／アボートレコード"| INS["xloginsert.c WALレコード組み立て"]
    INS -->|"XLogInsertRecord"| XLOG["xlog.c WALバッファと書き出し"]
    XLOG -->|"pg_wal セグメント"| WALDISK["pg_wal ディスク上のWAL"]
    XLOG -->|"チェックポイント"| STORAGE["ストレージ層 データページ"]
    WALDISK -->|"アーカイブとレプリケーション"| ARCH["xlogarchive.c と xlogbackup.c"]
    XACT -->|"PREPARE TRANSACTION"| TWOPHASE["twophase.c 2相コミット"]
    WALDISK -->|"起動時に読み戻す"| READER["xlogreader.c レコードデコード"]
    READER --> REC["xlogrecovery.c リカバリ制御"]
    REC -->|"レコード種別で振り分け"| RMGR["rmgr.c リソースマネージャ表"]
    RMGR -->|"rm_redo で各サブシステムへ再適用"| STORAGE
    XLOG -->|"StartupXLOG がリカバリを開始"| REC
```

## データフロー

通常運用のコミット経路は次のとおりです。

1. `src/backend/access/transam/xact.c:StartTransaction` が `TransactionStateData` を初期化し、必要になった時点で `src/backend/access/transam/xact.c:AssignTransactionId` が XID を割り当てます。XID を持たない読み取り専用トランザクションはコミットレコードを書きません。
2. テーブルやインデックスの変更は、その場で WAL レコード化されます。各コンポーネントは `src/backend/access/transam/xloginsert.c:XLogBeginInsert` で組み立てを開始し、`XLogRegisterData` などで断片を登録して `src/backend/access/transam/xloginsert.c:XLogInsert` を呼びます。
3. `src/backend/access/transam/xlog.c:XLogInsertRecord` が共有 WAL バッファ内の位置を予約し、レコードをコピーして挿入完了位置（LSN）を返します。この時点ではまだディスクへ出ていない場合があります。
4. コミット時は `src/backend/access/transam/xact.c:RecordTransactionCommit` がコミットレコードを挿入し、`src/backend/access/transam/xlog.c:XLogFlush` でそのレコードまでのフラッシュを待ちます。`synchronous_commit` の設定により、この待ちを省略または遅延させることもできます。
5. フラッシュ完了後に CLOG へコミット済み状態を記録し、ロック解放や可視性の更新を行って `src/backend/access/transam/xact.c:CommitTransaction` が完了します。アボート時は `src/backend/access/transam/xact.c:AbortTransaction` がアボートレコードを書き、変更を巻き戻します。

```mermaid
sequenceDiagram
    participant BE as "バックエンド"
    participant XA as "xact.c"
    participant XI as "xloginsert.c と xlog.c"
    participant CL as "clog.c"
    BE->>XA: "COMMIT"
    XA->>XI: "コミットレコードを挿入する"
    XI-->>XA: "レコードのLSN"
    XA->>XI: "XLogFlush でLSNまでフラッシュを待つ"
    XI-->>XA: "永続化の完了"
    XA->>CL: "コミット済みとして状態を記録する"
    XA-->>BE: "コミット完了"
```

リカバリ経路は次のとおりです。

1. 起動時に `src/backend/access/transam/xlog.c:StartupXLOG` が呼ばれ、`src/backend/access/transam/xlogrecovery.c:InitWalRecovery` が制御ファイルやバックアップラベルからチェックポイント位置と REDO 開始 LSN を決めます。
2. `src/backend/access/transam/xlogrecovery.c:PerformWalRecovery` が REDO 開始位置からレコードを順に読み、各レコードについて `GetRmgr(record->xl_rmid).rm_redo(xlogreader)` を呼び、対応するサブシステムに変更を再適用させます。
3. 末尾の不完全なレコードに到達したらリプレイを終え、`src/backend/access/transam/xlogrecovery.c:FinishWalRecovery` が終了時チェックポイントに必要な情報を用意して、通常の WAL 挿入が可能な状態へ移行します。スタンバイでは同じリプレイが継続的に動き続けます。

## 共有データ型

### TransactionStateData（`src/backend/access/transam/xact.c:TransactionStateData`）

トランザクションとサブトランザクションの状態を表す構造体で、サブトランザクションごとに積まれるスタックの要素です。現在の状態はファイル内の `CurrentTransactionState` が指し、最上位は `TopTransactionStateData` です。

```c
typedef struct TransactionStateData
{
	FullTransactionId fullTransactionId;	/* my FullTransactionId */
	SubTransactionId subTransactionId;	/* my subxact ID */
	char	   *name;			/* savepoint name, if any */
	int			savepointLevel; /* savepoint level */
	TransState	state;			/* low-level state */
	TBlockState blockState;		/* high-level state */
	int			nestingLevel;	/* transaction nesting depth */
	int			gucNestLevel;	/* GUC context nesting depth */
	MemoryContext curTransactionContext;	/* my xact-lifetime context */
	ResourceOwner curTransactionOwner;	/* my query resources */
	MemoryContext priorContext; /* CurrentMemoryContext before xact started */
	TransactionId *childXids;	/* subcommitted child XIDs, in XID order */
	int			nChildXids;		/* # of subcommitted child XIDs */
	int			maxChildXids;	/* allocated size of childXids[] */
	Oid			prevUser;		/* previous CurrentUserId setting */
	int			prevSecContext; /* previous SecurityRestrictionContext */
	bool		prevXactReadOnly;	/* entry-time xact r/o state */
	bool		startedInRecovery;	/* did we start in recovery? */
	bool		didLogXid;		/* has xid been included in WAL record? */
	int			parallelModeLevel;	/* Enter/ExitParallelMode counter */
	bool		parallelChildXact;	/* is any parent transaction parallel? */
	bool		chain;			/* start a new block after this one */
	bool		topXidLogged;	/* for a subxact: is top-level XID logged? */
	struct TransactionStateData *parent;	/* back link to parent */
} TransactionStateData;
```

重要なフィールドは、`fullTransactionId`（この階層の XID）と `parent`（親階層への逆リンク）で、スタック全体が1つのトランザクションを構成します。`state` が低レベルの遷移（開始・進行中・コミット中・アボート中など）を、`blockState` がクライアントから見たトランザクションブロックの状態を保持し、両者は対応して遷移します。`childXids` はサブコミット済みの子 XID を XID 順に保持し、親のコミット時にまとめて CLOG へ反映されます。`curTransactionContext` と `curTransactionOwner` はこの階層の寿命に紐づくメモリとリソースであり、アボート時はこの単位で一括して破棄されます。

### XLogCtlInsert（`src/backend/access/transam/xlog.c:XLogCtlInsert`）

共有メモリ上の WAL 挿入制御ブロックで、全体共有状態 `XLogCtlData` の一部です。すべてのバックエンドがここを見て挿入位置を予約します。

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

不変条件は、`CurrBytePos` が「予約済み WAL の末尾」であり次のレコードは必ずそこから始まること、そして `PrevBytePos` が直前レコードの開始位置として次レコードの prev リンクへコピーされ、レコード列が鎖状につながることです。`insertpos_lck` はこの2つの位置だけを保護するスピンロックで、競合の激しいフィールドはキャッシュラインを分けるため `pad` が置かれています。`RedoRecPtr` と `fullPageWrites` は挿入のたびに読まれますが更新は稀で、読むにはいずれかの挿入ロック、変更するにはすべての挿入ロックの保持が必要です。実際の挿入の並行実行は `WALInsertLocks` の配列が担い、保持したロックごとに「どこまで挿入が進んだか」が別途追跡されます。

## 主要な設計判断

- **WAL が先、データページは後**: データページの書き出しは、対応する WAL のフラッシュ後でなければ行いません。これにより、コミット済み変更は必ず WAL から再構成でき、未コミットの汚れたページがディスクに残ってもリカバリで巻き戻せます。
- **コミットの確定点は WAL フラッシュ**: コミットは CLOG の更新ではなく、コミットレコードまでの `XLogFlush` 完了で確定します。クラッシュ時に CLOG が古くても、WAL 側のコミットレコードが真実として扱われます。
- **フルページ書き込みによる torn page 対策**: チェックポイント後の初回変更では、変更差分ではなくページ全体のイメージを WAL に書きます（`fullPageWrites`）。電源断でページ書き込みが途中で止まっても、リプレイ時に完全なイメージで上書きできるためです。
- **チェックポイントがリプレイ開始点を決める**: リカバリは WAL の先頭からではなく、最新のチェックポイントの REDO 位置から開始します。チェックポイントは「この位置以前の変更はデータファイルへ反映済み」という境界であり、起動時間と保持すべき WAL 量を左右します。
- **リソースマネージャによる疎結合な再生**: WAL レコードはリソースマネージャ ID を持ち、再生は ID ごとの `rm_redo` への委譲です。新しい種類の変更を WAL 対応させる作業は、このサブシステムではなく変更元のサブシステム側に局所化されます（詳細は [5.6 リソースマネージャとWAL記述子](5-Transactions-WAL/5.6-Resource-Managers.md)）。
- **挿入と書き出しの分離**: WAL の挿入（バッファへのコピー）は複数の挿入ロックで並行化され、ディスクへの書き出し・フラッシュは別の経路が担います。コミット時の待ちは「自分のレコードまでのフラッシュ」に限定され、他者の挿入完了を待ちません。

Sources:

- `src/backend/access/transam/xact.c`
- `src/backend/access/transam/xlog.c`
- `src/backend/access/transam/xlogrecovery.c`

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
