---
name: docx-to-markdown
description: Use when processing docx transcript files into structured Obsidian markdown notes. 
Triggers: 处理docx, 转录转markdown, 课程笔记处理, docx转md, 批量生成笔记.
---

# Docx 转录 → 结构化 Markdown

将 docx 语音转录文件批量转换为带 frontmatter、分段结构的 Obsidian 笔记。支持 Codex 生成 AI 纪要和重点提炼。

## 触发词

| 用户说 | 执行 |
|--------|------|
| `处理docx` / `docx转md` | 运行 pipeline |
| `课程笔记处理` / `批量生成笔记` | 运行 pipeline |
| `转录转markdown` | 运行 pipeline |

## 核心流程

### Phase 1: 数据提取

读取源目录的 docx 文件，提取段落文本。

```python
from docx import Document
def read_docx(path):
    doc = Document(path)
    return [{'style': p.style.name, 'text': p.text} for p in doc.paragraphs]
```

输出中间 JSON（含 cleaned_text / ai_content 等字段）。

### Phase 2: AI 内容生成（Codex）

对缺少 AI 纪要的章节，调用 Codex 生成：
- 结构化纪要（2-4 个 ### 小标题）
- wiki_summary（150 字简介）
- 本章重点（5-10 条）

已有 AI 纪要 docx 的章节直接提取，不调 Codex。

### Phase 3: 组装 Markdown

```yaml
---
主题: {topic}
章节: {ch_num}        # 或 直播日期: YYYY-MM-DD
主播: 李笑来
整理状态: 已整理
类型:
标签:
wiki_summary: "{summary}"
---

## 1. 本章正文
{原始转录}

## 2. 本章重点
{5-10 条 Codex 提炼}

## 3. AI纪要
{### 小标题 + 段落}

## 4. 延伸阅读

## 5. 课后任务
```

## 关键约束

- **不删除**源 docx 文件
- **先做 1 个样本**给用户确认格式，再批量处理
- Codex 调用通过 stdin 管道（ps1 脚本），**不用命令行参数**（Windows 长度限制）
- 响应从 stderr 提取（`codex` 行和 `tokens used` 行之间）
- 中间 JSON 保留到 scripts 目录供调试
- 文件名格式：`{编号}——{主题}.md`

## 复用已有脚本

| 场景 | 脚本 | 说明 |
|------|------|------|
| 完整 4 步流水线 | `step1~4_*.py` | 适用于大批量、需 Codex 生成全部内容 |
| 一体化处理 | `investment_course_process.py` | 适用于有部分 AI 纪要 docx 的场景 |
| 单文件处理 | `process_new_files.py` | 适用于新增 1-2 个文件 |

脚本路径：`99_SYSTEM/scripts/`，详见 `scripts/README.md`。

## Codex 调用模板

```python
# 复制 scripts/README.md 中的 call_codex() 函数
# 核心：ps1 脚本 + Get-Content 管道 + stdin 传递 prompt
# 响应解析：stderr 中 "codex" 和 "tokens used" 之间的内容
```
