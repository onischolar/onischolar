<div align="center">

<a href="https://onischolar.com/zh/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**为 AI 智能体打造的文献管理**

收集、阅读、引用、写作与排版，一个软件完成。<br>
Codex、Claude Code 等 AI 智能体可以直接管理你的文献库。

<a href="https://onischolar.com/zh/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&style=flat-square&color=2F4BF5" alt="最新版本"></a>
<a href="https://onischolar.com/zh/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+"></a>
<a href="https://onischolar.com/zh/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 与 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/%E7%A4%BE%E5%8C%BA-Discussions-39E3B4?style=flat-square" alt="社区讨论"></a>

[**下载**](https://onischolar.com/zh/desktop) · [迁移指南](https://onischolar.com/zh/desktop/migrate) · [使用帮助](https://onischolar.com/zh/desktop/help) · [交流讨论](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · **简体中文** · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

<br>

<img src="assets/library.zh-CN.png" alt="OniScholar 文献库" width="100%">

</div>

<br>

## 亮点

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**原生为 AI 智能体设计**<br>
文献库就是一个文件夹，智能体读、写、检索、排版样样都行。

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**一键迁移 Zotero**<br>
条目、笔记、高亮、PDF 全部带上，EndNote、Mendeley、NoteExpress 也能搬。

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**PDF 拖进来就识别**<br>
标题、作者、期刊自动补全，开放获取全文自动附上。

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**文献与写作一体**<br>
边写边排版，所见即 PDF，输入 <code>[@</code> 插入引用，不用装 LaTeX。

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**期刊分区一眼看到**<br>
中科院分区、JCR、影响因子、CCF、CSSCI 单独成列，离线可筛。

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Word 与 WPS 引用**<br>
10,000+ 种样式，含 GB/T 7714—2025 与 287 种中文样式。

</td>
</tr>
</table>

<br>

## 原生为 AI 智能体设计

OniScholar 按「人和智能体共用一个文献库」设计。Codex、Claude Code、WorkBuddy、豆包工作版、DeepSeek Harness 等智能体可以检索文献、阅读全文、写回笔记、整理分类，在文稿中插入引用并排版成 PDF。

<img src="assets/architecture.zh-CN.png" alt="OniScholar 与 AI 智能体的协作架构" width="100%">

- **文献库就是一个文件夹**：每篇文献一个 Markdown 文件，元数据在开头，笔记与高亮在正文。根目录的 `AGENTS.md` 向智能体说明文件格式。智能体在笔记里写下带页码的原文，PDF 对应页面会自动高亮。
- **`oni` 命令行**：导入、按页读取全文、检索、生成参考文献、检查并排版文稿，输出结构化 JSON。只连接本机上运行的桌面版。
- **onischolar Skill**：写明工作流程与证据规则，每个结论都标明出处，有全文时精确到 PDF 页码，参考文献从文献库生成。
- **每次修改都能撤回**：文献与文稿的每次修改都有版本记录，删除的条目进入回收站。

把这句话发给智能体，它会自己装好 Skill：

```text
请根据 https://onischolar.com/skills/onischolar/install.md 安装 onischolar Skill
```

装好之后就可以这样说：

> 找出库里讲 Transformer 的文献，读全文，把每篇的核心方法记成笔记。

<br>

## 从 Zotero、EndNote、Mendeley、NoteExpress 搬过来

OniScholar 完整覆盖 Zotero 免费版的功能，换过来只需要几分钟。

<img src="assets/migrate.zh-CN.png" alt="从四款软件迁移到 OniScholar" width="100%">

- **Zotero 一键整库迁移**：选择「添加 → 从 Zotero 迁移」，条目、分类、标签、笔记、PDF 高亮与批注、PDF 附件一并带上。Zotero 开着也能迁，原有数据保持原样；之后再迁一次只补新增的。
- **用 Zotero 写到一半的 Word 文档**：在 OniScholar 选项卡中选择「导入 Zotero」，文中的引用和参考文献表由 OniScholar 接着管理。
- **EndNote、Mendeley、NoteExpress**：导出 RIS 或 BibTeX 后导入，重复项自动跳过；再导入 PDF 所在的文件夹。

每款软件的详细步骤见[迁移指南](https://onischolar.com/zh/desktop/migrate)。

<br>

## PDF 拖进来就识别

- **拖入 PDF，信息自动补全**：读出 PDF 里的 DOI、arXiv ID、ISBN 或 PMID，补全标题、作者、期刊；没有标识符的 PDF，登录后在云端识别。原文件保持原样。
- **整个文件夹一次导入**，也可以按 DOI、arXiv ID、ISBN、PMID、ADS bibcode 添加，或导入 BibTeX、RIS、Zotero RDF。
- **自动附上开放获取 PDF**，缺全文的文献一键查找。
- **Chrome 与 Safari 一键保存**正在阅读的论文。
- **分类、标签与重复项合并**，文献信息可以直接编辑。

<br>

## 文献管理与排版写作在同一个软件里

不用在文献软件、Word 和 Overleaf 之间来回切换。用 Markdown 写作，右侧实时显示排好版的 PDF，预览就是最终导出的文件。

<img src="assets/writer.zh-CN.png" alt="写作界面及其排版后的 PDF 预览" width="100%">

- **输入 `[@` 插入引用**：「与本段相关」会推荐你在 PDF 里划过的高亮，带页码插入
- **公式、表格、脚注、插图**，以及定理、算法、子图等学术环境：公式用 LaTeX 写法，自动编号，自动生成目录
- **预览随写随更新**：停笔即刷新，点击引文或图表跳到对应位置，双击段落回到编辑器里的对应行
- **模板一键切换**：中文学位论文、IEEE 汇刊、NeurIPS 会议论文（支持双盲审稿）、通用文章、APA 7、MLA 9 已内置，模板源文件与制作指南见 [onischolar/templates](https://github.com/onischolar/templates)
- **引用检查与排版诊断**：缺失的文献、找不到的引用逐条列出，点一下跳到对应行
- **文稿就是普通的 `.md` 文件**，可以用任意编辑器打开，也可以放进 Git

<br>

## 中文文献开箱即用

- **知网一键保存**：浏览器扩展适配知网，单篇保存或勾选检索结果批量保存，标题、作者、摘要、关键词都是完整中文
- **GB/T 7714—2025 新国标**：内置 2025 版与 2015 版各三种样式，离线可用，新文稿默认 2025 顺序编码制
- **287 种中文期刊与学位论文样式**，以及中文学位论文排版模板

<br>

## 期刊分区与影响因子

文献列表里直接显示期刊分区与收录标记，不用再一篇篇去查。

<img src="assets/rankings.zh-CN.png" alt="文献列表中的期刊分区与收录标记" width="100%">

支持中科院分区与 Top 期刊、JCR 分区、影响因子、CCF、北大核心、CSSCI、CSCD。分区单独成列，可以按分区筛选，数据保存在本机，离线可用。

<br>

## 阅读与翻译

<img src="assets/reader.zh-CN.png" alt="带有高亮和批注的阅读器" width="100%">

- **高亮与批注关联原文页面**，并汇总在每篇文献的笔记里
- **向 PDF 提问**，回答注明出处页码
- **划词翻译**：选中文字、整句或整段，即点即译
- **接入自己的 API**：支持 OpenAI、Claude 格式的服务与主流编程套餐

<br>

## 在 Word 与 WPS 中引用

电脑上装有 Word 或 WPS 文字时，OniScholar 启动后自动安装插件，无需手动配置。

- **10,000+ 种引文样式**，也支持任意 CSL 样式，随时切换
- **一键更新**全文引用与参考文献表
- **撤稿提醒**：被引文献被标记为撤稿或存在关注声明时，更新前会列出来
- **保留文本**：把文档交给没装 OniScholar 的人，引用一键转为普通文字

<br>

## 同步与备份

- 文献、分类、标签、笔记和批注在多台电脑间同步
- 每天自动备份，保留最近 7 天的每日备份和 4 份每周备份
- 后台自动更新

<br>

## 下载

| 系统 | 要求 | 下载 |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 及以上，Apple 芯片与 Intel 芯片 | [官网下载](https://onischolar.com/zh/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10、11，64 位 | [官网下载](https://onischolar.com/zh/desktop) |

前往[官网下载](https://onischolar.com/zh/desktop)最新版本，软件会在后台自动更新。

<br>

## 社区

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose)：问题反馈与功能建议
- [**Discussions**](https://github.com/onischolar/onischolar/discussions)：提问、分享用法、展示作品
- [**templates**](https://github.com/onischolar/templates)：排版模板，学位论文、期刊投稿、课程论文
- [**skills**](https://github.com/onischolar/skills)：给 AI 智能体使用的 Skill 与工作流

社区贡献的模板与 Skill 登记在 [`community-templates.json`](community-templates.json) 和 [`community-skills.json`](community-skills.json)，提交方式见[贡献指南](CONTRIBUTING.zh-CN.md)。账号、会员与发票问题请写信至 [support@onischolar.com](mailto:support@onischolar.com)。

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar 名称与标志是 BunnyLabs LLC 的商标</sub>
</div>
