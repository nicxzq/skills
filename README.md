---
type: index
protected: true
---

# 知识库 Skills 索引

> 此目录为 `.claude/skills/` 的人类可读镜像。  
> **操作路径**（Claude 实际读取）：`.claude/skills/`  
> **归档路径**（Obsidian 浏览）：`99_SYSTEM/skills/`  
> 两者保持同步，以 `.claude/skills/` 为准。

---

## Skill 规范

| 规则 | 说明 |
|------|------|
| 目录结构 | `skill-name/SKILL.md` + 可选 `references/*.md` |
| SKILL.md 长度 | < 100 行，细节抽到 `references/` |
| `description` 字段 | 以 `Use when...` 开头，描述**触发条件**，不描述流程，< 1024 字符 |
| `name` 字段 | 仅字母、数字、连字符，< 64 字符 |
| references/ 用途 | 100+ 行的重型参考、可复用脚本/模板 |
| 新建 skill 时 | 同步更新此索引表 + `.claude/skills/` |

模板：`_TEMPLATE/SKILL.md`

---

## Vault Skills 列表

| Skill | 触发词 | 说明 |
|-------|--------|------|
| [wiki-automate](wiki-automate/SKILL.md) | wiki化、wiki scan、wiki build、部署wiki | 自动 wiki 化 + 构建部署 carlxu.wiki |
| [os-sync](../../../.claude/skills/os-sync/SKILL.md) | os-sync、同步操作系统 | 个人操作系统依赖链完整同步 |
| [session-journal](../../../.claude/skills/session-journal/SKILL.md) | 记录进展、保存进度 | 会话进度记录 |
| [obsidian-markdown](../../../.claude/skills/obsidian-markdown/SKILL.md) | — | Obsidian 特有 Markdown 语法参考 |
| [obsidian-bases](../../../.claude/skills/obsidian-bases/SKILL.md) | — | Obsidian BASE 数据库语法参考 |
| [article-outline](../../../.claude/skills/article-outline/SKILL.md) | 规划文章结构、出提纲 | 文章提纲生成 |
| [draft-deep-article](../../../.claude/skills/draft-deep-article/SKILL.md) | 开始写、写正文 | 深度文章正文写作 |
| [kb-deep-research](../../../.claude/skills/kb-deep-research/SKILL.md) | 深度文章：[主题] | 知识综合深度研究 |
| [khazix-writer](../../../.claude/skills/khazix-writer/SKILL.md) | 写文章、写稿子 | 卡兹克风格公众号长文 |
| [json-canvas](../../../.claude/skills/json-canvas/SKILL.md) | — | JSON Canvas 画布文件 |
| [docx-to-markdown](docx-to-markdown/SKILL.md) | 处理docx、docx转md、课程笔记处理 | docx 转录 → 结构化 Obsidian markdown |
