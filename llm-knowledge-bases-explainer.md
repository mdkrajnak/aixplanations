% LLM Knowledge Bases: A File‑Centric, Compounding Workflow for LLM‑Assisted Research
% (Prepared for technically proficient readers)
% 2026-04-08

# Abstract
Large Language Models (LLMs) are often used either as stateless chat assistants or via Retrieval‑Augmented Generation (RAG) pipelines. Both can force repeated “reconstruction” of context and synthesis. *LLM Knowledge Bases*—popularized by Andrej Karpathy—treat the LLM as a **knowledge compiler** that incrementally converts raw sources into a persistent, human‑readable Markdown wiki. This paper introduces the concept, outlines a minimal setup, describes how it is used in practice, and provides a prompt appendix to bootstrap an implementation.

# 1. Motivation
Many technical professionals—whether writing software, designing systems, doing research, or leading technical programs—accumulate information over time: papers, specs, meeting notes, benchmarks, code snippets, and decisions. Traditional note‑taking systems are hard to keep consistent, and chat‑based LLM work often “resets” when a session ends.

RAG addresses this by retrieving relevant document chunks at query time, but it also introduces additional machinery (chunking, embeddings, vector stores) and can produce answers that are hard to audit because the retrieval and synthesis steps are indirect.

Karpathy’s proposal is pragmatic: for **small to medium corpora** (e.g., a focused topic area), modern LLMs can maintain an explicit *compiled* representation (a wiki) that is:

- **Readable** (plain Markdown files)
- **Auditable** (diffable, versionable, linkable)
- **Compounding** (each ingest and useful answer can be filed back)

Primary source: Karpathy’s “LLM Wiki” idea file. [https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). 

# 2. Core Idea (In One Paragraph)
Instead of repeatedly querying raw documents, an LLM Knowledge Base uses an LLM agent to **incrementally compile** incoming sources into a structured wiki—summaries, concept pages, indices, and cross‑links. Querying happens primarily against the compiled wiki, and valuable query outputs are stored back into it. Periodic “linting” runs keep the wiki consistent by detecting contradictions, gaps, stale claims, and missing links.

# 3. Minimal System Architecture
The simplest architecture is intentionally file‑centric:

- `raw/` — immutable source material (append‑only)
- `wiki/` — LLM‑maintained Markdown knowledge base
- `outputs/` or `derived/` — saved analyses, answers, reports (optional; often filed back into `wiki/`)
- `SCHEMA.md` (or `CLAUDE.md`, `AGENTS.md`) — the operating manual the LLM must follow

```mermaid
flowchart LR
  R["raw/Sources (append-only)"] --> C["LLM compiler agent (following SCHEMA.md)"]
  C --> W["wiki/Compiled Markdown wiki"]
  W --> Q["Query / analysis"]
  Q -->|file back| W
  W -->|periodic| L["Lint / health checks"]
  L --> W
```

**Why a schema file matters.** Karpathy emphasizes a dedicated “schema” document that defines conventions and workflows so the agent behaves like a disciplined maintainer rather than a generic chatbot. (See the “Schema layer” discussion in Karpathy’s gist.)

# 4. Setup: A Minimal, Practical Recipe
This section assumes you can manage files and run an LLM agent (a coding assistant, agentic CLI, or similar). No specific vendor is required.

## 4.1 Create the repository
1. Create a folder (ideally a Git repo).
2. Add directories: `raw/`, `wiki/`, and optionally `outputs/`.
3. Add a schema file at the repo root: `SCHEMA.md`.

## 4.2 Populate `SCHEMA.md`
Your schema is the “contract” that governs edits. Keep it short at first and evolve it as you learn.

Minimum contents:

- Directory roles and invariants (e.g., *never edit `raw/`*)
- Wiki page types (e.g., `Concept/`, `Sources/`, `Synthesis/`)
- Index file format (e.g., `wiki/index.md` listing pages + one‑line summaries)
- Ingest procedure (what to create/update per new source)
- Query procedure (how to answer and when to write an output page)
- Lint procedure (what to check and how to repair)

(Concrete prompt templates are provided in Appendix A.)

## 4.3 Ingest your first sources
Add a small set of high‑signal sources to `raw/` (start with 3–10 items). For web articles, clipping to Markdown and saving images locally can be helpful, but is optional.

Ask the agent to ingest one source at a time and update `wiki/` accordingly. Early on, a human‑in‑the‑loop review (skim the new pages and index updates) dramatically improves quality.

## 4.4 Establish an operating cadence
A sustainable cadence looks like:

- **Ingest**: when you add sources (daily/weekly)
- **Query**: whenever you have questions; file back important outputs
- **Lint**: periodically (e.g., weekly, or after every N ingests)

DAIR.AI’s write‑up frames this as a four‑phase loop (ingest → compile → query/enhance → lint/maintain), which maps well onto the file‑centric structure. [https://academy.dair.ai/blog/llm-knowledge-bases-karpathy](https://academy.dair.ai/blog/llm-knowledge-bases-karpathy).

# 5. How You Use It Day‑to‑Day
## 5.1 Asking better questions
With a compiled wiki, questions shift from “what did this paper say?” to “what is the current synthesized position across my sources?” Examples:

- “What are the main approaches, trade‑offs, and failure modes across the sources?”
- “Where do sources disagree, and what evidence supports each side?”
- “What’s missing—what concepts are referenced but not explained?”

## 5.2 Filing back outputs
A key behavior is to treat useful answers as artifacts:

- Save a comparison, decision record, or synthesis as a new page.
- Link it to the relevant concept pages.
- Update the index so it becomes discoverable.

Several secondary write‑ups emphasize this *compounding* loop: queries produce durable pages, not disposable chat output.

## 5.3 Linting and health checks
Linting is a structured pass where the agent:

- Finds contradictions between pages
- Identifies orphan pages (no inbound links)
- Detects “mentioned‑but‑missing” concepts
- Flags stale summaries when new sources supersede old claims

Karpathy describes this as a periodic health‑check cycle to keep the wiki coherent as it grows.

```mermaid
flowchart TB
  A["Add sources"] --> B["Compile into wiki"]
  B --> C["Ask questions"]
  C --> D["Save answers as pages"]
  D --> E["Lint: contradictions, gaps, links"]
  E --> B
```

# 6. Comparison with RAG (When to Use Which)
LLM Knowledge Bases are not a replacement for RAG at all scales.

**LLM Knowledge Base is a good fit when:**

- Your corpus is focused and moderate in size
- You want a readable, auditable knowledge artifact
- You value cumulative synthesis over maximum retrieval recall

**RAG is usually a better fit when:**

- Your corpus is large (many thousands of documents)
- Low‑latency query serving matters
- You need automated retrieval across many heterogeneous sources

A pragmatic path is to start with the compiled‑wiki approach, and add retrieval later if the index (or required page set) no longer fits comfortably in working context.

# 7. Limitations and Practical Safeguards
1. **Quality drift**: If the agent rewrites aggressively, it can introduce subtle errors. Mitigation: enforce “source‑of‑truth” rules, require citations, and keep diffs reviewable.
2. **Over‑summarization**: Compilers can lose nuance. Mitigation: prefer concept pages that include *claims + evidence + links to sources*.
3. **Scale ceiling**: Very large wikis may require hierarchy (multi‑level indices) or hybrid retrieval.
4. **Human responsibility**: Treat the wiki as an assistant‑maintained artifact, not an oracle—especially for decisions or factual claims.

# 8. Conclusion
LLM Knowledge Bases reframe an LLM from a stateless assistant into a persistent compiler that maintains a living, auditable wiki. For technically proficient individuals and small teams, this offers a low‑infrastructure way to build knowledge that compounds: ingest sources once, compile into structure, query against the structure, and continuously maintain consistency.

# References
- Karpathy, A. (2026). *LLM Wiki (idea file / pattern).* GitHub Gist. Retrieved 2026-04-08 from <https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f>.
- Saravia, E. (2026-04-03). *LLM Knowledge Bases.* DAIR.AI Academy. Retrieved 2026-04-08 from <https://academy.dair.ai/blog/llm-knowledge-bases-karpathy>.
- Walter, J. (2026-04-06). *Karpathy's LLM Knowledge Base: Build an AI Second Brain.* Codersera. Retrieved 2026-04-08 from <https://ghost.codersera.com/blog/karpathy-llm-knowledge-base-second-brain/>.
- Franzen, C. (2026-04-03). *Karpathy shares 'LLM Knowledge Base' architecture that bypasses RAG…* VentureBeat. Retrieved 2026-04-08 from <https://venturebeat.com/data/karpathy-shares-llm-knowledge-base-architecture-that-bypasses-rag-with-an/>.

# Appendix A. Prompt Pack (Templates)
These prompts are designed to be pasted into your LLM agent and adapted. Keep them in your repo (e.g., `prompts/`) and evolve them with your schema.

## A.1 SCHEMA.md starter (drop‑in)
Copy this into `SCHEMA.md` and adjust page types and naming conventions.

```text
# Knowledge Base Schema

## Directories
- raw/      : Source documents. Append-only. Never edit files here.
- wiki/     : Compiled knowledge. The agent may create/update files here.
- outputs/  : (Optional) Saved query results and reports.

## Invariants
- raw/ is the source of truth. Do not modify raw/.
- Every non-trivial claim in wiki/ should link to at least one source page.
- Prefer small, linkable pages over long monoliths.

## Wiki page types (suggested)
- wiki/index.md         : catalog of pages + one-line summaries
- wiki/concepts/*.md    : concept explanations, claims, evidence
- wiki/sources/*.md     : per-source summaries + key quotes/figures
- wiki/syntheses/*.md   : cross-source comparisons and conclusions

## Ingest workflow (when a new file appears in raw/)
1. Read wiki/index.md first.
2. Create or update a source summary in wiki/sources/.
3. Extract concepts; create/update concept pages in wiki/concepts/.
4. Add backlinks/cross-links between related pages.
5. Update wiki/index.md.
6. Record a short entry in wiki/log.md (optional).

## Query workflow
1. Read wiki/index.md.
2. Identify relevant concept/synthesis/source pages.
3. Answer using the compiled wiki; include links to supporting pages.
4. If the answer is likely to be reused, save it in wiki/syntheses/ and link it.

## Lint workflow (health check)
- Find contradictions, stale pages, missing links, orphan pages.
- Identify concepts mentioned but missing a concept page.
- Propose (and optionally apply) a minimal set of fixes.
```

## A.2 Ingest prompt (single source)
Use this after placing a new item into `raw/`.

```text
You are the Knowledge Base Compiler for this repository.
Follow SCHEMA.md exactly.

Task: Ingest the new source(s) in raw/.

Steps:
1) Read SCHEMA.md and wiki/index.md.
2) For each new raw file, create/update:
   - wiki/sources/<slug>.md (summary + key claims + pointers)
   - any impacted wiki/concepts/*.md
   - any needed wiki/syntheses/*.md if this source changes an existing synthesis
3) Add or repair links/backlinks.
4) Update wiki/index.md.

Rules:
- Do not edit files in raw/.
- Keep edits minimal; prefer targeted updates.
- When you add a claim, link to the source summary page that supports it.
Output: Provide a concise change log listing created/modified files.
```

## A.3 Query + file‑back prompt
Use this when you want an answer that becomes a durable artifact.

```text
Follow SCHEMA.md.
Question: <YOUR QUESTION>

Process:
1) Read wiki/index.md; choose relevant pages.
2) Read those pages; synthesize an answer.
3) Create a new page in wiki/syntheses/ named <date>-<slug>.md containing:
   - Short answer
   - Supporting evidence with links to concept/source pages
   - Open questions / TODOs (if any)
4) Add links from relevant concept pages back to this synthesis.
5) Update wiki/index.md.

Return:
- The answer
- The list of files created/updated
```

## A.4 Lint / health‑check prompt
Run weekly or after several ingests.

```text
You are running a Knowledge Base Lint pass. Follow SCHEMA.md.

Task:
1) Scan wiki/ for:
   - contradictions (pages making incompatible claims)
   - orphan pages (no inbound links)
   - concepts referenced but missing a concept page
   - stale summaries (newer sources supersede older claims)
2) For each issue:
   - describe it briefly
   - propose a fix
3) Apply safe, mechanical fixes immediately:
   - add missing links
   - create stub pages for missing concepts
   - update index entries
4) For risky edits (rewriting claims), stage the change and request review.

Output:
- Findings summary
- Files changed (with brief rationale)
- Files proposed for review
```

## A.5 “Don’t overfit” reminder prompt
Use this if the agent tends to over‑rewrite.

```text
Constraint: Prefer small, incremental edits.
Avoid global rewrites unless explicitly requested.
If you are uncertain, add a TODO note with links rather than rewriting.
Keep summaries faithful; do not invent facts.
```
