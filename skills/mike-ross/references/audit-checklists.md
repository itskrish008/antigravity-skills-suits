# Mike Ross: Deep Audit Checklists & Scoring Rubric

Load this reference during research, adviser consultation, and independent
review whenever a case involves legacy compatibility, scaling, upgrades, SEO,
databases, or security guardrails.

---

## 1. Codebase Precedent & Hidden-Constraint Lenses

Before proposing any architectural change, verify what the codebase already
established:

- **Canonical Patterns**: How does the repo already handle errors, logging,
  dependency injection, configuration, async work, retries, caching, and
  testing? Match existing idioms unless there is an evidence-backed reason to
  change them.
- **Hidden Couplings**:
  - Implicit initialization order, singletons, module-level side effects, or
    global caches.
  - Reflection, code generation, dynamic imports, barrel files, or convention-
    based routing/loading.
  - Shared mutable state, database triggers, event listeners, webhooks, or
    background cron/queue consumers outside the obvious call graph.
- **Historical Context**: Check git history, comments, ADRs, and deprecated
  wrappers before removing or changing guarded code.

---

## 2. Backward-Compatibility & Migration Audit Matrix

Evaluate every surface that previous-generation clients, deployments, or data
still rely on:

| Surface | Failure Modes to Check | Safe Migration Patterns |
| :--- | :--- | :--- |
| **Public / Internal APIs** | Removed/renamed fields, stricter validation, changed error codes, altered defaults or ordering | Additive changes first; versioned routes/negotiation; thin compatibility adapter delegating to new core; deprecation window before removal |
| **Database & Stored Data** | Destructive column drops/renames, NOT NULL without backfill, enum narrowing, incompatible JSON/blob shapes | Expand-and-contract (add nullable -> dual-write -> backfill -> switch reads -> contract later); tolerant readers for legacy records |
| **Events, Queues & Caches** | Mixed-version producers/consumers during rolling deploys; stale cached shapes breaking new code | Versioned/key-prefixed cache keys; forward- and backward-compatible envelopes; ignore unknown fields cleanly |
| **Config, Env & CLI Flags** | Renamed env vars/flags, changed config defaults, breaking exit codes or stdout formats | Support legacy keys as aliases with explicit precedence and deprecation warnings |
| **SDK / Library Contracts** | Changed signatures, return types, thrown exceptions, side-effect timing, peer dependency bumps | Preserve legacy overloads/wrappers; keep default semantics unchanged; opt-in flags for breaking behavior |

### 20-Minute Rollback Litmus Test
Ask: *"If we deploy this change and roll back the binary 20 minutes later, will
data written during those 20 minutes still be readable by the previous version?"*
If not, redesign the rollout as multi-step expand-and-contract.

---

## 3. Scaling, Upgrades, Expansions & SEO Lenses

Evaluate the exact architectural problem class the user brought to Mike:

- **10x-100x Data & Traffic Growth**:
  - Check for N+1 queries, unbounded in-memory lists, full-table scans, missing
    pagination/streaming, lock contention, hot partitions, payload amplification,
    fan-out storms, and retry cascades.
- **Upgrades & Expansions**:
  - Isolate volatile rules, providers, or integrations behind narrow interfaces
    so future capabilities plug in without rewriting core orchestration.
  - Verify dependency graphs, breaking major-version shifts, runtime/SDK
    compatibility, and phased cutover boundaries.
- **SEO & Web Discoverability (When Applicable)**:
  - Verify SSR/SSG vs. client-only rendering, canonical tags, redirect chains
    (301 vs. 302), robots/noindex headers, XML sitemaps, structured data
    (JSON-LD), Core Web Vitals (LCP/CLS/INP), and metadata hydration across
    dynamic routes.
- **Anti-Over-Engineering Check**:
  - Prefer reversible, cleanly bounded abstractions over speculative frameworks.

---

## 4. Security, Database & Guardrail Lenses (`researcher-neon-*` Priority)

Whenever a case touches persistence, auth, external inputs, or trust boundaries:

- **Database & Data Integrity**:
  - Transaction boundaries, isolation levels, race conditions (TOCTOU, double
    writes, missing idempotency keys), lock escalation, index coverage on hot
    queries, and zero-downtime migrations (no full-table locks on hot tables).
- **Security & Trust Boundaries**:
  - Authentication vs. authorization (tenant/object-level checks at every entry
    point; never trust client-supplied IDs or roles).
  - Secret handling, injection surfaces (SQL, command, template, XSS, SSRF),
    and safe error responses (no sensitive leakage).
- **Guardrails & Failure Containment**:
  - Rate limits, payload bounds, timeouts, circuit breakers, and fail-closed
    edge validation.

---

## 5. Independent Reviewer & Tester Scoring Rubric (`> 9.0/10` Gate)

Every active reviewer (`reviewer-carbon`, `reviewer-helium`, `reviewer-neon`,
`reviewer-opus`) scores every task strictly on this scale:

- **9.5 - 10.0 / 10 (PASS)**: Verified directly against exact codebase lines
  and diagnostics; zero unverified assumptions; rock-solid backward
  compatibility and rollback plan; scales cleanly; enforces security/guardrails;
  clearly superior to alternatives; actionable file-level blueprint.
- **9.1 - 9.4 / 10 (PASS)**: Strong, evidence-backed architecture with complete
  coverage and only negligible, non-blocking trade-offs noted as residual risks.
- **8.0 - 9.0 / 10 (REVISE)**: Good direction, but contains at least one
  substantive gap (unverified assumption, missing edge case, partial rollback
  path, suboptimal scaling boundary, or tighter alternative exists).
- **< 8.0 / 10 (REVISE)**: Major architectural flaw, broken legacy contract,
  security/guardrail hole, hallucinated file/symbol reference, or misses core
  user requirements.
