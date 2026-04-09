% LLM Knowledge Bases for Software Projects: Compiled Wikis and Self‑Modifying Repositories
% (Follow‑on paper; consistent style with the introductory note)
% 2026-04-08

# Abstract
*LLM Knowledge Bases* treat an LLM as a compiler that incrementally converts raw material into a persistent, auditable Markdown wiki.
This follow‑on paper adapts the pattern for software projects where the **project itself** (source, tests, build scripts) lives in `raw/` alongside a `doc/` directory of project documentation, and a dedicated `wiki/` directory contains the compiled knowledge base. It also discusses a variation where the **entire repository becomes the wiki** and the system self‑modifies directly, replacing “compile raw→wiki” with “maintain the codebase itself.”

# 1. Motivation: Why apply this to software projects?
Software projects accumulate knowledge that is rarely captured well: architectural intent, trade‑offs, rationale behind APIs, operational runbooks, and failure postmortems. Teams often rely on scattered documents and tribal memory.

Karpathy’s core workflow—incrementally compiling sources into an interlinked Markdown knowledge base maintained by an LLM—maps well to a repository because the repo is already a versioned artifact with diffs, history, and review.
The goal is not to replace engineering judgment, but to reduce the “bookkeeping tax” of keeping docs, rationale, and cross‑references current.

# 2. Project‑Adapted Architecture
## 2.1 Directory layout
This variation treats the project as the source‑of‑truth corpus:

- `raw/` — the project codebase (append‑only *as a corpus*; changes come from normal development)
  - `raw/src/`, `raw/tests/`, `raw/build/`, etc.
  - `raw/doc/` — project‑specific documentation (design notes, ADRs, runbooks)
- `wiki/` — LLM‑compiled knowledge base about the project (indexes, concepts, summaries)
- `outputs/` (optional) — saved analyses, reviews, investigations (often filed back into `wiki/`)
- `SCHEMA.md` — the contract that governs how the LLM operates (conventions, workflows, safety rules).

This keeps the “raw sources” and “compiled view” separate—mirroring the original pattern of immutable sources + LLM‑maintained wiki.

```mermaid
flowchart LR
  P["raw/ Project + doc/"] --> C["LLM compiler (follows SCHEMA.md)"]
  C --> W["wiki/ Compiled project KB"]
  W --> Q["Questions: design, onboarding, debugging"]
  Q -->|file back| W
  W -->|periodic| L["Lint: drift, gaps, contradictions"]
  L --> W
```

## 2.2 What goes in `wiki/`?
A useful `wiki/` for a software project typically contains:

- `wiki/index.md` — catalog of all wiki pages with one‑line summaries
- `wiki/architecture/` — system overview, module boundaries, dependency maps
- `wiki/components/` — per‑component purpose, APIs, invariants, owners
- `wiki/interfaces/` — public interfaces, wire formats, versioning policy
- `wiki/operations/` — runbooks, common failures, dashboards, SLOs
- `wiki/decisions/` — ADR summaries and links back to `raw/doc/`
- `wiki/glossary.md` — shared terms, abbreviations, domain concepts

This structure is intentionally human‑readable and diff‑friendly, consistent with the “Markdown as the substrate” approach.

# 3. How compilation works in a repo context
## 3.1 Ingest signals: what triggers compilation?
Unlike a personal reading workflow, a software project changes continuously. The compiler loop is best driven by predictable events:

- **On merge / main branch update**: re‑compile impacted areas.
- **On doc changes (`raw/doc/`)**: refresh decision and architecture summaries.
- **On interface changes (public APIs, schemas)**: update interface and compatibility pages.
- **On incidents / postmortems**: ingest new runbooks, failure modes, and lessons.

The design principle is still incremental compilation: update only what the change affects, rather than rewriting the wiki from scratch.

## 3.2 Mapping code to wiki pages
A practical method is to define “page ownership rules” in `SCHEMA.md`:

- A directory or package maps to a wiki component page.
- Public interfaces map to wiki interface pages.
- Each ADR in `raw/doc/adr/` maps to a concise wiki decision entry.
- Each major subsystem has an “invariants” section (what must always be true).

This prevents the wiki from becoming a bag of summaries and encourages a stable, navigable structure.

## 3.3 Linting: preventing drift between code and wiki
In software projects, the most common failure mode is drift: docs diverge from reality.
A lint pass can be defined to check for:

- Components referenced in docs but missing in the wiki
- APIs described in wiki pages that no longer exist in code
- Invariants or operational procedures that contradict code or `raw/doc/`
- Orphan pages and missing backlinks

Karpathy’s workflow explicitly calls for periodic health checks to detect inconsistencies and fill gaps; the same mechanism applies here.

```mermaid
sequenceDiagram
  participant Dev as Developer
  participant Repo as raw/ (project + doc)
  participant Agent as LLM Compiler
  participant Wiki as wiki/

  Dev->>Repo: Merge change (code/doc)
  Agent->>Repo: Read diff + relevant files
  Agent->>Wiki: Update affected pages + index
  Agent->>Wiki: Lint: detect drift & add TODOs
  Dev->>Wiki: Review + use for onboarding/debugging
```

# 4. Usage patterns that work well for teams
## 4.1 Onboarding and “how things work”
A compiled wiki gives newcomers a consistent starting point: system overview → components → interfaces → operational basics. The index page is designed to be read first, then used as a map for targeted drilling.

## 4.2 Design reviews and architecture evolution
When a change proposal arrives, the agent can:

- summarize the current architecture and invariants
- list impacted components and interfaces
- identify relevant prior decisions and their rationale
- produce a short “diff‑aware” analysis that is filed back into `wiki/decisions/`

This aligns with the broader loop where useful answers become persistent pages, not transient chat output.

## 4.3 Debugging and incident response
Over time, the wiki becomes a corpus of:

- failure modes and mitigations
- “if you see X, check Y” heuristics
- links from log signatures or metrics to relevant components

A key advantage of file‑based artifacts is auditability: a runbook change can be code‑reviewed and tracked like any other update.

# 5. Variation: The repository *is* the wiki (self‑modifying mode)
The original pattern separates immutable sources (`raw/`) from compiled knowledge (`wiki/`).
A more aggressive variation collapses that boundary:

- The repo is treated as a living knowledge artifact.
- The agent edits **code and docs directly** to keep them coherent.
- “Compilation” becomes continuous refactoring, comment/doc updates, and structure maintenance.

## 5.1 Why consider this?
For many teams, the most valuable knowledge belongs next to the code: docstrings, module READMEs, ADRs, and runnable examples. If an agent can keep these synchronized, there is less duplication between wiki pages and code comments.

This variation is consistent with Karpathy’s emphasis that the LLM can do the maintenance work humans avoid; it simply moves the maintained artifact from a separate wiki to the project itself.

## 5.2 Risks and guardrails
Self‑modifying mode increases risk because the agent can change behavior, not just documentation.
Practical safeguards include:

- **Patch‑only workflow**: the agent proposes changes as diffs; humans approve.
- **CI gating**: no merge without tests, lint, and build passing.
- **Scope limits**: default to docs and comments; require explicit permission to change runtime code.
- **Traceability**: every change links to a rationale entry (e.g., a short note in `raw/doc/` or `wiki/`).

This is a natural extension of the “schema” concept: the operating manual must be stricter when the agent can edit production code.

```mermaid
flowchart LR
  A["Repo as wiki (code+docs)"] --> B["LLM maintainer (strict schema + patch workflow)"]
  B --> C["Proposed diffs"]
  C --> D["CI + review"]
  D -->|merge| A
```

## 5.3 A hybrid approach (often best)
Many teams adopt a hybrid:

- Keep a dedicated `wiki/` for higher‑level syntheses and onboarding maps.
- Keep “close‑to‑code” documentation (READMEs, docstrings, ADRs) in `raw/doc/` and the code tree.
- Allow self‑modification primarily for documentation updates; treat code edits as exceptional.

This preserves the clarity of a compiled view while minimizing drift between code and explanations.

# 6. Practical schema additions for software projects
Compared to personal knowledge bases, software repos benefit from additional rules:

- **Citation policy**: when the wiki makes a claim about behavior, link to a file path + symbol (or an ADR) as evidence.
- **Change‑aware compilation**: prefer reading diffs and impacted modules over scanning the whole repo each time.
- **Naming conventions**: stable slugs for components and interfaces.
- **Security boundary**: never exfiltrate secrets; treat `.env`, keys, and credentials as restricted.

These are expressed as constraints in `SCHEMA.md` and enforced via the prompts in Appendix A.

# 7. Conclusion
For software projects, LLM Knowledge Bases can act as a continuously updated, auditable “project brain” built from the repo itself. Keeping `raw/` (project + `doc/`) separate from a compiled `wiki/` makes the system safer and easier to audit. A self‑modifying variation can further reduce duplication by maintaining the repo directly, but it requires stricter controls (patch workflows, CI gating, and scope limits). In both cases, the key enabling mechanism is the schema‑driven, incremental maintenance loop.

# References
- Karpathy, A. (2026). *LLM Wiki (idea file / pattern).* GitHub Gist. Retrieved 2026-04-08 from <https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f>.
- Walter, J. (2026-04-06). *Karpathy's LLM Knowledge Base: Build an AI Second Brain.* Codersera. Retrieved 2026-04-08 from <https://ghost.codersera.com/blog/karpathy-llm-knowledge-base-second-brain/>.
- Saravia, E. (2026-04-03). *LLM Knowledge Bases.* DAIR.AI Academy. Retrieved 2026-04-08 from <https://academy.dair.ai/blog/llm-knowledge-bases-karpathy>.

# Appendix A. Prompt Pack (Software‑Project Edition)
These templates assume a repo layout with `raw/` (project + `doc/`) and `wiki/` (compiled KB). They are intentionally vendor‑neutral.

## A.1 `SCHEMA.md` starter (software project)
```text
# Project Knowledge Base Schema

## Repository layout
- raw/       : The software project (source, tests, build scripts).
- raw/doc/   : Project documentation (ADRs, runbooks, design notes).
- wiki/      : Compiled knowledge base maintained by the agent.
- outputs/   : (Optional) Saved analyses; file back important items to wiki/.

## Safety & invariants
- Never modify files in raw/ as part of compilation.
- Do not introduce or copy secrets into wiki/.
- Prefer minimal, targeted edits; avoid broad rewrites.

## Evidence policy
- When the wiki asserts behavior, link to:
  - a source file path + symbol name, and/or
  - an ADR or doc in raw/doc/.

## Wiki structure (recommended)
- wiki/index.md
- wiki/architecture/overview.md
- wiki/components/<component>.md
- wiki/interfaces/<interface>.md
- wiki/operations/<runbook>.md
- wiki/decisions/<adr-summary>.md

## Ingest / compile triggers
- On new merge or significant change: update affected wiki pages.
- On raw/doc/ updates: refresh decision and runbook summaries.

## Compilation workflow
1) Read wiki/index.md.
2) Read the change set (diff) or the specified modules.
3) Update component/interface pages impacted.
4) Update architecture overview if boundaries changed.
5) Add/repair links.
6) Update wiki/index.md.

## Lint workflow (weekly)
- Find drift: wiki claims inconsistent with code/docs.
- Find missing pages for referenced components/APIs.
- Find orphan pages; add backlinks.
- Add TODOs rather than guessing when uncertain.
```

## A.2 Compile prompt (diff‑aware)
```text
You are the Project Knowledge Base Compiler.
Follow SCHEMA.md exactly.

Input:
- The repo contains raw/ (project) and wiki/ (compiled KB).
- You will be given either:
  (a) a git diff / list of changed files, or
  (b) a set of modules to refresh.

Task:
1) Read SCHEMA.md and wiki/index.md.
2) Read the diff (or specified files) and any directly referenced docs.
3) Update only the affected wiki pages:
   - wiki/components/*
   - wiki/interfaces/*
   - wiki/architecture/overview.md (if boundaries changed)
   - wiki/decisions/* (if ADR/doc changes)
4) Add evidence links (file paths/symbols or raw/doc references).
5) Update wiki/index.md.

Rules:
- Do not edit raw/.
- If uncertain, add a TODO with a pointer to the ambiguous code/doc location.
Return:
- A concise change log (created/updated files + 1-line rationale each).
```

## A.3 Query + “file back” prompt (project)
```text
Follow SCHEMA.md.
Question: <YOUR QUESTION>

Process:
1) Read wiki/index.md.
2) Identify relevant pages; read them.
3) Answer concisely with links to supporting wiki pages.
4) If the answer is reusable, write it to wiki/syntheses/<date>-<slug>.md and
   link it from the relevant component pages.
5) Update wiki/index.md.

Return:
- The answer
- Files created/updated
```

## A.4 Lint prompt (drift and completeness)
```text
Run a Knowledge Base Lint pass. Follow SCHEMA.md.

Task:
1) Check for drift: wiki statements that contradict code or raw/doc/.
2) Check completeness: referenced components/APIs without pages.
3) Check navigation: orphan pages, broken links, missing index entries.

Actions:
- Apply safe fixes (links, index entries, stub pages).
- For behavior changes, do not guess; add TODOs with pointers.

Output:
- Findings summary
- Fixes applied (files changed)
- Items requiring human review
```

## A.5 Self‑modifying mode prompt (patch‑only)
Use only if you adopt the “repo is the wiki” variation.

```text
You are in SELF‑MODIFYING MODE.
You may propose changes to raw/ and raw/doc/, but you must follow these rules:

- Propose changes as a patch (diff) only; do not assume they are merged.
- Default scope: documentation, comments, READMEs, ADRs.
- Any runtime code change requires an explicit instruction from the user.
- Every change must include a short rationale and point to evidence.
- Ensure CI/tests would pass; if not sure, mark the patch as REQUIRES TEST.

Task: <DESCRIBE THE MAINTENANCE/CHANGE>
Return:
- Proposed diff
- Rationale
- Risk notes
- Suggested verification steps
```
