---
name: wiki-automate
description: Use when wikifying non-private carlxus vault content, running wiki builds, or deploying to carlxu.wiki. 
Triggers: wiki化、wiki scan、wiki build、构建wiki、部署wiki、wiki deploy、全量wiki化.
---

# Wiki 自动化

基于 Karpathy 理念：**不只是打标签，而是把新内容整合进已有知识结构**，让知识复利增长。

## 触发词

| 用户说 | 执行 |
|--------|------|
| `wiki化` / `wiki scan` | Phase 1：扫描候选，展示清单，等确认 |
| `wiki build` / `构建wiki` | Phase 3：本地构建验证 |
| `部署wiki` / `wiki deploy` | Phase 3 + 4：构建 + 提交 + 推送 |
| `全量wiki化` | Phase 1 → 2 → 3 → 4 完整链路 |

---

## 执行链路

**Phase 1 扫描** → 候选清单 → 用户确认 → **Phase 2 Karpathy 整合**（详见 `references/integration-guide.md`）→ **Phase 3 构建** → **Phase 4 部署**

### Phase 1：扫描

| 来源 | 路径 | 条件 |
|------|------|------|
| 已发表文章 | `02_AREAS/个人成长/已发表/` | `status: 已发表` 且无 `wiki: true` |
| 高价值概念 | `02_AREAS/个人操作系统/概念表/` | 无 `wiki: true`，重要性 ≥ ⭐⭐⭐⭐ |
| 高价值流程 | `02_AREAS/个人操作系统/流程表/` | 无 `wiki: true`，适用场景明确 |

**绝对排除**：`journals/`、`工作/`、`01_PROJECTS/`、`00_INBOX/`、`已整理/`（未发布稿）

扫描完成后**必须展示候选清单，等用户明确确认后**才进入 Phase 2。

### Phase 3：构建

```bash
cd "G:\carlxus\carlxus"
npm run build
# 仅用缓存（不调 DeepLX API）：DEEPLX_MODE=cache-only npm run build
```

构建失败 → 停止，分析报错，修复后重试，不进入 Phase 4。

### Phase 4：部署

```bash
git add 05_WIKI/ "02_AREAS/个人成长/已发表/" "02_AREAS/个人操作系统/概念表/" "02_AREAS/个人操作系统/流程表/"
git commit -m "wiki: mark [N] articles + [M] concepts"
git push origin main
# → GitHub Actions → Vercel → carlxu.wiki（约 2-3 分钟）
```

---

## 隐私门禁

每个候选文件必须全部通过才可标记：

- 不含他人姓名、工作单位等可识别私人信息
- 不含金额、密码、账号等敏感数据
- 文章已在公众号正式发表（默认通过）
- 概念是通用方法论，非特定人际关系评价

不确定 → **跳过**，向用户说明原因。

---

## _log.md 记录

每次操作后在 `05_WIKI/_log.md` 追加：

```
| YYYY-MM-DD | MARK   | wiki化 [N] 篇文章、[M] 个概念；更新 [领域] 领域页 |
| YYYY-MM-DD | BUILD  | 构建成功 / 失败：[原因] |
| YYYY-MM-DD | DEPLOY | 推送 main，触发 CI/CD |
```
