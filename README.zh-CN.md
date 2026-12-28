# Awesome Context Engineering

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-context-engineering/actions/workflows/validate.yml/badge.svg)

> 压缩、索引、持久化、用上下文做计划：管理 AI Agent 在推理时知道什么、看到什么的工具与方法。

提示工程关心一次该说什么；上下文工程关心每一步该让什么进入模型窗口，以及什么必须挡在外面。2026 年最热的方向是 token 压缩、跨会话编码记忆、代码库知识图谱和规格驱动工作流。

本清单按这一生命周期组织工具与实战指南。Star 数为 2026-12-26 快照。上下文不是越多越好：同时衡量任务成功率、延迟和 token 成本，并保留追踪每条注入事实的方法。

**快照日期 2026-12-26** · **26 个条目** · **5 个分节** · **26 个 GitHub 仓库**

## 按约束选型

| 你需要什么 | 从这里开始 |
| --- | --- |
| 把工具输出、日志和 JSON 压缩后再送给模型 | [Headroom](https://github.com/headroomlabs-ai/headroom) |
| 降低常见开发命令的 token 消耗 | [RTK](https://github.com/rtk-ai/rtk) |
| 跨上下文重置保存编码 Agent 会话 | [Claude-Mem](https://github.com/thedotmack/claude-mem) |
| 把代码库变成可查询图谱 | [Graphify](https://github.com/Graphify-Labs/graphify) |
| 不用向量嵌入的推理式文档检索 | [PageIndex](https://github.com/VectifyAI/PageIndex) |
| 写代码前的规格驱动开发 | [OpenSpec](https://github.com/Fission-AI/OpenSpec) |
| 长任务的轻量元提示工作流 | [GSD Core](https://github.com/open-gsd/gsd-core) |
| 系统学习 Agent 设计与工程 | [AI Agent Book](https://github.com/bojieli/ai-agent-book) |

## AI Builder 系列

本清单是 AI Builder 十三个合集之一，从本地运行、协议、技能、Harness 与生成式界面，到创作生产、推理、记忆、上下文、评测、合成数据、时间序列与自主科研，覆盖构建 AI 系统的主要层：

| 合集 | 关注点 |
| --- | --- |
| [Agent 记忆](https://github.com/Serennity007/awesome-agent-memory) | 记忆层、时序图谱、基准与论文 |
| [Agent 评测](https://github.com/Serennity007/awesome-agent-evals) | Agent 基准、评测框架与可观测性工具 |
| [本地 AI](https://github.com/Serennity007/awesome-local-ai) | 推理运行时、桌面应用、端侧部署与本地微调 |
| [LLM 推理](https://github.com/Serennity007/awesome-llm-reasoning) | 开源推理模型、RLVR 后训练、推理时计算与基准 |
| [AI 科学家](https://github.com/Serennity007/awesome-ai-scientists) | 自主科研系统、深度研究与科研 Agent |
| [合成数据](https://github.com/Serennity007/awesome-synthetic-data) | 数据生成、治理、开放数据集与表格/医疗模拟 |
| [Agent 协议](https://github.com/Serennity007/awesome-agent-protocols) | MCP、A2A、ACP、AG-UI、AP2 规范、SDK 与框架 |
| [时间序列基础模型](https://github.com/Serennity007/awesome-time-series-foundation-models) | 预训练预测模型、概率基线、工具库与基准 |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | 工程、设计、科研、安全与知识工作的 SKILL.md 技能包 |
| [Agent Harness](https://github.com/Serennity007/awesome-agent-harnesses) | 编码 Agent 运行时、集群、远程控制、护栏与 DeepSeek Harness 生态 |
| [上下文工程](https://github.com/Serennity007/awesome-context-engineering) | token 压缩、持久上下文、代码库图谱、检索与规格驱动工作流 |
| [生成式 UI](https://github.com/Serennity007/awesome-generative-ui) | Agent 前端、生成式 UI 协议、设计工程组件与 AI 设计工作台 |
| [AI 创作生产](https://github.com/Serennity007/awesome-ai-creative-production) | Agent 视频流水线、代码驱动影视工艺、生成式视频/音频模型与创作运行时 |

## 目录

- [上下文压缩与 token 效率](#上下文压缩与-token-效率)
- [持久化上下文与代码库知识](#持久化上下文与代码库知识)
- [检索与上下文基础设施](#检索与上下文基础设施)
- [规划、规格与 Agent 工作流](#规划规格与-agent-工作流)
- [书籍与系统指南](#书籍与系统指南)
- [收录原则](#收录原则)

## 上下文压缩与 token 效率

减少进入窗口的内容：提示词、工具输出、日志、文档和最终回复。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Headroom](https://github.com/headroomlabs-ai/headroom) | 在工具输出、日志、文件和 RAG 片段进入 LLM 前压缩它们，提供库、代理与 MCP 服务器。 | 82.6k |
| [RTK](https://github.com/rtk-ai/rtk) | 单二进制 CLI 代理，通过过滤嘈杂输出来降低常见开发命令的 LLM token 消耗。 | 91.2k |
| [Caveman](https://github.com/JuliusBrussee/caveman) | 技能加本地代理：让 Agent 回答更短、工具输出更小，同时保留可恢复的原文。 | 128.8k |
| [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | 面向编码 Agent 的经验驱动黑盒成本控制，用于在 token 预算下优化消耗。 | 9.7k |
| [LLMLingua](https://github.com/microsoft/LLMLingua) | 压缩提示词与 KV cache 的研究工具包，采用由粗到细和迭代式 token 压缩。 | 7.2k |

## 持久化上下文与代码库知识

在单个上下文窗口之外保存决策、会话与代码结构的外部存储。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Claude-Mem](https://github.com/thedotmack/claude-mem) | 捕获编码 Agent 会话，用 AI 压缩并在后续会话注入相关上下文，支持多种运行时。 | 124.2k |
| [Graphify](https://github.com/Graphify-Labs/graphify) | 把代码库及其文档、SQL schema、配置与 PDF 转成可查询知识图谱的 Agent 技能，采用本地确定性 AST 解析。 | 165.1k |
| [Understand Anything](https://github.com/KnowifyLab/Understand-Anything) | 把代码转成可交互探索的知识图谱，供多种编码 Agent 搜索、浏览和提问。 | 97.7k |
| [Archify](https://github.com/tt-a1i/archify) | 把想法、计划或代码库转成交互图、一页纸答案、架构诊断与 PR 讲解。 | 114.3k |
| [EverOS](https://github.com/EverMind-AI/EverOS) | 本地优先的共享 Markdown 记忆，可跨 Claude Code、Codex、OpenClaw 等 Agent 使用。 | 14.2k |
| [Trail-Code](https://github.com/trailhq/Trail-Code) | 团队共享记忆：为编码 Agent 提供代码地图与历史决策，让工作带上下文继续。 | 11.9k |
| [RepoWise](https://github.com/repowise-dev/repowise) | 面向编码 Agent 的开放代码索引，为每个函数提供调用者、测试、历史、性能与线上错误。 | 8.7k |
| [Honcho](https://github.com/plastic-labs/honcho) | 用于构建有状态 Agent 的记忆库，持久化用户与对话的表示。 | 8.6k |
| [ClickHouse Loom](https://github.com/ClickHouse/loom) | 自托管服务器，把编码 Agent 的记忆、代码索引和文档关联到同一批符号；后续提交改动其提到的代码时，会标记该条经验。 | 406 |

## 检索与上下文基础设施

决定哪些文档、段落或数据进入提示的索引与编排层。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [PageIndex](https://github.com/VectifyAI/PageIndex) | 无向量的推理式文档索引与 RAG 方法，让模型按结构浏览长文档。 | 41.4k |
| [CocoIndex](https://github.com/cocoindex-io/cocoindex) | 增量数据转换引擎，为长程 Agent 持续更新上下文与检索索引。 | 12.1k |
| [Haystack](https://github.com/deepset-ai/haystack) | 上下文工程化 LLM 应用的开放编排框架，显式控制检索、路由、记忆与生成管线。 | 27.3k |
| [Semantica](https://github.com/semantica-agi/semantica) | 图原生的语义层，为企业 AI Agent 提供可治理、可追踪的上下文。 | 15.2k |

## 规划、规格与 Agent 工作流

通过把计划、规格和决策写到模型之外，让长程 Agent 保持方向的方法。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | 面向 AI 编码助手的规格驱动开发工作流，在实现前先对齐需求。 | 77.9k |
| [Get Shit Done](https://github.com/gsd-build/get-shit-done) | 面向 Claude Code 的元提示、上下文工程与规格驱动开发系统；原仓库已归档。 | 64.0k |
| [GSD Core](https://github.com/open-gsd/gsd-core) | 活跃维护的规格驱动工作流，带编码 Agent 从计划走到已验证交付，支持多种运行时。 | 12.6k |
| [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | 敏捷 AI 驱动开发方法，用结构化 Agent 角色与规划阶段组织工作。 | 57.4k |
| [Elephant Goldfish Model](https://github.com/google/elephant-goldfish-model) | 用于设计和评审软件的开源插件与工作流，强调上下文纪律。 | 28.3k |
| [Claude Code Best Practice](https://github.com/shanraisshan/claude-code-best-practice) | 从氛围编程走向 Agent 工程的 Claude Code 工作流与实践合集。 | 76.1k |

## 书籍与系统指南

系统理解上下文、提示与 Agent 背后原理的长篇材料。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [AI Agent Book](https://github.com/bojieli/ai-agent-book) | 开源中文书籍与代码仓库，系统讲解 AI Agent 设计原理与工程实践。 | 62.3k |
| [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 长期维护的开放指南，汇集提示工程、上下文工程、RAG 与 Agent 的论文、课程与笔记。 | 81.0k |

## 收录原则

- 上下文是预算。按来源统计 token：系统指令、工具定义、检索文件、日志与历史。
- 压缩输入，不压缩证据。保留可恢复的原文，并在压缩后验证答案。
- 晚检索、窄检索。按需加载符号、文件区间或页面，而不是塞入整个仓库。
- 把状态外置到文件、计划和图谱，避免一次上下文重置就丢失进度。
- 在同一组任务上对比使用前后的效果；省 token 但降低正确率是性能回退。

## 参与贡献

每个 PR 只加一个工具、方法或指南。说明它解决的上下文问题（压缩、持久化、索引、规划或评估）、支持的编码 Agent 和一条限制。纯提示词堆砌不收录。

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并运行 `python scripts/build.py --check` 与 `python -m unittest discover -s tests -v`。

## License

MIT — see [LICENSE](LICENSE).
