English | [简体中文](CONTRIBUTING.zh-CN.md) | [繁體中文](CONTRIBUTING.zh-Hant.md)

# Contributing to the community directory

1. Put your work in the matching repository, [templates](https://github.com/onischolar/templates) or [skills](https://github.com/onischolar/skills), or in a public repository of your own.
2. Fork this repository, add an entry to the end of the array in the matching JSON file, and open a pull request.
3. We check that it works in OniScholar and merge it. It then appears in the community directory.

## Fields

Every entry has:

| Field | Meaning |
|---|---|
| `id` | Unique id in lowercase letters, digits and hyphens, e.g. `thesis-pku` |
| `name` | Display name, `{ "zh": "...", "en": "..." }` |
| `author` | Author name or GitHub username |
| `repo` | Repository holding the work, e.g. `onischolar/templates` |
| `path` | Folder or file in that repository, e.g. `thesis-pku` |
| `description` | One sentence, `{ "zh": "...", "en": "..." }` |

Entries in `community-templates.json` also need a `category`: `thesis`, `journal`, `coursework` or `general`.

```json
{
  "id": "thesis-example-university",
  "name": { "zh": "示例大学学位论文", "en": "Example University thesis" },
  "author": "your-github-name",
  "repo": "onischolar/templates",
  "path": "thesis-example-university",
  "category": "thesis",
  "description": { "zh": "按《示例大学研究生学位论文撰写规范》（2025 版）排版。", "en": "Follows the Example University thesis guide (2025)." }
}
```

## Requirements

- Use a license that lets others use the work freely; MIT is recommended.
- For university or journal templates, name the style guide and the year of its edition.
- Leave out university logos and other material you may not redistribute.
