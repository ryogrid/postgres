# レプリケーションとバックアップ

<details>
<summary>関連ソースファイル</summary>

- [`src/backend/replication/walsender.c`](src/backend/replication/walsender.c)
- [`src/backend/replication/logical/worker.c`](src/backend/replication/logical/worker.c)
- [`src/backend/backup/basebackup.c`](src/backend/backup/basebackup.c)
- [`src/include/replication/walsender_private.h`](src/include/replication/walsender_private.h)
- [`src/include/replication/worker_internal.h`](src/include/replication/worker_internal.h)
- [`src/include/backup/basebackup_sink.h`](src/include/backup/basebackup_sink.h)

</details>

レプリケーションとバックアップは、プライマリで生成された WAL（先行書き込みログ）を別のサーバへ継続的に送り続ける仕組みと、その WAL を起点にデータディレクトリ全体の複製（ベースバックアップ）を取得する仕組みからなるサブシステムです。送信側の中核は WAL センダープロセスであり、`src/backend/replication/walsender.c:WalSndLoop` が物理レプリケーション向けの `src/backend/replication/walsender.c:XLogSendPhysical` と論理レプリケーション向けの `src/backend/replication/walsender.c:XLogSendLogical` をコールバックとして切り替えることで、1 つの送信ループから生の WAL バイト列とデコード済み変更の両方を配送します。受信側では、物理レプリケーションは WAL レシーバとスタートアッププロセスが WAL を再生し、論理レプリケーションは `src/backend/replication/logical/worker.c:ApplyWorkerMain` が起動するアプリケーションワーカが変更を通常の DML として適用します。

ベースバックアップは同じ WAL センダーの接続上で `BASE_BACKUP` レプリケーションコマンドとして実行され、`src/backend/backup/basebackup.c:SendBaseBackup` がチェックポイントを挟んでデータファイルを tar 形式でストリーミングします。バックアップ開始時点の WAL 位置が回復の起点になるため、バックアップと WAL 送信は「ある時点のファイルイメージ＋そこからの WAL」という組で初めてリストア可能な単位になります。

## コンポーネント

- [9.1 物理レプリケーション](9-Replication-Backup/9.1-Physical-Replication.md) — WAL センダーが WAL レコードをそのまま送り、スタンバイが再生することでバイト単位で同一の複製を維持する方式。`src/backend/replication/walsender.c:XLogSendPhysical` と共有メモリ上の `WalSnd` スロットが中心です。
- [9.2 論理レプリケーション](9-Replication-Backup/9.2-Logical-Replication.md) — WAL を論理デコードして行レベルの変更として送り、サブスクライバ側のアプリケーションワーカ（`src/backend/replication/logical/worker.c:ApplyWorkerMain`）が INSERT/UPDATE/DELETE として適用する方式。テーブル単位の選択的複製が可能です。
- [9.3 ベースバックアップ](9-Replication-Backup/9.3-Base-Backup.md) — `src/backend/backup/basebackup.c:perform_base_backup` がデータディレクトリ全体を tar ストリームとして送出する処理。増分バックアップやバックアップマニフェストもここに含まれます。

## サブシステム図

```mermaid
flowchart TD
    APP["バックエンド / チェックポインタ"]
    WAL[("WAL セグメントファイル")]
    WS["WAL センダー walsender.c"]
    PHYS["物理送信 XLogSendPhysical"]
    LOGI["論理送信 XLogSendLogical"]
    DEC["論理デコード"]
    BB["ベースバックアップ basebackup.c"]
    SINK["bbsink チェーン basebackup_sink.h"]
    WR["WAL レシーバ（スタンバイ側）"]
    SU["スタートアッププロセス（再生）"]
    AW["アプリケーションワーカ worker.c"]
    SUBDB[("サブスクライバのテーブル")]
    CLIENT["pg_basebackup 等のクライアント"]

    APP -->|"WAL レコードを書き込む"| WAL
    WAL --> WS
    WS --> PHYS
    WS --> LOGI
    LOGI --> DEC
    DEC -->|"デコード済み変更"| AW
    PHYS -->|"WAL バイト列"| WR
    WR --> SU
    SU -->|"ページへ再生"| SUBDB
    AW -->|"DML として適用"| SUBDB
    CLIENT -->|"BASE_BACKUP コマンド"| WS
    WS --> BB
    BB --> SINK
    SINK -->|"tar ストリーム"| CLIENT
    AW -->|"フィードバック（適用済み LSN）"| WS
    WR -->|"スタンバイレプライ（flush/apply LSN）"| WS
```

## データフロー

物理レプリケーションの主要経路は次のとおりです。

1. クライアント（スタンバイの WAL レシーバ、または `pg_basebackup`）がレプリケーション接続を張り、コマンドを送ります。`src/backend/replication/walsender.c` のコマンドディスパッチが `START_REPLICATION` を受けると `src/backend/replication/walsender.c:StartReplication` がレプリケーションスロットを確保し、開始 LSN を決めます。
2. `src/backend/replication/walsender.c:WalSndLoop` が `XLogSendPhysical` を繰り返し呼び、WAL セグメントファイルから未送信分を読み取って CopyData メッセージで送ります。送信済み位置は共有メモリの `WalSnd.sentPtr` に記録されます。
3. スタンバイは受信した WAL を書き込み、スタートアッププロセスが再生します。スタンバイはスタンバイレプライで write/flush/apply の各 LSN を返し、WAL センダーは `src/backend/replication/walsender.c:ProcessStandbyReplyMessage` でそれを `WalSnd` スロットへ反映します。同期レプリケーションでは、この flush/apply LSN がコミット待ちバックエンドの解放条件になります。
4. 論理レプリケーションでは、手順 2 の代わりに `src/backend/replication/walsender.c:XLogSendLogical` が論理デコードの出力（`WalSndPrepareWrite` / `WalSndWriteData` コールバック経由）を送ります。サブスクライバ側では `src/backend/replication/logical/worker.c:LogicalRepApplyLoop` が `walrcv_receive` でメッセージを受け取り、`src/backend/replication/logical/worker.c:apply_dispatch` が変更種別ごとに適用ハンドラへ振り分けます。
5. アプリケーションワーカは適用が進むたびに `src/backend/replication/logical/worker.c:send_feedback` で受信・適用済み LSN をパブリッシャへ返します。これがパブリッシャ側で WAL やカタログ行を保持し続ける必要がある範囲（レプリケーションスロットの `restart_lsn` / カタログ xmin の下限）を決めます。
6. ベースバックアップでは、`BASE_BACKUP` コマンドを受けた WAL センダーが `src/backend/backup/basebackup.c:SendBaseBackup` を呼び、オプション解析後に `src/backend/backup/basebackup.c:perform_base_backup` が `do_pg_backup_start` でチェックポイントと開始 LSN を確定させ、各テーブルスペースを `sendDir` / `sendTablespace` で走査して bbsink チェーンへ流し込み、最後に `do_pg_backup_stop` で終了 LSN とバックアップラベルを返します。

```mermaid
sequenceDiagram
    participant SB as "スタンバイ（WAL レシーバ）"
    participant WS as "WAL センダー"
    participant DB as "プライマリの WAL"
    SB->>WS: "START_REPLICATION（スロット名と開始 LSN）"
    WS->>DB: "開始 LSN 以降の WAL を読む"
    loop "WalSndLoop が繰り返す"
        WS-->>SB: "CopyData（WAL バイト列）"
        SB-->>WS: "スタンバイレプライ（flush/apply LSN）"
        WS->>WS: "WalSnd スロットと同期レプリケーション待ちを更新"
    end
    SB->>WS: "キープアライブへの応答または終了要求"
```

## 共有データ型

### `WalSnd` — WAL センダーごとの共有メモリスロット

物理・論理を問わず、すべての WAL センダーは共有メモリの `WalSndCtlData.walsnds[]` に 1 スロットを持ち、自分の送信位置とスタンバイから報告された位置をここへ公開します。同期レプリケーションや `pg_stat_replication` はこの構造体を読むことで各スタンバイの状態を知ります。定義は `src/include/replication/walsender_private.h:WalSnd` です。

```c
typedef struct WalSnd
{
	pid_t		pid;			/* this walsender's PID, or 0 if not active */

	WalSndState state;			/* this walsender's state */
	XLogRecPtr	sentPtr;		/* WAL has been sent up to this point */
	bool		needreload;		/* does currently-open file need to be
								 * reloaded? */

	/*
	 * The xlog locations that have been written, flushed, and applied by
	 * standby-side. These may be invalid if the standby-side has not offered
	 * values yet.
	 */
	XLogRecPtr	write;
	XLogRecPtr	flush;
	XLogRecPtr	apply;

	/* Measured lag times, or -1 for unknown/none. */
	TimeOffset	writeLag;
	TimeOffset	flushLag;
	TimeOffset	applyLag;

	/*
	 * The priority order of the standby managed by this WALSender, as listed
	 * in synchronous_standby_names, or 0 if not-listed.
	 */
	int			sync_standby_priority;

	/* Protects shared variables in this structure. */
	slock_t		mutex;

	/*
	 * Timestamp of the last message received from standby.
	 */
	TimestampTz replyTime;

	ReplicationKind kind;
} WalSnd;
```

重要なフィールドは `sentPtr`（送信側の進捗）と `write` / `flush` / `apply`（スタンバイ側の進捗）の対比です。不変条件として、通常は `sentPtr` がスタンバイの `write` 以上、`write` が `flush` 以上、`flush` が `apply` 以上であり、この差分がそのままレプリケーション遅延を表します。各フィールドの更新は `mutex`（スピンロック）で保護され、読み手はロックなしで古い値を読む場合があるため、単調に増加する LSN であることが前提になっています。

### `bbsink_state` — ベースバックアップ全体の共有状態

ベースバックアップの出力は、送信先・圧縮・チェックサム計算などを担う bbsink オブジェクトのチェーンで構成され、チェーン全体が 1 つの `bbsink_state` を共有します。定義は `src/include/backup/basebackup_sink.h:bbsink_state` です。

```c
typedef struct bbsink_state
{
	List	   *tablespaces;
	int			tablespace_num;
	uint64		bytes_done;
	uint64		bytes_total;
	bool		bytes_total_is_valid;
	XLogRecPtr	startptr;
	TimeLineID	starttli;
} bbsink_state;
```

`startptr` と `starttli` はバックアップ開始点の WAL 位置で、`bbstate_begin_backup()` の呼び出し前に設定され、以後変更されません。この開始点以降の WAL が揃って初めてバックアップがリストア可能になるため、バックアップ本体と不可分の情報です。`tablespaces` も開始前に確定し、`bytes_done` / `bytes_total` は進捗表示のためにチェーンの各段が更新します。

### `basebackup_options` — `BASE_BACKUP` コマンドのオプション

`src/backend/backup/basebackup.c:basebackup_options` はレプリケーションコマンドのオプション句を解析した結果で、`perform_base_backup` と各 bbsink の生成に渡されます。

```c
typedef struct
{
	const char *label;
	bool		progress;
	bool		fastcheckpoint;
	bool		nowait;
	bool		includewal;
	bool		incremental;
	uint32		maxrate;
	bool		sendtblspcmapfile;
	bool		send_to_client;
	bool		use_copytblspc;
	BaseBackupTargetHandle *target_handle;
	backup_manifest_option manifest;
	pg_compress_algorithm compression;
	pg_compress_specification compression_specification;
	pg_checksum_type manifest_checksum_type;
} basebackup_options;
```

`incremental` が真の場合のみ増分バックアップの準備処理が走り、`includewal` は必要な WAL セグメントをバックアップ自体に含めるかどうかを決めます。出力先は `send_to_client`（クライアントへのストリーミング）と `target_handle`（サーバ側ターゲット）のいずれかで表され、bbsink チェーンの末端がこれに対応します。

### `LogicalRepWorker` — 論理レプリケーションワーカの共有メモリスロット

アプリケーションワーカ、パラレルアプリケーションワーカ、テーブル同期ワーカは、共有メモリの `LogicalRepWorker` スロット（`src/include/replication/worker_internal.h:LogicalRepWorker`）で管理されます。`type` がワーカ種別、`subid` が対象サブスクリプション、`relid` と `relstate` / `relstate_lsn` がテーブル同期の進捗を示します。`generation` はスロットが再利用されるたびに増え、古いワーカ宛ての起動・停止要求と新しいワーカを取り違えないための世代番号です。

## 主要な設計判断

- **送信ループの共通化**: 物理送信と論理送信は `WalSndLoop` という 1 つのループを共有し、差分は送信コールバック（`XLogSendPhysical` / `XLogSendLogical`）だけに閉じ込められています。タイムアウト、キープアライブ、スタンバイからの応答処理は両方式で同一です。
- **進捗はすべて LSN で表す**: 送信済み、書き込み済み、フラッシュ済み、適用済みはいずれも WAL の LSN であり、遅延計測も同期レプリケーションの待機条件もこの大小関係だけで定義されます。論理レプリケーションのフィードバックも同じ枠組みで、パブリッシャ側のスロットが保持すべき WAL の下限を決めます。
- **レプリケーションスロットによる WAL 保持**: スタンバイやサブスクリプションが切断されても、スロットが残る限り必要な WAL は削除されません。逆に、放置されたスロットは WAL の無制限な蓄積を招くため、スロットは保持とディスク枯渇のトレードオフの中心にあります。
- **バックアップは「ファイルイメージ＋開始 LSN 以降の WAL」**: ベースバックアップ単体では一貫したデータになりません。`perform_base_backup` がチェックポイントを挟んで開始・終了 LSN を確定させるのは、コピー中に更新され続けるファイル群を、WAL 再生で一貫した状態へそろえるためです。
- **出力の抽象化（bbsink）**: バックアップの走査ロジックは出力先を知らず、bbsink チェーン（クライアント送信、サーバ側圧縮、チェックサム検証、ターゲット書き込み）がストリーム変換を分担します。新しい出力先や圧縮方式はチェーンの段を追加することで対応します。
- **論理適用は通常の DML 経路を再利用する**: アプリケーションワーカは受信した変更をエグゼキュータ経由で適用するため、トリガ、ルール、パーティションルーティングといった通常の書き込みの意味論がそのまま働きます。その代わり、適用は行単位のコストがかかり、競合（対象行の有無など）は適用エラーとして表面化します。

隣接するサブシステムについては、WAL 自体の構造と再生は [5 トランザクションとWAL](5-Transactions-WAL.md)、バックエンドプロセス全体の構成は [2 プロセスアーキテクチャ](2-Process-Architecture.md) を参照してください。

Sources:

- src/backend/replication/walsender.c
- src/backend/replication/logical/worker.c
- src/backend/backup/basebackup.c
- src/include/replication/walsender_private.h
- src/include/replication/worker_internal.h
- src/include/backup/basebackup_sink.h

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
