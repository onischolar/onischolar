<div align="center">

<a href="https://onischolar.com/desktop"><img src="assets/icon.png" width="112" alt="OniScholar"></a>

# OniScholar

**Gestão de referências, reinventada para agentes de IA**

Colete, leia, cite, escreva e diagrame em um só aplicativo.<br>
Agentes de IA como Codex e Claude Code gerenciam sua biblioteca diretamente.

<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdl.onischolar.com%2Fdesktop%2Flatest-mac.yml&query=%24.version&prefix=v&label=version&style=flat-square&color=2F4BF5" alt="Versão mais recente"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/macOS-13%2B-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS 13 ou superior"></a>
<a href="https://onischolar.com/desktop"><img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 e 11"></a>
<a href="https://github.com/onischolar/onischolar/discussions"><img src="https://img.shields.io/badge/community-Discussions-39E3B4?style=flat-square" alt="Discussões da comunidade"></a>

[**Baixar**](https://onischolar.com/desktop) · [Guia de migração](https://onischolar.com/desktop/migrate) · [Ajuda](https://onischolar.com/desktop/help) · [Discussões](https://github.com/onischolar/onischolar/discussions)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [Italiano](README.it.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [Tiếng Việt](README.vi.md) · [Bahasa Indonesia](README.id.md)

<br>

<img src="assets/library.png" alt="A biblioteca do OniScholar" width="100%">

</div>

<br>

## Destaques

<table>
<tr>
<td width="33%" valign="top">

<img src="assets/icons/agents.svg" width="40" alt=""><br>
**Feito para agentes de IA**<br>
Sua biblioteca é uma pasta que os agentes podem pesquisar, ler, editar e diagramar.

</td>
<td width="33%" valign="top">

<img src="assets/icons/migrate.svg" width="40" alt=""><br>
**Migre do Zotero**<br>
Itens, notas, destaques e PDFs vêm junto. EndNote, Mendeley e NoteExpress também.

</td>
<td width="33%" valign="top">

<img src="assets/icons/pdf.svg" width="40" alt=""><br>
**Arraste um PDF**<br>
Título, autores e periódico se preenchem sozinhos, com os PDFs de acesso aberto anexados.

</td>
</tr>
<tr>
<td valign="top">

<img src="assets/icons/write.svg" width="40" alt=""><br>
**Escreva onde você lê**<br>
Diagrame enquanto escreve e cite com <code>[@</code>, sem instalar LaTeX.

</td>
<td valign="top">

<img src="assets/icons/rankings.svg" width="40" alt=""><br>
**Rankings de periódicos em um relance**<br>
CAS, JCR, fator de impacto, CCF e CSSCI em coluna própria, offline.

</td>
<td valign="top">

<img src="assets/icons/cite.svg" width="40" alt=""><br>
**Cite no Word e no WPS**<br>
Mais de 10.000 estilos, incluindo GB/T 7714—2025 e 287 estilos chineses.

</td>
</tr>
</table>

<br>

## Feito para agentes de IA

O OniScholar foi projetado para uma biblioteca compartilhada por pessoas e agentes. Codex, Claude Code, WorkBuddy, Doubao, DeepSeek Harness e outros agentes podem pesquisar referências, ler textos completos, escrever notas, organizar coleções, inserir citações em um manuscrito e diagramá-lo em PDF.

<img src="assets/architecture.png" alt="Como o OniScholar funciona com agentes de IA" width="100%">

- **A biblioteca é uma pasta**: um arquivo Markdown por referência, com os metadados no topo e as notas e destaques abaixo. Um `AGENTS.md` na raiz explica os formatos aos agentes. Quando um agente anota um trecho com o número da página, a passagem é destacada no PDF.
- **A linha de comando `oni`**: importa, lê o texto completo página por página, pesquisa, gera bibliografias, verifica e diagrama manuscritos, com saída JSON estruturada. Conecta-se apenas ao aplicativo em execução no mesmo computador.
- **A Skill onischolar**: detalha o fluxo de trabalho e as regras de evidência. Toda afirmação indica sua fonte, até a página do PDF quando o texto completo está disponível, e toda bibliografia vem da biblioteca.
- **Toda alteração pode ser desfeita**: cada edição de uma referência ou manuscrito é versionada, e os itens excluídos vão para a lixeira.

Envie esta linha ao seu agente e ele mesmo instala a Skill:

```text
Install the onischolar Skill from https://onischolar.com/skills/onischolar/install.md
```

Depois, peça coisas como:

> Encontre na minha biblioteca os artigos sobre Transformers, leia-os por completo e escreva o método central de cada um nas notas.

<br>

## Migre do Zotero, EndNote, Mendeley ou NoteExpress

O OniScholar cobre tudo o que a versão gratuita do Zotero faz, e a troca leva minutos.

<img src="assets/migrate.png" alt="Migração de quatro gerenciadores de referências para o OniScholar" width="100%">

- **Traga toda a sua biblioteca do Zotero de uma vez**: escolha **Add → Migrate from Zotero** e seus itens, coleções, etiquetas, notas, destaques e anotações de PDF, além dos anexos PDF, vêm junto. O Zotero pode continuar aberto e seus dados permanecem como estão. Se repetir a migração depois, só os itens novos são adicionados.
- **Documentos Word que você começou com o Zotero**: escolha **Import Zotero** na aba do OniScholar, e o OniScholar assume as citações e a bibliografia.
- **EndNote, Mendeley e NoteExpress**: exporte em RIS ou BibTeX e importe o arquivo; as duplicatas são ignoradas. Depois, importe a pasta com seus PDFs.

As instruções passo a passo de cada aplicativo estão no [guia de migração](https://onischolar.com/desktop/migrate).

<br>

## Arraste um PDF e receba a referência

- **O registro se preenche sozinho**: o OniScholar lê o DOI, o ID do arXiv, o ISBN ou o PMID dentro do PDF e completa título, autores e periódico. PDFs sem identificador são reconhecidos na nuvem quando você está conectado. Seu arquivo original permanece como está.
- **Importe uma pasta inteira de uma vez**, adicione por DOI, ID do arXiv, ISBN, PMID ou bibcode do ADS, ou importe BibTeX, RIS e Zotero RDF.
- **PDFs de acesso aberto anexados**, e um clique encontra o texto completo das referências que não o têm.
- **Salve do Chrome e do Safari** com um clique enquanto lê.
- **Coleções, etiquetas e mesclagem de duplicatas**, com todos os campos editáveis.

<br>

## Sua biblioteca e sua escrita em um só aplicativo

Chega de alternar entre gerenciador de referências, Word e Overleaf. Escreva em Markdown e veja o PDF diagramado ao lado enquanto digita. A prévia é o arquivo que você exporta.

<img src="assets/writer.png" alt="A tela de escrita com a prévia do PDF diagramado" width="100%">

- **Digite `[@` para citar**: **Related to this paragraph** sugere os destaques feitos nos seus PDFs, prontos para inserir com os números de página
- **Equações, tabelas, notas de rodapé e figuras**, além de teoremas, algoritmos e subfiguras: equações em notação LaTeX, numeração automática e sumário automático
- **Uma prévia sempre atualizada**: ela se renova assim que você para de digitar; clique em uma citação ou figura para ir até ela, e dê um duplo clique em um parágrafo para voltar à linha correspondente no editor
- **Troque de modelo com um clique**: tese chinesa, IEEE Transactions, artigo do NeurIPS com revisão cega, artigo geral, APA 7 e MLA 9 já vêm integrados; arquivos-fonte e um guia para criar os seus estão em [onischolar/templates](https://github.com/onischolar/templates)
- **Verificação de citações e diagnósticos de diagramação**: referências ausentes e citações desconhecidas são listadas uma a uma, a um clique da linha correspondente
- **Um manuscrito é um arquivo `.md` simples** que você pode abrir em qualquer editor ou manter no Git

<br>

## Literatura chinesa, pronta para usar

- **Salve do CNKI**: a extensão do navegador funciona com o CNKI, salvando um único artigo ou uma seleção de resultados de busca com títulos, autores, resumos e palavras-chave completos em chinês
- **GB/T 7714—2025**: três estilos para cada edição, de 2025 e de 2015, já integrados e que funcionam offline; novos manuscritos usam o estilo numérico de 2025 por padrão
- **287 estilos para periódicos e teses chineses**, além de um modelo de tese chinesa

<br>

## Rankings de periódicos e fatores de impacto

Veja o ranking de cada periódico na própria lista de referências, em vez de pesquisar artigo por artigo.

<img src="assets/rankings.png" alt="Rankings de periódicos na lista de referências" width="100%">

Há suporte para quartis CAS e Top journals, quartis JCR, fator de impacto, CCF, PKU Core, CSSCI e CSCD. Os rankings têm coluna e filtro próprios, e os dados ficam armazenados no seu computador, por isso funcionam offline.

<br>

## Leia e traduza

<img src="assets/reader.png" alt="O leitor com destaques e notas" width="100%">

- **Destaques e notas permanecem ligados à sua página** e são reunidos nas notas de cada referência
- **Pergunte a qualquer PDF**; as respostas citam as páginas
- **Traduza** uma seleção, uma frase ou um parágrafo
- **Use sua própria API**: serviços no formato OpenAI e Claude e planos de programação

<br>

## Cite no Word e no WPS

Quando o Word ou o WPS Writer está instalado, o OniScholar adiciona sua aba automaticamente ao iniciar. Nada a configurar.

- **Mais de 10.000 estilos de citação**, além de qualquer estilo CSL, alternáveis a qualquer momento
- **Atualize com um clique** para renovar todas as citações e a bibliografia
- **Alertas de retratação**: referências marcadas como retratadas ou com expressão de preocupação são listadas antes de uma atualização
- **Keep Text**: compartilhe com quem não usa o OniScholar convertendo as citações em texto simples

<br>

## Sincronização e backups

- Referências, coleções, etiquetas, notas e anotações são sincronizadas entre seus computadores
- Backups diários, mantendo as últimas 7 cópias diárias e 4 semanais
- As atualizações são instaladas automaticamente em segundo plano

<br>

## Download

| Sistema | Requisitos | Download |
|---|---|---|
| <img src="https://img.shields.io/badge/macOS-0E1220?style=flat-square&logo=apple&logoColor=white" alt="macOS" align="center"> | macOS 13 ou posterior, Apple silicon e Intel | [onischolar.com](https://onischolar.com/desktop) |
| <img src="https://img.shields.io/badge/Windows-0E1220?style=flat-square&logo=windows&logoColor=white" alt="Windows" align="center"> | Windows 10 ou 11, 64 bits | [onischolar.com](https://onischolar.com/desktop) |

Baixe a versão mais recente em [onischolar.com](https://onischolar.com/desktop); o aplicativo se atualiza sozinho em segundo plano.

<br>

## Comunidade

- [**Issues**](https://github.com/onischolar/onischolar/issues/new/choose): relatos de bugs e pedidos de recursos
- [**Discussions**](https://github.com/onischolar/onischolar/discussions): perguntas, dicas e espaço para mostrar o que você criou
- [**templates**](https://github.com/onischolar/templates): modelos de diagramação para teses, periódicos e trabalhos acadêmicos
- [**skills**](https://github.com/onischolar/skills): Skills e fluxos de trabalho para agentes de IA

Modelos e Skills da comunidade estão listados em [`community-templates.json`](community-templates.json) e [`community-skills.json`](community-skills.json); consulte o [guia de contribuição](CONTRIBUTING.md) para adicionar os seus. Para contas, planos e faturas, envie um e-mail para [support@onischolar.com](mailto:support@onischolar.com).

<br>

<div align="center">
<sub>© BunnyLabs LLC · OniScholar e o logotipo OniScholar são marcas comerciais da BunnyLabs LLC</sub>
</div>
