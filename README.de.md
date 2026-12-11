<div align="center">

<a href="https://onischolar.com/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**Referenzverwaltung für das KI-Zeitalter**

Sammeln, lesen, zitieren, schreiben und setzen, alles in einer App.<br>
KI-Agenten wie Codex und Claude Code verwalten deine Bibliothek direkt.

<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=version&style=flat-square&color=2F4BF5" alt="Aktuelle Version"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 und 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/community-Discussions-39E3B4?style=flat-square" alt="Community-Diskussionen"></a>

[**Download**](https://onischolar.com/desktop) · [Migrationsleitfaden](https://onischolar.com/desktop/migrate) · [Hilfe](https://onischolar.com/desktop/help) · [Diskussionen](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Português](README.pt-BR.md)

<br>

<img src="assets/library.png" alt="Die OniScholar-Bibliothek" width="100%">

</div>

<br>

## Highlights

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**Für KI-Agenten gebaut**<br>
Deine Bibliothek ist ein Ordner, den Agenten durchsuchen, lesen, bearbeiten und setzen können.

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**Umzug aus Zotero**<br>
Einträge, Notizen, Markierungen und PDFs kommen mit. Auch EndNote, Mendeley und NoteExpress werden unterstützt.

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**PDF einfach ablegen**<br>
Titel, Autoren und Zeitschrift werden automatisch ausgefüllt, frei zugängliche PDFs gleich mit angehängt.

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**Schreiben, wo du liest**<br>
Der Satz entsteht beim Schreiben. Tippe <code>[@</code>, um zu zitieren, ganz ohne LaTeX-Installation.

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**Zeitschriftenrankings auf einen Blick**<br>
CAS, JCR, Impact-Faktor, CCF und CSSCI in einer eigenen Spalte, auch offline.

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Zitieren in Word und WPS**<br>
Über 10.000 Stile, darunter GB/T 7714—2025 und 287 chinesische Stile.

</td>
</tr>
</table>

<br>

## Für KI-Agenten gebaut

OniScholar ist für eine Bibliothek gemacht, die Menschen und Agenten gemeinsam nutzen. Codex, Claude Code, WorkBuddy, Doubao, DeepSeek Harness und andere Agenten können Literatur suchen, Volltexte lesen, Notizen schreiben, Sammlungen ordnen, Zitate in ein Manuskript einfügen und es als PDF setzen.

<img src="assets/architecture.png" alt="So arbeitet OniScholar mit KI-Agenten" width="100%">

- **Die Bibliothek ist ein Ordner**: eine Markdown-Datei pro Literaturangabe, mit Metadaten oben sowie Notizen und Markierungen darunter. Eine `AGENTS.md` im Stammordner erklärt Agenten die Formate. Schreibt ein Agent ein Zitat mit Seitenzahl in eine Notiz, wird die Stelle im PDF markiert.
- **Die `oni`-Kommandozeile**: importieren, Volltexte seitenweise lesen, suchen, Literaturverzeichnisse erstellen sowie Manuskripte prüfen und als PDF setzen, mit strukturierter JSON-Ausgabe. Sie verbindet sich nur mit der App auf demselben Computer.
- **Der onischolar Skill**: beschreibt den Arbeitsablauf und die Belegregeln. Jede Aussage nennt ihre Quelle, bei vorhandenem Volltext bis auf die PDF-Seite genau, und jedes Literaturverzeichnis stammt aus der Bibliothek.
- **Jede Änderung lässt sich rückgängig machen**: jede Bearbeitung eines Eintrags oder Manuskripts wird versioniert, gelöschte Einträge landen im Papierkorb.

Schick deinem Agenten diese Zeile, dann installiert er den Skill selbst:

```text
Installiere den onischolar Skill über https://onischolar.com/skills/onischolar/install.md
```

Danach kannst du zum Beispiel fragen:

> Suche in meiner Bibliothek die Arbeiten zu Transformern, lies sie vollständig und schreibe die Kernmethode jeder Arbeit in ihre Notizen.

<br>

## Umzug aus Zotero, EndNote, Mendeley oder NoteExpress

OniScholar bietet alles, was die kostenlose Version von Zotero bietet, und der Wechsel dauert nur wenige Minuten.

<img src="assets/migrate.png" alt="Umstieg von vier Literaturverwaltungen zu OniScholar" width="100%">

- **Deine gesamte Zotero-Bibliothek in einem Schritt**: wähle **Add → Migrate from Zotero**. Dann kommen Einträge, Sammlungen, Schlagwörter, Notizen, PDF-Markierungen und -Anmerkungen sowie PDF-Anhänge mit. Zotero kann geöffnet bleiben, seine Daten bleiben unverändert. Führst du den Import später erneut aus, werden nur neue Einträge hinzugefügt.
- **Word-Dokumente, die du mit Zotero begonnen hast**: wähle auf dem OniScholar-Reiter **Import Zotero**. OniScholar übernimmt dann die Zitate und das Literaturverzeichnis.
- **EndNote, Mendeley und NoteExpress**: exportiere RIS oder BibTeX und importiere die Datei. Dubletten werden dabei übersprungen. Importiere anschließend den Ordner mit deinen PDFs.

Schritt-für-Schritt-Anleitungen für jede App findest du im [Migrationsleitfaden](https://onischolar.com/desktop/migrate).

<br>

## Ein PDF ablegen, eine Literaturangabe erhalten

- **Der Eintrag füllt sich selbst aus**: OniScholar liest DOI, arXiv-ID, ISBN oder PMID im PDF und ergänzt Titel, Autoren und Zeitschrift. PDFs ohne Kennung werden bei angemeldeter Nutzung in der Cloud erkannt. Deine Originaldatei bleibt unverändert.
- **Ganze Ordner auf einmal importieren** oder Einträge per DOI, arXiv-ID, ISBN, PMID oder ADS-Bibcode hinzufügen. Außerdem lassen sich BibTeX, RIS und Zotero RDF importieren.
- **Frei zugängliche PDFs werden angehängt**. Mit einem Klick findest du den Volltext für Einträge, denen er fehlt.
- **Speichern aus Chrome und Safari** mit einem Klick, während du liest.
- **Sammlungen, Schlagwörter und Zusammenführen von Dubletten**, jedes Feld ist bearbeitbar.

<br>

## Bibliothek und Schreiben in einer App

Kein Wechseln mehr zwischen Literaturverwaltung, Word und Overleaf. Schreibe in Markdown und sieh die gesetzte PDF-Vorschau daneben, während du tippst. Die Vorschau ist die Datei, die du exportierst.

<img src="assets/writer.png" alt="Die Schreibansicht mit der gesetzten PDF-Vorschau" width="100%">

- **Tippe `[@`, um zu zitieren**: **Related to this paragraph** schlägt die Markierungen aus deinen PDFs vor, bereit zum Einfügen mit Seitenzahlen
- **Gleichungen, Tabellen, Fußnoten und Abbildungen** sowie Theoreme, Algorithmen und Teilabbildungen: Gleichungen in LaTeX-Notation, automatische Nummerierung und ein generiertes Inhaltsverzeichnis
- **Eine Vorschau, die immer aktuell ist**: Sie aktualisiert sich, sobald du kurz innehältst; ein Klick auf eine Zitierung oder Abbildung springt dorthin, und ein Doppelklick auf einen Absatz führt zurück zur passenden Zeile im Editor
- **Vorlagen mit einem Klick wechseln**: eine chinesische Abschlussarbeit, IEEE Transactions, ein NeurIPS-Paper mit Blind-Review, ein allgemeiner Artikel, APA 7 und MLA 9 sind integriert. Quelldateien und eine Anleitung zum Erstellen eigener Vorlagen findest du unter [onischolar/templates](https://github.com/onischolar/templates).
- **Zitatprüfung und Satzdiagnose**: fehlende Literaturangaben und unbekannte Zitate werden einzeln aufgelistet, jeweils nur einen Klick von ihrer Zeile entfernt
- **Ein Manuskript ist eine einfache `.md`-Datei**, die du in jedem Editor öffnen oder in Git aufbewahren kannst

<br>

## Chinesische Literatur, sofort einsatzbereit

- **Speichern aus CNKI**: die Browser-Erweiterung arbeitet mit CNKI und speichert einzelne Arbeiten oder eine Auswahl von Suchergebnissen mit vollständigen chinesischen Titeln, Autoren, Abstracts und Schlagwörtern
- **GB/T 7714—2025**: je drei Stile für die Ausgaben 2025 und 2015 sind integriert und funktionieren offline. Neue Manuskripte verwenden standardmäßig den nummerierten Stil von 2025.
- **287 Stile für chinesische Zeitschriften und Abschlussarbeiten**, dazu eine Vorlage für chinesische Abschlussarbeiten

<br>

## Zeitschriftenrankings und Impact-Faktoren

Sieh das Ranking jeder Zeitschrift direkt in deiner Literaturliste, statt es Artikel für Artikel nachzuschlagen.

<img src="assets/rankings.png" alt="Zeitschriftenrankings in der Literaturliste" width="100%">

Unterstützt werden CAS-Quartile und Top-Journale, JCR-Quartile, Impact-Faktor, CCF, PKU Core, CSSCI und CSCD. Rankings erhalten eine eigene Spalte und einen eigenen Filter. Die Daten werden auf deinem Computer gespeichert, sodass alles auch offline funktioniert.

<br>

## Lesen und übersetzen

<img src="assets/reader.png" alt="Der Reader mit Markierungen und Notizen" width="100%">

- **Markierungen und Notizen bleiben mit ihrer Seite verknüpft** und werden in den Notizen jedes Eintrags gesammelt
- **Stelle jedem PDF eine Frage**. Antworten verweisen auf ihre Seiten.
- **Übersetze** eine Auswahl, einen Satz oder einen Absatz
- **Eigene API verwenden**: Dienste im OpenAI- und Claude-Format sowie Coding-Pläne

<br>

## Zitieren in Word und WPS

Ist Word oder WPS Writer installiert, fügt OniScholar beim Start automatisch seinen Reiter hinzu. Du musst nichts einrichten.

- **Über 10.000 Zitierstile**, dazu jeder CSL-Stil, jederzeit umschaltbar
- **Mit einem Klick aktualisieren**, um alle Zitate und das Literaturverzeichnis zu erneuern
- **Hinweise auf Zurückziehungen**: Literaturangaben, die als zurückgezogen oder mit einem Expression-of-Concern-Vermerk gekennzeichnet sind, werden vor einer Aktualisierung aufgelistet
- **Keep Text**: teile dein Dokument mit Personen, die OniScholar nicht nutzen, indem du die Zitate in Klartext umwandelst

<br>

## Synchronisierung und Sicherungen

- Literaturangaben, Sammlungen, Schlagwörter, Notizen und Anmerkungen werden zwischen deinen Computern synchronisiert
- Tägliche Sicherungen: die letzten 7 täglichen und 4 wöchentlichen Kopien bleiben erhalten
- Updates werden im Hintergrund automatisch installiert

<br>

## Download

| System | Anforderungen | Download |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 oder neuer, Apple Silicon und Intel | [onischolar.com](https://onischolar.com/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10 oder 11, 64-Bit | [onischolar.com](https://onischolar.com/desktop) |

Die neueste Version gibt es auf [onischolar.com](https://onischolar.com/desktop); die App aktualisiert sich im Hintergrund selbst.

<br>

## Community

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose): Fehlerberichte und Funktionswünsche
- [**Discussions**](https://github.com/onischolar/onischolar/discussions): Fragen, Tipps und Erfahrungsberichte
- [**templates**](https://github.com/onischolar/templates): Vorlagen für Abschlussarbeiten, Zeitschriften und Studienarbeiten
- [**skills**](https://github.com/onischolar/skills): Skills und Workflows für KI-Agenten

Community-Vorlagen und -Skills sind in [`community-templates.json`](community-templates.json) und [`community-skills.json`](community-skills.json) aufgeführt. Im [Leitfaden für Beiträge](CONTRIBUTING.md) erfährst du, wie du eigene ergänzt. Für Konten, Tarife und Rechnungen wende dich bitte an [support@onischolar.com](mailto:support@onischolar.com).

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar und das OniScholar-Logo sind Marken der BunnyLabs LLC</sub>
</div>
