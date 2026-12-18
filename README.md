# AI-IS-ALL-YOU-NEED: 顶级 LLM/Agent 深度学习实战教程 - 顶级开源教学项目

**一站式学习 LLM 演进的终极课程**

本课程是一条完整的技术演化链，从 2017 年的注意力机制出发，系统性地覆盖了 BERT、GPT、大语言模型（LLM）、AI Agent、Skill 与 MCP 标准，最终落地于三个真实工业系统。我们不仅讲解概念，更深入剖析了背后的数学动机和工程实践。

**📚 核心关键词 (Keywords):**
`LLM`, `Transformer`, `AI Agent`, `Deep Learning`, `NLP`, `BERT`, `GPT`, `Chain-of-Thought (CoT)`, `DPO`, `Skill`, `MCP`, `Generative AI`, `Prompt Engineering`, `RAG`, `Vector Database`, `Fine-Tuning`

**🔗 在线地址:**
[https://happy-momo.github.io/AI-IS-ALL-YOU-NEED/](https://happy-momo.github.io/AI-IS-ALL-YOU-NEED/)

---

## 💡 学习路径选择器 (Choose Your Path)

无论您是 AI 新手、资深工程师还是研究人员，本课程都能为您提供定制化的学习体验：

*   **🌱 新手入门 (Beginner):** 从 **幕 01** 开始，理解 RNN 的局限性，掌握注意力机制（Attention）如何革新 NLP。
*   **🛠️ 工程师进阶 (Intermediate):** 重点学习 **幕 02** 和 **幕 03**，掌握 Encoder/Decoder 架构、模型规模配比（Chinchilla/6ND）和思维链（CoT）的工程应用。
*   **🔬 研究者深入 (Advanced):** 聚焦 **幕 04** 和 **幕 05**，深入 Agent 的工具调用机制、Skill 的沉淀标准，以及 DPO 等高级对齐算法的数学推导。

---

## 📖 课程结构 (The Six Acts)

全课分六幕，它们不是并列的知识点，而是一条因果链：

| 幕 | 主题 | 回答的问题 | 适合人群 |
|---|---|---|---|
| 01 | 起点 · 注意力如何诞生 | RNN 的顺序困境是什么，注意力怎么绕开它，为什么除以 $\sqrt{d_k}$ | 新手 |
| 02 | 分野 · 编码器与解码器 | 同一块 Transformer 积木，为什么能长出 BERT 和 GPT 两条路 | 新手/中级 |
| 03 | 跃迁 · 规模与推理 | 参数和数据怎样配比，对齐与思维链是怎么加上去的 | 中级 |
| 04 | Agent · 让模型行动 | 模型加工具加循环如何变成 Agent，工具调用与安全边界怎么做 | 中级/高级 |
| 05 | 标准 · Skill 与 MCP | 方法怎样沉淀成 Skill，连接怎样交给 MCP 标准化 | 高级/研究者 |
| 06 | 落地 · 三个真实系统 | 知识库问答、工业运维、研发助手，同一套内核如何各就各位 | 所有 |

**🔬 数学动机专区:** 课程中包含六页专门讲解数学动机，包括注意力缩放的方差分析、旋转位置编码的相对位置恒等式、残差的梯度恒等直通、自回归目标的交叉熵与最大似然、规模配比的 6ND 算力账、DPO 在 KL 约束下的闭式解。

## ⚙️ 如何使用 (Usage)

打开首页后点击「开始学习」，或直接访问 [演示稿](slides.html)。

- **翻页**：`←` `→`、空格、鼠标滚轮、触屏左右滑动
- **总览**：`Esc` 打开全局缩略图
- **静态模式**：`B` 关闭动画，适合低性能设备或截图
- **演讲者模式**：`P` 进入，同屏显示当前页、下一页、逐页讲稿与计时器，支持双屏观众同步
- **深链**：`slides.html?slide=19` 直达第 19 页；`slides.html?mode=presenter` 以演讲模式打开

每页都配了逐字讲稿，含时长、讲解目的与过渡语。全课计划约 67 分钟。

## 💻 本地运行 (Local Setup)

纯静态站点，不需要构建。任选一种方式：

```bash
# Python
python -m http.server 8000

# Node
npx serve .
```

然后打开 `http://localhost:8000`。直接双击 `index.html` 也能看，但用本地服务器能避免个别浏览器的模块加载限制。

## 🌐 部署与贡献 (Deployment & Contribution)

**部署:** 仓库已配置 GitHub Pages，推送到 `main` 分支即自动更新线上站点。若需手动配置：进入仓库 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 `main`、目录选 `/ (root)`，保存。

**✨ 贡献指南:** 我们热烈欢迎任何形式的贡献！无论是修复错别字、优化代码结构、补充数学推导，还是提出新的课程主题，都非常欢迎。请参考 [CONTRIBUTING.md](CONTRIBUTING.md) 获取详细指南。

站点结构：

```
.
├── index.html          # 教学门户首页：课程介绍 + 46 页可点击目录
├── slides.html         # 演示稿本体：46 页 + 逐页讲稿 + 演讲者模式
├── assets/
│   └── motion.min.js   # 动画库（离线内置，不依赖 CDN）
├── .nojekyll           # 让 GitHub Pages 原样处理文件
├── README.md           # 项目主介绍
└── CONTRIBUTING.md     # 贡献指南 (新增)
```

## 📜 许可 (License)

本课程内容可直接用于学习与内部技术分享。引用课程内容时请注明来源仓库。

---
*技术事实逐条核对一手论文与官方规范，包括 Vaswani 2017、RoFormer、InstructGPT、DPO、CoT、Self-Consistency、Chinchilla，以及 agentskills.io 与 MCP 规范。插图全部用内联 SVG/CSS 绘制，不使用生成式位图——结构图必须可核对。*
