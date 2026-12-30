# 03 Python 引擎架构

Python 是这个项目的"引擎"：约 5800 行（src/ui-ux-pro-max/scripts/），CSV 只是数据。

## 模块分工

| 文件 | 行数 | 职责 |
|------|------|------|
| search.py | 338 | 命令行入口：解析参数、自动猜域名、调引擎、排版输出 |
| core.py | 1348 | 搜索引擎：BM25 打分 + 正则兜底，在 CSV 里找最相关的行 |
| design_system.py | 2292 | 设计系统生成器：输入一句话，自动选风格/配色/字体配对，应用 variance/motion/density 三个旋钮 |
| preview.py | 569 | 把生成的设计系统渲染成 preview.html |
| validate_data.py | 1103 | 数据质检：CSV 格式、色值合法性、对比度 4.5:1 等 |
| reasoning_contract.py | 123 | （未深查，体量小） |

## 为什么用 Python 而不是 JS

1. **零依赖**：只用标准库，任何有 Python 的机器就能跑，AI 助手直接 `python3 search.py ...` 调用，不需要 `npm install`
2. **给 AI 当工具用**：项目的本质是让 AI 设计时"查资料"而不是凭记忆瞎编。Python 脚本就是 AI 调用的查询接口，返回结构化检索结果

## 一句话

CSV 是图书馆的书，Python 是图书管理员——AI 报一个书名（"brutalism"、"SaaS 配色"），管理员负责把最对的那本翻出来递过去。

## 补充观察

CLI 侧（cli/，npm 包）负责安装与模板分发：`sync-assets.mjs` 把 src/ 镜像到 cli/assets/ 和 .claude/skills/，CI 强制同步。数据与脚本的单一事实源是 src/ui-ux-pro-max/，无 symlink（规避 git-on-Windows 把 symlink checkout 成纯文本的坑），全部是真实文件由脚本同步。
