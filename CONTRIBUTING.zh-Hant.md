[English](CONTRIBUTING.md) | [简体中文](CONTRIBUTING.zh-CN.md) | 繁體中文

# 向社群目錄提交作品

1. 將作品放入對應的儲存庫：[templates](https://github.com/onischolar/templates)、[skills](https://github.com/onischolar/skills)，或你自己的公開儲存庫。
2. Fork 本儲存庫，在對應 JSON 檔案的陣列末尾新增一項，提交 Pull Request。
3. 我們會檢查內容能否在 OniScholar 中正常使用，通過後合併。合併後會出現在社群目錄中。

## 欄位

每一項都包含：

| 欄位 | 說明 |
|---|---|
| `id` | 唯一識別碼，小寫字母、數字和連字號，例如 `thesis-pku` |
| `name` | 顯示名稱，`{ "zh": "...", "en": "..." }` |
| `author` | 作者名稱或 GitHub 使用者名稱 |
| `repo` | 內容所在的儲存庫，例如 `onischolar/templates` |
| `path` | 儲存庫中的目錄或檔案，例如 `thesis-pku` |
| `description` | 一句話說明，`{ "zh": "...", "en": "..." }` |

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

- 內容需採用允許他人自由使用的授權條款，建議使用 MIT。
- 學校或期刊範本請註明所依據的格式規範及其版本年份。
- 不要包含學校標誌等你無權散布的素材。
