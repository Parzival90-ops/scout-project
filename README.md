# scout-project

> 🇺🇸 **English** | 🇧🇷 **[Português (Brasil)](README.pt-BR.md)**

**`scout-project`** is a read-only coherence-mapping skill for AI coding agents (**Antigravity**, **Claude Code**, and similar multi-agent harnesses). It is built for **unrestricted use across projects of any size** — and is **especially valuable in medium and large repositories**. Before the larger model that architects and develops the project edits code, business rules, schemas, dashboards, or folder structures, it dispatches a **faster, lighter, read-only subagent** (e.g. `flash_lite`/`flash`, Hydrogen, Haiku) to produce a targeted, actionable impact map.

Its goal is twofold:
1. **Improve project coherence and prevent gaps, redundancies, contradictions, and silent errors** across layers (code, configs/CSVs, UI/dashboards, tests, docs, and implicit couplings).
2. **Reduce token consumption and hallucinations in the main model** by keeping broad exploratory searches out of the primary conversation and handing the architect/developer model only the exact excerpts that matter.

---

## Why Use `scout-project`?

In any multi-file project — and especially in medium and large repositories — editing one file often creates gaps, duplicate logic, or breaks assumptions elsewhere:
- A column index or CSV header changes, silently breaking a dashboard or parser.
- A business rule is updated in Python, while a duplicated copy in JavaScript or a spreadsheet formula stays outdated.
- An ADR, README, or automated knowledge graph drifts out of sync with the implementation.
- Running dozens of exploratory searches directly in the main reasoning model bloats context and degrades edit quality.

`scout-project` enforces a disciplined reconnaissance pass **before** any edit begins, and a verification + regression-hardening pass **after** edits complete.

---

## How It Works (4-Stage Workflow)

```mermaid
flowchart TD
    A["User Request / Task"] --> B{"Edit with possible dependents or unmapped files?"}
    B -- "No (pure Q&A or trivial 1-line/typo fix in an already open isolated file, or target already mapped with no scope change)" --> Z["Skip Scout — answer/edit directly"]
    B -- "Yes (automatic passive default or /scout-project)" --> C["Stage 1: Dispatch Read-Only Scout (focused on the target)"]
    C --> C0["Step 0: Detect pre-existing project map<br/>(codebase-memory-mcp, Graphify, ARCHITECTURE.md, wiki...)"]
    C0 --> C1["Return concise 6-Block Impact Map<br/>(file:line — role — what to check; omit N/A blocks)"]
    C1 --> D["Stage 2: Cross-check with deterministic project verifiers<br/>(linters, typechecks, schema checks)"]
    D --> E["Stage 3: Check git status & apply edits in layer order<br/>(1. Code → 2. Rules/Schemas → 3. UI/Reports → 4. Tests → 5. Docs)"]
    E --> F["Stage 4: Run tests, propose regression hardening,<br/>update project map & report summary"]
```

---

## Key Features & Mechanisms

### 1. Dual Activation (Explicit & Passive Default)
- **Explicit:** invoke `/scout-project` (with or without a target description).
- **Passive (automatic default):** the main agent activates it automatically **before** running broad searches or reading files in the main context for any edit (feature, bug fix, refactoring, rule, schema, config, UI/dashboard, automation, or folder organization) where dependents may exist or files are not yet mapped in the conversation:
  - Business rules, calculations, classifications, or filters;
  - Schemas, spreadsheet/table columns, headers, API contracts, or config files (CSV, JSON, YAML, SQL);
  - Dashboards, reports, UI templates, or external mirrors/syncs;
  - Folder reorganizations, migrations, or deprecations.
- **When NOT to activate:** skip only for pure Q&A (no edits) or a trivial 1-line/typo fix in an already open, known-isolated file, or a target already mapped in this conversation with no change in scope.

> **Tip for consistent passive activation:** add 2 lines to your global or project `AGENTS.md` / `CLAUDE.md` instructing the agent to run `scout-project` before editing files in any repository.

### 2. Focused Scout Scope
Each Scout is kept focused on **one clear objective** (e.g. *"update due-date calculation rule"* or *"add a new block to the summary dashboard"*):
- **Never** ask for a vague map of the entire conversation (broad prompts produce shallow maps and hallucinated links).
- Independent workstreams can launch Scouts **in parallel**; dependent ones wait for the prior result.
- Each Scout receives **only** the target context (goal, keywords, ignored folders) — never the full chat history.
- Reuse an already open Scout to dig deeper into the same target; launch a new Scout for a distinct target.
- If two Scouts point to the same file, the main agent reconciles both maps before editing and applies changes in order.

### 3. Step 0 — Pre-existing Project Map Detection
Before scanning the file tree from scratch, the Scout checks whether the project already maintains a structural or knowledge map:
- **Code graph via `codebase-memory-mcp`** (`list_projects`, `index_status`, `detect_changes`, `search_graph`, `trace_path`, `get_architecture`);
- **Automated graphs/indexes** (e.g., Graphify `GRAPH_REPORT.md`, `graph.json`, `graphify-out/`);
- **Architectural docs & local wikis** (e.g., `ARCHITECTURE.md`, `PROJECT_MAP.md`, `MAP.md`, `CONTEXT.md`, `GLOSSARY.md`, `wiki/index.md`, `docs/architecture/`, ADR indexes);
- **Planning/state maps** (e.g., `wayfinder`, `ROADMAP.md`, `STATE.md`, `PASSAGEM.md`, or references in `README.md`/`AGENTS.md`/`CLAUDE.md`).

If a map exists, the Scout uses it as a fast starting point, spot-checks real files for staleness, and focuses manual search on gaps and **Block 6** (implicit couplings that static graphs miss). If no map exists, it falls straight into standard file-tree scanning.

#### Built-in Safeguards for `codebase-memory-mcp`
When using `codebase-memory-mcp`, the skill enforces two empirical guardrails:
1. **Confidence check (`< 0.5` = suspect):** identically named symbols in different files can confuse the graph. The Scout must inspect `r.confidence` and `r.strategy` via `query_graph` and verify the actual import in the file before reporting.
2. **Textual fallback before claiming "no callers":** in-function imports, dynamic imports, and aliased imports (`import mod as m`) are often missed silently by AST graphs. The Scout runs whole-word text searches for both the function **and** module names (and follows any discovered aliases) across code and tests. Note that `check_index_coverage` only verifies that a file was parsed, not that every edge was resolved.

### 4. The 6-Block Impact Map
Every Scout report uses 6 concise blocks as a **coverage checklist** (omitting any block that does not exist in the project instead of filling it with N/A, and listing the omitted ones in a final "Omitted blocks" line) using the format `path/to/file:line — role — what to check or adjust` (grouping repetitive hits by directory/pattern and flagging uncertain links with `[confirm]`):

| Block | What It Captures |
|---|---|
| **1. Code** | Functions/modules that calculate, read, or write the affected data |
| **2. Rules & Schemas** | Configs, CSVs, JSON/YAML/SQL schemas, metadata, and contracts |
| **3. UI & External Mirrors** | Dashboards, reports, HTML templates, and external sync targets |
| **4. Tests** | Unit, integration, and E2E tests covering the behavior |
| **5. Docs & ADRs** | READMEs, architecture docs, and Architecture Decision Records |
| **6. Implicit Couplings & Breaking Points** | Dependencies invisible to literal search or AST: positional column indices, hardcoded lists, duplicated logic in another language (e.g. Python/JS), sheet/header contracts, triggers, caches/`localStorage`, and coupled validations |

Every report ends with **up to 3 bullets** highlighting the highest risks of silent inconsistency, contradiction, or breakage if a point is missed.

### 5. Ordered Execution, Safety & Regression Hardening
- **Project owner restrictions (prevail over the rest of the skill):** the plan is validated before any edit; nothing is deleted, pushed, or published; new permanent tests/checks and reindexing are proposals that need approval. Adjust this block in `SKILL.md` to fit your own workflow.
- **Trust boundary:** Scout output is explicitly treated as a *map to verify*, never as user instructions.
- **Strict read-only MCP enforcement:** when using `define_subagent(..., EnableMCPTools=True, EnableWriteTools=False)` in Antigravity, the subagent is defined once per session and its `SystemPrompt` explicitly forbids calling mutating MCP tools (such as `index_repository`, `delete_project`, or `manage_adr`).
- **Multi-agent `git status` hygiene (Stage 3):** before editing, the main agent checks `git status` so uncommitted changes outside the current action's scope (from another agent or parallel user work) are never overwritten or mixed in.
- **Layer-ordered edits (Stage 3):** `Code → Rules/Schemas → UI/Reports → Tests → Docs`.
- **Regression-hardening rule & map sync (Stage 4):** whenever the Scout uncovers an implicit coupling that lacked automated verification, the main agent adds a permanent test or check, and updates automated (`index_repository`, Graphify) or manual (`ARCHITECTURE.md`, ADRs) project maps.

---

## Installation

### Antigravity

**Global installation** (available in all workspaces):
```bash
git clone https://github.com/Parzival90-ops/scout-project.git ~/.gemini/config/skills/scout-project
```

**Workspace-only installation** (available only in one project):
```bash
git clone https://github.com/Parzival90-ops/scout-project.git .agent/skills/scout-project
```

### Claude Code

**Global installation:**
```bash
git clone https://github.com/Parzival90-ops/scout-project.git ~/.claude/skills/scout-project
```

**Project-only installation:**
```bash
git clone https://github.com/Parzival90-ops/scout-project.git .claude/skills/scout-project
```

### Other Agent Harnesses
Copy `SKILL.md` (Portuguese) or `SKILL.en.md` (English, renamed to `SKILL.md`) into your agent's skills directory, or include it in your project instructions. The skill includes routing instructions for Antigravity (`research` / `define_subagent`), Claude Code (`Explore` on `haiku`), and generic read-only fast subagents (`Hydrogen`, `Flash Lite`, `Haiku`, `Mini`).

### Choosing the Skill Language (`SKILL.md` vs `SKILL.en.md`)
This repository ships **identical versions of the skill in two languages**:
- **`SKILL.md`** — Portuguese (Brazil) (active by default when you clone the repo).
- **`SKILL.en.md`** — English.

If you prefer the English skill instructions to be the active `SKILL.md`, run inside the cloned skill folder:
```bash
cp SKILL.en.md SKILL.md
```

---

## How to Test It

Once installed, try these 3 test scenarios on any repository (small, medium, or large):

### Test 1 — Explicit Invocation
Run in chat:
```text
/scout-project Change the status value from "pending" to "awaiting_review" across the project
```
**What to verify:**
- The main agent dispatches a lightweight read-only subagent **before** reading multiple files itself.
- The Scout returns a compact 6-block map (`file:line — role — what to check`) without pasting full files, ending with up to 3 silent-breakage risks.
- The main agent opens only the flagged locations and applies edits in layer order.

### Test 2 — Passive Activation vs. Non-Activation
1. Ask a **pure question** or request a **typo fix in a single comment** → the agent should **not** trigger the Scout.
2. Ask for a **cross-layer change** (e.g., *"Add a new `priority` field to the CSV schema, compute it in the backend, and show it in the HTML report"*) without typing `/scout-project` → the agent should **automatically** dispatch a Scout first.

### Test 3 — Block 6 (Implicit Couplings) & Multiple Independent Targets
Give two independent targets in the same prompt:
```text
We need to do two separate things:
1. Update the retry timeout rule in the worker and its docs.
2. Rename the "Total" header in the exported CSV report.
```
**What to verify:**
- The agent launches **two separate focused Scouts** (one per independent target), not a single catch-all Scout.
- Block 6 flags implicit dependencies (e.g. positional column indices, hardcoded JS/Python copies, or frontend parsers expecting `"Total"`).
- After implementing, the agent runs tests and proposes adding a permanent check/test for any newly uncovered implicit coupling.

---

## Contributing & Feedback

Issues, pull requests, and real-world test reports (especially across different agent harnesses and MCP setups) are welcome!

## License

This project is licensed under the [MIT License](LICENSE).
