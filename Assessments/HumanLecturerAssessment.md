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
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 5b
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

# Week 05 Designing
- Awarded: 4.5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1.5b
- Commentary: I appreciate that you try to understand the architecture flows via example use cases (I prefer this approach in several situations, too), then discuss weaknesses and edge cases; I believe you/LLM translated 'atomic' operation/transaction as 'atomova' - Slovak custom is to use 'atomicka'; the depth is very nice

## Task 2
- Awarded: 1b
- Commentary: ADR is nice and structured, but I'm not seeing one important part in it - reason, why the decision was made the way it was

## Task 3
- Awarded: 2b
- Commentary: at the beginning of report you mention that working with skill was faster - great, this is the expected outcome - you do not need to tell your harness everything, because it is already told in the skills, so you should be able to communicate even complex things plainly; the fact that you see more quality in output means that this concrete skill is of good quality - your LLM understood what skill needs to be like for it to be helpful to it; skills are usually made in english (it is of course allright to make them Slovak if you communicate in Slovak and want to create Slovak artifacts), because Slovak comes with one disadvantage - your harness will sometimes search for relevant files (skills included) with grep and similar tools, Slovak complicates it because of our extra characters (áčľľťžýáí...) and rich morphology (sklonovanie, ...) - hard to grep a word when it has 10+ forms -> but good that you mitigate this by including description in English; the habit of storing completed (complex) tasks/sessions as skills and reusing them can help you create your own personal toolbox you can rely on

# Week 06 Implementation
- Awarded: 4.5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 0.5b
- Commentary: right, terminal 'git' commands is the most straightforward option

## Task 2
- Awarded: 1b
- Commentary: applying AST-based parsing is exactly what I hoped to see; fallback to line-based chunking in case of long methods is nice - and you correctly employ overlap between neighbouring chunks to avoid contextual information loss

## Task 3
- Awarded: 1.5b
- Commentary: small local model is adequate for this task - running big ones might be impossible on some devices; embedding meta information in addition to the code is nice - careful about possible positive bias towards files on the same subpath; it would have been nice to see a vector database here

## Task 4
- Awarded: 0.5b
- Commentary: cosine is default, but more often than not, it works the best

## Task 5
- Awarded: 1b
- Commentary: it's absolutely allright that not all tests pass - we used vector similarity retrieval to try it as it is a popular option; but in context of implementing a method in existing repository maybe retrieval based on detected dependencies would have been more helpful - the LLM would see the Money class

## Bonus 1
- Awarded: 0b
- Commentary: nothing submitted

# Week 08 Dissecting
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1 - System prompt
- Awarded: 0.5b

## Task 2 - Slash command
- Awarded: 0.5b

## Task 3 - AGENTS.md
- Awarded: 0.5b

## Task 4 - Profile / mode
- Awarded: 0.5b

## Task 5 - Skill
- Awarded: 0.5b

## Task 6 - Subagents
- Awarded: 0.5b

## Task 7 - MCP tools
- Awarded: 0.5b

## Task 8 - Rules
- Awarded: 0.5b

## Task 9 - Stored configuration
- Awarded: 1b

## Task 10 - Bonus: typical LLM workflow
- Awarded: 0b


# Week 09 Large Repository
- Awarded: 5b out of 5b
- Commentary: cool that the rude worked the best for you, and your observations seem to meet the expected outcomes, which means that your setup is sensitive to applied approaches (nice for experimenting); the rude mostly helps when your agent jams and refuses to respect some rules or constraints (recently, mine refused to stop trying to access external directories despite repeated instructions not to until I wrote 'F*ck!!!'); the grep search is more commonly utilized to search docs/ or similar subfolders, as well as to discover relevant skills; the experiment's size/relevance is limited and therefore may not be reflective of how these approaches work in practice, the assignment was trying to be mindful of your tokens, hopefully you will keep these approaches in mind in future

## Task 1 - Basic
- Awarded: 1b

## Task 2 - Rude
- Awarded: 1b

## Task 3 - Hierarchic Agents.md
- Awarded: 1b

## Task 4 - Hierarchic Agents.md + Grep
- Awarded: 1b

## Task 5 - Comparison
- Awarded: 1b