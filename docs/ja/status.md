# 実装状況

[English](../status.md)

最終更新: 2026-12-25

## 対応状況

| 機能                                | 状態      | 対象バージョン |
| ----------------------------------- | --------- | -------------- |
| 開発環境（devcontainer / monorepo） | ✅ 完了   | -              |
| Markdown → 単一 HTML（MVP）         | ✅ 完了   | v0.1           |
| AsciiDoc 対応・混在対応             | ✅ 完了   | v0.2           |
| リンク変換 / 画像埋め込み / Mermaid | ✅ 完了   | v0.3           |
| 検索 / 目次 / watch / serve         | ✅ 完了   | v0.4           |
| PDF 出力                            | ✅ 完了   | v0.5           |
| npm / GitHub Actions                | ✅ 完了   | v0.6           |
| VS Code 拡張                        | ⏸️ 凍結   | v0.7           |
| 高度な機能（検索・テーマ・バイナリ）| ✅ 完了   | v0.8           |
| 検索の仕上げ（仮名畳み込み・キー操作）| ✅ 完了   | v0.9           |
| 言語 / `init` / PDF の仕上げ        | ✅ 完了   | v0.10          |
| 改ページ（マーカー / `pdf.pageBreakLevel`）| ✅ 完了   | v0.11          |
| 仕様の同期 / 診断 / `document`      | ✅ 完了   | v0.11          |
| 入力ルート / route の別名 / AsciiDoc 属性 | ✅ 完了   | v0.12          |
| 出力サイズと予算 / 透かし / 表紙 / 改行 | ✅ 完了   | v0.13          |
| 見出し番号 / 紙の目次               | ✅ 完了   | v0.14          |
| Mermaid ランタイムの表記 / Mermaid 12 / 数式 | ✅ 完了   | v0.15          |
| チェックリスト / 幅の広いアクセント / asciimath / 検索の畳み込み / 図の揃え / 検索のクリアボタン / 表面の列挙 | ✅ 完了   | v0.16 |
| PDF の数式のフォントを 1 つに / KaTeX 0.18 / Mermaid 12.2 | ✅ 完了   | v0.17 |
| 旧版との差分を HTML に              | ✅ 完了   | v0.18          |
| 差分の 1 列の表示と既定の表示       | ✅ 完了   | v0.19          |
| ブロックの中の語と文字の差分        | ✅ 完了   | v0.20          |
| 旧版との差分を PDF に               | ⏸ 保留   | 1.0 の後       |
| `sidebar.exclude` の削除 / 表面の凍結 | 🚧 予定   | 1.0            |

VS Code 拡張は凍結しており、着手予定はない。需要が分からず、リリースと Marketplace の運用が単独
メンテナンス体制に対して重く、拡張と `@monodocs/core` の境界も未決定であるため。理由は
[roadmap.md](roadmap.md) の v0.7 に記録している。代わりに着手した v0.8 と、それに続く v0.9・v0.10・v0.11・v0.12・v0.13・v0.14・v0.15・v0.16 は
いずれもリリース済みである。

旧版との差分の PDF は 1.0 の後に回した（2026-11-16）。HTML で差分が読めるのは表示を切り替えられるから
だが、PDF は切り替えられず、紙のために計画した見せ方はどちらも、かかる手間に見合うほどよく読めない。
`--diff-from` か `--diff-from-dir` を付けた PDF は引き続き `diff/unsupported` で止まる。PDF は、1.0 の
後のマイナーリリースで何も壊さずに足せる。理由は [roadmap.md](roadmap.md) の 7.3.5 に、そのマイル
ストーンは同じ文書の「1.0 の後に回したもの」に記録している。

0.14.0 はリリース済みである——見出し番号（`numbering.sections`）、紙の目次（`pdf.toc`）、数式の実測。
どちらの機能も既存の設定がビルドするものを変えないので、0.13.0 と同じくプレリリースを経ずに出し、公開
パッケージ、リリースバイナリ、それらが生成する HTML は `latest` を動かしたあとに検証した。Windows ホストでの
スクリプト実行と、Windows で人が行う確認は、0.13.0 と同じく 0.14.0 でも未了である。

0.15.0 はリリース済みである。1.0 の前に置く理由は [roadmap.md](roadmap.md) にある。含むのは、
inline の Mermaid ランタイムの表記、mermaid 12、Markdown と AsciiDoc の数式（ビルド時に MathML に描き、
コピー、検索、数式を見るフォント検査を含む）である。既存の文書がビルドするものを変えるものが 2 つある。すべての図を
mermaid 12 が描くことと、GitHub が描く Markdown の 4 つの数式の形、AsciiDoc の latexmath と latexmath を意味する
`stem` が数式として描かれることである。AsciiDoc の asciimath は文字のままだが警告が出るようになり、
`validate --strict` を失敗させる。`math.enabled: false` でどちらも止められる。そのため、まずプレリリース
（`0.15.0-beta.1`）を `next` に出した。プレリリースで確かめたのは、`verify-published.yml` に
よる Linux と Windows での公開パッケージの検証、mermaid 12 でのすべての図の目視、Cambria Math を使う Windows
での数式のフィクスチャの確認で、どれも済んだ。0.15.0 は、CI ガイドをそれに固定して `latest` に出し、公開
パッケージ、リリースバイナリ、それらが生成する HTML は `latest` を動かしたあとに検証した。Windows ホストでの
スクリプト実行と、Windows で人が行う確認の一部は、0.14.0 と同じく未了である。v0.16 は、それらを
0.16.0 について行うことで置き換える。

v0.16 は、これまでのマイルストーンが先送りしたものを片付け、1.0 が凍結するものを列挙する。1.0 には
`sidebar.exclude` の削除と最後の確認が残る（[roadmap.md](roadmap.md)）。0.16.0 はリリースした。
入ったのは、Markdown のタスクリストと同じ形で描く AsciiDoc のチェックリスト、Linux での幅の広い
アクセントの確認、KaTeX で描く asciimath、半角カタカナの畳み込みと送り仮名・英語の語形変化の緩い照合、
`figures.align` と AsciiDoc の `align=`、検索欄のクリアボタン、1 ページにまとめた凍結する表面である。AsciiDoc の
チェックリスト、検索結果、asciimath、図の位置は既存の文書がビルドするものを変えるので、まずプレリリース
（`0.16.0-beta.1`）を `next` に出した。プレリリースで確かめることは済んだ。Linux と Windows での公開
パッケージの検証、プレリリースで組んだサンプルの目視、Cambria Math を使う Windows での幅の広いアクセントの
確認である。0.16.0 は CI ガイドをそれに固定して `latest` に出し、公開パッケージ、リリースバイナリ、
それらが生成する HTML を `latest` を動かしたあとに検証した。Windows ホストのスクリプトは、代わりに
0.17.0 について実行した。Windows で人が行う確認はまだ残っている。

1.0 の前に v0.17 を置く。PDF の数式を、どこでビルドしても 1 つのフォントで組むことと、
セキュリティ勧告の対象から外れるよう KaTeX を 0.18 に、Mermaid を 12.2 に上げることである
（[roadmap.md](roadmap.md)）。0.17.0 はベータを通さず、CI ガイドをそれに固定して `latest` に出した。
`latest` を動かしたあとに、公開パッケージとリリースバイナリを検証し、サンプルと Windows でビルドした
PDF を見て、`next` を 0.17.0 に移した。Windows ホストのスクリプトは通った。ただし、ホストの `PATH` には
Node.js があった。Windows で人が行う確認も済んだ。Edge はダウンロードのときに警告を出したが、ダウンロードした
アセットに Mark of the Web は付いておらず、実行のときには SmartScreen の画面は現れなかった。
0.17.1 は、バージョンを上げる変更の中で CI ガイドをそれに固定し、`latest` に出した。パッチだが、判断のうえで
lightbox の大きさのボタンのための `html.labels` のキーを 2 つ足している（#211）。`latest` を動かしたあとに、
公開パッケージとリリースバイナリを検証し（バイナリの確認は、サンプルの出力を新しい設定ファイルの横で探すよう
直してから通った）、`next` を 0.17.1 に移した。
0.17.2 は、バージョンを上げる変更の中で CI ガイドをそれに固定し、`latest` に出した。パッチだが、判断のうえで
`html.labels` を設定していない `lang: ja` のビルドの UI ラベルを英語にしている（#224）。`latest` を動かしたあとに、
公開パッケージとリリースバイナリを検証し、`next` を 0.17.2 に移した。

v0.18〜v0.20 も 1.0 の前に置く。Git を見ない読み手のために、旧版との差分を書き込んだ HTML を
3 つのリリースで出す。v0.20 に予定した PDF は 1.0 の後に回した。12.4 は 1.x でも許すが、先に入れる。
足すものは 1.0 が凍結する表面であり、それを変えるのは番号の前なら安く、後なら高くつくからである（[roadmap.md](roadmap.md) 7.3、12.4）。
その最初の 0.18.0 は、CI ガイドをそれに固定して `latest` に出した。ベータは通さなかった。`--diff-from` も
`--diff-from-dir` も使わないビルドは何も変わらないからである。#232 の zod の更新もこの版で届く。0.17.2 の
パッケージとバイナリには入っていない。`latest` を動かしたあとに、公開パッケージとリリースバイナリを検証し、
リリースした Linux バイナリが組んだ差分をブラウザで操作して確かめ、Windows で人が行う確認（空白と日本語を含む
パスのリポジトリで `--diff-from` を使って組んだ差分、`serve --open`、Mark of the Web）をし、`next` を 0.18.0 に
移し、デプロイした CI ガイドがそれに固定されていることを確かめた。Windows ホストのスクリプトは通った。ただし、
0.17.0 のときと同じく、ホストの `PATH` には Node.js があった。
0.19.0 は、CI ガイドをそれに固定して `latest` に出した。ベータは通さなかった。差分の 1 列の表示と
`html.diffViewDefault` を足し、`lang: ja` で `Generated by` を除いて日本語の UI ラベルを戻す（23.4）。差分を
出さないビルドは、それ以外には既定のテーマの `app.js` のコメント 1 行のほかは何も変わらない。GitHub Actions
の遅延でリリースのワークフローは 9 分遅れて起動し、その npm のジョブは `npm` 環境の承認を待った。`latest` を
動かしたあとに、公開パッケージとリリースバイナリを検証し、リリースした Linux バイナリが組んだ差分をブラウザで
操作して確かめ、`next` を 0.19.0 に移した。人が Windows で行っていた確認は `verify-published.yml` と
`verify-windows-binary.ps1` の手順にし、Windows のランナーで 0.19.0 に対して走らせた。SmartScreen、
Windows 11 ホストでの実行、生成した HTML の Edge での見え方、スクリーンショットをざっと見ることは人の確認として残る。
0.20.0 は、CI ガイドをそれに固定して `latest` に出した。ベータは通さなかった。変更されたブロックの中を比べる。
段落では語と、中国語と日本語の文字を、コードは行ごとに、表の行はセルごとに比べ、別行立ての数式と図は旧と新をまるごと示す
（7.3.6）。差分を出さないビルドが変わるのは、生成した HTML と PDF のメタデータが示す版のほかは、取り込んだ依存の更新が
変えるところだけである。たとえば、表の検索用テキストはセルと行を区切るようになり（hast-util-to-text 4.0.3）、
Shiki 4.6.0 は一部の言語のコードの色分けを変え、Mermaid 12.3.0 は文書の図を書き直す（持たせるランタイム、
指す CDN のアドレス、事前に描いた図。サンプルのフローチャートは 12.2.0 とピクセル単位で同じと測った）。
`latest` を動かしたあとに、公開パッケージとリリースバイナリを検証し、リリースした Linux バイナリが組んだ差分を
ブラウザで操作して確かめ、変更された日本語と英語の段落を 4 つの表示で読み、`next` を 0.20.0 に移した。
SmartScreen、Windows 11 ホストでの実行、生成した HTML の Edge での見え方、スクリーンショットをざっと見ることは、
0.19.0 と同じく人の確認として残る。

0.20.1 は、`main` に 1.0 の破壊的変更がすでに入っているため、`v0.20.0` タグから作った `release/0.20` から
`latest` に出した。0.20.0 のあとに `main` で直したものを 0.20 系に届ける。修正版の無い picomatch の advisory の
経路を閉じ（ソースのパターンの `(`、`)`、`+` を文字として照合する）、rename 保存のあとも設定の変更を拾い、
`%` を含む route への本文のリンクを直し、文書をコードと突き合わせた。この系列では `sidebar.exclude` はまだ
使え、警告が出る。`latest` を動かしたあとに、公開パッケージとリリースバイナリを検証し、`next` を 0.20.1 に移した。

## 完了条件の達成状況

### v0.1: Markdown 単一 HTML MVP

- [x] `monodocs build ./docs -o ./dist/docs.html` が動作する
- [x] 複数 Markdown ファイルが 1 つの HTML に含まれる
- [x] サイドバーからページ切り替えできる（hash route）
- [x] H1 がタイトルとして使われる（無ければファイル名にフォールバック＋警告）

### v0.2: AsciiDoc 基本対応・混在対応

- [x] `.md` と `.adoc` が混在していてもビルドできる
- [x] AsciiDoc の `= Title` がページタイトルになる
- [x] Markdown / AsciiDoc が同じサイドバーに表示される
- [x] include 用ファイル（`_*` / `partials/**` / `includes/**`）をページ化対象から除外できる
- [x] AsciiDoc の同一文書内 xref を単一 HTML 内リンクに変換する

### v0.3: 実用機能

- [x] Markdown / AsciiDoc 間のリンクを hash route に変換できる（`.md` / `.adoc` / `.html`）
- [x] 画像を data URI として HTML に埋め込める（サイズ上限・超過時の挙動を設定可能）
- [x] Markdown / AsciiDoc の Mermaid を表示できる（`mermaid.mode`: `client` 既定はランタイムを CDN / inline 切替。`pre-render` はビルド時にヘッドレス Chromium で各図を SVG 化して埋め込み、JS 不要・印刷安定・図が少数なら inline より小さい。バンドル版 CLI＝単一 `.cjs` / 単一実行ファイルでは利用不可でパッケージインストール版が必要）
- [x] frontmatter / `:sd-*:` により order・hidden・description を制御できる
- [x] validate でリンク切れ・画像欠落・タイトル欠落を検出できる

### v0.4: HTML ドキュメントサイト機能強化

- [x] HTML 内検索ができる（タイトル・見出し・本文の部分一致。サイドバーの検索ボックス）
- [x] ページ内目次（既定 h2 / h3）が表示される（スクロールに連動して現在地をハイライト。`toc.maxLevel` で最深レベルを 2〜6 に設定可能）
- [x] 前後ページナビゲーションを表示する（hidden ページは除外）
- [x] サイドバーを折りたたみできる（全体トグル＋ディレクトリ単位の開閉。`sidebar.collapseDepth` でこの階層より深いディレクトリを既定で畳める）
- [x] サイドバーのフォルダ名を強制大文字化せず原文のまま表示する。`sidebar.titleTransform.page` / `directory` でページ表示タイトルとフォルダ表示名に別々の変換を適用できる（route は順序のため保持）
- [x] `sidebar.titleFrom: "filename"` で、見出し（H1 / `= Title`）があってもファイル名をページタイトルに使える（明示タイトル frontmatter `title` / `:sd-title:` は常に最優先）。既定は `"heading"`（frontmatter → 見出し → ファイル名）
- [x] `sidebar.flattenSingleChild` でページを 1 つだけ含む（サブフォルダ無し）のフォルダ階層を畳み、唯一のページを親へ繰り上げられる（ドキュメント＋画像を 1 フォルダにまとめた場合の冗長な階層を解消。route は不変で到達性を失わない）
- [x] ダークモードに対応（OS 設定に追従。手動切替は localStorage に保存）
- [x] メインコンテンツを読みやすい既定幅と利用可能な横幅いっぱいの表示で切り替え可能（読者の選択は localStorage に保存し、`html.contentWidthDefault` で初期状態を指定、`html.contentWidthToggle: false` で非表示）
- [x] リンクのない装飾目的以外の本文画像と Mermaid 図をキーボードでも操作できる lightbox で拡大表示（`html.imageLightbox`、既定 true。リンク付き画像と明示的な装飾画像は元の意味を維持し、印刷および PDF では非表示）
- [x] 印刷時に全ページを縦に展開する print 用レイアウト（`@media print`）
- [x] コードブロックを shiki で構文ハイライト（dual theme でダークモード追従。ライトでも本文と見分けやすい背景）
- [x] コードブロックにコピー / 折り返しトグルボタンを表示（ホバー表示。クライアント側で注入）
- [x] `monodocs watch` で入力・設定の変更を監視して再ビルドできる
- [x] `monodocs serve` でローカルプレビューできる（変更検出でライブリロード、`--open` で自動起動）

### v0.5: PDF 出力

- [x] `monodocs build --format pdf -o ./dist/docs.pdf` で単一 HTML を経由して PDF を生成できる（ヘッドレス Chromium。print 用レイアウトで全ページを縦展開）
- [x] `--format both` で HTML と PDF を同時出力できる（`-o` はディレクトリ扱いで `docs.html` / `docs.pdf` を出力）
- [x] client mode の Mermaid を含む場合、全ページを展開して各図の描画完了を待ってから PDF 化する（pre-render 済み SVG はそのまま埋め込み）
- [x] `pdf.pageSize` / `pdf.margin` / `pdf.printBackground` を設定で制御できる（既定 A4・20/15/20/15mm・背景印刷 on）
- [x] PDF 出力時は画像を data URI として埋め込む（配布 PDF は外部の相対画像を参照できないため、`assets.embedImages: false` でも上書きして埋め込み、警告を出す。`onLargeImage: external` で外部化した大きい画像は PDF に含まれない）
- [x] アラート/admonition のアイコンをインライン SVG で埋め込む（CSS mask だと PDF でソフトマスク化され一部ビューアで塗り四角になるため）。print で `.admonition` / 図表 / コードブロック等の途中改ページを回避（`break-inside: avoid`）
- [x] PDF にしおり（アウトライン）を HTML サイドバーと同じ フォルダ→ページ 構造で付与（`pdf.bookmarks`、既定 true）。各ページ位置へ ASCII サロゲート宛先の内部リンクを注入して Chromium に `/Dests` を作らせ、`pdf-lib` で `/Outlines` を構築（Unicode page id でも堅牢。ビューアでしおりパネルを既定表示）
- [x] PDF の本文中のページ間リンクをクリック可能にする（SPA 用 hash route `#/route` は PDF に対応要素が無く飛べないため、`renderPdf` が各 article の `data-route` → 要素 id 対応で `#/route` を `#page-{id}` へ書き換え、Chromium が内部リンク＝GoTo 注釈を生成）。同一ページ内アンカー（脚注・見出し）はそのまま有効
- [x] Puppeteer 起動処理を `pipeline/browser.ts` に共通化し、Mermaid pre-render と PDF で共有（環境エラーは `BrowserSetupError` で fail fast）
- [x] `serve` はプレビュー用途のため、設定が pdf/both でも HTML を配信する（PDF を毎回生成しない。明示 `-o` は尊重）
- [x] バンドル版 CLI（単一 `.cjs` / 単一実行ファイル）では PDF 出力は利用不可（`puppeteer-core` を `external` 化。パッケージインストール版が必要）

### v0.6: 配布・CI 対応

- [x] 生成した HTML と PDF の文書末尾に、リンク付きの monodocs 名と CLI バージョンを既定で表示する（`html.branding: false` でフッターを非表示）
- [x] 公開方針、対応環境、npm package 境界、0.x のサポート方針を定義
- [x] コントリビューション・セキュリティ方針、bug・feature・pull request template を用意
- [x] Linux x64 / Windows x64 の Pull Request CI で format、build、typecheck、test、bundle、dependency audit、license notice を検証
- [x] Linux x64 / Windows x64 の CI で HTML、validate、PDF、Mermaid pre-render を smoke test
- [x] `workspace:*` 依存を含まない allowlist 方式の npm tarball staging を生成
- [x] staged `0.6.0-beta.1` tarball をローカルインストールし HTML、PDF、validate、Mermaid pre-render、serve を smoke test
- [x] Linux x64 / Windows x64 の CI で実際の npm tarball を install・smoke test
- [x] version/tag validation、release approval、OIDC、provenance を備えた GitHub Release 起点の npm publish workflow を準備
- [x] リポジトリの security・branch protection 設定を完了
- [x] npm Trusted Publishing、release approval、provenance、maintainer 2FA を設定
- [x] `next` tag で `0.6.0-beta.1`、続いて `0.6.0-beta.2`（Windows のブラウザ自動検出を追加）を npm へ公開（最初の公開版のため、stable リリースまでは `latest` も同じ版を指す）
- [x] 公開した beta を Linux x64 / Windows x64 で検証（install、HTML / PDF / both / Mermaid pre-render、`PUPPETEER_EXECUTABLE_PATH` なしのブラウザ自動検出、加えて serve / watch / uninstall / README の手動確認）
- [x] stable `0.6.0` を公開・検証
- [x] `validate`、HTML、PDF の GitHub Actions / GitLab CI ワークフローを公式サイトに掲載
      （専用の再利用可能な GitHub Action は公開しない。[roadmap.md](roadmap.md) を参照）

### v0.8: 高度な機能

- [x] 見出し単位のファイル間リンク（`file.md#見出し` / `xref:other.adoc#sec`）をリンク先ページの要素 ID へ解決する
- [x] 検索が複数キーワード（全角空白を含む空白区切り）を受け付け、すべての語を含むページだけを結果に残す
- [x] 検索結果をフィールド別の重み（タイトル > 見出し > 本文）で順位付けし、繰り返し出現と語順一致に上限付きで加点する（同点は文書順）
- [x] 見出しに一致した結果はページ先頭ではなくその見出しへリンクし、ページタイトルの下に見出しを表示する（`toc.maxLevel` より深い見出しは目次に出ないが検索できる）
- [x] タイトル・見出し・抜粋で一致語を強調し、抜粋は異なる語を最も多く含む本文の窓を表示する
- [x] 大文字小文字と全角英数字を畳んで照合する（`ＰＤＦ` と `pdf` が同じ結果になる）
- [x] `html.theme` にカスタムテーマのディレクトリを指定できる（設定ファイル基準で解決）。`template.html` / `style.css` / `app.js` は個別に省略でき、省いた分は既定テーマで補う。必須トークンが欠けたテンプレートはビルドを失敗させ、`watch` / `serve` はテーマディレクトリも監視し、設定でテーマを差し替えたら監視先も追従する
- [x] カスタムサイドバー（`sidebar.mode: custom`）でサイドバーの構造・順序・タイトルを指定でき、同じ並びが前後ナビ・PDF のページ順・初期表示ページにも反映される
- [x] カスタムサイドバーは存在しないパスをエラー、未掲載・`hidden`・重複を警告として報告する（`validate` で確認できる）
- [x] Node.js 無しで動くスタンドアロンバイナリを Linux x64 / Windows x64 向けに GitHub Release へ `.sha256` と、同梱依存・Node.js ランタイムのライセンスをまとめた `-NOTICES.txt` を添えて添付する（macOS 版は公開しない。[roadmap.md](roadmap.md) 8.5 を参照）
- [x] Pull Request CI が Linux x64 / Windows x64 でスタンドアロンバイナリをビルドし、PDF 出力が想定どおり失敗することも含めて smoke test する
- [x] Homebrew / Scoop / winget 対応を決定：行わない（npm とリリースバイナリで対象利用者をカバーできており、リリースごとのマニフェスト同期と審査プロセスに見合わないため。[roadmap.md](roadmap.md) 8.5）
- [x] 幅の広い内容が PDF から消えないようにする（コードブロックの折り返し、URL など分割できない文字列の折り返し、表をスクロール枠ではなく表として組み各ページで見出し行を繰り返す、図を紙幅に収める）
- [x] 狭い画面ではサイドバーを既定で閉じたドロワーにして本文から読み始められるようにし、横スクロールを解消する
- [x] 生成した PDF に文書タイトルと `monodocs v<version>`（Creator / Producer）を記録する
- [x] バイナリで PDF / pre-render が使えないときのメッセージが、Node.js を持たない利用者には実行できないパッケージマネージャのコマンドではなく、npm 版への切り替えを案内する
- [x] `next` tag で `0.8.0-beta.1` を npm へ公開する（0.7.0 は飛ばす。凍結中の VS Code 拡張マイルストーン用に番号を予約したままにするため）
- [x] 公開した beta の npm パッケージを `verify-published.yml` で Linux x64 / Windows x64 検証する（install、HTML、PDF、`PUPPETEER_EXECUTABLE_PATH` 無しのブラウザ自動検出、`--format both`、Mermaid pre-render）
- [x] Linux x64 のリリースバイナリを `.sha256` で照合し、Node.js の無いホストで実行する（validate、自己完結 HTML、カスタムサイドバー、style.css だけのカスタムテーマ、想定どおりの PDF 失敗）
- [x] Windows x64 のリリースバイナリと `serve` / `watch` を手動で確認する（`verify-published.yml` は長時間動作するコマンドを意図的に対象外にしている）。SmartScreen は出なかったが、ダウンロードに `curl.exe` を使ったため Mark of the Web が付いておらず、ドキュメントが留保している警告を試したことにはならない（ブラウザで Releases ページから取得した場合は依然として出得る）。このブラウザ経由の検証は意図的に行わない。バイナリは方針として署名していない（[roadmap.md](roadmap.md) 8.5）ため警告が出ること自体が想定内であり、サイトのドキュメントでも既に注意喚起している。留保は留保のまま残し、コード署名が可能になった時点で再検討する
- [x] stable `0.8.0` を公開・検証し、ドキュメントサイトの CI ガイドのピン留めを更新する（npm の `latest` は provenance 付きの `0.8.0` で、`verify-published.yml` により Linux x64 / Windows x64 で再検証済み。両プラットフォームのバイナリと `.sha256` / `-NOTICES.txt` を Release に添付し、公開された Linux バイナリが修正後のメッセージを出すことも確認した）

### v0.9: 検索の仕上げ

- [x] 検索がカタカナをひらがなへ畳む（U+30A1–U+30F6 ↔ U+3041–U+3096 の 1 対 1 対応で、濁点付きや `ヴ` / `ヵ` / `ヶ` も含む）ため、`インストール` と `いんすとーる` が互いに引ける
- [x] 長音記号 `ー`・ダッシュ類（U+2010–U+2015、U+2212）・全角ハイフンを `-` へ、波ダッシュ `〜` と全角チルダ `～` を `~` へ畳むため、これらの書き分けで結果が分かれない
- [x] 畳み込みは 1 文字 → 1 文字を保つため、ハイライトは元の表記のまま強調される（ひらがなで検索しても結果一覧では `インストール` が強調される）
- [x] 半角カタカナ・送り仮名の揺れ・英語のステミングを、理由とともに対象外として記録した（いずれもトークンの長さが変わり、その場で畳む方式をトークンと原文の位置対応表を持つ方式へ置き換える必要があるため。[roadmap.md](roadmap.md) 22.3 章）
- [x] 結果リストを `↓` / `↑` で辿り（端では反対側へ回り込む）、`Enter` で開ける。未選択のまま `Enter` を押したときは先頭の結果を開く。`Escape` はこれまでどおりクエリを消す
- [x] 選択中もフォーカスは検索欄に残るため、Tab で戻らずにそのまま絞り込みを続けられる。選択位置は ARIA の combobox / listbox の `aria-activedescendant` で伝え、フォーカスリングが入力欄側にあるぶん、選択行には専用の枠線を出す
- [x] マウスとキーボードの現在地が食い違わない（ポインタを合わせた行へ選択も移り、結果を開く経路は両者で同一）。role は `app.js` から付けるため、`template.html` を差し替えたカスタムテーマでも同じ操作ができる
- [x] IME の変換中はキーを IME に渡すため、上下キーでの候補移動と `Enter` での確定がそのまま働き、未確定のクエリで結果が開くことがない
- [x] option の ID は文書が既に持つ ID と突き合わせて決めるため、同じ文字列になる見出しがあっても結果の行がそれを覆い隠してアンカー遷移を壊すことがない
- [x] 結果を開くと、その語を開いた先のページの本文でも（結果一覧と同じ畳み込みで）強調する。検索を開いている間は強調し続けるため、前後ナビや本文中のリンクで移っても一致を見失わない。開く位置は変えない
- [x] クエリを打ち替えるか消せば強調は外れ、本文は同じ構造・同じノード数に戻る。外すのはスクリプトが付けた `<mark>` だけで、判定は class ではなく DOM プロパティで行うため、本文自身の `<mark>`（AsciiDoc の `#強調#`）も、たまたま同じ class を持つ本文も残る。Mermaid のソース・描画済みの図・コードブロックのツールバーには触れず、1 ページあたりの強調数と、その裏の一致収集の両方に上限を置く（[roadmap.md](roadmap.md) 22.5 章）
- [x] 既定出力は `./dist/docs.html`（`--format pdf` は `./dist/docs.pdf`、`--format both` は `-o` に渡したディレクトリの中へ `docs.html` / `docs.pdf`）。monodocs は渡されたページ群を何であれまとめ、それはマニュアルとは限らないため `manual.html` / `manual.pdf` から改名した。既定に依存していた利用者には破壊的変更であり、1.0 より前に行った
- [x] 公開サンプルで検索の成果を試せるようにする（`examples/` の検索ページに、サンプル自身へ入力できるクエリをまとめ、意図的に畳み込まない表記の違いも明示する）
- [x] `next` tag で `0.9.0-beta.1` を npm へ公開する
- [x] 公開した beta の npm パッケージを `verify-published.yml` により Linux x64 / Windows x64 で検証する（install、HTML、PDF、`PUPPETEER_EXECUTABLE_PATH` なしのブラウザ自動検出、`--format both`、Mermaid pre-render）。改名した既定出力が `docs.html` / `docs.pdf` になることを確認した
- [x] Linux x64 のリリースバイナリを `.sha256` で照合して実行する（`validate`、`-o` を省略したビルドが `dist/docs.html` を書くこと、出力に外部アセット参照が無いこと、PDF が想定どおり失敗して npm 版を案内すること）
- [x] Windows x64 のリリースバイナリと、`serve` / `watch` を手で検証する（`verify-published.yml` は長時間動作するコマンドとリリースバイナリを意図的に対象外にしている）。機械的に確認できる部分は [`scripts/verify-windows-binary.ps1`](../../scripts/verify-windows-binary.ps1) に自動化し、公開した資材に対して実機の Windows x64 で実行した（`.sha256` の照合、`validate`、`-o` を省略したビルドが `dist/docs.html` を書くこと、出力に外部アセット参照が無いこと、空白と日本語を含むパスからのビルド、PDF と Mermaid pre-render が npm 版への切り替えを案内して失敗すること、NOTICES、`serve` の SSE によるライブリロード通知・編集が配信ページに届くこと・停止時のポート解放、`watch` の初回ビルドと編集後の再ビルド。16 項目すべて PASS）。スクリプトでは決着しないブラウザでの表示と `serve --open` は手で確認した。v0.8 と同じく Mark of the Web は付いていない（スクリプトは `curl.exe` / `Invoke-WebRequest` で取得するため）ので、ドキュメントが留保している警告は依然として試していない。留保は留保のまま残し、コード署名が可能になった時点で再検討する
- [x] stable `0.9.0` を公開・検証し、公式サイトの CI ガイドの固定バージョンをそれに合わせる

### v0.10: 言語と 1.0 前の積み残し

マイルストーンの定義は [roadmap.md](roadmap.md)。以下はその追跡用。

**CLI・ランタイムのメッセージ**

- [x] `--help`（`configureHelp` / `addHelpText` 経由で届く Commander 生成の `Usage:` / `Options:` / `Commands:` 見出しを含む）と全てのエラー・警告が既定で英語になり、`--lang ja` または `MONODOCS_LANG=ja` で日本語になる。フラグが環境変数に優先し、対応していない値は黙ってフォールバックせず対応する値を挙げて拒否する。`LANG` / `LC_ALL` は意図的に見ない。ビルドログを出力したマシンに依存させないため（[roadmap.md](roadmap.md) 25.6）
- [x] カタログが monodocs 自身の出す全ての文字列を覆い、その外に新しい文字列を足すとテストが落ちる。包まれないまま利用者に届く依存パッケージ由来のメッセージ（Zod のパースエラー、Puppeteer のスタック）は対象外とし、monodocs が既に包んでいるものはその包み側を訳す。境界を文書に書く

**文書の言語と UI ラベル**（[roadmap.md](roadmap.md) 23.4）

- [x] トップレベルの `lang` キーが `<html lang>` と UI ラベルの両方を決め、既定は `en`。文書がある言語を宣言しながら別の言語を表示することが無くなる。これは [architecture.md](architecture.md) と [development.md](development.md) に記録されている「ラベルは英語に統一」の決定を覆すものであり、ロードマップと矛盾したまま残さず両方とも更新する。直書きされていた `<html lang="ja">` に依存していた利用者にはその属性が変わる破壊的変更であり、1.0 より前に行う。ラベルの側は 0.17.2 で覆した（v0.17 の 0.17.2）
- [x] `lang` は構文的に妥当な BCP 47 タグを受理し、そうでない文字列は属性に書かず拒否する。照合は主要言語サブタグに対して大文字小文字を無視する（`en-GB` / `JA` → `en` / `ja`）。表を持たないタグ——照合すべきサブタグを持たない、タグ全体が私用の `x-…` や grandfathered tag を含む——は英語のラベルへフォールバックし、タグを名指ししてビルドごとに一度警告する
- [x] 表の解決と `html.labels` の適用は core が行い、結果を `{{siteDataJson}}` に公開する。`app.js` は自前の写しを持たずそれを消費するので、表と上書きがずれることがない
- [x] `en` / `ja` の表が、列挙されたキー集合を完全に覆う。どちらかに欠けたキーは黙ってフォールバックせずビルドを失敗させる。1.0 が凍結するのでキー集合は設定リファレンスに列挙する。未知の `html.labels` キーは無視されずに拒否される
- [x] ラベル値は行き先ごとにエスケープする。HTML のテキスト、`title` / `aria-label` などの属性値、`siteDataJson` の JSON はそれぞれ扱いが異なり、`<` や引用符を含む値が 3 つとも壊れずに届く
- [x] テーマへの保証を、ひとまとめにせず 4 段階として実装し文書化する。どのテーマも `{{siteDataJson}}` からデータとしてラベルを受け取る／既定の `app.js` は既定テンプレートの DOM hook に適用する／`app.js` を差し替えたテーマは自分で適用する／独自の `template.html` が自前で書いた静的な文字列はそのまま残る。`{{lang}}` は任意トークンなので、`<html lang>` を直書きしたテンプレートは書いたものが残る

**`monodocs init`**（[roadmap.md](roadmap.md) 25.1）

- [x] 編集無しでビルドできる `monodocs.config.yml` と `docs/index.md` を書き出し、どちらかが既にある場合はどちらも書かずに見つけたものを名指しする（最初の 1 つではなく、見つかったすべてを挙げる）。生成する設定は全キーのダンプではなくコメント付きの短い出発点とし、残りは設定リファレンスへのリンクで示す
- [x] 雛形はコメントだけでなく、書き出す `lang` の値までメッセージ言語に従う。最初のページはその言語で書かれた文章だからである。`--lang ja` なら `lang: "ja"` の下に日本語のページを書き出す。ここで既定の `en` を書けば、日本語の文書が英語を宣言した状態で世に出ることになり、それは [roadmap.md](roadmap.md) 23.4 が終わらせるために存在する食い違いそのものである

**フォント検査**（[roadmap.md](roadmap.md) 24.3.3）

- [x] 文書が必要とするフォントが無いマシンでのビルドが、危ういクラスタと、それを収録するフォントの例を組み込みの用字系→例フォント表から挙げて警告する（パッケージ名は挙げない。プラットフォームごとに異なるため）。そのマシンに無いものを必要としない文書では黙っている
- [x] 単位は、コードポイントでも用字系ごとの代表文字でもなく、書記素クラスタと、それが現れる要素の計算後フォントの組である。まずクラスタを測り、クラスタ自体が 1 つの notdef になっていないときにだけ構成コードポイントを測るので、1 つの豆腐になる場合も複数の豆腐へばらける場合も捕まる。構成コードポイントがすべて描けたうえでフォントが合成だけを行わない場合は、理由とともに対象外とした（[roadmap.md](roadmap.md) 24.3.3）。検査は `document.fonts.ready` の後に走る
- [x] 判定は `U+10FFFD` との比較で行い、当たったものをラスタライズで確認する。開発イメージでの実測で、描ける文字と描けない文字を分けられたのはこの 2 つだけだった。存在しない family 名との比較と CDP の `CSS.getPlatformFontsForNode` はいずれも実測して退けた。前者は何に対しても同じ幅を返し、後者は描けない文字に対しても `Liberation Sans:2` を報告するため
- [x] 検査は自身の基準を 2 つの対照——別の面の私用領域コードポイントと非文字——で検証し、どれかが食い違えば指摘を出さずに「この環境では実行できない」と報告する。意味を持たせているのは非文字のほうで、私用領域どうしの一致は「同じに描かれる」ことしか示さず、両方を 1 つのグリフに割り当てたフォントでも成立してしまい、そのとき検査は何も見えないまま文書を通してしまう（[roadmap.md](roadmap.md) 24.3.3）
- [x] 走査が上限（異なるクラスタ×フォントの組 50,000）に達した場合は「問題なし」を返さずそのことを述べる。打ち切られた検査は通過した検査とまったく同じに見えるため
- [x] `mermaid.mode: pre-render` は完成後の HTML ではなく自身の描画コンテキストで測る。埋め込まれた SVG を測り直してもそれを生んだフォント解決を再現できないため（[roadmap.md](roadmap.md) 21.2）。設定を `pdf.fontCheck` ではなくトップレベルの `fontCheck` に置く理由もそこにある
- [x] `fontCheck: warn | error | off` の既定は `warn`。ヒューリスティックの誤検出が既定でビルドを壊せないようにするため。`error` は非ゼロで終了し、それを選ぶ人は誤検出でも CI が止まることを受け入れる
- [x] 測るのは実際に描かれるものだけ。PDF は print エミュレート下で測り、`display: none` と `content-visibility: hidden` の部分木は辿らず、`visibility: hidden` の要素はその要素自身のテキストだけを飛ばす（`visibility` は継承し子孫が戻せるため部分木は辿る）ので、紙に載らないサイドバー・ページ内目次・検索結果から指摘が出ることはない。ルート要素は別途確認する（`TreeWalker` はルートにフィルタを掛けず、`display` は継承しないため）。既定のページ番号フッタはそれ自身の文脈で測り、置き換えたフラグメントは対象外にする（`pdf.margin` の検査と同じ線引き）

**PDF のページ番号**（[roadmap.md](roadmap.md) 24.5）

- [x] 生成した PDF が既定で中央にページ番号を持ち、その形式は翻訳を必要としない。ヘッダーとフッターは Chromium 自身の `pageNumber` / `totalPages` / `title` / `date` / `url` クラスを使う HTML 断片であり（`{{token}}` 構文は無い）、文書のスタイルを一切継承しないので自分でフォントを指定する
- [x] `pdf.header: false` と `pdf.footer: false` は、オプションの省略ではなく明示的に空の断片を渡す。`displayHeaderFooter` が on の状態で何も渡さないと Chromium は自前の日付とタイトルのヘッダーへフォールバックするため。差し替えた断片は上下どちらでも Chromium のクラスで描かれる
- [x] 既定のフッターに足りないマージンは警告する。閾値は選んだ数値ではなくその断片を描いた高さから取る。実測では、Chromium の組み込みテンプレートは 10 mm と 5 mm の間で描かれなくなるが、渡した断片（monodocs が使うのはこちら）は 0 mm でも描かれる。したがって失敗の形は、消えるフッターではなく紙端に貼り付いたフッターである。差し替えた断片は検査対象外であることを明記する。任意の HTML と CSS をマージン値だけからは判定できないため

**公開版が初めて外部で使われて分かったこと**

- [x] 未知のキーは、トップレベルを含めどの深さにあってもビルドを止め、エラーはキーとそれを含むオブジェクトを名指しする（`pdf: Unrecognized key: "footr"`）。検証ライブラリの issue 配列を JSON のまま出したりはしない。v0.10 までは `sidebar` / `pdf` / `html.labels` だけが strict で、綴りの誤りが捕まるかどうかは深さで決まっていた。悪いのは受理されて無視される側である（ファイルは正しく見え、出力を読むまで分からない）（[roadmap.md](roadmap.md) 12.2）
- [x] `sources.exclude` は既定の除外リストを置き換えず追加し、`sources.excludeDefaults: false` は本当に `_` 始まりのファイルまで束ねたいツリーのためにその既定リストを外す。キーは `sidebar.exclude` から移した。一致したファイルはそもそもページにならないのだから、これはサイドバーの設定ではなかった。旧キーも同じ規則（追加）で引き続きビルドでき、移動先を警告で伝える（[roadmap.md](roadmap.md) 12.3）
- [x] 単一ファイルを入力として受け取る（`monodocs build ./docs/plan.md`）。1 ページの文書として読み、リンク・画像・`monodocs.config.yml` の基準はそれを含むディレクトリになる。コマンドラインで名指ししたファイルに除外パターンは適用しない。どのレンダラも扱えない拡張子は、`readdir` まで届いて Node の `ENOTDIR` を素通しするのではなく、扱える拡張子を挙げて拒否する（[roadmap.md](roadmap.md) 25.2）
- [x] 印刷時の表は `table-layout: auto` にし、各列が紙幅の等分ではなく中身なりの幅を取るようにした。セルの `overflow-wrap: anywhere` が表を紙幅に収め続けるので、印刷ブロックが防ごうとしている切り捨ては起きない（[roadmap.md](roadmap.md) 24.3.1）

**版面の密度**（[roadmap.md](roadmap.md) 24.6）

- [x] `pdf.density` がプリセット名（`relaxed` / `normal` / `compact` / `tight`）かオブジェクトを取り、枚数を決める 4 つの値（基準文字サイズ・行送り・見出し上の空き・表のセル余白）を動かす。`examples/ja` のドキュメント一式で、4 つはそれぞれ 56 枚・49 枚・44 枚・40 枚になる。それまで唯一の手段だった `pdf.margin` は、A4 の事業書類を実用範囲の全域で 9 枚のままに置いていた
- [x] オブジェクト形式は `base`（既定 `normal`）が指すプリセットを土台にし、名指しした値だけを差し替える。1 つ変えるために残りを書き写す必要が無く、プリセットを後で調整しても取り残されない。ラベルの表に `html.labels` が重なるのと同じ解決順である
- [x] 既定は画面向けではなく紙向けに組む。`relaxed` と既定はどちらも本文 16px で、両者の 56 枚と 49 枚の差は行送り・見出し上の空き・セル余白だけから出ている。最初の版の `compact` が文字を 13.5px に落として買っていたのと同じ枚数である。文字の大きさが動くのは既定より下だけで、段の幅は `pdf.margin` が残した幅なので、文字を小さくすることは行を長くすることでもあるからである（A4 の既定余白で 16px なら 1 行およそ 42 字、12px では 56 字）
- [x] `relaxed` は画面の設定に名前を付けたものであり、それが既定を動かせるようにした。以前は 2 つが同じ 1 行で、どちらか一方だけを変えられなかった。書き出されるのは画面（既定のプリセットではなく別に置いた定数）と異なる値だけなので、`relaxed` は規則を 1 つも出力せず、既定も文字サイズを出力しない。ブラウザから HTML を印刷する読者の基準文字サイズはそのまま残る
- [x] 公式サイトは 4 つを説明せずに見せる。言語ごとの短い原稿を `site/samples/density/` に置き、密度以外を変えずに 4 回組んで PDF として公開し、その 1 ページ目自身を隣のサムネイルにする
- [x] Puppeteer の `page.pdf({ scale })` ではなくプリセットにした。scale は組み上がったページを小さく写し取るだけで、行分割も列幅も元の大きさで決まったままだが、密度は読まれる大きさそのもので組む。表の多い書類ではそこが効く
- [x] 値は「数値と単位」であることを検証する（`calc(...)` や `;` を含む値は拒否）。設定の境界と、それ自体が公開の入口である `renderSingleHtml` の両方で行う。measure も任意 CSS の口も持たない。段の幅は `pdf.margin` のものであり、閉じたキー集合こそ 1.0 で凍結できるものだから

**決定とドキュメント**

- [x] Docker を提供しない配布形態として、Homebrew / Scoop / winget を決着させたのと同じリリースごとの保守コストの論法とともに記録する（[roadmap.md](roadmap.md) 8.3）。`Dockerfile.dev` は影響を受けない
- [x] ドキュメントサイト（コマンド・設定・CI ガイド）とその日本語ミラーを更新する。上記の項目はどれもサイトが記述している内容を変えるため
- [x] `verify-published.yml` が、PDF が生成されたことだけでなく、新しい表面を実行して確かめる。メッセージの言語（既定は英語、フラグと `MONODOCS_LANG` で日本語、フラグが環境変数に優先、未対応の値は対応する値を挙げて拒否）、`init`（雛形が編集なしでビルドできること、2 回目は書かずに見つけたものを名指しすること、`--lang ja` が `lang: "ja"` を書くこと）、ページ番号が実際に紙に描かれていること（[`scripts/assert-pdf-page-numbers.mjs`](../../scripts/assert-pdf-page-numbers.mjs) が各フォントの `ToUnicode` から数字を読み戻す。既定フッタでは在ること、`pdf.footer: false` では無いことの両方）、そしてどのフォントも収録しない文字をフォント検査が報告すること。0.10 を必要とする手順はインストールされたバージョンで切り替えるので、0.9 の検証も従来どおり行える

**リリース**

- [x] `next` tag で `0.10.0-beta.1` を npm へ公開し、`verify-published.yml` により Linux x64 / Windows x64 で検証する
- [x] リリースバイナリを両プラットフォームの `verify-release-binaries.yml` で検証し、加えて Node.js の無い Linux x64 ホストで [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) を実行する。バイナリ配布が主張しているのはまさにその環境であり、このリポジトリのどの CI ジョブも用意できないものである（[maintenance.md](maintenance.md)）。16 項目すべてが PASS: `.sha256` による資産の検証、CLI の表面、`validate`、`-o` を省いたビルドが `dist/docs.html` を書くこと、外部参照を持たない HTML、空白を含むパスからのビルド、PDF と Mermaid の pre-render が npm 版への切り替えを案内して失敗すること、NOTICES、そして長時間動作する `serve` / `watch`（SSE によるライブリロードの配信と、サブディレクトリの編集からの再ビルドを含む）
- [ ] Windows x64 のリリースバイナリを、Node.js の無いホストで [`scripts/verify-windows-binary.ps1`](../../scripts/verify-windows-binary.ps1) により手動で検証する。あわせて両スクリプトが人に委ねている確認を終える: 生成された HTML のブラウザ確認（サイドバー・検索・ダークモード・狭い幅のドロワー）、`serve --open`、Windows の Mark of the Web と SmartScreen
- [x] stable `0.10.0` を公開・検証し、公式サイトの CI ガイドの固定バージョンをそれに合わせる。`v0.10.0` タグから CI で公開して `latest` dist-tag が指し、`verify-published.yml` と `verify-release-binaries.yml` により Linux x64 / Windows x64 で検証済み。サイトの CI ガイドは英日とも `monodocs@0.10.0` を固定する

### v0.11: 改ページと 1.0 の契約

このマイルストーンは [roadmap.md](roadmap.md) が定義し、以下はその追跡である。

**マーカー**（[roadmap.md](roadmap.md) 24.7）

- [x] AsciiDoc の `<<<` が新しい紙を始める。Asciidoctor はすでに `<div class="page-break"></div>` として出力しており、単一 HTML にも届いている。足りないのはそのクラスに一致する規則だけである
- [x] Markdown の `<div class="page-break"></div>` も同じように働く。`<div style="page-break-after: always"></div>` も同じマーカーとして受け、class 形へ正規化する。この綴りは Typora・各種 Markdown→PDF 変換器・MkDocs の PDF プラグイン・ブラウザの印刷がすでに理解するものであり、クラス名も monodocs が決めたものではなく Asciidoctor のものなので、規則 1 本で両形式に効く
- [x] Markdown が raw HTML を得るわけではない。`remark-rehype` の前に mdast の `html` ノードを 2 つの綴り（引用符と ASCII 空白の揺れは設定リファレンスに列挙する。1.0 が凍結するため）と突き合わせ、出力へ届く要素は monodocs が組み立てる（`div` ひとつ、クラスひとつ、子は無し）。入力を出力し直さないので、属性やスクリプトが便乗して入ることはない
- [x] `<DIV>`、`class="page-break foo"`、2 つ目の属性、`<div class="page-break"/>`、タグの間の空白、それ以上を含む `style`、そして引用・リスト項目・表のセル・見出しの中のマーカーは、修復せずに拒否し、他の raw HTML と同じく破棄したままにする。`<script>` が引き続き破棄されることをテストで固定する
- [x] `break-before` ではなく `break-after: page` を使う。実測による。マーカーは空のボックスなので、その手前で改ページするとボックス自身が新しい紙へ移り、1 ページ目の末尾にマーカーがある 2 ページの文書は `break-before` で 3 枚、`break-after` で 2 枚になる。それ以外の場合はどちらでも同じ枚数で、後ろに何も無いマーカーはどちらでも空白の紙を 1 枚残す——それがこのマーカーの求めているものである（[roadmap.md](roadmap.md) 24.7）

**`pdf.pageBreakLevel`**（[roadmap.md](roadmap.md) 24.7）

- [x] `false`（既定）または 2〜6 を取る。数値は新しい紙を始める最も深い見出しレベルで、`2` は h2 だけ、`6` は h2 から h6 まで。h1 が題するファイルはすでに改ページ済みなので h1 は含まない。`"off"` ではなく `false` にするのは、機能を無効化する値として `pdf.header` / `pdf.footer` が既に `false` を使っているからである（`fontCheck: warn | error | off` は動作モードの列挙であり、これはそれではない）
- [x] その見出しより前に描画されるものが何も無いか、あるのがページの h1 だけであるときだけ除外する。「そのページで最初の見出し」は誤った規則である。タイトル・導入文・最初のセクションと続くページでは、そのセクションの前で改ページしなければならない。導入文はタイトルの紙に載るものだからである
- [x] `break-inside: avoid` の付いたブロック——表・図・コードブロック・admonition・引用（[roadmap.md](roadmap.md) 24.3.1）——の中の見出しは対象にしない。「まとめて置け」と「その中で必ず割れ」を Chromium に同時に求めないためである
- [x] 改ページする見出しは post-process で `data-monodocs-pdf-break-before` を付けて示し、規則はその属性 1 つに一致させる。CSS だけのセレクタでは Markdown の平坦な本文と Asciidoctor の `.sect1`〜`.sect5` の入れ子を両方列挙することになり、それでも h1 の無いページや最初の見出しが h3 のページを読み違える。属性に名前空間を付けるのは、カスタムテーマも AsciiDoc の passthrough も見出しに属性を付けられるからである

**規則の置き場所**

- [x] マーカーの規則は core が印刷用スタイルシートに、密度の規則と並べて書き出し、`#content` と `.page` の両方を名指す。`style.css` の差し替えで構文機能が消えないようにするためである（[roadmap.md](roadmap.md) 24.6）
- [x] 見出しの規則も同じ形で書き出す
- [x] 既定の `false` では見出しの規則を 1 つも出力せず、どちらの規則も画面用スタイルシートへは漏れない

**推測せず実測するもの**

- [x] マーカーの直後に改ページ対象の見出しが来ても、その間に空白の紙は生じない。実測: Chromium は隣接する 2 つの強制改ページを畳まない（マーカーを 2 つ続けると間に紙が 1 枚できる）。したがって post-process は、直前の描画内容がマーカーである見出しには印を付けない
- [x] 紙の先頭に来た見出しの上の空きを `pdf.density` と突き合わせて実測した。Chromium は強制改ページを越えて余白を残し、同じ文書で `relaxed` は `normal` より見出しが 15.8pt 下がる。したがって規則で `margin-top: 0` にする（密度の規則が書くのと同じプロパティ）。紙に届く値は推測で決めないという [roadmap.md](roadmap.md) 24.6 の基準である

**計測中に見つかったもの**（[roadmap.md](roadmap.md) 24.3.4）

- [x] 1 枚に収まる文書が 1 枚で出る。以前は 2 枚になり、2 枚目はページ番号だけの空白だった。画面を埋めるための `html, body { height: 100% }` と `#app { min-height: 100vh }` が、`pdf.bookmarks` の差し込む宛先アンカーと紙の上で出会うためである。実測では、印刷時にどちらか一方を解除しても 2 枚のままで、両方を解除して初めて 1 枚になる。49 枚の文書は枚数が変わらず、これが「空白の紙が減った」のであって「内容が消えた」のではないことを示す

**テストとドキュメント**

- [x] PDF の検証は、生成した PDF から読み取った枚数で行う（密度のテストが既に採っている形）。`h1 → h2 → 本文 → h2` を `pageBreakLevel: 2` で組むとちょうど 2 枚になり、1 枚なら機能が死んでいること、3 枚なら先頭見出しの規則が誤っていることが同時に分かる。同じ文書を既定で組むと 1 枚になる。両形式について確認する
- [x] [syntax.md](syntax.md) の「Markdown の raw HTML は例外なく破棄する」という記述を改め、改ページの 2 綴りだけを制御構文として認識し正規化すること、入力そのものは出力へ届かないことを書く。[architecture.md](architecture.md) にも同じ境界を記録する
- [x] 公式サイトの設定リファレンスが、マーカーとキーを日本語ミラーとともに記載し、[testing.md](testing.md) が新しいテストを載せる。サイトに記法のページは無く、その仕様はリポジトリの [syntax.md](syntax.md) が持つ（上で更新済み）

**仕様がコードの言うことを言う**（[roadmap.md](roadmap.md) 12.1）

- [x] [roadmap.md](roadmap.md) 12.1 の YAML を取り出して `loadConfig` に通すテストがあり、存在しないツールを説明した例はそこで落ちる。実際にずれていた——`sources.markdown.enabled` / `gfm` / `frontmatter`、`sources.asciidoc.enabled` / `safeMode` / `attributes`、`sidebar.collapsible`、`html.selfContained` / `routeMode` / `darkMode`、`pdf.enabled`、`search.enabled` の 12 個はスキーマに無く、[roadmap.md](roadmap.md) 12.2 が全オブジェクトを strict にした以上、このプロジェクト自身の例を写すと `Unrecognized key` になる
- [x] そもそも設定できなかった 2 つの挙動が、キーのあった場所でそう述べる。GFM と frontmatter は常時有効、Asciidoctor の safe mode と base ディレクトリは固定である
- [x] [architecture.md](architecture.md) が、別ファイルのアンカーについてコードが持つ挙動——対象ページの接頭辞付き要素 ID へ解決し、存在しなければ警告してページ先頭へ落とす——を述べる。以前の「アンカーを除去して警告する」ではない。[syntax.md](syntax.md) は既にそう書いており、両者が一致する
- [x] v0.11 のチェックが全部埋まったあとも planned と言い続けている、この表を直す

**1.0 が凍結するもの**（[roadmap.md](roadmap.md) 12.4）

- [x] 約束を書き下す。1.x のリリースは、1.0 が受理した設定キー・コマンド・オプション・記法を削除も改名も再定義もしない。既定値の変更はメジャーのみ。新しい任意キー・コマンド・オプション・既存の文書には現れ得ない記法の追加はマイナーで許される
- [x] 約束しないことも書き下す。翻訳され書き直される警告の文言は凍結しない。バージョン間のバイト同一も約束しない——約束するのは、同じ入力・同じ設定・同じバージョンなら同じバイト列になることだけである
- [x] 機械可読な形式は自身のスキーマバージョンを持ち、利用側が固定するのはそれである
- [x] 非推奨化は `sidebar.exclude` が既に従っている形を取る。古い綴りは動き続け、警告し、置き換え先を名指し、削除は早くても次のメジャーである

**診断**（[roadmap.md](roadmap.md) 27.3）

- [x] すべてのエラーと警告が安定した `code` を持ち、パイプラインが知っている場合は `path` と位置を持つ。`formatSourceRef` は既にファイルと位置を散文に組み立てており、位置は存在していて出口で潰されている
- [x] コード無しで診断を足したらテストが落ちる
- [x] メッセージカタログとコード集合は別物のままにする。メッセージキーは文言を選び、コードは所見を識別する。2 つのメッセージが 1 つのコードを共有してよく、コードを持たないメッセージがあってよい

**`validate`**（[roadmap.md](roadmap.md) 25.5）

- [x] `monodocs validate --format json` が、スキーマバージョンと診断の配列を持つオブジェクトを標準出力にそれだけ出す。人間向けの出力は、警告だけだった実行に付くサマリ 1 行を除いて変わらない
- [x] エラーはコマンドを失敗させ、警告はさせない。`--strict` を付けると警告でも失敗する。終了コードは報告が公開する severity に従うので、マイナーリリースで足した検査がそれ自体で緑のジョブを赤にすることはない（[roadmap.md](roadmap.md) 25.5）。既定の変更はメジャーでしか行わないため、1.0 より前に反転させた
- [x] 見出しレベルの飛び（`h2` の次が `h4`）を報告する
- [x] `alt` 属性の無い画像を報告し、明示的な空の `alt=""` は報告しない。後半をテストが主張する。それが装飾画像を示す書き方だからである
- [x] 既にビルド時に警告している、解決できない別ファイルのアンカーが、コード付きの診断として現れる
- [x] 外部リンクは検査せず、孤立ページも報告しない。それぞれ理由を記録する（[roadmap.md](roadmap.md) 25.5）

**文書のメタデータ**（[roadmap.md](roadmap.md) 13.5）

- [x] `document.version` / `date` / `authors` が、既に書いている `setTitle` の隣で PDF の Author / Subject / Keywords へ、そして HTML・PDF 双方の branding フッタへ届く
- [x] ビルドは自前の日付を埋め込まない。同じ入力を 2 回ビルドすると HTML は同一のバイト列になり、それをテストが主張する。PDF はその外である（実測）。Chromium が自分の作成日時と更新日時を書き、monodocs は日付を足しもせず、それを削りもしない（[roadmap.md](roadmap.md) 12.4）
- [x] `title` は `document` へ移さずトップレベルに残る

**ドキュメント**

- [x] 公式サイトの設定リファレンスと日本語ミラーが `document` と JSON 出力を載せ、[testing.md](testing.md) が新しいテストを列挙する

**リリース**

- [x] `next` tag で `0.11.0-beta.1` を npm へ公開し、`verify-published.yml` により Linux x64 / Windows x64 で検証する。0.11 を必要とする手順はインストールされたバージョンで切り替え、0.10 の検証も従来どおり行えるようにする。`v0.11.0-beta.1` タグから CI で provenance 付きで公開し、実行ログの `SUPPORTS_V011: true` が示すとおり、診断 JSON・終了コード・`document`・HTML のバイト再現性を、レジストリからインストールしたパッケージに対して両プラットフォームで確認した
- [x] リリースバイナリを両プラットフォームの `verify-release-binaries.yml` で検証した。各 16 項目が PASS し、`.sha256` による資産の検証と、長時間動作する `serve` / `watch` を含む
- [x] Node.js の無い実機で両方のスクリプトを実行した。バイナリ配布が主張しているのはまさにその環境であり、このリポジトリのどの CI ジョブも用意できないものである（[maintenance.md](maintenance.md)）。公開済みの `v0.11.0-beta.1` の資産に対して [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) と [`scripts/verify-windows-binary.ps1`](../../scripts/verify-windows-binary.ps1) がそれぞれ 16 項目すべて PASS。Windows では空白と日本語を含むパスからのビルドも含む
- [x] 生成 HTML のブラウザ確認を、目視ではなく操作して行った。Linux のリリースバイナリが出力した成果物を Chromium で開き、12 項目を確認した——サイドバーの描画と遷移、前後ナビ、検索が結果を返し開いたページで本文をハイライトすること、`Escape` で検索が消えてツリーが戻ること、ダークモード、375px でドロワーがトグルから開きリンク追従で閉じること。その成果物のフッタは `monodocs v0.11.0-beta.1` であり、ローカルビルドではなく検証対象のリリースそのものである
- [ ] 人にしか答えられない部分（Windows）: 生成 HTML が Edge でどう見えるか（とりわけ日本語）、`serve --open` が既定のブラウザを起動すること、スクリプト経由ではなくブラウザで取得した資産に対する Mark of the Web と SmartScreen。バイナリは方針として未署名なので（[roadmap.md](roadmap.md) 8.5）警告が出るのが想定どおりである。v0.8 と v0.10 も同じ留保を残している
- [x] stable `0.11.0` を公開・検証し、公式サイトの CI ガイドの固定バージョンを英日とも `0.11.0` に合わせた。`v0.11.0` タグから CI で provenance 付きで公開し、`latest` dist-tag が指す。`verify-published.yml` と `verify-release-binaries.yml` により Linux x64 / Windows x64 で検証済みで、CI ガイドは `monodocs@0.11.0` を固定する

### v0.12: 入力と route

[roadmap.md](roadmap.md) がこのマイルストーンを定義し、以下がそれを追跡する。

**入力のルート**（[roadmap.md](roadmap.md) 12.5）

- [x] `root: .` と `sources.include: ["README.md", "docs/**"]` が、リポジトリが実際に取っている形のまま 1 つの文書を組み、画像・リンク・`monodocs.config.yml` を `root` から解決する。route は `root` からの相対パスで作るので、そうした文書では `docs/index.md` は `/` ではなく `/docs` になる
- [x] `sources.exclude` は最後に差し引く。下書きを除くパターンが、それを含む include に打ち消されない。組み込みの除外リストも引き続き効く
- [x] どちらのキーも無い設定は今日とまったく同じに振る舞い、この変更の前に存在していた 531 件のテストが 1 つも変えずに通る。`rootDir` は入力ディレクトリへ、単一ファイル入力ならそれを含むディレクトリへ解決される
- [x] `input` は改名も非推奨化もしない。両方書けるのは同じディレクトリを指すときだけで、これは「`root` の外ならエラー」より厳しい。`root` の内側を指す `input` は、include を長く書き下したものか、姿を変えた 2 つ目のルートのどちらかでしかないからである（[roadmap.md](roadmap.md) 12.5）。規則はコマンドラインにも及ぶので、`root: "."` に対する `monodocs build ./docs` はどちらかを選ばずに止まる
- [x] どの include パターンも届かないディレクトリは走査しない。`root: "."` のリポジトリで、`node_modules` に何も無いと判断するためにその中まで降りることはない。読めないディレクトリを置き、走査すれば失敗することで主張している
- [x] CLI には可変長の入力リストを足さない。コマンドラインに 2 つのパスを並べれば、設定ファイルの場所・route の基準・画像を読んでよいディレクトリに答えなければならない（[roadmap.md](roadmap.md) 25.2）

**route の別名**（[roadmap.md](roadmap.md) 15.5）

- [x] frontmatter の `aliases:` と AsciiDoc の `:sd-aliases:` により、古い hash route がページを描画し、hash が現在の route に置き換わる。アドレスバーには次回も生きているリンクが残る。置換は `replaceState` で行うので、死んだ別名が戻るボタンの停留所にならない
- [x] アンカーは置換をまたいで残る。アンカーはパスではなく見出しに属するからである。ルーターは別名に限らずすべての route で hash を route とアンカーに分けるようになったので、`#/route#heading` は先頭ページへ落ちるのではなく見出しに着く
- [x] 2 つのページが 1 つの別名を主張したらエラー。実在の route と衝突したら警告して実在の route が勝つ。判定の前に別名は正規化される——先頭のスラッシュ、拡張子の除去、`index` はディレクトリ。隠蔽の判定が先なので、実在の route でもある別名を 2 ページが主張した場合は警告 2 件でエラーにはならない。どちらも落ちたあとには曖昧なものが残らないからである
- [x] 別名はサイドバーにも検索索引にも前後ナビゲーションにも届かない。`hidden` なページも別名を保つ。誰かが既に持っているリンクはナビゲーションではないからである
- [x] クライアントは、どのページにも当たらなかった hash のときだけ対応表を引く。したがって対応表を手で書き換えた文書でも別名がページを隠すことはなく、引くときは継承されたオブジェクトのプロパティを別名と誤認しない
- [x] リポジトリの履歴から別名を生成しない。文書のリンク表が、どのクローンでビルドしたかに依存しないためである

**AsciiDoc の属性と読み込みの境界**（[roadmap.md](roadmap.md) 17.5）

- [x] `sources.asciidoc.attributes` が `sectnums` のような体裁の属性と書き手独自の属性を、ロックではなく**既定値**として設定する。したがって自分で指定した文書が勝つ——Asciidoctor の API の挙動とは逆であり、設定ファイルが意味すべきことである。すべての値には Asciidoctor 自身の soft set の印である末尾の `@` が付く（#110 で実測）
- [x] `allow-uri-read` / `docinfo` / `backend` / `data-uri` / `imagesdir` / `source-highlighter` / `sd-*` は属性名と理由を告げて拒否する。`safe` と `base_dir` はそもそも受理しない。設定ファイルから広げられるサンドボックスは名ばかりだからである。あわせて `docdir` / `docfile` / `docname` / `docfilesuffix` / `outdir` / `showtitle` も受理しない。パスの解決先を決めるか、monodocs がページタイトルと要素 ID を組み立てる元だからである。unset は提供せず、末尾が `@` の値も拒否する
- [x] 実体パスが入力ルートの外へ解決される `include::` と画像を、解決先のパスを示して拒否する。Asciidoctor の safe mode がシンボリックリンクを解決しないため、テストは実際のシンボリックリンクを使う——この検査の前は、リンクされたファイルもリンクされたディレクトリも外部の内容を出力へ持ち込めた。include の検査は include processor の `handles` の中で行う。Asciidoctor 自身の処理が読もうとしているすべての include について展開済みの target とともに呼ばれ、`normalizeSystemPath` で解決するので、safe mode が jail の外のパスを復旧することを推測せずに追随する。属性参照から組み立てた target も覆え、安全なものは `lines` / `tag` / `tags` を保ったまま Asciidoctor へ見送る。見えないのは、他の include processor がこの境界を追い越す場合と、別の場所を読む場合であり、自身の CLI ではどちらも起きない（[roadmap.md](roadmap.md) 17.5）
- [x] [architecture.md](architecture.md) が、safe mode がすることとこの検査がすることを書き分ける。safe mode が外部アクセスを防ぐとは主張しない
- [x] Markdown には変数展開を足さない。理由は [roadmap.md](roadmap.md) 17.5 に記録する——エスケープ、未定義の名前、コードブロック、再帰の決定を背負うテンプレート言語だからである

**リリース**

- [x] `next` tag で `0.12.0-beta.1` を npm へ公開し、`verify-published.yml` により Linux x64 / Windows x64 で検証する。0.12 を必要とする手順はインストールされたバージョンで切り替え、0.11 の検証も従来どおり行えるようにする。`v0.12.0-beta.1` タグから CI で provenance 付きで公開した。実行は `0.12.0-beta.1` をインストールし、ログの `SUPPORTS_V012: true` が示すとおり、入力のルートと `sources.include`、否定パターンの拒否、route の別名、AsciiDoc の属性を、レジストリからインストールしたパッケージに対して両プラットフォームで確認した。include の読み取り境界は Linux だけで走る。Windows ランナーでシンボリックリンクを作るには、ジョブが持たない権限が要るからである（[maintenance.md](maintenance.md)）
- [x] リリースバイナリを両プラットフォームの `verify-release-binaries.yml` で検証した。各 16 項目が PASS する
- [x] Windows 11 のホストで、公開済みの `v0.12.0-beta.1` の資産に対して [`scripts/verify-windows-binary.ps1`](../../scripts/verify-windows-binary.ps1) を実行し、16 項目すべて PASS した。このホストは社内プロキシの内側にあり、プロキシが `127.0.0.1` への要求に代わって応答したため、バイナリに問題が無いのに `serve` の 2 項目が 503 になっていた。#122 でループバックの確認がプロキシを通らないようにし、再実行で 16 項目すべて PASS した
- [ ] Node.js の無い Linux x64 ホストで [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) を実行する。バイナリ配布が主張しているのはまさにその環境であり、このリポジトリのどの CI ジョブも用意できないものである（[maintenance.md](maintenance.md)）。このリリースではそうしたホストを用意できなかった。`PATH` に Node.js がある Linux x64 ホストでは公開済みの `v0.12.0-beta.1` の資産に対して 16 項目すべて PASS し、`verify-release-binaries.yml` も公開のたびにこのスクリプトを走らせるが、どちらもその環境ではない。0.12.0 はこの項目を未了のまま出す
- [x] 生成 HTML のブラウザ確認を、目視ではなく操作して行った。`.sha256` で照合した Linux のリリースバイナリが出力した成果物を Chromium で開き、14 項目を確認した——サイドバーの描画・遷移・現在ページの表示、前後ナビ、検索が結果を返し開いたページで本文をハイライトすること、`Escape` で検索が消えてツリーが戻ること、ダークモードが再読み込みをまたいで残ること、375px でドロワーがトグルから開きリンク追従で閉じること、スクリプトエラーが出ないこと。このマイルストーンで加わったのは 2 項目で、別名がページを描画して hash を書き換えること、別名がアンカーを保つこと——`#/old/setup#guide-install` が `#/guide#guide-install` に着き、見出しまでスクロールする。その成果物のフッタは `monodocs v0.12.0-beta.1` であり、ローカルビルドではなく検証対象のリリースそのものである
- [ ] 人にしか答えられない部分（Windows）: 生成 HTML が Edge でどう見えるか（とりわけ日本語）、`serve --open` が既定のブラウザを起動すること、スクリプト経由ではなくブラウザで取得した資産に対する Mark of the Web と SmartScreen。バイナリは方針として未署名なので（[roadmap.md](roadmap.md) 8.5）警告が出るのが想定どおりである。v0.11 も同じ留保を残している
- [x] stable `0.12.0` を公開・検証し、公式サイトの CI ガイドの固定バージョンを英日とも `0.12.0` に合わせた。`v0.12.0` タグから CI で provenance 付きで公開し、`latest` dist-tag が指す。`verify-published.yml` と `verify-release-binaries.yml` により Linux x64 / Windows x64 で検証済みで、CI ガイドは `monodocs@0.12.0` を固定する。リリースバイナリは各プラットフォームで 16 項目が PASS する。`verify-published.yml` の 1 回目は Linux のブラウザ自動検出の手順で失敗した——`PUPPETEER_EXECUTABLE_PATH` なしで見つけた Chrome が 30 秒以内にエンドポイントを報告しなかった。直前の、同じブラウザをパスで起動する PDF の手順は通っており、失敗したジョブを再実行するとすべての手順が通った。beta の後に入った #120（既定テーマのコードの表示）もこのリリースに載る

### v0.13: 単一ファイルの予算

[roadmap.md](roadmap.md) がこのマイルストーンを定義し、以下がそれを追跡する。

**出力を測る**（[roadmap.md](roadmap.md) 20.5）

- [x] ビルドが出力サイズと内訳——埋め込み画像、inline の Mermaid ランタイム、`siteDataJson`、その他——を出す。内訳の合計がファイルと一致し、それをテストが主張する
- [x] Shiki の行は無い。出力にランタイムを残さない——ハイライトはビルド時に行われる——からである
- [x] 最大の埋め込み画像がサイズとともに名指しされる。内訳は行動されるためにある
- [x] どちらの数字も、ファイルが完成したあとにディスクへ書いたバイト数を測ったものであり、ビルド中の積算見積りではない

**予算**（[roadmap.md](roadmap.md) 20.5）

- [x] `assets.budget: 10MB` が超過時に警告し、`assets.onBudget: error` がビルドを失敗させる。既定が `warn` なのは、キーを足しただけで既に超えているビルドが落ちてはならないからである
- [x] 未設定なら何も変わらず、既存のビルドが警告し始めない
- [x] 画像を再エンコードしないという決定を、理由——CJS バンドルと SEA バイナリが載せられないネイティブ依存、HTML だけのビルドが獲得してはならない Chromium 依存、失う再現性、そして品質・色空間・EXIF の向き・アニメーション・SVG がそれぞれ必要とする規則——とともに記録する。画像が本当に大きすぎる文書への答えは `onLargeImage: external` のままである

**透かし**（[roadmap.md](roadmap.md) 24.10）

- [x] `pdf.watermark: "DRAFT"` が、PDF とブラウザ印刷の全ページで本文の背後に斜めの 1 行を印字し、画面には何も出さない
- [x] 文字列は挿入ではなくエスケープする。マークアップを含む値はその文字列として現れる
- [x] 規則は core が印刷用スタイルシートへ出し、`style.css` を差し替えたテーマでビルドしても残る。テーマが、文書の要求した「社外秘」を消せてはならない
- [x] 画像もページごとの制御もフォント・角度・不透明度のキーも無い。閉じたキー集合について [roadmap.md](roadmap.md) 24.6 が述べた理由による

**表紙**（[roadmap.md](roadmap.md) 24.8）

- [x] `pdf.cover.enabled: true` が、`document` の題名・版・日付・作成者を載せた 1 枚目を作る。書かせるのではなく生成するので、表紙が PDF 自身の文書情報と食い違えない
- [x] 表紙にページ番号は無く、次の紙が 1 になり、PDF のページラベルが印字された番号と一致する。表紙のラベルは UI ラベル `cover` なので、`html.labels` で差し替えられる（0.17.1 までは `lang` にも従った）
- [x] 1 回の描画で 1 枚だけフッタを抑制できるかを実測した。できない。`@page :first { margin: 0 }` を与えた 1 枚目にもフッタは描かれ、`pageNumber` / `totalPages` もその紙を数えた。したがって表紙は帯の無い単独の PDF として描画し、既に完成したバイト列を書き換えている処理の上で、しおりを付ける前に本文の前へ挿入する
- [x] キーは `true | "./cover.md"` ではなくオブジェクトにする。書き手が用意する表紙を後から 2 つ目のフィールドとして足せるようにするためである
- [x] HTML に表紙は付けない

**段落内の改行**（[roadmap.md](roadmap.md) 12.6）

- [x] `sources.lineBreak` が `space`（既定）/ `break` / `join` を取り、`sources.markdown` ではなく `sources` の直下に置かれる。`join` は構文ではなく文字についての規則で両形式に効くため、Markdown にしか届かないキーは混在文書の半分だけを別の読み方にしてしまう
- [x] 既定の `space` が直前のリリースと同じバイトを出す。どちらのレンダラーのパイプラインにも処理を足さず、`examples/ja` の fixture をキーを省いた場合と `space` と書いた場合でビルドし、バイト単位で一致することをテストで確かめる。既定を `lang` から導かない。日本語だと宣言した文書は、Markdown の意味が変わる文書ではない
- [x] GFM のアラートのマーカーを、直後の強制改行とともに取り除く。`break` より先に入れる。`break` のもとでは `> [!NOTE]` の後ろの改行が `<br>` として後処理に届き、マーカーの文字列だけを取り除くとすべてのアラートが空行から始まる。この形は 0.12.0 でもマーカー行の末尾がバックスラッシュかスペース 2 つのときに起きており、3 つそれぞれをテストが確かめる
- [x] `break` が両形式で段落内の改行を `<br>` にする。AsciiDoc では `hardbreaks-option` を `@` サフィックスで soft set するので、`:hardbreaks-option!:` と書いた文書はそれでも勝つ。[roadmap.md](roadmap.md) 17.5 が要求する仕組みであり、このキーがその最初の利用者になる
- [x] `join` が、East Asian Width が F / W / H でどちらもハングルでない文字に挟まれた改行だけを取り除き、それ以外はそのままにし、改行が書き手の引いた行である `pre` と `code` には触れない。範囲は Unicode のデータファイルから生成し、バージョンを記録し、テーブルがそれと一致し続けることをテストが主張する
- [x] `join` が適用する規則を、あるがままに記録する。CSS Text Level 3 §4.1.3 も Level 4 も、空白にするか削除するかを UA 定義のままにしており、F / W / H の規則が規範だったのは 2013 年の Working Draft である。そしてエンジンの実装は割れている——`segment-break-transformation-rules` の 49 件のうち 9 件が Chrome 152 と Safari 26.6 で失敗し、Firefox 154 では 1 件も失敗しない。開発イメージでの実測では、一文一行で書かれた日本語の段落は文と文のあいだに 3.58px の空白を抱えており、`examples/ja` が現に影響を受けている
- [x] どちらの値も、ページのテキストを収集する前に renderer の内側で適用する。`postprocessPages` は `page.text` を作り直さないためである。3 つの値のいずれでも `page.text` と HTML が一致し、検索結果がページに無いテキストを指すことがない
- [x] 検索を値ごとに確かめる。`break` は text ノードを分割するので、結果リストは分割をまたいで一致する一方、本文ハイライト（[roadmap.md](roadmap.md) 22.5）はそこを marking できない。`join` はページのテキストを収集する前に改行を取り除くので、現在 `hast-util-to-text` がその改行を畳んで作っている空白を、インデックスが持たなくなる
- [x] [syntax.md](syntax.md) が「改行」と並べるだけでなく規則を述べる。段落の中の改行は両形式とも行を繋ぐこと、明示的な改行は Markdown では行末スペース 2 つとバックスラッシュ、AsciiDoc では ` +` / `[%hardbreaks]` / `:hardbreaks-option:` であること、Markdown で行末空白を削るエディタでも残るのはバックスラッシュのほうであること。どの書き方も仕様からではなくパイプラインを通して実測した。形式横断の項には、東アジアの文字に挟まれた空白を Firefox は消し Chromium と WebKit は残すので PDF には出ることを記録した
- [x] サイトの設定リファレンスとその日本語ミラーがキーを載せる

**リリース**

- [x] プレリリースを経ず `latest` tag で `0.13.0` を npm へ公開し、`verify-published.yml` により Linux x64 / Windows x64 で検証する。入力は既定の `next` ではなく `dist_tag: 0.13.0` とする——`next` は後述の項目で移すまで 0.12.0 を指しており、0.13 の手順をすべて飛ばしたまま成功してしまう。ログが `verifying monodocs 0.13.0` を示し、0.13 が必要な手順——`sources.lineBreak`、出力サイズの表示と `assets.budget`、`pdf.watermark`、Mermaid の lightbox のマークアップ——が飛ばされずに実行されたことを確かめる。`v0.13.0` タグから CI で provenance 付きで公開し、`latest` dist-tag が付いた。`dist_tag: 0.13.0` での実行はログに `verifying monodocs 0.13.0` を示し、0.13 の 4 つの手順は Linux x64 / Windows x64 の両方で実行されて成功した
- [x] リリースバイナリを両プラットフォームの `verify-release-binaries.yml` で検証する。リリースが起動した実行で、両プラットフォームとも 16 項目が PASS した
- [ ] 公開済みの `v0.13.0` の資産に対し、Windows 11 ホストで [`scripts/verify-windows-binary.ps1`](../../scripts/verify-windows-binary.ps1) を実行する——0.16.0 の確認で置き換える（v0.16）
- [x] Node.js の無い Linux x64 ホストで [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) を実行する（[maintenance.md](maintenance.md)）。Linux x64 ホスト上の、Node.js を入れていない `debian:stable-slim` コンテナで、公開済みの `v0.13.0` の資産に対して実行し、16 項目すべて PASS した。素のホストではなくコンテナだが、この項目が問うている環境——バイナリが自前のランタイム以外を持たない環境——であり、0.12.0 が未了で残した項目をこれで閉じる
- [x] リリースされた Linux バイナリが生成した HTML を、目視ではなく操作して確かめる。このマイルストーンで新たに加わる 2 つ——Mermaid 図が lightbox で開き、閉じると元に戻ること、`sources.lineBreak: join` でビルドした日本語の段落が文と文のあいだに空白なく読めること——を含む。資産を `.sha256` と照合し、最小限の環境で実行して、その出力を Chromium で 13 項目確かめた——サイドバーの表示、ページの移動と現在ページの印、前後ナビ、検索結果と開いたページ内のハイライト、`Escape` による検索欄のクリアと目次の復帰、再読み込み後も保たれるダークモード、375px でトグルから開きリンクの後に閉じるドロワー、別名がページを表示して hash を書き換えること、別名がアンカーを保つこと、フッターの `monodocs v0.13.0`、スクリプトエラーが無いこと、そして新しい 2 つ——Mermaid 図が lightbox で全幅に開き、閉じるとブロックに戻ること、`join` でビルドした `examples/ja` で日本語の文と文のあいだに改行が残らず、書き手が書いた明示的な改行と、英字が続く文の改行は残ること
- [ ] Windows で人にしかできない確認——生成した HTML が Edge でどう見えるか（とりわけ日本語）、透かし入りの PDF を開いて印刷したときの見え方、`serve --open` が既定のブラウザを開くこと、ブラウザでダウンロードした資産に対する Mark of the Web と SmartScreen——0.16.0 の確認で置き換える（v0.16）
- [x] `next` dist-tag を `0.13.0` へ移し、公式サイトの CI ガイドの固定バージョン（英日とも）をそれに合わせる。`next` と `latest` はどちらも `0.13.0` を指し、CI ガイドは `monodocs@0.13.0` を固定している

### v0.14: 紙の版面を仕上げる

[roadmap.md](roadmap.md) がこのマイルストーンを定義し、以下がそれを追跡する。

**見出し番号**（[roadmap.md](roadmap.md) 19.1）

- [x] `numbering.sections: 3` が文書全体を通して見出しに番号を振る。どちらかのレンダラーでファイルごとにではなく、共有の `Page` モデルの上で決める——AsciiDoc の `:sectnums:` はファイルごとに振り直し、Markdown には何も無い
- [x] 番号はサイドバー順に従い、ディレクトリが 1 階層を提供し、`h1` は見出しの番号ではなくページ自身の番号を持つ
- [x] route・page ID・見出し ID は変わらず、それをテストが主張する。並べ替えで変わるアドレスは、これまでにコピーされたすべてのリンクを壊す
- [x] 番号は見出しの中の要素であり、サイドバーとページ内目次に現れ、検索で語に勝たない
- [x] 番号付けが有効なとき、文書内の `:sectnums:` は設定キーを名指して拒否される

**紙の上の目次**（[roadmap.md](roadmap.md) 24.9）

- [x] 目次に載り得るすべての見出しに名前付き destination（`h-{id}`）を付ける。ページには既に `page-{id}` が付いている——実装では、しおりの `mdpdf-{n}` と同じく、行き先ごとに ASCII の `mdtoc-{n}` にした（[roadmap.md](roadmap.md) 24.9）
- [x] `pdf.toc.enabled: true` が、1 回目ではなく実際に渡される PDF から読んだページ番号を持つ目次を印字する
- [x] 差し替え後に destination を読み直し、印字した番号と比較する。食い違えば有限回まで再試行し、収束しない文書は**失敗する**。もっともらしい一覧を出荷しない——だいたい合っているページ番号は、無いより悪い
- [x] プレースホルダは取り得る最大のページ番号の幅を予約し、欄は等幅数字で組む。番号が桁を増やしても、それが指すページを動かせない
- [x] 2 回目の描画のコストを、100 枚規模の文書について Linux と Windows で、CJK テキストと client モードの Mermaid を含めて測り、記録する。`pdf.toc` は既定で off のままにする——Linux（2.13 秒 → 3.06 秒）と GitHub の Windows ランナー（3.88 秒 → 6.09 秒）で測り、[roadmap.md](roadmap.md) 24.9 に記録した
- [x] `pageBreakLevel`・表紙・目次・番号付けをすべて有効にした文書で、4 つが互いに一致する。目次の番号が、その節が始まる紙である
- [x] 走りヘッダは実装しない。2 回描画の機構がそこへ届かない理由——Chromium は `string-set` も `string()` も実装しておらず、自身のヘッダテンプレートは固定のクラスしか差し込まない——を [roadmap.md](roadmap.md) 24.9 が記録する

**数式**（[roadmap.md](roadmap.md) 6.4）

- [x] 実際の数式を並べた見本文書を、出力に JavaScript もスタイルシートも入れない KaTeX の MathML のみの出力で、対応する両プラットフォームの HTML と PDF に組む——Linux で測った。Windows では Linux でビルドした HTML を Edge から印刷した（monodocs 自体は Windows で実行していない）。[roadmap.md](roadmap.md) 6.4 に記録した
- [x] その結果として、数式が 1.x の機能になって記法を公開の場で決めるか、[syntax.md](syntax.md) が、成り立たなくなった依存の議論に代えて実測に基づく制限の理由を記録するか、どちらかになる——1.x の機能とすることに決めた。条件は [roadmap.md](roadmap.md) 6.4 に記録した
- [x] どちらに転んでも、フォント依存はぼかさず明示する。MathML は OpenType MATH フォントで描かれ、フォント欠落の検査（[roadmap.md](roadmap.md) 24.3.3）がそれを対象に加える必要がある

**リリース**

- [x] `0.14.0` をプレリリースなしで npm の `latest` タグに公開し、`verify-published.yml` を `dist_tag: 0.14.0` で実行して Linux x64 と Windows x64 で検証する——既定の `next` ではない。`next` は下で動かすまで 0.13.0 を指しており、0.14 の段をすべて飛ばしたまま通ってしまう。ログが `verifying monodocs 0.14.0` と言い、0.14 で切り替わる段（見出し番号と紙の目次。#150 が追加するので、実行前にマージしておく）が飛ばされずに実行されたことを確かめる。`npm` 環境の承認を経て `v0.14.0` タグから CI で provenance 付きで公開し、`latest` の dist-tag が付いた。`dist_tag: 0.14.0` での実行はログに `verifying monodocs 0.14.0` と出し、0.14 の 2 つの段は Linux x64 と Windows x64 の両方で実行されて通った。`:sectnums:` は `numbering/sectnums` として報告され、紙の目次は両方で Alpha 2、Alpha one 2、Alpha two 4、Beta 5、Beta one 7 と読め、いずれも見出しの載る紙と一致した
- [x] `verify-release-binaries.yml` でリリースバイナリを両プラットフォームで検証する。リリースが起動した実行は、どちらも 16 項目を通過した
- [ ] 公開した `v0.14.0` のアセットに対して、Windows 11 のホストで [`scripts/verify-windows-binary.ps1`](../../scripts/verify-windows-binary.ps1) を実行する——0.16.0 の確認で置き換える（v0.16）
- [x] Node.js の無い Linux x64 ホストで [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) を実行する（[maintenance.md](maintenance.md)）。Linux x64 ホスト上の、Node.js の入っていない `debian:stable-slim` コンテナで、公開した `v0.14.0` のアセットに対して実行し、16 項目すべて通過した。0.13.0 と同じく素のホストではなくコンテナだが、バイナリは自分以外のランタイムを持たず、それがこの項目の対象である
- [x] リリースした Linux バイナリが生成した HTML を、目視ではなく操作して確かめる。このマイルストーンで新しいもの——`numbering.sections` を有効にしたとき、見出し・サイドバー・ページ内目次の番号が一致し、節番号で検索するとその節が開く——を含める。アセットを `.sha256` で確かめ、最小限の環境で `examples/en` を `numbering.sections: 3` でビルドし、出力を Chromium で操作した。20 ページすべてで、サイドバーと h1、本文の h2/h3 とページ内目次の項目が同じ番号を持ち（79 見出し、不一致なし）、`1.1` を検索するとその節が先頭に出て `Enter` で開き、語の検索は結果を返し、前後ナビとダークモードは働き、フッタは `monodocs v0.14.0` と読め、スクリプトエラーは無かった
- [ ] Windows で人にしか答えられないこと。Edge で生成 HTML がどう見えるか（とりわけ日本語）、`pdf.toc` と番号付けを有効にした PDF を開いて印刷し、目次の番号が紙と一致すること、`serve --open` が既定のブラウザを開くこと、ブラウザでダウンロードしたアセットの Mark of the Web と SmartScreen——0.16.0 の確認で置き換える（v0.16）
- [x] `next` の dist-tag を `0.14.0` へ動かす。ドキュメントサイトの CI ガイド（英語・日本語とも）は、サイトがリリースからデプロイされるようになったので、版の変更そのものの中で `monodocs@0.14.0` に固定する。0.14.0 の代わりに修正版を出す場合は、その版の変更で固定し直す。`next` と `latest` はどちらも `0.14.0` を指し、デプロイされた CI ガイドは英語・日本語とも `monodocs@0.14.0` を固定している

### v0.15: Mermaid ランタイムと数式

[roadmap.md](roadmap.md) がこのマイルストーンを定義し、以下の一覧がそれを追跡する。

**inline の Mermaid ランタイムの表記**（[roadmap.md](roadmap.md) 21.3、#134）

- [x] `mermaid.mode: client` と `mermaid.runtime: inline` で図を含む文書をビルドすると、出力 HTML がランタイムの第三者表記をちょうど 1 回持つ。`cdn`、`pre-render`、図を含まない文書では持たない。表記はランタイム自身の `<script>` の先頭にある `/*! */` コメントに入れるので、ランタイムを出力するコードだけが出力する。`build.mermaid-notices.test.ts` が inline、`cdn`、`pre-render`、図を含まない文書を確かめる
- [x] 表記は、`node_modules` が解決するものではなく、ビルド済みの `mermaid.min.js` が含むパッケージとバージョンを挙げ、パッケージからも `embeddedAssets` からも読める。`generate-mermaid-notices.mjs` がランタイムのソースマップを読み（mermaid 11.17.2 では 86 コンポーネント。いくつかのパッケージの 2 つの版と、事前バンドルされたパーサーの中で esbuild が名指す部品を含む）、すべてのライセンスと NOTICE ファイルをその版から、pnpm ストアか integrity を照合した npm の tarball から取る。パッケージ自身のビルド済みファイルの中はソースマップから見えないので、大きなソースやビルド済みのソースを持つコンポーネントは、その版ごとに人が監査する。roughjs は 4 パッケージを、cytoscape は devDependencies の 3 パッケージと出典付きの MIT のコード 4 件（jQuery のイベントオブジェクトを含む）を、venn.js は fmin（BSD-3-Clause）を、パーサー内の vscode-uri は path-browserify を、layout-base は JamaJS（Apache-2.0）のコードを含み、mermaid 自身の src/utils.ts は entity-decode を写し、生成されたパーサーは jison と jison-lex のランタイムを持ち、cytoscape・cytoscape-fcose・layout-base は Babel のヘルパーを、katex は React（Apache-2.0）から改変した 2 関数を、layout-base と mermaid のガントチャートの描画は、それぞれ Stack Overflow の回答から改変した断片を含んでいた。後者 2 件は、投稿日に Stack Overflow が適用していた CC BY-SA の版で帰属を示す。ランタイムのソースのコメントが挙げる URL は、すべて「帰属を示した」か「参照」として記録し、記録の無い URL はどちらのモードでも失敗する。コードの出どころとして帰属を示したものには、khroma の Dart Sass からの移植、cytoscape の 3 件目の Stack Overflow の回答、W3C Software and Document License の全文を添えた WICG の解説文書、ライセンスを示していない出典 4 件（cytoscape と khroma が使う Michael Jackson の色変換、venn.js のラベル折り返しのブログ記事、cytoscape の Inigo Quilez の距離関数）を含む。後者はその旨を書いて帰属を示す。ソースは、大きさ、minify、パス、バンドラーの痕跡で判定し、パーサーの esbuild の区間は 1 つずつ判定する。中身を読めないソースは失敗にする。監査していない版、挙げも説明もされていない実行時の依存、ライセンス文の無いコンポーネントは、どれも生成を失敗させる（fastdom は名指しで README から取る）。`--check` はテストの中でオフラインで動き、一覧がランタイムと食い違うとき、監査を持つ生成スクリプトが表記の生成後に変わったとき、表記が手で書き換えられたときに失敗する。ファイルは生成スクリプトのハッシュと、自身の全文のダイジェストを記録している。同一のライセンス文は 1 つのブロックにまとめ、97 KB（gzip で 12.7 KB）になった。`bundle.mjs` がこのファイルを `embeddedAssets` に埋め込み、そちらを先に読む。差し替えた埋め込みからのビルドをテストが確かめる。npm パッケージとバイナリも同じランタイムを再配布するので、`THIRD-PARTY-NOTICES.txt`（とそれから作るバイナリの `monodocs-NOTICES.txt`）は、`node_modules` の mermaid の依存ツリーをたどる代わりに、この表記を末尾の節として持つ
- [x] 表記はカスタムテーマと `branding: false` でも残り、npm パッケージからのビルドでもスタンドアロンバイナリからのビルドでも入り、どの表記の文面もそれを収めるコメントを閉じられない。コメントは `*/`、`</script`、`<!--` をエスケープし、その結果をテストが構文解析する。`ci:check` のテストは一時的な文書をビルドし、`package:verify` と PR ワークフローのバンドル版 CLI と単一実行ファイルの確認が、`examples/en` のビルドに表記が 1 回だけ現れることを確かめる
- [x] サイズの報告（[roadmap.md](roadmap.md) 20.5）は、表記を inline の Mermaid ランタイムの行に数える。報告がランタイムとして測る文字列の中にあり、それをテストが確かめる
- [x] 表記を入れた状態で、図が実際のブラウザで描かれる。実 Chromium のテストが、ビルドしたファイルから図を描き、ページエラーが無いことを確かめる

**Mermaid 12**（[roadmap.md](roadmap.md) 21.3、#134）

- [x] ELK の対応するソース——`elkjs` のバージョンと、それを生成した ELK のリビジョンとビルド設定——をバージョンとコミットで特定し、取得できることを確かめ、ランタイムの表記と `THIRD-PARTY-NOTICES.txt` に挙げる：`elkjs@0.9.3`。elkjs のタグ 0.9.3（`a8304cf`）で、ELK の master の `9bc93474` から、GWT 2.10.0、EMF for GWT 2.12.4、Guava 31.1-jre、Xtext 2.28.0、そして同じ ELK のツリーにソースがある ELK 自身のメタコンパイラとともにビルドされ、いずれも公開されている。バンドルは ELK のコミットを記録していない。ワーカーが master の `7ca51784` を含むので、リリース v0.9.1 ではない。そこから `9bc93474` までの変更はメタコンパイラだけである。ランタイムの表記はこれと、ELK の著作権表示、GWT が一緒にコンパイルしたもの（Xtext は EPL-2.0、EMF for GWT は EPL-1.0 で全文とソースの入手先つき、その中の Xerces 由来の部分は Apache Software License 1.1 で全文と求められる謝辞つき、Guava と GWT のランタイムは Apache-2.0）を書き、`THIRD-PARTY-NOTICES.txt` は末尾に同じ表記を持つ
- [x] `mermaid` を 12 にし、CDN ランタイムは `inline` と `pre-render` が使うのと同じ完全なバージョンを、`@12` ではなく固定して読み込む：`mermaid@^12.1.0`、CDN の URL は `mermaid@12.1.0`
- [x] 12.0.0 で取った [roadmap.md](roadmap.md) 21.3 の実測——`lodash-es`、サイズ、ELK——を、採用する 12.x の版で測り直して記録する（12.1.0 は `lodash-es` に依存しない）：[roadmap.md](roadmap.md) 21.3 に記録した。ランタイムが含むのは `lodash-es@4.18.1` だけで、無圧縮で 5.49 MB、gzip で 1.57 MB、表記は無圧縮で 153 KB、gzip で 25 KB を加える
- [x] `pnpm audit` が通る。脆弱な `lodash-es` がまだ解決されるなら、範囲を限った override のもとで通す。下限は `>=4.18.0`、コメントは GHSA-r5fr-rjxr-66jc と GHSA-f23m-r3pf-42rh と削除の条件を挙げ、[development.md](development.md) に英語と日本語で書く：`lodash-es` の override 無しで通るので、加えていない
- [x] ビルド済みの `mermaid.min.js` について、ソースマップのファイル一覧ではなく生成されたコードに対して、2 つの勧告が述べる実装を含まないこと、修正版だけを含むこと、またはどのコード経路からも到達しないことを示す：モジュール一覧とパーサーのチャンクのパスコメントは template・unset・omit のモジュールを挙げず、生成された `mermaid.min.js` には `_.template` の文字列リテラル（`templateSettings`、`sourceURL`）が無く、cytoscape が取り込む `lodash@4.17.21` は `debounce`、`memoize` とその補助である
- [x] サイトのライセンスのページ、`README.md`、`README.ja.md`、npm の README のライセンスの記述が、monodocs は MIT であり、同梱の Mermaid ランタイムは EPL-2.0 の `elkjs` を含み、inline ランタイムでビルドした HTML はそれを表記とともに埋め込み、文書の内容は影響を受けない、と書く。あわせて、ランタイムの中のいくつかのコードはライセンスを示していない出典から来ていることも書く
- [x] [roadmap.md](roadmap.md) 21.2 とサイトの設定リファレンスが、mermaid 12 とその inline の実測サイズを書く：表記を含めて gzip で 1.6 MB。21.2 は mermaid 12 を挙げる
- [x] [maintenance.md](maintenance.md) が、ロックファイルの監査はビルド済みバンドルの中を見られないことを書き、公開している見本があるので「`site/` は配布されない」とはもう書かない
- [x] サイトの見本を再生成し、表記を持つことを確かめる。`deploy-site.yml` が `scripts/site-build.sh` を通して、リリースタグからビルドした CLI（`packages/cli/dist/index.js`）で生成する。その CLI はテストが確かめているのと同じランタイムのスクリプトを出力する。リリースのデプロイ後に確かめる——デプロイされた両言語の `sample.html` は `monodocs v0.15.0` で生成され、`mermaid@12.1.0` の表記をちょうど 1 回持つ

**数式**（[roadmap.md](roadmap.md) 6.4）

- [x] v0.14 が測った数式を Markdown と AsciiDoc のフィクスチャとしてコミットし、以下の条件をどのマシンでも確かめられるようにする——`examples/math`。2 つのページは同じ 21 の数式を出し、警告なしにビルドされる（`build.math.test.ts`）
- [x] Markdown のインライン数式と別行立て数式の記法、および AsciiDoc の対応物を公開の場で決め、候補とそれが退けられた理由とともに [roadmap.md](roadmap.md) 6.4 に記録する。[roadmap.md](roadmap.md) 6.4 に表として挙げたお金の書き方は、記法自身の規則によって表の分類どおり（文字は文字のまま、数式は数式）になり、それを記法が従うレンダラに照らして確かめ、既存の文書が含みえて、選んだ記法によって意味が変わる書き方はすべてそこに挙げる。数式を既定で認識するかキーの後ろに置くかを理由とともにそこで決め、`asciimath` をどう扱うかを決めて書く：GitHub の 4 つの書き方（`$...$`、``$`...`$``、`$$...$$`、言語が `math` のフェンス）を GitHub の規則で読む。remark-math はそれを違って読むので、テストが固定する正解は 2026-10-06 に取得した GitHub の出力とする。`$5 and $10`、`$4.50/$5`、`$HOME and $PATH` は文字のまま残り、なお数式になる `Between $5 and 10$` などの形は表にした。`\$` は数式を区切らない（数式の外では `$`、中では TeX の `\$`）。GitHub と意図して食い違う点の 1 つで、GitHub の逃がし方は `<span>$</span>` だけだが、monodocs は生 HTML を捨てる。``$`...`$`` の外に `\$` を含む入力は GitHub に固定しないテストになる。GitHub 自身の `<span>$</span>` も、引き続き `$` を文字のまま残す。取得したのは GitHub のコメントの描き方で、API はファイルについて数式を描かない。AsciiDoc は `latexmath` を常に、`stem` は latexmath を意味するときに描く。既定で有効で、`math.enabled: false` で以前の出力に戻る。`asciimath` は診断を出して文字のまま残し、1.x の変換はキーの後ろに限る。その後、同じ日に取得した 2,782 件の入力で規則を測り、パーサは取得したすべてのケースを、明示した 2 つの食い違い（`\$` と、GitHub が記法を数式の中に書き換える、記法が混ざった `$$` の段落）と、monodocs が捨てる生 HTML を除いて再現する。GitHub と同じく、バックスラッシュのエスケープは数式を読む前に解決され、数式は空白の後に置く必要がある。[roadmap.md](roadmap.md) 6.4 に、候補とそれが退けられた理由、意味が変わる書き方を記録した
- [x] KaTeX のライセンスと、CLI バンドルとスタンドアロンバイナリに対するサイズを、追加する前に確かめて記録する。あわせて、その版を Mermaid ランタイムがすでに内包する KaTeX と揃えるかどうかと、表記がそれをどう挙げるかを記録する：KaTeX 0.16.47、MIT。Mermaid ランタイムが内包する版と同じで、テストが揃っていることを確かめ、`THIRD-PARTY-NOTICES.txt` とランタイムの告知に挙がる。Linux x64 で CLI バンドルと単体バイナリがそれぞれ 0.50 MiB 増える。[roadmap.md](roadmap.md) 6.4 に記録した
- [x] 数式はビルド時に MathML だけに描かれ、出力にスクリプトもスタイルシートも入らない。図も選んだ区切り記号も含まない既存のフィクスチャは以前と同じにビルドされ、それをテストが主張する——Markdown と AsciiDoc で完了（`build.math.test.ts` が `examples/ja` を数式の有効・無効でバイト単位で同じにビルドし、既存のテストは変えずに数式を既定で有効にしたまま通る。取り込んだ時点で `main` と比べると、`examples/ja` と `examples/en` の違いは、検索のハイライトが `MATH` を飛ばすようになったテーマのスクリプトだけで、後に、画面で別行立ての数式に横スクロールを与え、数式の背景を印刷するスタイルシートが加わった）
- [x] `\mathbf`、`\mathbb`、`\mathcal` など、KaTeX が `mathvariant` として書く書体は、その書体と文字に対応する Unicode の数学用英数字があれば、それとして出力される。無いとき（たとえば `\mathit{123}` の斜体の数字）は、黙って書体を失うのではなく、その数式が診断になる。どの書体と文字範囲を変換するかを [roadmap.md](roadmap.md) 6.4 に記録し、変換できる組み合わせ、変換できない組み合わせ、`normal` 以外の `mathvariant` が出力に届かないことを、テストが確かめる——両形式が共有する描画（`sources/mathRender.ts`）で完了し、[roadmap.md](roadmap.md) 6.4 に記録した。AsciiDoc の数式もそこへ届く
- [x] フォント検査が、Chromium が数式に描く文字を測り、`math` に選ばれたフォントが OpenType MATH テーブルを持たないときに報告する。数式のフィクスチャを MATH フォントの無い環境（v0.14 が測ったときの開発用イメージ）でビルドすると報告される——検査は完了した。1 文字の `math-auto` のトークンは MathML Core のイタリックの対応で描かれる文字として測り、描かれる数式が計算するフォントの並びごとに括弧が伸びるかを測って、伸びなければ `font/no-math-table` として報告する。開発用イメージでは数式の文字と MATH テーブルの不在が報告され、Latin Modern Math（CTAN の配布物一式を、テスト用に `app/packages/core/test-fixtures/fonts` に置く）では何も報告されない（`build.fontcheck.test.ts`）。数式のフィクスチャは、開発用イメージでビルドすると両方が報告され（`build.fontcheck.test.ts`）、Latin Modern Math ではどちらも報告されない
- [x] 数式には MATH フォントが要ることを、印刷するマシンと読者のブラウザの両方について、CI ガイドが CJK と絵文字のフォントを書いている場所に、英語と日本語で書く——CI ガイドは CJK と絵文字のフォントと並べて `fonts-lmodern` を入れ、その理由を書いた。設定のページは、`math` の下にこの要件を、`fontCheck` の下にフォント検査が数式の何を測るかを書いた
- [x] 読者が数式から何をコピーし、検索が何を索引するかを設計し、[roadmap.md](roadmap.md) 6.4 に記録し、テストする——設計を [roadmap.md](roadmap.md) 6.4 に記録した。コピーは各数式の書いたとおりのソースを運び（AsciiDoc は、Asciidoctor がその時点で `stem` を解決しているので `latexmath` として）、検索はその TeX を索引し、見出しの ID は Markdown なら TeX から、AsciiDoc なら Asciidoctor が作り、どちらも従来のままになる。実装してテストした：ページのスクリプトが、Markdown でも AsciiDoc でも、数式を含むコピーを自ら書き（選択が途中で始まる・終わる数式は全体を取り、コピーは表示中のページに限り、テキストは各数式のソース、別行立ての数式は独立した行、HTML は MathML を含む）、ページのデータは各数式の TeX とその節を挙げ、数式に一致した検索はその節を開く（`build.math.test.ts`、`build.math-chromium.test.ts`、`app.search.test.ts`）
- [x] KaTeX が解釈できない数式は、KaTeX のエラー表示ではなく、ファイルと数式を名指す診断になる——Markdown は完了（`math/parse-failed`、行を含む。KaTeX が `trust` の後ろに置くコマンドには `math/command-not-allowed`）。AsciiDoc でも完了（Asciidoctor の HTML は行を示せないので、行は付かない）
- [x] 数式のフィクスチャを、MATH フォントを入れた Linux と Windows で HTML と PDF に組み、どちらでも、変数とギリシャ文字に豆腐が無く、`\mathbb` と `\mathbf` が通常の変数と区別でき、伸びる括弧と根号が伸びる。v0.14 が測ったアクセントのずれと `aligned` の隙間は、直すか、受け入れたものとして [roadmap.md](roadmap.md) 6.4 に記録する——Latin Modern Math を入れた Linux では、[roadmap.md](roadmap.md) 6.4 に記録したとおり、豆腐は無く、書体の付いた文字は見分けられ、括弧と根号は伸び、`aligned` の隙間は無くなり、アクセントのずれは受け入れた（`\vec` は KaTeX が書く結合文字の矢印を Latin Modern Math が描く位置、ほかは Chromium がアクセントを文字の箱の中央に置くため）。Cambria Math の Windows で npm の `0.15.0-beta.1` でビルドしたもの：PDF は Cambria Math を埋め込み、文字に豆腐は無く、書体の付いた文字は見分けられ、括弧と根号は伸び、フィクスチャのアクセントはどれも文字の上に来て（`\vec` の矢印は中央、`\bar` は Latin-1 のアクセント）、`aligned` に隙間は無く、`、` で始まる行も無い。HTML は Edge で見た
- [x] [syntax.md](syntax.md) が、英語と日本語で記法を説明する——Markdown と AsciiDoc の形とその規則、出力が何で、何を要するか（MATH フォント）、描かないものを書いた

**リリース**

mermaid 12 では図を含む既存の文書がすべて違うものにビルドされるので、このリリースは 0.13.0 や 0.14.0 と違い、ベータを経る。

- [x] ドキュメントサイトの CI ガイド（英語・日本語とも）は、サイトがリリースからデプロイされるので、`v0.15.0` タグを作る前に、版の変更そのものの中で `monodocs@0.15.0` に固定する——`site/docs/ci.md` と `site/ja/docs/ci.md` の 4 か所ずつを、CLI を 0.15.0 に上げる変更の中で固定した
- [x] `verify-published.yml` に 0.15 のゲートと、ランタイムの表記と数式の段を加え、以下のどれよりも先にマージする——インラインのランタイムの script の中に表記が 1 回あり mermaid 12 を名指すこと、CDN のランタイム・pre-render・図の無いページには無いこと。Markdown と AsciiDoc の 5 つの数式が KaTeX のマークアップもスタイルシートも無い MathML になり、`mathvariant` は `normal` だけ、`\mathbb` はその文字になり、それぞれソースを持ち、`math.enabled: false` では無いこと、PDF が組めること、asciimath が `validate` を失敗させずに `math/asciimath-not-rendered` として報告されること。どちらもマージ前にここでビルドした CLI で走らせた
- [x] `0.15.0-beta.1` を npm の `next` タグに公開し、`verify-published.yml` を `dist_tag: next` で実行して Linux x64 と Windows x64 で検証する。ログが `verifying monodocs 0.15.0-beta.1` と出し、0.15 の段が飛ばされずに実行されたことを確かめる——`npm` 環境を承認したあと `v0.15.0-beta.1` タグで CI から provenance 付きで公開し、`next` を付けた（`latest` は 0.14.0 のまま）。`dist_tag: next` の実行は Linux x64 と Windows x64 で `verifying monodocs 0.15.0-beta.1` を出力し、0.15 の 2 つの段は両方で実行されて通った。PDF のフォント検査は、Linux では MATH テーブルの不在を警告し、MATH テーブルを持つ Cambria Math のある Windows では何も言わなかった。`verify-release-binaries.yml` は両プラットフォームで通った
- [x] ベータの間に、このリポジトリが公開している文書——`examples/en`、`examples/ja`、サイトの見本——をベータでビルドし、mermaid 12 でのすべての図を見る。読めなくなった図は、`0.15.0` を出す前に直すか記録する——ベータで `examples/en` と `examples/ja` をビルドし、それぞれ 3 つの図を Chromium で描いて 0.14.0 と比べた。どれも読める。mermaid 12 は、0.14.0 の薄紫の箱と曲線の代わりに、白地に濃い枠線の箱と直角に曲がる線を描き、横長の処理の流れの図ではラベルの一部を折り返し、SVG の幅が狭くなる（0.14.0 の 2,055px に対して 1,704px）ので、段の幅に縮めると文字が少し大きくなる。図が枠の左に寄ることと、横長の図が段の幅に縮むことは以前と同じ。直すものは無く、見た目の変化はリリースノートに書く。単一ファイルのサイトの見本は同じ examples から作る
- [x] 図の変化とライセンスの変化を書いたリリースノートとともに `0.15.0` を `latest` タグに公開し、`dist_tag: 0.15.0` で同じように検証する——`npm` 環境の承認後に `v0.15.0` タグで CI から provenance 付きで公開し、`latest` を付けた。リリースノートには図の変化とライセンスの変化を書いた。`dist_tag: 0.15.0` の実行は Linux x64 と Windows x64 で `verifying monodocs 0.15.0` を出力し、0.15 の 2 つの段は両方で実行されて通った
- [x] `verify-release-binaries.yml` で `v0.15.0` のリリースバイナリを両プラットフォームで検証する——公開時に走り、Linux x64 と Windows x64 で通った
- [ ] 公開した `v0.15.0` のアセットに対して、Windows 11 のホストで [`scripts/verify-windows-binary.ps1`](../../scripts/verify-windows-binary.ps1) を実行する——0.16.0 の確認で置き換える（v0.16）
- [x] 公開した `v0.15.0` のアセットに対して、Node.js の無い Linux x64 ホストで [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) を実行する（[maintenance.md](maintenance.md)）——Node.js の無い `debian:stable-slim` のコンテナで、公開した `v0.15.0` のアセットに対して実行し、16 項目すべて通った
- [x] リリースした Linux バイナリが生成した HTML を、目視ではなく操作して確かめる。このマイルストーンで新しいもの——mermaid 12 で図が描かれ、ソースに表記があること、MATH フォントで数式が描かれること——を含む——公開したアセットを `.sha256` で確かめ、最小の環境と Node.js 無しで `examples/en` と `examples/math` をビルドし、`fonts-lmodern` を入れた Chromium で出力を操作して 11 項目を確かめた。サイドバーの描画（20 のリンク）、リンクでの移動と現在のページの印、次へ、`mermaid` の検索（結果 4 件、開いたページでのハイライト 4 つ）、`Escape` による検索欄のクリア、再読み込み後のダークモード、375px でのドロワーの開閉、フッターの `monodocs v0.15.0`、スクリプトのエラーが無いこと、そして新しい 2 つ——mermaid 12 で描かれた図とソース中に 1 回の `mermaid@12.1.0` の表記、Latin Modern Math で描かれた 21 の数式（CDP の `getPlatformFontsForNode` で確認。行列の括弧は 3.2em に伸びた）
- [ ] Windows で人にしか答えられないこと。Edge で生成 HTML がどう見えるか（とりわけ日本語と数式）、数式を含む PDF を開いて印刷すること、`serve --open` が既定のブラウザを開くこと、ブラウザでダウンロードしたアセットの Mark of the Web と SmartScreen——一部は済んだ。ベータの間に、数式のフィクスチャの HTML を Edge で見て、数式を含む PDF を開いた（上記）。その印刷、`serve --open`、Mark of the Web と SmartScreen はまだである——0.16.0 の確認で置き換える（v0.16）
- [x] `next` の dist-tag を `0.15.0` へ動かし、デプロイされた CI ガイドが英語・日本語とも `monodocs@0.15.0` に固定されていることを確かめる——`next` と `latest` はどちらも `0.15.0` を指し、デプロイされた CI ガイドは両言語とも 4 か所で `monodocs@0.15.0` に固定されている

### v0.16: 1.0 の前に残っているもの

このマイルストーンは [roadmap.md](roadmap.md) が定義し、以下の一覧で追跡する。

**チェックリストとサンプル文書**（[roadmap.md](roadmap.md) 24.3.3）

- [x] AsciiDoc のチェックリストの各項目が、Markdown のタスクリストの項目と同じ要素と属性のチェックボックス（`<input type="checkbox" disabled>`、チェック済みなら `checked` 付き）を持ち、Asciidoctor の `❏` や `✓` が出力に届かない。`[%interactive]` が何を出すかを決めて書く。テストが両方を確かめ、[syntax.md](syntax.md) が英語と日本語でそう書く——renderer が、構文解析した文書のすべてのチェックリスト（入れ子のリストと `a|` セルの中を含む）に Asciidoctor の `interactive` オプションを付けて文字ではなく `<input>` を書かせ、そのチェックボックスに Markdown と同じ属性を与える。`[%interactive]` も無効にして描く。単一のファイルにはチェックを保存する場所が無いからである。`✓` で始まるように書いた項目は文字のまま残る（`sources/asciidoc/checklist.test.ts`）
- [x] Latin Modern Math を Chromium から使えるようにして PDF にビルドした `examples/en`、`examples/ja`、`examples/math` がフォントの警告を出さず、テストがそれを確かめる。意図して MATH フォントを入れていない開発用イメージでそのままビルドしたときは、残るフォントの報告が数式のものだけであり、テストがそれも確かめる。`examples/*/pdf.md` は `☒` そのものを書かず、[development.md](development.md) の注記は `☒` と `❏` を挙げる代わりにそう書く。英語と日本語で直す——`build.fontcheck.test.ts` が `examples/en`、`examples/ja`、`examples/math` をそのまま両方の条件でビルドし、以前の `☒` や Asciidoctor の `❏` があると失敗する。`pdf.md` は豆腐を言葉で説明するようにした

**幅の広いアクセント**（[roadmap.md](roadmap.md) 6.4）

- [x] 数式のフィクスチャが、Markdown と AsciiDoc の両方で `\acute`、`\grave`、`\widehat`、`\widetilde`、`\widecheck`、`\utilde`、`\overrightarrow`、`\overbrace` と `\underbrace` を含む——文中の `\acute{e},\ \grave{a}` と別行立ての式 15 を両方のページに足した。どちらも文中が 8、別行立てが 15 になる（`build.math.test.ts`）
- [x] Linux で Latin Modern Math を使って HTML と PDF にビルドし、[roadmap.md](roadmap.md) 6.4 の記録をフィクスチャの上で確かめ直す。6.4 に記録の無いもの（`\grave`、`\overrightarrow`、`\overbrace`、`\underbrace`）は、基底の上（または下）に来るか基底にわたるかを確かめ、そうならないものはそこに記録する——[roadmap.md](roadmap.md) 6.4（v0.16）に記録した。`\acute` と `\grave` は文字の上、幅の広い 4 つは引き続き 1 文字ほどで受け入れ、`\overrightarrow` と括弧は項にわたる。画面では Chromium が、ラスタタイルへの掛かり方によって、伸ばした括弧の一部を上下とも描かなかった。既定のテーマで `mo[stretchy="true"]` の左右遠くに透明な影を 2 つ与えて直し（強制カラーでも）、`build.math-chromium.test.ts` が確かめる
- [x] Windows で Cambria Math を使って HTML と PDF にビルドし、どのアクセントも基底の上（`\utilde` と `\underbrace` は下）に来て、幅の広いものは基底の幅いっぱいに伸びるか、そうならないものを [roadmap.md](roadmap.md) 6.4 に記録する——`0.16.0-beta.1` でビルドし、PDF は Cambria Math を埋め込む。Edge と Acrobat で見た。`\acute`、`\grave`、`\overrightarrow`、括弧は期待どおり。`\widehat`・`\widetilde`・`\widecheck`・`\utilde` は Linux と同じく 1 文字ほどの幅で、受け入れる。PDF では `x` の上の `\bar` が文字に触れ、普通の倍率では `x` に読める。根号はどれも記号が横線とつながらない。どちらも 0.15.0 から変わっておらず、記録した。正しいマークアップをブラウザとフォントがどう組むかは直さずに記録すると、6.4 に定めた
- [x] 直したものと受け入れたものを、[roadmap.md](roadmap.md) 6.4 と英語・日本語の [syntax.md](syntax.md) に書く——Linux と Windows の結果を両方に書いた

**asciimath**（[roadmap.md](roadmap.md) 6.4）

- [x] 変換器のライセンス、CLI のバンドルとスタンドアロンバイナリでのサイズ、扱えない asciimath の形を、足す前に [roadmap.md](roadmap.md) 6.4 に記録し、`THIRD-PARTY-NOTICES.txt` に載せる——asciimath2tex 1.5.0、Apache-2.0、依存なし、バンドルに +38 KB、バイナリに +64 KB。ASCIIMathML の 273 の記号を、エラーと描かれる書体の両方で測り、誤るものはパーサの表で直すか報告するようにし、1 回の解析で各位置を覚えて、周りの読み方ごとに同じ位置を読み直さないようにし（`|(` の 30 段で 15 ミリ秒未満。再帰によるスタックの上限は残る）、使い果たすスタックと読めなかった出力は報告する。ほかの案とともに [roadmap.md](roadmap.md) 6.4 に記録した
- [x] asciimath を KaTeX を通して MathML に描き、latexmath と同じものを持つ。`mathvariant` の変換、書かれたとおりのソースのコピー、検索、変換できない数式への診断である。`math.enabled: false` は latexmath とともに asciimath も止める——latexmath と同じ目印を使い、TeX は変換器のものにする（`build.asciidoc-math.test.ts`、`sources/asciidoc/asciimath.test.ts`）
- [x] 既定で有効にするかを理由とともに [roadmap.md](roadmap.md) 6.4 で決め、`math/asciimath-not-rendered` をどうするかも、コードについての [roadmap.md](roadmap.md) 27.3 の約束のもとで決める。[syntax.md](syntax.md) が英語と日本語で説明する——Asciidoctor 自身の `stem` と同じく既定で有効にした。`math/asciimath-not-rendered` は退役させ、描けない数式は `math/parse-failed` になる

**検索の畳み込み**（[roadmap.md](roadmap.md) 22.3）

- [x] その場で畳む方式をトークンと原文の位置対応表に置き換え、v0.9 の畳み込みはそのまま成り立ち、半角カタカナを文書化した境界として一致させないテストは反転する——畳んだ文字ごとに元の原文の範囲を持ち、半角カタカナは濁点・半濁点と合成する（2 文字に NFKC）。`app.search.test.ts` は v0.9 のテストをすべて残し、境界のテストは一致を確かめるものに反転した
- [x] 検索で `ｶﾞｲﾄﾞ` から `ガイド` が、`引き渡し` から `引渡し` が、それぞれ逆向きにも見つかり、`installing` と `installed` から `install` が見つかる。ハイライトと抜粋はページに書かれたとおりの文字列に付く。送り仮名の畳み込みがキーの後ろにあるなら、キーを有効にしたときに成り立つ。テストがそれぞれの畳み込みとその上のハイライトを確かめる——緩めるのは語の側だけで、本文は緩めない。英語の語は軽い語幹で、2 つの漢字の間は 1〜2 字の仮名があってもなくてもよい。すべての語に完全に一致するページは緩いパターンを要したページより先に並ぶので、20 件から押し出されない。語幹は語の頭からで 4 字以上（`app.search.test.ts`）
- [x] 送り仮名の揺れをどう畳むかを、ほかの案と退けた理由とともに [roadmap.md](roadmap.md) 22.3 で選び、サイズ報告の `page data` と合計を `examples/ja` で前後に測って記録する。既定で有効にするなら、足すのは 100 KB 未満とする。それを超える方法はキーの後ろに置き、そのキーを列挙に加える——辞書（すべての文書に数 MB）と本文の正規化（送り仮名と助詞を区別できない）を退けて語の側を緩める方法を選び、誤一致を記録した。`examples/ja` の `page data` は前後とも 55.4 KB、ファイルは +11,994 バイトなので既定で有効にする

**図の揃え**（[roadmap.md](roadmap.md) 7.2、20.2、20.3、20.6）

- [x] Markdown と AsciiDoc の両方で、図を左、中央、右に揃えられ、HTML と PDF で同じに揃う。AsciiDoc の画像ブロックの `align=` が効く——`figures.align` で、既定は中央。規則は core が追記するので、テーマを差し替えても残る（`build.figures.test.ts`）
- [x] 揃え方の指定方法（設定キー、画像ごとの記法、またはその両方）を、ほかの案と退けた理由とともに [roadmap.md](roadmap.md) で決める。どの画像を図とみなすか（画像だけの段落であり、文中のアイコンは含まない。リンクで包んだ画像、AsciiDoc の `float=` やブロックタイトル、Mermaid の図を含めるか）と、揃え方を指定しない図がそれぞれの形式でどうなるかも決める。Chromium のテストが、両形式でそれぞれの揃え方が図を置く位置を画面と印刷で測り、文中の画像が動かないことを確かめ、[syntax.md](syntax.md) が両言語で説明する。足したキーや記法は列挙に加え、既存の文書の図が動くならリリースノートにそう書く——キーと AsciiDoc 自身の `align=` にし、Markdown の記法は設けない（理由は 20.6）。図は、画像 1 つだけを持つ段落（リンクで包んでもよい）、タイトルを含む画像ブロック、Mermaid の図であり、`float=` は効かせない。Markdown の図と Mermaid の図は左から中央に、表のセルの中の AsciiDoc の画像ブロックは中央から左に動くので、0.16.0 のリリースノートにそう書く（下のリリース）。`figures.align` は下の列挙の項目で列挙に加える（`build.figures.test.ts`、`pipeline/figures.test.ts`）

**検索のクリアボタン**（[roadmap.md](roadmap.md) 22.4、22.5、22.6、23.4）

- [x] 検索欄に、テーマ自身のマークアップと CSS で描くクリアボタンがあり、欄に語があるあいだ表示され、ブラウザ自身の × は描かれない。押すと Esc と同じく欄、結果、本文のハイライトが消えるが、フォーカスは欄に残り、ドロワーは閉じない——`::-webkit-search-cancel-button` を隠し、Chromium 154 がその規則が無ければ × を描き、あれば描かないことを見た（`search-clear.layout.test.ts`、`app.search.test.ts`、`app.mobile.test.ts`）
- [x] ボタンはキーボードで届き、`en` と `ja` のラベル表の、`html.labels` で置き換えられる項目で名前が付き、そのラベルを列挙に加える。狭い画面のドロワーの中でも正しく収まり、印刷には出ない。Chromium のテストがそれぞれを確かめ、Firefox はベータ中に見て、Mac か iPhone が手元にあれば Safari も見る。見たバージョンを記録し、見ていないものは見ていないと記録する——ラベルは `clearSearch`（「Clear search」/「検索語を消去」）で、下の列挙の項目で列挙に加える（`html.labels` のキーは設定キーである）。Firefox と Safari はベータに残す（下のリリース）（`search-clear.layout.test.ts`）

**1.0 の表面**（[roadmap.md](roadmap.md) 12.4、27.3）

- [x] 既定値付きのすべての設定キー、すべてのコマンドとオプション、すべての診断コード、CommonMark・GFM・AsciiDoc を超えて monodocs が認識する記法を、サイトのリファレンスの 1 ページに英語と日本語で列挙し、`sidebar.exclude` は非推奨で 1.0 で削除するものとして載せる。テストがそのページをスキーマ、CLI、`DIAGNOSTIC_CODES` と双方向に、既定値も含めて比べる——「1.0 が凍結するもの」（`site/ja/docs/surfaces.md`）。キーには `figures.align` と `clearSearch` のラベルも入る。テストが CLI を実行せずにコマンドを読めるよう、CLI のコマンドは `cli/src/program.ts` に移した。記法は 1 つの定義から読めないので、レビューで保つ（`surfaces.test.ts`）
- [x] 列挙は、CI ジョブが固定するものとして診断 JSON の `schemaVersion: 1` を名指し、それを定義するコマンドのリファレンスへリンクする（`surfaces.test.ts`）

**テスト**

- [x] [testing.md](testing.md) が、新しいテストと反転したテストを英語と日本語で載せる——それぞれの変更が入るときに両方へ足した。半角カタカナのテストも、反転したことを書いて載せている

**リリース**

AsciiDoc のチェックリストと検索結果が既存の文書で変わり、既定で有効なら asciimath も変わり、Markdown の図と Mermaid の図が中央に、表のセルの中の AsciiDoc の画像ブロックが左に動くので、このリリースは 0.15.0 と同じくベータを経る。Windows で人が行う確認は 0.16.0 について行い、上で 0.13.0 から 0.15.0 に残っているものは別に行わず、それで置き換える。

- [x] ドキュメントサイトの CI ガイドが、英語・日本語とも、`v0.16.0` タグを作る前のバージョン変更そのものの中で `monodocs@0.16.0` に固定する——`site/docs/ci.md` と `site/ja/docs/ci.md` の 4 か所ずつを、CLI を 0.16.0 に上げる変更の中で固定した
- [x] `verify-published.yml` に 0.16 の判定と、チェックリストのマークアップ、新しい検索の畳み込み、asciimath の新しい挙動を確かめる手順を足し、v0.15 の asciimath の手順は 0.15 に限り、以下より前にマージする。asciimath が文字のまま残ることを確かめる単体テストは書き換える——単体テストは描画とともに書き換えた。ワークフローは、図の揃えとクリアボタンのマークアップとラベルも確かめる。検索の畳み込みは、パッケージ自身の puppeteer-core で Chrome を操作して確かめる（半角カタカナ、送り仮名、英語の語形変化）。stem と `asciimath:[...]` は診断なしに描かれる
- [x] `0.16.0-beta.1` を `next` タグで公開し、`dist_tag: next` で走らせた `verify-published.yml` で Linux x64 と Windows x64 で検証する。0.16 の手順が飛ばされずに走ったことを確かめる——`npm` 環境の承認のあと、`v0.16.0-beta.1` タグから CI が provenance 付きで公開し、`next` が指す。`latest` は 0.15.0 のままである。`dist_tag: next` の実行は Linux x64 と Windows x64 で `verifying monodocs 0.16.0-beta.1` と記録し、0.16 の 4 つの手順（チェックリスト、asciimath の描画、検索の畳み込み、図と検索のクリアボタン）が両方で走って通った。v0.15 の asciimath の手順は版の切り替えどおり飛ばされた。`verify-release-binaries.yml` もタグに対して両方のプラットフォームで通った
- [x] ベータ中に `examples/en`、`examples/ja`、`examples/math`、サイトのサンプルをベータでビルドし、チェックリスト、数式、図、検索、クリアボタンを見る。ボタンは Firefox でも見て、Mac か iPhone が手元にあれば Safari でも見る。見たバージョンを記録し、見ていないものは見ていないと記録する。読めなくなったものは `0.16.0` を切る前に直すか記録する——`examples/en`、`examples/ja`、`examples/math` とサイトのサンプル（`site/samples/readme` と 2 つの密度のサンプル）をベータでビルドし、`examples/*` は Chromium で 0.15.0 と比べた。チェックリストは両方の記法で checkbox になり、`❏` は無い。Markdown の図と Mermaid の図は、HTML でも PDF でも左から中央に移り、AsciiDoc の図は中央のままである。Latin Modern Math を使えるようにすると、どの PDF もフォントの警告なしにビルドでき、幅の広いアクセントは 6.4 の記録どおりに付く。サンプルには asciimath が無いので、インライン、`stem`、ブロックの asciimath を latexmath と並べたページもビルドした。どの式も描かれ、伸びる括弧のまわりの間隔はやや広いが読める。検索のページが挙げる語は、出力に実際に入力して確かめた。クリアボタンは Chromium と、Ubuntu 22.04 の Firefox 156.0.1 で見た。語があるときだけ 1 つだけ表示され、押すと欄、結果、印を消してフォーカスを欄に残し、キーボードで届き、狭い画面のドロワーでも位置がずれず、印刷されない。Safari は見ていない。読めなくなっていたものが 1 つあった。`examples/en` と `examples/ja` の検索のページが、半角カタカナ、送り仮名、英語の語形変化は当たらないと書いたままだったので、この変更で直した
- [x] `0.16.0` を `latest` タグで公開し、リリースノートに既存の文書で変わるものを書き、`dist_tag: 0.16.0` で同じように検証する——`npm` 環境の承認のあと、`v0.16.0` タグから CI が provenance 付きで公開し、`latest` が指す。リリースノートに既存の文書で変わるものを書いた。タグは最初、#178 が入る前の #195 のマージに作った。何も公開する前に、リリースと承認待ちの Release の実行とともに消し、#178 のマージに作り直した。そこからデプロイするサイトに PDF のサンプルを載せるためである。`dist_tag: 0.16.0` の実行は Linux x64 と Windows x64 で `verifying monodocs 0.16.0` と記録し、0.16 の 4 つの手順が両方で走って通った。タグからデプロイしたサイトでは、`sample.pdf` と `ja/sample.pdf` が 200 を返して `monodocs v0.16.0` と読め、「1.0 が凍結するもの」も載っている
- [x] `v0.16.0` のリリースバイナリを `verify-release-binaries.yml` で両プラットフォームについて検証する——公開時に走り、Linux x64 と Windows x64 で通った
- [x] Node.js の無い Linux x64 ホストで、公開した `v0.16.0` のアセットに [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) を実行する——Node.js の無い `debian:stable-slim` コンテナで、公開した `v0.16.0` のアセットに対して実行した。16 の確認がすべて通る
- [ ] Windows 11 ホストで、公開した `v0.16.0` のアセットに [`scripts/verify-windows-binary.ps1`](../../scripts/verify-windows-binary.ps1) を実行する——0.17.0 の確認で置き換える（v0.17）
- [x] リリースした Linux バイナリが生成した HTML を、目視ではなく操作して確かめる。チェックリスト、新しい検索の畳み込み、図の揃え、クリアボタンを含める——公開したアセットを `.sha256` で確かめ、Node.js の無い最小の環境で `examples/en`、`examples/ja`、`examples/math` をビルドし、警告は出なかった。その出力を Latin Modern Math を入れた Chromium 154 で 17 の確認により操作した。0.15.0 の 11（サイドバーの 22 のリンク、リンクで移って現在のページに印が付く、次へ、`mermaid` の検索で 4 件と開いたページに 4 つのハイライト、`Escape` で欄とハイライトが消える、ダークモードが再読み込みで残る、375px でドロワーが開きリンクで閉じる、フッターが `monodocs v0.16.0`、図が描かれ `mermaid@12.1.0` の告知がソースにある、23 の数式が Latin Modern Math で描かれる、スクリプトのエラーが無い）と、新しい 6：AsciiDoc のチェックリストが `❏` も `✓` も無い 7 つの無効な checkbox になる、Markdown の図が中央に来る（左右 272px）、`ｲﾝｽﾄｰﾙ`・`埋込み`・`installing` が `インストール`・`埋め込み`・`install` に当たる、クリアボタンが語のあるときに出て「検索語を消去」と名付けられ、欄と結果を消してフォーカスを欄に残す
- [ ] 人にしか答えられない Windows での確認。生成した HTML の Edge での見え方（とりわけ日本語と数式）、透かし、`pdf.toc`、見出し番号、数式を含む PDF を開いて印刷し、目次の番号がシートと一致すること、`serve --open` が既定のブラウザを開くこと、ブラウザでダウンロードしたアセットに対する Mark of the Web と SmartScreen
- [x] `next` の dist-tag を `0.16.0` に移し、デプロイした CI ガイドが英語・日本語とも `monodocs@0.16.0` に固定していることを確かめる——`next` と `latest` はどちらも `0.16.0` を指し、デプロイされた CI ガイドは両言語とも 4 か所で `monodocs@0.16.0` に固定されている

### v0.17: PDF の数式のフォントを 1 つにし、KaTeX を 0.18 に上げる

このマイルストーンは [roadmap.md](roadmap.md) が定義し、下の一覧で追う。

**PDF の数式のフォント**（[roadmap.md](roadmap.md) 6.4、24.3.3）

- [x] PDF の数式を組むフォントを、ライセンスと CLI バンドル・単体バイナリでの大きさを確かめて [roadmap.md](roadmap.md) 6.4 に記録したうえで、公開の場で決める。`THIRD-PARTY-NOTICES.txt` とバイナリの告知に名前を載せる——New Computer Modern Math の Book（CTAN `newcomputermodern` 8.1.1、GUST Font License）。ほかの 8 つと比べて選び、ライセンスと大きさとともに 6.4 に記録した。npm パッケージがバンドルの中ではなく横に持つ。読むのは PDF のビルドだけで、単体バイナリはそれを実行できないからである。バンドルはコードの分だけ大きくなり、バイナリの大きさは変わらない。`THIRD-PARTY-NOTICES.txt` とそれを含むバイナリの告知は専用の節でこれを挙げ、バイナリが持たないことを書く
- [x] 書き手が自分のフォントで数式を組めるキーを設けるか、設けるならその形を、公開の場で決める。キーを設けるか、`font/no-math-table` を廃止するか改めるなら、英語・日本語のリファレンスと「1.0 が凍結するもの」のページがそれを書き、`surfaces.test.ts` が通る——キーは設けない。テーマが `math` に指定する `font-family` で、作者は別のフォントを選べる。`font/no-math-table` は残すので、リファレンスと「1.0 で凍結するもの」のページは変わらない。12.4 が凍結しないメッセージだけを書き直し、`surfaces.test.ts` も通る
- [x] MATH フォントを持たない開発イメージで `examples/math` を PDF にビルドすると、持っているフォントを埋め込み、すべての数式の数学の文字と伸びる記号をそれとその MATH テーブルで描き（`\text{}` の中の文字はこれまでどおり本文のフォントに落ちる）、フォントの指摘は出ない。テストが確かめる——`build.mathfont.test.ts` が PDF のフォントの記述子から `NewCMMath-Book` を読み、ほかの数式フォントが無いことを確かめ、印刷するページですべての数式の字形を CDP で読む
- [x] ブラウザで描く図（`mermaid.mode: client`）のラベルの数式は、PDF では持っているフォントで組み、ラベルの箱に収まる。Mermaid がラベルを測る前に、そのフォントを読み込んでおく。`mermaid.mode: pre-render` では、どちらを選んでも、ラベルの数式が PDF でラベルの箱に収まり、そこでも持っているフォントを読み込むなら HTML でも収まる。MATH フォントが持っているフォントではないブラウザ（Cambria Math を持つ Windows のランナー）で測って確かめる。ページにも図にも数式の無い文書はフォントを読み込まず、その PDF は以前と同じフォントを埋め込む。持っているフォントはどの HTML にも何も足さない（そちらを選んだ場合の pre-render の SVG を除く）。テストがそれぞれを確かめる——フォントは `<head>` の先頭で `FontFace` で入れ、ページのスクリプトが動く前に読み込み終える。`build.mathfont.test.ts` が両方のモード、数式の無い文書、HTML を確かめる。HTML では持っているフォントを読み込まないので、HTML での計測は要らない
- [x] 持っているフォントとは別の MATH フォントを持つマシンでも、PDF の数式は持っているフォントで組む。開発イメージだけでなく、CI で、Cambria Math を持つ Windows のランナーか、テストが用意する 2 つ目の MATH フォントでテストが確かめる——`build.mathfont.test.ts` が、fontconfig があれば `~/.fonts` で Latin Modern Math を与え、Windows のランナーでは Cambria Math に頼る
- [x] `mermaid.mode: pre-render` がラベルを組む場所でも持っているフォントを読み込むか（HTML の SVG も変わる）、pre-render の図は対象から外してそう書くかを、実装のときに選ぶ——書かれたどちらでもない形にした。HTML の SVG はこれまでどおりマシンのフォントで組み、ラベルに数式を含む図は PDF のためにもう一度、持っているフォントで組む
- [x] `font/no-math-table` をどうするか（キー、対象から外した pre-render のラベル、テーマ自身の `font-family` のどこでも条件が起きなくなるときだけ落とす）と、テーマ自身が `math` に指定した `font-family` が PDF でも効くかを決める。後者は英語・日本語の設定リファレンスの `html.theme` に書き、テストが確かめる。コードについては [roadmap.md](roadmap.md) 27.3 の約束に従う。pre-render の図を対象から外すなら、MATH フォントの無いマシンでは、検査はこれまでどおり pre-render のラベルの数式を報告する——コードは残す。テーマが `math` に指定した `font-family` は PDF でも使われるからで、そのことを `html.theme` の下に両言語で書き、`build.mathfont.test.ts` で確かめる。pre-render のラベルは対象から外さないので、最後の条件は起きない
- [x] PDF を印刷するマシンに MATH フォントが要ると書いている文書が、持っているフォントで何が変わるかを英語・日本語で書く。[roadmap.md](roadmap.md) 6.4 の 3 番目の条件と開発イメージでのフィクスチャの段落、CI ガイド、設定リファレンスの `fontCheck` と `math` の注記、開発イメージではサンプルが数式を報告するという [development.md](development.md) の注記、[syntax.md](syntax.md)、サンプルの数式のページと `examples/math` 自身のページ、コードを残すなら `font/no-math-table` のメッセージ、1 つの成果物で両方の読み方を賄うと書く [roadmap.md](roadmap.md) 24.6 に足す、HTML をブラウザで印刷する読者にはブラウザのフォントが使われるという注記である。`scripts/site-pdf-sample.sh` は Latin Modern Math を写すのをやめ、持っているフォントが使われないときは、メッセージを読むのではなく各 PDF がそのフォントを埋め込んでいるかを確かめて、これまでどおり失敗する——24.6、設定リファレンス、development.md、サンプルの数式のページ、`examples/math`、メッセージ、`site-pdf-sample.sh` はフォントと一緒に変えた。6.4 の 3 番目の条件には pre-render の図のラベルという例外を足した。CI ガイドは `fonts-lmodern` を入れるのをやめ、PDF の数式のためのフォントはランナーに要らないこと、HTML を書き出すビルドで pre-render した図のラベルにある数式には要ること（HTML の SVG はラベルをランナーのフォントで組む）を書く。版を変えるまでは `monodocs@0.16.0` に固定したままである。syntax.md は、HTML を印刷するときはブラウザのフォントが使われることと、`examples/math` でブラウザのフォントや PDF のフォントを確かめられること、テーマが `math` に自分のフォントを指定すると、フォント検査はそのフォントでもマシンのほかのフォントでも描けない文字を報告することを書く。`examples/math` と設定リファレンスの `fontCheck` も `font/missing` について同じことを書く
- [x] Windows でビルドした PDF が持っているフォントを埋め込み、すべての数式をそれで組み、フォントの指摘が出ない。[roadmap.md](roadmap.md) 6.4 が記録した `\bar` と根号をもう一度見る。持っているフォントでどうなるかを 6.4 と英語・日本語の [syntax.md](syntax.md) に書く。見る PDF は、`0.17.0` の検証が Windows のランナーから残すもので、14 日のうちに見るか、ワークフローを走らせ直して得る——公開した 0.17.0 から `verify-published.yml` が Windows のランナー（Cambria Math、Yu Gothic、MS Gothic がある）で組んだ PDF（run 38699613396）は、`NewCMMath-Book` を埋め込み、Cambria Math は埋め込まず、`fontCheck: error` でも何も報告しない。Linux のランナーのものと並べて見ると、根号は横線とつながる。`\bar`・`\dot`・`\acute`・`\grave` は Windows では文字の上端に触れ、900 dpi で見ると Linux ではわずかに離れる。96 dpi で画像にすると Windows の `x̄` と `ẋ` が `x` に読める。数式フォントもマークアップも同じで、何が差を生むかは特定していない。6.4 と syntax.md に英日で記録した

**KaTeX 0.18 と Mermaid 12.2**（[roadmap.md](roadmap.md) 6.4、21.3）

- [x] KaTeX を 0.18.11、Mermaid を 12.2.0 にし、ランタイムの告知を作り直し、固定している CDN のランタイムもそれに合わせて動かす。2 つの KaTeX の版を揃えるテストが通り、KaTeX の Dependabot の警告が閉じる。`app/pnpm-workspace.yaml` の `auditConfig.ignoreGhsas` からこの勧告を消し、それを説明する [development.md](development.md) の節も消し、それでも監査が通る——`@monodocs/core` は `katex@0.18.11` と `mermaid@^12.2.0` に依存する。後者のランタイムが持つのも KaTeX 0.18.11 である。生成スクリプトの監査の表とランタイムの告知は 2 つの版に移った。表記がインストールした KaTeX を名指すことを確かめる `mathRender.test.ts` のテストも通る。除外と development.md の節を消しても監査は通る。Dependabot の警告（lockfile の #6 と `app/packages/core/package.json` の #7）は、#200 をマージしたときに修正済み（fixed）になった
- [x] テストが CDN のランタイムの版を、インストールした Mermaid と結び付ける——`themes/mermaid.test.ts` はインストールした `mermaid/package.json` から版を読み、URL を動かす前は 12.1.0 の URL に対して失敗した
- [x] [roadmap.md](roadmap.md) 21.3 と 6.4 が Mermaid 12.1.0 と KaTeX 0.16.47 で測ったものを、採用する版で測り直して記録する。ランタイムが同梱するパッケージとその告知、CDN の行、インラインのランタイムの大きさ（素と gzip）と CLI バンドルへの上乗せ、KaTeX のライセンスと CLI バンドル・単体バイナリでの大きさである——21.3（「12.2.0 と KaTeX 0.18.11 での測り直し」）と 6.4（「0.18.11 に移した」）に記録した。ランタイムの 88 の構成要素は、mermaid と KaTeX を除いて版が変わらない。inline ランタイムは無圧縮で 5,494,801 バイト、gzip で 1,568,811 バイトで、CLI バンドルに 5,670,460 バイトを加える。KaTeX は MIT で、21,276,571 バイトのバンドルのうち 493,624 バイトがそのコードであり、バイナリは 146,148,544 バイトのまま変わらない。npm は 0.18.11 を非推奨としているが、版の文字列を除けば 0.19.0 と同じパッケージである
- [x] 数式のフィクスチャとサンプルのページの MathML を上げる前後で比べ、変わったものを [roadmap.md](roadmap.md) 6.4 に記録する——バイト単位で同じだった。`examples/math` の 46 の数式と、`examples/en` と `examples/ja` の 6 つずつの数式、そして埋め込むランタイムを除いた HTML 全体である。6.4 は、KaTeX で何が変わったかとともにこれを記録する。その変化とは、KaTeX が拒んでいて描かれるようになった数式、番号付きの `align`・`gather`・`alignat` を終える `\\` が残すようになった空の行、残るようになったので星付きの環境でも `math/numbering-unsupported` として報告される `\tag` 付きの空の最後の行、MathML では左右反転しないので monodocs が `math/construct-unsupported` として報告するようにした `\reflectbox` と `\mathreflectbox`、そしてランタイムの KaTeX が同じコマンドを検査されずに描く Mermaid のラベルである
- [x] monodocs が読む KaTeX の内部が 0.18 でも保たれる。`parseTreeLosses` がたどる非公開の構文木と、番号付きの数式の検出が読む MathML のクラス `mml-eqn-num` である。それらのテストが通る——`parseTreeLosses` と `mml-eqn-num` の検出はテストを通り、KaTeX の MathML の組み立てが書く要素と属性の名前は 0.16.47 と同じ集合である
- [x] `examples/en` と `examples/ja` のすべての図を Mermaid 12.2.0 で見る——それぞれの 3 つを Chromium 154 で inline ランタイムに描かせてスクリーンショットを撮り、12.1.0 で描いたものとピクセル単位で同じだった

**ドキュメントとテスト**

- [x] [testing.md](testing.md) が、新しいテストと反転したテストを英語と日本語で載せる。開発イメージでは数式の指摘だけが残ると期待する `build.fontcheck.test.ts` のテストもその 1 つである——`build.mathfont.test.ts` と、`build.fontcheck.test.ts` の反転したサンプルのテスト。KaTeX 0.18 とともに、`themes/mermaid.test.ts` と、`mathRender.test.ts` の、`\reflectbox` と `\mathreflectbox` を報告するテストと `align*` の `\tag` 付きの空の最後の行を番号付きとするテストを載せた

**リリース**

数式を含むすべての PDF が変わるが、0.15.0 と 0.16.0 のようなベータは省く（計画では初め、ベータを通すとしていた）。PR の CI が Linux と Windows で公開前のパッケージをインストールし、それで組んだ PDF がパッケージの持つ数式フォント（`NewCMMath-Book`）を埋め込むことを、すでに確かめている（`package:verify`）。公開パッケージの検証とサンプルの目視は `0.17.0` を公開した後に行い、直すものは `0.17.1` に入れる。Windows ホストのスクリプトは 0.17.0 について実行し、上で 0.16.0 に残っているものはそれで置き換える。

- [x] ドキュメントサイトの CI ガイドが、英語・日本語とも、`v0.17.0` タグを作る前のバージョン変更そのものの中で `monodocs@0.17.0` に固定する——`site/docs/ci.md` と `site/ja/docs/ci.md` の 4 か所ずつを、CLI を 0.17.0 に上げる変更の中で固定した
- [x] `verify-published.yml` に 0.17 の判定と、持っているフォントを確かめる手順を足し、以下より前にマージする——`SUPPORTS_V017` と、`examples/math` を `fontCheck: error` で PDF にする手順を足した。手順は、PDF が `NewCMMath-Book` を埋め込み、名前が `/math|cambria/i` に当たるほかのフォントを埋め込まないこと、数式の無い PDF はそれを埋め込まないことを確かめる。各ランナーでビルドが書き出した PDF は、その後の検査が失敗しても成果物として 14 日残し、Windows で `\bar` と根号を見るのに使う。フィクスチャの日本語の本文のために、Linux では Noto CJK を入れ、Windows では付属の日本語フォント（Yu Gothic・Meiryo・MS Gothic）をログに名指す。同梱のフォントがマシンの数式フォントより先に使われることを確かめるため、Linux では Latin Modern Math を入れて fontconfig から見えることを確かめ、Windows では Cambria Math（`cambria.ttc`）があることを確かめる。数式フォント（Windows では日本語フォントも）が無ければ、その旨で失敗する。0.15 の告知の手順は、0.17 からは、CDN のランタイムが inline のランタイムの告知が名指す Mermaid の版を読み込むことも確かめる。走らせたもの：フォントを入れて確かめる部分と Windows の分岐を除いた手順のコマンドは、`SUPPORTS_V017=true` にした告知の手順とともに、数式フォントが無く Noto CJK のある開発イメージで通った。`scripts/assert-pdf-fonts.mjs` は、ワークフローと同じく、`packages/core` の無いリポジトリのルートと同じ配置のディレクトリに `pdf-lib` を入れ、そこから走らせて通った。Debian では、`fonts-lmodern` を入れると fontconfig から Latin Modern Math が見える。Latin Modern Math を入れた Linux で手順全体を走らせるのと Windows の分岐は、`0.17.0` の検証が初めてになる
- [x] `0.17.0` を `latest` タグで公開し、リリースノートに PDF の数式がどう変わるかと、Mermaid と KaTeX を上げて変わるものを書き、`dist_tag: 0.17.0` で走らせた `verify-published.yml` で Linux x64 と Windows x64 で検証する。既定の `next` は下で移すまで 0.16.0 を指したままで、0.17 の手順をすべて飛ばしたまま通ってしまうので使わない。0.17 の手順が飛ばされずに走ったことを確かめる——Release のワークフローが npm の provenance 付きで公開し、`latest` は 0.17.0 を指す。最初の実行は、CJK フォントの無いランナーでテストに落ち、`npm publish` の前で止まった。#203 で公開ジョブに PR の CI と同じフォントを入れ、そのマージの後に Release とタグを作り直した。`dist_tag: 0.17.0` で走らせた `verify-published.yml` は Linux x64 と Windows x64 で通り、どちらも `verifying monodocs 0.17.0` と記録し、0.17 の手順（monodocs が持っているフォント、CDN の版）を飛ばさずに走らせた
- [x] `0.17.0` で `examples/en`、`examples/ja`、`examples/math`、サイトのサンプルをビルドし、PDF の数式と図を見る。読めなくなったものは `0.17.1` で直すか記録する——公開したパッケージで、数式フォントの無い開発イメージからビルドし、警告は出なかった。リリースからデプロイしたサイトのサンプル（サイト自身のビルドが組んだもの）を含め、どの PDF も `NewCMMath-Book` を埋め込む。数式のページ（伸びる括弧と積分記号、つながる根号、揃えた式）と図は意図どおりに読め、0.17.1 で直すものは無い
- [x] `v0.17.0` のリリースバイナリを `verify-release-binaries.yml` で両プラットフォームについて検証する——リリースを公開したときに走り、両プラットフォームで通った
- [x] Node.js の無い Linux x64 ホストで、公開した `v0.17.0` のアセットに [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) を実行する——Node.js の無い `debian:stable-slim` コンテナで、公開した `v0.17.0` のアセットに対して実行した。16 の確認がすべて通った
- [x] リリースした Linux バイナリが生成した HTML を、目視ではなく操作して確かめる——公開したアセットを `.sha256` で確かめ、Node.js 無しで `examples/en`、`examples/ja`、`examples/math` をビルドし、警告は出なかった。その出力を HTTP で配り、Latin Modern Math を入れた Chromium 154 で、0.16.0 と同じ確認項目で操作した。ナビゲーション：サイドバーに 21 のリンクが出て、リンクで移ると現在のページに印が付き、「次へ」で次のページに移った。375px ではドロワーが開き、リンクで閉じた。検索：`mermaid` で 4 件が出て、開いたページに 4 つのハイライトが付き、`Escape` で欄とハイライトが消えた。`ｲﾝｽﾄｰﾙ`・`埋込み`・`installing` はそれぞれのページに当たった。クリアボタンにはラベル（英語は「Clear search」、日本語は「検索語を消去」）があり、押すと語を消してフォーカスを欄に残した。表示：ダークモードが再読み込みで残り、フッターは `monodocs v0.17.0` で、図が描かれ、ランタイムの告知は `mermaid@12.2.0` を 1 回と `katex@0.18.11` を名指した。AsciiDoc のチェックリストは `❏` も `✓` も無い 7 つの無効な checkbox になり、Markdown の図は中央（左右 272px）に来た。23 の数式は Latin Modern Math で描かれた。スクリプトのエラーは無く、失敗した要求はブラウザ自身の `favicon.ico` だけだった
- [x] Windows 11 ホストで、公開した `v0.17.0` のアセットに [`scripts/verify-windows-binary.ps1`](../../scripts/verify-windows-binary.ps1) を実行する——16 の確認がすべて通った。アセットは公開した `.sha256` と一致し、空白と日本語を含むパスからもビルドできた。ホストの `PATH` には Node.js があったため、Node.js の無いホストで動くことはこの実行では示せていない。なお、バイナリは `PATH` を参照せず自前のランタイムで動き、同じ版の Linux アセットは Node.js の無い環境で通っている
- [x] 人にしか答えられない Windows での確認。生成した HTML の Edge での見え方（とりわけ日本語と数式）、数式を含む PDF を開いて印刷すること、`serve --open` が既定のブラウザを開くこと、ブラウザでダウンロードしたアセットの Mark of the Web と SmartScreen——Windows 11 ホストで確かめた。Edge で、検証スクリプトが `examples/en` からビルドした HTML は正しく見えた。リリースのバイナリで `examples/ja` をビルドした HTML も、日本語の本文、見出し、サイドバー、ラベル（`検索語を消去` など）が欠けずに出て、数式も正しく、`ｲﾝｽﾄｰﾙ` と `埋込み` の検索がそれぞれのページに当たった。数式のフィクスチャの PDF は開いて印刷でき、問題は無かった。`serve --open` は既定のブラウザで配信中のページを開き、手順どおり Ctrl+C で止めた。リリースのアセットを Edge でダウンロードすると、一般的にダウンロードされていないという趣旨の警告が出た。保持したファイルは公開した `.sha256` と一致した。ボリュームは NTFS で、`SaveZoneInformation` のポリシーも設定されていない。それでも `Zone.Identifier` ストリームは無く、Mark of the Web は付かなかった。中身が `Anaheim` の `SmartScreen` ストリームは存在した。エクスプローラーからダブルクリックしても Windows SmartScreen の画面は出ず、`--version` は `0.17.0` と出た。v0.8 と v0.10 と同じく Mark of the Web が付いていないので、サイトが留保している実行時の警告は依然として試せていない。留保は留保のまま残し、コード署名が可能になった時点で再検討する
- [x] `next` の dist-tag を `0.17.0` に移し、デプロイした CI ガイドが英語・日本語とも `monodocs@0.17.0` に固定していることを確かめる——`next` と `latest` はどちらも `0.17.0` を指し、デプロイされた CI ガイドは両言語とも 4 か所で `monodocs@0.17.0` に固定され、ほかの版は残っていない

**0.17.1**（[#210](https://github.com/kuttsun/monodocs/issues/210)、[#211](https://github.com/kuttsun/monodocs/issues/211)、[#212](https://github.com/kuttsun/monodocs/issues/212)、[#213](https://github.com/kuttsun/monodocs/issues/213)）

- [x] HTML の lightbox で、SVG 画像を `width` と `height` の属性が与える大きさで止めず、Mermaid 図と同じく縦横比を保ってダイアログいっぱいまで拡大する。`viewBox` だけを持つものも同じく広げ、ラスター画像は従来どおり縮めるだけにする——`lightbox.layout.test.ts` が、draw.io の書き出しの形の SVG（`width="444px" height="392px"`）、`viewBox` だけを持つ縦長のもの、キャプションの無いもの、キャプションが折り返す 2 つ（うち 1 つは幅 375 ピクセルの画面）を Chromium で開く。絵の大きさはスクリーンショットで測り、キャプションが絵のすぐ下にあることと、ダイアログがスクロールしないことを確かめる。変更前は、初めの 4 つが失敗した。SVG でもラスターでも、画像は絵の大きさに合わせた白いパネルに載せ、背景が透明な画像が暗い背景とそこに透けるページの上に描かれないようにする——同じテストに小さいラスター画像と大きいラスター画像を足し、絵の横と下にパネルの色があること、パネルが余白の分しか絵からはみ出さないことを確かめる。パネルを足す前は、画像のケースがすべて失敗した。画像の大きさは、開いたとき、読み込み時、窓のリサイズ時にスクリプトが決める。テストは、開いたまま窓を狭める場合と広げる場合、読み込み中の画像を開く場合を確かめ、どちらのリスナーを外しても失敗する。`app.v04.test.ts` が、パスが `.svg` で終わるものと `data:image/svg+xml` の URI をラスター画像と見分ける
- [x] ダークモードでは、本文の図の画像に白い下地を敷き、lightbox のパネルも白のままにする。draw.io の書き出しや背景が透明な PNG など、ほとんどの画像は明るい背景を前提に描かれ、黒い線が `#0d1117` の上で見えなくなっていたためである。文中のアイコンには敷かず、ライトモードは変えない——`lightbox.layout.test.ts` がそれぞれのモードで画像を開き、パネルの色、図の下地、文中のアイコンに下地が無いことを確かめる。ダークのケースは、そこがページの背景色でも、すべての画像に下地を敷いても失敗する。[syntax.md](syntax.md) が、それで見えなくなるものを書く
- [x] `viewBox` を持ち、`width` も `height` も持たないローカルの SVG に、ビルド時に `viewBox` の幅を与え、ページの幅いっぱいに広がらないようにする。画像そのものに寸法を書いたもの、リモートの SVG、入力の外の SVG はそのままにする——`unsizedSvgWidth` と、`postprocess.test.ts` の埋め込む場合と埋め込まない場合のテスト。[syntax.md](syntax.md) が説明する
- [x] ファイル名に空白や ASCII 以外の文字を含む Markdown の画像（`図.png`、`<a b.png>`）を、AsciiDoc の同じ画像と同じく埋め込む。Markdown のレンダラは `src` をパーセントエンコードするので、ビルドはそれをデコードしてからファイルを探し、見つからなければ書かれたままの名前で探す——`build.image-names.test.ts` が両方の名前を Markdown と AsciiDoc で書き、HTML と PDF にビルドする。`postprocess.test.ts` が、名前がそのまま `c%20d.svg` のファイルと、デコードできない `src` を確かめる。変更前は、Markdown の画像が `image/not-found` と報告された
- [x] ダークモードでは、Mermaid のライトテーマで描かれた図（クライアントのランタイムが描いたもの、明るいページ向けに pre-render したもの）に、図の画像と同じ白い下地を敷き、lightbox でも白いパネルに載せる。ほぼ黒の辺が `#0d1117` の上で見えなくなっていたためである。`html.colorScheme: dark` で（`redux-dark-color` で）pre-render した図にはビルド時に印を付け、どちらでもページの背景のままにする——`lightbox.layout.test.ts` がそれぞれを Chromium で開き、本文での下地とパネルの色を確かめる。変更前は、ライトテーマの図をダークモードで開く 2 件が失敗した。印は `postprocess.test.ts` と `build.mermaid-prerender.test.ts` が確かめる。[syntax.md](syntax.md) が説明する
- [x] lightbox で、画像を「画面に合わせる」と「実寸」で切り替えられるようにする。実寸は、ラスター画像では画像の 1 ピクセルを CSS の 1 ピクセルとする大きさ、ローカルの SVG 画像では SVG が自分に与える大きさで、ビルドが `<img>` に記録する（`data-monodocs-svg-size`）。ブラウザは `viewBox` だけの SVG に丸めた既定の大きさを返し、`<img>` の `width` は作者が書いたものかもしれないためである。ビルドが読めない・大きさを決められない SVG（リモート、data URI、入力の外、`em` での寸法）にはボタンを出さない。実寸ではダイアログをスクロールさせ、絵の中央から見せる。ボタンは 2 つの大きさが違うときだけ出し、ラスター画像はどちらでも拡大しない。Mermaid 図には付けない。ボタンの文言は `html.labels` の新しいキー `actualSize` と `fitToScreen` で、issue はマイナーリリースを提案していたが、判断してこのパッチに入れた——`lightbox.layout.test.ts` が、小さいラスター画像（ボタンなし）、横長と縦長の大きいラスター画像をキーボードで実寸にする場合（ピクセルどおり、スクロールし、絵の始まりに届き、中央から始まる）、ボタンを 2 回押す場合（画面に合わせ直す）、開き直す場合（画面に合わせる）、draw.io の形の SVG、`viewBox` だけの SVG、作者が幅を狭めた SVG を、それぞれが自分に与える大きさで開く場合、大きさが記録されていない SVG にボタンを出さないこと、押してもボタンがフォーカスを保つことを確かめる。`svgOwnSize` と記録は `postprocess.test.ts` が確かめる。キーは `surfaces.md` に載せた
- [x] `0.17.1` を `latest` タグで公開し、CI ガイドをバージョン変更の中で固定する。`dist_tag: 0.17.1` で走らせた `verify-published.yml` と、リリースバイナリの `verify-release-binaries.yml` で検証し、`next` をそこへ移す——2026-10-20 に #217 から公開した。CI ガイドは各言語で 4 箇所を `monodocs@0.17.1` に固定し、そのままデプロイされた。`dist_tag: 0.17.1` の `verify-published.yml` は Linux と Windows で通った。1 回目は、レジストリがその版を返す前に走らせたので `ETARGET` で失敗した。`verify-release-binaries.yml` は、初めは両方のプラットフォームで失敗した。[#208](https://github.com/kuttsun/monodocs/pull/208) が `examples/en` に設定ファイルを足したので、既定の出力は文書どおりその横に書かれるのに、スクリプトは作業ディレクトリを見ていたためである。[#218](https://github.com/kuttsun/monodocs/pull/218) でスクリプトを直したあとは、どちらのプラットフォームでも 16 件中 16 件が通り、Linux のスクリプトは Node.js の無い `debian:stable-slim` のコンテナでも同じく通った。`next` と `latest` はどちらも `0.17.1` を指す

**0.17.2**（[#224](https://github.com/kuttsun/monodocs/issues/224)、[#221](https://github.com/kuttsun/monodocs/issues/221)、[#223](https://github.com/kuttsun/monodocs/issues/223)、[#215](https://github.com/kuttsun/monodocs/issues/215)）

- [x] UI ラベルは文書の `lang` によらず英語になり、`lang` は `<html lang>` を埋めるだけになる。`ja` の表と `lang/no-label-table` はなくなり、UI を別の言語で表示する手段は `html.labels` になる。`html.labels` を設定していない `lang: ja` のビルドはすべて出力が変わる。それを承知でこのパッチに入れることにし、[roadmap.md](roadmap.md) 23.4 に記録した。設定リファレンスには、以前の `ja` の表を写せる形で載せる — `build.lang.test.ts` が `lang: ja` と `lang: fr` をビルドし、テンプレートと `siteDataJson` に英語のラベルがあり警告が出ないことを確かめる。`build.documentmeta.test.ts`、`build.pdfbands.test.ts`、`build.pdftoc.test.ts` は、`lang: ja` でフッターの語、表紙のラベル、印刷する目次の見出しが英語になり、`html.labels` がそれぞれを差し替えられることを確かめる。`init.test.ts` は日本語の雛形をビルドして `On this page` を見つける。`labels.test.ts` は英語の表と、リファレンスのブロックがキーを過不足なく挙げることを確かめる。`verify-published.yml` は、`lang: ja` での消去ボタンの名前を 0.17.2 からは英語、それより前は日本語と期待する
- [x] 本文が画像で始まる GFM alert が画像を失わない。マーカーのあった段落を捨てるのは、空白と改行しか残らないときだけにした。以前は文字が無いというだけで、画像ごと捨てていた — `build.alerts.test.ts` が、本文が画像だけの alert、画像の次の行に文がある alert、画像の前に文がある alert を HTML と PDF にビルドし、それぞれの画像が admonition の中にあることを確かめる。1 つ目は修正前に失敗した。`postprocess.test.ts` は同じ 3 つと、マーカーとその改行、または改行だけが残った段落はこれまでどおり捨てることを確かめる
- [x] ページにインラインで書かれた SVG（AsciiDoc の `opts=inline` の画像や passthrough）の中で、ID への参照が ID の接頭辞に追従する。属性と `<style>` の中の `url(#…)`、`#` で始まる `href` と `xlink:href`、`<style>` の `#id` セレクタ（そこにある色・文字列・コメントには触れない）、`aria-labelledby` など ID を名指す属性である。以前は ID だけが書き換わり、グラデーション、`<use>` の複製、スタイルの規則、アクセシブル名が失われていた。ページに無い ID への参照と SMIL の参照は書いたまま残す。SMIL は、書き換えても ID の `-` のせいで Chromium では動かないので、書き換えないことにした（[syntax.md](syntax.md) に記した） — `build.inline-svg.test.ts` が issue の SVG をビルドし、どの参照も書き換わっていることを確かめる。修正前は失敗した。`svgIds.test.ts` はスタイルシートの `url()` を 1 度だけ書き換えること、1 つの属性にある複数の ID、ID と同じ綴りの色、文字列とコメント、エスケープや ASCII 以外で書いた ID、`href` と `id` の属性セレクタ、`)` を含む引用符付きの `url()`、`@scope` と `@supports selector()` の中のセレクタ、SMIL を含む触れずに残すものを確かめる
- [x] Linux で inotify のインスタンスが残っていないとき、`watch` と `serve` は何も監視しないまま動くのではなく、EMFILE で失敗する。Node 22 は、再帰する監視を何も知らせない watcher として返し、エラーも出さない。そこで同じ対象を再帰せずに先に監視し、それに EMFILE を投げさせる。watch のテストがときどきタイムアウトしていた原因はこれで、ホストの利用者の上限（`fs.inotify.max_user_instances`）をコンテナと分け合っており、見つかったデスクトップでは 6 個しか残っていなかった。それを全部取っておくと issue のタイムアウトが毎回再現し、解放すると通る。上限の引き上げ方はコマンドリファレンスに、全体の実行でそこが失敗しうる理由はテストの手引きに書いた — `watch.inotify.test.ts` は使い切った `fs.watch` を差し替えで作り、`watchSite` が EMFILE で失敗することを確かめる。修正前は解決していた。`fs.inotify.max_user_watches` を使い切り、監視が始まった後に失敗するものは、プロセスを終わらせずに `onError` で報告する。再帰の監視を組み立てている間の失敗は Node が握りつぶすので報告されず、コマンドリファレンスにもそう書いた
- [x] `0.17.2` を `latest` タグで公開し、CI ガイドをバージョン変更の中で固定する。`dist_tag: 0.17.2` で走らせた `verify-published.yml` と、リリースバイナリの `verify-release-binaries.yml` で検証し、`next` をそこへ移す——2026-10-23 に [#230](https://github.com/kuttsun/monodocs/pull/230) から公開した。CI ガイドは各言語で 4 箇所を `monodocs@0.17.2` に固定し、そのままデプロイされた。`dist_tag: 0.17.2` の `verify-published.yml` は、レジストリがその版を返すのを確かめてから走らせ、Linux と Windows で通った。`verify-release-binaries.yml` はどちらのプラットフォームでも 16 件中 16 件が通り、Linux のスクリプトは Node.js の無い `debian:stable-slim` のコンテナでも同じく通った。`next` と `latest` はどちらも `0.17.2` を指す

### v0.18: 旧版との差分を HTML に出す

このマイルストーンは [roadmap.md](roadmap.md) が定義し、下の一覧で追う。

- [x] 追加、削除、移動（`aliases` による）、統合、変更のあったページを含むフィクスチャで、変更の一覧とページの中の印をテストで確かめる。Markdown と AsciiDoc の両方で行う。route による対応が別名より先に採られ、前付けのタイトルだけが変わったページも並ぶ — Markdown は `build.diff-compare.test.ts` と `build.diff-output.test.ts` が確かめる。`build.diff-columns.test.ts` は、追加と削除のページ、`:sd-aliases:` による移動と統合のページ、変更のあったページ、`:sd-title:` でタイトルを変えたページ、まだあるページの route を名指す別名を持つ AsciiDoc のフィクスチャを組み、対応の結果、変更の一覧の各節、左右に並べた出力の各列の印、移動しただけのページとタイトルだけ変わったページの注記、route で対応したページがそのまま残ることを確かめる
- [x] ビルドが振る番号は差分にならない。節、図、脚注を 1 つ挿入すると、それだけが追加として出る。`numbering.sections`、新旧とも `:sectnums:`、番号付きの表題、AsciiDoc の付録、GFM と AsciiDoc の脚注、`Section 2.3` や `Appendix B` と書かれる AsciiDoc の相互参照のそれぞれで、`math.enabled` を有効にしても無効にしてもそうなる。削除された図や付録は、新しい番号の隣に番号を示さない — `build.diff-compare.test.ts` が、`:sectnums:` のもとで節、図、脚注、付録を挿入した比較を `math.enabled` の有効と無効で、GFM の脚注と `numbering.sections` の節を挿入した比較を確かめる。`build.diff-columns.test.ts` は、左右に並べた出力で `math.enabled` の有効と無効のどちらでも、`numbering.sections` のもとの GFM の脚注と、`Section 2.3` と `Appendix B` から `Section 3.3` と `Appendix C` に変わる相互参照で、挿入したものだけに印が付くこと、削除された図と付録が、新しい `Figure 1.` と `Appendix A:` の隣で、旧版の列に番号を持たずに出ることを確かめる
- [x] 見出しのレベルを変えても、段落を同じテキストの見出しに変えても、そのブロックに印が付く — `build.diff-compare.test.ts` が、`## Two` を `### Two` にした Markdown のページと、段落 `Two` を `## Two` にしたページをビルドし、そのブロックが削除と追加（`h2` と `h3`、`p` と `h2`）になり、ほかには何も変わらないことを確かめる
- [x] `-f html --diff-from v1.2` はビルドできる。core に `diff.pdf` を渡すと `diff/unsupported` になる — `program.diff.test.ts` がページをコミットして `v1.2` のタグを付け、ページを変えて `build -f html --diff-from v1.2` を実行し、エラーが無く、出力に `Changes v1.2` と削除した段落があることを確かめる。`build.diff-options.test.ts` が core に `diff.pdf` を渡し、`diff/unsupported` になることを確かめる
- [x] 表の枠、罫線、縞、幅、ブロックのロールを変えても、どのブロックも変わらない。テキストが同じままセルの結合を動かす（AsciiDoc の `2+|a |b` を `|a 2+|b` にする）と、その行が変わる。ほかのセルの `rowspan` の下にある 1 行を変えても、新しい値はどちらの列でも自分の列にとどまる — `build.diff-compare.test.ts` が、表の枠、罫線、縞、幅、ブロックのロールを変えてもどのブロックも変わらないこと、セルの結合を動かすとその行が変わることを確かめる。`build.diff-columns.test.ts` は、`rowspan` の下の行を、結合が先頭の列にある表と中央の列にある表で変え、左右に並べた出力の各列を格子に並べて、どの値も自分の列にあり、`rowspan` がどちらの列でも変わらないことを確かめる
- [x] 新旧で変わっていない、root の外の画像や見つからない画像は、`--diff-from` でも `--diff-from-dir` でも差分にならない — `build.diff-criteria.test.ts` が、root の外の画像と見つからない画像を表示する Markdown と AsciiDoc のページを変えずにビルドし、`--diff-from-dir` で（外の画像が両方の版にある場合と、取り出しが残すとおり新版にだけある場合）両方のページが変わっていないと比べられることを確かめる。`program.diff.test.ts` がそれらをコミットして `--diff-from v1` でビルドし、変更の一覧が変更なしと言うことを確かめる
- [x] テキストが同じままリンク先や強調が変わっても差分にならない。注記の中に移した段落は、削除と追加になる。タスクリストのチェックボックスにチェックを入れると差分になる。同じ名前のまま差し替えた画像は、`assets.embedImages: false` でも差分になる — `build.diff-compare.test.ts` が Markdown のページをビルドし、テキストが同じままリンク先を変えて強調で囲んでも変化が無いこと、`[!WARNING]` の alert の中に移した段落が段落の削除と追加になること、`- [ ] task` にチェックを入れるとその項目の削除と追加になること、同じ名前のままバイト列を変えた画像が、`assets.embedImages` が `true` でも `false` でも画像の削除と追加になることを確かめる。`build.diff-record.test.ts` は、どちらの設定でも画像のハッシュが記録され、差し替えた画像ではそれが異なることを確かめる
- [x] tight な Markdown のリストの 1 項目に段落を足すと、変わるのはその項目だけである。入れ子の項目を足しても消しても、親の項目に印は付かない — `build.diff-compare.test.ts` が tight なリストの 1 項目に 2 つ目の段落を足すとその段落だけが追加になり、入れ子の項目を消すとその項目だけが削除になることを確かめる。`build.diff-criteria.test.ts` が入れ子の項目を足すとその項目だけが追加になり、1 列に書き出したページで印が付くのは足しても消しても入れ子の項目だけであることを確かめる
- [x] Markdown でも AsciiDoc でも、リストの 1 項目をタスクにすると、変わるのはその項目だけである — `build.diff-compare.test.ts` が、2 項目のリストの 1 項目目を Markdown では `- [ ] one`、AsciiDoc では `* [ ] one` のタスクにし、その項目だけが削除と追加になり、もう 1 項目は変わらないことを確かめる
- [x] AsciiDoc の節を新しい小見出しで分けても、見出しのレベルを変えても、追加または変更になるのはその見出しだけである — `build.diff-compare.test.ts` が AsciiDoc の節を `=== Half` で分け、その見出しだけが追加になることを確かめる。`build.diff-criteria.test.ts` が `== Two` を `=== Two` にし、その見出しだけが削除と追加（`h2` と `h3`）になることを確かめる
- [x] 旧版の表示では、追加されたページは注記だけを見せる。片方の版の表示は、バーのチェックで変更に印を付けるまで、印もページの注記もサイドバーのバッジも無いプレーンな表示で、どちらでもナビゲーションはそれぞれの変更に届く — `build.diff-chromium.test.ts` が、旧版の表示で追加されたページが、チェックの有無にかかわらず注記だけを見せること、前付けのタイトルが変わったページと移動したページの注記が、片方の版のプレーンな表示では隠れ、チェックすると出ること、新版の表示に、チェックするまで帯もページの注記もサイドバーのバッジもラベルも無いことを確かめる。また、印を消した状態と付けた状態でそれぞれの版の変更をたどり、注記で示すページには、プレーンでは最初のブロックに、印を付けると注記に着くことを確かめる
- [x] 図の表題を直すと、変わるのは表題だけであり、図が 2 つ並ぶことはない — `build.diff-compare.test.ts` が、同じ画像のまま表題を `A figur` から `A figure` に直した AsciiDoc の図をビルドし、変更が表題の削除と追加（`Figure . A figur`、`Figure . A figure`。振られた番号は除く）だけであり、画像そのものは削除と追加ではなく変わらない対になることを確かめる
- [x] `sidebar.titleTransform` や `sidebar.titleFrom` だけを変えても変更は出ない。ページの前付けの `title` を変えると、そのページが並ぶ — `build.diff-compare.test.ts` が、新版だけに `sidebar.titleFrom: filename` と `stripNumberPrefix` の `sidebar.titleTransform` を設定してビルドし、どのページも対応が付いて変更が無いことを確かめる。また、前付けの `title` だけを変えたページが、どのブロックも変わらないまま、旧版のタイトルとともに変更ありになることを確かめる。`build.diff-output.test.ts` が、そのページが変更の一覧に新しいタイトルで並び、旧版のタイトルを示す注記が付くことを確かめる
- [x] 要素のあいだの空白は、ブロックにも変更にもならず、バーが示す変更の数は、印の付いたブロック、追加されたページと削除されたページ、前付けのタイトルだけが変わったページ、ブロックの変わらない移動をしたページの数と等しく、ナビゲーションはそのどれにも届く。片方の列を隠す表示では、見せる変更だけを数える — `build.diff-compare.test.ts` が、Markdown と AsciiDoc で、ブロックの間の空行がブロックにも変更にもならないことを確かめる。`build.diff-chromium.test.ts` が、左右で比較する表示のバーの数が、印の付いた 4 つのブロックと、追加、削除、移動、タイトル変更のページの数に等しいこと、前付けのタイトルだけが変わったページに「次へ」が注記で着くことを確かめる。列を隠す表示では、数は見せている変更のものになる。左右で 7 つと数えるフィクスチャは、旧版の表示では 4 つの削除と削除されたページで `– / 5` になる。ただ 1 つの削除を新版の表示が隠すフィクスチャは、そこでは移動だけで `– / 1` になる。上のフィクスチャは、新版の表示では変わったページ、追加、移動、タイトル変更の 4 つを数える
- [x] 左右に並べた表示で、入れ子のリスト、表、注意書き、コードブロック、図の周りが変わったフィクスチャのどれでも、変わっていないブロックが左右で同じ高さから始まり、ウィンドウの幅を変えたあとも同じである。変わっていないページは 1 つだけ出る。2 列が入らないほど狭い画面では、2 つの列が上下に並ぶ — `build.diff-chromium.test.ts` が、入れ子のリストと表が変わり、その下に注意書きとコードブロックがあるページで、表の行を含む変わらないブロックの組（セルは行に従う）がどれも 1px 以内に揃うことを、2 つの幅とサイドバーを畳んだ状態で確かめる。行の高さが左右で違う表（左では高い行が削除され、右では行が高くなる）で、変わらない行と表の後ろの段落が揃うことを 2 つの幅で確かめ、上下の段落が変わった mermaid の図の周りでも、両方の図が描かれたあとも幅を変えたあともすべての組が揃うことを確かめる。900px では旧版の列が新版の列の上に同じ左端と幅で並び、変わっていないページは列なしで 1 つだけ出る
- [x] サイドバーが、追加されたページを緑と `+`、削除されたページを赤と `−`、変更されたページをオレンジと `•`、移動したページを青と `→` で示し、どれも視覚的に隠したラベルを持つ。新版の表示では新版の、旧版の表示では旧版の並びとタイトルのサイドバーになる。バーはウィンドウの上端に、サイドバーと本文の上に固定される。削除されたページは、旧版のサイドバーでいた場所に、`//deleted` の後ろに旧版の route を続けた route で出る。その route や `//changes` を取るソースのページは `page/duplicate-route` になる — `build.diff-output.test.ts` が、サイドバーの各項目の記号とラベル、削除されたページがもとの場所にあること、2 つの版でページの順が違うときに旧版の表示のサイドバーが旧版の順になること、削除されたページの route や `//changes` を取るソースのページが `page/duplicate-route` で拒否されることを確かめる。`build.diff-chromium.test.ts` が、サイドバーの各バッジの記号と計算後の色（緑の +、赤の −、オレンジの •、青の →）と、各ラベルが視覚的に隠れるスタイルを読み、ページの先頭ではバーが上端にあってサイドバーと本文がその下にあり、スクロール後もバーが上端にあること、各表示がそれぞれのサイドバーだけを出し、旧版の表示では旧版の並びとタイトルになることを確かめる
- [x] 入れ子のリスト、表題と見出しの行と `colgroup` を持つ AsciiDoc の表、名前の無いブロック、`div.title` と `summary` を含むフィクスチャで、旧版の列を読み直すと同じ木になり、どのコンテンツモデルにも反しない — `build.diff-columns.test.ts` が、3 つの深さで項目を消した入れ子のリスト、表題と見出しの行と `colgroup` を持ち、変えたものと丸ごと消したものの AsciiDoc の表、名前の無いブロック、`div.title` と `summary`、それらを全部持つ削除されたページで、左右に並べた出力の旧版の列を読み直すと同じ HTML になり、どのコンテンツモデルにも反せず、ID が重複しないことを確かめる
- [x] 変わったページのページ内の目次が、左右で比較する表示では両方の版の見出しを、追加と削除に印を付け、それぞれの節の変更の数を添えて並べ、片方の版の表示ではその版の見出しを並べる。目次の見出しは、旧版の列でもその節を開く。ページの下の前後のページは、左右で比較する表示では出ず、片方の版の表示ではその版の順に従う — `build.diff-chromium.test.ts` が、左右で比較する表示の目次が両方の版の見出しを並べ、追加と削除に印を付けて節ごとの変更の数を添えること、新版の表示で見出しがその節を開くこと、旧版の表示の目次が旧版の見出しを、新版の表示の目次が新版の見出しを並べること、ページの下のほうにある旧版の列にしか無い見出しが、左右で比較する表示でも旧版の表示でも目次から開けることを確かめる。前後のナビは左右で比較する表示では隠れ、片方の版の表示では「次へ」がその版の順に従う
- [x] 旧版の列にしか無い見出しは ID を持たず、検索では旧版だけの表示でのみ見つかり、ハイライトは旧版の列にだけ付く。付け替えられずに残る旧版の木の ID が無い。新旧どちらにも pre-render の図があるフィクスチャと、ID を持つインラインの SVG を AsciiDoc のページの中で動かしたフィクスチャで、ID が重複せず、付け替えた参照——`url(#…)`、`href`、`<style>` のセレクタ、ID を名指す属性——がどれも自分の SVG の中で解決する — `build.diff-columns.test.ts` が、Markdown と AsciiDoc で旧版の列にしか無い見出しが ID を持たず、旧版の列に ID が 1 つも無いこと、両方の版に pre-render の図があるときと、AsciiDoc のページの中でインラインの SVG を動かしたときに、左右に並べた出力で ID が重複せず（旧版の図は旧版の接頭辞を持ち、旧版の ID はどれも付け替えられる）、`url(#…)`、`href`、`<style>` のセレクタ、`aria-labelledby` がどれもその SVG の中で解決することを確かめる。`diff/write.test.ts` は、旧版の接頭辞を持たないまま残った ID が、`internal/unexpected` を出す検査に引っかかることを確かめる。`build.diff-chromium.test.ts` は、旧版にしか無い見出しが、左右で比較する表示や新版の表示では見つからず、旧版の表示でだけ見つかり、ハイライトが旧版の列にだけ付くことを確かめる
- [x] LFS のポインタの 1 行目の例を含むページが `diff/lfs-pointer` にならない — `build.diff-earlier.test.ts` が、旧版の Markdown のページの囲みのブロックにポインタの 1 行目を、AsciiDoc のページのリスティングにポインタの全体を書いた差分をビルドし、どちらも組めることを確かめる。`isLfsPointer` は 1 行目だけのものと、見出しの後ろにポインタを書いたページをポインタと見なさず、CRLF や `ext-` の行を持つ本物のポインタはポインタと見なす
- [x] 文書自身の `~~取り消し~~` と生の `<ins>` が、どの表示でも出る — `build.diff-columns.test.ts` が、Markdown の `~~取り消し~~` と AsciiDoc の passthrough の生の `<ins>` が、変わらない段落でも変わった段落の中でも、左右に並べた出力の両方の列に印を付けられずに残ることを確かめる。`build.diff-chromium.test.ts` は、それらが 3 つの表示のどれでも、印の有無にかかわらず、見せる列のすべてに取り消し線と下線付きで出ることを確かめる
- [x] ref から取り出したツリーが、旧版の root の下のファイルについて、その ref をチェックアウトしたものと一致する。`export-ignore` のファイルと、あとで変えた `.gitattributes` を含めて確かめる。root の外には、設定ファイルのほか何も書き出さない。リポジトリの `git status` が前後で同じである。リポジトリのサブディレクトリからも、名前に `[` を含むディレクトリでも動く — `gitVersion.test.ts` が、`eol=crlf` と `export-ignore` の属性、`[draft]` というディレクトリ、root の外のコードを持つ `v1` をコミットし、そのあと `.gitattributes` を変える。`v1` を取り出したものは、root の下のどのファイルも、CRLF と `export-ignore` のファイルを含めて新しいクローンのバイト列と一致し、root の外には `monodocs.config.yml` のほか何も書かず、`git status --porcelain --ignored` は前と同じである。`docs/` から `[draft]` を入力にして実行すると、カレントディレクトリが旧版の中に写され、`[draft]/a.md` が読まれる
- [x] ファイルを指す入力の引数、旧版に無いファイルを指す `-c`、リポジトリの外に出る `-c` や root が、それぞれ [roadmap.md](roadmap.md) 7.3.1 のとおりに振る舞い、どれも既定値に戻らない。`-c` が無いとき、設定ファイルの無い旧版は既定値で組み、新版に無い設定ファイルを持つ旧版はそれで組む — `build.diff-options.test.ts` が、ファイルを指す入力を `diff.dir` で写し、旧版に無い `-c`、ツリーの外に出る `-c` や入力、ツリーの外に出る旧版の `root` や `input` がどれも `diff/outside-version` になり、既定値に戻らないことを確かめる。`-c` が無いとき、設定ファイルの無い旧版は新版のタイトルを取らず、新版に無い設定ファイルを持つ旧版はそれを取る。`gitVersion.test.ts` が本物のリポジトリで同じことを確かめる。ファイル 1 つの入力が取り出され、ref に無い `-c`、リポジトリの外の `-c`、コミットした `root: ..` がどれも `diff/outside-version` になる
- [x] ref の無い浅いクローンでは、エラーが `fetch-depth: 0` を名指す。git-lfs もそのフィルタも無いときに取り出した root の下の LFS のファイルのうち、ページが読むものが `diff/lfs-pointer` になる。ビルドが読まないものと、root の外のものはならない。フィルタが必須として設定されたまま git-lfs が無いときは、取り出しが `diff/git-failed` になる — `gitVersion.test.ts` が、`--depth 1` でクローンしたリポジトリで、無いタグが `fetch-depth: 0` を名指す `diff/ref-not-found` になることと、`filter.lfs.required` を設定したままプログラムが無いときに取り出しが `diff/git-failed` になることを確かめる。`program.diff.test.ts` が、git-lfs 無しでコミットしたポインタに `build docs --diff-from` を実行し、ページが読む画像ではビルドが `HEAD:docs/image.png` を LFS のポインタとして示して止まり、どのページも読まないアーカイブと root の外の画像では組めることを確かめる。`build.diff-earlier.test.ts` が、ポインタであるページ、画像、include がどれも `diff/lfs-pointer` になることを確かめる
- [x] 旧版の設定に今の monodocs が受け付けないキーがあるとエラーになり、`ラベル:パス` で示す。`sidebar.exclude` を使う旧版の設定が組め、読み替えの表が、1.0 での削除に備えてそれを `sources.exclude` に写す — `build.diff-earlier.test.ts` が、旧版の設定の未知のキーが `config/invalid` になり、一時ディレクトリではなく `v1.2:monodocs.config.yml` で示されることを確かめる。`sidebar.exclude` を使う旧版の設定が、警告なしに `sources.exclude` として読まれて組めること、`REMOVED_KEY_TRANSLATIONS` が `sidebar.exclude` を `sources.exclude` に写すこと、読み替えたキーの誤りがファイルに書かれた名前で報告されることも確かめる
- [x] 新旧で変わっていない、`{docdir}` を使う AsciiDoc のページが差分にならず、その include と画像は旧版のものが読まれ——`{docdir}` で書いたターゲットの include と画像を含め、旧版のページの行が黙って落ちることなく——、同じ ref からの 2 回のビルドが同じバイト列になる。新旧で変わっていない、`{doctime}` や `{localtime}` を使うページが差分にならず、`SOURCE_DATE_EPOCH` を設定すれば、差分のある 2 回のビルドが同じバイト列になる — `build.diff-criteria.test.ts` が、本文に `{docdir}` を持ち、相対と `{docdir}` で書いた include と画像、最後の行を持つ AsciiDoc のページを変えずにビルドし、変わっていないことを確かめる。旧版の `{docdir}` で include するファイルだけを変えると、その段落だけが変わる。旧版の相対パスの画像だけを変えるとその画像が変わる。`:data-uri:` のもとで `{docdir}` で書いた旧版の画像だけを変えても、`{docdir}` でインラインに書いた旧版の SVG だけを変えても変わる。どちらも Asciidoctor 自身が読むためである。`build.diff-earlier.test.ts` は、そのどちらでもない `{docdir}` の画像が、どのビルドも読まない絶対パスのターゲットとして、どちらの版でも新版の場所を `src` に持ち、それで比べられることを確かめる。旧版を 2 つの場所に置いた 2 回のビルドが同じバイト列になる。1 ミリ秒ごとに 1 時間進む時計のもとで、`{doctime}` と `{localtime}` を使う変わっていないページが変わらず、差分のある 2 回のビルドが `SOURCE_DATE_EPOCH` なしでは異なり、ありでは同じバイト列になる。`program.diff.test.ts` が `{docdir}` を使うページで `--diff-from v1` を 2 回ビルドし、同じバイト列を得る
- [x] `:sectnums:` を使う旧版の AsciiDoc を、`numbering.sections` を使う新版と比べてビルドでき、削除された見出しが番号を持たない — `build.diff-criteria.test.ts` が、`:sectnums:` を使う旧版の AsciiDoc のページを `numbering.sections: 3` の新版と比べ、最初の節を削除してビルドし、削除された見出しが並べた表示でも 1 列でも数字を持たず、旧版の列に節番号（Asciidoctor 自身が書く `1. ` を含む）が無いことを確かめる。何も削除しないときは、残った見出しがどれも変わらない対になる。`:sectanchors:`、`:sectlinks:`、`:toc:`（その項目も）でも、`Chapter 1. One` と書く本の章でも同じである。対になるのは、Asciidoctor が番号の周りに書く区切りも番号と一緒に除くためである。題そのものが持つ先頭の点（`.NET`）は区切りではないので、題に残る。修正前は区切りが見出しの一部として読まれ、番号の付け方を切り替えるとすべての見出しが変更になっていた
- [x] `client` モードで、新版の最後の図と一緒に消した図が描かれる。`pre-render` モードで、図のある旧版を Mermaid を切った新版と比べてビルドできる — `build.diff-output.test.ts` が、Mermaid の図のある旧版のページを図の無い新版と、既定の `client` モードでビルドし、削除された `pre.mermaid` が `<del>` の中にあり、ランタイムの `.run(` がファイルにあることを確かめる（AsciiDoc の表のセルにある旧版の図も同じ）。`build.diff-chromium.test.ts` は、旧版の列の図が、その列を見せたあと Chromium で描かれることを確かめる。`build.diff-earlier.test.ts` は、図のある旧版を `mermaid.enabled: false` と `mode: pre-render` の新版とビルドし、ビルドが通り、pre-render が 1 回呼ばれ、旧版のページに `<svg>` があることを確かめる
- [x] PDF の出力と差分の組み合わせが、PDF が `-f pdf`、`-f both`、`output.format` のどれから来ても `diff/unsupported` になる。`watch`、`serve`、`validate` はこのオプションを未知のものとして拒み、`watchSite`、`serveSite`、`validateSite` は `diff` を拒む — `build.diff-options.test.ts` が、`-f pdf`、`-f both`、`output.format: pdf`、`diff.pdf` がどれも `diff/unsupported` になること、`watchSite` と `serveSite` がそれで `diff` を拒み、`validateSite` がそれをただ 1 つのエラーとして報告することを確かめる。`program.diff.test.ts` が、`--diff-from` と `--diff-from-dir` が `watch`、`serve`、`validate` に未知のオプションであることを確かめる
- [x] 同じ新旧の入力から同じバイト列の HTML ができること、差分を出さないビルドが、既定のテーマの `app.js` を除き、`siteDataJson` のラベルも含めて、この機能の前と同じバイト列になることを、テストが確かめる。新旧が共有する画像と、2 つのページで同じブロックを削除した場合を含めて、サイズの報告の各行の合計がファイルの大きさになる — `build.diff-output.test.ts` が同じ 2 つの版を 2 回ビルドして同じバイト列を得ること、新旧が共有する画像と 2 つのページで削除した同じ段落があっても、サイズの報告の内訳の合計がファイルの大きさになることを確かめる。`build.diff-criteria.test.ts` が、テーマの `app.js` を差し替えて 0.17.2 で出力をバイト単位で測った 2 つの文書（`numbering.sections` と、`lang: ja` とラベルのある `:sectnums:`）をビルドし、大きさと SHA-256 を確かめ、既定のテーマでの出力がそれに既定の `app.js` を入れたものであること、`siteDataJson` のラベルが 0.17.2 と同じであることを確かめる。`lang: ja` のものは、`ja` のラベル表がラベルだけを変える 0.19.0 のために測り直した。どちらも、hast-util-to-text 4.0.3 が検索用テキストで表のセルと行を区切り、それ以外は変えない 0.20.0 のために測り直した
- [x] `numbering.sections` が有効なとき、表示されるどの番号も、差分の無いビルドで同じページが得る番号と同じである — `build.diff-criteria.test.ts` が `numbering.sections` のもとで番号付きの 2 ページの間のページを削除し、次のページを変え、ページを 1 つ足して、本文と、並べた表示および新版のサイドバーのどの番号も、差分の無いビルドで同じページと見出しが得る番号と同じであり、削除されたページと旧版のサイドバーには番号が無いことを確かめる
- [x] 変更の一覧は左右で比較する表示のサイドバーにだけ載り、そこから片方の版の表示を選ぶと、その版の最初のページを開く — `build.diff-output.test.ts` が、変更の一覧が左右で比較する表示のサイドバーにだけ載ることを確かめる。`build.diff-chromium.test.ts` が、最初のページが新旧で違う（旧版の最初のページが削除された）フィクスチャで、そこから旧版の表示を選ぶと `//deleted/a` を、新版の表示を選ぶと `/b` を開くことを確かめる
- [x] 変更の一覧のページ ID が、`diff-changes.md` というページとも、記事の ID と一致する ID の見出しとも衝突しない。変更の一覧は検索にも前後のナビゲーションにも入らない。バーのナビゲーションは、ページを出したあとにそれぞれの変更に着く — `build.diff-output.test.ts` が、変更の一覧に `diff-changes.md` というページとも、記事と同じ ID の見出しとも衝突しないページ ID を、独自のテンプレートでも与え、隠したページとして印を付け（既定のテーマの検索と前後のナビはそれを外す。`app.search.test.ts`、`app.v04.test.ts`）、旧版の表示の検索を旧版のページに限ることを確かめる。`build.diff-chromium.test.ts` が、バーが別のページの 40 段落下にある変更に移ると、左右で比較する表示でも片方の版の表示でも、その変更がビューポートに入ること、片方の版の表示で最初のページから「前へ」を押すと変更の一覧ではなく最後の変更に回り、最初のページの下に前のページが出ないことを確かめる
- [x] 既定のテーマの `app.js` に加わるのは検索の口（`window.__monodocsSearchPages`）だけである。検索は旧版の表示では旧版を、それ以外では新版を対象にし、表示を変えると検索し直し、検索していない列にハイライトを残さない — 0.17.2 から、既定のテーマの `app.js` は検索の口のぶんだけ変わり、`template.html` と `style.css` は変わっていない。`app.search.test.ts` は、検索の口が渡されたページを検索し、null や配列でないものを渡すと文書自身のページに戻り、検索欄に語があれば検索し直し、空なら何も描かないことを確かめる。`build.diff-chromium.test.ts` は、旧版にしか無い語を入力し、左右で比較する表示では結果が無く、旧版の表示では `/a` が出て、新版の表示ではまた無いこと（検索欄の語はそのまま）を確かめる。結果を開くとハイライトは旧版の列にだけ付き、表示を変えるとそこから消え、文書自身の `mark.search-hit` は残る
- [x] `template.html`、`style.css`、`app.js` を自前で持つ独自テーマでも、バー、印、ナビゲーションが出る — `build.diff-chromium.test.ts` が、自前のテーマ（必須のトークンだけのテンプレート、1 つのスタイル規則、hash で切り替える `app.js`）でビルドし、バーが上端に固定され、追加と削除の帯が付き、「次へ」がページをまたいですべての変更をたどり、新版の表示で旧版の列が隠れることを確かめる
- [x] コマンドのリファレンスと、[architecture.md](architecture.md) の単一 HTML の不変条件が、英語と日本語で差分を説明する——コマンドのリファレンスの `build` の節に 2 つのオプションと差分の節を足し、architecture.md の単一 HTML の不変条件に差分の不変条件を足した
- [x] 「1.0 が凍結するもの」のページ（[roadmap.md](roadmap.md) 12.4）が、2 つのオプション、新しい診断のコード、新しい `html.labels` のキー、アドレスとしての `//changes` と `//deleted` の route、変更の一覧と削除されたページのページ ID の決め方、`data-monodocs-diff`、`data-monodocs-diff-block`、`data-monodocs-diff-page`、`data-monodocs-diff-pair` の属性を載せ、`surfaces.test.ts` が通る——「そのほかに凍結するもの」に載せ、例は `surfaces.test.ts` が `diff/changes.ts` と照らし合わせる

**ドキュメントとテスト**

- [x] [testing.md](testing.md) が、新しいテストを英語と日本語で載せる——差分のテストと、`app.search.test.ts` の検索の口

**リリース**

既存の文書には何も起きないので、0.13.0 と 0.14.0 と同じく、ベータを通さずに `latest` に出す。

- [x] ドキュメントサイトの CI ガイドが、英語・日本語とも、`v0.18.0` タグを作る前のバージョン変更そのものの中で `monodocs@0.18.0` に固定する — `site/docs/ci.md` と `site/ja/docs/ci.md` の 4 か所ずつを、CLI を 0.18.0 に上げる変更の中で固定した
- [x] `verify-published.yml` に 0.18 の判定と、フィクスチャのリポジトリのタグとディレクトリから差分を組む手順を足し、以下より前にマージする — 判定は公開した版から `SUPPORTS_V018` を読む。手順は、自分で作ったリポジトリにフィクスチャをコミットしてタグを付け、段落を変えてページを足した 2 つ目のコミットを作り（`v1` が `HEAD` と別のコミットになるように）、`--diff-from v1` と、写しに対する `--diff-from-dir` で差分をビルドする。どちらの版の名前でも変更の一覧が出ること、バー、削除と追加の段落の印、変わらない段落が両方の列で対になってどちらにも印が付かないこと、追加されたページが変更の一覧の追加されたページの節に載ること（サイドバーのリンクではなく、一覧が書くリンクで）を確かめ、差分の無いビルドに差分が入らないこと、`--diff-from` と PDF の組み合わせが理由を示して止まり、ファイルを書かないことも確かめる。開発用イメージでこのツリーの CLI に対して手元で走らせ、手順は通り、判定は 0.18.0 で `true` になった。ランナーで初めて走ったのは 0.18.0 の検証のときで、Linux と Windows で通った
- [x] `0.18.0` を `latest` タグで公開し、リリースノートに `--diff-from` と `--diff-from-dir` を紹介し、それを使わないビルドは何も変わらないことを書き、`dist_tag: 0.18.0` で走らせた `verify-published.yml` で Linux x64 と Windows x64 で検証する。既定の `next` は 0.17.2 を指したままで、0.18 の手順をすべて飛ばしたまま通ってしまうので使わない。0.18 の手順が飛ばされずに走ったことを確かめる — 2026-10-29 に #236 から公開した。リリースノートでは 2 つのオプションを紹介し、それを使わないビルドは `app.js` の検索の口とフッターの版を除いて 0.17.2 と同じ HTML を書くと記した。`dist_tag: 0.18.0` で走らせた `verify-published.yml` は Linux と Windows で通り、0.18 の手順（自分で作るリポジトリのタグとディレクトリからの差分）はどちらでも飛ばされずに走った
- [x] `v0.18.0` のリリースバイナリを `verify-release-binaries.yml` で両プラットフォームについて検証する — リリースが走らせた実行が、両プラットフォームで通った
- [x] Node.js の無い Linux x64 ホストで、公開した `v0.18.0` のアセットに [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) を実行する — Node.js の無い `debian:stable-slim` のコンテナで、公開した `v0.18.0` のアセットに対して 16 件すべてが通った
- [x] リリースした Linux バイナリが組んだ差分を、目視ではなく操作して確かめる。3 つの表示、前後の移動、サイドバーの印、変更の一覧である — `.sha256` で確かめ、`0.18.0` を返す公開した Linux のアセットで、Node.js の無いコンテナの中で `examples/diff/en` と `examples/diff/ja` を `--diff-from-dir ../earlier` で組んだ。HTTP で配信して Chromium で操作し、各言語で 22 件の確認が通った。文書が `Changes 1.0 → 2.0` という題の変更の一覧で開き、追加、移動、変更、削除の節があり、リンクがそのページを開くこと。旧版の表示は新版の列を、新版の表示は旧版の列を隠し、左右の表示は両方を出すこと。「次へ」が 31 の変更を `1 / 31` から `31 / 31` までたどって一巡し、「前へ」で戻ること。サイドバーが追加を緑の `+`、削除を赤の `−`、変更をオレンジの `•`、移動を青の `→` で、それぞれ別の色で示すこと。スクリプトのエラーが無く、失敗したリクエストはブラウザ自身の `favicon.ico` だけであること
- [x] Windows 11 ホストで、公開した `v0.18.0` のアセットに [`scripts/verify-windows-binary.ps1`](../../scripts/verify-windows-binary.ps1) を実行する — Windows 11 ホストで 16 件すべてが通った。アセットは公開した `.sha256` で確かめ、空白と日本語を含むパスからのビルドも通った。ホストの `PATH` には Node.js があったので、この実行はバイナリが Node.js 無しで動くことを示してはいない。バイナリは自分の実行環境を持ち `PATH` を見ず、同じリリースの Linux のアセットは Node.js 無しで通った
- [x] 人にしか答えられない Windows での確認。空白と日本語を含むパスにあり、`core.autocrlf` を設定し、LFS のファイルを持つリポジトリで `--diff-from` を使って組んだ差分、生成した HTML の Edge での見え方、`serve --open` が既定のブラウザを開くこと、ブラウザでダウンロードしたアセットの Mark of the Web と SmartScreen — Git 2.42.0.windows.2 と git-lfs 3.4.0 の Windows 11 ホストで確かめた。`%USERPROFILE%\monodocs diff 検証` に `core.autocrlf true` と LFS で追跡するファイルを持つリポジトリを新しく作り、段落を変えてページを足した後のコミットに対して、リリースしたバイナリで `--diff-from v1` を組んだ。Edge では、文書が `Changes v1` で開いて追加と変更のページが並び、サイドバーがそれらに `+` と `•` を付け、変更のページは左右に並んで、削除した段落が赤い取り消し線で、足した段落が緑で示された。取り出しが CRLF を書いても、変わらない段落は同じ高さで印が付かず、片方の版の表示はもう一方の列を隠し、文字化けは無かった。`serve --open` は配信するページを既定のブラウザで開いた。Edge でダウンロードしたアセットには `Zone.Identifier` のストリームが無く、Mark of the Web は付いておらず、エクスプローラーからダブルクリックしても SmartScreen の画面は出なかった。0.17.0 と同じである。ダウンロードを `.sha256` と照らす README の PowerShell の 1 行を Windows で初めて実行し、アセットでは `True`、1 行足した写しでは `False` になった
- [x] `next` の dist-tag を `0.18.0` に移し、デプロイした CI ガイドが英語・日本語とも `monodocs@0.18.0` に固定していることを確かめる — `next` と `latest` はどちらも `0.18.0` を指し、デプロイした CI ガイドは各言語で `monodocs@0.18.0` を 4 か所固定し、ほかの版は残っていない。差分のサンプルも両言語でデプロイされた

### v0.19: 1 列の表示と、文書を開いたときの表示

このマイルストーンは [roadmap.md](roadmap.md) が定義し、下の一覧で追う。

- [x] 1 列の表示では、変わったページが、削除されたブロックをそれぞれもといた場所に `del` の印付きで、追加されたブロックを `ins` の印付きで持つ新版として出る。追加されたページは注記の下に新版のページを、削除されたページは注記の下に旧版のページを見せ、どちらもブロックごとの印を付けない — `build.diff-columns.test.ts` が、削除がもといた場所に、追加より先に書かれ、戻したブロックが組の番号を持たないことを確かめる。`build.diff-chromium.test.ts` は、1 列の表示が新しい版の列だけを見せ、そこにフィクスチャの削除された 4 つのブロックがあること、追加されたページには注記で届くこと、削除されたページの注記が以前のページの上に出ることを確かめる
- [x] 1 列の表示で、各深さで項目を削除した入れ子のリスト、表題・見出し行・`colgroup` を変えた AsciiDoc の表、ほかのセルの `rowspan` の下で削除した行、削除した匿名ブロック、削除した注意書き、削除した `div.title` と `summary` を含むフィクスチャの出力が、読み直して同じ木になり、どのコンテンツモデルにも反しない。削除された入れ子の項目は自分の深さに出て、番号付きのリストの項目や脚注を削除しても、新版の項目と脚注はどれも新しい番号を示す — `build.diff-columns.test.ts` が、以前の版の列を確かめるところ（各深さの入れ子のリスト、表題と見出し行を変えた AsciiDoc の表と丸ごと削除した表、`rowspan` の下の行、匿名ブロック、`div.title`、`summary`）ではいつも 1 列も確かめ、削除した注意書きが表題とともに複製されることも確かめる。番号付きのリストの項目と GFM の脚注を削除しても、新しい項目は `value="1"`、`value="2"` を持ち、参照は `1` と読める
- [x] 左右に並べた表示と片方の版の表示では、新版の列に書き込んだ削除ブロックも、それを収めるために複製した入れ物も、それと一緒に複製したものも、Chromium で見えない。v0.18 で高さをそろえたフィクスチャで、変わっていないブロックはどれも両方の列で同じ高さから始まる。注意書きの最初と最後のブロックの削除、ページの最初の見出しの置き換え、`nth-child` で縞を付けた表の行の削除があっても、新版の表示では、どのブロックも差分の無い同じビルドと同じ位置にある — `build.diff-chromium.test.ts` が、左右に並べた表示でも新しい版の表示でも、1 列の表示を見せる前もあとも、新しい版の列に削除ブロックが無く、変わっていない組が揃ったままで、新しい版の表示が、縞も含めて差分の無いビルドとブロックごとに同じに並ぶことを確かめる。そのために、1 列のブロックをページの構造から外し、列の見出しの直後に来るページの最初の見出しに上の余白を付けないようにした。差分の無いページでもその余白は無いからである
- [x] 事前描画した図を削除したとき、ID を持つインラインの SVG を削除したとき、新版の見出しへリンクしたときにも、文書に重複した ID が無い。新版の見出しへのリンクは、どの表示でもその見出しに届く — `build.diff-columns.test.ts` が、事前描画した図とインラインの SVG を削除し、ブロックを戻したすべてのページで ID が重複せず、1 列の側の ID がどれも `inline-…` で、SVG の参照がどれも解決し、新しい版の見出しへのリンクがその ID を指すことを確かめる
- [x] 4 つの表示のそれぞれで、バーの数が見せる変更の数に等しく、削除されたブロックを 2 度数えず、「次へ」と「前へ」がそのすべてに届いて一巡する。左右に並べた表示と 1 列の表示では、チェックが入ったまま変えられない — `build.diff-chromium.test.ts` が、フィクスチャの 7 つの変更を 1 列の表示でも左右の表示と同じく `1 / 7` からたどって最初に戻り、チェックが入ったまま固定されることを確かめる。ほかの 3 つの表示は既存のテストがたどる
- [x] 1 列の表示では、ページ内の目次がその列の見出しを、追加と削除の印と節ごとの変更の数を付けて並べる。サイドバーは差分のもので、変更の一覧を載せ、ページの下の前後のページは出さない — `build.diff-chromium.test.ts` が、残った見出しと削除された見出しが印と数を付けて目次に並び、差分のサイドバーが出て、`#page-nav` が隠れることを確かめる
- [x] 1 列の表示では検索が新版を対象にし、そのハイライトは削除されたブロックに付かない — `build.diff-chromium.test.ts` が、両方の版にある語の検索結果を開き、新しい版の列ではハイライトされ、削除された段落ではされないことを確かめる
- [x] `client` モードでは、どの表示でも、削除された図は表示が見せる列で描かれ、隠れている図は描かれない — `build.diff-chromium.test.ts` が、1 列の表示で開いた文書で削除された図がそこに描かれ、以前の版の列の図は描かれず、左右の表示にすると本来の大きさで描かれることを確かめる。スクリプトが動く前に最初の描画が拾った図が、そのあと隠れる列で描かれて大きさ 0 と測られていたので、バーは文書を読んでいる最中に表示を決めるようにした
- [x] `html.diffViewDefault` の 4 つの値のそれぞれで文書がその表示で開き、`current` と `earlier` では変更の一覧ではなくその版の最初のページで開く。それ以外の値は 4 つを示す `config/invalid` になる。差分の無いビルドではこのキーがどのバイトも変えず、旧版の設定にあっても使われない。選んだ表示は、ファイルを開き直すと保たれない — `build.diff-chromium.test.ts` が、それぞれの値で組んだ文書がその表示で開き、`current` と `earlier` では `/a` で開き、別の表示を選んでも開き直すと同じ表示になること、その版の最初のページから「戻る」で文書を離れること、旧版の表示では最初から旧版を検索することを確かめる。`config.test.ts` は `both`、`new`、`true` が 4 つを示す `config/invalid` になることを、`build.diff-output.test.ts` は差分の無いビルドがこのキーで変わらず、旧版の設定の値が使われないことを確かめる
- [x] 差分の無いビルドが、生成した HTML が名乗る版番号、既定のテーマの `app.js` のコメント 1 行、`lang: ja` での `ja` の表のラベルとブランディングの行の `lang="en"` を除いて、`siteDataJson` のラベルも含めて 0.18.0 と同じバイト列になることをテストで確かめる。削除されたブロックが両方の列に出るとき、サイズの報告の各行の合計がファイルの大きさになる — `build.diff-criteria.test.ts` が、0.17.2 で測り 0.18.0 も書いた `numbering.sections` の文書を、`ja` の表を戻したときに文言を直したコメント 1 行のある既定のテーマの `app.js` を除いて、引き続きバイト単位で同じに得る。`lang: ja` の文書は、`ja` の表を戻す直前のコミットとその変更でビルドすると、ラベルとブランディングの行の `lang="en"` だけが違い、その新しい値と `siteDataJson` のラベルを 0.19.0 のものとして固定する。`build.diff-output.test.ts` のサイズの報告は、同じ段落を 2 つのページで削除したとき 1 列用の写しを含んでも合計が合う
- [x] `lang: ja`、`ja-JP`、`JA` では、`generatedBy` 以外のすべてのラベルが、テンプレート、`siteDataJson`、フッター、PDF の表紙、印刷する目次で `ja` の表から来る。差分のあるビルドでは差分のラベルもそうなる。`generatedBy` は `Generated by` で、`html.labels` が設定しない限りその行に `lang="en"` が付く。`html.labels` は `ja` の表のどのエントリも差し替えられる。`lang: fr` と私用のタグは `en` のラベルと、ビルドごとに 1 度の `lang/no-label-table` になり、`lang: en` は警告を出さず、既定のテーマの `app.js` のコメント 1 行を除いて以前と同じバイト列になる（[roadmap.md](roadmap.md) 23.4） — `labels.test.ts` が、2 つの表と 2 つの差分の表がそろっていること、主言語サブタグでの照合、フォールバックとその警告、`generatedBy` とその行に印が付く条件、どちらの表の上にも上書きが載ることを確かめる。`build.lang.test.ts` は `lang: ja` をビルドしてテンプレートと `siteDataJson` に日本語を見つけ、ブランディングの行が `ja-JP` では `Generated by` で `lang="en"` と印され、`en`・`fr`・書き手自身の `generatedBy` では印されないこと、`lang: fr` が 1 度警告することを確かめる。`build.documentmeta.test.ts`、`build.pdfbands.test.ts`、`build.pdftoc.test.ts` は `lang: ja` でバージョン、表紙、目次を見つける。`build.diff-output.test.ts` は差分のラベルが `lang: ja` では `ja` の表から、`lang: fr` では英語になることを確かめる。`init.test.ts` は日本語の雛形をビルドしてこのページの内容を見つける。`build.diff-criteria.test.ts` は、テーマの `app.js` を差し替えて、`numbering.sections` の文書がバイト単位で変わらないことを確かめる
- [x] 設定のリファレンスが、`lang` が再びラベル表を選ぶことを説明し、ラベルの表に `ja` の列を戻し、写すためのブロックを取り除く。「1.0 が凍結するもの」のページが `lang/no-label-table` を挙げ、ラベルの既定値を `lang` が選ぶ表とする。どちらも英語と日本語で行う — `site/docs/configuration.md` と `site/ja/docs/configuration.md` が 2 つの表に `ja` の列を持たせ、任意のトークンに `{{generatorAttrs}}` を挙げる。`surfaces.test.ts` はラベルの既定値が「`lang` から」であることと診断コードを確かめる
- [x] 設定のリファレンス、コマンドのリファレンス、[architecture.md](architecture.md) の差分の不変条件——SVG はそれぞれの列で専用の接頭辞で付け替える——が表示とキーを説明し、「1.0 が凍結するもの」のページが、英語と日本語で `html.diffViewDefault` とその既定値、2 つのラベルを載せ、`surfaces.test.ts` が通る — `site/docs/surfaces.md` と `site/ja/docs/surfaces.md` のキーに `html.diffViewDefault`（`side-by-side`）、ラベルに `diffViewInline` と `diffViewInlineHint` を載せた

**ドキュメントとテスト**

- [x] [testing.md](testing.md) が、新しいテストを英語と日本語で載せる

**リリース**

差分を出さないビルドは、既定のテーマの `app.js` のコメントと `lang: ja` のビルドのラベルを除いて何も変わらないので、0.18.0 と同じく、ベータを通さずに `latest` に出す。

- [x] ドキュメントサイトの CI ガイドが、英語・日本語とも、`v0.19.0` タグを作る前のバージョン変更そのものの中で `monodocs@0.19.0` に固定する — `site/docs/ci.md` と `site/ja/docs/ci.md` の 4 か所ずつを、CLI を 0.19.0 に上げる変更の中で固定した
- [x] `verify-published.yml` に 0.19 の判定と、`html.diffViewDefault: inline` で差分を組み、ブラウザで操作して、文書が 1 列の表示で開き、新版の列に削除されたブロックが見えることを確かめる手順を足し、以下より前にマージする。判定は日本語のラベルと一緒に入り、0.19 からは `lang: ja` での消去ボタンの名前を再び日本語と期待する — 「One column, and the view a document opens in (0.19)」が、`lang: ja` と `html.diffViewDefault: inline` でディレクトリから差分を組み、Chrome で、文書が 1 列の表示で開いてボタンが押され `1 列` と書かれていること、変わったページで旧版の列が隠れ、削除された段落が新版の列で追加された段落より前に見えることを確かめる
- [x] `0.19.0` を `latest` タグで公開し、リリースノートに 1 列の表示と `html.diffViewDefault` を紹介して、`lang: ja` のビルドは `Generated by` を除いて再び日本語のラベルになること、差分を出さないビルドはそれ以外は何も変わらないことを書き、`dist_tag: 0.19.0` で走らせた `verify-published.yml` で Linux x64 と Windows x64 で検証する。0.19 の手順が飛ばされずに走ったことを確かめる — GitHub のリリースとして公開した。GitHub Actions の遅延でリリースのワークフローは 9 分遅れて起動し、npm のジョブは `npm` 環境を承認してから走り、`latest` は `0.19.0` を指す。検証は両方のランナーで通り、「One column, and the view a document opens in (0.19)」、0.18 の差分の手順、0.16 の消去ボタンの手順がどれも飛ばされずに走った
- [x] `v0.19.0` のリリースバイナリを `verify-release-binaries.yml` で両プラットフォームについて検証する — リリースが起動した実行は、npm のジョブが承認を待つあいだにアセットを待ちきれずに失敗した。バイナリはそのジョブの後にビルドされるためである。添付されてから手動で走らせ直し、両プラットフォームで通った。アセットは今後 2 時間まで待つ
- [x] Node.js の無い Linux x64 ホストで、公開した `v0.19.0` のアセットに [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) を実行する — Node.js の無い `debian:stable-slim` のコンテナで、公開した `v0.19.0` のアセットに対して、16 の確認がすべて通った
- [x] リリースした Linux バイナリが組んだ差分を、0.18.0 と同じく目視ではなく操作して確かめる。開いたときの表示、4 つの表示、前後の移動、サイドバーの印、変更の一覧である — `.sha256` で照合し `0.19.0` を名乗る公開した Linux のアセットで、Node.js の無いコンテナの中で `examples/diff/en` と `examples/diff/ja` を `--diff-from-dir ../earlier` で組み、`html.diffViewDefault: inline` を足してもう一度組んだ。HTTP で配信し、[`scripts/verify-diff-browser.mjs`](../../scripts/verify-diff-browser.mjs) で Chromium を操作して、各言語で 33 の確認が通った。文書が左右に並べる表示で `Changes 1.0 → 2.0`（`変更点 1.0 → 2.0`）という変更の一覧で開き、4 つの節があり、リンクがそのページを開くこと。4 つの表示がそれぞれの列を見せ、1 列の表示では新版の列に削除されたブロックが出ること。左右に並べる表示でも 1 列の表示でも、「次へ」がサンプルの持つ 31 の変更を `1 / 31` から `31 / 31` まで、一歩ごとに表示中のページで別の変更に印を付けて進み、一巡して最初の変更に戻り、「前へ」が最後の変更に戻ること。サイドバーの 4 つの印が 4 つの色であること。`inline` のビルドが 1 列の表示で開き、ボタンが `Inline`（`1 列`）と読めること。スクリプトのエラーが無く、失敗したリクエストはブラウザ自身の `favicon.ico` だけであること。最初の確認では「次へ」のあとに決まった時間だけ待ち、数が書かれる前に読んだものがあった。スクリプトは数が書かれるのを待ち、数をページが名乗る総数ではなく 31 の変更と比べる
- [ ] Windows 11 ホストで、公開した `v0.19.0` のアセットに [`scripts/verify-windows-binary.ps1`](../../scripts/verify-windows-binary.ps1) を実行する — Node.js のある Windows Server のランナーで 2 回、Mark of the Web と `serve --open` を含む 18 の確認がすべて通った。Windows 11 ホストでの実行が残り、署名していないバイナリに対する Smart App Control もそこで確かめる
- [ ] 人にしか答えられない Windows での確認。0.18.0 で確かめたこと——空白と日本語を含むパスにあり、`core.autocrlf` を設定し、LFS のファイルを持つリポジトリで `--diff-from` を使って組んだ差分、生成した HTML の Edge での見え方、`serve --open` が既定のブラウザを開くこと、ブラウザでダウンロードしたアセットの Mark of the Web と SmartScreen——に加え、1 列の表示を Edge で読むこと — SmartScreen と HTML の見た目以外は手順にし、Windows のランナーで 0.19.0 に対して走らせて通った。`verify-published.yml` が `diff 作業 dir` で `core.autocrlf` を true にし、画像を LFS に置いて差分を組み、改行と LFS の画像が差分にならないことを確かめ、差分のサンプルを Edge で操作して各言語で 33 の確認を通し、各表示のスクリーンショットを残す。`verify-windows-binary.ps1` は、ブラウザでダウンロードしたファイルに付く Mark of the Web を付けたバイナリを端末から実行し、`serve --open` が配信したアドレスで Edge を起動することを確かめる。ブラウザでダウンロードしたものの SmartScreen、生成した HTML の Edge での見え方、スクリーンショットをざっと見ることが残る
- [x] `next` の dist-tag を `0.19.0` に移し、デプロイした CI ガイドが英語・日本語とも `monodocs@0.19.0` に固定していることを確かめる — `next` も `latest` も `0.19.0` を指し、デプロイした CI ガイドは各言語で `monodocs@0.19.0` に 4 か所固定し、ほかの版は残っていない

### v0.20: 変更されたブロックの中の語と文字

このマイルストーンは [roadmap.md](roadmap.md) が定義し、下の一覧で追う。

- [x] [roadmap.md](roadmap.md) 7.3.6 で実測した例が記録どおりに出て、テストがそれを固定する — `diff/text.test.ts` が実測した 5 組を揃え、それぞれを 7.3.6 の記録どおりに、一致する部分の周りに `[-…-]` と `{+…+}` を置いて書き、半分未満しか残らない書き換えた段落をまるごと示す
- [x] 日本語と英語が混ざる段落で、1 語だけを直した変更がその語だけの差分として出る — `build.diff-inside.test.ts` が `設定ファイルの path を変更する。` を `folder` に変えてビルドし、その語だけに印を付ける
- [x] ZWJ でつないだ絵文字と国旗を割らない。文字種とクラスタの表は 1 つの Unicode のバージョンから生成し、表とデータファイルが食い違えばテストが失敗する — `diff/graphemes.test.ts` が表を同梱の Unicode 18.0.0 のファイルと照らし、GraphemeBreakTest.txt のすべてのケースを走らせる。`build.diff-unicode.test.ts` は ZWJ でつないだ絵文字を、そのままの国旗の隣でまるごと置き換える
- [x] ビルドが振る番号の変わった見出しの組が、番号に差分を出さない — `build.diff-inside.test.ts` が AsciiDoc の `:sectnums:` の見出しの番号を 2 から 3 に変え、変わった語にだけ印を付ける
- [x] 太字の中の削除が `<del>` の中でも太字であり、ID もリンクも持たない — `diff/write.test.ts` がマークアップを固定する。ID を持つ太字の中で削除され、太字の無い場所に置く並びは ID の無い太字として複製し、リンクの中で削除され、リンクの外に置く語はリンクにせずに書く
- [x] 言語指定の無いコードブロックと、`highlight.enabled: false` のときのコードブロックでも、変わった行に行の単位で印が付く — `build.diff-inside.test.ts` が言語のあるブロックと無いブロックを、ハイライトの有無それぞれでビルドし、変わった行をそれぞれ丸ごと示す
- [x] 変更された段落を旧版の表示で見ると、旧版の段落として読め、1 列の表示では、対になったブロックが中に差分を持つ 1 つのブロックとして 1 度だけ出る — `build.diff-chromium.test.ts` が変更された段落を 4 つの表示で読む。旧版の表示では旧版の語だけが打ち消し線なしで出て、1 列では削除された語が戻ったブロックが 1 度だけ出る
- [x] 古い Node が知るより新しい Unicode の版で割り当てられた文字と、`क्ष` のようなデーヴァナーガリーの結合子音を含めて、同じ新旧の入力から、ICU と Unicode の版が異なる 2 つの Node のバージョンで、同じ差分の印ができる — PR CI が `build.diff-unicode.test.ts` を Node 22.12.0（ICU 76.1、Unicode 16.0）と 22.23.2（ICU 78.2、Unicode 17.0）で走らせる。その入力は、新しい方の Node の `\p{L}` だけが文字と読む U+323B0 と、U+A7CE を中に持つ変わる語を持ち、どちらも固定したマークアップを出す。`\p{L}` で文字を読むトークン分割は Node 22.12.0 で失敗する
- [x] 「1.0 が凍結するもの」のページが、英語と日本語で `data-monodocs-diff-block="changed"` を載せる — #255 で書き出しと一緒に加え、`data-monodocs-diff-pair` も変更された組に付くとした

**依存**

- [x] #245 で Dependabot が提案したマイナーとパッチの更新を、KaTeX と Mermaid を除いて #248 で取り込む。hast-util-to-text 4.0.3 は検索用テキストで表のセルと行を区切り、固定している差分を出さないビルドの 2 つの入力が変わるのはその 1 バイトだけである（Shiki 4.6.0 は一部の言語のコードの色分けも変えるが、どちらの入力もそれを持たない）。KaTeX は 0.18.11 のままにし、それを同梱する Mermaid のランタイムと一緒に手で動かす
- [x] Mermaid を 12.3.0 にし、ランタイムの表記を作り直し、固定している CDN のランタイムもそれに合わせ、[roadmap.md](roadmap.md) 21.3 の記録どおりに測る。DOMPurify は #229 を外れる 3.4.17、ELK は EPL-2.0 のもとの `elkjs@0.12.0`、uuid は無くなり、KaTeX は 0.18.11 のままで、`examples/en` と `examples/ja` の図はどれも 12.2.0 で描いたものとピクセル単位で同じである

**ドキュメントとテスト**

- [x] [testing.md](testing.md) が、新しいテストを英語と日本語で載せる

**リリース**

変わるのは、差分を出すビルドで変更されたブロックの中の見え方と、差分を出さないビルドでは上の依存の更新が変えるところだけであり、1.0 の前には 12.4 は版をまたいで同じ出力を約束しないので、0.19.0 と同じく、ベータを通さずに `latest` に出す。

- [x] ドキュメントサイトの CI ガイドが、英語・日本語とも、`v0.20.0` タグを作る前のバージョン変更そのものの中で `monodocs@0.20.0` に固定する
- [x] `verify-published.yml` に 0.20 の判定と、1 語だけ変えた段落を含む差分を組む手順を足し、以下より前にマージする — 「A word changed inside a paragraph (0.20)」が、1 語ずつ変えた英語と日本語の段落の差分を組み、Chrome で、それぞれが両方の列で語に印の付いた 1 つの変更されたブロックになり、1 回と数えられ、1 列で 1 度だけ出ることを確かめる。差分の見本のブラウザでの確認は、0.20 からは 27 の変更、それより前は 31 を期待する
- [x] `0.20.0` を `latest` タグで公開し、リリースノートに変更されたブロックがどう読めるようになったかを書き、`dist_tag: 0.20.0` で走らせた `verify-published.yml` で Linux x64 と Windows x64 で検証する。0.20 の手順が飛ばされずに走ったことを確かめる — `npm` 環境の承認を経て provenance 付きで公開し、`latest` は `0.20.0` を指し、リリースノートは変更されたブロックがどう読めるようになったかを書いている。`verify-published.yml` は両プラットフォームで通り、「A word changed inside a paragraph (0.20)」がそれぞれで走って通った。差分のサンプルのブラウザでの確認は、Windows の Edge と Linux の Chrome で、言語ごとに 37 項目が通り、次への移動は 27 の変更をたどった
- [x] `v0.20.0` のリリースバイナリを `verify-release-binaries.yml` で両プラットフォームについて検証する — リリースが起動した実行が通った。Linux で 16 項目、Windows で `verify-windows-binary.ps1` が 18 項目
- [x] Node.js の無い Linux x64 ホストで、公開した `v0.20.0` のアセットに [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) を実行する — Node.js の無い `debian:stable-slim` のコンテナで、公開した `v0.20.0` のアセットに対して 16 の確認がすべて通った
- [x] リリースした Linux バイナリが組んだ差分を、目視ではなく操作して確かめる。変更された日本語と英語の段落を 4 つの表示で読む — 公開した Linux のアセットを `.sha256` と照らし（`0.20.0` を返す）、Node.js の無いコンテナで `examples/diff/en` と `examples/diff/ja` を `--diff-from-dir ../earlier` で組み、`html.diffViewDefault: inline` を足してもう一度組んだ。Chromium で [`scripts/verify-diff-browser.mjs`](../../scripts/verify-diff-browser.mjs) を `--release 0.20.0` で操作し、言語ごとに 37 項目が通った。0.19.0 の 33 項目（次への移動は 27 の変更をたどる）と、サンプルの変更された段落を 4 つの表示それぞれで読むこと（旧版の表示では旧版の語、左右に並べる表示では旧版の語の隣に追加された語に印の付いた新版の語、1 列と新版の表示では追加された語に印の付いた新版の語）
- [ ] Windows 11 ホストで、公開した `v0.20.0` のアセットに [`scripts/verify-windows-binary.ps1`](../../scripts/verify-windows-binary.ps1) を実行する — Node.js のある Windows Server のランナーでは、`verify-release-binaries.yml` で 18 項目すべてが通った。Windows 11 ホストでの実行が残る。署名の無いバイナリへの Smart App Control もそこで分かる
- [ ] 人にしか答えられない Windows での確認。ブラウザでダウンロードしたアセットの SmartScreen、生成した HTML の Edge での見え方、`verify-published.yml` が残す Edge のスクリーンショットをざっと見ること（0.18.0 で確かめたことの残りは 0.19.0 から手順で走る）に加え、変更された日本語と英語の段落がどう読めるか
- [x] `next` の dist-tag を `0.20.0` に移し、デプロイした CI ガイドが英語・日本語とも `monodocs@0.20.0` に固定していることを確かめる — `next` と `latest` はどちらも `0.20.0` で、デプロイした CI ガイドは言語ごとに 4 か所で `monodocs@0.20.0` に固定し、ほかの版は残っていない。デプロイしたコマンドリファレンスは変更されたブロックを説明している

**0.20.1**（[#262](https://github.com/kuttsun/monodocs/pull/262)、[#263](https://github.com/kuttsun/monodocs/pull/263)）。`main` には 1.0 の破壊的変更がすでに入っているため、`release/0.20` から出す

- [x] 修正版の無い picomatch の advisory（GHSA-fc5q-39xc-vjpf）に `sources.include` と `sources.exclude`、非推奨の `sidebar.exclude` から届かない。拡張 glob を文字どおりに読み（`noextglob`）、`(`、`)`、`+` は文字として一致させる。advisory は理由を記録して両方の監査で除外し、設定は信頼する入力であることを [architecture.md](architecture.md) に書く — `scan.test.ts` が括弧と `+` を文字として一致させることを確かめ、エスケープなしでは落ちる。ディレクトリ名の glob 文字をエスケープした `sources.include` のパターン（`docs/\[x\]/*.md`）は、そのディレクトリに入らず何も見つけなかったが、中のファイルを見つけるようになった
- [x] エディタが一時ファイルを rename して設定を保存したあとも、`watch` と `serve` が設定の変更を拾い、設定へのシンボリックリンクはその指す先のファイルを追う — `build.input-file.test.ts` が両方を確かめる
- [x] `%` を含む route へのページ本文のリンクが、そのページに着く。route はサイドバーと同じく `encodeURI` して書く — `postprocess.test.ts` が確かめる
- [x] 設定リファレンス、コマンドリファレンス、[architecture.md](architecture.md) を、1.0 と同じく両言語でコードと突き合わせる（[#263](https://github.com/kuttsun/monodocs/pull/263)）
- [x] `0.20.1` を `release/0.20` から `latest` タグで公開する。版の変更で CI ガイドをこの版に固定し、`dist_tag: 0.20.1` で走らせた `verify-published.yml` と、リリースバイナリの `verify-release-binaries.yml` で確かめ、`next` をこの版に移す — 2026-11-24 に [#264](https://github.com/kuttsun/monodocs/pull/264) から、`release/0.20` を指す GitHub release として公開した。CI ガイドは各言語 4 か所で `monodocs@0.20.1` に固定され、そのままデプロイされた。`dist_tag: 0.20.1` の `verify-published.yml` は Linux と Windows で通り、`verify-release-binaries.yml` は Linux で 16、Windows で 18 の確認が通った。Node.js の無い `debian:stable-slim` コンテナで [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) の 16 項目すべてが通った。`next` と `latest` はどちらも `0.20.1`

**0.20.2**（[#270](https://github.com/kuttsun/monodocs/pull/270)、[#272](https://github.com/kuttsun/monodocs/pull/272)）。0.20.1 と同じく `release/0.20` から出す

- [x] 出荷する依存が advisory の対象から外れている。parse5 は hast-util-from-html 2.1.0 を通じて 8.1.1（GHSA-wp8c-jm64-5g84）、ws（GHSA-37g9-w4hg-h9qr）は、公開パッケージが宣言する puppeteer-core の範囲を `^25.19.0` にして外す。25.19.0 は ws 8.23.0 以上を求める最初の版なので、monodocs を上げれば、インストール済みの古い ws も置き換わる。出荷しない Vite も `app/` と `site/` で GHSA-p4f5-76q4-ffq7 の対象から外れている — `pnpm audit` とサイトの監査が通り、parse5 7.3.0 が例外を投げた連続する 2 つの下位サロゲートで、例外が出なくなった。puppeteer-core 25.16.0 と ws 8.22.0 を持つ 0.20.1 のインストールを上げると、ws が advisory の対象から外れる
- [x] DOMPurify の 2 件の advisory（GHSA-hrxw-jjj6-2g2j、GHSA-qm7q-q8h9-jg8q）を、理由と削除条件を [development.md](development.md) に書いてアプリの監査から除外する。出荷する写しは Mermaid にビルド済みで入っており、monodocs は生成する HTML にテンプレートエンジンを載せない。取り下げられた picomatch の advisory は除外をやめる
- [ ] `0.20.2` を `release/0.20` から `latest` タグで公開する。版の変更で CI ガイドをこの版に固定し、`dist_tag: 0.20.2` で走らせた `verify-published.yml` で確かめ、1.0 のプレリリースが `next` に無ければ `next` をこの版に移す
- [ ] `v0.20.2` のリリースバイナリを `verify-release-binaries.yml` で確かめ、Node.js の無い環境で [`scripts/verify-linux-binary.sh`](../../scripts/verify-linux-binary.sh) を走らせる。Node.js の無い Windows 11 のホストでの確認と、Windows で人にしか答えられない項目は、0.20.0 と同じく残る

### 1.0

このリリースは [roadmap.md](roadmap.md) が定義し、v0.20 のリリース後に始める。

- [ ] `sidebar.exclude` が、`sources.exclude` を名指すメッセージとともに未知のキーとして拒否され、列挙から消える
- [ ] 設定に `sidebar.exclude` を使う旧版とも、そのキーを `sources.exclude` として読んで、`--diff-from` で比べられる（[roadmap.md](roadmap.md) 7.3.2）
- [ ] 列挙のテストが通り、ドキュメントを英語と日本語でコードと突き合わせる。リファレンスにスキーマの持たないキーは無く、[architecture.md](architecture.md) にコードのしない挙動は無い

## 対応記法

Markdown / AsciiDoc の対応記法と、単一 HTML 化に伴う非対応・制限は [syntax.md](syntax.md) に
仕様としてまとめている（脚注の ID 衝突回避・ページ内アンカー処理を含む）。Markdown の GFM alerts
（`> [!NOTE]` など）と AsciiDoc の admonition は共通の `.admonition` 構造へ正規化して表示する。

## 既知の未対応 / 制限（今後のバージョンで対応）

- コードハイライト（shiki）に対応（`highlight.enabled: false` で無効化可。dual theme でダークモード追従）
- 見出し単位のファイル間リンク（`file.md#見出し` / `xref:other.adoc#sec`）に対応（リンク先ページの
  prefix 済み要素 ID へ解決する。アンカーはリンク先ファイルが生成する ID と照合するため、Markdown から
  AsciiDoc の見出しを指すには Asciidoctor が生成する ID（例: `_details`）を書く。存在しないアンカーは
  ページ先頭へフォールバックし警告する）
- 検索は部分一致で、複数キーワード（AND）・フィールド別スコアリング・見出し単位の結果・
  ハイライトに対応（v0.8）。部分一致のため日本語に分かち書きは不要。畳み込みは大文字小文字・
  全角英数字に加えて、カタカナ／ひらがなと、ダッシュ・チルダの書き分けにも対応し（v0.9）、半角カタカナも
  畳む。語は緩くも照合し、英語の語は語幹で、漢字の間の送り仮名はあってもなくてもよいとするので、
  `installing` で `install` が、`引き渡し` で `引渡し` が見つかる（v0.16）。緩い照合は漢字の間にどんな 1〜2 字の
  仮名も許すので `日出` で `日の出` も見つかり、語末の送り仮名は緩めない（`受付` で `受け付け` は見つかるが、逆は見つからない）
  （[roadmap.md](roadmap.md) 22.3 章）
- `watch` / `serve` の監視は `fs.watch`（可能なら recursive）を利用。設定で `input` を
  変更した場合は再起動が必要。カスタムテーマのディレクトリも監視し、設定でのテーマ切り替えには
  追従するが、ディレクトリが既に存在している必要がある（監視中に作成・再作成した場合は、次に
  ソースか設定が変わったときに拾う）。親ディレクトリを監視する案は、無関係な変更や自分の出力にまで
  反応して再ビルドが循環しうるため採らない
- PDF 出力に対応（v0.5。`--format pdf` / `both`）。ヘッドレス Chromium を使うため実行環境に
  Chromium が必要で、バンドル版 CLI（単一 `.cjs` / 単一実行ファイル）では利用不可（パッケージ
  インストール版が必要）。Mermaid を `cdn` runtime にした場合、PDF 化時はネットワークが必要
  （オフライン確実にするには `inline` または `pre-render` を使う）
- **PDF のフォントは実行環境のシステムフォントを使う**。本文に出す文字種のフォントが無いと
  PDF で豆腐（□ / ☒）になる（例: 絵文字 ✅ は絵文字フォントが必要）。開発用 Docker には
  `fonts-noto-cjk`（日本語）＋ `fonts-noto-color-emoji`（絵文字）を同梱済み。自前環境で PDF を
  出す場合は使う文字種に応じたフォントを入れる（HTML はブラウザのフォントで表示するため影響なし）。
  v0.10 からはビルドが文書の必要とするものを実測し、危ない文字とそれを収録するフォントの例を挙げて
  警告する（`fontCheck: warn | error | off`、既定 `warn`。[roadmap.md](roadmap.md) 24.3.3）。
  フォントを入れ忘れたままビルドが黙って成功し、PDF だけが読めない、ということはもう起きない。
  ただしブラウザのフォールバックに対するヒューリスティックであることに変わりはなく、既定を
  失敗ではなく警告にしてあるのはそのためである。HTML が影響を受けないのは読者のフォントで
  描かれるからであり、`mermaid.mode: pre-render` はビルドマシンのフォントを SVG に焼き込むため
  この限りではない（同じ検査の対象になる）
- 入力は信頼できるドキュメントを前提（AsciiDoc の生 HTML をサニタイズしない。
  詳細は [development.md](development.md)）
