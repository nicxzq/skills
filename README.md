# Claude Code Skills

> 可复用的 Claude Code Skill 合集，覆盖 Obsidian 知识管理、公众号发布、英语学习卡片生成等场景。

A collection of reusable Claude Code skill definitions for Obsidian-based knowledge management, WeChat content publishing, and vocabulary flashcard generation.

---

## What are Claude Code Skills?

Skill files give Claude Code a specific role, configuration, workflow, and safety constraints for a task. Drop a skill folder into `~/.claude/skills/` and Claude detects it automatically.

```
skill-name/
├── SKILL.md        # Role · config · workflow · hard stops  (< 100 lines)
└── references/     # Optional: long references, reusable templates
```

---

## Skills

### 🪄 Skills with Setup Wizards

These skills include a **creation wizard** — paste the wizard into Claude to generate a SKILL.md personalized to your account, brand, and file structure.

| Skill | Wizard | What it does |
|-------|--------|-------------|
| [wechat-upload](wechat-upload/) | [📋 创建向导](wechat-upload/%E5%88%9B%E5%BB%BASkill%20-%20%E5%BE%AE%E4%BF%A1%E5%85%AC%E4%BC%97%E5%8F%B7%E6%8E%92%E7%89%88%E4%B8%8A%E4%BC%A0%E5%8A%A9%E6%89%8B%E5%88%9B%E5%BB%BA%E6%B5%81%E7%A8%8B.md) | Formats Markdown into WeChat-compatible HTML with a 10-block brand template, uploads images to WeChat CDN, previews locally, then creates/updates a draft via API |
| [a4-vocab-flashcards](a4-vocab-flashcards/) | [📋 创建向导](a4-vocab-flashcards/Skills%20-%20A4%E8%8B%B1%E8%AF%AD%E9%97%AA%E5%8D%A1%E6%89%B9%E9%87%8F%E7%94%9F%E6%88%90.md) | Reads a word-per-line `.md` file, generates a structured content draft for human review, then calls imagegen to produce A4 PNG flashcards in batch |

**How wizards work:**
1. Open the wizard file → copy all its contents
2. Paste into a new Claude Code (or Claude Desktop) session
3. Answer Claude's guided configuration questions
4. Claude creates a personalized `SKILL.md` with your credentials, brand, and preferences filled in

### 📦 Other Skills

| Skill | Triggers | What it does |
|-------|----------|-------------|
| [article-movie-stills](article-movie-stills/) | 配截图 · 插入剧照 · movie stills | Finds real film screenshots from academic/wiki sources, downloads, visually reviews each frame, and inserts into Obsidian articles with Chinese captions |
| [docx-to-markdown](docx-to-markdown/) | 处理docx · docx转md · 课程笔记处理 | Converts DOCX voice transcripts to structured Obsidian notes with frontmatter, section headers, and AI-generated summaries |
| [wiki-automate](wiki-automate/) | wiki build · 部署wiki · 全量wiki化 | Scans vault for publishable content, applies Karpathy-style knowledge integration, builds and deploys a static wiki site |
| [os-sync](os-sync/) | os-sync · 同步操作系统 | Walks the dependency chain of a personal OS file structure (concepts → processes → relationships → upgrade log) and syncs all related files |
| [publish-project](publish-project/) | 发布项目 · publish project | Registers a finished project to an external showcase page with privacy screening before any public exposure |

### 🗂 Template

| Path | Description |
|------|-------------|
| [_TEMPLATE](_TEMPLATE/) | Starter template — copy this folder to create a new skill |

---

## Spec

| Rule | Detail |
|------|--------|
| Structure | `skill-name/SKILL.md` + optional `references/` |
| SKILL.md length | < 100 lines; move long content to `references/` |
| `description` field | Starts with `Use when...`, describes trigger conditions only, < 1024 chars |
| `name` field | Letters, numbers, hyphens only, < 64 chars |
| `references/` | For 100+ line references, reusable scripts, or templates |

---

## Notes

**`wechat-upload/SKILL.md`** is the author's live configured instance — it includes personal account name, article sequence counters, and CDN image URLs as a reference example. It will not work as-is for other users. Use the [creation wizard](wechat-upload/%E5%88%9B%E5%BB%BASkill%20-%20%E5%BE%AE%E4%BF%A1%E5%85%AC%E4%BC%97%E5%8F%B7%E6%8E%92%E7%89%88%E4%B8%8A%E4%BC%A0%E5%8A%A9%E6%89%8B%E5%88%9B%E5%BB%BA%E6%B5%81%E7%A8%8B.md) to generate your own version.

**`wiki-automate`** and **`publish-project`** are tightly coupled to a specific vault structure and custom build system — treat as reference implementations, not drop-in skills.

**`os-sync`** is designed for a specific personal OS architecture — use as design inspiration for your own implementation.

**`article-movie-stills`** has a hardcoded vault path (`/Users/carlxu/carlxus/…`) in the download script — replace with your own vault root before use.
