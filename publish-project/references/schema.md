# projects.json 字段 Schema

项目数据文件：`99_SYSTEM/scripts/wiki/data/projects.json`

```json
{
  "consulting": [ ProjectEntry ],   // 咨询/研究项目（对外委托/合作）
  "personal":   [ ProjectEntry ]    // 个人自建项目
}
```

---

## ProjectEntry 字段说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `status` | string | ✅ | `咨询中` / `在维护` / `探索中` / `完成` / `暂停` / `已废` |
| `year` | string | ✅ | 如 `"2026"` 或 `"2024 — now"` |
| `name` | string | ✅ | 中文显示名，出现在标题 h3 |
| `en` | string | ✅ | 英文副标题，h3 旁边斜体小字 |
| `one_liner` | string | ✅ | 15-30字，砖红色斜体，是读者第一眼看到的句子 |
| `desc` | string | ✅ | 2-3句，正文色，描述做了什么、学到什么 |
| `stack` | string[] | ✅ | 技术/领域标签，等宽字体渲染 |
| `primary` | boolean | ⬜ | `true` = 标 ★、砖红边框高亮；咨询项目通常为 true |
| `report_src` | string | ⬜ | vault 相对路径，如 `01_PROJECTS/工作/xxx/报告.html` |
| `report_slug` | string | ⬜ | URL slug，全局唯一，如 `health-exam-consulting-2026` |
| `report_url` | string | ⬜ | `/reports/{slug}.html`（由 report_slug 推导，构建时复制） |
| `link` | string | ⬜ | 外部链接 URL（个人项目用）；`null` 表示无链接 |
| `link_text` | string | ⬜ | 右侧显示的链接文字，如 `wiki.carlxu.cn` |
| `metric` | string | ⬜ | 成果数字描述，如 `"1 份深度分析报告"` |

---

## 规则

1. `consulting` 项目必须有 `report_src` + `report_slug`（构建时自动复制报告）
2. `personal` 项目通常用 `link` + `link_text`（外链到实际作品）
3. `report_slug` 在整个 JSON 中唯一，格式：`[主题]-[年份]`（kebab-case，纯 ASCII）
4. `status` 决定在页面中的分组和颜色：
   - 咨询中 → `#5c7a5e`（forest 绿）
   - 在维护 → `#b8553a`（brick 砖红）
   - 探索中 → `#c79c4b`（ochre 赭黄）
   - 完成 → `#5c7a5e`（forest 绿）
   - 暂停 → `#8a7a60`（muted 棕灰）
   - 已废 → `#bfb094`（faint 浅棕）

---

## 示例：新增咨询项目

```json
{
  "status": "咨询中",
  "year": "2026",
  "name": "某医院 HIS 采购决策咨询",
  "en": "HIS Procurement Advisory",
  "one_liner": "从需求分析、供应商评估到合同谈判策略，提供全流程决策支持。",
  "desc": "基于十年医疗信息化从业经验，为客户梳理国内主流 HIS 厂商优劣势，建立评估矩阵，形成可落地的采购建议报告。",
  "stack": ["HIS评估", "需求分析", "医疗信息化"],
  "report_src": "01_PROJECTS/工作/xxx医院HIS咨询/HIS采购评估报告.html",
  "report_slug": "his-procurement-2026",
  "report_url": "/reports/his-procurement-2026.html",
  "metric": "1 份采购建议报告",
  "primary": true
}
```
