# 08 技能（Skills）体系解析

项目在 `.claude/skills/` 里装了 7 个技能。技能 = 打包好的"工作手册"：AI 助手发现任务与技能描述匹配时，加载该技能的说明文档按流程执行。不是程序，是给 AI 读的操作指南（可带数据和脚本）。

## 两种角色

**主角：查资料的（1 个）**

- **ui-ux-pro-max**（3.9M）— 即本系列前几篇分析的主角。本身不产出设计，只做一件事：AI 设计时来查规则（风格/配色/字体/图表/UX 规范）。体积基本是 CSV 数据 + 检索脚本。

**干活的：出成品的（6 个）**

| 技能 | 体积 | 产出 |
|------|------|------|
| ui-styling | 5.7M | 写真实 UI 代码——shadcn/ui 组件 + Tailwind 样式（内置组件库知识） |
| design | 420K | 万能设计入口：logo 生成（接 Gemini 等 AI 画图 API）、VI 企业识别、图标、社媒图 |
| design-system | 288K | 设计 token 架构（原始→语义→组件三层）+ 组件规格文档 |
| brand | 164K | 品牌声音、视觉识别、消息框架 |
| slides | 32K | HTML 演示文稿（Chart.js + 设计 token） |
| banner-design | 16K | 横幅：社媒广告、网站 hero、印刷物料（22 种风格） |

## 协作流水线

```
brand        → 定品牌声音和视觉基调
design       → 生成 logo 和视觉资产
ui-ux-pro-max → 查规则：这类产品该用什么风格/配色/字体
design-system → 把选择落成 token 体系
ui-styling   → 写出真实可跑的组件代码
slides/banner → 配套展示和营销物料
```

**ui-ux-pro-max 是"大脑"（决策查表），其余是"手脚"（实际产出）**——其他技能设计前调它查数据，保证产出有依据而不是凭感觉。

## 分发机制

`.claude/skills/` 是 Claude Code 版本；同一批技能打包在 npm CLI（cli/）发布，Cursor、Windsurf 等工具通过 `uipro init` 安装——这就是 cli/assets/ 镜像同步层的存在原因。

---
注：基于各 SKILL.md 的 description 和目录体积归纳，未逐个通读完整工作流。各技能间实际调用依赖未逐一验证，流水线是按职责推断的典型用法。
