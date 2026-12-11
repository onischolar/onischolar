[English](CONTRIBUTING.md) | 简体中文 | [繁體中文](CONTRIBUTING.zh-Hant.md)

# 向社区目录提交作品

1. 把作品放进对应的仓库：[templates](https://github.com/onischolar/templates)、[skills](https://github.com/onischolar/skills)，或者你自己的公开仓库。
2. Fork 本仓库，在对应 JSON 文件的数组末尾加一项，提交 Pull Request。
3. 我们会检查内容能否在 OniScholar 中正常使用，通过后合并。合并后会出现在社区目录中。

## 字段

每一项都包含：

| 字段 | 说明 |
|---|---|
| `id` | 唯一标识，小写字母、数字和连字符，例如 `thesis-pku` |
| `name` | 显示名称，`{ "zh": "...", "en": "..." }` |
| `author` | 作者名或 GitHub 用户名 |
| `repo` | 内容所在仓库，例如 `onischolar/templates` |
| `path` | 仓库中的目录或文件，例如 `thesis-pku` |
| `description` | 一句话说明，`{ "zh": "...", "en": "..." }` |

`community-templates.json` 另需 `category`（`thesis`、`journal`、`coursework`、`general`）。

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

## 要求

- 内容需采用允许他人自由使用的许可证，推荐 MIT。
- 学校或期刊模板请注明依据的格式规范及其版本年份。
- 不要包含学校徽标等你无权分发的素材。
