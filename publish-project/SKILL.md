---
name: publish-project
description: Use when a research or consulting project is ready to be published externally on carlxu.wiki/projects.html.
Triggers: '"发布项目"  "项目对外" / "注册到展示页" / "注册项目" / "发布咨询报告" / "publish project" / "project showcase".'
user-invocable: true
allowed-tools: Read Glob Bash Agent
---

# 项目对外展示 Skill

把本地完成的研究/咨询项目注册到 `carlxu.wiki/projects.html`，同时将报告 HTML 发布到可分享 URL。

**核心原则：确认再执行。** 信息对齐并通过隐私门禁后，才调用 Codex 写文件。

---

## 触发词

| 用户说 | 执行 |
|--------|------|
| `发布项目：[路径]` | 从路径读取项目，完整执行 |
| `项目对外：[路径]` | 同上 |
| `注册到展示页` | 从 `<current_note>` 推断路径 |
| `发布咨询报告` | 同上 |
| `publish project` | 英文触发，同上 |

---

## Phase 1：识别项目（Claude 读取，不写入）

从用户消息或 `<current_note>` 获取项目文件夹路径。

**必须读取的文件：**
1. `[项目路径]/需求.md` 或 `README.md` — 了解背景和客户
2. `[项目路径]/*.html` — 列出所有 HTML 文件（候选报告）
3. `[项目路径]/*.md` — 检查 frontmatter（提取 `created`、`tags`）

**自动提取候选值：**

| 字段 | 提取方式 |
|------|---------|
| `name` | 文件夹名去掉客户姓名前缀，或需求.md 标题 |
| `year` | 文件最早 `created` 的年份，或当前年份 |
| `one_liner` | 需求.md 第一段问题描述浓缩（15–30 字） |
| `report_file` | 目录中 `-ai.html` 结尾文件优先 |
| `stack` | 需求.md 中提到的技术关键词 |

---

## Phase 2：信息对齐（必须展示，等用户确认）

展示以下对齐卡，预填自动提取结果，缺失字段留 `___`：

```
━━━ 项目注册信息对齐 ━━━━━━━━━━━━━━━━━━━━━

项目名（中文）     ：[自动提取]
项目名（英文副标题）：___
状态               ：咨询中   ← 默认（可改为：探索中 / 进行中）
年份               ：[自动提取]
━━━
一句话介绍（砖红斜体，15-30字）：
  [自动提取，用户确认/修改]

详细描述（2-3句话）：
  [自动提取，用户确认/修改]
━━━
领域标签（逗号分隔）：[自动提取]
报告文件           ：[自动提取 or 用户选择]
报告 URL slug      ：[根据项目名和年份自动生成，如 health-exam-2026]
成果描述           ：[如 "1 份深度分析报告" / "2 页方案建议书"]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

**⚠️ 隐私门禁（必须问，用户明确确认后才继续）：**

> 报告中是否含有对方可识别的真实姓名、单位、联系方式等私人信息？  
> 确认该项目内容可对外公开？

只接受「可以公开」/「没问题」/「确认」等明确肯定语句才继续。  
用户说「不确定」或「需要检查」→ **停止，告知需先处理后再注册**。

---

## Phase 3：执行注册（调用 Codex）

用户确认后，组装以下 JSON 新条目：

```json
{
  "status": "[状态]",
  "year": "[年份]",
  "name": "[项目名中文]",
  "en": "[英文副标题]",
  "one_liner": "[一句话介绍]",
  "desc": "[详细描述]",
  "stack": ["[标签1]", "[标签2]"],
  "report_src": "[项目文件夹相对路径/报告文件名.html]",
  "report_slug": "[url-slug]",
  "report_url": "/reports/[url-slug].html",
  "metric": "[成果描述]",
  "primary": true
}
```

**Codex 任务（macOS，调用格式）：**

```bash
codex exec --model gpt-5.4 \
  -c 'approval_policy="never"' \
  -c 'sandbox_permissions=["disk-full-read-access"]' \
  '任务：在 /Users/carlxu/carlxus/99_SYSTEM/scripts/wiki/data/projects.json 的 consulting 数组最前面（index 0）插入以下 JSON 对象：[新条目 JSON]。然后运行 npm run build（在 /Users/carlxu/carlxus 目录）。验证 public/projects.html 包含新项目名，public/reports/[slug].html 存在。报告：修改成功/失败及构建结果。'
```

**Codex 失败时降级：**  
Claude 直接用 `Read` 读 `projects.json` → `Write` 写入更新后的 JSON → Bash 运行 `npm run build`。

---

## Phase 4：汇报

```
✅ 项目已注册到展示页

新增项目    ：[项目名]
项目展示页  ：carlxu.wiki/projects.html  
报告分享链接：carlxu.wiki/reports/[slug].html

下一步选项：
  A. 执行 `wiki deploy` 推送到线上（约 2-3 分钟生效）
  B. 本地预览：npm run preview → http://localhost:4321/projects.html
  C. 直接复制报告链接发给对方（需先部署）
```

---

## 数据文件位置

| 文件 | 用途 |
|------|------|
| `99_SYSTEM/scripts/wiki/data/projects.json` | 项目数据源（本 Skill 写入） |
| `99_SYSTEM/scripts/wiki/build/projects-page.js` | HTML 生成器（不需要改） |
| `public/projects.html` | 输出（`npm run build` 自动重生成） |
| `public/reports/` | 报告 HTML 输出（`npm run build` 自动复制） |

**JSON schema 参考：** `references/schema.md`

---

## 约束

- 隐私门禁必须通过才可执行，无例外
- `report_slug` 全局唯一，注册前检查 `projects.json` 中是否已有同名 slug
- `primary: true` 只用于咨询类项目（consulting 数组中的项目）
- 个人项目（非咨询）放 `personal` 数组，不设 `primary`
- 运行 `npm run build` 前先 `node --check 99_SYSTEM/scripts/wiki/build/main.js` 验证语法
- 不要直接编辑 `public/projects.html`（由构建生成，手改会被覆盖）
