<div align="center">

<a href="https://onischolar.com/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**Работа с литературой, переосмысленная для ИИ-агентов**

Сбор, чтение, цитирование, письмо и вёрстка — в одном приложении.<br>
ИИ-агенты, такие как Codex и Claude Code, управляют вашей библиотекой напрямую.

<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=version&style=flat-square&color=2F4BF5" alt="Последняя версия"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 и 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/community-Discussions-39E3B4?style=flat-square" alt="Обсуждения сообщества"></a>

[**Скачать**](https://onischolar.com/desktop) · [Руководство по переносу](https://onischolar.com/desktop/migrate) · [Справка](https://onischolar.com/desktop/help) · [Обсуждения](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [Italiano](README.it.md) · **Русский** · [Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

<br>

<img src="assets/library.png" alt="Библиотека OniScholar" width="100%">

</div>

<br>

## Главное

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**Создан для ИИ-агентов**<br>
Библиотека — это папка: агенты ищут в ней, читают, редактируют и верстают.

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**Переезд из Zotero**<br>
Записи, заметки, выделения и PDF переезжают вместе с вами. Из EndNote, Mendeley и NoteExpress тоже.

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**Просто добавьте PDF**<br>
Название, авторы и журнал заполнятся сами, а PDF из открытого доступа прикрепятся к записям.

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**Пишите там же, где читаете**<br>
Вёрстка по ходу письма, ссылки по <code>[@</code>, LaTeX устанавливать не нужно.

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**Рейтинги журналов на виду**<br>
CAS, JCR, импакт-фактор, CCF и CSSCI — в отдельной колонке, без интернета.

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Ссылки в Word и WPS**<br>
Более 10 000 стилей, включая GB/T 7714—2025 и 287 китайских.

</td>
</tr>
</table>

<br>

## Создан для ИИ-агентов

OniScholar задуман для библиотеки, с которой работают и люди, и агенты. Codex, Claude Code, WorkBuddy, Doubao, DeepSeek Harness и другие агенты умеют искать источники, читать полные тексты, писать заметки, раскладывать статьи по коллекциям, вставлять ссылки в рукопись и верстать её в PDF.

<img src="assets/architecture.png" alt="Как OniScholar работает с ИИ-агентами" width="100%">

- **Библиотека — это папка**: по одному файлу Markdown на источник, вверху метаданные, ниже заметки и выделения. Файл `AGENTS.md` в корне объясняет агентам форматы. Когда агент записывает в заметку цитату с номером страницы, этот фрагмент выделяется в PDF.
- **Командная строка `oni`**: импорт, постраничное чтение полных текстов, поиск, составление списков литературы, проверка и вёрстка рукописей; результат — в структурированном JSON. Подключается только к приложению на том же компьютере.
- **Skill onischolar**: подробно описывает порядок работы и правила доказательности. У каждого утверждения есть источник — вплоть до страницы PDF, если доступен полный текст, а каждый список литературы составляется по библиотеке.
- **Любое изменение можно отменить**: у каждой правки записи или рукописи сохраняется версия, а удалённое попадает в корзину.

Отправьте агенту эту строку, и он сам установит Skill:

```text
Install the onischolar Skill from https://onischolar.com/skills/onischolar/install.md
```

А потом просите, например, так:

> Найди в моей библиотеке статьи о трансформерах, прочитай их целиком и запиши основной метод каждой в её заметки.

<br>

## Переезд из Zotero, EndNote, Mendeley или NoteExpress

OniScholar умеет всё, что есть в бесплатной версии Zotero, а переход занимает считаные минуты.

<img src="assets/migrate.png" alt="Переход в OniScholar из четырёх библиографических менеджеров" width="100%">

- **Вся библиотека Zotero за один шаг**: выберите **Add → Migrate from Zotero** — записи, коллекции, теги, заметки, выделения и аннотации в PDF, а также PDF-вложения переедут вместе. Zotero можно не закрывать, его данные останутся как есть. При повторном запуске добавятся только новые записи.
- **Документы Word, начатые с Zotero**: выберите **Import Zotero** на вкладке OniScholar, и дальше ссылками и списком литературы будет управлять OniScholar.
- **EndNote, Mendeley и NoteExpress**: экспортируйте RIS или BibTeX и импортируйте файл (дубликаты пропускаются), затем импортируйте папку с PDF.

Пошаговые инструкции для каждой программы — в [руководстве по переносу](https://onischolar.com/desktop/migrate).

<br>

## Добавьте PDF — получите готовую запись

- **Запись заполняется сама**: OniScholar находит в PDF DOI, идентификатор arXiv, ISBN или PMID и дополняет название, авторов и журнал. PDF без идентификатора распознаются в облаке, если вы вошли в аккаунт. Исходный файл остаётся как есть.
- **Импорт целой папки за один раз**, добавление по DOI, идентификатору arXiv, ISBN, PMID или ADS bibcode, а также импорт BibTeX, RIS и Zotero RDF.
- **PDF из открытого доступа прикрепляются сами**, а для записей без них полный текст находится в один клик.
- **Сохранение из Chrome и Safari** в один клик прямо во время чтения.
- **Коллекции, теги и объединение дубликатов**; редактируется каждое поле.

<br>

## Библиотека и тексты в одном приложении

Больше не нужно переключаться между библиографическим менеджером, Word и Overleaf. Пишите в Markdown — свёрстанный PDF обновляется рядом по ходу набора. Что в предпросмотре, то и в экспортированном файле.

<img src="assets/writer.png" alt="Режим письма с предпросмотром свёрстанного PDF" width="100%">

- **Наберите `[@`, чтобы вставить ссылку**: раздел **Related to this paragraph** предлагает ваши выделения из PDF — их можно вставить сразу с номерами страниц
- **Формулы, таблицы, сноски и рисунки**, а также теоремы, алгоритмы и подрисунки: формулы в нотации LaTeX, автоматическая нумерация и готовое оглавление
- **Предпросмотр не отстаёт**: обновляется, как только вы делаете паузу; щелчок по ссылке на источник или по рисунку переносит к нужному месту, двойной щелчок по абзацу возвращает к его строке в редакторе
- **Смена шаблона в один клик**: встроены китайская диссертация, IEEE Transactions, статья NeurIPS для слепого рецензирования, обычная статья, APA 7 и MLA 9; их исходники и руководство по созданию своих шаблонов — в [onischolar/templates](https://github.com/onischolar/templates)
- **Проверка ссылок и диагностика вёрстки**: недостающие источники и неизвестные ссылки перечислены по одной, от каждой — один клик до нужной строки
- **Рукопись — это обычный файл `.md`**, который можно открыть в любом редакторе или хранить в Git

<br>

## Китайская литература — из коробки

- **Сохранение из CNKI**: расширение для браузера работает с CNKI и сохраняет одну статью или выбранные результаты поиска с полными названиями, авторами, аннотациями и ключевыми словами на китайском
- **GB/T 7714—2025**: по три стиля редакций 2025 и 2015 годов встроены и работают без интернета; в новых рукописях по умолчанию — числовой стиль 2025 года
- **287 стилей для китайских журналов и диссертаций**, а также шаблон китайской диссертации

<br>

## Рейтинги журналов и импакт-факторы

Рейтинг каждого журнала виден прямо в списке статей — не нужно искать по одной.

<img src="assets/rankings.png" alt="Рейтинги журналов в списке статей" width="100%">

Поддерживаются квартили CAS и топ-журналы, квартили JCR, импакт-фактор, CCF, PKU Core, CSSCI и CSCD. Для рейтингов есть отдельная колонка и фильтр, а данные хранятся на вашем компьютере и доступны без интернета.

<br>

## Чтение и перевод

<img src="assets/reader.png" alt="Окно чтения с выделениями и заметками" width="100%">

- **Выделения и заметки привязаны к своим страницам** и собираются в заметках к каждой статье
- **Вопросы к любому PDF**: ответы со ссылками на страницы
- **Перевод** выделенного фрагмента, предложения или абзаца
- **Свой API**: сервисы в форматах OpenAI и Claude и подписки для программирования

<br>

## Ссылки в Word и WPS

Если установлен Word или WPS Writer, OniScholar при запуске сам добавляет в него свою вкладку. Настраивать ничего не нужно.

- **Более 10 000 стилей цитирования** и любые стили CSL; стиль можно сменить в любой момент
- **Обновление в один клик** всех ссылок и списка литературы
- **Предупреждения об отзыве**: источники с пометкой об отзыве или о редакционной обеспокоенности перечисляются перед обновлением
- **Keep Text**: превратите ссылки в обычный текст и делитесь документом с теми, у кого нет OniScholar

<br>

## Синхронизация и резервные копии

- Источники, коллекции, теги, заметки и аннотации синхронизируются между вашими компьютерами
- Ежедневное резервное копирование: хранятся ежедневные копии за последние 7 дней и 4 еженедельные
- Обновления устанавливаются сами в фоновом режиме

<br>

## Скачать

| Система | Требования | Загрузка |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 или новее, Apple silicon и Intel | [onischolar.com](https://onischolar.com/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10 или 11, 64-разрядная | [onischolar.com](https://onischolar.com/desktop) |

Скачайте последнюю версию на [onischolar.com](https://onischolar.com/desktop); дальше приложение обновляется само в фоновом режиме.

<br>

## Сообщество

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose): сообщения об ошибках и пожелания
- [**Discussions**](https://github.com/onischolar/onischolar/discussions): вопросы, советы и ваши работы
- [**templates**](https://github.com/onischolar/templates): шаблоны вёрстки для диссертаций, журналов и учебных работ
- [**skills**](https://github.com/onischolar/skills): Skill и сценарии работы для ИИ-агентов

Шаблоны и Skill от сообщества перечислены в [`community-templates.json`](community-templates.json) и [`community-skills.json`](community-skills.json); как добавить свои, описано в [руководстве для участников](CONTRIBUTING.md). По вопросам аккаунтов, тарифов и счетов пишите на [support@onischolar.com](mailto:support@onischolar.com).

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar and the OniScholar logo are trademarks of BunnyLabs LLC</sub>
</div>
