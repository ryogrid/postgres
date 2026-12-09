# 並行制御とプロセス間連携

<details>
<summary>関連ソースファイル</summary>

- [`src/backend/storage/ipc/shmem.c`](src/backend/storage/ipc/shmem.c)
- [`src/backend/storage/lmgr/lock.c`](src/backend/storage/lmgr/lock.c)
- [`src/backend/storage/lmgr/lwlock.c`](src/backend/storage/lmgr/lwlock.c)
- [`src/include/storage/lock.h`](src/include/storage/lock.h)
- [`src/include/storage/locktag.h`](src/include/storage/locktag.h)
- [`src/include/storage/lwlock.h`](src/include/storage/lwlock.h)

</details>

PostgreSQL はマルチプロセスアーキテクチャであり、バックエンドプロセス同士は共有メモリを介して状態を共有し、協調します。このセクションが扱うのは、その土台となる3つの仕組み、すなわち(1)ポストマスタが確保した固定サイズの共有メモリ領域を名前付きで割り当てる共有メモリ基盤、(2)リレーションやタプルといったデータベースオブジェクトに対するトランザクション期間のロックを管理するロックマネージャ(いわゆる重量ロック)、(3)共有メモリ内部のデータ構造を短時間だけ保護する軽量ロック(LWLock)です。制御は、起動時にポストマスタが共有メモリを初期化するところから入り、各バックエンドがクエリ実行中にロック獲得・解放要求を出す形で流れます。待たされたプロセスはスリープし、解放側やデッドロック検出器が起こすことで処理が再開します。

隣接するセクションとの関係では、[5 トランザクションとWAL](5-Transactions-WAL.md) のトランザクション管理がロックの保持期間を決め、[4 ストレージ層](4-Storage.md) のバッファプールや [3 クエリ処理](3-Query-Processing.md) の実行器がロックの利用者となります。

## コンポーネント

- ロックマネージャとデッドロック検出 — 共有メモリ上のロックテーブルで重量ロックの競合判定・付与・待機を行い、`deadlock_timeout` ごとに待機グラフを調べてデッドロックを解消します。[7.1 ロックマネージャとデッドロック検出](7-Concurrency/7.1-Lock-Manager.md)
- 軽量ロックと述語ロック — アトミック操作で高速に取得できる `LWLock` と、直列化可能分離レベルを支える述語ロック(SIReadロック)を扱います。[7.2 軽量ロックと述語ロック](7-Concurrency/7.2-LWLock-Predicate.md)
- 共有メモリとプロセス間通信 — 共有メモリの割当・名前引き、動的共有メモリ、ラッチやシグナルによるプロセス間通知の基盤です。[7.3 共有メモリとプロセス間通信](7-Concurrency/7.3-Shared-Memory-IPC.md)

## サブシステム図

```mermaid
flowchart TD
    PM["ポストマスタ"] -->|"共有メモリ確保と初期化"| SHM["共有メモリ基盤 shmem.c"]
    SHM -->|"名前付き領域の割当"| LT["ロックテーブル lock.c"]
    SHM -->|"MainLWLockArray の配置"| LWL["軽量ロック lwlock.c"]
    BE["バックエンド各層 実行器・バッファプール"] -->|"LockAcquire / LockRelease"| LM["ロックマネージャ lock.c"]
    LM -->|"競合時はスリープ"| PROC["プロセス待機 proc.c"]
    LM -->|"待機グラフ検査"| DL["デッドロック検出 deadlock.c"]
    DL -->|"被害者を起こして中断"| PROC
    BE -->|"LWLockAcquire / LWLockRelease"| LWL
    LWL -->|"共有構造の保護"| LT
    LM -->|"パーティション保護に利用"| LWL
```

## データフロー

主要な経路は次のとおりです。

1. **起動時の共有メモリ初期化**: ポストマスタが共有メモリセグメントを確保し、各サブシステムが登録したコールバック経由で領域を要求・初期化します。`src/backend/storage/ipc/shmem.c:ShmemRequestStruct` で名前とサイズを登録し、`src/backend/storage/ipc/shmem.c:InitShmemAllocator` が割当の起点となるポインタを設定します。ロックマネージャは `src/backend/storage/lmgr/lock.c:LockManagerShmemInit` でロックテーブル用ハッシュテーブルを作成し、LWLock は `src/backend/storage/lmgr/lwlock.c:LWLockShmemInit` で `MainLWLockArray` を初期化します。
2. **重量ロックの獲得**: バックエンドは `src/backend/storage/lmgr/lock.c:LockAcquire` に `LOCKTAG` とロックモードを渡します。ロックテーブルは16パーティションに分割され、各パーティションは LWLock で保護されます。競合がなければ `src/backend/storage/lmgr/lock.c:GrantLock` がロックを付与します。
3. **競合時の待機**: 要求が既存の付与と競合すると、プロセスは `src/backend/storage/lmgr/lock.c:WaitOnLock` から `proc.c` のスリープ機構に入り、解放側が起こすまで待ちます。待機が `deadlock_timeout` を超えると `src/backend/storage/lmgr/deadlock.c:CheckDeadLock` が待機グラフを検査し、サイクルがあればいずれかのトランザクションをエラーで中断させます。
4. **LWLock の獲得**: 共有構造への短いアクセスは `src/backend/storage/lmgr/lwlock.c:LWLockAcquire` で行います。アトミックな状態ワードに対する CAS で取得を試み、取れなければ待機者リストに連なってスリープし、`src/backend/storage/lmgr/lwlock.c:LWLockRelease` が待機者を起こします。
5. **名前による領域の解決**: 起動後に共有構造へアクセスするコードは、文字列名をキーに `ShmemIndex` ハッシュテーブルを引いてアドレスを得ます(`src/backend/storage/ipc/shmem.c:ShmemIndexEnt`)。伝統的共有メモリは全プロセスで同じアドレスにマップされるため、共有構造内では通常のポインタが使えます。

重量ロックの獲得が競合した場合のやり取りは次のとおりです。

```mermaid
sequenceDiagram
    participant BE as "バックエンド"
    participant LM as "ロックマネージャ lock.c"
    participant DL as "デッドロック検出 deadlock.c"
    participant HOLDER as "ロック保持プロセス"
    BE->>LM: "LockAcquire を呼ぶ"
    LM->>LM: "競合を判定する"
    LM->>BE: "WaitOnLock でスリープする"
    DL->>LM: "CheckDeadLock で待機グラフを検査する"
    HOLDER->>LM: "LockRelease で解放する"
    LM->>BE: "起こしてロックを付与する"
```

## 共有データ型

### LOCKTAG — ロック対象を一意に識別する16バイトのキー

`src/include/storage/locktag.h:LOCKTAG`

```c
typedef struct LOCKTAG
{
	uint32		locktag_field1; /* a 32-bit ID field */
	uint32		locktag_field2; /* a 32-bit ID field */
	uint32		locktag_field3; /* a 32-bit ID field */
	uint16		locktag_field4; /* a 16-bit ID field */
	uint8		locktag_type;	/* see enum LockTagType */
	uint8		locktag_lockmethodid;	/* lockmethod indicator */
} LOCKTAG;
```

- `locktag_field1`〜`locktag_field4` は対象の種類ごとに意味が変わるIDフィールドで、リレーションならデータベースOIDとリレーションOID、タプルならページ番号とオフセット番号などが入ります。
- `locktag_type` は `LOCKTAG_RELATION`、`LOCKTAG_PAGE`、`LOCKTAG_TUPLE`、`LOCKTAG_TRANSACTION`、`LOCKTAG_ADVISORY` などの `LockTagType` で、フィールドの解釈を決めます。
- `locktag_lockmethodid` を含めることで、異なるロックメソッドのロックを1つの共有ハッシュテーブルに同居させることができます。不変条件として、この構造体はパディングなしで16バイトに収まるよう設計されています。

### LOCK — ロック対象ごとの共有状態

`src/include/storage/lock.h:LOCK`(139行目)

```c
typedef struct LOCK
{
	/* hash key */
	LOCKTAG		tag;			/* unique identifier of lockable object */

	/* data */
	LOCKMASK	grantMask;		/* bitmask for lock types already granted */
	LOCKMASK	waitMask;		/* bitmask for lock types awaited */
	dlist_head	procLocks;		/* list of PROCLOCK objects assoc. with lock */
	dclist_head waitProcs;		/* list of PGPROC objects waiting on lock */
	int			requested[MAX_LOCKMODES];	/* counts of requested locks */
	int			nRequested;		/* total of requested[] array */
	int			granted[MAX_LOCKMODES]; /* counts of granted locks */
	int			nGranted;		/* total of granted[] array */
} LOCK;
```

- `tag` がハッシュキーであり、`LOCK` はロックテーブルのハッシュエントリそのものです。
- `grantMask` / `waitMask` は付与済み・待機中のロックモードのビットマスクで、競合判定は要求モードと `grantMask` をロックメソッドの競合表と突き合わせて行います。
- `procLocks` はこのロックに関与する `PROCLOCK`(プロセス×ロックの対応)のリスト、`waitProcs` は待機中 `PGPROC` のキューです。
- `requested[]` は付与済みも含む全要求数、`granted[]` は付与済み数をモードごとに数え、`nRequested` / `nGranted` はその合計です。カウントはバックエンド単位であり、同一バックエンド内の複数回の取得は共有メモリ側には反映されません(それはプロセス内の `LOCALLOCK` で数えます)。

### LWLock — 軽量ロック本体

`src/include/storage/lwlock.h:LWLock`(41行目)

```c
typedef struct LWLock
{
	uint16		tranche;		/* tranche ID */
	pg_atomic_uint32 state;		/* state of exclusive/nonexclusive lockers */
	proclist_head waiters;		/* list of waiting PGPROCs */
#ifdef LOCK_DEBUG
	pg_atomic_uint32 nwaiters;	/* number of waiters */
	struct PGPROC *owner;		/* last exclusive owner of the lock */
#endif
} LWLock;
```

- `state` は排他保持者と共有保持者の数を符号化したアトミックワードで、獲得・解放はこのワードへのアトミック操作が中心です。
- `waiters` はスリープ中の `PGPROC` のリストで、解放時にここから待機者を起こします。
- `tranche` は用途の分類IDで、待機イベントの集計や名前付けに使われます。`LWLock` は他の共有構造に埋め込まれるためヘッダで宣言されていますが、lwlock.c 以外のコードが中身を直接操作してはいけない決まりです。

### ShmemIndexEnt — 共有メモリ領域の名前引きエントリ

`src/backend/storage/ipc/shmem.c:ShmemIndexEnt`(273行目)

```c
typedef struct ShmemIndexEnt
{
	char		key[SHMEM_INDEX_KEYSIZE];	/* string name */
	void	   *location;		/* location in shared mem */
	Size		size;			/* # bytes requested for the structure */
	Size		allocated_size; /* # bytes actually allocated */
	bool		initialized;	/* has the init callback been run? */
} ShmemIndexEnt;
```

- `key` の文字列名から `location` のアドレスを引くことで、サブシステム同士が互いの共有構造を見つけます。
- `size` は要求サイズ、`allocated_size` はアラインメント等で実際に割り当てられたサイズです。
- `initialized` は init コールバック実行済みかを示し、二重初期化を防ぎます。

## 主要な設計判断

- **2種類のロックを使い分ける**: トランザクション期間保持され、デッドロック検出と待機の対象になる重量ロック(lock.c)と、共有構造を一瞬だけ保護する LWLock(lwlock.c)は別機構です。ロックマネージャ自身のパーティション保護にも LWLock が使われており、両者は層をなしています。
- **伝統的共有メモリは解放できない**: `shmem.c` が管理する領域は一度割り当てたら解放されません。サイズは起動時の要求コールバックで見積もる必要があり、起動後の割当は拡張モジュール向けの小規模な余地しかありません。可変サイズの需要には動的共有メモリ(DSM)が別途用意されています。
- **伝統的共有メモリは全プロセスで同アドレス**: そのため共有構造内に通常のポインタを埋め込めます。DSM ではアドレスがプロセスごとに異なるためオフセットや DSA ポインタが必要であり、この違いが両機構の使い分けを決めます。
- **競合判定はロックメソッドの競合表で決まる**: どのモード同士が競合するかは `LockMethodData` の `conflictTab` が宣言的に定義し、テーブル・行・タプル等の対象種別ごとに別のロックメソッドが使われます。
- **高速パスとデッドロック検出の分離**: 同一バックエンドが再取得するケースなどは共有ロックテーブルを経由しない高速パスで処理されますが、デッドロックに関与しうるロックは検出器が把握できるよう共有テーブルへ移す仕組みがあります。
- **述語ロックは通常のロックと別テーブル**: 直列化可能分離レベルの SIRead ロックは重量ロックとは別の述語ロックマネージャが管理します(詳細は [7.2 軽量ロックと述語ロック](7-Concurrency/7.2-LWLock-Predicate.md))。

Sources:

- src/backend/storage/ipc/shmem.c
- src/backend/storage/lmgr/lock.c
- src/backend/storage/lmgr/lwlock.c
- src/include/storage/lock.h
- src/include/storage/locktag.h
- src/include/storage/lwlock.h

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
