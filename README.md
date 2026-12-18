# 从 Transformer 到智能体

一条完整的技术演化链，做成 46 页交互式课程：从 2017 年的注意力机制出发，经过 BERT、GPT、大语言模型，走到 Agent、Skill 与 MCP，最后落进三个真实系统。每个概念先讲人话，再讲机制；六个关键算法补上数学动机。

在线地址：**https://happy-momo.github.io/AI-IS-ALL-YOU-NEED/**

## 这门课讲什么

全课分六幕，不是并列的知识点，而是一条因果链：

| 幕 | 主题 | 回答的问题 |
|---|---|---|
| 01 | 起点 · 注意力如何诞生 | RNN 的顺序困境是什么，注意力怎么绕开它，为什么除以 √d_k |
| 02 | 分野 · 编码器与解码器 | 同一块 Transformer 积木，为什么能长出 BERT 和 GPT 两条路 |
| 03 | 跃迁 · 规模与推理 | 参数和数据怎样配比，对齐与思维链是怎么加上去的 |
| 04 | Agent · 让模型行动 | 模型加工具加循环如何变成 Agent，工具调用与安全边界怎么做 |
| 05 | 标准 · Skill 与 MCP | 方法怎样沉淀成 Skill，连接怎样交给 MCP 标准化 |
| 06 | 落地 · 三个真实系统 | 知识库问答、工业运维、研发助手，同一套内核如何各就各位 |

其中六页专门讲**数学动机**：注意力缩放的方差分析、旋转位置编码的相对位置恒等式、残差的梯度恒等直通、自回归目标的交叉熵与最大似然、规模配比的 6ND 算力账、DPO 在 KL 约束下的闭式解。

## 怎么用

打开首页后点击「开始学习」，或直接访问 [演示稿](slides.html)。

- **翻页**：`←` `→`、空格、鼠标滚轮、触屏左右滑动
- **总览**：`Esc` 打开全局缩略图
- **静态模式**：`B` 关闭动画，适合低性能设备或截图
- **演讲者模式**：`P` 进入，同屏显示当前页、下一页、逐页讲稿与计时器，支持双屏观众同步
- **深链**：`slides.html?slide=19` 直达第 19 页；`slides.html?mode=presenter` 以演讲模式打开

每页都配了逐字讲稿，含时长、讲解目的与过渡语。全课计划约 67 分钟。

## 本地运行

纯静态站点，不需要构建。任选一种方式：

```bash
# Python
python -m http.server 8000

# Node
npx serve .
```

然后打开 `http://localhost:8000`。直接双击 `index.html` 也能看，但用本地服务器能避免个别浏览器的模块加载限制。

## 部署

仓库已配置 GitHub Pages，推送到 `main` 分支即自动更新线上站点。若需手动配置：进入仓库 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main`、目录选 `/ (root)`，保存。

站点结构：

```
.
├── index.html          # 教学门户首页：课程介绍 + 46 页可点击目录
├── slides.html         # 演示稿本体：46 页 + 逐页讲稿 + 演讲者模式
├── assets/
│   └── motion.min.js   # 动画库（离线内置，不依赖 CDN）
├── .nojekyll           # 让 GitHub Pages 原样处理文件
└── README.md
```

## 事实与插图

- 技术事实逐条核对一手论文与官方规范，包括 Vaswani 2017、RoFormer、InstructGPT、DPO、CoT、Self-Consistency、Chinchilla，以及 agentskills.io 与 MCP 规范。
- 插图全部用内联 SVG/CSS 绘制，不使用生成式位图——结构图必须可核对。注意力权重等示意数值在页面上明确标注为「示意」。
- 字体走 Google Fonts（Inter / Noto Sans SC / JetBrains Mono），图标走 unpkg 的 lucide；断网时回退到系统字体，内容不受影响。

## 许可

可直接用于学习与内部技术分享。引用课程内容时请注明来源仓库。
