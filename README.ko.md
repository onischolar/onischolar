<div align="center">

<a href="https://onischolar.com/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**AI 에이전트를 위해 새로 만든 참고문헌 관리**

하나의 앱에서 수집하고, 읽고, 인용하고, 쓰고, 조판합니다.<br>
Codex, Claude Code 같은 AI 에이전트가 라이브러리를 직접 관리합니다.

<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=version&style=flat-square&color=2F4BF5" alt="최신 버전"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13 이상"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 및 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/community-Discussions-39E3B4?style=flat-square" alt="커뮤니티 토론"></a>

[**다운로드**](https://onischolar.com/desktop) · [마이그레이션 가이드](https://onischolar.com/desktop/migrate) · [도움말](https://onischolar.com/desktop/help) · [토론](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

<br>

<img src="assets/library.png" alt="OniScholar 라이브러리" width="100%">

</div>

<br>

## 주요 기능

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**AI 에이전트를 위한 설계**<br>
라이브러리는 폴더 하나입니다. 에이전트가 검색하고, 읽고, 편집하고, 조판할 수 있습니다.

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**Zotero에서 간편하게 옮기기**<br>
항목, 메모, 하이라이트, PDF까지 그대로 가져옵니다. EndNote, Mendeley, NoteExpress도 지원합니다.

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**PDF를 끌어다 놓으세요**<br>
제목, 저자, 학술지가 자동으로 채워지고 오픈액세스 PDF도 함께 첨부됩니다.

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**읽는 곳에서 바로 쓰기**<br>
쓰면서 바로 조판하고, <code>[@</code>를 입력해 인용하세요. LaTeX 설치는 필요 없습니다.

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**학술지 등급을 한눈에**<br>
CAS, JCR, 영향력 지수, CCF, CSSCI를 별도 열에서 오프라인으로 확인합니다.

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Word와 WPS에서 인용**<br>
10,000종 이상의 스타일을 지원합니다. GB/T 7714—2025와 중국어 스타일 287종이 포함됩니다.

</td>
</tr>
</table>

<br>

## AI 에이전트를 위한 설계

OniScholar는 사람과 에이전트가 함께 쓰는 라이브러리를 위해 설계되었습니다. Codex, Claude Code, WorkBuddy, Doubao, DeepSeek Harness 등 에이전트는 문헌을 검색하고, 전문을 읽고, 메모를 작성하고, 컬렉션을 정리하고, 원고에 인용을 삽입하여 PDF로 조판할 수 있습니다.

<img src="assets/architecture.png" alt="OniScholar와 AI 에이전트의 작동 방식" width="100%">

- **라이브러리는 폴더입니다**: 문헌마다 Markdown 파일 하나가 만들어지며, 위쪽에는 메타데이터, 아래쪽에는 메모와 하이라이트가 담깁니다. 루트의 `AGENTS.md`가 파일 형식을 에이전트에게 설명합니다. 에이전트가 쪽 번호와 함께 인용문을 메모에 적으면, 해당 부분이 PDF에서 하이라이트됩니다.
- **`oni` 명령줄 도구**: 가져오기, 전문을 쪽 단위로 읽기, 검색, 참고문헌 목록 생성, 원고 검사와 조판을 구조화된 JSON 출력으로 제공합니다. 같은 컴퓨터에서 실행 중인 앱에만 연결됩니다.
- **onischolar Skill**: 작업 흐름과 근거 규칙을 명확히 정리합니다. 모든 주장에는 출처를 밝히며, 전문이 있으면 PDF의 쪽 번호까지 표시합니다. 모든 참고문헌 목록은 라이브러리에서 가져옵니다.
- **모든 변경은 되돌릴 수 있습니다**: 문헌이나 원고를 수정할 때마다 버전이 저장되고, 삭제한 항목은 휴지통으로 이동합니다.

에이전트에게 아래 문장을 보내면 Skill을 알아서 설치합니다:

```text
Install the onischolar Skill from https://onischolar.com/skills/onischolar/install.md
```

그다음 이렇게 요청해 보세요:

> 내 라이브러리에서 Transformer 관련 논문을 찾아 전문을 읽고, 각 논문의 핵심 방법을 메모에 정리해 줘.

<br>

## Zotero, EndNote, Mendeley, NoteExpress에서 옮기기

OniScholar는 무료 버전 Zotero의 기능을 모두 포함하며, 옮기는 데 몇 분이면 충분합니다.

<img src="assets/migrate.png" alt="네 가지 참고문헌 관리 프로그램에서 OniScholar로 옮기기" width="100%">

- **Zotero 라이브러리 전체를 한 번에 가져오기**: **Add → Migrate from Zotero**를 선택하면 항목, 컬렉션, 태그, 메모, PDF 하이라이트와 주석, PDF 첨부 파일이 함께 옮겨집니다. Zotero를 열어 둔 채로 진행해도 되며, Zotero 데이터는 그대로 유지됩니다. 나중에 다시 실행하면 새로 추가된 항목만 가져옵니다.
- **Zotero로 작성 중이던 Word 문서**: OniScholar 탭에서 **Import Zotero**를 선택하면 인용과 참고문헌 목록을 OniScholar가 이어받습니다.
- **EndNote, Mendeley, NoteExpress**: RIS 또는 BibTeX로 내보낸 뒤 가져오면 중복 항목은 건너뜁니다. 이어서 PDF가 들어 있는 폴더를 가져오세요.

앱별 단계별 안내는 [마이그레이션 가이드](https://onischolar.com/desktop/migrate)에서 확인할 수 있습니다.

<br>

## PDF를 넣으면 문헌 정보가 완성됩니다

- **문헌 정보가 자동으로 채워집니다**: OniScholar는 PDF 안의 DOI, arXiv ID, ISBN, PMID를 읽어 제목, 저자, 학술지를 채웁니다. 식별자가 없는 PDF는 로그인하면 클라우드에서 인식합니다. 원본 파일은 변경되지 않습니다.
- **폴더 전체를 한 번에 가져오기**. DOI, arXiv ID, ISBN, PMID, ADS bibcode로 추가하거나 BibTeX, RIS, Zotero RDF를 가져올 수 있습니다.
- **오픈액세스 PDF 자동 첨부**: 전문이 없는 문헌은 클릭 한 번으로 전문을 찾아줍니다.
- **Chrome과 Safari에서 한 번의 클릭으로 저장**: 읽는 중에 바로 저장할 수 있습니다.
- **컬렉션, 태그, 중복 병합**: 모든 필드를 편집할 수 있습니다.

<br>

## 라이브러리와 글쓰기를 한 앱에서

참고문헌 관리 프로그램, Word, Overleaf를 오갈 필요가 없습니다. Markdown으로 쓰면 입력하는 동시에 옆에서 조판된 PDF를 볼 수 있습니다. 미리보기가 곧 내보내는 파일입니다.

<img src="assets/writer.png" alt="조판된 PDF 미리보기가 있는 작성 화면" width="100%">

- **`[@`를 입력해 인용**: **Related to this paragraph**가 PDF에 남긴 하이라이트를 추천하고, 쪽 번호와 함께 바로 삽입할 수 있습니다.
- **수식, 표, 각주, 그림**, 그리고 정리, 알고리즘, 하위 그림 등의 학술 환경: 수식은 LaTeX 표기법으로 입력하고, 번호는 자동으로 매기며, 목차도 자동으로 생성됩니다.
- **입력과 함께 갱신되는 미리보기**: 입력을 멈추면 바로 새로고침되고, 인용이나 그림을 클릭하면 해당 위치로 이동하며, 문단을 더블클릭하면 편집기의 해당 줄로 돌아갑니다.
- **템플릿을 한 번에 전환**: 중국 학위논문, IEEE Transactions, 블라인드 심사를 지원하는 NeurIPS 논문, 일반 논문, APA 7, MLA 9 템플릿이 기본으로 들어 있으며, 템플릿 소스와 직접 만드는 방법은 [onischolar/templates](https://github.com/onischolar/templates)에 있습니다.
- **인용 검사와 조판 진단**: 누락된 문헌과 알 수 없는 인용을 하나씩 목록으로 보여 주며, 항목을 클릭하면 해당 줄로 이동합니다.
- **원고는 일반 `.md` 파일**입니다. 어떤 편집기로든 열 수 있고 Git으로 관리할 수도 있습니다.

<br>

## 중국어 문헌, 바로 사용 가능

- **CNKI에서 바로 저장**: 브라우저 확장 프로그램이 CNKI와 연동되어, 논문 한 편이나 검색 결과 여러 편을 중국어 제목, 저자, 초록, 키워드까지 완전하게 저장합니다.
- **GB/T 7714—2025**: 2025년판과 2015년판 스타일이 각각 3종씩 내장되어 오프라인에서도 사용할 수 있으며, 새 원고는 기본으로 2025년판 숫자 스타일을 사용합니다.
- **중국 학술지와 학위논문용 스타일 287종**과 중국 학위논문 템플릿을 제공합니다.

<br>

## 학술지 등급과 영향력 지수

논문마다 따로 찾아볼 필요 없이, 문헌 목록에서 학술지 등급을 바로 확인하세요.

<img src="assets/rankings.png" alt="문헌 목록의 학술지 등급" width="100%">

CAS 분위 및 Top 학술지, JCR 분위, 영향력 지수, CCF, PKU Core, CSSCI, CSCD를 지원합니다. 등급은 별도의 열과 필터로 제공되며, 데이터는 내 컴퓨터에 저장되어 오프라인에서도 동작합니다.

<br>

## 읽기와 번역

<img src="assets/reader.png" alt="하이라이트와 메모가 있는 리더 화면" width="100%">

- **하이라이트와 메모는 해당 쪽에 연결된 채** 각 문헌의 메모에 모입니다.
- **어떤 PDF에든 질문하세요**. 답변에는 근거 쪽 번호가 함께 표시됩니다.
- **번역**: 선택한 부분, 문장, 단락을 번역합니다.
- **내 API 연결**: OpenAI 및 Claude 형식의 서비스와 코딩 플랜을 사용할 수 있습니다.

<br>

## Word와 WPS에서 인용

Word 또는 WPS Writer가 설치되어 있으면, OniScholar가 실행될 때 탭을 자동으로 추가합니다. 별도 설정은 필요 없습니다.

- **10,000종 이상의 인용 스타일**과 모든 CSL 스타일을 언제든 바꿔 쓸 수 있습니다.
- **한 번의 클릭으로 업데이트**: 모든 인용과 참고문헌 목록을 새로 고칩니다.
- **철회 알림**: 철회되었거나 우려 표명(expression of concern)이 있는 문헌은 업데이트 전에 목록으로 안내합니다.
- **Keep Text**: 인용을 일반 텍스트로 바꿔, OniScholar를 쓰지 않는 사람과도 문서를 공유할 수 있습니다.

<br>

## 동기화와 백업

- 문헌, 컬렉션, 태그, 메모, 주석이 여러 대의 컴퓨터 사이에서 동기화됩니다.
- 매일 백업하며, 최근 일일 백업 7개와 주간 백업 4개를 보관합니다.
- 업데이트는 백그라운드에서 자동으로 설치됩니다.

<br>

## 다운로드

| 시스템 | 요구 사항 | 다운로드 |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 이상, Apple 실리콘 및 Intel | [onischolar.com](https://onischolar.com/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10 또는 11, 64비트 | [onischolar.com](https://onischolar.com/desktop) |

최신 버전은 [onischolar.com](https://onischolar.com/desktop)에서 다운로드하세요. 앱은 백그라운드에서 자동으로 업데이트됩니다.

<br>

## 커뮤니티

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose): 버그 제보와 기능 요청
- [**Discussions**](https://github.com/onischolar/onischolar/discussions): 질문, 팁, 사용 사례 공유
- [**templates**](https://github.com/onischolar/templates): 학위논문, 학술지, 과제용 조판 템플릿
- [**skills**](https://github.com/onischolar/skills): AI 에이전트용 Skill과 워크플로

커뮤니티 템플릿과 Skill은 [`community-templates.json`](community-templates.json), [`community-skills.json`](community-skills.json)에 정리되어 있습니다. 직접 추가하려면 [기여 가이드](CONTRIBUTING.md)를 참고하세요. 계정, 요금제, 청구서 관련 문의는 [support@onischolar.com](mailto:support@onischolar.com)으로 보내 주세요.

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar 및 OniScholar 로고는 BunnyLabs LLC의 상표입니다</sub>
</div>
