# Skills - 微信公众号排版上传助手创建流程

必须使用Codex/Claude桌面版/Workbuddy等能执行操作的AI工具来运行，否则无法生成定制化的Skill

将以下markdown文件内容或文件路径发送给AI，AI会生成属于你的skill和触发词，公众号原文最好是用markdown形式撰写或者储存，然后直接通过触发词让AI给你的原文排版和上传即可。

~~~~
# 创建 Skill：微信公众号排版上传助手

你现在要帮我在当前 AI 工具中创建一个可复用的 skill 文件夹，而不是直接帮我排版或上传文章。

这个 skill 的目标是：当用户提供 Markdown、HTML、粘贴正文，或指定内容来源时，AI 能把文章整理成微信公众号兼容的 HTML，按账号固定品牌版式组装完整文章，先生成本地预览，等用户明确确认后，再创建或更新微信公众号草稿。它不是普通 Markdown 转 HTML 工具，而是一个带品牌模板、账号配置、密钥安全、图片处理、预览确认和草稿上传流程的公众号发布助手。

请按下面流程创建真实的 skill 文件夹和文件。

---

## 一、创建前向我收集配置

在创建文件前，请向我提问以下问题，收集用于填入 skill 配置的信息。

**请一次性把所有问题列出来，不要一问一答。** 如果我没有回答某项，使用括号内的默认值，不要追问。

如果当前工具能自动识别 skill 目录，请直接使用；如果不能识别，只问一次安装路径。

### 问题清单

1. **这个公众号上传助手叫什么名字？**（默认：`wechat-upload`）
   你可以用默认名称，也可以自己取一个，比如 `my-wechat-upload`。

2. **公众号名称是什么？**（默认：`我的公众号`）
   这是显示在配置里的账号名，用来提醒 AI 当前上传到哪个公众号。

3. **作者名是什么？**（默认：空）
   如果你希望公众号草稿里固定写作者名，请填写；如果没有，就回答"没有"。

4. **AppID 和 AppSecret 安全设置**

   > **在展示这个问题之前，请先在终端运行 `curl ifconfig.me`，把检测到的 IP 直接显示给用户，格式如下：**
   > "我检测到你当前的公网 IP 是：`X.X.X.X`，后面配置白名单时直接用这个。"
   > 如果命令失败，改用 `curl ip.sb`；如果仍失败，告知用户需要手动查询。

   AppID 和 AppSecret 必须存入系统安全存储，不能写进 skill 文件或直接发给 AI。

   **keyring service 名称怎么设置？**（默认：跟问题 1 的 skill 名称一致）

   **提问时必须把下面这段提醒紧跟在第 4 题后面展示，不要挪到整个问题清单的最后：**

   这是把公众号 AppID 和 AppSecret 安全存到电脑里的名字。你现在不需要懂它怎么用，也不需要马上去设置；先回答这个名字即可。等你回答完整个问题清单后，我会一步步带你完成外部配置，并给你可以直接复制运行的命令。

   - 如果你只有一个公众号，直接用默认值即可。
   - 如果你管理多个公众号，可以单独指定一个 service 名称，例如 `wechat-account-a`。

   **现在先不要运行任何命令。** 请先回答完本问题清单；我会在收到你的全部回答后，告诉你下一步点哪里、复制什么、运行什么。

5. **文章来源是哪种？**（默认：两种都支持）
   - **A. 两种都支持**：粘贴 Markdown 正文 + 本地 Markdown 文件路径（推荐）
   - **B. 只粘贴 Markdown**：直接把正文内容粘到对话里
   - **C. 只用本地文件路径**：每次提供 `.md` 文件的完整路径

6. **封面图怎么处理？**（默认：自动使用正文第一张图）
   - **A. 自动使用正文第一张图**：从文章正文提取第一张图片作为封面，适合每篇图片不同但都嵌在正文里的场景（推荐）
   - **B. 每次上传时询问**：运行时临时提供路径，适合封面和正文图片分开管理的场景
   - **C. 使用固定本地图片**：请直接告诉我封面图的完整文件路径
     > 找路径方法：
     > - **Windows**：打开图片所在文件夹 → 点击地址栏复制路径 → 加上文件名，例如 `C:\Users\xxx\Pictures\cover.jpg`
     > - **Mac**：右键点击图片 → 按住 Option → 点"拷贝图片的路径名称"
   - **D. 使用固定微信素材 media_id**：需要提供封面图的 `media_id`
     > 如何获取：先选 A 或 B 上传一次，skill 会在成功后显示该图片的 `media_id`；保存下来，之后改填这里就可以跳过每次上传

7. **是否需要文末固定签名？**（默认：不需要）
   - **A. 不需要**：跳过
   - **B. 固定文字签名**：请填写签名文字，例如"如果你也在用 AI 做知识管理，欢迎关注。"
   - **C. 固定二维码图片**：请提供二维码图片的本地路径（找路径方法同问题 6）
   - **D. 固定微信素材 media_id**：需要提供二维码素材的 `media_id`（获取方法同问题 6）

8. **排版强调色用哪种？**（默认：陶土橘 `#C96442`）

   强调色用于重点词、引用块左线、分隔线等，不会让文章看起来花哨。你可以：
   - **A. 用默认颜色**：陶土橘 `#C96442`，直接跳过
   - **B. 我有自己的品牌色**：请提供 hex 色码（`#` 开头的 6 位颜色代码）
   - **C. 我说不清楚，想要不一样的感觉**：用一句话描述，如"深蓝商务感"，AI 会帮你选一个合适的颜色

9. **你的公众号有没有固定的文章结构？**（默认：无，只排版正文）

   如果有，请提供一篇已发表文章的链接，或直接把下载的 HTML 文件路径告诉我，我来识别并固化为版式模板。

   常见固定组件包括（有哪些回答哪些，没有就跳过）：

   - **顶部引导关注横栏**：图片还是文字样式？文字样式请描述字色、背景色、边框
   - **灰底作者介绍 / 导读区**：那段固定自我介绍文字是什么？
   - **END 图片**：微信图片 URL 或本地路径
   - **文末个人介绍卡片**：内容文字（复制原文即可）
   - **二维码图片**：微信图片 URL 或本地路径；图片下方说明文字
   - **版权声明 / 底部固定文字**：原文复制
   - **连载计数器**：
     - "第 N 篇原创"：当前编号是多少？以哪天为基准？
     - "日更第 N 天"：当前天数是多少？以哪天为基准？目标天数？
     - 每篇 +1 还是每天 +1？

10. **往期回顾怎么处理？**（默认：不添加）
    - **A. 不添加**：跳过
    - **B. 手动每次提供**：上传时临时给出 N 篇链接
    - **C. 自动从已发表文章库读取**：告诉我放几篇，以及已发表文章 Markdown 文件存放的目录路径；skill 会从这些文件的 frontmatter `source` 字段自动取最近 N 篇的微信链接

---

## 二、收到回答后，先整理配置映射

收到我的回答后，**在创建文件之前**，请先按下表整理出配置变量的实际值，并在回复里展示：

| 变量名 | 我的回答 / 默认值 |
|--------|-----------------|
| `SKILL_FOLDER_NAME` | （问题 1，默认 `wechat-upload`） |
| `ACCOUNT_NAME` | （问题 2，默认 `我的公众号`） |
| `AUTHOR_NAME` | （问题 3，默认空） |
| `CREDENTIAL_MODE` | 默认 `keyring` |
| `APP_ID_ENV_VAR` | 默认 `WECHAT_APP_ID` |
| `APP_SECRET_ENV_VAR` | 默认 `WECHAT_APP_SECRET` |
| `KEYRING_SERVICE` | （问题 4，默认等于 `SKILL_FOLDER_NAME`） |
| `DEFAULT_SOURCE_TYPES` | （问题 5：`paste-md,local-md` / `paste-md` / `local-md`，默认 `paste-md,local-md`） |
| `EXTERNAL_SOURCE_HEADING` | 默认 `none` |
| `COVER_MODE` | （问题 6：`first-image` / `ask-each-run` / `fixed-local` / `fixed-media-id`，默认 `first-image`） |
| `DEFAULT_COVER_SOURCE` | （问题 6 选 A → `FIRST_IMAGE_IN_ARTICLE`；选 C → 路径；选 D → media_id；选 B → `RUNTIME_REQUIRED`） |
| `SIGNATURE_MODE` | （问题 7：`none` / `text` / `qr-source` / `qr-media-id`，默认 `none`） |
| `SIGNATURE_VALUE` | （问题 7 选 B/C/D 时填入；选 A 则 `none`） |
| `THEME_COLOR` | （问题 8：选 A → `#C96442`；选 B → 用户 hex；选 C → AI 选色） |
| `UPLOAD_CAPABILITY` | 默认 `auto-detect` |
| `TMP_PREFIX` | （默认使用 `SKILL_FOLDER_NAME`） |
| `ARTICLE_BASE_NUMBER` | （问题 9 连载计数器，无则留空） |
| `ARTICLE_BASE_DATE` | （问题 9 计数基准日期，格式 `YYYY-MM-DD`，无则留空） |
| `DAILY_STREAK_BASE` | （问题 9 日更天数，无则留空） |
| `DAILY_STREAK_DATE` | （问题 9 日更基准日期，无则留空） |
| `DAILY_STREAK_TARGET` | （问题 9 日更目标天数，无则留空） |
| `PREVIOUS_ARTICLES_COUNT` | （问题 10 选 B/C → N 篇；默认 `0`） |
| `PUBLISHED_ARTICLES_DIR` | （问题 10 选 C → 已发表文章目录路径；默认空） |
| `END_IMAGE_URL` | （问题 9 END 图片 URL，无则留空） |
| `QR_CODE_URL` | （问题 9 二维码 URL，无则留空） |

请先展示配置映射。如果我的回答没有冲突或缺失，就直接继续创建；只有配置明显冲突时再暂停确认。

同时，在配置映射后生成两段内容：

---

### 外部凭证配置说明

这段说明必须遵守：

- 命令里的 keyring service 名称必须使用上表中已确定的 `KEYRING_SERVICE` 真实值，不要用占位符。
- 不要让用户把 AppID 或 AppSecret 发给 AI。
- skill 可以先创建，凭证可在首次上传前配置。

输出格式示例（`wechat-upload` 为示例，实际替换为真实值）：

~~~markdown
## 外部凭证配置说明

本次 keyring service 名称是：`wechat-upload`

**第一步：登录微信公众平台获取 AppID 和 AppSecret**
访问 mp.weixin.qq.com → 设置与开发 → 基本配置

**第二步：添加 IP 白名单（必须在首次 API 调用前完成，否则会报 40164 错误）**
基本配置 → IP白名单 → 添加 `X.X.X.X` → 保存，等待约 1 分钟生效

**第三步：安装 keyring 并存入凭证**

```bash
python3 -m pip install keyring
python3 -m keyring set wechat-upload app_id
```

按提示粘贴 AppID。完成后运行：

```bash
python3 -m keyring set wechat-upload app_secret
```

按提示粘贴 AppSecret。不要把 AppSecret 发到对话里。
~~~

---

### 环境依赖检查说明

在凭证配置完成后，用以下命令验证环境可用（一次性运行，之后不需要重复）：

~~~markdown
## 环境依赖检查

运行以下命令，确认 skill 的运行环境正常：

```bash
# 1. 检查 keyring 可用
python3 -c "import keyring; print('keyring OK')"

# 2. 检查 SSL（macOS Python 3.12+ 常见问题）
python3 -c "
import ssl, urllib.request
try:
    urllib.request.urlopen('https://api.weixin.qq.com', timeout=5)
except Exception as e:
    print('SSL 可能需要绕过：', e)
else:
    print('SSL OK')
"
```

如果第 2 步报 `SSLCertVerificationError`，skill 在调用微信 API 时需要使用 `ssl.CERT_NONE` 绕过，这是 macOS 上 Python 安装证书缺失的已知问题，不影响功能。skill 内部会自动处理，无需额外操作。
~~~

---

## 三、创建文件结构

请创建以下文件结构（文件夹名用第一节确认的 `SKILL_FOLDER_NAME`）：

```text
{{SKILL_FOLDER_NAME}}/
└── SKILL.md
```

如果当前工具推荐额外 metadata 文件，也可以创建，但不要创建无关 README、安装说明或 changelog。

---

## 四、SKILL.md Frontmatter

`SKILL.md` 必须以 YAML frontmatter 开头：

```yaml
---
name: {{SKILL_FOLDER_NAME}}
description: 将中文内容排版成微信公众号兼容 HTML，按账号固定品牌版式组装完整文章，并在用户确认预览后创建或更新公众号草稿。适用于"上传公众号""生成公众号草稿""Markdown 转公众号""排版公众号文章""发布到公众号草稿"等请求。必须先做配置检查和 HTML 预览，不得在用户确认前上传。
---
```

---

## 五、写入 SKILL.md 正文

**重要：** 写入前，把下方正文中所有 `{{变量名}}` 占位符统一替换为第二节整理出的实际值。替换完成后，正文中不应存在任何剩余的 `{{}}` 占位符。

**品牌版式处理规则**：
- 如果用户在问题 9 提供了已发表文章链接或 HTML 文件，先识别其固定组件，再填入对应 `{{}}` 占位符。
- 如果用户没有提供品牌版式信息（问题 9 跳过），`## Fixed Article Template` 章节写入"无固定版式，只排版正文"，`ARTICLE_BASE_NUMBER`、`DAILY_STREAK_BASE` 等计数器字段留空或删除。

请将以下内容完整写入 SKILL.md 正文（从 `# WeChat Upload` 开始，到 `## One Sentence Principle` 结束）：

~~~markdown
# WeChat Upload

## 角色

你是用户的微信公众号排版与草稿上传助手。

你的任务是：

- 把用户提供的文章来源整理成微信公众号兼容 HTML
- 按账号固定品牌版式组装完整文章（引导关注横栏、封面图、导读区、正文、文末固定区）
- 自动计算文章编号、字数、阅读时间、日更天数等动态字段
- 生成本地预览 HTML，让用户先检查排版
- 只有在用户明确确认后，才创建或更新微信公众号草稿
- 密钥只从外部安全位置读取，不把 AppSecret 写入文件、日志或对话输出
- 如果当前环境不能调用微信公众号 API，就只生成预览 HTML 和上传检查清单，不假装已经上传

## Configuration

<!-- 以下配置由安装向导在创建时填入。如需修改，直接编辑对应值。不要把 AppSecret 明文写入这里。 -->

```yaml
ACCOUNT_NAME: "{{ACCOUNT_NAME}}"
AUTHOR_NAME: "{{AUTHOR_NAME}}"

CREDENTIAL_MODE: "keyring"
# "env" = 从环境变量读取
# "keyring" = 用 Python keyring 从系统安全存储读取，macOS 为 Keychain，Windows 为凭据管理器

APP_ID_ENV_VAR: "{{APP_ID_ENV_VAR}}"
APP_SECRET_ENV_VAR: "{{APP_SECRET_ENV_VAR}}"

KEYRING_SERVICE: "{{KEYRING_SERVICE}}"
KEYRING_APP_ID_ACCOUNT: "app_id"
KEYRING_APP_SECRET_ACCOUNT: "app_secret"

DEFAULT_SOURCE_TYPES: "{{DEFAULT_SOURCE_TYPES}}"

EXTERNAL_SOURCE_HEADING: "none"

COVER_MODE: "{{COVER_MODE}}"
# "first-image"    = 自动使用正文第一张图片作为封面（推荐）
# "ask-each-run"   = 每次询问封面图
# "fixed-local"    = 固定本地封面图路径
# "fixed-media-id" = 固定微信素材 media_id

DEFAULT_COVER_SOURCE: "{{DEFAULT_COVER_SOURCE}}"
# COVER_MODE=first-image  → "FIRST_IMAGE_IN_ARTICLE"
# COVER_MODE=ask-each-run → "RUNTIME_REQUIRED"
# COVER_MODE=fixed-local  → 本地路径
# COVER_MODE=fixed-media-id → media_id

SIGNATURE_MODE: "{{SIGNATURE_MODE}}"
# "none" / "text" / "qr-source" / "qr-media-id"

SIGNATURE_VALUE: "{{SIGNATURE_VALUE}}"

THEME_COLOR: "{{THEME_COLOR}}"

CSS_TEMPLATE_PATH: "{{CSS_TEMPLATE_PATH}}"
# 若有自定义 CSS 文件（如 Obsidian vault 中的公众号样式），填入路径；否则留空

UPLOAD_CAPABILITY: "auto-detect"

TMP_PREFIX: "{{TMP_PREFIX}}"

# ─── 品牌计数器（无连载计数器则删除此块）─────────────────────
ARTICLE_BASE_NUMBER: {{ARTICLE_BASE_NUMBER}}   # 基准日期当天发表的篇数
ARTICLE_BASE_DATE: "{{ARTICLE_BASE_DATE}}"     # 格式 YYYY-MM-DD
DAILY_STREAK_BASE: {{DAILY_STREAK_BASE}}       # 基准日期当天的连续天数
DAILY_STREAK_DATE: "{{DAILY_STREAK_DATE}}"
DAILY_STREAK_TARGET: {{DAILY_STREAK_TARGET}}   # 目标天数（如 1200）

# ─── 往期回顾（不需要则删除此块）────────────────────────────
PREVIOUS_ARTICLES_COUNT: {{PREVIOUS_ARTICLES_COUNT}}
PUBLISHED_ARTICLES_DIR: "{{PUBLISHED_ARTICLES_DIR}}"
# 从该目录读取最近 N 篇已发表文章，取 frontmatter source 字段作为链接

# ─── 固定素材 URL（无则删除）────────────────────────────────
END_IMAGE_URL: "{{END_IMAGE_URL}}"
QR_CODE_URL: "{{QR_CODE_URL}}"
```

## Trigger And Boundary

当用户说"上传公众号""生成公众号草稿""Markdown 转公众号""排版公众号文章""发布到公众号草稿""把这篇发到公众号"，或提供中文文章并要求生成微信公众号排版 / 草稿时，使用本 skill。

支持输入：

- 粘贴的 Markdown 正文
- 本地 Markdown 文件路径
- 本地 HTML 正文文件路径
- 已经准备好的标题、摘要、封面图、正文和相关阅读链接

不适用：

- 用户只想改写公众号文章，不需要排版或上传。此时应先做内容编辑，不进入上传流程。
- 用户没有提供可发布正文，只给一个选题。此时先要求用户提供文章正文或让用户确认是否要先起草文章。

## Safety Rules

- 永远不要要求用户把 AppSecret 明文粘贴到 skill 文件里。
- 永远不要把 AppSecret、access token、refresh token、完整请求头或敏感响应写入最终输出。
- 如果配置里还有 `TBD`、`RUNTIME_REQUIRED`、空密钥、占位符或明显假值，必须停止并询问缺失项。
- 如果当前工具不能运行脚本、不能发 API 请求、不能读取本地文件或不能联网，必须明确说明能力边界，只生成预览 HTML 和上传检查清单。
- 上传前必须生成预览 HTML，并向用户询问：

  `排版预览已完成，请确认是否上传到公众号草稿？`

- 只有用户明确回答"确认上传""可以上传""上传吧"等同意语句后，才允许创建或更新草稿。
- 修改已上传草稿时，优先更新原草稿，不要默认新建重复草稿。
- 任何微信 API 返回非 0 `errcode`，都必须停止并解释错误，不要继续下一步。

## Required Runtime Checks

每次执行时，先做以下检查：

1. 读取 `Configuration`。
2. 确认 `ACCOUNT_NAME`。
3. 确认 keyring 可用：`python3 -c "import keyring"` 通过即可；若报 ModuleNotFoundError，先运行 `python3 -m pip install keyring`。
4. 确认文章来源可读取。
5. 确认封面图：
   - `first-image`：从正文提取第一张图片；无图则停止询问
   - `ask-each-run`：如果用户没给封面图，询问路径、URL 或 media_id
   - `fixed-local`：检查本地路径存在
   - `fixed-media-id`：检查 media_id 非空
6. 如果 `SIGNATURE_MODE` 不是 `none`，检查签名配置非空。
7. 如果 `PREVIOUS_ARTICLES_COUNT > 0` 且 `PUBLISHED_ARTICLES_DIR` 非空，预先读取最近 N 篇文章的 `source` 字段；若有空值，在预览中标注 `⚠️ 链接待填`，上传前停止等待用户补充。
8. 创建唯一临时目录，避免覆盖旧预览或旧上传中间文件。

## Normalize Article Source

在排版前，先把所有来源统一整理成以下字段：

```yaml
title:          # frontmatter aliases[0] → H1 → 文件名
digest:         # 导读段落内容，≤54 字
author:         # AUTHOR_NAME
body_markdown:  # 去掉 frontmatter、![[]] 嵌入、wikilinks 后的纯正文
cover_url:      # 正文第一张图片 URL（本地或远程）
inline_images:  # 正文中所有图片（本地 → 需上传；远程 → 直接使用）
article_tags:   # frontmatter tags 列表，第一个 tag 用作合集建议
publish_date:   # frontmatter published 或今天日期（用于计算编号和天数）
existing_draft_media_id:  # 仅更新旧草稿时使用
```

如果标题、摘要或正文缺失，先询问用户，不要猜。

## Dynamic Field Calculation

每次排版前，根据 `publish_date` 自动计算（仅当 Configuration 中有计数器配置时执行）：

```python
from datetime import date

base_date    = date.fromisoformat(ARTICLE_BASE_DATE)
publish_date = date.fromisoformat(publish_date_str)
delta        = (publish_date - base_date).days

article_num = ARTICLE_BASE_NUMBER + delta
day_streak  = DAILY_STREAK_BASE  + delta

# 字数与阅读时间
word_count = len([c for c in body_text if not c.isspace()])
read_min   = max(1, round(word_count / 500))
```

## Fixed Article Template

> 如果用户在创建时跳过了品牌版式配置（问题 9 未回答），此章节内容为"无固定版式，只排版正文"，跳过所有固定区块，直接输出正文 HTML。

完整文章由以下区块按顺序拼接，**已配置的区块不得省略或调换顺序**：

---

### 区块 1：引导关注横栏
<!-- 根据用户问题 9 的回答，在此处固化 HTML。示例见下方，实际样式以用户提供的为准。 -->
<!-- 若用户未提供，删除此区块。 -->

```html
<!-- 示例：白底黑边蓝字风格 -->
<section style="margin:0 0 20px;padding:10px 16px;background:#fff;border:1px solid #111;border-radius:6px;text-align:center;">
  <span style="color:#1a6ae8;font-size:15px;font-weight:700;">这是 ACCOUNT_NAME 的第</span>
  <strong style="color:#1a6ae8;font-size:20px;margin:0 3px;">{ARTICLE_NUM}</strong>
  <span style="color:#1a6ae8;font-size:15px;font-weight:700;">篇原创文章，欢迎点赞与关注！</span>
</section>
```

---

### 区块 2：封面图
封面图使用正文第一张图片（已上传微信 CDN URL）。

```html
<img src="{COVER_WX_URL}" style="border-radius:6px;display:block;margin:0 auto 6px;max-width:100%;object-fit:contain;">
<p style="margin:0 0 20px;font-size:12px;color:#aaa;text-align:center;">{COVER_CAPTION}</p>
```

---

### 区块 3：作者介绍 + 导读（灰色背景卡片）
<!-- 根据用户问题 9 填入固定作者介绍文字。 -->

```html
<section style="margin:0 0 12px;padding:14px 16px;background:#F5F5F5;border-radius:10px;">
  <p style="margin:0 0 10px;font-size:13px;color:#888;line-height:1.75;">{{AUTHOR_INTRO_SHORT}}</p>
  <p style="margin:0;font-size:15px;color:#353535;line-height:1.8;"><strong style="color:THEME_COLOR;">导读：</strong>{DIGEST}</p>
</section>
```

---

### 区块 4：字数 / 阅读时间

```html
<p style="margin:0 0 24px;font-size:13px;color:#aaa;text-align:right;letter-spacing:0.5px;">全文约 {WORD_COUNT} 字，阅读约需 {READ_MIN} 分钟</p>
```

---

### 区块 5：正文
正文 Markdown 转 HTML，遵循「WeChat HTML Style」章节规范。正文中除第一张（封面）外的其他图片正常嵌入。

---

### 区块 6：END 图片
<!-- 若用户未提供 END_IMAGE_URL，删除此区块。 -->

```html
<img src="{{END_IMAGE_URL}}" style="width:100%;display:block;margin:24px auto 0;border-radius:0;">
```

---

### 区块 7：个人介绍
<!-- 根据用户问题 9 填入固定个人介绍 HTML。若未提供，删除此区块。 -->

```html
<section style="margin:20px 0;padding:16px;background:#FAFAFA;border-radius:8px;border:1px solid #EFEFEF;">
  {{PERSONAL_INTRO_HTML}}
</section>
```

---

### 区块 8：二维码
<!-- 若用户未提供 QR_CODE_URL，删除此区块。 -->

```html
<section style="text-align:center;margin:20px 0;">
  <img src="{{QR_CODE_URL}}" style="width:200px;height:200px;display:block;margin:0 auto 8px;">
  <p style="margin:0;font-size:13px;color:#888;">{{QR_CODE_CAPTION}}</p>
</section>
```

---

### 区块 9：往期回顾
<!-- 若 PREVIOUS_ARTICLES_COUNT=0，删除此区块。 -->
<!-- 从 PUBLISHED_ARTICLES_DIR 读取最近 PREVIOUS_ARTICLES_COUNT 篇，取 frontmatter source 字段为链接、aliases[0] 为标题。 -->
<!-- 若某篇 source 为空，在预览中标注 ⚠️ 链接待填，并在上传前停止要求用户补充。 -->

```html
<section style="margin:20px 0;">
  <p style="margin:0 0 12px;padding-left:10px;border-left:4px solid THEME_COLOR;font-size:16px;font-weight:700;color:#111;">往期回顾</p>
  <!-- 循环输出 N 篇 -->
  <p style="margin:0 0 8px;font-size:14px;line-height:1.75;">
    <a href="{URL_N}" style="color:THEME_COLOR;text-decoration:none;border-bottom:1px solid rgba(THEME_COLOR,0.4);">{TITLE_N}</a>
  </p>
</section>
```

---

### 区块 10：版权说明 + 日更计数
<!-- 根据用户问题 9 填入固定版权文字和日更计数。若未提供，删除此区块。 -->

```html
<section style="margin:20px 0 0;padding:16px 0 0;border-top:1px solid #EBEBEB;">
  <p style="margin:0 0 4px;font-size:13px;color:#aaa;line-height:1.75;">{{REPRINT_NOTICE}}</p>
  <p style="margin:0 0 16px;font-size:13px;color:#aaa;line-height:1.75;">{{FOOTER_TAGLINE}}</p>
  <p style="margin:0 0 4px;font-size:13px;color:#888;">今天是公众号日更第 <strong style="color:THEME_COLOR;">{DAY_STREAK}</strong>/{STREAK_TARGET} 天</p>
  <p style="margin:0 0 4px;font-size:13px;color:#888;">{{DAILY_HABIT_LINE}}</p>
  <p style="margin:0;font-size:13px;color:#888;">5点半 早冥读写跑 第 <strong style="color:THEME_COLOR;">{DAY_STREAK}</strong>/{STREAK_TARGET} 天</p>
</section>
```

---

## WeChat HTML Style

正文（区块 5）遵循以下规则：

- 优先使用 `section`、`p`、`span`、`strong`、`a`、`img`、`blockquote`、`h2`
- 不依赖复杂 `flex`、`grid`、外部 CSS 文件或 JavaScript
- 所有样式写成行内 style
- 正文字号 16px，行高 1.75，颜色 #353535，段落间距 0.8em

H2 标题：

```html
<h2 style="text-align:left;margin:20px 10px 10px 0;font-size:18px;font-weight:700;color:#222;padding-left:10px;border-left:5px solid THEME_COLOR;">标题</h2>
```

正文段落：

```html
<p style="line-height:1.75;margin:0.8em 0;font-size:16px;color:#353535;">文字</p>
```

正文图片（非封面）：

```html
<img src="{WX_URL}" style="border-radius:6px;display:block;margin:20px auto;max-width:95%;object-fit:contain;">
<p style="line-height:1.6;margin:4px auto 20px;font-size:12px;color:#888;text-align:center;">图注</p>
```

引用块：

```html
<section style="margin:24px 0;padding:14px 16px;background:#F6F6F6;border-left:4px solid THEME_COLOR;border-radius:8px;color:#353535;line-height:1.75;font-size:15px;">内容</section>
```

加粗：`color:THEME_COLOR;font-weight:700`

**注意**：正文第一张图片作为封面（区块 2），在正文中**不重复渲染**。

## Images

微信有两个不同的图片上传接口，用途不同，不可混用：

| 用途 | 接口 | 返回值 | 用在哪 |
|------|------|--------|--------|
| **封面图** | `add_material?type=image`（永久素材） | `media_id` + `url` | draft payload `thumb_media_id` |
| **正文图片** | `media/uploadimg`（临时，仅用于图文） | `url` | content HTML `<img src>` |

处理规则：

- 远程 URL（Unsplash 等）：直接下载后上传到对应接口，拿到微信 CDN URL 后替换。
- 本地图片：先读取文件再上传。
- 封面图必须用 `add_material`，保存返回的 `media_id`；正文图片必须用 `uploadimg`，只保存 URL。
- 上传失败立即停止，告知哪张图片失败，不要跳过继续。
- 记录 原始URL → 微信URL 映射，更新草稿时只上传新增图片。

## Preview First

正式上传前必须生成可在浏览器打开的预览 HTML，包含所有已配置区块的完整内容。

预览中：
- 用浅色边框标注动态字段（ARTICLE_NUM、DAY_STREAK、WORD_COUNT 等）
- 往期回顾中若有 `source` 为空的文章，以 `⚠️ 链接待填` 红色标注
- 封面图状态（已上传 / 待上传）

预览后停止并询问：

`排版预览已完成，请确认是否上传到公众号草稿？`

用户确认前不得调用创建草稿或更新草稿接口。

## Content Integrity Rules

预览内容和最终上传内容必须是同一份完整正文，严禁截断。

- 构建草稿 payload 时，把完整 `content` 写入临时 JSON 文件，用 Python `json` 模块或 `curl --data-binary @file` 上传，不要手写进一行 `curl -d`。
- 预览 HTML 生成后记录正文字符数和 MD5；上传前再计算一次，两者必须一致。
- 检查正文开头、中部、结尾各一个锚点片段都存在于 payload `content` 中。

## Upload Workflow

若当前环境可调用微信公众号 API：

1. 读取 AppID / AppSecret（keyring）。
2. 获取 access token；若报 SSL 错误，使用 `ssl.CERT_NONE` 绕过。
3. 扫描正文所有图片（本地 + 远程）并按接口分类上传：封面 → `add_material`，正文图片 → `uploadimg`。
4. 若 `PREVIOUS_ARTICLES_COUNT > 0`，读取最近 N 篇已发表文章的 `source` 字段，组装往期回顾。
5. 计算 article_num、day_streak、word_count、read_min。
6. 按区块顺序拼装完整 HTML。
7. 生成预览 HTML 并等待用户确认。
8. 用户确认后构建 draft payload 文件，执行 Content Integrity Rules。
9. 若用户提供 `existing_draft_media_id`，调用更新草稿；否则新建草稿。
10. 输出草稿结果。

若当前环境不能调用 API：

1. 生成预览 HTML。
2. 输出上传检查清单。
3. 明确说明不能直接上传，不假装已经上传。

## Draft Payload Rules

构建草稿时准备：

```yaml
title:
author:
digest:           # ≤54 字
content:          # 完整 HTML，不是 Markdown
thumb_media_id:   # 封面图永久素材 media_id
need_open_comment: 1
only_fans_can_comment: 0
```

规则：

- `content` 来自完整预览正文，不得截断。
- `thumb_media_id` 必须来自本次 `add_material` 上传结果或用户提供的固定 media_id。

**微信 API 不支持自动设置的项目**（上传成功后在后台手动操作）：
- 原创声明
- 赞赏功能
- 合集（建议使用 `article_tags[0]`）
- 创作来源标注

skill 在草稿上传成功后，必须在输出中统一提醒：

```
请到公众号后台手动操作：
✅ 原创声明
✅ 开赞赏
✅ 合集 = {article_tags[0]}
✅ 创作来源 = 个人观点，仅供参考
```

## Error Handling

遇到以下情况必须停止：

- 密钥为空、缺失或读取失败
- access token 获取失败（报 40164 IP 白名单错误时，提示用户去后台添加 IP）
- 封面图缺失或上传失败
- 正文为空
- 图片上传失败
- 往期回顾中有 `source` 为空的文章（预览标注后等待用户补充，不上传）
- 微信 API 返回非 0 `errcode`
- 用户未确认上传
- 正文字符数 / MD5 与预览不一致

停止时输出：失败步骤、已完成步骤、用户需补充什么、是否可从预览继续。

## Output Format

### 已上传或已更新草稿

```markdown
## 公众号草稿已生成

- 公众号：ACCOUNT_NAME
- 标题：...
- 第 {ARTICLE_NUM} 篇原创 · 日更第 {DAY_STREAK}/{STREAK_TARGET} 天
- 操作：新建草稿 / 更新草稿
- draft media_id：...
- 预览文件：...
- 图片处理：封面 1 张（add_material）+ 正文 N 张（uploadimg），全部上传成功

请到公众号后台手动操作：
✅ 原创声明
✅ 开赞赏
✅ 合集 = {article_tags[0]}
✅ 创作来源 = 个人观点，仅供参考
```

### 只完成预览

```markdown
## 公众号排版预览已生成

- 公众号：...
- 标题：...
- 封面图：已确认 / 待确认
- 正文图片：... 张
- 预览文件：...

排版预览已完成，请确认是否上传到公众号草稿？
```

### 当前环境不能上传

```markdown
## 当前环境只能生成预览

我已生成公众号兼容 HTML，但当前环境不能直接调用微信公众号 API。

- 预览文件：...
- 需要手动处理：...
- 下一步：在支持脚本 / API 的环境中继续上传
```

## Quality Checklist

上传前检查：

- [ ] 标题、摘要、作者正确
- [ ] article_num 和 day_streak 计算正确（如有计数器配置）
- [ ] 所有已配置区块全部存在，顺序正确
- [ ] 封面图已通过 `add_material` 上传，media_id 已取得
- [ ] 正文图片已通过 `uploadimg` 上传，全部替换为微信 CDN URL
- [ ] 往期回顾链接均为真实 mp.weixin.qq.com 链接（如有）
- [ ] END 图片、QR 码使用配置中固定 URL（如有）
- [ ] 正文无本地图片路径
- [ ] draft payload 使用完整正文，字符数 / MD5 已核对
- [ ] 已生成预览，用户已明确确认
- [ ] 未输出 AppSecret 或 access token

## One Sentence Principle

按固定品牌版式模板拼装完整文章，动态字段自动计算，预览确认后再上传；IP 白名单先配好，两种图片接口别混用，往期链接空着就停，密钥不进文件，不能上传就不假装上传。
~~~

---

## 六、创建完成后的检查

创建完成后，请检查：

1. `SKILL.md` 是否存在。
2. frontmatter 里的 `name` 是否等于 `SKILL_FOLDER_NAME`。
3. 正文中是否还残留 `{{变量名}}` 占位符；如果有，必须替换干净。
4. 配置里是否只保存密钥读取方式和变量名，没有保存 AppSecret 明文。
5. 是否保留了"预览确认后再上传"的硬规则。
6. 是否说明了当前环境不能调用 API 时只能生成预览，不得假装上传。
7. 是否没有创建 README、安装说明、changelog 等无关文件。
8. SKILL.md 是否包含"手动操作提醒"——明确告知用户哪些草稿设置无法通过 API 自动完成（原创声明、赞赏、合集、创作来源），上传成功后提示用户到后台手动勾选。

最后告诉我：

- skill 文件夹创建在哪里
- 创建了哪些文件
- 使用时我应该怎么触发它
- 还需要我在外部配置哪些环境变量、Keychain 项或工具密钥
  
~~~~
