# Awesome Context Engineering

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-context-engineering/actions/workflows/validate.yml/badge.svg)

> Compress it, index it, persist it, plan with it: tools and methods for managing what an AI agent knows at inference time.

Prompt engineering asks what to say once. Context engineering asks what should enter the model's window at every step — and what must stay out. In 2026 the hottest work is token compression, persistent coding-session memory, codebase graphs and spec-driven workflows.

This list maps tools and field guides across that lifecycle. Star counts are a 2026-12-26 snapshot. More context is not better context: measure task success, latency and token cost together, and keep a way to trace every injected fact.

**Snapshot 2026-12-26** · **26 entries** · **5 sections** · **26 GitHub repositories**

## Pick by constraint

| What you need | Start with |
| --- | --- |
| Shrink tool outputs, logs and JSON before they hit the model | [Headroom](https://github.com/headroomlabs-ai/headroom) |
| Cut token consumption of common developer commands | [RTK](https://github.com/rtk-ai/rtk) |
| Persist coding-agent sessions across resets | [Claude-Mem](https://github.com/thedotmack/claude-mem) |
| Turn a codebase into a queryable graph | [Graphify](https://github.com/Graphify-Labs/graphify) |
| Reasoning-based document retrieval without embeddings | [PageIndex](https://github.com/VectifyAI/PageIndex) |
| Spec-driven development before code is written | [OpenSpec](https://github.com/Fission-AI/OpenSpec) |
| A lightweight meta-prompting workflow for long tasks | [GSD Core](https://github.com/open-gsd/gsd-core) |
| A structured book on agent design and engineering | [AI Agent Book](https://github.com/bojieli/ai-agent-book) |

## The AI Builder series

This list is one of thirteen AI Builder collections, covering the layers of building AI systems from local runtimes, skills, harnesses and generative interfaces to creative production, memory, evaluation, time series and autonomous research:

| Collection | Focus |
| --- | --- |
| [Agent Memory](https://github.com/Serennity007/awesome-agent-memory) | Memory layers, temporal graphs, benchmarks and papers |
| [Agent Evals](https://github.com/Serennity007/awesome-agent-evals) | Agent benchmarks, evaluation frameworks and observability |
| [Local AI](https://github.com/Serennity007/awesome-local-ai) | Inference runtimes, desktop apps, on-device deployment and local tuning |
| [LLM Reasoning](https://github.com/Serennity007/awesome-llm-reasoning) | Open reasoning models, RLVR, inference-time compute and benchmarks |
| [AI Scientists](https://github.com/Serennity007/awesome-ai-scientists) | Autonomous research systems, deep research and scientific agents |
| [Synthetic Data](https://github.com/Serennity007/awesome-synthetic-data) | Generation, curation, open datasets and tabular/health simulation |
| [Agent Protocols](https://github.com/Serennity007/awesome-agent-protocols) | MCP, A2A, ACP, AG-UI, AP2 specifications, SDKs and frameworks |
| [Time Series Foundation Models](https://github.com/Serennity007/awesome-time-series-foundation-models) | Pretrained forecasters, probabilistic baselines, libraries and benchmarks |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | SKILL.md packs for engineering, design, research, security and knowledge work |
| [Agent Harnesses](https://github.com/Serennity007/awesome-agent-harnesses) | Coding-agent runtimes, fleets, remote control, guardrails and DeepSeek Harness ecosystem |
| [Context Engineering](https://github.com/Serennity007/awesome-context-engineering) | Token compression, persistent context, codebase graphs, retrieval and spec-driven workflows |
| [Generative UI](https://github.com/Serennity007/awesome-generative-ui) | Agent frontends, generative UI protocols, design-engineering components and AI design workspaces |
| [AI Creative Production](https://github.com/Serennity007/awesome-ai-creative-production) | Agentic video pipelines, code-driven film craft, generative video/audio models and creative runtimes |

## Contents

- [Compression and token efficiency](#compression-and-token-efficiency)
- [Persistent context and codebase knowledge](#persistent-context-and-codebase-knowledge)
- [Retrieval and context infrastructure](#retrieval-and-context-infrastructure)
- [Planning, specifications and agentic workflows](#planning-specifications-and-agentic-workflows)
- [Books and reference guides](#books-and-reference-guides)
- [Curation notes](#curation-notes)

## Compression and token efficiency

Reduce what enters the window: prompts, tool outputs, logs, documents and final responses.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Headroom](https://github.com/headroomlabs-ai/headroom) | Compresses tool outputs, logs, files and RAG chunks before they reach the LLM; available as library, proxy and MCP server. | 82.6k |
| [RTK](https://github.com/rtk-ai/rtk) | Single-binary CLI proxy that reduces LLM token consumption on common developer commands by filtering noisy output. | 91.2k |
| [Caveman](https://github.com/JuliusBrussee/caveman) | Skill plus local proxy for shorter agent answers and smaller tool output, with every original still recoverable. | 128.8k |
| [TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Experience-driven black-box cost-control method for coding agents under token budgets. | 9.7k |
| [LLMLingua](https://github.com/microsoft/LLMLingua) | Research toolkit for compressing prompts and KV cache with coarse-to-fine and iterative token compression. | 7.2k |

## Persistent context and codebase knowledge

External stores that remember decisions, sessions and code structure beyond one context window.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Claude-Mem](https://github.com/thedotmack/claude-mem) | Captures coding-agent sessions, compresses them with AI and injects relevant context into future sessions across many runtimes. | 124.2k |
| [Graphify](https://github.com/Graphify-Labs/graphify) | Agent skill that turns a codebase with docs, SQL schemas, configs and PDFs into a queryable knowledge graph using deterministic local AST parsing. | 165.1k |
| [Understand Anything](https://github.com/KnowifyLab/Understand-Anything) | Turns code into interactive, explorable knowledge graphs for search, exploration and questions across coding agents. | 97.7k |
| [Archify](https://github.com/tt-a1i/archify) | Turns an idea, plan or codebase into interactive diagrams, one-page answers, architecture diagnostics and PR walkthroughs. | 114.3k |
| [EverOS](https://github.com/EverMind-AI/EverOS) | Shared, local-first Markdown memory for coding agents, usable across Claude Code, Codex, OpenClaw and other harnesses. | 14.2k |
| [Trail-Code](https://github.com/trailhq/Trail-Code) | Shared team memory that gives coding agents a map of the codebase and past decisions so work resumes with context. | 11.9k |
| [RepoWise](https://github.com/repowise-dev/repowise) | Open index for coding agents exposing callers, tests, history, performance and production errors behind each function. | 8.7k |
| [Honcho](https://github.com/plastic-labs/honcho) | Memory library for building stateful agents with persistent representations of users and conversations. | 8.6k |
| [ClickHouse Loom](https://github.com/ClickHouse/loom) | Self-hosted server that keeps coding-agent memory, a code index and docs linked to the same symbols, and flags a lesson when a later commit changes the code it names. | 406 |

## Retrieval and context infrastructure

Indexing and orchestration layers that decide which documents, passages or data enter the prompt.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [PageIndex](https://github.com/VectifyAI/PageIndex) | Vectorless, reasoning-based document index and RAG approach that lets models navigate long documents by structure. | 41.4k |
| [CocoIndex](https://github.com/cocoindex-io/cocoindex) | Incremental data transformation engine for keeping long-horizon agent context and retrieval indexes fresh. | 12.1k |
| [Haystack](https://github.com/deepset-ai/haystack) | Open orchestration framework for context-engineered LLM applications with explicit retrieval, routing, memory and generation pipelines. | 27.3k |
| [Semantica](https://github.com/semantica-agi/semantica) | Graph-native semantic layer intended to give enterprise AI agents governed, traceable context. | 15.2k |

## Planning, specifications and agentic workflows

Methods that keep long-running agents aligned by writing plans, specs and decisions outside the model.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | Spec-driven development workflow for AI coding assistants that agrees on requirements before implementation. | 77.9k |
| [Get Shit Done](https://github.com/gsd-build/get-shit-done) | Meta-prompting, context-engineering and spec-driven development system for Claude Code; the original repository is archived. | 64.0k |
| [GSD Core](https://github.com/open-gsd/gsd-core) | Active spec-driven workflow fork that takes coding agents from plan to verified delivery across runtimes. | 12.6k |
| [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | Agile AI-driven development method using structured agent personas and planning phases. | 57.4k |
| [Elephant Goldfish Model](https://github.com/google/elephant-goldfish-model) | Open-source plugin and harness for designing and reviewing software with agents, emphasizing context discipline. | 28.3k |
| [Claude Code Best Practice](https://github.com/shanraisshan/claude-code-best-practice) | Field guide of workflows and practices for moving from vibe coding to agentic engineering with Claude Code. | 76.1k |

## Books and reference guides

Long-form material for understanding the principles behind context, prompts and agents.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [AI Agent Book](https://github.com/bojieli/ai-agent-book) | Open Chinese book and code repository on AI agent design principles and engineering practice. | 62.3k |
| [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | Long-running open guide with papers, lessons and notebooks on prompting, context engineering, RAG and agents. | 81.0k |

## Curation notes

- Context is a budget. Track tokens by source: system instructions, tool definitions, retrieved files, logs and history.
- Compress the inputs, not the evidence. Keep originals recoverable and verify answers after compression.
- Retrieve late and narrowly. Load a symbol, file range or page on demand instead of stuffing the whole repository.
- Externalize state into files, plans and graphs so a context reset does not erase progress.
- Measure with and without the technique on the same tasks; token savings that reduce correctness are a regression.

## Contributing

One tool, method or guide per PR. State the context problem it solves (compression, persistence, indexing, planning or evaluation), supported coding agents, and one limitation. Pure prompt-dump collections are out of scope.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR, then run `python scripts/build.py --check` and `python -m unittest discover -s tests -v`.

## License

MIT — see [LICENSE](LICENSE).
