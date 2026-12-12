# Assessment by mimo-2.6-flash

## Week 04 Requirements — Task 1
- Awarded: 5b out of 5b (raw sum 4.97b = 5 x 0.4 ANS + 9 x 0.33 OS, reported as 5b)
- Commentary: The network is an 8-node LangGraph pipeline (load → extract → consolidate → deterministic trace/coverage → conflict detection → prioritize → review → format) with 5 LLM nodes running on 4 distinct allowed OpenAI models and 3 deterministic nodes, plus a review→consolidate feedback loop bounded by an iteration cap. All 5 ANS and all 9 OS requirements are met: the single output document carries unique REQ-### IDs, per-requirement source-file tracing (with a traceability matrix), MoSCoW priorities with an explained scale, a glossary for vocabulary consistency, a deterministic completeness report, and a two-part blacklist with reasons. Notable strengths are the deterministic ID/coverage validation (hallucinated raw IDs are filtered in code) and the incremental patch mode of the feedback loop; the only minor weaknesses are that report.md design notes are very terse (in Slovak) and no explicit word-count enforcement exists for the paragraph requirement, both of which are still covered by schema/prompt/reviewer rules.

| SPEC | IS_MET | POINTS | COMMENTARY |
|---|---|---|---|
| ANS1. At least 3 agentic (LLM-invoking) nodes | Yes | 0.4 | |
| ANS2. At least 1 deterministic (non-AI) node | Yes | 0.4 | |
| ANS3. At least 1 feedback loop | Yes | 0.4 | |
| ANS4. At least 3 different LLM models | Yes | 0.4 | |
| ANS5. Implemented in Python's LangGraph framework | Yes | 0.4 | |
| OS1. Single structured document | Yes | 0.33 | |
| OS2. Unique identification of each requirement | Yes | 0.33 | |
| OS3. No (semantically) duplicate requirements | Yes | 0.33 | |
| OS4. Tracing - for each requirement, from which input documents was it derived? | Yes | 0.33 | |
| OS5. Each requirement should have a short descriptive name and a paragraph-long explanation | Yes | 0.33 | |
| OS6. Each requirement should have assigned its priority; priority scale should be explained in the document | Yes | 0.33 | |
| OS7. Consistency across requirements - consistent language and vocabulary, no semantically contradictive/conflicting requirements | Yes | 0.33 | |
| OS8. Completeness - Make sure not to ignore requirements from the input documents | Yes | 0.33 | |
| OS9. Blacklist - if an identified requirement is discarded because it is confiting, or nonsensical, it should also be recorded in separate section with explanation why it was discarded | Yes | 0.33 | |

### Evidence for each met requirement

<!-- For every met requirement, provide:
     **ANSx / OSx** - <file:line> — <symbol/function/field/prompt-line> — <one sentence explaining why this satisfies the requirement>
     Leave COMMENTARY blank in the table for met rows; only fill COMMENTARY for rows that are NOT met.
-->

**ANS1** - `graph.py:11-16` — `g.add_node("extract_requirements" | "consolidate" | "detect_conflicts" | "prioritize" | "review", ...)` — Five registered nodes build a model and invoke it via `structured(...)`/`llm.batch(...)` (`nodes.py:100-111, 124-138, 233-248, 257-267, 271-291`), far exceeding the required 3 agentic nodes.

**ANS2** - `nodes.py:66-82, 183-219, 317-419` — `load_corpus`, `trace_and_coverage`, `format_document` (declared deterministic in `graph.py:10,13,17`) — These nodes do only file IO, regex, counter/coverage math and Markdown rendering with no LLM call anywhere in their bodies.

**ANS3** - `graph.py:26-27` — `g.add_conditional_edges("review", nodes.route_after_review, {"consolidate": ..., "format_document": ...})` with the router at `nodes.py:294-301` — The reviewer node checks the consolidator's output and, when not approved (and the iteration cap is not hit), routes back to `consolidate`, forming a genuine feedback loop confirmed by the back edge `review -.-> consolidate` in `output/graph.mmd:23`.

**ANS4** - `nodes.py:30-36` — `MODELS = {"extractor": "gpt-4o-mini", "consolidator": "gpt-5-mini", "conflicts": "gpt-6-luna", "prioritizer": "gpt-5.4-nano", "reviewer": "gpt-6-luna"}` — The per-role model map uses 4 distinct model identifiers (gpt-4o-mini, gpt-5-mini, gpt-6-luna, gpt-5.4-nano), all from the allowed list in `Task_1.md:6-13`, satisfying the ≥3 requirement.

**ANS5** - `graph.py:2,9,29` — `from langgraph.graph import END, START, StateGraph` → `StateGraph(State)` + `add_node`/`add_edge`/`add_conditional_edges` + `g.compile()` — The graph is built and compiled entirely with the LangGraph framework, and `main.py:23-34` invokes it with `app.invoke(...)`.

**OS1** - `nodes.py:317,416-419` — `format_document()` writes a single `output/requirements.md` — One deterministic renderer assembles the whole SRS (intro, priority scale, glossary, requirements, blacklist, appendices) into one structured document, as present in `output/requirements.md`.

**OS2** - `nodes.py:190-192,323` — `seen_keys[key] += 1 ... r["key"] = key if seen_keys[key] == 1 else f"{key}-{seen_keys[key]}"` and `ids = {r["key"]: f"REQ-{i:03d}" ...}` — Uniqueness of requirement keys is enforced deterministically in code (dedup suffix) and final IDs are sequential `REQ-###`, additionally requested as a "unique kebab-case slug" in `prompts.py:47` and `schemas.py:28`.

**OS3** - `prompts.py:35-40` — CONSOLIDATOR rule "Merge raw requirements that are semantically the same or overlapping into ONE requirement" — Semantic-duplicate merging is instructed at consolidation, again in patch mode (`prompts.py:59-60`), checked by the REVIEWER (`prompts.py:98`), and cross-checked deterministically via `raw_ids_in_multiple_requirements` fed back to the reviewer (`nodes.py:205,285`).

**OS4** - `schemas.py:32` — `ConsolidatedReq.source_raw_ids: List[str]` resolved to filenames by `nodes.py:327-328` (`sources()`) and rendered per requirement at `nodes.py:363` (`- **Sources:** ...`) plus a full per-document traceability matrix in Appendix A (`nodes.py:393-397`); hallucinated raw IDs are even filtered out in code (`nodes.py:193-194`).

**OS5** - `prompts.py:43-44` / `schemas.py:29-30` — "name: short descriptive name; description: one paragraph (3-6 sentences) explaining what the system shall do, who needs it and why" — Both fields are mandatory in the schema, prompted as a paragraph-length explanation, rendered as heading + paragraph (`nodes.py:361-365`), and re-checked by the reviewer ("each requirement has a clear name and a paragraph-long explanation", `prompts.py:100`); the actual output confirms it (e.g. `output/requirements.md:39-44`).

**OS6** - `nodes.py:305-314,345-346,362` — `PRIORITY_SCALE` (MoSCoW table) written under "## 2. Priority scale (MoSCoW)" and `- **Priority:** ...` per requirement — Priorities come from the `Literal["Must","Should","Could","Won't"]` schema (`schemas.py:87`) assigned by the PRIORITIZER prompt (`prompts.py:81-89`), and the document explains the full scale in its own section (`output/requirements.md:11-20`).

**OS7** - `prompts.py:45-46,49` — CONSOLIDATOR rule "Use one consistent vocabulary: write in 'The system shall ...' style and use the glossary terms everywhere" — Consistency is addressed by the enforced glossary (rendered as §3 in `nodes.py:347-352`), by the CONFLICT_CHECKER that blacklists contradicting requirements (`prompts.py:67-79`), and by the REVIEWER's consistency check ("same terminology everywhere, no remaining contradictions", `prompts.py:99`).

**OS8** - `nodes.py:204,279-285` — `uncovered = sorted(raw_ids - set(used) - dropped_ids)` fed to the reviewer, plus `prompts.py:37` "Every raw ID must end up EITHER in exactly one requirement's source_raw_ids OR in 'dropped'" — Completeness is guaranteed by an exhaustive extractor prompt (`prompts.py:16-18`), a deterministic coverage computation, a patch-mode rule that every uncovered raw ID must be handled (`prompts.py:63`), and an Appendix B completeness report that lists any still-uncovered statements so nothing is silently lost (`nodes.py:400-413`).

**OS9** - `schemas.py:73-78` / `nodes.py:369-391` — `ConflictDecision(kind, conflicts_with_key, reason)` from `detect_conflicts` rendered under "## 5. Blacklist (discarded requirements)" with `- **Why discarded:** {reason}` — Discarded requirements are recorded in a separate section with an explanation (§5.1 conflict/nonsensical/infeasible/out-of-scope from the conflict agent, §5.2 non-requirement statements), as confirmed by `output/requirements.md:354-377` (12 blacklisted items with reasons).
