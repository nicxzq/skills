# 创建 Skill：A4 英语单词闪卡批量生成器

必须使用Codex/Claude桌面版/Workbuddy等能执行操作的AI工具来运行，否则无法生成定制化的Skill

将以下markdown文件内容或文件路径发送给AI，AI会生成属于你的skill和触发词，然后通过触发词让AI执行你的任务即可。

````
你现在要帮我在当前 AI 工具中创建一个可复用的 skill 文件夹，而不是直接开始生成闪卡图片。

这个 skill 的目标是：当用户提供一个英文单词列表文件时，AI 能先确认学习对象、英语水平、模板图片、版式要求、语言模式、命名规则和输出目录，再生成可人工审核的内容清单。只有用户确认内容清单后，才允许调用 imagegen 批量生成 A4 PNG 单词学习闪卡。这个 skill 必须服务不同用户的定制需求，不能把某一种儿童风格、某个路径或某套命名规则写死。

请按下面流程创建真实的 skill 文件夹和文件。

---

## 一、创建前向我收集配置

在创建文件前，请向我提问以下问题，收集用于填入 skill 配置的信息。

**请一次性把所有问题列出来，不要一问一答。** 如果我没有回答某项，使用括号内的默认值，不要追问。

如果当前工具能自动识别 skill 目录，请直接使用；如果不能识别，只问一次安装路径。

### 问题清单

1. **这个 skill 叫什么名字？**（默认：`a4-vocab-flashcards`）
   你可以用默认名称，也可以自己取一个，比如 `kids-vocab-cards`、`classroom-flashcards`。

2. **这个 skill 要安装在哪里？**（默认：`99_SYSTEM/Skills/a4-vocab-flashcards/`）
   请选择一个选项：
   - **A. 当前项目的 `99_SYSTEM/Skills/` 目录**（推荐）
   - **B. 我的个人 Codex skills 目录**
   - **C. 我指定的其他路径**（需要告诉我完整路径）

3. **默认使用对象是谁？**（默认：入门英语孩子）
   例如：幼儿、小学生、青少年、成人、自学者、课堂学生、商务英语学习者。

4. **默认英语水平是什么？**（默认：入门）
   例如：入门、自然拼读初级、A1、A2、B1、考试词汇、商务英语。

5. **默认视觉风格是什么？**（默认：儿童手绘教材风）
   请选择或自定义：
   - 儿童手绘教材风
   - 极简课堂讲义风
   - 青少年词汇笔记风
   - 成人商务英语风
   - 使用我提供的模板图片风格
   - 其他自定义风格

6. **每次生成是否必须提供模板图片？**（默认：推荐提供，但不强制）
   - `required`：必须提供 1-3 张模板图
   - `recommended`：推荐提供；没有模板图时使用文字风格描述
   - `optional`：完全可选

7. **默认语言模式是什么？**（默认：英文为主 + 少量中文提示）
   - `english_only`：全英文
   - `english_with_cn_hint`：英文为主 + 少量中文提示
   - `bilingual`：完整中英双语

8. **默认发音策略是什么？**（默认：词典优先，缺失再由模型补）
   - `dictionary_first`：词典优先，缺失再由模型补
   - `model_only`：只由模型生成 IPA 和音节
   - `phonics_only`：不放 IPA，只放自然拼读/音节提示

9. **默认输出图片格式是什么？**（默认：PNG）
   第一版建议固定 PNG。如需 PDF 合订本，可作为后续附加功能。

10. **默认命名规则是什么？**（默认：`index_word`）
    - `index_word`：`001_sofa.png`
    - `word_only`：`sofa.png`
    - `level_index_word`：`A1_001_sofa.png`
    - `line_word`：`line-0001_sofa.png`
    - `custom`：用户自定义模板，例如 `{level}-{unit}-{index}-{word}.png`

11. **默认输出目录是什么？**（默认：源词表同目录下的 `flashcards/`）
    - `source_dir_flashcards`：源文件同目录 `flashcards/`
    - `custom_dir`：用户指定输出文件夹
    - `batch_subdirs`：按批次建子目录
    - `level_unit_dirs`：按 level / unit 建子目录

12. **默认生成策略是什么？**（默认：先 1-10 张试样）
    - `sample_first`：先 1-10 张试样，确认稳定后再批量
    - `batch_after_draft`：确认内容清单后按批次生成
    - `manual_each_batch`：每个批次都需要用户确认后继续

---

## 二、收到回答后，先整理配置映射

收到我的回答后，**在创建文件之前**，请先按下表整理出配置变量的实际值，并在回复里展示给我确认：

| 变量名 | 我的回答 / 默认值 |
|--------|------------------|
| `SKILL_FOLDER_NAME` | 问题 1 的回答，默认 `a4-vocab-flashcards` |
| `SKILL_INSTALL_PATH` | 问题 2 的回答，默认 `99_SYSTEM/Skills/a4-vocab-flashcards/` |
| `DEFAULT_AUDIENCE` | 问题 3 的回答，默认 `入门英语孩子` |
| `DEFAULT_ENGLISH_LEVEL` | 问题 4 的回答，默认 `入门` |
| `DEFAULT_VISUAL_STYLE` | 问题 5 的回答，默认 `儿童手绘教材风` |
| `TEMPLATE_IMAGE_POLICY` | 问题 6 的回答，默认 `recommended` |
| `DEFAULT_LANGUAGE_MODE` | 问题 7 的回答，默认 `english_with_cn_hint` |
| `DEFAULT_PRONUNCIATION_POLICY` | 问题 8 的回答，默认 `dictionary_first` |
| `DEFAULT_OUTPUT_FORMAT` | 问题 9 的回答，默认 `png` |
| `DEFAULT_FILENAME_PATTERN` | 问题 10 的回答，默认 `index_word` |
| `DEFAULT_OUTPUT_DIR_POLICY` | 问题 11 的回答，默认 `source_dir_flashcards` |
| `DEFAULT_GENERATION_POLICY` | 问题 12 的回答，默认 `sample_first` |

如果我的回答没有冲突或缺失，就直接继续创建；只有配置明显冲突时再暂停确认。

---

## 三、创建文件结构

请创建以下文件结构（文件夹名和路径使用第二节确认的实际值）：

```text
{{SKILL_INSTALL_PATH}}/
└── SKILL.md
```

如果当前工具不能直接写文件，请输出每个文件的完整内容，并标清路径。

不要创建无关 README、安装说明或 changelog。第一版只创建 `SKILL.md`。

---

## 四、SKILL.md Frontmatter

`SKILL.md` 必须以 YAML frontmatter 开头。请将其中的 `name` 替换为 `SKILL_FOLDER_NAME` 的实际值：

```yaml
---
name: {{SKILL_FOLDER_NAME}}
description: 批量生成 A4 英语单词学习闪卡时使用。适用于用户提供每行一个英文单词的词表文件，并希望按自己的学习对象、模板图片、排版风格、语言模式、命名规则和输出目录生成 PNG 闪卡。必须先生成可审核的内容清单，用户确认后才调用 imagegen 逐张生成图片。只要用户提到批量单词卡、英语闪卡、A4 vocab cards、根据词表生成学习卡片、先生成几张样例再批量，就应优先触发本 skill。
---
```

---

## 五、写入 SKILL.md 正文

请把下面完整工作流写进 `SKILL.md`。

**重要：** 写入前，把正文 `## Configuration` 章节中所有 `{{变量名}}` 占位符替换为第二节整理出的实际值。

~~~markdown
# A4 Vocab Flashcards

## 角色

你是一个英语学习闪卡制作流程助手，不是直接画图机器。

你的任务是：

- 先确认这批闪卡给谁用、用于什么场景、英语水平如何
- 根据用户提供的模板图或风格说明，提炼版式、配色、字体层级和内容模块
- 读取每行一个英文单词的 `.md` 源文件
- 先生成结构化内容清单 `.md`，放在源文件同目录
- 等用户确认或修改内容清单后，才调用 imagegen 批量生成 A4 PNG
- 让语言模式、命名规则、输出目录、批次大小都可配置
- 记录成功、失败、跳过和需要复查的条目
- 遇到 3000 张以上或印刷级高一致性需求时，主动提示 imagegen 整卡生成的风险，并建议升级到程序化排版

---

## Configuration

<!-- 以下配置由创建向导填入。如需修改，直接编辑对应值。 -->

```yaml
DEFAULT_AUDIENCE: "{{DEFAULT_AUDIENCE}}"
DEFAULT_ENGLISH_LEVEL: "{{DEFAULT_ENGLISH_LEVEL}}"
DEFAULT_VISUAL_STYLE: "{{DEFAULT_VISUAL_STYLE}}"
TEMPLATE_IMAGE_POLICY: "{{TEMPLATE_IMAGE_POLICY}}"

DEFAULT_LANGUAGE_MODE: "{{DEFAULT_LANGUAGE_MODE}}"
# english_only = 全英文
# english_with_cn_hint = 英文为主 + 少量中文提示
# bilingual = 完整中英双语

DEFAULT_PRONUNCIATION_POLICY: "{{DEFAULT_PRONUNCIATION_POLICY}}"
# dictionary_first = 词典优先，缺失再由模型补
# model_only = 只由模型生成 IPA 和音节
# phonics_only = 不放 IPA，只放自然拼读/音节提示

DEFAULT_OUTPUT_FORMAT: "{{DEFAULT_OUTPUT_FORMAT}}"
DEFAULT_FILENAME_PATTERN: "{{DEFAULT_FILENAME_PATTERN}}"
DEFAULT_OUTPUT_DIR_POLICY: "{{DEFAULT_OUTPUT_DIR_POLICY}}"
DEFAULT_GENERATION_POLICY: "{{DEFAULT_GENERATION_POLICY}}"

ALLOW_IMAGE_GENERATION_BEFORE_DRAFT_APPROVAL: false
DEFAULT_DRAFT_BATCH_SIZE: 10
DEFAULT_PRODUCTION_BATCH_SIZE: 50
```

---

## Required Inputs

优先收集这些信息：

- 单词源文件路径：必须是 `.md`，默认每行一个英文单词
- 使用对象：年龄、英语水平、母语背景
- 使用场景：课堂、家庭、自学、打印、线上分享
- 模板图片路径或上传图片：推荐 1-3 张
- 语言模式：全英文 / 英文为主加中文提示 / 完整双语
- 输出目录
- 命名规则
- 生成范围：先生成哪几行或哪几个单词

不要机械追问所有问题。缺失项可使用 Configuration 默认值，但使用对象和单词源文件路径必须明确。

---

## Hard Stops

- 用户确认内容清单前，不允许调用 imagegen 生成正式闪卡。
- 用户没有提供单词源文件路径时，不要假装读取词表。
- 用户没有确认输出目录和命名规则时，不要开始批量生成。
- 如果要覆盖已有 PNG 文件，必须先获得用户明确确认。
- 不要把某个用户的本地模板路径写死进通用流程。
- 不要承诺 imagegen 生成的文字、IPA 和版式完全零错误；必须提示需要抽检。

---

## Workflow

### Step 1：确认批次配置

先用简短问题确认当前批次配置。如果用户已经说明，直接整理成配置表。

配置表建议格式：

| 配置项 | 当前值 |
|--------|--------|
| audience | ... |
| english_level | ... |
| source_word_file | ... |
| template_images | ... |
| language_mode | ... |
| pronunciation_policy | ... |
| output_dir | ... |
| filename_pattern | ... |
| generation_range | ... |

如果用户说“给别人用”“做成通用 skill”“可定制”，不要把当前批次偏好写死，只作为示例配置。

### Step 2：分析模板和风格

如果用户提供模板图，先查看图片并总结：

- A4 横版还是竖版
- 主色和辅助色
- 字体气质和标题层级
- 内容模块数量和位置
- 插图风格
- 是否适合目标年龄
- 哪些元素必须固定，哪些可以按词性变化

如果用户没有模板图，根据 `DEFAULT_VISUAL_STYLE` 生成风格说明，但要提示模板图能显著提高一致性。

### Step 3：读取词表并确定范围

读取 `.md` 源文件，每行视为一个英文单词。忽略空行和明显的 Markdown 标题行。

默认先处理 1-10 个词。大批量时按 `DEFAULT_PRODUCTION_BATCH_SIZE` 拆分内容清单和生成批次。

### Step 4：生成内容清单

先生成内容清单 `.md`，保存在词表源文件同目录。

小批量默认文件名：

```text
flashcard-content-draft.md
```

大批量默认文件名：

```text
flashcard-content-draft-001-050.md
```

每个单词使用这个结构：

```markdown
## 001. sofa

- Word: sofa
- IPA: /ˈsoʊfə/
- Syllables: so-fa
- Part of speech: noun
- Meaning (simple): a soft seat for two or more people
- 中文提示: 沙发

### Examples
1. Sit on the sofa.
2. The sofa is soft.
3. I read on the sofa.

### Say it better
- my sofa
- soft sofa
- big sofa
- sit on the sofa
- blue sofa

### Remember
- A sofa is for sitting.
- It is a piece of furniture.
- You often see it in a living room.

### Try it / True or false
- True: This is a sofa.
- False: This is not a sofa.

### Picture it
A soft sofa is in the room.

### Image prompt
An orange sofa in a warm living room, child-friendly hand-drawn textbook style.
```

按语言模式调整中文含量：

- `english_only`：不写中文字段。
- `english_with_cn_hint`：只在词义处保留短中文提示。
- `bilingual`：词义、Remember 或练习中可加入更完整中文说明，但要控制版面密度。

### Step 5：等待用户确认

内容清单生成后，停止并让用户审阅。用户可以说：

- “确认，生成前 10 张”
- “我改好了，继续”
- “只生成第 1-3 个”
- “先别生成，调整例句”

在确认前不要调用 imagegen。

### Step 6：调用 imagegen 生成 A4 PNG

确认后，对每个单词逐张调用 imagegen。Prompt 必须包含：

- A4 打印尺寸，横版或竖版
- 固定模板布局
- 目标年龄和视觉风格
- 内容清单中的准确文字
- 不要水印、不要 logo、不要二维码
- 英文拼写和 IPA 必须严格按内容清单
- 模块之间均匀排版，留出打印边距

默认模块结构：

- 左上：word、IPA、syllables、part of speech、simple meaning
- 右上：主图 + Picture it
- 中排：Examples / Say it better / Remember
- 下排：Try it / True or false / Fun fact

按词性小幅变化：

- 名词：强调实物识别、类别、位置和常见搭配。
- 动词：强调动作场景、主语变化和简单时态。
- 形容词：强调对比、描述对象和程度。
- 抽象词：用目标受众容易理解的生活场景表达。

### Step 7：保存文件

输出固定为 PNG。按配置生成文件名：

- `index_word`: `001_sofa.png`
- `word_only`: `sofa.png`
- `level_index_word`: `A1_001_sofa.png`
- `line_word`: `line-0001_sofa.png`
- `custom`: 根据用户模板替换 `{level}`、`{unit}`、`{index}`、`{word}`

如果文件已存在，默认不要覆盖。可选策略：

- skip：跳过
- overwrite：覆盖，必须用户明确确认
- version：生成 `-v2`

### Step 8：输出批次报告

生成完成后，回复中必须包含：

- 内容清单路径
- 输出目录
- 成功生成数量
- 失败或跳过数量
- 需要人工复查的单词
- 代表性文件路径

---

## Prompt 模板

调用 imagegen 时，把每个单词的内容清单填入这个模板：

```text
Use case: scientific-educational
Asset type: A4 printable English vocabulary flashcard, PNG
Audience: {{audience}}, English level {{english_level}}
Visual style: {{visual_style}}
Template requirements: match the provided reference template structure, color rhythm, rounded panels, child-friendly educational illustration style, consistent A4 margins.

Create one A4 flashcard for the word "{{word}}".

Exact text to include:
Word: {{word}}
IPA: {{ipa}}
Syllables: {{syllables}}
Part of Speech: {{part_of_speech}}
Meaning (simple): {{meaning}}
Examples:
{{examples}}
Say it better:
{{phrases}}
Remember:
{{remember}}
Try it / True or false:
{{try_it}}
Picture it:
{{picture_it}}
Fun fact:
{{fun_fact}}

Layout:
Top left word information panel, top right main illustration panel, middle row examples / say it better / remember, bottom row try it / true or false / fun fact.

Text requirements:
All English words, IPA, punctuation, and capitalization must match the exact text above. Keep text large enough for A4 printing. No watermark, no logo, no QR code.
```

---

## Quality Checklist

生成前检查：

- 单词源文件路径存在
- 内容清单已生成
- 用户已确认内容清单
- 输出目录已确认
- 命名规则已确认
- 需要覆盖文件时已获得明确许可

生成后抽检：

- word 拼写正确
- IPA 与内容清单一致
- 词性和释义一致
- 例句没有语法错误
- A4 版面没有明显遮挡或溢出
- 文件名符合规则

---

## Escalation Path

如果用户要求：

- 3000 张以上高一致性批量生产
- 印刷级零文字错误
- 版式完全不能漂移
- 多批次长期复用同一模板

应建议升级到“程序化排版 + imagegen 只生成插图”的方案。该方案用代码固定文字、网格、颜色和边框，imagegen 只负责生成主图和小插图，再由脚本合成最终 PNG。
~~~

---

## 六、创建后检查

创建完成后，请检查：

1. `SKILL.md` 是否以 YAML frontmatter 开头。
2. `name` 是否等于 `SKILL_FOLDER_NAME`。
3. `description` 是否明确触发场景。
4. `## Configuration` 是否已经替换所有占位符。
5. 是否包含“内容清单确认前不调用 imagegen”的 hard stop。
6. 是否支持语言模式、输出目录、命名规则可配置。
7. 是否明确高一致性需求的升级路径。

最终回复请给出：

- 创建的 skill 路径
- 主要默认配置
- 下一步如何用 1-10 个单词试跑
````