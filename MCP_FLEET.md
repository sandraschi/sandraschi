# The MCP Fleet

> **This is the former profile page (until 2026-12-26), kept as it was.** It describes the MCP fleet, which is
> still available but no longer our current work. The current page is the [profile README](README.md). Some links
> below, such as the showcase on Goliath, may be offline.

> Human-architected, AI-implemented: I design, agents code. [What that means](docs/AGENTIC_AI.md)

**Fleet-wide questions, AI trajectory takes, roadmap ideas?** [Discussions](https://github.com/sandraschi/sandraschi/discussions) - not tied to one repo's tools, that's what this one is for.

Retired software engineer, 9th District Vienna. I wrap everyday tools in a five-layer fleet pattern, then snap repos together into pipelines. 190+ small repos, one cohesive architecture.

Start here: **[Why so many repos?](WHY_FLEET.md)** - plain-language value prop, 3 minutes.

```mermaid
flowchart LR
  W[Wrapee<br/>tool or device]
  M[MCP server<br/>agents]
  B[Webapp<br/>human dashboard]
  D[Winapp<br/>Tauri NSIS .exe]
  A[AI chat and workflows<br/>skills plus agentic jobs]
  W --> M
  M --> B
  M --> D
  B --> A
```

Each repo ships four layers wired to one **wrapee**: an **MCP server** for Claude or Cursor, **webapp** and **winapp** for humans, and **AI specialist chat and workflows** in the web stack. The wrapee itself isn't shipped - you already have it, or the repo helps you find, install, and wire it in (from Inkscape and Lean to robot cars and audio gear).

---

## What We Currently Do: Active Priorities

| Priority / Sphere | Focus & Architecture | Detail Sub-Readmes |
|---|---|---|
| **1. Pure-Rust ArtCraft Apps** | Standalone pure-Rust `egui 0.37` desktop + CLI + MCP apps built on the 3-tier ArtCraft containment harness (`L1 core` -> `L2 CLI + MCP` -> `L3 in-process egui`). Flagships include `gamecraft`, `giscraft`, `splatcraft`, `homecraft`, `lookcraft`, `patterncraft`, `codercraft`, `databasecraft`, `writercraft`, `devcraft`, `shopcraft` (8-mode commerce desk), `aicraft`, and the `craft-biz` back-office suite. | **[Back-Office Showcase](https://goliath.tailfab45.ts.net:8443/)**<br/>**[Craft Fleet](https://goliath.tailfab45.ts.net:8443/diy.html)**<br/>**[craft-showcase repo](https://github.com/sandraschi/craft-showcase)**<br/>**[Craft Launcher](https://github.com/sandraschi/craft-launcher)** |
| **2. ArtCraft 3-Tier Scaffolding & Fleet Consolidation** | Strict zero-panic (`deny(unwrap_used)`) workspaces, single-trunk repos, automated CI gates, and ongoing consolidation into deeper, fewer, well-tested Rust suites (`shopcraft`, `aicraft`). | **[Dev Stack Architecture](DEV_STACK.md)**<br/>**[Standards Fleet](STANDARDS_FLEET.md)**<br/>**[Rustification SOP](RUSTIFICATION.md)** |
| **3. Local LLM Sovereign Inference** | 100% local reasoning on Goliath (RTX 4090) with local GGUF/Ollama models, prompt truncation proxy, aggressive KV caching, and $0/EUR token targets. Cloud models are fallback only for large-context sweeps. | **[Local LLM Stack](LOCAL_LLM_STACK.md)**<br/>**[Coming Next & Hardware](COMING_NEXT.md)**<br/>**[Workshop (Goliath)](WORKSHOP.md)** |
| **4. Stigmergic Swarm & Agentic Workflows** | Autonomous multi-agent coordination via shared environment traces and declarative invariant reconciliation, with ephemeral workers in WSL2 micro-sandboxes. | **[Stigmergic Swarm & WSL2 Sandboxing](docs/STIGMERGIC_SWARM.md)**<br/>**[Fritz Universal Agent](FRITZ.md)** |
| **5. Meshed MCP Fleet (Python & r11n)** | 190+ repos wrapping tools across robotics, CAD/3D, audio/video, Calibre, and transit into a 5-layer standard, progressively rustified (`r11n`) into pure-Rust workspaces. | **[Why So Many Repos?](WHY_FLEET.md)**<br/>**[Full MCP Catalog](MCP_CATALOG.md)**<br/>**[Fleet Crossconnects](FLEET_CROSSCONNECTS.md)** |
| **6. AI-Reversing & Hardware Revival** | Static binary analysis, Ghidra decompilation over MCP (via ReVa), Directmedia format reversing, and automated unpacking to revive legacy hardware and retro systems (`reversing-mcp` / `revops`). | **[Reversing MCP](https://github.com/sandraschi/reversing-mcp)**<br/>**[Sneaky Feats](SNEAKY_FEATS.md)** |

---

## The idea in 30 seconds

- **One wrapee per repo, five layers.** Each repo wraps one app or device you already use (Blender, QCAD, Plex, a Yahboom robot car, Vienna transit): MCP tools for agents, a dark web dashboard, a Tauri Windows app (NSIS .exe), plus in-app AI chat fed by domain skills and agentic workflows.
- **Human faces are not decoration.** Agents act, humans approve. Watch telemetry, sign off on posts and destructive ops, hit the big red stop button.
- **Every repo has intrinsic AI.** A chat page that ingests bespoke domain skills (ask yahboom-mcp about robot types in plain words) plus agentic workflows that run multi-step jobs locally. Details: **[Why the fleet looks like this](WHY_FLEET.md)**.
- **They snap together, optionally.** Any repo runs alone. When two repos know each other they offer a 1-hop link (CAD file to 3D print to robot mount to VR twin to spoken "done"). No forced installs, friendly error if the peer is missing.

Details: **[Why the fleet looks like this](WHY_FLEET.md)** - why one repo per tool, why a webapp each, what crossconnects do, and an honest note on stars.

---

## Where to go next

| If you want... | Go to |
|---|---|
| Design things, move robots, meet in VR (the interlock chain) | **[Make / Move / Meet](FLEET_MAKE_MOVE_MEET.md)** - Blender, QCAD, FreeCAD, Resonite VR, Yahboom, Dreame, Nori, Unitree |
| Sound, video, DJ sets, knowledge, everyday Vienna life | **[Play / Know / Home](FLEET_PLAY_KNOW_HOME.md)** - Mixxx, stems, Resolume, memory, Calibre, arXiv, Plex, transit |
| Every server in one registry | **[Full MCP Catalog](MCP_CATALOG.md)** - 126+ repos by category |
| How repos link (clickable graph + rules) | **[Fleet Crossconnects](FLEET_CROSSCONNECTS.md)** - pipelines, 1-hop contract, soft degradation |
| Two deep dives, kept separate on purpose | **[Fleet Highlights](HIGHLIGHTS.md)** (mobile-DJ video fork, Lean proof loop) - **[Coming Next](COMING_NEXT.md)** (local sovereign agent, 0 EUR per token) |
| The machine and the hardware behind it | **[Workshop](WORKSHOP.md)** - Goliath, RTX 4090, Boomy, Bumi |
| Who runs this (workshop photo, Benny, follows, thanks) | **[About Sandra](ABOUT.md)** - the personal tail, kept off this page on purpose |
| How it is built (developers: tools, tests, standards, CI) | **[Dev Stack](DEV_STACK.md)** - very technical, everyone else stop here |
| Why the fleet is being rewritten in Rust (r11n) | **[r11n](RUSTIFICATION.md)** - the why, the SOP, the first six converts |
| Stigmergic swarm & WSL2 micro-sandboxes | **[Stigmergic Swarm](docs/STIGMERGIC_SWARM.md)** - autonomous repo repair without VM bloat |
| The rogues' gallery (Alexa air-gap, listening ops, live demos) | **[Sneaky Feats](SNEAKY_FEATS.md)** - mischief with guardrails |
| So you want to be a v̶i̶b̶e̶c̶o̶d̶e̶r̶ "agentic architect" | **[Vibecoding Notes](VIBECODING_NOTES.md)** - subscription round-robin, DeepSeek peak-hour gotchas |
| The wins that actually cleared a real bar | **[Our (Nontrivial) Successes](SUCCESSES.md)** - external validation, hard problems solved, real thresholds crossed |
