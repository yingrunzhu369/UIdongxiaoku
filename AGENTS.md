# AGENTS.md — UI 动效参考库使用规则

本仓库是一份 **UI 动效选型参考清单**，不是可直接 `import` 的代码包。
AI Agent 进入本仓库或被引用来做前端 UI 时，按以下规则读取与执行。

## 1. 先读什么

1. `README.md`：8 个开源 UI 动效库的场景对照表与仓库链接
2. `PROMPT.md`：可直接使用的提示词
3. `SOURCE.md`：原推逐字存档与短链对照（需要核对原始表述时再读）

## 2. 怎么选型（按交互需求，不按名字挑）

| 需求 | 选用 | 官方仓库 |
|---|---|---|
| 液态玻璃 / 透镜折射质感 | Liquid Glass React | https://github.com/rdev/liquid-glass-react |
| 弹簧动画、面板尺寸变化时的布局让位 | Motion | https://github.com/motiondivision/motion |
| 数字逐位滚动、指标环比动效 | NumberFlow | https://github.com/barvian/number-flow |
| 卡片拖拽排序、列表重排 | dnd kit | https://github.com/clauderic/dnd-kit |
| 开关回弹、按钮等待完成态 | Animate UI | https://github.com/imskyleen/animate-ui |
| 标题逐字入场、低速动态背景 | React Bits | https://github.com/DavidHDev/react-bits |
| 复制按钮、进度条等微交互 | Magic UI | https://github.com/magicuidesign/magicui |
| 自定义贝塞尔缓动曲线 | Bézier Easing | https://github.com/gre/bezier-easing |

## 3. 最重要的原则：参考手法，不照搬风格

- 这 8 个库提供的是 **交互手法与缓动节奏的参考**，不是视觉模板。
- 动手前必须先读取当前项目已有的设计系统：配色、字体、圆角、间距、阴影、品牌调性与组件规范。
- 最终动效必须服务于用户自己的 UI 风格：只借鉴「怎么动、何时动、如何缓动」，颜色、材质、形状、密度一律沿用项目本身，禁止直接套用库的示例 Demo 外观。
- 不要为了炫技堆动效；同一屏保持统一的时长与缓动曲线，并尊重 `prefers-reduced-motion`。

## 4. 落地步骤

1. 先确认项目技术栈（React / Next.js / Vue 等）与包管理器
2. 按需求选 1–2 个最合适的库，不要一次全装
3. 安装对应 npm 包，按项目现有组件结构接入
4. 调优时长、缓动与触发时机，使其在用户自己的视觉风格里自然协调

## 出处

整理自 half (@halfxai) 的公开推文 https://x.com/halfxai/status/2137719526162858209 ，著作权归原作者；各开源库遵循各自仓库 LICENSE。
