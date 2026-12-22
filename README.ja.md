<div align="center">

<a href="https://onischolar.com/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**AIエージェントのために生まれ変わった文献管理**

収集、閲覧、引用、執筆、組版をひとつのアプリで。<br>
Codex や Claude Code などの AIエージェントが、ライブラリを直接管理します。

<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=version&style=flat-square&color=2F4BF5" alt="最新バージョン"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13 以降"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 / 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/community-Discussions-39E3B4?style=flat-square" alt="コミュニティのディスカッション"></a>

[**ダウンロード**](https://onischolar.com/desktop) · [移行ガイド](https://onischolar.com/desktop/migrate) · [ヘルプ](https://onischolar.com/desktop/help) · [ディスカッション](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · **日本語** · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

<br>

<img src="assets/library.png" alt="OniScholar のライブラリ画面" width="100%">

</div>

<br>

## 主な特長

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**AIエージェントのために設計**<br>
ライブラリは、エージェントが検索・閲覧・編集・組版できるフォルダです。

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**Zotero から乗り換え**<br>
項目、メモ、ハイライト、PDF をそのまま移せます。EndNote、Mendeley、NoteExpress にも対応しています。

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**PDF をドロップするだけ**<br>
タイトル、著者、雑誌名が自動で入力され、オープンアクセスの PDF も添付されます。

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**読む場所で、そのまま書く**<br>
書きながら組版され、<code>[@</code> と入力すれば引用できます。LaTeX のインストールは不要です。

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**雑誌ランキングをひと目で**<br>
CAS、JCR、インパクトファクター、CCF、CSSCI をそれぞれ専用の列に表示。オフラインでも使えます。

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Word と WPS で引用**<br>
10,000 種類以上のスタイルに対応。GB/T 7714—2025 と中国語スタイル 287 種類を含みます。

</td>
</tr>
</table>

<br>

## AIエージェントのために設計

OniScholar は、人とエージェントが共有するライブラリのために設計されています。Codex、Claude Code、WorkBuddy、Doubao、DeepSeek Harness などのエージェントは、文献を検索し、全文を読み、メモを書き、コレクションを整理し、原稿に引用を挿入して PDF に組版できます。

<img src="assets/architecture.png" alt="OniScholar が AIエージェントと連携する仕組み" width="100%">

- **ライブラリはフォルダ**：文献 1 件につき Markdown ファイルが 1 つ。先頭にメタデータ、その下にメモとハイライトが並びます。ルートにある `AGENTS.md` が、ファイル形式をエージェントに説明します。エージェントがページ番号付きの引用文をメモに書くと、その箇所が PDF 上でハイライトされます。
- **`oni` コマンドライン**：取り込み、全文のページごとの閲覧、検索、参考文献リストの作成、原稿のチェックと組版ができ、結果は構造化された JSON で出力されます。接続先は同じコンピュータで動いているアプリだけです。
- **onischolar Skill**：作業の流れと根拠のルールを定めます。すべての主張には出典を示し、全文がある場合は PDF のページまで明記します。すべての参考文献リストはライブラリから生成されます。
- **変更はいつでも取り消せる**：文献や原稿への編集はすべてバージョン管理され、削除した項目はゴミ箱に入ります。

エージェントに次の一文を送ると、エージェントが自分で Skill をインストールします。

```text
Install the onischolar Skill from https://onischolar.com/skills/onischolar/install.md
```

そのあとは、次のように依頼できます。

> ライブラリにある Transformer 関連の論文を探して全文を読み、それぞれの中核的な手法をメモにまとめて。

<br>

## Zotero、EndNote、Mendeley、NoteExpress からの移行

OniScholar は Zotero 無料版の機能をすべて備えており、乗り換えは数分で済みます。

<img src="assets/migrate.png" alt="4 つの文献管理ツールから OniScholar への移行" width="100%">

- **Zotero ライブラリを一度に丸ごと移行**：**Add → Migrate from Zotero** を選ぶと、項目、コレクション、タグ、メモ、PDF のハイライトと注釈、PDF 添付ファイルが移ります。Zotero は開いたままで構いませんし、Zotero のデータも変わりません。後で再実行すると、新しい項目だけが追加されます。
- **Zotero で作成済みの Word 文書**：OniScholar タブで **Import Zotero** を選ぶと、引用と参考文献リストを OniScholar が引き継ぎます。
- **EndNote、Mendeley、NoteExpress**：RIS または BibTeX でエクスポートして取り込みます（重複は除外されます）。その後、PDF の入ったフォルダを取り込んでください。

各アプリの手順は[移行ガイド](https://onischolar.com/desktop/migrate)で詳しく説明しています。

<br>

## PDF をドロップするだけで文献登録

- **書誌情報を自動入力**：OniScholar は PDF 内の DOI、arXiv ID、ISBN、PMID を読み取り、タイトル、著者、雑誌名を補完します。識別子のない PDF は、サインイン中であればクラウドで認識されます。元のファイルはそのまま残ります。
- **フォルダをまとめて取り込み**。DOI、arXiv ID、ISBN、PMID、ADS bibcode で追加したり、BibTeX、RIS、Zotero RDF を取り込んだりできます。
- **オープンアクセスの PDF を自動で添付**。全文がない文献も、ワンクリックで全文を探せます。
- **Chrome と Safari から保存**：読んでいるその場で、ワンクリックで保存できます。
- **コレクション、タグ、重複の統合**。すべての項目を編集できます。

<br>

## ライブラリと執筆を 1 つのアプリで

文献管理ソフト、Word、Overleaf を行き来する必要はありません。Markdown で書くと、入力しながら組版された PDF をすぐ横で確認できます。プレビューがそのまま書き出されるファイルになります。

<img src="assets/writer.png" alt="組版された PDF プレビュー付きの執筆画面" width="100%">

- **`[@` と入力して引用**：**Related to this paragraph** が、PDF に付けたハイライトを候補として表示します。ページ番号付きでそのまま挿入できます。
- **数式、表、脚注、図**に加え、定理、アルゴリズム、サブ図にも対応：数式は LaTeX 記法で書けます。番号と目次は自動で生成されます。
- **プレビューは入力に合わせて更新**：入力を止めるとすぐ再描画されます。引用や図をクリックすると該当箇所に移動し、段落をダブルクリックすると編集画面の対応する行に戻ります。
- **テンプレートはワンクリックで切り替え**：中国語の学位論文、IEEE Transactions、ブラインド査読対応の NeurIPS 論文、一般論文、APA 7、MLA 9 を標準搭載。テンプレートのソースと自作のガイドは [onischolar/templates](https://github.com/onischolar/templates) にあります。
- **引用チェックと組版の診断**：欠けている文献や不明な引用を一覧表示し、それぞれワンクリックで該当の行に移動できます。
- **原稿はプレーンな `.md` ファイル**。どのエディタでも開けますし、Git で管理することもできます。

<br>

## 中国語文献にすぐ対応

- **CNKI から保存**：ブラウザ拡張機能が CNKI に対応し、論文 1 件でも、検索結果から選んだ複数件でも、中国語のタイトル、著者、要旨、キーワードを漏れなく保存できます。
- **GB/T 7714—2025**：2025 年版と 2015 年版それぞれ 3 種類のスタイルを標準搭載し、オフラインで動作します。新しい原稿は、2025 年版の数字番号スタイルが既定です。
- **中国の学術誌と学位論文向けのスタイル 287 種類**に加え、中国語の学位論文テンプレートも用意しています。

<br>

## 雑誌ランキングとインパクトファクター

文献ごとに調べ直す必要はありません。各雑誌のランキングを、文献一覧でそのまま確認できます。

<img src="assets/rankings.png" alt="文献一覧に表示された雑誌ランキング" width="100%">

CAS の分区と Top ジャーナル、JCR 分区、インパクトファクター、CCF、PKU Core、CSSCI、CSCD に対応しています。ランキングには専用の列とフィルターがあり、データはお使いのコンピュータに保存されるため、オフラインでも使えます。

<br>

## 閲覧と翻訳

<img src="assets/reader.png" alt="ハイライトとメモ付きのリーダー" width="100%">

- **ハイライトとメモはページに紐づいたまま**、それぞれの文献のメモにまとめられます。
- **どの PDF にも質問できます**。回答には根拠となるページが示されます。
- **選択した語句、文、段落を翻訳**できます。
- **自分の API を利用**：OpenAI 形式および Claude 形式のサービスとコーディングプランに対応しています。

<br>

## Word と WPS で引用

Word または WPS Writer がインストールされていると、OniScholar の起動時にタブが自動で追加されます。設定は不要です。

- **10,000 種類以上の引用スタイル**に加え、任意の CSL スタイルも使えます。いつでも切り替えられます。
- **ワンクリックで更新**：すべての引用と参考文献リストを最新の状態にします。
- **撤回アラート**：撤回済み、または懸念表明（expression of concern）の付いた文献は、更新の前に一覧で表示されます。
- **Keep Text**：引用を通常のテキストに変換すれば、OniScholar を使っていない相手とも共有できます。

<br>

## 同期とバックアップ

- 文献、コレクション、タグ、メモ、注釈は、お使いのコンピュータ間で同期されます。
- 毎日バックアップを作成し、直近 7 日分の日次と 4 週分の週次を保持します。
- アップデートはバックグラウンドで自動的にインストールされます。

<br>

## ダウンロード

| OS | 動作環境 | ダウンロード |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 以降、Apple シリコンおよび Intel | [onischolar.com](https://onischolar.com/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10 / 11（64 ビット） | [onischolar.com](https://onischolar.com/desktop) |

最新版は [onischolar.com](https://onischolar.com/desktop) からダウンロードできます。アプリはバックグラウンドで自動更新されます。

<br>

## コミュニティ

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose): バグ報告と機能リクエスト
- [**Discussions**](https://github.com/onischolar/onischolar/discussions): 質問、ヒント、活用事例の共有
- [**templates**](https://github.com/onischolar/templates): 学位論文、学術誌、課題向けの組版テンプレート
- [**skills**](https://github.com/onischolar/skills): AIエージェント向けの Skill とワークフロー

コミュニティのテンプレートと Skill は [`community-templates.json`](community-templates.json) と [`community-skills.json`](community-skills.json) に掲載されています。追加するには[コントリビューションガイド](CONTRIBUTING.md)をご覧ください。アカウント、プラン、請求書に関するお問い合わせは [support@onischolar.com](mailto:support@onischolar.com) までメールでお願いします。

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar および OniScholar ロゴは BunnyLabs LLC の商標です</sub>
</div>
