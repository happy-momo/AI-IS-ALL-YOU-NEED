# 从 Transformer 到 AI Agent：LLM 交互式课程

一门从 **Transformer、BERT、GPT** 讲到 **LLM、AI Agent、Skill 与 MCP** 的中文交互式课程。课程用一条技术演进链串起关键概念，并通过数学推导解释重要设计动机，最后用知识库问答、工业运维和研发助手三个应用场景收束。

**46 页 · 约 67 分钟 · 6 组数学推导 · 3 个应用场景**

[在线学习](https://happy-momo.github.io/AI-IS-ALL-YOU-NEED/) · [直接打开演示稿](https://happy-momo.github.io/AI-IS-ALL-YOU-NEED/slides.html) · [参与贡献](CONTRIBUTING.md)

如果课程对你有帮助，欢迎在 GitHub 上[给项目一个 ⭐ Star](https://github.com/happy-momo/AI-IS-ALL-YOU-NEED)，或通过 [Issue](https://github.com/happy-momo/AI-IS-ALL-YOU-NEED/issues) 分享建议。

## 你将学到什么

- 理解自注意力与 Transformer 的基本机制，以及它们如何缓解 RNN 的顺序处理限制。
- 比较 BERT 编码器路线与 GPT 自回归生成路线，理解预训练目标和规模化训练。
- 理解指令微调、偏好对齐、DPO 与思维链在模型能力演进中的作用。
- 拆解 Agent 的工具调用与执行循环，并区分 Prompt、Skill 和 MCP 的职责。
- 用 RAG、检索质量和来源引用分析知识库问答，并把相关思路迁移到其他应用场景。

建议具备基本机器学习概念；数学推导页会涉及向量、概率和求和。没有相关背景也可以先按主线学习，遇到推导时再深入。

## 课程目录

| 幕 | 主题 | 主要内容 |
|---|---|---|
| 01 起点 | 注意力如何诞生 | RNN、Self-Attention、Transformer、RoPE 与残差 |
| 02 分野 | 编码器与解码器 | BERT、GPT 与预训练目标 |
| 03 跃迁 | 规模与推理 | 规模配比、SFT、偏好对齐、DPO 与思维链 |
| 04 Agent | 让模型行动 | 工具调用、执行循环、记忆与落地步骤 |
| 05 标准 | Skill 与 MCP | Skill 结构、MCP 架构、生命周期与安全边界 |
| 06 落地 | 三个应用场景 | 知识库问答、工业运维助手、研发助手 |

课程包含六组数学动机推导：注意力缩放、RoPE 相对位置、残差梯度、自回归目标与最大似然、规模配比的算力估算，以及 DPO 的推导。

## 在线学习与演示控制

打开[课程首页](https://happy-momo.github.io/AI-IS-ALL-YOU-NEED/)，可浏览完整目录并跳转到任意一页；也可以直接[打开演示稿](https://happy-momo.github.io/AI-IS-ALL-YOU-NEED/slides.html)。

- **翻页：** `←` / `→`、空格、鼠标滚轮或触屏左右滑动
- **总览：** `Esc`
- **低功耗静态模式：** `B`
- **演讲者模式：** `P`，显示当前页、下一页、逐页讲稿和计时器
- **深链：** `slides.html?slide=19` 打开第 19 页；`slides.html?mode=presenter` 打开演讲者模式

## 本地运行

这是一个无需构建步骤的静态站点。克隆仓库后，在项目根目录运行：

```bash
python -m http.server 8000
```

然后访问 <http://localhost:8000/>。也可以直接打开 `index.html`；使用本地服务器通常能避免浏览器对本地文件加载的限制。页面使用内置的动画资源，在线字体不可用时会回退到系统字体。

## 参与贡献

欢迎修正事实或错别字、改进讲解与数学推导、提出学习路径建议，或优化演示稿交互。提交前请查看[贡献指南](CONTRIBUTING.md)。技术内容修改请附上可信论文或官方规范等来源，演示稿修改请确认目录深链和翻页交互正常。

## 项目结构

```text
.
├── index.html          # 课程门户、学习路径与 46 页目录
├── slides.html         # 演示稿、逐页讲稿与演讲者模式
├── assets/
│   └── motion.min.js   # 本地动画资源
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
└── LICENSE
```

## 许可与语言

项目采用 [MIT License](LICENSE)。课程以中文讲解，主要论文和标准来源标注在相应内容中。

**English:** A Chinese interactive course tracing the evolution from Transformers and LLMs to AI agents, Skills, and MCP. It includes 46 slides, speaker notes, mathematical walkthroughs, and practical application scenarios.
