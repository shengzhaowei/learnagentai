# LearnAgentAI

**拆开真实的 Agent Harness 来学 Agent。** 一套交互式中文图解教程，把五个生产级 Agent Harness 逐个拆开讲：DeepSeek Harness（DSH）、Pi Agent、OpenAI Codex、Claude Code、LangChain / LangGraph。一张架构图、一步一步走完。

线上地址：<https://www.learnagentai.top>

English version: [README.md](./README.md).

## 内容总览

首页是一个「Agent 学习包」开包入口，撕开后进入五个 Harness 课程，并可打开五者机制对比：

| Harness | 课程规模 | 核心思想 |
| --- | --- | --- |
| **DeepSeek Harness（DSH）** | 5 章 · 15 课 · 90 步 | 一切皆插件，Cordis 主板上没有特权内核 |
| **Pi Agent** | 4 章 · 8 课 · 48 步 | 极简四层包、双层循环 Steering 转向、树形 JSONL 会话 |
| **OpenAI Codex** | 6 章 · 10 课 · 60 步 | SQ/EQ 异步双队列、审批 × 沙箱正交策略、OS 原生内核沙箱 |
| **Claude Code** | 4 章 · 8 课 · 48 步 | 单主循环、Hooks 确定性护栏、分层记忆与 Subagent 分治 |
| **LangChain / LangGraph** | 4 章 · 8 课 · 48 步 | StateGraph 通道归约、Pregel 超步引擎、Checkpointer 人机协同 |

合计 **23 章 · 49 课 · 294 步**。

每个 Harness 课程都包含：

- **步进式课程**：三栏学习工作台（左侧课程目录、中间 SVG 舞台、右侧解读面板），配 KPI 指标卡、源码抽屉与复盘表
- **Studio 视图**、一页**架构速查表**、**思维导图**，以及每个 Harness 专属的全息**卡册**
- **Ctrl+K 搜索**与可分享的 hash 深链（如 `#/dsh/learn/<slug>/<step>`、`#/codex/learn/<slug>/<step>`）
- 首页的 **5 个 Harness 机制对比**弹窗

## 快速开始

```bash
npm ci
npm run dev      # http://localhost:5173
npm run build    # tsc --noEmit + vite build
npm run preview  # 预览生产构建
```

环境要求：Node 22+。技术栈：React 19 + Vite 6 + TypeScript + lucide-react。零后端纯静态，进度与主题存在 `localStorage`；浅色暖纸 / 深色暖浓缩两种主题。

把 `dist/` 部署到任意静态托管即可（已含 Vercel 配置）。

## 线上地址与部署

已部署在 **Cloudflare Pages**（经典 Pages 流程，GitHub 集成）：<https://www.learnagentai.top>（自定义域名；Pages 项目仍保留原名，可通过 <https://dsh-visualizer.pages.dev> 访问）。

- 生产分支：`main`，每次推送自动重新部署。
- 构建命令：`npm run build` · 构建输出目录：`dist` · 根目录：（空）· 框架预设：与 Vite 预设相同的值（Pages 预设列表里没有独立的 "Vite" 项）。

## 仓库结构

```
src/
  apps/          首页入口 + 各 Harness 子应用（通用壳、codex、claude-code）
  data/          课程内容：章节、课程、速查表、卡册、思维导图
    harnesses/   每个 Harness 一个内容包（dsh、pi、codex、claude-code、langchain）
  components/    共用学习工作台组件
public/holo/     首页开包体验
```

## 致谢

- **DeepSeek Harness**（DeepSeek AI）：<https://github.com/deepseek-ai/deepseek-harness>（MIT）
- **NamiDSH** 与七篇拆解（<https://namiai.tech/dsh/>），作者 **@antiAIvo**（[aa1143/NamiDSH](https://github.com/aa1143/NamiDSH)）：DSH 课程的内容骨架——迷你版 Cordis、11 个包的迷你版 DSH、「现在几点？」演示旅程、与真 Cordis 对照的 14 个兼容场景。
- 风格灵感：**pi-visualizer**（Chasen Liao）：<https://github.com/Chasen-Liao/pi-visualizer>（三栏工作台布局、暖纸主题）。本站全部代码均为重新编写，未复制 pi-visualizer 的源码。

## 上游核对说明

DSH 内容以 DSH **0.1.0-rc.5** 为基线，依据 NamiDSH 文档与 DSH 公开资料核对。API 用量统计（如 `inject` 395 处、`ctx.on` 183 次）、行数（Cordis 2693 行 vs 迷你版约 680 行）、插件数量（dsh-base 约 90 个、默认部署约 159 个）均来自上述来源，随版本变化；token 数与耗时为示意，未实测。其余 Harness 课程同样是基于公开架构资料的教学重构，不是官方文档。

## 许可证

MIT，第三方声明见 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。
