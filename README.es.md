<div align="center">

<a href="https://onischolar.com/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**Gestión de referencias para la era de la IA**

Recopila, lee, cita, redacta y compón tipográficamente en una sola app.<br>
Agentes de IA como Codex y Claude Code gestionan tu biblioteca directamente.

<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=version&style=flat-square&color=2F4BF5" alt="Última versión"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13+"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 y 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/community-Discussions-39E3B4?style=flat-square" alt="Debates de la comunidad"></a>

[**Descargar**](https://onischolar.com/desktop) · [Guía de migración](https://onischolar.com/desktop/migrate) · [Ayuda](https://onischolar.com/desktop/help) · [Debates](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md)

<br>

<img src="assets/library.png" alt="La biblioteca de OniScholar" width="100%">

</div>

<br>

## Destacados

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**Pensada para agentes de IA**<br>
Tu biblioteca es una carpeta que los agentes pueden buscar, leer, editar y componer tipográficamente.

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**Pasa desde Zotero**<br>
Se trasladan elementos, notas, subrayados y PDF. También EndNote, Mendeley y NoteExpress.

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**Arrastra un PDF**<br>
El título, los autores y la revista se completan solos, y se adjuntan los PDF de acceso abierto.

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**Escribe donde lees**<br>
Compón tipográficamente mientras escribes, escribe <code>[@</code> para citar, sin instalar LaTeX.

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**Rankings de revistas de un vistazo**<br>
CAS, JCR, factor de impacto, CCF y CSSCI en su propia columna, sin conexión.

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Cita en Word y WPS**<br>
Más de 10 000 estilos, incluidos GB/T 7714—2025 y 287 estilos chinos.

</td>
</tr>
</table>

<br>

## Pensada para agentes de IA

OniScholar está diseñado para una biblioteca que comparten personas y agentes. Codex, Claude Code, WorkBuddy, Doubao, DeepSeek Harness y otros agentes pueden buscar referencias, leer textos completos, escribir notas, organizar colecciones, insertar citas en un manuscrito y componerlo en PDF.

<img src="assets/architecture.png" alt="Cómo funciona OniScholar con agentes de IA" width="100%">

- **La biblioteca es una carpeta**: un archivo Markdown por referencia, con los metadatos al inicio y las notas y los subrayados debajo. Un `AGENTS.md` en la raíz explica los formatos a los agentes. Cuando un agente escribe en una nota una cita con su número de página, el pasaje se resalta en el PDF.
- **La línea de comandos `oni`**: importa, lee el texto completo página por página, busca, genera bibliografías y revisa y compone manuscritos, con salida JSON estructurada. Solo se conecta a la app que se ejecuta en el mismo equipo.
- **El onischolar Skill**: describe el flujo de trabajo y las reglas de evidencia. Cada afirmación indica su fuente, hasta la página del PDF cuando hay texto completo, y cada bibliografía proviene de la biblioteca.
- **Todo cambio se puede deshacer**: cada edición de una referencia o manuscrito queda versionada, y los elementos eliminados van a la papelera.

Envía esta línea a tu agente y él mismo instalará el onischolar Skill:

```text
Instala el onischolar Skill siguiendo https://onischolar.com/skills/onischolar/install.md
```

Después pídele cosas como:

> Busca en mi biblioteca los artículos sobre Transformers, léelos completos y escribe el método central de cada uno en sus notas.

<br>

## Pasa desde Zotero, EndNote, Mendeley o NoteExpress

OniScholar incluye todo lo que ofrece la versión gratuita de Zotero, y cambiar de programa lleva solo unos minutos.

<img src="assets/migrate.png" alt="Migración desde cuatro gestores de referencias a OniScholar" width="100%">

- **Importa toda tu biblioteca de Zotero en un paso**: elige **Add → Migrate from Zotero** y se trasladan tus elementos, colecciones, etiquetas, notas, subrayados y anotaciones de PDF, además de los PDF adjuntos. Zotero puede seguir abierto y sus datos no cambian. Si lo repites más adelante, solo se añaden los elementos nuevos.
- **Documentos de Word que empezaste con Zotero**: elige **Import Zotero** en la pestaña de OniScholar, y OniScholar se encarga de las citas y la bibliografía.
- **EndNote, Mendeley y NoteExpress**: exporta en RIS o BibTeX e impórtalo; los duplicados se omiten. Después importa la carpeta que contiene tus PDF.

Las instrucciones paso a paso de cada app están en la [guía de migración](https://onischolar.com/desktop/migrate).

<br>

## Arrastra un PDF, obtén una referencia

- **La ficha se completa sola**: OniScholar lee el DOI, el ID de arXiv, el ISBN o el PMID dentro del PDF y completa el título, los autores y la revista. Los PDF sin identificador se reconocen en la nube cuando has iniciado sesión. Tu archivo original no se modifica.
- **Importa una carpeta entera de una vez**, añade por DOI, ID de arXiv, ISBN, PMID o código bibcode de ADS, o importa BibTeX, RIS y Zotero RDF.
- **PDF de acceso abierto adjuntos**, y un clic basta para buscar el texto completo de las referencias que no lo tienen.
- **Guarda desde Chrome y Safari** con un clic mientras lees.
- **Colecciones, etiquetas y fusión de duplicados**, con todos los campos editables.

<br>

## Tu biblioteca y tu escritura en una sola app

Sin cambiar entre un gestor de referencias, Word y Overleaf. Escribe en Markdown y ve el PDF compuesto junto a tu texto mientras escribes. La vista previa es el archivo que exportas.

<img src="assets/writer.png" alt="La vista de escritura con la vista previa del PDF compuesto" width="100%">

- **Escribe `[@` para citar**: **Related to this paragraph** sugiere los subrayados que hiciste en tus PDF, listos para insertar con sus números de página
- **Ecuaciones, tablas, notas al pie y figuras**, además de teoremas, algoritmos y subfiguras: ecuaciones en notación LaTeX, numeración automática e índice general generado automáticamente
- **Una vista previa que siempre está al día**: se actualiza en cuanto dejas de escribir; haz clic en una cita o figura para ir a ella, y haz doble clic en un párrafo para volver a su línea en el editor
- **Cambia de plantilla con un clic**: tesis en chino, IEEE Transactions, un artículo de NeurIPS con revisión a doble ciego, artículo general, APA 7 y MLA 9 vienen integradas; los archivos fuente y una guía para crear las tuyas están en [onischolar/templates](https://github.com/onischolar/templates)
- **Revisión de citas y diagnósticos de composición**: las referencias que faltan y las citas desconocidas se listan una por una, cada una a un clic de su línea
- **Un manuscrito es un archivo `.md` sencillo** que puedes abrir en cualquier editor o guardar en Git

<br>

## Literatura china, lista desde el primer momento

- **Guardar desde CNKI**: la extensión del navegador funciona con CNKI y guarda un artículo o una selección de resultados de búsqueda con títulos, autores, resúmenes y palabras clave en chino completos
- **GB/T 7714—2025**: tres estilos para cada una de las ediciones de 2025 y 2015 vienen integrados y funcionan sin conexión; los manuscritos nuevos usan por defecto el estilo numérico de 2025
- **287 estilos para revistas y tesis en chino**, además de una plantilla de tesis en chino

<br>

## Rankings de revistas y factores de impacto

Consulta el ranking de cada revista directamente en tu lista de referencias, sin buscarlo artículo por artículo.

<img src="assets/rankings.png" alt="Rankings de revistas en la lista de referencias" width="100%">

Se admiten los rankings CAS (cuartiles y Top journals), los cuartiles JCR, el factor de impacto, CCF, PKU Core, CSSCI y CSCD. Los rankings tienen su propia columna y filtro, y los datos se guardan en tu equipo, así que funcionan sin conexión.

<br>

## Leer y traducir

<img src="assets/reader.png" alt="El lector con subrayados y notas" width="100%">

- **Los subrayados y las notas quedan vinculados a su página** y se recopilan en las notas de cada referencia
- **Pregunta a cualquier PDF**; las respuestas citan sus páginas
- **Traduce** una selección, una frase o un párrafo
- **Usa tu propia API**: servicios y planes de programación compatibles con los formatos de OpenAI y Claude

<br>

## Cita en Word y WPS

Cuando Word o WPS Writer están instalados, OniScholar añade su pestaña automáticamente al iniciarse. No hay nada que configurar.

- **Más de 10 000 estilos de cita**, además de cualquier estilo CSL, que puedes cambiar en cualquier momento
- **Actualización con un clic** para refrescar todas las citas y la bibliografía
- **Alertas de retractación**: las referencias marcadas como retractadas o con expresión de preocupación se listan antes de una actualización
- **Keep Text**: comparte con personas que no usan OniScholar convirtiendo las citas en texto sin formato

<br>

## Sincronización y copias de seguridad

- Las referencias, colecciones, etiquetas, notas y anotaciones se sincronizan entre tus equipos
- Copias de seguridad diarias, conservando las últimas 7 diarias y 4 semanales
- Las actualizaciones se instalan solas en segundo plano

<br>

## Descarga

| Sistema | Requisitos | Descarga |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 o posterior, Apple silicon e Intel | [onischolar.com](https://onischolar.com/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10 u 11, 64 bits | [onischolar.com](https://onischolar.com/desktop) |

Descarga la última versión en [onischolar.com](https://onischolar.com/desktop); la app se actualiza sola en segundo plano.

<br>

## Comunidad

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose): informes de errores y solicitudes de funciones
- [**Discussions**](https://github.com/onischolar/onischolar/discussions): preguntas, consejos y muestras de lo que cada cual ha creado
- [**templates**](https://github.com/onischolar/templates): plantillas de composición para tesis, revistas y trabajos académicos
- [**skills**](https://github.com/onischolar/skills): skills y flujos de trabajo para agentes de IA

Las plantillas y los skills de la comunidad se listan en [`community-templates.json`](community-templates.json) y [`community-skills.json`](community-skills.json); consulta la [guía de contribución](CONTRIBUTING.md) para añadir los tuyos. Para cuentas, planes y facturas, escribe a [support@onischolar.com](mailto:support@onischolar.com).

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar y el logotipo de OniScholar son marcas comerciales de BunnyLabs LLC</sub>
</div>
