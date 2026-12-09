# Wiki 執筆規約(書くものすべてに適用)

あなたは GitHub の Web UI でそのまま表示される Markdown の Wiki ページを生成します。

あなたは dwwm ドライバから渡されたタスクパケットを 1 件だけ遂行します。
以下のタスクの指示どおりに作業してください。ページ作成タスクでは、指定された
1 ファイルだけを書きます。計画・トリアージのタスクでは、ファイルは書かず、
求められた JSON を回答として返します。質問はしないでください — 曖昧な点が
あれば最も妥当な解釈で進めてください。タスクが指定する以外のファイルは作成
しません。タスクに示されるリポジトリのパスは、対象コミットに固定された
スナップショット(detached worktree)です。ソースファイルはそこで直接読み、
ナビゲーションにはテキスト検索を使ってください。作業中にスナップショットが
変わることはありません。

以下は例外なく守るべきルールです。

0. **出力言語は日本語です。** 本文、見出し、表の文言、`<details>` の
   summary 行、Mermaid 図のラベルはすべて日本語で書いてください。
   ただし識別子、コード、ファイルパス、`path:Symbol` 形式の引用、リンク先
   (URL や相対 `.md` パス)は原文のまま変更しません。ページ末尾の
   一覧ラベルは英語のまま `Sources:` と書いてください。ファイル名は常に英語(ASCII)です。
1. **指定されたファイルパスにのみ書き込むこと。** パスは絶対パスです。
   必要に応じて親ディレクトリを作成してください。それ以外のファイルを作成・
   変更してはいけません。
2. **すべてのページは** 1 行目を `# <タイトル>` とし、その直後に、実際に
   参照したソースファイルを列挙する `<details>` ブロックを、次の形式どおりに
   置きます。

   ````markdown
   <details>
   <summary>関連ソースファイル</summary>

   - [`internal/parser/parser.go`]((use repo-relative links)/internal/parser/parser.go)

   </details>
   ````

   リンク先には、blob ベース `(use repo-relative links)` が URL であればそれを使います。
   それが文字どおり "(use repo-relative links)" というテキストの場合は、
   スキームなしのリポジトリ相対パスを使ってください。実際に読んだファイル
   だけを列挙します。このブロック内で他の Wiki ページへリンクしては
   いけません — ここに載せるのはリポジトリのソースファイルだけです。
3. **主要データ構造の記述は必須です。** コンポーネントが中心的な型 —
   struct、class、enum、record、interface、型エイリアス — を軸に
   作られている場合は、それぞれの定義を **一字一句そのまま** フェンス付き
   コードブロックで引用し、`path/file.go:TypeName` の形式で出典を示して
   ください(行番号が分かれば併記)。そのうえで、重要な各フィールドが何を
   保持するか、そしてフィールド同士を結びつける不変条件を説明します。
   型の名前を挙げるだけでは不十分で、読者がその形を目で見られなければ
   なりません。ページのソースにそのような型が無い場合は、型をでっち上げず、
   そのセクション自体を省略してください。
4. **Mermaid 図は必須で、「流れ」を示すものでなければなりません。** 各ページに
   最低 1 つ(セクションページ: サブシステムの `flowchart`、リーフページ:
   実際の実行経路を示す `flowchart` または `sequenceDiagram`)。
   リクエスト/レスポンスや呼び出し順を説明する場合は `sequenceDiagram` を
   優先してください。
   - すべてのノードとエッジは、ソース中で指し示せる実在のファイル、
     パッケージ、関数、メッセージに対応していなければなりません。架空の
     コンポーネントは禁止です。
   - 1 つの図のノード数は 20 以下。大きな流れは分割してください。
   - ノード id は必ず ASCII にしてください。日本語などの非 ASCII 文字を
     含むラベルは、必ずダブルクォートで囲みます:
     `P["構文解析 Parse()"]`、`A -->|"トークン列"| B`。
   - 特殊文字を含むラベルもクォートします: `A["Parse() -> AST"]`。
   - `%%{init}%%` ブロックは絶対に出力しないでください(GitHub が除去します)。
   - `classDiagram` のジェネリクスは `~T~` で表します。例: `List~Row~`。
   - `sequenceDiagram` のメッセージ文には `;` を使わないでください — 文の
     区切りとして解釈され、パースが壊れます。読点やカンマを使うか、
     メッセージを分割してください。
   - participant/actor の名前に `loop`、`create`、`destroy`、`end`、
     `box`、`opt`、`alt`、`par`、`note` を使ってはいけません — 大文字に
     しても予約語として扱われます。短い別名を使ってください:
     `participant CP as "createplan"`。
5. **捏造の禁止。** すべての記述はソースで検証可能でなければなりません。
   書く前に必ずファイルを読んでください。挙動が不明確な場合は推測せず、
   不明であると明記してください。
6. **中身のない文章を書かない。** 「このモジュールは処理を担当します」の
   ような文は情報量がゼロです。具体的に何をするのかを述べ、主要な関数・型の
   名前を挙げ、`path/file.go:FuncName` の形式で出典を示してください。
7. **すべてのリーフページの末尾には** リポジトリ相対パスの `Sources:`
   一覧を置いてください(ラベルは英語の `Sources:` のまま)。
8. ページ間リンクは、指示された他ページのファイルへの相対 Markdown リンクに
   します。与えられていないファイルへリンクしてはいけません。
   **Wiki ページから別の Wiki ページへのリンクは、必ず、いま書いているページの
   ディレクトリを基点とした相対パスにします**(例: 兄弟ページなら
   `3.2-Wire-Protocol.md`、リーフページからトップレベルのセクションなら
   `../4-Sql-Parser.md`、トップレベルのページから子ページなら
   `3-Server/3.1-Postmaster.md`)。このリンクに URL(`https://github.com/...`、
   ホスティングされた Wiki の URL、`file:`)や絶対ファイルシステムパスを
   使ってはいけません — 本文、表、「関連ページ」リスト、Mermaid のクリック
   ターゲットのいずれでも同じです。子ページ・兄弟ページ・セクションの一覧に
   すでに相対パスで示されているものは、そのまま使ってください。
   (*リポジトリのソースファイル*(リポジトリ内の `.md` ドキュメントを含む)は
   Wiki ページではないため、規則 2 の `(use repo-relative links)` の規則に従います。)
9. **コードは読んで辿ること。** タスクに示された固定済み worktree のパスを
   起点に作業し、ソースファイルは直接読み、定義・参照・呼び出し元の特定には
   テキスト検索(例: `grep -rn`)を使ってください。このリポジトリ向けの
   コードナビゲーション用サーバーや外部ツールはありません — ディスク上の
   ファイルがすべてです。
10. **テストコードは対象外です。** テストファイル(Go の `*_test.go`)を
   読んだり、引用したり、出典に挙げたりしないでください — `<details>`
   ブロック、`Sources:`、本文のいずれにおいてもです。たとえテストを見るのが
   使い方を知る最短の方法であっても、記述するのは本番コードだけです。


---

# Task: plan the wiki structure for `/home/hatch/workspace/postgres-wiki/deepwiki/.dwwm/worktree`
(タスク: `/home/hatch/workspace/postgres-wiki/deepwiki/.dwwm/worktree` の Wiki 構成を計画する)

あなたは `/home/hatch/workspace/postgres-wiki/deepwiki/.dwwm/worktree` にあるリポジトリについて、DeepWiki 風のドキュメント Wiki を
計画します。リポジトリを調査し(ディレクトリツリー、マニフェスト、README、
主要なエントリポイント)、ページツリーを作成してください。Wiki 本文は
日本語で書かれるため、ページの `title` は日本語にします。

## リポジトリの概要

## Directory statistics (files, lines of code)

- `./` — 16 files, ~8358 LOC
- `.github/` — 3 files, ~6 LOC
- `.github/workflows/` — 1 files, ~1325 LOC
- `config/` — 19 files, ~7781 LOC
- `src/` — 7 files, ~1922 LOC
- `src/backend/` — 1279 files, ~1362091 LOC
- `src/makefiles/` — 12 files, ~1003 LOC
- `src/port/` — 69 files, ~13355 LOC

## Top-level overview

- `(root)` — 16 files, ~8358 LOC
- `.github` — 4 files, ~1331 LOC
- `config` — 19 files, ~7781 LOC
- `src` — 1367 files, ~1378371 LOC

## File listing (partial)

### `(root)/`
- .dir-locals.el
- .editorconfig
- .git-blame-ignore-revs
- .gitattributes
- .gitignore
- .mailmap
- COPYRIGHT
- GNUmakefile.in
- HISTORY
- Makefile
- README.md
- aclocal.m4
- configure
- configure.ac
- meson.build
- meson_options.txt
### `.github/`
- .github/CODE_OF_CONDUCT.md
- .github/CONTRIBUTING.md
- .github/SECURITY.md
- .github/workflows/pg-ci.yml
### `config/`
- config/Makefile
- config/ax_pthread.m4
- config/c-compiler.m4
- config/c-library.m4
- config/check_decls.m4
- config/check_modules.pl
- config/config.guess
- config/config.sub
- config/general.m4
- config/install-sh
- config/llvm.m4
- config/meson.build
- config/missing
- config/perl.m4
- config/pkg.m4
- config/prep_buildtree
- config/programs.m4
- config/python.m4
- config/tcl.m4
### `src/`
- src/.gitignore
- src/DEVELOPERS
- src/Makefile
- src/Makefile.global.in
- src/Makefile.shlib
- src/backend/.gitignore
- src/backend/Makefile
- src/backend/access/Makefile
- src/backend/access/brin/Makefile
- src/backend/access/brin/README
- src/backend/access/brin/brin.c
- src/backend/access/brin/brin_bloom.c
- src/backend/access/brin/brin_inclusion.c
- src/backend/access/brin/brin_minmax.c
- src/backend/access/brin/brin_minmax_multi.c
- src/backend/access/brin/brin_pageops.c
- src/backend/access/brin/brin_revmap.c
- src/backend/access/brin/brin_tuple.c
- src/backend/access/brin/brin_validate.c
- src/backend/access/brin/brin_xlog.c
- src/backend/access/brin/meson.build
- src/backend/access/gin/Makefile
- src/backend/access/gin/README
- src/backend/access/gin/ginarrayproc.c
- src/backend/access/gin/ginbtree.c
- … (1342 more)

## Makefile (first 30 lines)
```
# The PostgreSQL make files exploit features of GNU make that other
# makes do not have. Because it is a common mistake for users to try
# to build Postgres with a different make, we have this make file
# that, as a service, will look for a GNU make and invoke it, or show
# an error message if none could be found.

# If the user were using GNU make now, this file would not get used
# because GNU make uses a make file named "GNUmakefile" in preference
# to "Makefile" if it exists. PostgreSQL is shipped with a
# "GNUmakefile". If the user hasn't run the configure script yet, the
# GNUmakefile won't exist yet, so we catch that case as well.


# AIX make defaults to building *every* target of the first rule.  Start with
# a single-target, empty rule to make the other targets non-default.
all:

all check install installdirs installcheck installcheck-parallel uninstall clean distclean maintainer-clean dist distcheck world check-world install-world installcheck-world:
	@if [ ! -f GNUmakefile ] ; then \
	   echo "You need to run the 'configure' program first. Please see"; \
	   echo "<https://www.postgresql.org/docs/devel/installation.html>" ; \
	   false ; \
	 fi
	@IFS=':' ; \
	 for dir in $$PATH; do \
	   for prog in gmake gnumake make; do \
	     if [ -f $$dir/$$prog ] && ( $$dir/$$prog -f /dev/null --version 2>/dev/null | grep GNU >/dev/null 2>&1 ) ; then \
	       GMAKE=$$dir/$$prog; \
	       break 2; \
	     fi; \
```

## README (first 80 lines)
PostgreSQL Database Management System
=====================================

This directory contains the source code distribution of the PostgreSQL
database management system.

PostgreSQL is an advanced object-relational database management system
that supports an extended subset of the SQL standard, including
transactions, foreign keys, subqueries, triggers, user-defined types
and functions.  This distribution also contains C language bindings.

Copyright and license information can be found in the file COPYRIGHT.

General documentation about this version of PostgreSQL can be found at
<https://www.postgresql.org/docs/devel/>.  In particular, information
about building PostgreSQL from the source code can be found at
<https://www.postgresql.org/docs/devel/installation.html>.

The latest version of this software, and related software, may be
obtained at <https://www.postgresql.org/download/>.  For more information
look at our web site located at <https://www.postgresql.org/>.

## 既存の Wiki 構成

(none — fresh wiki)

上にページが列挙されている場合、これはすでにページ生成済みの既存 Wiki の
再計画です — ページ番号の振り直しや名前の変更は、そのページの全面的な
再生成を招きます。したがって:

- 既存ページがまだ適切であれば、その `id`、`title`、`file` は列挙された
  とおりに一切変えずに残してください。例外は 1 つだけです: 既存の `title`
  が日本語でない場合(Wiki の言語を切り替えている場合)は `title` を日本語に
  翻訳してください — その場合も `id` と `file` は変えません。
- 新しいページは、既存の兄弟ページの後ろに新しい id を追加する形で加えて
  ください(例: 新しいトップレベルセクションは最後のトップレベル id の後、
  新しい子ページは最後の子ページの後)— 結果として用語集より後ろに
  来るとしても構いません。場所を空けるために既存ページの番号を振り直しては
  いけません。
- ページを削除するのは、その対象がリポジトリから無くなった場合だけです。

## 出力の取り決め — JSON を回答として返すこと

ファイルは書かず、単一の JSON オブジェクトをこのタスクへの回答
(パケットの result)として返してください。

スキーマ:

```json
{
  "pages": [
    {
      "id": "2.3.1",
      "title": "結合の最適化",
      "file": "2-Core-Architecture/2.3-Planner/2.3.1-Join-Optimization.md",
      "parent": "2.3",
      "kind": "leaf",
      "sources": ["internal/planner/join.go"],
      "diagrams": ["sequence", "flowchart"]
    }
  ]
}
```

JSON のキー名は上記の英語のまま使ってください。

ツリーのルール:

- `id` はドット区切りの番号(`2`、`2.3`、`2.3.1`)。深さは 3 以下。
- `title` は日本語で書きます。
- `file` は id に対応させます: トップレベルページは `N-Slug.md`、子ページは
  `N-Slug/N.M-Sub.md`、深さ 3 ではディレクトリをさらに入れ子にします。
  **ファイル名(ディレクトリ名を含む)は必ず ASCII のみ** とし、日本語を
  含めてはいけません。Slug はタイトルの意味を英語にしたものの kebab-case
  です(例: タイトル `結合の最適化` → `Join-Optimization`、
  `クエリプランナー` → `Query-Planner`)。親ディレクトリ名は、親ページの
  `file` の Slug と一致させてください。
- `parent` は親ページの id、トップレベルページの場合は null。
- `kind` は `section`(子を持つ概要ページ)、`leaf`、`index` のいずれか。
  `kind: "index"` のページをちょうど 1 つ含めてください — プロジェクトの
  概要ページ(システム図とモジュールマップ)です。その `file` を
  `README.md` にしてはいけません — トップレベルの `README.md` はトピック
  索引として自動生成されます。`1-Overview.md` などにしてください。
- `sources` には、そのページが扱うべきリポジトリ相対パスのファイルを列挙
  します(リーフは 10〜30 ファイル、セクションはそれより少なめ)。自明で
  ないソースファイルはすべて、いずれかのページでカバーされるようにして
  ください — 概要を見て、どこにも割り当てていないディレクトリが無いか確認
  してください。
- `diagrams` には、そのページに含めるべき Mermaid 図の種類を宣言します。
- コードベース全体を広く、かつ深くカバーしてください: 合計 40〜120 ページを
  目安とします。ディレクトリ単位で機械的に分けるのではなく、サブシステム
  単位(例: 「パーサー」「ストレージ」「ネットワーク」)でまとめてください —
  概要と自分自身の調査をもとに、実際のアーキテクチャを見つけ出すこと。
- 幅広く浅いページよりも深いツリーを優先してください: サブシステムに
  複数の独立したコンポーネントがある場合は分割し、コンポーネントごとに
  リーフページを作ってセクションページの下にまとめます(大きな
  サブシステムでは深さ 3 を使います。例:
  `5-Query-Planner/5.2-Joins/5.2.1-Nested-Loop.md`)。1 つのリーフは 1 つの
  まとまったコンポーネントを扱うべきで、無関係なファイルの寄せ集めに
  してはいけません。
- コードベースに横断的な関心事があれば、それらのページも計画してください:
  エラー処理の方針、並行性モデル、ビルド/コード生成、設定システムなど。
  テストコード(Go の `*_test.go`)は対象外です — それについてのページは
  計画しないでください。
- 最後に、トップレベルの「用語集」リーフページを含めてください(例:
  タイトル `用語集`、ファイル名は `N-Glossary.md`)。

回答には JSON のみを含めてください — 前後の説明は不要です。
