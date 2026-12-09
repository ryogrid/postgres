# カタログとDDL

<details>
<summary>関連ソースファイル</summary>

- [`src/backend/catalog/catalog.c`](src/backend/catalog/catalog.c)
- [`src/backend/commands/tablecmds.c`](src/backend/commands/tablecmds.c)
- [`src/backend/utils/cache/relcache.c`](src/backend/utils/cache/relcache.c)
- [`src/include/catalog/pg_class.h`](src/include/catalog/pg_class.h)
- [`src/include/utils/rel.h`](src/include/utils/rel.h)

</details>

このサブシステムは、データベースオブジェクトの定義(メタデータ)を保持する
**システムカタログ**と、その定義を作成・変更・削除する **DDL コマンド**の
実行を担います。すべてのテーブル、インデックス、列、制約などの定義は
`pg_class`、`pg_attribute`、`pg_constraint` といったカタログ自体も通常の
リレーションとして格納され、バックエンドはカタログを直接読むのではなく、
バックエンドローカルの **リレーションキャッシュ(relcache)** に構築した
`RelationData` 構造体経由で参照します。

入力は、[3 クエリ処理](3-Query-Processing.md) のユーティリティ文ディスパッチ
(`src/backend/tcop/utility.c:ProcessUtility`)から渡される
`CreateStmt`、`AlterTableStmt`、`DropStmt` などの文ツリーです。出力は、
カタログタプルの挿入・更新・削除、実ストレージの作成・破棄
([4 ストレージ層](4-Storage.md) の smgr 経由)、そして他バックエンドへ
送られるキャッシュ無効化(invalidation)です。

## コンポーネント

- [8.1 システムカタログ](8-Catalog-DDL/8.1-System-Catalogs.md) — `pg_class` を中心とするカタログ群、カタログタプルの挿入・更新の仕組み、カタログに関する固定知識(`src/backend/catalog/catalog.c:IsSystemClass` など)。
- [8.2 DDLコマンド](8-Catalog-DDL/8.2-DDL-Commands.md) — `CREATE TABLE` / `ALTER TABLE` / `DROP TABLE` などの実装。中心は `src/backend/commands/tablecmds.c:DefineRelation` と `src/backend/commands/tablecmds.c:ATController`。
- [8.3 運用系コマンドとユーティリティ処理](8-Catalog-DDL/8.3-Utility-Commands.md) — `VACUUM`、`COPY`、`GRANT` など DDL 以外のユーティリティ文のディスパッチと処理。
- [8.4 パーティショニング](8-Catalog-DDL/8.4-Partitioning.md) — パーティション表の定義、カタログ上の親子関係(`pg_inherits`)と境界情報の管理。

## サブシステム図

```mermaid
flowchart TD
    PU["tcop/utility.c ProcessUtility"] -->|"CreateStmt / AlterTableStmt / DropStmt"| TC["commands/tablecmds.c DDLコマンド"]
    TC -->|"リレーション生成"| HC["catalog/heap.c heap_create_with_catalog"]
    TC -->|"カタログ変更"| CT[("pg_class / pg_attribute などのシステムカタログ")]
    HC -->|"CatalogTupleInsert"| CT
    TC -->|"インデックス作成・再構築"| IX["catalog/index.c"]
    TC -->|"パーティション境界"| PT["catalog/partition.c"]
    TC -->|"実ファイルの作成・削除"| SM["ストレージ層 smgr"]
    CT -->|"キャッシュ無効化"| INV["共有インバリデーション"]
    INV -->|"エントリ破棄"| RC["utils/cache/relcache.c relcache"]
    CT -->|"初回参照時に読み込み"| RC
    RC -->|"RelationData"| EX["エグゼキュータ / アクセスメソッド"]
```

## データフロー

`CREATE TABLE` を例にした主要な経路です。

1. `src/backend/tcop/utility.c:ProcessUtility` が `CreateStmt` を受け取り、`src/backend/commands/tablecmds.c:DefineRelation` を呼びます。
2. `DefineRelation` は名前空間・所有者・テーブル空間を解決し、列定義から `TupleDesc` を組み立て、`src/backend/catalog/heap.c:heap_create_with_catalog` にリレーション生成を委譲します。
3. `heap_create_with_catalog` は `pg_class` 行と各列の `pg_attribute` 行を `src/backend/catalog/indexing.c:CatalogTupleInsert` で挿入し、必要なら TOAST 表も作ります。新規 OID は `src/backend/catalog/catalog.c:GetNewOidWithIndex`、新規 relfilenumber は `src/backend/catalog/catalog.c:GetNewRelFileNumber` が割り当てます。
4. DDL の実行側は smgr 経由で実ストレージを作成します。カタログ変更はトランザクション内で行われ、コミット時に共有インバリデーションメッセージが他バックエンドへ送られます。
5. 逆方向の読み取りでは、任意のコードが `table_open()` / `src/backend/utils/cache/relcache.c:RelationIdGetRelation` でリレーションを開くと、relcache が `src/backend/utils/cache/relcache.c:RelationBuildDesc` → `src/backend/utils/cache/relcache.c:ScanPgRelation` で `pg_class` 行を読み、`RelationData` を構築してキャッシュします。以後はカタログを再読せずこのエントリを再利用します。
6. `ALTER TABLE` は `src/backend/commands/tablecmds.c:AlterTable` → `src/backend/commands/tablecmds.c:ATController` が3フェーズで処理します。フェーズ1でサブコマンドを走査して作業キューを作り、フェーズ2(`ATRewriteCatalogs`)でカタログを書き換え、フェーズ3(`ATRewriteTables`)で必要に応じてテーブルを走査・書き換えます。サブコマンドの実行順は `AT_PASS_DROP`、`AT_PASS_ALTER_TYPE`、`AT_PASS_ADD_COL` などのパス定数で固定されています。
7. カタログが他トランザクションによって変更されると、無効化を受けて `src/backend/utils/cache/relcache.c:RelationCacheInvalidateEntry` が該当エントリを破棄し、次回参照時に再構築されます。

```mermaid
sequenceDiagram
    participant PU as "ProcessUtility"
    participant TC as "tablecmds DefineRelation"
    participant HC as "heap_create_with_catalog"
    participant CT as "システムカタログ"
    participant RC as "relcache"
    PU->>TC: CreateStmt を渡す
    TC->>HC: TupleDesc と relkind を渡して生成を依頼
    HC->>CT: pg_class 行を CatalogTupleInsert で挿入
    HC->>CT: pg_attribute 行を列ごとに挿入
    HC-->>TC: 新リレーションの OID を返す
    Note over CT,RC: コミット時に無効化が他バックエンドへ伝わる
    RC->>CT: 未キャッシュなら ScanPgRelation で pg_class を読む
    RC->>RC: RelationBuildDesc で RelationData を構築
```

## 共有データ型

このサブシステムの「語彙」は、カタログ側の `FormData_pg_class`
(`pg_class` の1行の形)と、実行時にそれを展開した `RelationData`
(relcache エントリ)の2つです。DDL は前者を書き換え、クエリ処理全体は
後者を読みます。

`pg_class` の定義(`src/include/catalog/pg_class.h:FormData_pg_class`、
先頭部分):

```c
CATALOG(pg_class,1259,RelationRelationId) BKI_BOOTSTRAP BKI_ROWTYPE_OID(83,RelationRelation_Rowtype_Id) BKI_SCHEMA_MACRO
{
	/* oid */
	Oid			oid;

	/* class name */
	NameData	relname;

	/* OID of namespace containing this class */
	Oid			relnamespace BKI_DEFAULT(pg_catalog) BKI_LOOKUP(pg_namespace);

	/* OID of entry in pg_type for relation's implicit row type, if any */
	Oid			reltype BKI_LOOKUP_OPT(pg_type);

	/* OID of entry in pg_type for underlying composite type, if any */
	Oid			reloftype BKI_DEFAULT(0) BKI_LOOKUP_OPT(pg_type);

	/* class owner */
	Oid			relowner BKI_DEFAULT(POSTGRES) BKI_LOOKUP(pg_authid);

	/* access method; 0 if not a table / index */
	Oid			relam BKI_DEFAULT(heap) BKI_LOOKUP_OPT(pg_am);

	/* identifier of physical storage file */
	/* relfilenode == 0 means it is a "mapped" relation, see relmapper.c */
	Oid			relfilenode BKI_DEFAULT(0);

	/* identifier of table space for relation (0 means default for database) */
	Oid			reltablespace BKI_DEFAULT(0) BKI_LOOKUP_OPT(pg_tablespace);

	/* # of blocks (not always up-to-date) */
	int32		relpages BKI_DEFAULT(0);

	/* # of tuples (not always up-to-date; -1 means "unknown") */
	float4		reltuples BKI_DEFAULT(-1);
```

- `oid` がオブジェクトの恒久的な識別子であり、他のカタログ
  (`pg_attribute.attrelid` など)からの参照はすべてこの値を使います。
- `relkind`(`r`=通常表、`i`=インデックス、`p`=パーティション表など、
  上記抜粋の後方にあります)がオブジェクトの種別を決め、DDL と relcache の
  双方がこの値で分岐します。
- `relfilenode` は実ファイルへの対応で、`oid` とは独立に変わり得ます
  (`TRUNCATE` や一部の `ALTER TABLE` で付け替わります)。

relcache エントリ(`src/include/utils/rel.h:RelationData`、先頭部分):

```c
typedef struct RelationData
{
	RelFileLocator rd_locator;	/* relation physical identifier */
	SMgrRelation rd_smgr;		/* cached file handle, or NULL */
	int			rd_refcnt;		/* reference count */
	ProcNumber	rd_backend;		/* owning backend's proc number, if temp rel */
	bool		rd_islocaltemp; /* rel is a temp rel of this session */
	bool		rd_isnailed;	/* rel is nailed in cache */
	bool		rd_isvalid;		/* relcache entry is valid */
	bool		rd_indexvalid;	/* is rd_indexlist valid? (also rd_pkindex and
								 * rd_replidindex) */
	bool		rd_statvalid;	/* is rd_statlist valid? */
```

後方には `rd_rel`(ロードした `Form_pg_class` へのポインタ)、`rd_att`
(列の `TupleDesc`)、`rd_id`(リレーションの OID)、パーティションキーや
インデックス一覧のキャッシュなどが続きます。不変条件として、
`rd_refcnt > 0` のエントリは無効化されても破棄されず、参照カウントが
0 になってから破棄されます。また `pg_class` 自体などブートストラップに
必要なエントリは `rd_isnailed` が真で、キャッシュから追い出されません。

## 主要な設計判断

- **カタログ自体が通常のリレーションである。** 定義の読み書きは通常の
  タプル操作とカタログ用インデックス経由で行われるため、DDL は通常の
  トランザクション・MVCC・WAL の仕組みの上で動作し、ロールバック可能です。
- **読み取りは relcache 経由に一本化されている。** バックエンドは
  `pg_class` を毎回走査せず、`RelationData` をキャッシュし、カタログ変更時は
  共有インバリデーションで古いエントリを破棄する方式です。一貫性は
  「キャッシュ＋無効化」で保たれます。
- **`ALTER TABLE` はパス順にサブコマンドを再編してから実行する。**
  文に書かれた順序どおりではなく、`ATController` が依存関係に沿った
  固定のパス順序で処理するため、複数のサブコマンドを1文にまとめても
  安全に実行できます。
- **OID と relfilenumber は別々に割り当てられる。** OID はオブジェクトの
  論理的な身元で永続しますが、物理ファイル番号は付け替え可能であり、
  この分離が `TRUNCATE` やテーブル書き換えを「新しいファイルへの差し替え」
  として実装することを可能にしています。
- **システムカタログかどうかの判定は固定知識としてコードに埋め込まれている。**
  `src/backend/catalog/catalog.c:IsSystemClass` や
  `src/backend/catalog/catalog.c:IsSharedRelation` が、OID の範囲や
  個別のカタログ OID に基づいて判定します。

Sources:

- `src/backend/catalog/catalog.c`
- `src/backend/catalog/heap.c`
- `src/backend/catalog/indexing.c`
- `src/backend/commands/tablecmds.c`
- `src/backend/tcop/utility.c`
- `src/backend/utils/cache/relcache.c`
- `src/include/catalog/pg_class.h`
- `src/include/utils/rel.h`

<sub>Generated by deepwiki-with-muse from `postgres-wiki` @ `04c657091`</sub>
