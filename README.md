# Suits: Antigravity Skills

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Platform: Google Antigravity](https://img.shields.io/badge/Platform-Google%20Antigravity-4285F4.svg)](https://antigravity.google)

A collection of **Google Antigravity** skills inspired by the TV series ***Suits***. First up is **Mike Ross**, a pure research and architectural problem-solving swarm skill built to find the strongest possible solution for your codebase.

---

## Available Skills

### Mike Ross (`mike-ross`) - Whole-Codebase Research & Architecture Swarm

Modeled after Harvey Specter's eidetic associate, **Mike Ross** is strictly a research and architecture specialist. Give him a hard problem (broken SEO, scaling bottlenecks, major architecture changes, legacy upgrades, or system expansions) and he will clarify your requirements, investigate the entire relevant codebase, consult his adviser on every tough trade-off, and run a 4-model independent review and testing loop until every single reviewer scores the design **above 9/10**.

#### Key Principles
- **Pure Research & Architecture**: Mike never modifies your project files and never writes `.md` files or plan documents on disk. Everything stays clean in chat and on the Antigravity swarm board.
- **Clarify First**: Before spinning up workers, Mike asks sharp clarifying questions whenever ambiguity could weaken the architecture.
- **Strict Model Allowlist**: Only the exact models specified below are used, with strict concurrency limits and automatic fallback when Claude Opus 5.5 (Medium) is unavailable.
- **Isolated Execution vs. Independent Review**: Executer & Researcher sub-agents talk **only** to Mike Ross (no cross-talk). Once research finishes, a completely separate 4-model Independent Reviewer & Tester panel audits the solution, debates directly with each other for speed and accuracy, and delivers batched advice at once.
- **Strict `> 9/10` Quality Gate**: Every active reviewer must score **strictly greater than 9/10** on every task. If any score is `9/10` or below, Mike loops with his adviser and researchers to fix all batched issues at once and resubmits (with a 4-round deadlock escalation safety valve).

---

## Architecture & Multi-Model Flow (v2.0.0)

```text
User <===> Main Orchestrator [MO]: Mike Ross (gemini-4-neon-high)
              │   • Only agent talking to User
              │   • Clarifies requirements first, makes every final decision
              │
              ├── Main Adviser [MA]: main-adviser (claude-opus-5-5-medium) [Max 1]
              │     • Consulted on every moderate or tough decision
              │     • Talks ONLY with MO
              │     └── Fallback Adviser [FA]: fallback-adviser (gemini-4-carbon-medium) [Max 1]
              │           • Used ONLY when claude-opus-5-5-medium is unavailable
              │
              ├── Executer & Researcher (STRICT hub-and-spoke: ONLY talk to MO, NO internal chat)
              │     ├── Tier 1 (Toughest & Moderate++):
              │     │     gemini-4-neon-low | gemini-4-neon-medium      [Max 2 at a single time]
              │     └── Tier 2 (Moderate, Easy & Testing/Diagnostic Commands):
              │           gemini-helium-low | medium | high             [Max 2 at a single time]
              │
              └── Independent Reviewer & Tester Panel (NO connection to Executer & Researcher)
                    ┌──────────────── direct peer debate & scoring ────────────────┐
                    ├── reviewer-carbon (gemini-4-carbon-medium)  [Max 1]          │
                    ├── reviewer-helium (gemini-helium-xhigh)     [Max 1]          │
                    ├── reviewer-neon   (gemini-4-neon-high)      [Max 1]          │
                    └── reviewer-opus   (claude-opus-5-5-medium)  [Max 1, skip if  │
                    │                    unavailable -> run with other 3]          │
                    └────── batched advice at once + > 9/10 gate to MO ────────────┘
```

| Layer | Roster Name | Exact Model IDs | Cap | Specialty |
| :--- | :--- | :--- | :--- | :--- |
| **Main Orchestrator** | `coordinator` (Mike Ross) | `gemini-4-neon-high` | 1 | Sole user dialogue, clarifying questions, decomposition, final decisions, final answer |
| **Main Adviser** | `main-adviser` | `claude-opus-5-5-medium` | Max 1 | Consulted on every moderate or tough decision with ifs, buts, or trade-offs |
| **Fallback Adviser** | `fallback-adviser` | `gemini-4-carbon-medium` | Max 1 | Used only when `claude-opus-5-5-medium` is unavailable or out of quota |
| **Executer & Researcher (Tier 1)** | `researcher-neon-1..2` | `gemini-4-neon-low`, `gemini-4-neon-medium` | **Max 2** | Toughest & Moderate++ research: architecture, databases, security, guardrails, complex root causes |
| **Executer & Researcher (Tier 2)** | `researcher-helium-1..2` | `gemini-helium-low`, `gemini-helium-medium`, `gemini-helium-high` | **Max 2** | Moderate/easy research, web searches, and read-only testing/diagnostic command execution |
| **Independent Reviewer 1** | `reviewer-carbon` | `gemini-4-carbon-medium` | **Max 1** | Independent architecture & compatibility review and scoring |
| **Independent Reviewer 2** | `reviewer-helium` | `gemini-helium-xhigh` | **Max 1** | Deep edge-case & diagnostic verification review and scoring |
| **Independent Reviewer 3** | `reviewer-neon` | `gemini-4-neon-high` | **Max 1** | Systems design, scaling & guardrail review and scoring |
| **Independent Reviewer 4** | `reviewer-opus` | `claude-opus-5-5-medium` | **Max 1** | Adversarial trade-off & risk review (omitted cleanly if Opus is unavailable) |

*No other models are permitted anywhere in the skill.*

---

## Installation

### Option 1: Install Globally as an Antigravity Plugin *(Recommended)*

Installing as a plugin bundles both the `mike-ross` skill (`/mike-ross`) and the automatic `"Hey Mike"` trigger rule (`rules/AGENTS.md`) across all workspaces.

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

---

## How to Use

Open any conversation in Antigravity and start with either:

- **Slash command:**
  ```text
  /mike-ross Investigate why our SEO rankings dropped after the Next.js App Router migration and design the cleanest fix.
  ```
- **Natural trigger:**
  ```text
  Hey Mike, we need to scale our order pipeline 10x without breaking v1 API clients. Research the codebase and bring me the best architecture.
  ```

### What Happens Next
1. **Clarify**: Mike switches to `gemini-4-neon-high`, checks your repo layout, and asks sharp clarifying questions if any requirement or trade-off is open.
2. **Research**: Mike dispatches non-overlapping Executer & Researcher sub-agents (max 2 Neon Low/Medium, max 2 Helium Low/Medium/High) in strict hub-and-spoke isolation to inspect code, verify root causes, and run read-only diagnostics/tests, then kills them.
3. **Advise**: Mike consults his Main Adviser (`claude-opus-5-5-medium`, fallback `gemini-4-carbon-medium`) on every moderate or tough decision and finalizes a candidate architecture.
4. **Independent Review Loop (`> 9/10` Gate)**: Mike spawns the 4-model Independent Reviewer & Tester panel (`gemini-4-carbon-medium`, `gemini-helium-xhigh`, `gemini-4-neon-high`, `claude-opus-5-5-medium`). They verify claims, debate directly with each other, and return batched advice at once with scores out of 10. If any reviewer scores `<= 9/10` on any task, Mike refines the solution and loops until every active reviewer exceeds `9/10` (escalating clearly if still deadlocked after 4 rounds).
5. **Final Delivery**: Mike kills all swarm agents and presents one complete, verified architectural blueprint directly in chat, without touching your code or writing any `.md` files.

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
| **Mike Ross** (`mike-ross`) | Pure whole-codebase research, architecture design & 4-model `> 9/10` review swarm | Available (v2.0.0) |
| **Harvey Specter** | High-stakes executive closer & decisive end-to-end delivery | Planned |
| **Louis Litt** | Meticulous code, security, performance & test-coverage auditor | Planned |
| **Donna Paulsen** | Context, memory, communication & workflow anticipation | Planned |
| **Jessica Pearson** | Release governance, PR sign-off & cross-repo strategy | Planned |

---

## Contributing

Issues, PRs, and ideas for new *Suits* skills or improvements to `mike-ross` are welcome. Please keep skills aligned with the [Google Antigravity Skills specification](https://antigravity.google/docs/skills.md).

## License

MIT (c) 2026 Krish. See [LICENSE](./LICENSE).
