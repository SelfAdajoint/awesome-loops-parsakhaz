<div align="center">

# Awesome Loops

**A curated, receipt-backed, self-updating directory of ambitious, kick-off-and-walk-away AI loops.** Spanning Gemini 4 Neon `/goal` swarms, Claude Code `/goal`, `/loop`, `/schedule`, and Cloud Routines, Codex `/goal`, Ralph loops, Karpathy autoresearch, "delusional" mega-prompts, and production harnesses from Anthropic, OpenAI, Stripe, Cursor, Ramp, Spotify, Shopify, Cloudflare, StrongDM, and T3.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Interactive Site](https://img.shields.io/badge/Interactive_Directory-GitHub_Pages-4ee1b3?style=flat-square)](https://parsakhaz.github.io/awesome-loops/)
[![Loops](https://img.shields.io/badge/Curated_Loops-184-7c9cff?style=flat-square)](catalog.json)
[![Auto-Updated](https://img.shields.io/badge/Pane_Loop-Every_3_Days-f5b963?style=flat-square)](meta/pane-loop-prompt.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-9aa6be?style=flat-square)](LICENSE)

[**Browse Interactive Site →**](https://parsakhaz.github.io/awesome-loops/) · [**Meta-Loop (`loop-hunter`)**](meta/loop-hunter.md) · [**3-Day Pane Loop**](meta/pane-loop-prompt.md) · [**YouTube Scour (160 Videos)**](youtube/README.md) · [**Theo & T3 Loops**](theo/README.md) · [**Anthropic Loops**](companies/anthropic.md) · [**Industry & OSS Forensics**](companies/industry-and-oss.md) · [**Loop Anatomy**](patterns/anatomy-of-a-loop.md) · [**Methodology**](METHODOLOGY.md)

</div>

---

> *"I don't prompt Claude anymore. I create loops, and the loops do the work. My job is to create loops."* - **Boris Cherny**, creator of Claude Code
>
> *"How prompt engineering has changed: February: You are a professional engineer… June: `/goal` Please read xx.md… December: I'm going to bed, Neon. I want to see results when I wake up tomorrow."* - **[@Fei2411](https://x.com/Fei2411/status/2129231227005845974)**
>
> *"Your prompts should feel a little delusional."* - **[@poteto](https://x.com/poteto/status/2126754224843473374)**

## Why This Directory Exists

Most loop lists collect basic lint or test cron snippets. **`awesome-loops`** focuses strictly on **high-leverage, ambitious loops that actually shipped**. Every entry includes a **copy-paste prompt or contract**, a **real convergence mechanism / stop signal**, and **primary receipts** (PR numbers, measured speedups, benchmark tables, silicon PPA/CoreMark results, or published engineering reports).

Every loop lives in [`catalog.json`](catalog.json), renders into categorized Markdown under [`loops/`](loops/), and is searchable with 1-click copy on the [**interactive GitHub Pages directory**](https://parsakhaz.github.io/awesome-loops/).

---

## Start Here: 5 Battle-Tested Loops

New to the directory? These five loops consistently deliver the highest ROI on real production codebases:

1. [**Implicit State Machines & Concurrency Audit**](loops/03-architecture-and-purges.md#expanded-state-machine-audit-fix): Map hidden boolean soup into explicit transition tables before touching code, then kill entire bug classes at once.
2. [**Anomaly `tear` Deterministic Simulation Bug-Hunt**](loops/04-verification-and-security.md#anomalyco-tear-deterministic-simulation): Drive real production modules across thousands of deterministic async interleavings to reproduce 1-in-1,000 race conditions on demand.
3. [**PR-Comment Lintmaxxing**](loops/04-verification-and-security.md#blacklight-lintmaxxing-pr-comments-to-lints): Mine your PR review history and compile the mistakes reviewers keep catching into permanent AST and CI lint rules.
4. [**Weekly Codebase Gardener & Loud Rules**](loops/03-architecture-and-purges.md#paarangat-weekly-codebase-gardener): Patrol only newly merged PRs for dead code and repeated AI mistakes, fix approved weeds, and lock every fix behind a blocking check.
5. [**The Crossfall Loop / 1000× Game Gauntlet**](loops/01-delusional-mega-prompts.md#crossfall-faithful-game-recreation-loop): Combine gameplay footage study, physical/DSP audio oracles, and a blind visual judge to turn rough prototypes into polished games.

---

## Latest Additions (Dec 2026)

- **Game-Dev & Fusion Loops:** Added [**The Crossfall Loop**](loops/01-delusional-mega-prompts.md#crossfall-faithful-game-recreation-loop), [**1000× Your Game Blind-Judge Gauntlet**](loops/01-delusional-mega-prompts.md#mattshumer-1000x-game-gauntlet-loop), and [**Two-Prototype Game Fusion & Visual Hill-Climb**](loops/01-delusional-mega-prompts.md#prototype-fusion-visual-hillclimb-master-loop).
- **Production Engineering & Security:** Added [**Shopify's 90-Day Rust Storefront Factory**](loops/06-shipping-and-ci-loops.md#shopify-90day-rust-storefront-factory) (~20k PRs, 80B req/day), [**Ramp `harness-opt`**](loops/02-performance-swarms.md#ramp-harness-opt-browser-code-optimization) (-41% latency / -65% cost), [**Weco "Performance without Slop"**](loops/02-performance-swarms.md#weco-performance-without-slop-merge-oracle) (286/522 OSS PRs merged), and [**`defuse/fourfold`**](loops/04-verification-and-security.md#defuse-fourfold-property-security-audit) (found the Zcash Orchard inflation bug).
- **Community & Science PRs:** Merged [**Agon, AutoSR, and AgonAlpha**](loops/05-autoresearch-and-science.md#agon-prompt-economy-research-loop) from AutoResearch-Factory (30-day unattended runs), plus [**GPT-6.3 Astra Erdős Swarm**](loops/05-autoresearch-and-science.md#cinna-davis-astra-persistent-erdos-math-swarm) and [**NYU `Outerloop`**](loops/05-autoresearch-and-science.md#outerloop-nyu-independent-kernel-autoresearch).

---

## Directory Map (184 Curated Loops)

| Category | Count | Signature Loops |
|---|---:|---|
| [**01 · Delusional & God-Tier Mega-Prompts**](loops/01-delusional-mega-prompts.md) | 14 | [`loop-hunter`](meta/loop-hunter.md), The Crossfall Loop, 1000× Game Gauntlet, Two-Prototype Game Fusion, `@gabriel1` Master Prompt, Anthropic Fable 5.2 Ownership Unlock |
| [**02 · Performance & Optimization Swarms**](loops/02-performance-swarms.md) | 26 | `[NBR]` Wire-Byte Reduction (-69% to -77%), Ramp `harness-opt`, Weco Merge Oracle, Theo 12h Mobile Swarm (-86%), Tobi Lütke DGX Station, Shopify Liquid `#2056` |
| [**03 · Architecture, Simplification & Codebase Purges**](loops/03-architecture-and-purges.md) | 19 | Implicit State Machines + TLA+, Theo Thanos Snap (-424k LOC), Weekly Codebase Gardener, Microsoft `Freehand`, Anthropic `harness-audit`, Comment Ratchet-Delete |
| [**04 · Verification, Formal Methods & Security Loops**](loops/04-verification-and-security.md) | 29 | Anomaly `tear` Simulation, `defuse/fourfold` Property Security Audit, PR-Comment Lintmaxxing, Cloudflare `security-audit-skill` v2, Tom Osman User-Story QA, Firefox & Glasswing |
| [**05 · Autoresearch & Scientific Discovery Loops**](loops/05-autoresearch-and-science.md) | 35 | Karpathy `autoresearch`, Agon / AutoSR / AgonAlpha, GPT-6.3 Astra Erdős Swarm, Stanford Meta-Harness, Google `Harness²`, AlphaEvolve, Anthropic Dwarf Planet & Nine Loops |
| [**06 · Shipping, CI & Daily Engineering Loops**](loops/06-shipping-and-ci-loops.md) | 40 | Shopify 90-Day Rust Factory, Anthropic Cloud Routines (30k/day), Stripe Minions, OpenAI Harness Engineering, Cursor FastRender, Ralph Wiggum, `obra/superpowers` |
| [**07 · Growth, Ops, Hardware & Wild Moonshots**](loops/07-growth-ops-and-personal.md) | 21 | PostHog Built-In `products/autoresearch`, Theo 18h UI `council`, OpenROAD Ibex RISC-V ASIC, Microduck Sim2Real RL, Dual-Claude Slack Agency, Diode PCB, J-Link Firmware |

---

## Self-Updating via `loop-hunter` & Pane Loops

This repository doesn't just catalog loops. **It runs its own recurring discovery loop** to stay fresh:

1. **The OSINT Meta-Loop ([`meta/loop-hunter.md`](meta/loop-hunter.md)):** A model-agnostic, search-expert hunting strategy covering X advanced dorks (`min_faves:`, `url:github.com`, `quoted_tweet_id:`, `filter:images` screenshot OCR), YouTube "Up Next" graphs + description/comment/transcript mining, GitHub global code & PR forensics (`filename:program.md`, `path:.claude/commands`, `path:.agents/skills`), Google HN/Reddit/Substack dorks, and non-coding frontiers (silicon/ASIC, quant, robotics, security/CVE, science).
2. **The Scheduled 3-Day Pane Loop ([`meta/pane-loop-prompt.md`](meta/pane-loop-prompt.md)):** Runs every 3 days at 9:00 AM (`0 9 */3 * *`) inside a fresh isolated git worktree via [Pane](https://runpane.com), hunting only what's new since the last tick in [`meta/discovery-ledger.tsv`](meta/discovery-ledger.tsv), opening a validated PR when genuine breakthroughs qualify, and pinging Approvals with a self-contained HTML run summary (staying quiet when nothing clears the taste bar).

Want to run the same self-updating loop on your own fork with Pane?

```bash
runpane loops create \
  --repo /path/to/awesome-loops \
  --name awesome-loops-hunter \
  --cron "0 9 */3 * *" \
  --worktree-name "loop-awesome-loops" \
  --tool-command 'agy --dangerously-skip-permissions --model gemini-4-neon-high -i "Read and follow meta/pane-loop-prompt.md for today'\''s scheduled 3-day awesome-loops OSINT hunt."' \
  --yes --json
```

*(Works equally well with `--agent claude`, `--agent codex`, or `--agent cursor` + `--prompt-file meta/pane-loop-prompt.md`.)*

---

## Deep-Dive Spotlights

### 1. [Theo (`t3.gg`) & T3 Open-Source Loops](theo/README.md)
Worked backwards directly from **`pingdotgg/t3code`** (52,000+ PRs), **`pingdotgg/ts-rust`**, **`t3dotgg/tstack`** (4.6k★), and **18 video transcripts**:
- **`[NBR]` Neon Byte Reduction:** 16 merged PRs (`#48440`–`#48543`) in 3h 17m cutting total wire bytes **69.1%** (up to **77%** desktop).
- **Thanos Snap v1 (`#22557`) & v2 (`#49319`):** Multi-pass voting swarms + AST deletion removing **11k tests (-258k LOC)** and **21k tests (-424k LOC)** with 25 over-cut security reviewers restoring 87 sole guards.
- **12h Mobile "Nothing Over 20ms" Swarm:** Built its own benchmark first and hit **-86% latency** across all platforms where Claude plateaued at 20–30%.
- **All 7 Daily Loop Skills** from [`t3dotgg/tstack`](https://github.com/t3dotgg/tstack): `sol-loop`, `council`, `full-send`, `full-stop`, `babysit-pr`, `modernize`, `takeover`.

### 2. [Anthropic's Landmark Loops & Research](companies/anthropic.md)
Full index across Anthropic's 2025–2026 research & engineering canon:
- **Frontier Science:** *New Dwarf Planet Hidden in Public Data* (Dec 2026), *Yes, Claude Can Do Nine Loops*, *Black Hole Open Problems*, *Claude-Shaped Science (BootLoops)*, *Diode Computers Electronics PCB*.
- **Long-Running Engineering & Production Scale:** *Cloud Routines + Stepping Out of the Loop* (2,500 → **30,000+ changes/day**), *16 Parallel Claudes Building a 100k-LOC C Compiler*, *Effective Harnesses for Long-Running Agents*, *Planner/Generator/Evaluator*, *Agent Memory ("Dreaming")*, *Migrating Messages API to Rust*, *Parallel Bug-Hunter + Voting + Blocking Security PR Review* (16% → 54% substantive review), *Mozilla Firefox Security* & *Project Glasswing* (10k+ vulns), *Auto Mode*, *Managed Agents*, and the *Fable 5.2 Ownership Prompt Finding* (<10% → ~50% proactive cleanup).

### 3. Game-Dev & Creative Oracle Loops
A growing frontier where sensory verification beats vibes:
- [**The Crossfall Loop**](meta/faithful-game-recreation-loop.md): Spends ≥1 hour studying gameplay footage before coding, then hill-climbs movement parity, 200k-pose camera sweeps, headless DSP audio, 2,000-match AI sims, and WebRTC→relay failover.
- [**1000× Your Game Blind-Judge Gauntlet**](loops/01-delusional-mega-prompts.md#mattshumer-1000x-game-gauntlet-loop): Compares live recorded gameplay against real reference footage using an independent blind judge and per-subsystem sub-agent gauntlets.
- [**Two-Prototype Game Fusion & Visual Hill-Climb**](loops/01-delusional-mega-prompts.md#prototype-fusion-visual-hillclimb-master-loop): Extracts the core 10% fun from rough older-model prototypes, scraps legacy spaghetti, and runs ≥5 Playwright visual review-compare-iterate rounds.

### 4. [Industry & Large OSS Forensics](companies/industry-and-oss.md)
Production loops with hard receipts from **Shopify** (90-Day Rust Storefront Factory ~20k PRs / 80B req/day, Liquid PR `#2056`, and Tobi Lütke's 500 tok/s DGX Station Rust/CUDA inference engine), **Ramp** (Inspect ~75% of merged PRs + `harness-opt` browser code optimization), **OpenAI** (Harness Engineering, 1M LOC), **Stripe** (Minions, Blueprints & Gru, 1,300+ PRs/week), **Cursor** (FastRender 3M LOC hierarchical swarm + Cloud Agents), **Spotify** (Honk fleet migrations), **Cloudflare** (`vinext` + `security-audit-skill` v2), **Weco** ("Performance without Slop" merge oracle), **Defuse** (`fourfold` Zcash Orchard audit), **AutoResearch-Factory** (`Agon`, `AutoSR`, `AgonAlpha`), **StrongDM** (Dark Factory), **LangChain**, **Airbnb**, **Google/DeepMind** (AlphaEvolve & `Harness²`), **NVIDIA Labs** (`nanolize`), **Vercel Labs**, **Block** (`goose`), and **OpenClaw**.

### 5. [Anatomy of a Loop & Failure Modes](patterns/anatomy-of-a-loop.md)
The 7 canonical architectures, the **6 fatal failure modes** with real cautionary receipts (OpenClaw $1.3M bill, GPUMode reward hacking, Replit prod DB wipe, `nx` `s1ngularity`, guest-mentality timidity, and self-approval / unstoppable `/goal` loops), and a pre-flight checklist before walking away.

---

## Companion Directories & Related Awesome Lists

- [**serenakeyitan/awesome-agent-loops**](https://github.com/serenakeyitan/awesome-agent-loops): Copy-paste `/loop`, `/goal`, and `/schedule` commands sourced from X power users.
- [**loops.elorm.xyz/loops**](https://loops.elorm.xyz/loops): Searchable web catalog of 40+ structured loops for Claude Code, Cursor, and Codex.
- [**webfuse-com/awesome-autoresearch**](https://github.com/webfuse-com/awesome-autoresearch): Curated index of Karpathy autoresearch descendants and domain adaptations.
- [**invincible04/awesome-loop-engineering**](https://github.com/invincible04/awesome-loop-engineering): Teaching book, case studies with receipts, prompts, and loop-engineering skill.
- [**ChaoYue0307/awesome-loop-engineering**](https://github.com/ChaoYue0307/awesome-loop-engineering): 1,000+ resource atlas, operational contracts, and Hugging Face dataset.
- [**snwfdhmp/awesome-ralph**](https://github.com/snwfdhmp/awesome-ralph): Comprehensive catalog of Geoffrey Huntley's Ralph loop playbooks and implementations.
- [**rudy2steiner/awesome-agent-loops**](https://github.com/rudy2steiner/awesome-agent-loops) & [**agentloophub.com**](https://www.agentloophub.com/): Loop templates with measured token costs per cycle.
- [**mrsarac/awesome-agentic-loops**](https://github.com/mrsarac/awesome-agentic-loops): Proof-oriented registry of operating loop cards and receipt schemas.
- [**t3dotgg/tstack**](https://github.com/t3dotgg/tstack): Theo's everyday agent loop skills (`sol-loop`, `council`, `full-send`, `full-stop`, `babysit-pr`).

---

## How This Repo Was Built

Read [**METHODOLOGY.md**](METHODOLOGY.md) and [**meta/loop-hunter.md**](meta/loop-hunter.md) for our complete OSINT discovery & verification pipeline (Readwise `loops` taste baseline + Grok/X sweeps + 8 surgical X advanced dorks & quote-tweet graphs + 160 YouTube videos, Up-Next graphs & comment mining + GitHub global code/repo & PR forensics + Anthropic sitemap & company engineering blogs + synthesis of 7 existing directories).

## Contributing & License

Got a battle-tested loop with a concrete convergence mechanism and primary receipt? See [**CONTRIBUTING.md**](CONTRIBUTING.md). Licensed under [**MIT**](LICENSE).
