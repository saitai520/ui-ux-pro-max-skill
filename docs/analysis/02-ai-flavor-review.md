# 02 产出的"AI味"实测评审

方法：生成两份真实设计系统预览，由评审 agent 在无头浏览器中渲染截图（1440px / 390px），逐像素检查配色、字体、特效、布局。

- 样本 A：`search.py "fintech dashboard" --design-system --preview`（默认参数）
- 样本 B：`search.py "coffee shop landing page" --design-system --variance 8 --motion 7 --preview`

## 结论：没有表层 AI 味，但有更安静的 AI 味

**表层 AI 特征（紫渐变/玻璃拟态/发光/Inter）全部缺席**——两个文件 grep 零渐变，只有两条朴素 box-shadow，无 Inter。数据层甚至明令禁止 emoji 当图标。

但存在三种深层 AI 味：

### 样本 A（金融仪表盘）：中等 AI 味

- 避开了最差特征：Fira Code 标题 + Fira Sans 正文是有意图的选择
- 但中性色是 Tailwind 默认 slate 色阶逐 hex 抄用（`#020617` / `#1E293B` / `#94A3B8` / `#334155`）
- 近黑底 + 单一绿 accent（`#22C55E`）是互联网上最常见的那种暗色 SaaS 仪表盘。合格，但无记忆点

### 样本 B（咖啡店，variance 8）：AI 味浓

- 字体是亮点：Russo One / Chakra Petch 配对确实不走模型默认路子
- 配色正中经典"AI 三件套"：blue-600 主 + violet-600 辅 + pink-500 点缀（`#2563EB` / `#7C3AED` / `#EC4899`）
- **致命伤**：系统自称 "Brutalism，0px 直角，可见网格"，渲染出的按钮却是 8-12px 圆角加柔和阴影——风格旋钮改的是标签，不是像素。言行不一本身就是 AI 味的深层特征

### 共同指纹（最深的一种）

两份输出共用逐字节相同的 CSS 骨架：同样的两条阴影、同样的圆角（6/8/12px）、同样的区块顺序、连占位文案都是同一句 "Pack my box with five dozen liquor jugs"。**无论产品是什么、variance 调多高，骨架永远不变**——平均值可以调色，调不出骨相。

## 顺带发现的 bug

两份预览在 390px 移动端均有横向溢出（h1 截断、按钮行被切）。preview checklist 写着 "Responsive: 375px"，但无人检查自己。修复点在上游模板生成器，不在预览文件本身。

## 评审未覆盖

交互测试（按钮点击、焦点环）、motion=7 的动画状态验证、280px 宽度、暗色模式切换。结论基于静态截图样本。
