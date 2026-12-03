# Assessment by laguna-s-2.1

## Week 04 Requirements — Task 1
- Awarded: 5b out of 5b
- Commentary: The network is an 8-stage LangGraph pipeline (load_corpus → extract → consolidate → trace_and_coverage → detect_conflicts → prioritize → review → format_document) with 5 LLM-invoking nodes and 3 deterministic nodes. It is the most elaborate design in the cohort: a MODELS role→model map selects 4 distinct allowed models (gpt-4o-mini, gpt-5-mini, gpt-5.4-nano, gpt-6-luna), the consolidator/reviewer close a real feedback loop on review failures, and a deterministic trace_and_coverage node enforces ID uniqueness, source tracing, coverage and hallucination checking before the reviewer ever runs. All 5 ANS and all 9 OS requirements are met (5 ANS + 9 OS = 14/14; 2.0 + 2.97 = 4.97b, reported as 5b). The only minor gap is a one-line typo in `_consolidate_patch` (variable `k` vs `r["key"]` on the blacklist flag) that is cosmetic and does not affect assessment of the network design itself.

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

**ANS1** - nodes.py:100-120 (`extract_requirements`) — calls `structured("extractor", ExtractionResult)` and `llm.batch(...)`; nodes.py:124-138 (`consolidate`) — `structured("consolidator", ConsolidationResult).invoke(...)`; nodes.py:233-248 (`detect_conflicts`) — `structured("conflicts", ConflictResult).invoke(...)`; nodes.py:257-267 (`prioritize`) — `structured("prioritizer", PriorityResult).invoke(...)`; nodes.py:271-291 (`review`) — `structured("reviewer", ReviewResult).invoke(...)`. Five distinct nodes build a `ChatOpenAI`/`with_structured_output` model and invoke it, exceeding the minimum of three.

**ANS2** - nodes.py:65-82 (`load_corpus`) — reads the corpus with `Path.rglob`/`read_text` and no LLM; nodes.py:183-219 (`trace_and_coverage`) — regex/key-uniqueness/coverage computation with no LLM; nodes.py:317-419 (`format_document`) — renders and writes the markdown with no LLM. These three deterministic nodes perform file IO, validation and formatting without any model call.

**ANS3** - graph.py:26-27 (`add_conditional_edges("review", nodes.route_after_review, {"consolidate": "consolidate", "format_document": "format_document"})`) and nodes.py:294-301 (`route_after_review`) — the conditional edge routes back to `consolidate` (back edge) when the reviewer reports issues, and only exits to `format_document` when approved or the iteration limit is reached. This is a conditional edge plus a back edge to the consolidator, forming the feedback loop.

**ANS4** - nodes.py:30-36 (`MODELS` dict) — maps roles to `gpt-4o-mini` (extractor), `gpt-5-mini` (consolidator), `gpt-6-luna` (conflicts + reviewer) and `gpt-5.4-nano` (prioritizer), i.e. four distinct model identifiers, each overridden only via env vars and all taken from the Task_1.md allowed list. Four different models satisfy the minimum of three.

**ANS5** - graph.py:2 (`from langgraph.graph import END, START, StateGraph`), graph.py:9 (`StateGraph(State)`), graph.py:10-17 (`add_node` for all eight nodes), graph.py:19-28 (`add_edge`/`add_conditional_edges` and `g.compile()`). The network is built and compiled with LangGraph's `StateGraph` API.

**OS1** - nodes.py:317-419 (`format_document`) — accumulates one list `out` via a single renderer and writes exactly one stream to `requirements.md` (nodes.py:416-418), exposing it through `State["output_file"]`. A single structured document is produced and written.

**OS2** - nodes.py:323 (`ids = {r["key"]: f"REQ-{i:03d}" for i, r in enumerate(active, 1)}`) assigns a unique `REQ-###` identifier to every active requirement, and nodes.py:191-192 (`trace_and_coverage` dedupes/kebab-slugs keys) ensures the underlying keys are unique before numbering. Each requirement receives a unique identifier rendered in the document (e.g. `#### REQ-001: ...`).

**OS3** - prompts.py:35-42 (CONSOLIDATOR system prompt instructs merging semantically-same/overlapping raw requirements into one and lists `source_raw_ids`); prompts.py:98-100 (REVIEWER prompt checks for remaining duplicates); schemas.py:51-54 (`Merge` schema for dedup). The consolidator merges semantic duplicates and the reviewer flags any that remain.

**OS4** - schemas.py:32 (`source_raw_ids` field on `ConsolidatedReq`); nodes.py:327-328 (`sources()` resolves raw IDs to their source files); nodes.py:363 (rendered "**Sources:**" per requirement); nodes.py:393-397 (Appendix A traceability matrix mapping each document to its derived REQ IDs). Every requirement carries the list of input documents it was derived from and these are rendered.

**OS5** - schemas.py:11-13 (`ExtractedReq.name` short name + `description`) and schemas.py:29-30 (`ConsolidatedReq.name` + one-paragraph `description`); prompts.py:43-44 enforces "name: short descriptive name; description: one paragraph (3-6 sentences)". Each consolidated requirement has both a short name and a paragraph-long explanation.

**OS6** - schemas.py:85-88 (`PriorityAssignment` with the `Must/Should/Could/Won't` MoSCoW literal and rationale); nodes.py:307-314 (`PRIORITY_SCALE` table explaining each level, rendered as "Section 2. Priority scale (MoSCoW)"); nodes.py:362 (each requirement renders "**Priority:** ..."). The priority scale is explained in the document and every requirement has an assigned priority.

**OS7** - schemas.py:21-24 (`GlossaryTerm` with `term`, `definition`, `replaces` synonyms); prompts.py:45-46 (CONSOLIDATOR enforces one consistent vocabulary / "patron" not "user/customer/borrower"); prompts.py:67-79 (CONFLICT_CHECKER flags contradictions); prompts.py:96-100 (REVIEWER checks terminology and contradictions); nodes.py:347-352 (glossary rendered as "Section 3. Glossary"). A glossary normalises vocabulary and dedicated agents/review checks for inconsistency and conflicts.

**OS8** - prompts.py:18 (EXTRACTOR "Be exhaustive: do not skip requirements"); prompts.py:37 (CONSOLIDATOR "Every raw ID must end up EITHER in exactly one requirement's source_raw_ids OR in 'dropped'"); nodes.py:194 & 204 (`trace_and_coverage` computes `uncovered` raw IDs that were neither covered nor dropped); prompts.py:96-97 (REVIEWER checks completeness); nodes.py:404-413 (Appendix B completeness report listing uncovered statements). Nothing is silently dropped — uncovered statements are surfaced.

**OS9** - schemas.py:73-81 (`ConflictDecision` with `kind` ∈ {conflict, nonsensical, infeasible, out_of_scope}, `conflicts_with_key`, `reason`); nodes.py:233-248 (`detect_conflicts` produces the blacklist); nodes.py:369-391 (`format_document` Section 5 "Blacklist" with subsection 5.1 conflicting/nonsensical reasons and 5.2 non-requirements). Discarded requirements are recorded in a separate blacklist section with category and explanation.
