# Assessment by human lecturer

# Week 03 Prompting
- Awarded: 3.5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1b
- Commentary: I appreciate trying out prompts in Slovak; few-shot is a nice choice; usually, in framework-abiding prompts, sections are explicitly named (usually in capitals, corresponding to letters in framework)

## Task 2
- Awarded: 0.5b
- Commentary: no visualisation

## Task 3
- Awarded: 1b
- Commentary: having metrics that negate influence of edge cases may be very helpful in many cases (such as mutation ratio vs. test strength when assessing quality of unit tests)

## Task 4
- Awarded: 1b
- Commentary: I appreciate that this report was apparently not AI-generated; we are however missing graphs (my favorite are violin plots - you see distribution of data, quartiles, and median all in one graph) and statistical significance comparison (you need statistical tests to determine normality of data samples, then tests to determine data significance of differences between data samples)

# Week 04 Requirements
- Awarded: b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: b
- Commentary: cool that you found and generated the LangGraph's diagram of network topology; maybe prompts would be easier to manage in some text/JSON files rather than .py file; nice that you separate graph declaration and implementation of is nodes into separate files; I had not known the could/should/... scale had an actual name (Moscow), thanks for this; deterministic trace and coverage are cool (and attempt to catch hallucinated ids - if you're curious check 'ChatGPT is bullshit' paper about hallucination vs. bullshit commentary on naming made-up output); per-role LLM config is nice, along with reasoning/hints for model choice; overall, your network seems very elaborate
- Breakdown:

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

