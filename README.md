# Suits: Antigravity Skills

[![Version: 2.0.0](https://img.shields.io/badge/Version-2.0.0-brightgreen.svg)](https://github.com/itskrish008/antigravity-skills-suits/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Platform: Google Antigravity](https://img.shields.io/badge/Platform-Google%20Antigravity-4285F4.svg)](https://antigravity.google)

A collection of **Google Antigravity** skills inspired by the TV series ***Suits***. First up is **Mike Ross (`v2.0.0`)**, a pure whole-codebase research and architecture swarm skill that investigates hard engineering problems and loops through a 4-model independent review panel until every reviewer scores the design **above 9/10**.

---

## Available Skills

### Mike Ross (`mike-ross`) - Whole-Codebase Research & Architecture Swarm

Modeled after Harvey Specter's eidetic associate, **Mike Ross** is strictly a research and architecture specialist. Give him a tough problem, and he clarifies your requirements first, dispatches isolated research and diagnostic sub-agents across your codebase, consults his adviser on every moderate or tough trade-off, and passes the proposed solution through a 4-model Independent Reviewer & Tester panel until every active reviewer scores strictly above **9/10** on every task.

#### When to Use Mike Ross
- Fixing tricky **SEO / indexing / rendering** issues across a codebase
- Planning **10x-100x scaling**, bottleneck removal, or database redesigns
- Designing **major architecture changes, upgrades, expansions, or zero-downtime migrations**
- Auditing **legacy compatibility traps, hidden couplings, security, and guardrails** before writing code

#### When NOT to Use Mike Ross
- Writing `.md` files, plan documents, or documentation
- Making direct code edits or quick one-file bug fixes (Mike is strictly read-only research and architecture; he delivers one final verified blueprint directly in chat so your working tree stays untouched)

---

## Architecture & Multi-Model Flow (v2.0.0)

```mermaid
flowchart LR
    U[User] <--> MO["Main Orchestrator (MO)<br/>Mike Ross · gemini-4-neon-high"]
    MO <--> MA["Main Adviser (MA)<br/>claude-opus-5-5-medium"]
    MA -. "if unavailable" .-> FA["Fallback Adviser (FA)<br/>gemini-4-carbon-medium"]
    FA -.-> MO

    MO <--> RN["Executer & Researcher (Tier 1)<br/>gemini-4-neon-low / medium<br/>Max 2 concurrent · MO only"]
    MO <--> RH["Executer & Researcher (Tier 2)<br/>gemini-helium-low / medium / high<br/>Max 2 concurrent · MO only"]

    MO --> REV["Independent Reviewer & Tester Panel<br/>(Zero connection to Researchers · Peer debate enabled)"]
    subgraph REV_PANEL["4-Model Review & Scoring Panel (> 9/10 Gate)"]
        RC["reviewer-carbon<br/>gemini-4-carbon-medium (Max 1)"]
        RHE["reviewer-helium<br/>gemini-helium-xhigh (Max 1)"]
        RNE["reviewer-neon<br/>gemini-4-neon-high (Max 1)"]
        ROP["reviewer-opus<br/>claude-opus-5-5-medium (Max 1)"]
        RC <--> RHE
        RHE <--> RNE
        RNE <--> ROP
        ROP <--> RC
    end
    REV --> REV_PANEL
    REV_PANEL -- "Batched advice + scores (> 9/10 or loop)" --> MO
```

### Strict Model Allowlist

Only these exact Antigravity model IDs are permitted anywhere in `mike-ross`:

| Layer | Roster Name | Exact Model IDs | Cap | Specialty |
| :--- | :--- | :--- | :--- | :--- |
| **Main Orchestrator (MO)** | `coordinator` (Mike Ross) | `gemini-4-neon-high` | 1 | Sole user dialogue, clarifying questions, decomposition, final decisions, final answer |
| **Main Adviser (MA)** | `main-adviser` | `claude-opus-5-5-medium` | Max 1 | Consulted on every moderate or tough decision with ifs, buts, or trade-offs |
| **Fallback Adviser (FA)** | `fallback-adviser` | `gemini-4-carbon-medium` | Max 1 | Used only when `claude-opus-5-5-medium` is unavailable or out of quota |
| **Executer & Researcher (Tier 1)** | `researcher-neon-1..2` | `gemini-4-neon-low`, `gemini-4-neon-medium` | **Max 2** | Toughest & Moderate++ research: architecture, databases, security, guardrails, complex root causes |
| **Executer & Researcher (Tier 2)** | `researcher-helium-1..2` | `gemini-helium-low`, `gemini-helium-medium`, `gemini-helium-high` | **Max 2** | Moderate/easy research, web searches, and read-only testing/diagnostic command execution |
| **Independent Reviewer 1** | `reviewer-carbon` | `gemini-4-carbon-medium` | **Max 1** | Independent architecture & compatibility review and scoring |
| **Independent Reviewer 2** | `reviewer-helium` | `gemini-helium-xhigh` | **Max 1** | Deep edge-case & diagnostic verification review and scoring |
| **Independent Reviewer 3** | `reviewer-neon` | `gemini-4-neon-high` | **Max 1** | Systems design, scaling & guardrail review and scoring |
| **Independent Reviewer 4** | `reviewer-opus` | `claude-opus-5-5-medium` | **Max 1** | Adversarial trade-off & risk review (runs with the other 3 if Opus is unavailable) |

---

## Installation

### Prerequisites
- [Google Antigravity](https://antigravity.google) installed with **Swarm** enabled.

### Option 1: Install Globally as an Antigravity Plugin *(Recommended)*

Installing as a plugin bundles both the `mike-ross` skill (`/mike-ross`) and the automatic `"Hey Mike"` trigger rule (`rules/AGENTS.md`) across every workspace.

**Using the Antigravity CLI (`agy`):**
```bash
agy plugin install https://github.com/itskrish008/antigravity-skills-suits
```

**Or clone directly into your global plugins directory:**

- **macOS / Linux:**
  ```bash
  git clone https://github.com/itskrish008/antigravity-skills-suits.git ~/.gemini/config/plugins/antigravity-skills-suits
  ```
- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/itskrish008/antigravity-skills-suits.git "$HOME\.gemini\config\plugins\antigravity-skills-suits"
  ```

### Option 2: Install Globally as a Standalone Skill

- **macOS / Linux:**
  ```bash
  git clone https://github.com/itskrish008/antigravity-skills-suits.git /tmp/antigravity-skills-suits
  mkdir -p ~/.gemini/config/skills
  cp -r /tmp/antigravity-skills-suits/skills/mike-ross ~/.gemini/config/skills/
  ```
- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/itskrish008/antigravity-skills-suits.git "$env:TEMP\antigravity-skills-suits"
  New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills" | Out-Null
  Copy-Item -Recurse -Force "$env:TEMP\antigravity-skills-suits\skills\mike-ross" "$HOME\.gemini\config\skills\"
  ```

*(Optional: Append [`rules/AGENTS.md`](./rules/AGENTS.md) to `~/.gemini/config/GEMINI.md` so `"Hey Mike"` always triggers the skill deterministically.)*

### Option 3: Install for a Single Project (Workspace Scope)

```bash
mkdir -p .agents/skills
cp -r path/to/antigravity-skills-suits/skills/mike-ross .agents/skills/
```

### Upgrading from v1 to v2

If you installed via `git clone` into `~/.gemini/config/plugins/antigravity-skills-suits`, pull the latest `main` branch:
```bash
git -C ~/.gemini/config/plugins/antigravity-skills-suits pull origin main
```

---

## How to Use

Start any Antigravity conversation with either the slash command or natural greeting:

- **Slash command:**
  ```text
  /mike-ross Investigate why our SEO rankings dropped after migrating to Next.js App Router and design the best fix.
  ```
- **Natural trigger:**
  ```text
  Hey Mike, we need to scale our order pipeline 10x without breaking v1 API clients. Research the codebase and design the strongest architecture.
  ```

### What Happens Step by Step
1. **Clarify**: Mike switches to `gemini-4-neon-high`, checks your repo layout, and asks sharp clarifying questions if any requirement or trade-off is unclear.
2. **Research**: Mike dispatches non-overlapping Executer & Researcher sub-agents (max 2 Neon Low/Medium, max 2 Helium Low/Medium/High) in strict hub-and-spoke isolation to inspect code, verify root causes, and run read-only diagnostics/tests, then terminates them.
3. **Advise**: Mike consults his Main Adviser (`claude-opus-5-5-medium`, fallback `gemini-4-carbon-medium`) on every moderate or tough decision and builds a candidate architecture.
4. **Independent Review Loop (`> 9/10` Gate)**: Mike spawns the 4-model Independent Reviewer & Tester panel (`gemini-4-carbon-medium`, `gemini-helium-xhigh`, `gemini-4-neon-high`, `claude-opus-5-5-medium`). They verify claims against the codebase, debate directly with each other, and return one batched package of advice with scores out of 10. If any reviewer scores `<= 9.0/10` on any task, Mike refines the architecture and loops until every active reviewer scores strictly above `9.0/10` (with a 4-round deadlock escalation safety valve).
5. **Final Delivery**: Mike cleans up all swarm agents and delivers one complete, verified architectural blueprint directly in chat, leaving your repository completely untouched.

---

## Repository Structure

```text
antigravity-skills-suits/
├── plugin.json                                     # Antigravity plugin manifest (v2.0.0)
├── README.md                                       # Documentation & install guide
├── LICENSE                                         # MIT License
├── .agents/
│   └── skills.json                                 # Local workspace auto-discovery
├── rules/
│   └── AGENTS.md                                   # "Hey Mike" / "/mike-ross" trigger rule
└── skills/
    └── mike-ross/
        ├── SKILL.md                                # Main Mike Ross v2.0.0 playbook
        └── references/
            └── audit-checklists.md                 # Precedent, compatibility, scaling, SEO, security & >9/10 rubric
```

---

## Roadmap: The Suits Cast

| Character | Specialty | Status |
| :--- | :--- | :--- |
| **Mike Ross** (`mike-ross`) | Pure whole-codebase research, architecture design & 4-model `> 9/10` review swarm | Available (`v2.0.0`) |
| **Harvey Specter** | High-stakes executive closer & decisive end-to-end delivery | Planned |
| **Louis Litt** | Meticulous code, security, performance & test-coverage auditor | Planned |
| **Donna Paulsen** | Context, memory, communication & workflow anticipation | Planned |
| **Jessica Pearson** | Release governance, PR sign-off & cross-repo strategy | Planned |

---

## Contributing

Issues, PRs, and ideas for new *Suits* skills or improvements to `mike-ross` are welcome. Please keep skills aligned with the [Google Antigravity Skills specification](https://antigravity.google/docs/skills.md).

## License

MIT (c) 2026 Krish. See [LICENSE](./LICENSE).
