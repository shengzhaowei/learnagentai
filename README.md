# LearnAgentAI

**Learn Agent by taking real harnesses apart.** An interactive Chinese visual tutorial that dissects five production Agent harnesses — DeepSeek Harness (DSH), Pi Agent, OpenAI Codex, Claude Code, and LangChain / LangGraph — one architecture diagram, one lesson step at a time.

Live site: <https://www.learnagentai.top>

中文版说明见 [README.zh.md](./README.zh.md)。

## What's inside

Five harness courses behind one "Agent 学习包" (learning pack) portal, plus a side-by-side mechanism comparison:

| Harness | Course | Core idea |
| --- | --- | --- |
| **DeepSeek Harness (DSH)** | 5 chapters · 15 lessons · 90 steps | Everything is a plugin on the Cordis motherboard; no privileged kernel |
| **Pi Agent** | 4 chapters · 8 lessons · 48 steps | Minimal four-layer packages, dual-loop steering, tree-shaped JSONL sessions |
| **OpenAI Codex** | 6 chapters · 10 lessons · 60 steps | SQ/EQ async queues, orthogonal approval × sandbox policy, OS-native kernel sandbox |
| **Claude Code** | 4 chapters · 8 lessons · 48 steps | Single main loop, deterministic Hooks guardrails, layered memory and subagents |
| **LangChain / LangGraph** | 4 chapters · 8 lessons · 48 steps | StateGraph channels, Pregel supersteps, checkpointed human-in-the-loop |

Total: **23 chapters · 49 lessons · 294 steps**.

Each harness course ships with:

- **Step-driven lessons** in a three-column learning workbench (curriculum sidebar, SVG stage, inspector panel), with KPI chips, source drawers and recap tables
- **Studio view**, a one-page **architecture cheatsheet**, a **mindmap**, and a holographic **card deck** per harness
- **Ctrl+K search** and shareable hash deep links (e.g. `#/dsh/learn/<slug>/<step>`, `#/codex/learn/<slug>/<step>`)
- A **5-harness mechanism comparison** modal on the portal home page

## Quick start

```bash
npm ci
npm run dev      # http://localhost:5173
npm run build    # tsc --noEmit + vite build
npm run preview  # preview the production build
```

Requirements: Node 22+. Stack: React 19 + Vite 6 + TypeScript + lucide-react. Zero backend — progress and theme live in `localStorage`; light warm-paper / dark warm-espresso themes included.

Deploy the `dist/` output to any static host (Vercel config included).

## Live site & deployment

Deployed on **Cloudflare Pages** (classic Pages flow, GitHub integration): <https://www.learnagentai.top> (custom domain; the Pages project still answers at <https://dsh-visualizer.pages.dev>, its original project name).

- Production branch: `main` — every push redeploys automatically.
- Build command: `npm run build` · Build output directory: `dist` · Root directory: (empty) · Framework preset: Vite-equivalent values (Pages has no standalone "Vite" preset; same command + output dir).

## Repository layout

```
src/
  apps/          portal home + per-harness apps (harness shell, codex, claude-code)
  data/          course content: chapters, lessons, cheatsheets, cards, mindmaps
    harnesses/   one bundle per harness (dsh, pi, codex, claude-code, langchain)
  components/    shared workbench UI
public/holo/     the pack-opening portal experience
```

## Credits

- **DeepSeek Harness** by DeepSeek AI — <https://github.com/deepseek-ai/deepseek-harness> (MIT)
- **NamiDSH** and the seven-chapter teardown at <https://namiai.tech/dsh/> by **@antiAIvo** ([aa1143/NamiDSH](https://github.com/aa1143/NamiDSH)) — the content backbone of the DSH course: the mini-Cordis, the 11-package mini-DSH, the "现在几点？" demo journey, and the 14-scenario compat tests against real Cordis.
- Style inspiration: **pi-visualizer** by Chasen Liao — <https://github.com/Chasen-Liao/pi-visualizer> (layout, three-column workbench, warm-paper themes). All code here is written from scratch for this project; no pi-visualizer source was copied.

## Upstream verification note

DSH content was verified against DSH **0.1.0-rc.5** via the NamiDSH docs and public DSH write-ups. API usage counts (e.g. `inject` 395, `ctx.on` 183), line counts (Cordis 2693 vs mini ~680), and plugin counts (~90 in dsh-base, ~159 default deployment) come from those sources and may change with newer versions. Token counts and timings are illustrative, not measured. The other harness courses are likewise teaching reconstructions of public architecture material, not official documentation.

## License

MIT — see [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) for third-party attributions.
