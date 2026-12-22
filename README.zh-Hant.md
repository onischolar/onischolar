<div align="center">

<a href="https://onischolar.com/zh-hant/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**為 AI 智能體打造的文獻管理**

收集、閱讀、引用、寫作與排版，一個軟體完成。<br>
Codex、Claude Code 等 AI 智能體可以直接管理你的文獻庫。

<a href="https://onischolar.com/zh-hant/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&style=flat-square&color=2F4BF5" alt="最新版本"></a>
<a href="https://onischolar.com/zh-hant/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+"></a>
<a href="https://onischolar.com/zh-hant/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 與 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/%E7%A4%BE%E7%BE%A4-Discussions-39E3B4?style=flat-square" alt="社群討論"></a>

[**下載**](https://onischolar.com/zh-hant/desktop) · [遷移指南](https://onischolar.com/zh-hant/desktop/migrate) · [使用說明](https://onischolar.com/zh-hant/desktop/help) · [交流討論](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

<br>

<img src="assets/library.zh-CN.png" alt="OniScholar 文獻庫" width="100%">

</div>

<br>

## 亮點

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**原生為 AI 智能體設計**<br>
文獻庫就是一個資料夾，智能體讀、寫、檢索、排版樣樣都行。

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**一鍵遷移 Zotero**<br>
條目、筆記、螢光標記、PDF 全部帶上，EndNote、Mendeley、NoteExpress 也能搬過來。

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**PDF 拖進來就辨識**<br>
標題、作者、期刊自動補全，開放取用的全文自動附上。

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**文獻與寫作一體**<br>
邊寫邊排版，所見即 PDF，輸入 <code>[@</code> 插入引用，不用安裝 LaTeX。

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**期刊分區一眼看到**<br>
中科院分區、JCR、影響因子、CCF、CSSCI 獨立成欄，離線可篩選。

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Word 與 WPS 引用**<br>
10,000+ 種樣式，含 GB/T 7714—2025 與 287 種中文樣式。

</td>
</tr>
</table>

<br>

## 原生為 AI 智能體設計

OniScholar 依「人與智能體共用一個文獻庫」設計。Codex、Claude Code、WorkBuddy、豆包工作版、DeepSeek Harness 等智能體可以檢索文獻、閱讀全文、寫回筆記、整理分類，在文稿中插入引用並排版成 PDF。

<img src="assets/architecture.zh-Hant.png" alt="OniScholar 與 AI 智能體的協作架構" width="100%">

- **文獻庫就是一個資料夾**：每篇文獻一個 Markdown 檔案，後設資料在開頭，筆記與螢光標記在正文。根目錄的 `AGENTS.md` 向智能體說明檔案格式。智能體在筆記裡寫下帶頁碼的原文，PDF 對應頁面會自動以螢光標示。
- **`oni` 命令列**：匯入、逐頁讀取全文、檢索、產生參考文獻、檢查並排版文稿，輸出結構化 JSON。只連接本機上執行的桌面版。
- **onischolar Skill**：寫明工作流程與證據規則，每個結論都標明出處，有全文時精確到 PDF 頁碼，參考文獻從文獻庫產生。
- **每次修改都能復原**：文獻與文稿的每次修改都有版本紀錄，刪除的條目會進入回收筒。

把這句話傳給智能體，它會自己裝好 Skill：

```text
請根據 https://onischolar.com/skills/onischolar/install.md 安裝 onischolar Skill
```

裝好之後就可以這樣說：

> 找出文獻庫裡講 Transformer 的文獻，讀全文，把每篇的核心方法記成筆記。

<br>

## 從 Zotero、EndNote、Mendeley、NoteExpress 搬過來

OniScholar 完整涵蓋 Zotero 免費版的功能，換過來只需幾分鐘。

<img src="assets/migrate.zh-Hant.png" alt="從四款軟體遷移到 OniScholar" width="100%">

- **Zotero 一鍵整庫遷移**：選擇「新增 → 從 Zotero 遷移」，條目、分類、標籤、筆記、PDF 螢光標記與批註、PDF 附件一併帶上。Zotero 開著也能遷移，原有資料保持原樣；之後再遷移一次只補新增的內容。
- **接續用 Zotero 寫到一半的 Word 檔案**：在 OniScholar 索引標籤中選擇「匯入 Zotero」，文中的引用和參考文獻表由 OniScholar 接著管理。
- **EndNote、Mendeley、NoteExpress**：匯出 RIS 或 BibTeX 後匯入，重複項目自動略過；再匯入 PDF 所在的資料夾。

每款軟體的詳細步驟請見[遷移指南](https://onischolar.com/zh-hant/desktop/migrate)。

<br>

## PDF 拖進來就辨識

- **拖入 PDF，資訊自動補全**：讀出 PDF 裡的 DOI、arXiv ID、ISBN 或 PMID，補全標題、作者、期刊；沒有識別碼的 PDF，登入後在雲端辨識。原始檔案保持原樣。
- **整個資料夾一次匯入**，也可以依 DOI、arXiv ID、ISBN、PMID、ADS bibcode 新增，或匯入 BibTeX、RIS、Zotero RDF。
- **自動附上開放取用的 PDF**，缺少全文的文獻一鍵查找。
- **Chrome 與 Safari 一鍵儲存**正在閱讀的論文。
- **分類、標籤與重複項目合併**，文獻資訊可以直接編輯。

<br>

## 文獻管理與排版寫作在同一個軟體裡

不用在文獻軟體、Word 和 Overleaf 之間來回切換。用 Markdown 寫作，右側即時顯示排版完成的 PDF，預覽就是最終匯出的檔案。

<img src="assets/writer.zh-CN.png" alt="寫作介面及其排版後的 PDF 預覽" width="100%">

- **輸入 `[@` 插入引用**：「與本段相關」會推薦你在 PDF 裡劃過的螢光標記，帶頁碼插入
- **公式、表格、註腳、插圖**，以及定理、演算法、子圖等學術環境：公式用 LaTeX 寫法，自動編號，自動產生目錄
- **預覽隨寫隨更新**：停筆即刷新，點擊引文或圖表跳到對應位置，雙擊段落回到編輯器裡的對應行
- **範本一鍵切換**：中文學位論文、IEEE Transactions、NeurIPS 會議論文（支援雙盲審稿）、通用文章、APA 7、MLA 9 已內建，模板原始檔與製作指南見 [onischolar/templates](https://github.com/onischolar/templates)
- **引用檢查與排版診斷**：缺漏的文獻、找不到的引用逐條列出，點一下跳到對應行
- **文稿就是一般的 `.md` 檔案**，可以用任意編輯器開啟，也可以放進 Git

<br>

## 中文文獻開箱即用

- **知網一鍵儲存**：瀏覽器擴充功能適配知網，單篇儲存或勾選檢索結果批次儲存，標題、作者、摘要、關鍵詞都是完整中文
- **GB/T 7714—2025 新國標**：內建 2025 版與 2015 版各三種樣式，離線可用，新文稿預設為 2025 順序編碼制
- **287 種中文期刊與學位論文樣式**，以及中文學位論文排版範本

<br>

## 期刊分區與影響因子

文獻列表裡直接顯示期刊分區與收錄標記，不用再一篇篇查詢。

<img src="assets/rankings.zh-Hant.png" alt="文獻列表中的期刊分區與收錄標記" width="100%">

支援中科院分區與 Top 期刊、JCR 分區、影響因子、CCF、北大核心、CSSCI、CSCD。分區獨立成欄，可依分區篩選，資料儲存在本機，離線可用。

<br>

## 閱讀與翻譯

<img src="assets/reader.zh-CN.png" alt="帶有螢光標記與批註的閱讀器" width="100%">

- **螢光標記與批註關聯原文頁面**，並彙整在每篇文獻的筆記裡
- **向 PDF 提問**，回答會註明出處頁碼
- **選取翻譯**：選取文字、整句或整段，即選即譯
- **接入自己的 API**：支援 OpenAI、Claude 格式的服務與主流程式設計方案

<br>

## 在 Word 與 WPS 中引用

電腦上安裝有 Word 或 WPS 文字時，OniScholar 啟動後會自動安裝外掛，無需手動設定。

- **10,000+ 種引文樣式**，也支援任意 CSL 樣式，隨時切換
- **一鍵更新**全文引用與參考文獻表
- **撤稿提醒**：被引文獻若被標記為撤稿或存在關注聲明，更新前會列出
- **保留純文字**：把文件交給沒有安裝 OniScholar 的人，引用一鍵轉為一般文字

<br>

## 同步與備份

- 文獻、分類、標籤、筆記與批註在多台電腦間同步
- 每天自動備份，保留最近 7 天的每日備份與 4 份每週備份
- 背景自動更新

<br>

## 下載

| 系統 | 需求 | 下載 |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 以上，Apple 晶片與 Intel 晶片 | [官網下載](https://onischolar.com/zh-hant/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10、11，64 位元 | [官網下載](https://onischolar.com/zh-hant/desktop) |

前往[官網下載](https://onischolar.com/zh-hant/desktop)最新版本，軟體會在背景自動更新。

<br>

## 社群

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose)：問題回報與功能建議
- [**Discussions**](https://github.com/onischolar/onischolar/discussions)：提問、分享用法、展示作品
- [**templates**](https://github.com/onischolar/templates)：排版範本，學位論文、期刊投稿、課程論文
- [**skills**](https://github.com/onischolar/skills)：供 AI 智能體使用的 Skill 與工作流程

社群貢獻的範本與 Skill 登記在 [`community-templates.json`](community-templates.json) 與 [`community-skills.json`](community-skills.json)，提交方式請見[貢獻指南](CONTRIBUTING.zh-Hant.md)。帳號、會員與發票問題請來信至 [support@onischolar.com](mailto:support@onischolar.com)。

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar 名稱與標誌是 BunnyLabs LLC 的商標</sub>
</div>
