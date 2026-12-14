<div align="center">

<a href="https://onischolar.com/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**La gestion de références à l'ère de l'IA**

Collecter, lire, citer, rédiger et mettre en page dans une seule application.<br>
Des agents IA comme Codex et Claude Code gèrent directement votre bibliothèque.

<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=version&style=flat-square&color=2F4BF5" alt="Dernière version"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 et 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/community-Discussions-39E3B4?style=flat-square" alt="Discussions de la communauté"></a>

[**Télécharger**](https://onischolar.com/desktop) · [Guide de migration](https://onischolar.com/desktop/migrate) · [Aide](https://onischolar.com/desktop/help) · [Discussions](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [Português](README.pt-BR.md)

<br>

<img src="assets/library.png" alt="La bibliothèque OniScholar" width="100%">

</div>

<br>

## Points forts

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**Conçu pour les agents IA**<br>
Votre bibliothèque est un dossier que les agents peuvent rechercher, lire, modifier et mettre en page.

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**Migrer depuis Zotero**<br>
Références, notes, surlignages et PDF suivent. EndNote, Mendeley et NoteExpress aussi.

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**Déposez un PDF**<br>
Titre, auteurs et revue se remplissent automatiquement, avec les PDF en libre accès joints.

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**Rédigez là où vous lisez**<br>
Mise en page en temps réel, tapez <code>[@</code> pour citer, sans installer LaTeX.

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**Classements des revues en un coup d'œil**<br>
CAS, JCR, facteur d'impact, CCF et CSSCI dans une colonne dédiée, hors ligne.

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Citer dans Word et WPS**<br>
Plus de 10 000 styles, dont GB/T 7714—2025 et 287 styles chinois.

</td>
</tr>
</table>

<br>

## Conçu pour les agents IA

OniScholar est conçu pour une bibliothèque partagée par les personnes et les agents. Codex, Claude Code, WorkBuddy, Doubao, DeepSeek Harness et d'autres agents peuvent rechercher des références, lire le texte intégral, rédiger des notes, organiser les collections, insérer des citations dans un manuscrit et le mettre en page au format PDF.

<img src="assets/architecture.png" alt="Fonctionnement d'OniScholar avec les agents IA" width="100%">

- **La bibliothèque est un dossier** : un fichier Markdown par référence, avec les métadonnées en haut et les notes et surlignages en dessous. Un fichier `AGENTS.md` à la racine explique les formats aux agents. Lorsqu'un agent inscrit dans une note une citation avec son numéro de page, le passage est surligné dans le PDF.
- **La ligne de commande `oni`** : importer, lire le texte intégral page par page, rechercher, générer des bibliographies, vérifier et mettre en page les manuscrits, avec une sortie JSON structurée. Elle ne se connecte qu'à l'application lancée sur le même ordinateur.
- **Le Skill onischolar** : décrit le flux de travail et les règles de preuve. Chaque affirmation indique sa source, jusqu'à la page du PDF lorsque le texte intégral est disponible, et chaque bibliographie provient de la bibliothèque.
- **Chaque modification peut être annulée** : chaque changement d'une référence ou d'un manuscrit est versionné, et les éléments supprimés vont dans la corbeille.

Envoyez cette ligne à votre agent, qui installera lui-même le Skill :

```text
Installez le onischolar Skill depuis https://onischolar.com/skills/onischolar/install.md
```

Puis posez des questions comme :

> Trouve dans ma bibliothèque les articles sur les Transformers, lis-les en entier et note la méthode principale de chacun dans ses notes.

<br>

## Migrer depuis Zotero, EndNote, Mendeley ou NoteExpress

OniScholar couvre tout ce que fait la version gratuite de Zotero, et le passage prend quelques minutes.

<img src="assets/migrate.png" alt="Passage de quatre gestionnaires de références à OniScholar" width="100%">

- **Importer toute votre bibliothèque Zotero en une étape** : choisissez **Add → Migrate from Zotero** et vos références, collections, étiquettes, notes, surlignages et annotations PDF, ainsi que les pièces jointes PDF, sont transférés. Zotero peut rester ouvert et ses données ne sont pas modifiées. Relancez l'opération plus tard et seuls les nouveaux éléments seront ajoutés.
- **Documents Word créés avec Zotero** : choisissez **Import Zotero** dans l'onglet OniScholar, et OniScholar reprend les citations et la bibliographie.
- **EndNote, Mendeley et NoteExpress** : exportez au format RIS ou BibTeX puis importez le fichier, les doublons étant ignorés, puis importez le dossier contenant vos PDF.

Les instructions détaillées pour chaque application sont disponibles dans le [guide de migration](https://onischolar.com/desktop/migrate).

<br>

## Déposez un PDF, obtenez une référence

- **La fiche se remplit toute seule** : OniScholar lit le DOI, l'identifiant arXiv, l'ISBN ou le PMID présent dans le PDF et complète le titre, les auteurs et la revue. Les PDF sans identifiant sont reconnus dans le cloud lorsque vous êtes connecté. Votre fichier d'origine reste inchangé.
- **Importez un dossier entier d'un coup**, ajoutez par DOI, identifiant arXiv, ISBN, PMID ou bibcode ADS, ou importez des fichiers BibTeX, RIS et Zotero RDF.
- **PDF en libre accès joints automatiquement**, et un clic suffit pour retrouver le texte intégral des références qui en sont dépourvues.
- **Enregistrez depuis Chrome et Safari** en un clic pendant votre lecture.
- **Collections, étiquettes et fusion des doublons**, avec chaque champ modifiable.

<br>

## Votre bibliothèque et votre rédaction dans une seule application

Fini les allers-retours entre un gestionnaire de références, Word et Overleaf. Rédigez en Markdown et voyez le PDF mis en page à côté de votre texte, au fil de la frappe. L'aperçu est le fichier que vous exportez.

<img src="assets/writer.png" alt="La vue de rédaction avec son aperçu PDF mis en page" width="100%">

- **Tapez `[@` pour citer** : **Related to this paragraph** propose les surlignages faits dans vos PDF, prêts à être insérés avec leurs numéros de page
- **Équations, tableaux, notes de bas de page et figures**, ainsi que théorèmes, algorithmes et sous-figures : équations en notation LaTeX, numérotation automatique et table des matières générée
- **Un aperçu toujours à jour** : il se rafraîchit dès que vous marquez une pause ; cliquez sur une citation ou une figure pour y accéder, et double-cliquez sur un paragraphe pour revenir à sa ligne dans l'éditeur
- **Changez de modèle en un clic** : un mémoire de recherche chinois, IEEE Transactions, un article NeurIPS avec évaluation en double aveugle, un article général, APA 7 et MLA 9 sont intégrés ; les fichiers sources et un guide pour créer les vôtres sont dans [onischolar/templates](https://github.com/onischolar/templates)
- **Vérification des citations et diagnostics de mise en page** : les références manquantes et les citations inconnues sont listées une à une, chacune accessible d'un clic depuis sa ligne
- **Un manuscrit est un simple fichier `.md`** que vous pouvez ouvrir dans n'importe quel éditeur ou conserver dans Git

<br>

## Littérature chinoise, prête à l'emploi

- **Enregistrer depuis CNKI** : l'extension de navigateur fonctionne avec CNKI et enregistre un article ou une sélection de résultats de recherche avec les titres, auteurs, résumés et mots-clés chinois complets
- **GB/T 7714—2025** : trois styles pour chacune des éditions 2025 et 2015 sont intégrés et fonctionnent hors ligne ; les nouveaux manuscrits utilisent par défaut le style numérique 2025
- **287 styles pour les revues et mémoires chinois**, ainsi qu'un modèle de mémoire chinois

<br>

## Classements des revues et facteurs d'impact

Consultez le classement de chaque revue directement dans votre liste de références, sans le chercher article par article.

<img src="assets/rankings.png" alt="Classements des revues dans la liste de références" width="100%">

Les quartiles CAS et les Top journals, les quartiles JCR, le facteur d'impact, CCF, PKU Core, CSSCI et CSCD sont pris en charge. Les classements disposent de leur propre colonne et filtre, et les données sont stockées sur votre ordinateur, ce qui permet de les utiliser hors ligne.

<br>

## Lire et traduire

<img src="assets/reader.png" alt="Le lecteur avec surlignages et notes" width="100%">

- **Les surlignages et notes restent liés à leur page** et sont regroupés dans les notes de chaque référence
- **Interrogez n'importe quel PDF** ; les réponses citent leurs pages
- **Traduisez** une sélection, une phrase ou un paragraphe
- **Utilisez votre propre API** : services au format OpenAI et Claude, ainsi que les forfaits de programmation

<br>

## Citer dans Word et WPS

Lorsque Word ou WPS Writer est installé, OniScholar ajoute automatiquement son onglet au démarrage. Aucune configuration nécessaire.

- **Plus de 10 000 styles de citation**, ainsi que tout style CSL, modifiable à tout moment
- **Mise à jour en un clic** pour actualiser toutes les citations et la bibliographie
- **Alertes de rétractation** : les références signalées comme rétractées ou faisant l'objet d'un avis d'attention sont listées avant une mise à jour
- **Keep Text** : partagez avec des personnes qui n'utilisent pas OniScholar en convertissant les citations en texte brut

<br>

## Synchronisation et sauvegardes

- Références, collections, étiquettes, notes et annotations se synchronisent entre vos ordinateurs
- Sauvegardes quotidiennes, en conservant les 7 dernières copies quotidiennes et les 4 dernières copies hebdomadaires
- Les mises à jour s'installent automatiquement en arrière-plan

<br>

## Télécharger

| Système | Configuration requise | Télécharger |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 ou version ultérieure, Apple silicon et Intel | [onischolar.com](https://onischolar.com/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10 ou 11, 64 bits | [onischolar.com](https://onischolar.com/desktop) |

Téléchargez la dernière version sur [onischolar.com](https://onischolar.com/desktop) ; l’application se met à jour automatiquement en arrière-plan.

<br>

## Communauté

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose) : signalements de bugs et demandes de fonctionnalités
- [**Discussions**](https://github.com/onischolar/onischolar/discussions) : questions, astuces et partages de réalisations
- [**templates**](https://github.com/onischolar/templates) : modèles de mise en page pour mémoires, revues et travaux universitaires
- [**skills**](https://github.com/onischolar/skills) : Skills et flux de travail pour agents IA

Les modèles et Skills communautaires sont répertoriés dans [`community-templates.json`](community-templates.json) et [`community-skills.json`](community-skills.json) ; consultez le [guide de contribution](CONTRIBUTING.md) pour ajouter les vôtres. Pour les comptes, forfaits et factures, écrivez à [support@onischolar.com](mailto:support@onischolar.com).

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar et le logo OniScholar sont des marques de BunnyLabs LLC</sub>
</div>
