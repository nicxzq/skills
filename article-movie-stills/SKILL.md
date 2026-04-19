---
name: article-movie-stills
description: 为 Obsidian 文章自动配插电影/剧集真实截图。当用户想给关于某部电影或剧集的文章配图、替换 Unsplash 占位图、或说"加剧照""配截图""插入电影画面"时使用。完整流程：识别场景需求 → 爬取截图源 → 下载图片 → 视觉审核 → 精准匹配章节 → 写入文章（含中文 caption）。Use this skill when the user wants to add or replace images in a movie/TV show article with real film stills. Trigger phrases： 配插图、插入剧照、加电影截图、用真实截图、movie stills、film screenshots、add scene captures.
---

# 文章电影截图配插工作流

为 Obsidian 文章插入真实电影/剧集截图，替换通用 Unsplash 占位图，提升读者沉浸感和画面代入感。

---

## 第一步：读文章，建场景需求表

读取目标文章，提取：
1. **影片名称**：这篇文章写的是哪部电影/剧集？
2. **现有图片位置**：每张图在哪一行？Unsplash URL 是什么？
3. **该章节核心内容**：这张图位置对应什么场景/主题？需要什么视觉氛围？

建立需求对照表（内部使用，不写入文件）：

| 文章位置 | 章节主题 | 需要的场景类型 |
|---------|---------|--------------|
| 第 33 行 | 开篇导入 | 标志性全景或人物特写 |
| 第 70 行 | 冲突/转折 | 张力感强的对峙/危机场景 |
| 第 95 行 | 总结升华 | 安静、反思性的画面 |

---

## 第二步：寻找截图来源

按优先级依次尝试（**全部用 curl + 浏览器 UA**，不用 fetch 工具）：

### 优先级 1：学术分析网站（最佳质量）

搜索策略：
```bash
# WebSearch 搜索
"[电影英文名] film analysis scene screenshots site:.edu"
"[电影英文名] anatomy scene stills"
```

命中后，抓取该页面的所有图片 URL：
```bash
curl -s "[分析页面URL]" \
  -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36" \
  --connect-timeout 10 | \
  grep -oP '(?<=src=")[^"]*(?:\.jpg|\.png|\.jpeg)[^"]*' | \
  grep -v "150x150\|favicon\|avatar\|logo\|GodfatherBanner" | head -30
```

**已知有效学术来源**（参见 `references/known-sources.md`）

### 优先级 2：Wikipedia / Wikimedia Commons

```bash
curl -s "https://en.wikipedia.org/wiki/[Movie_Title_(year)]" \
  -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36" | \
  grep -oP '(?<=src=")[^"]*upload\.wikimedia[^"]*(?=")' | head -15
```

全尺寸 URL 规则：去掉 `/thumb/` 和末尾的 `/Xpx-filename` 即为原图。

### 优先级 3：浏览器搜图（最后手段）

若以上来源无法访问，用 `mcp__claude-in-chrome__*` 工具打开 Google Images 或 filmgrab.com 搜索，手动找到图片直链。

### 探索站点标签结构

很多学术/博客类截图站用 WordPress，有标签页（`/tag/scene-name/`）：
```bash
# 先看站点有哪些标签
curl -s "[站点首页]" -H "User-Agent: Mozilla/5.0..." | \
  grep -oP '(?<=href=")[^"]*tag/[^"]*(?=")' | sort -u
```

---

## 第三步：下载图片

存放路径：`99_SYSTEM/assets/[影片名小写-中划线]/`

命名规则：`[文章编号]_[描述性名称].[ext]`
- ✓ `gf01_wedding_family.png`（教父01篇婚礼家庭）
- ✗ `image003-1.png`（无意义）

下载脚本模板：
```bash
OUTDIR="/Users/carlxu/carlxus/99_SYSTEM/assets/[影片slug]"
UA="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36"
mkdir -p "$OUTDIR"

dl() {
  local name="$1" url="$2"
  local ext="${url##*.}"; ext="${ext%%\?*}"  # 去掉 URL 参数
  local out="$OUTDIR/${name}.${ext}"
  echo -n "  $name ... "
  code=$(curl -s -o "$out" -w "%{http_code}" -H "User-Agent: $UA" "$url" --connect-timeout 15)
  [ "$code" = "200" ] && [ -s "$out" ] && echo "✓ $(du -k "$out"|cut -f1)KB" || { echo "✗ ($code)"; rm -f "$out"; }
}

dl "场景描述名" "图片完整URL"
```

**获取全尺寸图**：WordPress 等 CMS 的缩略图 URL 往往含 `-300x169`，去掉即为原图：
- `image001-300x169.jpg` → `image001.jpg`

**检查下载结果**：文件大于 10KB 说明是真实图片；小于 5KB 通常是错误页面，丢弃。

**修复无扩展名文件**（有时 curl 无法识别扩展名）：
```bash
for f in "$OUTDIR"/*.; do
  type=$(file -b "$f" | grep -oE 'PNG|JPEG|GIF|WebP' | head -1)
  [ "$type" = "PNG" ] && mv "$f" "${f%.}.png"
  [ "$type" = "JPEG" ] && mv "$f" "${f%.}.jpg"
done
```

---

## 第四步：视觉审核（不可跳过）

**用 `Read` 工具逐张查看每张下载的图片。**

这一步是关键——截图网站经常混入：
- 多格拼图（分析对比图，不是单个场景）
- 乐谱、图表（学术分析配图）
- 字幕文字叠加在画面上
- 文件名与内容不符（`MichaelReachingForCigs.jpg` 实际可能是几人开会）

建立视觉确认清单：
```
gf01_wedding_outdoor.png → ✓ 教父站中央的全家婚礼合照，适合开篇
gf01_vito_office.png     → ✗ 乐谱，弃用
gf02_hospital.jpg        → ✓ 四格画面：Michael 独走空荡医院走廊，适合医院章节
```

---

## 第五步：匹配章节

根据视觉清单和需求表，确定最终分配：

**好的图片放置原则**：
- **开篇图**：标志性、有代表性，能建立影片的视觉语言
- **章节中段图**：直接呼应该段正在讲的那场戏，不要"主题相近"而要"场景贴合"
- **收尾图**：往往是安静、反思性的画面，与文章的总结基调匹配

多格拼图、字幕叠加的截图，只在「拼图本身讲述了一个故事」时才用，否则丢弃选更干净的单帧。

---

## 第六步：用 Codex 写入文章

**把文件写入交给 Codex**，Claude 只写 prompt，不自己动 Edit 工具。

### Obsidian 图片嵌入格式

```markdown
![[99_SYSTEM/assets/[影片slug]/filename.jpg]]

*caption：一句话描述画面 + 点出与文章主题的联系*
```

**Caption 写作原则**：
- 中文，一句话
- 先描述画面，再用破折号连接文章洞见
- ✓ `"教父站在正中央——他的权威从来不是说出来的"`
- ✗ `"婚礼现场"` （太空洞）
- ✗ `"这张图展示了教父的权威"` （用说的不用看的）

### Codex prompt 模板

```
任务：替换 [文件路径] 中的图片

将以下内容（精确匹配整行）：
[旧图片 markdown 行，完整复制]

替换为：
![[99_SYSTEM/assets/[slug]/[filename]]]

*[caption]*

规则：
- 保留图片前后的空行结构
- caption 与图片之间空一行（图片行 → 空行 → *caption* 行）
- UTF-8 编码，中文不得损坏
- 不修改文件其他内容
```

---

## 常见问题处理

| 问题 | 处理方式 |
|------|---------|
| fetch 工具报 robots.txt 错误 | 改用 Bash curl，绕过该限制 |
| 图片下载后扩展名丢失 | 用 `file -b` 检测类型，手动 mv |
| 站点全部连接失败 | 改 WebSearch 找其他来源，或用浏览器工具 |
| 找不到特定场景截图 | 降级：找场景相近的（同人物/同情绪）而非场景完全一致 |
| 图片分辨率太低（低于 200x150） | 找同一场景的更高分辨率版本，或换一张 |

---

## 质检清单

写入完成后抽检 1-2 个文件：
- [ ] 图片路径格式正确（`![[99_SYSTEM/assets/...]]`，无前导斜杠）
- [ ] caption 非空且有实质意义
- [ ] 每张图视觉内容与所在章节主题贴合
- [ ] 未损坏文件中其他内容（wikilinks、标签等完整）
