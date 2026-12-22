<div align="center">

<a href="https://onischolar.com/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**La gestione bibliografica, ripensata per gli agenti IA**

Raccogli, leggi, cita, scrivi e impagina in un’unica app.<br>
Agenti IA come Codex e Claude Code gestiscono direttamente la tua libreria.

<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=version&style=flat-square&color=2F4BF5" alt="Ultima versione"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 e 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/community-Discussions-39E3B4?style=flat-square" alt="Discussioni della community"></a>

[**Scarica**](https://onischolar.com/desktop) · [Guida alla migrazione](https://onischolar.com/desktop/migrate) · [Assistenza](https://onischolar.com/desktop/help) · [Discussioni](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · **Italiano** · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

<br>

<img src="assets/library.png" alt="La libreria di OniScholar" width="100%">

</div>

<br>

## In primo piano

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**Pensato per gli agenti IA**<br>
La libreria è una cartella: gli agenti possono cercare, leggere, modificare e impaginare.

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**Porta tutto da Zotero**<br>
Voci, note, evidenziazioni e PDF vengono con te. Anche da EndNote, Mendeley e NoteExpress.

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**Basta trascinare un PDF**<br>
Titolo, autori e rivista si compilano da soli, con i PDF open access allegati.

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**Scrivi dove leggi**<br>
Impagina mentre scrivi e cita con <code>[@</code>, senza installare LaTeX.

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**Ranking delle riviste a colpo d’occhio**<br>
CAS, JCR, impact factor, CCF e CSSCI in una colonna dedicata, offline.

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Citazioni in Word e WPS**<br>
Oltre 10.000 stili, tra cui GB/T 7714—2025 e 287 stili cinesi.

</td>
</tr>
</table>

<br>

## Pensato per gli agenti IA

OniScholar è progettato per una libreria condivisa tra persone e agenti. Codex, Claude Code, WorkBuddy, Doubao, DeepSeek Harness e altri agenti possono cercare riferimenti, leggere il testo completo, scrivere note, organizzare raccolte, inserire citazioni in un manoscritto e impaginarlo in PDF.

<img src="assets/architecture.png" alt="Come OniScholar lavora con gli agenti IA" width="100%">

- **La libreria è una cartella**: un file Markdown per ogni riferimento, con i metadati in cima e sotto note ed evidenziazioni. Un file `AGENTS.md` nella cartella principale spiega i formati agli agenti. Quando un agente riporta in una nota una citazione con il numero di pagina, il passo viene evidenziato nel PDF.
- **La riga di comando `oni`**: importa, legge il testo completo pagina per pagina, cerca, crea bibliografie, controlla e impagina manoscritti, con output JSON strutturato. Si collega solo all’app in esecuzione sullo stesso computer.
- **La Skill onischolar**: definisce il flusso di lavoro e le regole sulle fonti. Ogni affermazione indica la sua fonte, fino alla pagina del PDF quando il testo completo è disponibile, e ogni bibliografia proviene dalla libreria.
- **Ogni modifica è annullabile**: ogni intervento su un riferimento o un manoscritto ha la sua versione e gli elementi eliminati finiscono nel cestino.

Invia questa riga al tuo agente e la Skill se la installa da solo:

```text
Install the onischolar Skill from https://onischolar.com/skills/onischolar/install.md
```

Poi chiedi, per esempio:

> Trova nella mia libreria gli articoli sui Transformer, leggili per intero e riporta nelle note di ciascuno il metodo principale.

<br>

## Passa a OniScholar da Zotero, EndNote, Mendeley o NoteExpress

OniScholar offre tutto ciò che fa la versione gratuita di Zotero, e il passaggio richiede pochi minuti.

<img src="assets/migrate.png" alt="Il passaggio a OniScholar da quattro gestori bibliografici" width="100%">

- **Tutta la libreria Zotero in un solo passaggio**: scegli **Add → Migrate from Zotero** e porti con te voci, raccolte, tag, note, evidenziazioni e annotazioni dei PDF e allegati PDF. Zotero può restare aperto e i suoi dati restano come sono. Se ripeti l’operazione, vengono aggiunte solo le voci nuove.
- **Documenti Word iniziati con Zotero**: scegli **Import Zotero** nella scheda OniScholar, e OniScholar prende in carico citazioni e bibliografia.
- **EndNote, Mendeley e NoteExpress**: esporta in RIS o BibTeX e importa il file, saltando i duplicati, poi importa la cartella con i PDF.

Le istruzioni passo per passo per ogni app sono nella [guida alla migrazione](https://onischolar.com/desktop/migrate).

<br>

## Trascina un PDF, ottieni un riferimento

- **La scheda si compila da sola**: OniScholar legge DOI, arXiv ID, ISBN o PMID nel PDF e completa titolo, autori e rivista. I PDF senza identificatore vengono riconosciuti nel cloud dopo l’accesso. Il file originale resta com’è.
- **Importa cartelle intere in una volta**, aggiungi tramite DOI, arXiv ID, ISBN, PMID o ADS bibcode, oppure importa BibTeX, RIS e Zotero RDF.
- **PDF open access allegati**, e un clic cerca il testo completo dei riferimenti che ne sono privi.
- **Salvataggio da Chrome e Safari** con un clic, mentre leggi.
- **Raccolte, tag e unione dei duplicati**, con tutti i campi modificabili.

<br>

## Libreria e scrittura in un’unica app

Niente più salti tra gestore bibliografico, Word e Overleaf. Scrivi in Markdown e, mentre digiti, hai accanto il PDF impaginato. L’anteprima è il file che esporti.

<img src="assets/writer.png" alt="La vista di scrittura con l’anteprima del PDF impaginato" width="100%">

- **Digita `[@` per citare**: **Related to this paragraph** suggerisce le evidenziazioni fatte nei tuoi PDF, pronte da inserire con il numero di pagina
- **Equazioni, tabelle, note a piè di pagina e figure**, oltre a teoremi, algoritmi e sottofigure: equazioni in notazione LaTeX, numerazione automatica e indice generato
- **Anteprima sempre aggiornata**: si aggiorna appena fai una pausa; un clic su una citazione o una figura porta al punto corrispondente, un doppio clic su un paragrafo riporta alla sua riga nell’editor
- **Cambio di modello in un clic**: tesi cinese, IEEE Transactions, articolo NeurIPS con revisione in cieco, articolo generico, APA 7 e MLA 9 sono inclusi; i sorgenti e una guida per crearne di tuoi sono in [onischolar/templates](https://github.com/onischolar/templates)
- **Controllo delle citazioni e diagnostica di impaginazione**: riferimenti mancanti e citazioni sconosciute sono elencati uno per uno, ciascuno a un clic dalla sua riga
- **Il manoscritto è un semplice file `.md`** da aprire con qualsiasi editor o conservare in Git

<br>

## Letteratura cinese, pronta all’uso

- **Salvataggio da CNKI**: l’estensione del browser funziona con CNKI e salva un singolo articolo o una selezione di risultati, con titoli, autori, abstract e parole chiave completi in cinese
- **GB/T 7714—2025**: tre stili ciascuno per le edizioni 2025 e 2015, inclusi e disponibili offline; i nuovi manoscritti usano lo stile numerico 2025
- **287 stili per riviste e tesi cinesi**, più un modello di tesi cinese

<br>

## Ranking delle riviste e impact factor

Il ranking di ogni rivista compare direttamente nell’elenco dei riferimenti, senza cercarlo articolo per articolo.

<img src="assets/rankings.png" alt="I ranking delle riviste nell’elenco dei riferimenti" width="100%">

Sono supportati quartili CAS e riviste Top, quartili JCR, impact factor, CCF, PKU Core, CSSCI e CSCD. I ranking hanno una colonna e un filtro dedicati, e i dati sono salvati sul tuo computer, quindi funzionano offline.

<br>

## Leggi e traduci

<img src="assets/reader.png" alt="Il lettore con evidenziazioni e note" width="100%">

- **Evidenziazioni e note restano collegate alla pagina** e si raccolgono nelle note di ogni riferimento
- **Domande su qualsiasi PDF**: le risposte citano le pagine
- **Traduzione** di una selezione, una frase o un paragrafo
- **Usa le tue API**: servizi in formato OpenAI e Claude e piani per il coding

<br>

## Cita in Word e WPS

Se Word o WPS Writer sono installati, OniScholar aggiunge automaticamente la sua scheda all’avvio. Non c’è nulla da configurare.

- **Oltre 10.000 stili citazionali**, più qualsiasi stile CSL, intercambiabili in ogni momento
- **Aggiornamento in un clic** di tutte le citazioni e della bibliografia
- **Avvisi di ritrattazione**: prima di un aggiornamento vengono elencati i riferimenti segnalati come ritrattati o oggetto di un’expression of concern
- **Keep Text**: per condividere con chi non usa OniScholar, trasforma le citazioni in testo semplice

<br>

## Sincronizzazione e backup

- Riferimenti, raccolte, tag, note e annotazioni si sincronizzano tra i tuoi computer
- Backup giornalieri, conservando le ultime 7 copie giornaliere e 4 settimanali
- Gli aggiornamenti si installano in background

<br>

## Download

| Sistema | Requisiti | Download |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 o successivo, Apple silicon e Intel | [onischolar.com](https://onischolar.com/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10 o 11, 64 bit | [onischolar.com](https://onischolar.com/desktop) |

Scarica l’ultima versione da [onischolar.com](https://onischolar.com/desktop); l’app si aggiorna da sola in background.

<br>

## Community

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose): segnalazioni di bug e richieste di funzionalità
- [**Discussions**](https://github.com/onischolar/onischolar/discussions): domande, consigli e lavori da mostrare
- [**templates**](https://github.com/onischolar/templates): modelli di impaginazione per tesi, riviste ed elaborati universitari
- [**skills**](https://github.com/onischolar/skills): skill e flussi di lavoro per agenti IA

I modelli e le skill della community sono elencati in [`community-templates.json`](community-templates.json) e [`community-skills.json`](community-skills.json); per aggiungere i tuoi, consulta la [guida per contribuire](CONTRIBUTING.md). Per account, piani e fatture, scrivi a [support@onischolar.com](mailto:support@onischolar.com).

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar and the OniScholar logo are trademarks of BunnyLabs LLC</sub>
</div>
