<div align="center">

<a href="https://onischolar.com/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**Reference management, rebuilt for AI agents**

Collect, read, cite, write and typeset in one app.<br>
AI agents such as Codex and Claude Code manage your library directly.

<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=version&style=flat-square&color=2F4BF5" alt="Latest version"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 and 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/community-Discussions-39E3B4?style=flat-square" alt="Community discussions"></a>

[**Download**](https://onischolar.com/desktop) · [Migration guide](https://onischolar.com/desktop/migrate) · [Help](https://onischolar.com/desktop/help) · [Discussions](https://github.com/onischolar/onischolar/discussions)

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

<br>

<img src="assets/library.png" alt="The OniScholar library" width="100%">

</div>

<br>

## Highlights

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**Built for AI agents**<br>
Your library is a folder that agents can search, read, edit and typeset.

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**Move in from Zotero**<br>
Items, notes, highlights and PDFs come along. EndNote, Mendeley and NoteExpress too.

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**Drop in a PDF**<br>
Title, authors and journal fill themselves in, with open-access PDFs attached.

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**Write where you read**<br>
Typeset as you write, type <code>[@</code> to cite, no LaTeX install.

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**Journal rankings at a glance**<br>
CAS, JCR, impact factor, CCF and CSSCI in their own column, offline.

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Cite in Word and WPS**<br>
10,000+ styles, including GB/T 7714—2025 and 287 Chinese styles.

</td>
</tr>
</table>

<br>

## Built for AI agents

OniScholar is designed for a library that people and agents share. Codex, Claude Code, WorkBuddy, Doubao, DeepSeek Harness and other agents can search references, read full text, write notes, organize collections, insert citations into a manuscript and typeset it to PDF.

<img src="assets/architecture.png" alt="How OniScholar works with AI agents" width="100%">

- **The library is a folder**: one Markdown file per reference, with metadata at the top and notes and highlights below. An `AGENTS.md` at the root explains the formats to agents. When an agent writes a quote with its page number into a note, the passage is highlighted in the PDF.
- **The `oni` command line**: import, read full text page by page, search, build bibliographies, and check and typeset manuscripts, with structured JSON output. It connects only to the app running on the same computer.
- **The onischolar Skill**: spells out the workflow and the evidence rules. Every claim names its source, down to the PDF page when the full text is available, and every bibliography comes from the library.
- **Every change can be undone**: each edit to a reference or manuscript is versioned, and deleted items go to the trash.

Send your agent this line and it installs the Skill itself:

```text
Install the onischolar Skill from https://onischolar.com/skills/onischolar/install.md
```

Then ask things like:

> Find the papers in my library about Transformers, read them in full, and write each one's core method into its notes.

<br>

## Move in from Zotero, EndNote, Mendeley or NoteExpress

OniScholar covers everything the free version of Zotero does, and switching takes minutes.

<img src="assets/migrate.png" alt="Moving from four reference managers to OniScholar" width="100%">

- **Bring your whole Zotero library in one step**: choose **Add → Migrate from Zotero** and your items, collections, tags, notes, PDF highlights and annotations, and PDF attachments come along. Zotero can stay open and its data stays as it is. Run it again later and only new items are added.
- **Word documents you started with Zotero**: choose **Import Zotero** on the OniScholar tab, and OniScholar takes over the citations and the bibliography.
- **EndNote, Mendeley and NoteExpress**: export RIS or BibTeX and import it, with duplicates skipped, then import the folder that holds your PDFs.

Step-by-step instructions for each app are in the [migration guide](https://onischolar.com/desktop/migrate).

<br>

## Drop in a PDF, get a reference

- **The record fills itself in**: OniScholar reads the DOI, arXiv ID, ISBN or PMID inside the PDF and completes the title, authors and journal. PDFs without an identifier are recognized in the cloud when you are signed in. Your original file stays as it is.
- **Import a whole folder at once**, add by DOI, arXiv ID, ISBN, PMID or ADS bibcode, or import BibTeX, RIS and Zotero RDF.
- **Open-access PDFs attached**, and one click finds full text for references without it.
- **Save from Chrome and Safari** in one click while you read.
- **Collections, tags and duplicate merging**, with every field editable.

<br>

## Your library and your writing in one app

No more switching between a reference manager, Word and Overleaf. Write in Markdown and see the typeset PDF beside it as you type. The preview is the file you export.

<img src="assets/writer.png" alt="The writing view with its typeset PDF preview" width="100%">

- **Type `[@` to cite**: **Related to this paragraph** suggests the highlights you made in your PDFs, ready to insert with page numbers
- **Equations, tables, footnotes and figures**, plus theorems, algorithms and subfigures: equations in LaTeX notation, automatic numbering and a generated table of contents
- **A preview that keeps up**: it refreshes as soon as you pause; click a citation or figure to jump to it, and double-click a paragraph to return to its line in the editor
- **Switch templates in one click**: a Chinese thesis, IEEE Transactions, a NeurIPS paper with blind review, a general article, APA 7 and MLA 9 are built in; their sources and a guide to making your own are in [onischolar/templates](https://github.com/onischolar/templates)
- **Citation checks and typesetting diagnostics**: missing references and unknown citations are listed one by one, each a click away from its line
- **A manuscript is a plain `.md` file** you can open in any editor or keep in Git

<br>

## Chinese literature, ready out of the box

- **Save from CNKI**: the browser extension works with CNKI, saving a single paper or a selection of search results with complete Chinese titles, authors, abstracts and keywords
- **GB/T 7714—2025**: three styles each for the 2025 and 2015 editions are built in and work offline; new manuscripts default to the 2025 numeric style
- **287 styles for Chinese journals and theses**, plus a Chinese thesis template

<br>

## Journal rankings and impact factors

See each journal's ranking right in your reference list instead of looking it up paper by paper.

<img src="assets/rankings.png" alt="Journal rankings in the reference list" width="100%">

CAS quartiles and Top journals, JCR quartiles, impact factor, CCF, PKU Core, CSSCI and CSCD are supported. Rankings get their own column and filter, and the data is stored on your computer, so it works offline.

<br>

## Read and translate

<img src="assets/reader.png" alt="The reader with highlights and notes" width="100%">

- **Highlights and notes stay linked to their page** and are collected in each reference's notes
- **Ask any PDF**; answers cite their pages
- **Translate** a selection, a sentence or a paragraph
- **Bring your own API**: OpenAI- and Claude-format services and coding plans

<br>

## Cite in Word and WPS

When Word or WPS Writer is installed, OniScholar adds its tab automatically when it starts. Nothing to set up.

- **10,000+ citation styles**, plus any CSL style, switchable at any time
- **Update in one click** to refresh every citation and the bibliography
- **Retraction alerts**: references flagged as retracted or under an expression of concern are listed before an update
- **Keep Text**: share with people who don't use OniScholar by turning citations into plain text

<br>

## Sync and backups

- References, collections, tags, notes and annotations sync across your computers
- Daily backups, keeping the last 7 daily and 4 weekly copies
- Updates install themselves in the background

<br>

## Download

| System | Requirements | Download |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 or later, Apple silicon and Intel | [onischolar.com](https://onischolar.com/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10 or 11, 64-bit | [onischolar.com](https://onischolar.com/desktop) |

Download the latest version from [onischolar.com](https://onischolar.com/desktop); the app updates itself in the background.

<br>

## Community

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose): bug reports and feature requests
- [**Discussions**](https://github.com/onischolar/onischolar/discussions): questions, tips and show-and-tell
- [**templates**](https://github.com/onischolar/templates): typesetting templates for theses, journals and coursework
- [**skills**](https://github.com/onischolar/skills): skills and workflows for AI agents

Community templates and skills are listed in [`community-templates.json`](community-templates.json) and [`community-skills.json`](community-skills.json); see the [contributing guide](CONTRIBUTING.md) to add yours. For accounts, plans and invoices, email [support@onischolar.com](mailto:support@onischolar.com).

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar and the OniScholar logo are trademarks of BunnyLabs LLC</sub>
</div>
