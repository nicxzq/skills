# 已知有效的电影截图来源

## 学术分析站点

| 站点 | 特点 | 标签结构 | 实测状态 |
|------|------|---------|---------|
| `theseventies.berkeley.edu/godfather/` | UC Berkeley《教父》逐场分析，WordPress 站，有 `/tag/` 结构 | `/tag/hospital-scene/`, `/tag/wedding-scene/`, `/tag/vito-corleone/` 等 | ✓ 可用（2026-04） |

## Wikipedia / Wikimedia

- 入口：`https://en.wikipedia.org/wiki/[Movie_Title_(year)]`
- 图片：`https://upload.wikimedia.org/wikipedia/en/[hash]/[filename.jpg]`（去掉 `/thumb/` 得全尺寸）
- 优点：稳定、无 robots 限制
- 缺点：图片较少，主要是剧照/宣传照而非帧截图

## 搜索策略（按类型）

### 好莱坞经典电影
- 搜 `[film name] film analysis site:.edu`
- 搜 `[film name] cinematography breakdown screenshots`
- 搜 `[film name] anatomy of a scene stills`

### 华语电影/剧集
- 搜 `[片名] 截图 高清` 在百度图片
- 搜 `[片名] 剧照 场景`
- 豆瓣相册：`https://www.douban.com/subject/[id]/photos/`

### 经典剧集
- 搜 `[series name] episode [S01E01] stills analysis`
- 粉丝 Wiki 往往有按集、按场景整理的截图

## fetch 工具 vs curl

fetch 工具会先检查 robots.txt，很多站点的 robots.txt 连接超时会导致整个请求失败。
**始终优先用 Bash curl**，不用 mcp__fetch__fetch，除非明确知道目标站点 robots.txt 正常。

## 网络不可达时的降级策略

1. 先尝试 WebSearch 找到图片直链（搜 `filetype:jpg [scene description]`）
2. 再考虑用浏览器工具打开图片站点
3. 最后才考虑用 Unsplash API（`hHTG3Vrvmp6Kh5-0Kx9kF5ENl3eZAOSaFuAc9gtZ0bI`）搜索更贴近主题的配图
