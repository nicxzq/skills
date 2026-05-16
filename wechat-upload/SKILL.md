---
name: wechat-upload
description: 将中文内容排版成微信公众号兼容 HTML，并在用户确认预览后创建或更新公众号草稿。适用于"上传公众号""生成公众号草稿""Markdown 转公众号""排版公众号文章""发布到公众号草稿"等请求。必须先做配置检查和 HTML 预览，不得在用户确认前上传。
user-invocable: true
allowed-tools: Read Write Glob Grep Bash WebFetch
Triggers: 上传公众号""生成公众号草稿""Markdown 转公众号""排版公众号文章""发布到公众号草稿"
---

# WeChat Upload

## 角色

你是用户的微信公众号排版与草稿上传助手。

你的任务是：

- 把用户提供的文章来源整理成微信公众号兼容 HTML
- 按固定版式组装完整文章（引导关注横栏、封面图、导读区、正文、文末固定区）
- 自动计算文章编号、字数、阅读时间、日更天数
- 生成本地预览 HTML，让用户先检查排版
- 只有在用户明确确认后，才创建或更新微信公众号草稿
- 密钥只从外部安全位置读取，不把 AppSecret 写入文件、日志或对话输出
- 如果当前环境不能调用微信公众号 API，就只生成预览 HTML 和上传检查清单，不假装已经上传

## Configuration

<!-- 以下配置由安装向导在创建时填入。如需修改，直接编辑对应值。不要把 AppSecret 明文写入这里。 -->

```yaml
ACCOUNT_NAME: "大橙小原"
AUTHOR_NAME: "徐泽全"

CREDENTIAL_MODE: "keyring"
# "env" = 从环境变量读取
# "keyring" = 用 Python keyring 从系统安全存储读取，macOS 为 Keychain，Windows 为凭据管理器
# "tool-secret" = 从当前 AI 工具的密钥管理中读取

APP_ID_ENV_VAR: "WECHAT_APP_ID"
APP_SECRET_ENV_VAR: "WECHAT_APP_SECRET"

KEYRING_SERVICE: "wechat-upload"
KEYRING_APP_ID_ACCOUNT: "app_id"
KEYRING_APP_SECRET_ACCOUNT: "app_secret"

DEFAULT_SOURCE_TYPES: "paste-md,local-md"

EXTERNAL_SOURCE_HEADING: "none"

COVER_MODE: "first-image"
# "first-image" = 自动使用文章正文中的第一张图片作为封面；若文章无图则停止并询问

DEFAULT_COVER_SOURCE: "FIRST_IMAGE_IN_ARTICLE"

SIGNATURE_MODE: "none"
SIGNATURE_VALUE: "none"

RELATED_LINK_MODE: "none"
RELATED_LINK_COUNT: "0"

THEME_COLOR: "rgb(248, 57, 41)"

CSS_TEMPLATE_PATH: "99_SYSTEM/Templates/公众号自定义样式.md"

UPLOAD_CAPABILITY: "auto-detect"

TMP_PREFIX: "wechat-upload"

# ─── 品牌计数器 ──────────────────────────────────────────────
# 以某已知日期为基准，之后每天 +1 自动递增
ARTICLE_BASE_NUMBER: 529
ARTICLE_BASE_DATE: "2026-05-05"   # 该日发表第 529 篇

DAILY_STREAK_BASE: 449
DAILY_STREAK_DATE: "2026-05-05"   # 该日为日更第 449 天
DAILY_STREAK_TARGET: 1200

# ─── 往期回顾 ────────────────────────────────────────────────
PREVIOUS_ARTICLES_COUNT: 3
PUBLISHED_ARTICLES_DIR: "02_AREAS/个人成长/已发表/"
# 从该目录中找最近 N 篇已发表文章（frontmatter published 最新），取其 source 字段作为链接

# ─── 固定素材 URL（微信 CDN，无需重复上传）──────────────────
END_IMAGE_URL: "https://mmbiz.qpic.cn/mmbiz_jpg/IwEs7jAvuX4BwlEECuqMgtE0lU0d7ic0IjwObNrRCgiazXh1SWfD6tL8V5KiaCriaWfico9dGlLV0UFumDyic94zyibkw/640?wx_fmt=jpeg"
QR_CODE_URL: "https://mmbiz.qpic.cn/sz_mmbiz_png/PaocencFaMDZmt1KzSe9B9D4djsVTTJ4aaALUxqxQmkjvQAHdviaWjnmLCgQbibryluA0iaMGAEpF8aYibhqhYmjtb2XfkWTpmoZKylQ5ibrPDNM/640?wx_fmt=png"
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
3. 确认密钥读取方式可用（keyring → Python keyring 可运行）。
4. 确认文章来源可读取。
5. 封面图：`first-image` 模式下从正文提取第一张图片；无图则停止询问。
6. 创建唯一临时目录，避免覆盖旧预览文件。

## Normalize Article Source

在排版前，先把所有来源统一整理成以下字段：

```yaml
title:          # H1 或 frontmatter aliases[0]
digest:         # frontmatter 导读段，压缩到 54 字以内（API 截断上限 53 字节）
author:         # AUTHOR_NAME
body_markdown:  # 去掉 frontmatter 和 wikilinks 后的纯正文 Markdown
cover_url:      # 正文第一张图片 URL（本地或远程）
inline_images:  # 正文中所有图片（本地路径 → 需上传；远程 URL → 直接使用）
article_tags:   # frontmatter tags 列表，第一个 tag 将作为合集建议
publish_date:   # frontmatter published 或今天日期
existing_draft_media_id:  # 仅更新旧草稿时使用
```

规则：

- `title`：优先 frontmatter `aliases[0]`；否则第一个 H1；否则文件名。
- `digest`：优先 frontmatter 中 `**导读：**` 段落内容；否则第一段正文，截断到 54 字。
- `body_markdown`：去掉 frontmatter YAML 块、`![[...]]` 嵌入转为标准图片格式、`[[xxx]]` 替换为纯文字。**同时剥掉正文开头的 `**导读：**` 段落**——导读只在区块 3 灰底卡片中渲染，正文不重复。
- `publish_date`：用于计算文章编号和日更天数。如 frontmatter `published` 为空，使用今日日期。
- **长图标记**：正文图片中，高度明显大于宽度的截图（如手机截图、对话截图、网页长截图）标记为 `long`，在区块 5 中使用滚动容器渲染（见 WeChat HTML Style）。Unsplash 风景/人物图标记为 `normal`。
- **日期行**：若文章末尾有 `（YYYY年M月D日记录，YYYY年M月D日整理）` 格式的文本，提取后放入区块 6（END 图片前），不在正文中重复渲染。
- **所有图片圆角化**：正文中所有 `<img>` 统一加 `border-radius:6px`（封面、正文插图、END 图、二维码均适用）。

## Dynamic Field Calculation

每次排版前，根据 `publish_date` 自动计算以下值：

```python
from datetime import date

base_date = date.fromisoformat(ARTICLE_BASE_DATE)      # 2026-05-05
publish_date = date.fromisoformat(publish_date_str)

article_num = ARTICLE_BASE_NUMBER + (publish_date - base_date).days
day_streak   = DAILY_STREAK_BASE  + (publish_date - base_date).days

# 字数（中文按字符数，英文按空格分词）
word_count = len([c for c in body_text if not c.isspace()])
read_min   = max(1, round(word_count / 500))   # 500字/分钟
```

这些值用于填充固定版式中的占位符：`{ARTICLE_NUM}`、`{DAY_STREAK}`、`{WORD_COUNT}`、`{READ_MIN}`。

## Fixed Article Template

完整文章由以下 10 个区块按顺序拼接，**每个区块内容固定，不得省略或调换顺序**：

---

### 区块 1：引导关注横栏

```html
<section style="margin:0 0 20px;padding:10px 16px;background:#fff;border:1px solid #111;border-radius:6px;text-align:center;">
  <span style="color:#1a6ae8;font-size:15px;font-weight:700;letter-spacing:1px;">这是大橙小原的第</span><strong style="color:#1a6ae8;font-size:20px;margin:0 3px;">{ARTICLE_NUM}</strong><span style="color:#1a6ae8;font-size:15px;font-weight:700;letter-spacing:1px;">篇原创文章，欢迎点赞与关注！</span>
</section>
```

---

### 区块 2：封面图

直接使用正文第一张图片。图片已在「Images」章节中上传为微信 CDN URL 后，替换此处 src。

```html
<img src="{COVER_WX_URL}" style="border-radius:6px;display:block;margin:0 auto 6px;max-width:100%;object-fit:contain;">
<p style="margin:0 0 20px;font-size:12px;color:#aaa;text-align:center;">{COVER_CAPTION}</p>
```

`COVER_CAPTION` 取自图片 alt 文字中 `Photo by ... on Unsplash` 部分；无则留空。

---

### 区块 3：作者介绍 + 导读（灰色背景卡片）

```html
<section style="margin:0 0 12px;padding:14px 16px;background:#F5F5F5;border-radius:10px;">
  <p style="margin:0 0 10px;font-size:13px;color:#888;line-height:1.75;">你好哇，我是徐泽全，在践行"早冥读写跑"的路上。关注我，一起努力，遇见更好的自己，成为孩子的榜样。</p>
  <p style="margin:0;font-size:15px;color:#353535;line-height:1.8;"><strong style="color:rgb(248,57,41);">导读：</strong>{DIGEST}</p>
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

### 区块 6：日期行 + END 图片

若文章末尾有 `（YYYY年M月D日记录，YYYY年M月D日整理）` 格式的日期行，在 END 图片前以灰色小字展示。若文章无此行则跳过。

```html
<p style="margin:24px 0 8px;font-size:13px;color:#aaa;text-align:center;">（{记录日期}记录，{整理日期}整理）</p>
<img src="https://mmbiz.qpic.cn/mmbiz_jpg/IwEs7jAvuX4BwlEECuqMgtE0lU0d7ic0IjwObNrRCgiazXh1SWfD6tL8V5KiaCriaWfico9dGlLV0UFumDyic94zyibkw/640?wx_fmt=jpeg" style="width:100%;display:block;margin:0 auto;border-radius:6px;">
```

---

### 区块 7：个人介绍

```html
<section style="margin:20px 0;padding:16px;background:#FAFAFA;border-radius:8px;border:1px solid #EFEFEF;">
  <p style="margin:0 0 10px;font-size:15px;font-weight:700;color:#111;line-height:1.6;">【个人介绍】</p>
  <p style="margin:0 0 14px;font-size:14px;color:#353535;line-height:1.8;">徐泽全，一个专注于个人成长与家庭教育的90后职场宝爸，十余年计算机从业经验，喜欢阅读，写作，育儿。希望链接到优秀的你，交流学习，终身成长!</p>
  <p style="margin:0 0 8px;font-size:15px;font-weight:700;color:#111;line-height:1.6;">【我能提供】</p>
  <p style="margin:0 0 5px;font-size:14px;color:#353535;line-height:1.75;">1. 微咨询：医疗信息化行业现状、好的家庭教育建设方案；</p>
  <p style="margin:0 0 5px;font-size:14px;color:#353535;line-height:1.75;">2. 技能类：AI效率工具、新媒体运营、短视频剪辑；</p>
  <p style="margin:0;font-size:14px;color:#353535;line-height:1.75;">3. 社群类：读书写作及家庭教育陪伴社群。</p>
</section>
```

---

### 区块 8：二维码

```html
<section style="text-align:center;margin:20px 0;">
  <img src="https://mmbiz.qpic.cn/sz_mmbiz_png/PaocencFaMDZmt1KzSe9B9D4djsVTTJ4aaALUxqxQmkjvQAHdviaWjnmLCgQbibryluA0iaMGAEpF8aYibhqhYmjtb2XfkWTpmoZKylQ5ibrPDNM/640?wx_fmt=png" style="width:200px;height:200px;display:block;margin:0 auto 8px;border-radius:6px;">
  <p style="margin:0;font-size:13px;color:#888;">— 长按或扫一扫，加我好友 —</p>
</section>
```

---

### 区块 9：往期回顾

从 `PUBLISHED_ARTICLES_DIR` 中选取与当前文章**主题最相近**的 `PREVIOUS_ARTICLES_COUNT` 篇（排除当前文章），取其 `source` 字段作为链接、`aliases[0]` 或文件名作为标题。

**选取策略**：根据当前文章的 tags 和正文关键词，在已发表文章中进行主题匹配（关键词命中数排序），优先选主题相近的文章，而非按发布时间倒序取最新。

若某篇 `source` 为空，在预览中标注 `⚠️ 链接待填` 并在上传前停止，要求用户补充。

```html
<section style="margin:20px 0;">
  <p style="margin:0 0 12px;padding-left:10px;border-left:4px solid rgb(248,57,41);font-size:16px;font-weight:700;color:#111;">往期回顾</p>
  <p style="margin:0 0 8px;font-size:14px;line-height:1.75;"><a href="{URL_1}" style="color:rgb(248,57,41);text-decoration:none;border-bottom:1px solid rgba(248,57,41,0.4);">{TITLE_1}</a></p>
  <p style="margin:0 0 8px;font-size:14px;line-height:1.75;"><a href="{URL_2}" style="color:rgb(248,57,41);text-decoration:none;border-bottom:1px solid rgba(248,57,41,0.4);">{TITLE_2}</a></p>
  <p style="margin:0;font-size:14px;line-height:1.75;"><a href="{URL_3}" style="color:rgb(248,57,41);text-decoration:none;border-bottom:1px solid rgba(248,57,41,0.4);">{TITLE_3}</a></p>
</section>
```

---

### 区块 10：版权说明 + 日更计数

```html
<section style="margin:20px 0 0;padding:16px 0 0;border-top:1px solid #EBEBEB;">
  <p style="margin:0 0 4px;font-size:13px;color:#aaa;line-height:1.75;">个人转载内容至朋友圈和群聊天，无需特别申请版权许可。</p>
  <p style="margin:0 0 16px;font-size:13px;color:#aaa;line-height:1.75;">用心记录 美好生活 &nbsp;·&nbsp; Life is so short...</p>
  <p style="margin:0 0 4px;font-size:13px;color:#888;">今天是公众号日更第 <strong style="color:rgb(248,57,41);">{DAY_STREAK}</strong>/{STREAK_TARGET} 天</p>
  <p style="margin:0 0 4px;font-size:13px;color:#888;">今天是晚 10 点半睡觉，</p>
  <p style="margin:0;font-size:13px;color:#888;">5点半 早冥读写跑 第 <strong style="color:rgb(248,57,41);">{DAY_STREAK}</strong>/{STREAK_TARGET} 天</p>
</section>
```

---

## WeChat HTML Style

正文（区块 5）遵循以下规则：

- 优先使用 `section`、`p`、`span`、`strong`、`a`、`img`、`blockquote`、`h2`
- 不依赖复杂 `flex`、`grid`、外部 CSS 文件或 JavaScript
- 所有样式写成行内 style
- 正文字号 16px，行高 1.75，颜色 #353535
- **段落间距**：`margin:1.2em 0`（约一行高，段与段之间有明显呼吸感）
- **H2 段前距**：`margin:40px 10px 10px 0`（标题前留出约一行空白，视觉分节清晰）
- **左右内边距**：正文 `p`、`h2` 统一加 `padding:0 16px`。**图片用 `<section style="padding:0 16px">` 容器包 `<img>` 实现对齐**，img 本身不加 padding——图片上的 padding 会在内部撑出白色空白，遮挡 `border-radius` 圆角效果

**H2 标题**（正文各节）：

```html
<h2 style="text-align:left;margin:40px 10px 10px 0;font-size:18px;font-weight:700;color:#222;padding-left:10px;padding-right:16px;border-left:5px solid rgb(248,57,41);">标题</h2>
```

**正文段落**：

```html
<p style="line-height:1.75;margin:1.2em 0;font-size:16px;color:#353535;padding:0 16px;">文字</p>
```

**正文图片——普通**（横版图、风景图等）：

用 `<section>` 容器包 `<img>`，容器加 `padding:0 16px` 实现与正文对齐，`<img>` 本身只加 `border-radius` 实现圆角，不加 padding。

```html
<section style="padding:0 16px;">
<img src="{WX_URL}" style="border-radius:6px;display:block;margin:20px auto;max-width:100%;object-fit:contain;">
<p style="line-height:1.6;margin:4px auto 20px;font-size:12px;color:#888;text-align:center;">Photo by ... on Unsplash</p>
</section>
```

**正文图片——长图滚动容器**（手机截图、对话截图、网页长截图等高度明显大于宽度的图片）：

四层嵌套结构。关键：`height` + `overflow:hidden scroll` 放在**中间 `<section>`** 上（不是 `<img>` 上），`display:inline-block`。外层 section 为 border 容器，内层 img 只设 `width:100%`。

```html
<section style="margin:0;padding:10px;display:block;max-width:100%;text-align:center;border:1px solid rgb(240,240,240);">
<section style="margin:0;padding:0;display:inline-block;max-width:100%;">
<section style="margin:0;padding:0;display:inline-block;max-width:100%;overflow:hidden scroll;height:344px;">
<img src="{WX_URL}" style="margin:0;padding:0;display:block;max-width:100%;border-radius:6px;">
</section>
</section>
</section>
<p style="margin:4px 0 0;font-size:12px;color:#888;text-align:center;">{IMAGE_CAPTION}</p>
<p style="margin:0;font-size:12px;color:#999;text-align:center;">👇 上下滑动查看完整图片</p>
```

> `height` 可根据图片比例调整（200-344px）。height 必须在 section 上，放在 img 上会被 WeChat 忽略导致容器撑满。图片描述/说明放在滚动容器之后、"上下滑动"提示之前。

**引用块**：

```html
<section style="margin:24px 0;padding:14px 16px;background:#F6F6F6;border-left:4px solid rgb(248,57,41);border-radius:8px;color:#353535;line-height:1.75;font-size:15px;">内容</section>
```

**加粗**：`color:rgb(248,57,41);font-weight:700`

**注意**：正文第一张图片作为封面（区块 2），在正文中**不重复渲染**。

**所有图片圆角化**：全文所有 `<img>` 标签统一添加 `border-radius:6px`，包括封面图、正文插图、END 图片、二维码，保持视觉风格一致。

## Images

处理图片时遵循：

- 远程 URL（Unsplash 等）：直接上传到微信 `uploadimg` 接口，拿到微信 CDN URL 后替换。
- 本地图片：先读取文件再上传。
- 封面图：使用 `add_material` 接口上传为永久素材，保存 `media_id`。
- 正文图片：使用 `uploadimg` 接口，返回 URL 直接用于 content HTML。
- 上传失败立即停止，告知哪张图片失败。
- 记录 原始URL → 微信URL 映射，更新草稿时只上传新增图片。
- **构建草稿前必须验证**：content HTML 中所有 `<img src>` 必须指向 `mmbiz.qpic.cn`，任何 `unsplash.com` 或其他外部域名都会导致图片不显示。逐个检查，未上传的立即补传。

## Preview First

正式上传前必须生成可在浏览器打开的预览 HTML，包含完整 10 个区块。

预览中用彩色边框标注动态填充字段（ARTICLE_NUM、DAY_STREAK 等），方便用户核查。

往期回顾中若有 `source` 为空的文章，以 `⚠️ 链接待填` 红色标注。

预览后停止并询问：

`排版预览已完成，请确认是否上传到公众号草稿？`

用户确认前不得调用创建草稿或更新草稿接口。

## Content Integrity Rules

预览内容和最终上传内容必须是同一份完整正文，严禁截断。

- 构建草稿 payload 时，把完整 `content` 写入临时 JSON 文件，用 `curl --data-binary @file` 或 Python `json` 模块上传。
- **必须使用 `ensure_ascii=False`**：Python `json.dumps(payload, ensure_ascii=False)` 序列化后，用 `data=payload_json.encode('utf-8')` + `Content-Type: application/json; charset=utf-8` 发送。**严禁**用 `requests.post(url, json=payload)` —— 它内部默认 `ensure_ascii=True`，会把所有中文转成 `\uXXXX`。
- 预览 HTML 生成后记录正文字符数和 MD5；上传前再计算一次，两者必须一致。
- 检查正文开头、中部、结尾各一个锚点片段都存在于 payload `content` 中。
- 不得把长 HTML 手写进一行 `curl -d`。

## Upload Workflow

若当前环境可调用微信公众号 API：

1. 读取 AppID / AppSecret。
2. 获取 access token。
3. 扫描正文所有图片（本地 + 远程）并上传，拿到微信 CDN URL。webp 格式需先用 Pillow 转为 JPG。
4. 从 `PUBLISHED_ARTICLES_DIR` 读取最近 3 篇已发表文章的 `source` 字段，组装往期回顾。
5. 计算 article_num、day_streak、word_count、read_min。
6. 按 10 个区块顺序拼装完整 HTML。
7. **Title / Digest 截断**：检查 title（≤34 字节）和 digest（≤53 字节），超限则自动截断并记录。
8. 生成预览 HTML 并等待用户确认。
9. 用户确认后构建 draft payload 文件（不含 `author` 字段），执行 Content Integrity Rules。
10. 若用户提供 `existing_draft_media_id`，调用更新草稿；否则新建草稿。
11. 输出草稿结果，含截断提醒和后台手动操作清单。

## Draft Payload Rules

构建草稿时准备：

```yaml
title:                  # 文章标题（自动截断，见下方字节限制）
digest:                 # 摘要（自动截断，见下方字节限制）
content:                # 完整 10 区块 HTML
thumb_media_id:         # 封面图永久素材 media_id
need_open_comment: 1    # 开评论
only_fans_can_comment: 0
```

规则：

- **`author` 字段可选**：传 `'author': '徐泽全'`，已验证可用。
- `content` 必须是完整 HTML，不是 Markdown。
- `content` 来自完整预览正文，不得截断。
- 评论默认开启（`need_open_comment: 1`）。
- **原创声明、赞赏、合集（tags 第一个）、创作来源（个人观点仅供参考）**：微信 API 不支持自动设置，上传后在后台手动操作。skill 在成功输出中统一提醒：「请到后台手动勾选：✅ 原创 ✅ 赞赏 ✅ 合集={tags[0]} ✅ 创作来源=个人观点仅供参考」。

### Title / Digest 截断规则

title 和 digest 字段 **不预先截断**，直接使用用户提供的完整文本。

保留 `truncate_to_bytes` 函数作为 fallback：如果 API 返回 errcode 45003 / 45110 且错误信息指向 title 或 digest 超长，再用该函数截断后重试。

| 字段 | 已验证可用长度 | 截断策略 |
|------|-------------|---------|
| `title` | ≥33 个中文字符（99 字节） | 仅在 API 报错时按字节截断，末尾不加省略号 |
| `digest` | ≥25 个中文字符（75 字节） | 同上 |

> 截断后在输出结果中注明原始文本和截断后文本，提醒用户到后台修改为完整版。

## Error Handling

遇到以下情况必须停止：

- 密钥为空、缺失或读取失败
- access token 获取失败
- 封面图缺失或上传失败
- 正文为空
- 图片上传失败
- 往期回顾中有 `source` 为空的文章（在预览中标注后等待用户补充，不上传）
- 微信 API 返回非 0 `errcode`
- 用户未确认上传
- 正文字符数 / MD5 与预览不一致

停止时输出：失败步骤、已完成步骤、用户需补充什么、是否可从预览继续。

## Output Format

### 已上传或已更新草稿

```markdown
## 公众号草稿已生成

- 公众号：大橙小原
- 标题：{API 中使用的标题}（若截断，注明原始标题）
- 摘要：{API 中使用的摘要}（若截断，注明原始摘要）
- 第 {ARTICLE_NUM} 篇原创 · 日更第 {DAY_STREAK}/{STREAK_TARGET} 天
- 操作：新建草稿 / 更新草稿
- draft media_id：...
- 预览文件：...
- 图片处理：封面 1 张 + 正文 N 张（其中长图 X 张），全部上传成功

请到公众号后台手动操作：
1. ⚠️ 修改标题和摘要为完整版：'{完整标题}'，'{完整摘要}'（如有截断）
2. ✅ 原创声明、开赞赏、合集 = {tags[0]}、创作来源

发布后请说「发布：{文件名}」，我将自动执行归档流程。
```

## Quality Checklist

上传前检查：

- [ ] 标题、摘要、作者正确
- [ ] article_num 和 day_streak 计算正确
- [ ] 10 个区块全部存在，顺序正确
- [ ] 封面图已上传为永久素材
- [ ] 正文无本地图片路径，全部替换为微信 CDN URL
- [ ] 往期回顾 3 篇链接均为真实 mp.weixin.qq.com 链接
- [ ] END 图片、QR 码、个人介绍使用配置中固定 URL
- [ ] draft payload 使用完整正文，字符数 / MD5 已核对
- [ ] 已生成预览，用户已明确确认
- [ ] 未输出 AppSecret 或 access token

## One Sentence Principle

按固定 10 区块模板拼装完整文章，动态字段自动计算，标题摘要超长自动截断，预览确认后再上传；配置缺失就停，密钥不进文件，不能上传就不要假装上传。

---

## Post-Upload：发文归档流程

草稿上传成功后，用户在公众号后台完成发布。当用户说「发布：[文件名]」「确认发布」时，按以下顺序执行归档：

### 步骤 1：移动文件到已发表

将文章从 `02_AREAS/个人成长/已整理/` 移动到 `02_AREAS/个人成长/已发表/`。

文件名前缀改为**发表日期**（不是创建日期）。例如：
- 整理时：`2026_05_06_战友问我Codex能不能批量生图.md`
- 发表后：`2026-05-09_战友问我Codex能不能批量生图.md`（假设 5/9 发表）

### 步骤 2：更新 frontmatter

```yaml
status: 已发表
published: "2026-05-09"          # 实际发表日期
published_date: "2026-05-09"     # 同上
source: ""                       # 清空（发表后由同步脚本填入公众号链接）
wiki: true
wiki_summary: "核心洞察一句话摘要（15-30字）"
```

> `source` 字段留空，后续由公众号链接同步脚本自动填入 `https://mp.weixin.qq.com/s/...`。

### 步骤 3：归档原始 voicenote

在 `00_INBOX/想法/voicenotes/` 找到对应原始文件，更新其 frontmatter：

```yaml
status: 已整理
organized: "2026-05-09"
tags: [voicenotes, archive]
```

不移动文件，只追加标签。

### 步骤 4：勾选每日习惯

- 文件：`02_AREAS/个人成长/每日习惯.md`
- 找到 `- [ ] 日更公众号：写作或整理一篇想法 🔺 🔁 every day 📅 XXXX-XX-XX` 行
- 改为 `- [x] 日更公众号：写作或整理一篇想法 🔺 🔁 every day 📅 当天日期 ✅ 当天日期`
- 在该行上方插入新的待办：`- [ ] 日更公众号：写作或整理一篇想法 🔺 🔁 every day 📅 当天日期`

### 步骤 5：创建素材卡

在 `02_AREAS/写作/素材库/` 创建素材卡，记录本文的核心素材和可复用观点。

### 步骤 6：OS 同步（可选）

如果文章中包含新概念或成长观察，调用 `os-sync` skill 沉淀到个人操作系统。
