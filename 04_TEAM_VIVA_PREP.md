# Team viva preparation (per member)

Source of each member's contribution: `INDIVIDUAL_TASK_CARDS.md`, `TEAM_FILE_OWNERSHIP.md`, `TEAM_WORK_DISTRIBUTION.md`, `TEAM_INTEGRATION_PLAN.md`.
**The names of the members were never provided**, so the sections are "Member 1" to "Member 6". Replace them with the real names.
The examiner may ask anyone about anything. Rule: *know your files deeply, and be able to describe the whole flow in two minutes.*

Answer format here: short model answer (English), then a short Arabic hint, then the code to open.

---------------------------------------------------------------------------------------------------------------------
## Everyone: the two-minute whole-project story (memorise)
"A student asks a question in the Streamlit chat. `AdvisorAgent.ask` runs a LangGraph workflow. In the `decide` node the local model chooses a tool, a question or an answer. `execute_tools` validates the arguments and runs the tool - the ML predictor, the ChromaDB document search or the Neo4j graph query - and returns a structured result into the state. This repeats for at most five decisions. `finalize` combines the model's wording with an Evidence section built by code from the successful tool results and a Notes section with caveats. Every decision and tool call is logged."
**بالعربي:** السؤال → Streamlit → `ask` → LangGraph → الموديل بيقرر → الكود بينفذ الأداة → النتيجة للـ state → (تكرار لحد 5) → رد نهائي + Evidence + Notes + log.

---------------------------------------------------------------------------------------------------------------------
## Member 1 - Machine learning & prediction
Own files: `src/tools/oulad_data.py`, `src/tools/oulad_ml_tool.py`, `scripts/train_oulad_model.py`, `models/`, tests `test_oulad_data.py`, `test_oulad_ml_tool.py`, `test_shipped_models.py`.

**About your own work**
1. *What is the target and why is it not a final grade?* Weighted mean of future TMA/CMA scores after the prediction day (`oulad_data.py:5-13`). Students who stop submitting are not in the population (`:15-17`), so it is not dropout. **بالعربي:** هدفنا متوسط درجات الواجبات الجاية، مش النتيجة النهائية ولا الانسحاب.
2. *How did you avoid leakage?* Clicks and scores only up to day T; target from later assessments; student-level split (`:19-24`, `ml_tool.py:103`).
3. *Why Random Forest, and what are the metrics?* Compared with a mean baseline and linear regression; test MAE 11.69 / R2 0.17 early, 8.67 / 0.53 midterm (`models/oulad_metrics.json`).
4. *What happens with optional fields not given?* The pipeline imputers fill them with training medians/modes; we report the list (`ml_tool.py:67-77`, `:192`, `final.py:141`).
5. *Show where the model is loaded and where it predicts.* `:179-187`, `:313`.

**About other components (you will be asked)**
6. How does the agent make sure the model's arguments are valid before your tool runs? `tools.py:300-307` (schema + `ungrounded_ml_args`).
7. How does the UI/agent show your prediction? `final.py:evidence_lines` (value + inputs used) and the Notes (scope caveat).
8. How does the graph tool differ from the RAG tool? One follows typed relationships; the other matches meaning by vectors.
9. What is the five-decision limit? `graph.py:112`, `:332`.

**Whole-system:** explain what `bind_tools` does (Q8); why the LLM never executes tools (Q7); what happens when the model's call is invalid (Q41).

---------------------------------------------------------------------------------------------------------------------
## Member 2 - RAG & document retrieval
Own files: `src/tools/rag_loader.py`, `src/tools/rag_tool.py`, `scripts/ingest_docs.py`, `data/docs/`, tests `test_rag_loader.py`, `test_rag_tool.py`, `test_rag_relevance.py`, `test_chroma_rebuild.py`.

**About your own work**
1. *Explain ingestion step by step.* find files -> `load_document` (clean, front matter) -> `chunk_text` (800/100) -> embed with MiniLM -> `upsert` into Chroma with metadata; unchanged files skipped (`rag_tool.py:114`, `:208-237`).
2. *Why cosine similarity, and what does 0.36 mean?* similarity = 1 - distance; the threshold separates 18 covered questions (0.39-0.78) from 18 uncovered (0.02-0.33) with a margin of about 0.057; it is model-specific and not verified live through the agent (`rag_tool.py:39-55`, `tests/test_rag_relevance.py`).
3. *What does the tool return for an irrelevant question?* `sufficient: False`, empty `results`, a `note`; not evidence (`rag_tool.py:315-330`, `final.py:41`).
4. *Real vs fake embeddings in tests?* `HashingEmbedder` (bag of words) in most tests; real MiniLM in `test_chroma_rebuild.py` and `test_rag_relevance.py` (they fail with instructions if the model is not cached).
5. *How is the database rebuilt from a fresh clone?* `scripts/ingest_docs.py` downloads the 87 MB model on first use; `chroma_db/` is not in git.

**About other components**
6. How does the agent decide to search documents? The model reads the tool description; no hard rule (`prompts.py`, `graph.py:121`).
7. What is `AgentState` and where is the search result stored? `tool_results` (`state.py:43`).
8. How are the Evidence excerpts built? `final.py:89-116` with `_snippet`.
9. What does Neo4j add that vectors cannot? Explicit ordered prerequisites.

**Whole-system:** retries and clarification (Q37-Q38); logging fields (Q48).

---------------------------------------------------------------------------------------------------------------------
## Member 3 - Knowledge graph & Neo4j
Own files: `src/tools/graph_tool.py`, `data/graph/sample_graph.cypher`, `scripts/seed_graph.py`, tests `test_graph_tool.py`.

**About your own work**
1. *Draw the schema.* Course-HAS_SUBJECT->Subject-CONTAINS_TOPIC->Topic; Topic-PREREQUISITE_OF->Topic; Topic-RELATED_TO-Topic; Topic-TEACHES->Skill; Topic-RECOMMENDS{rank}->LearningResource (`sample_graph.cypher:7-13`).
2. *Explain `Q_PREREQUISITES`.* variable-length path 1..6, shortest per prerequisite, distance and path (`graph_tool.py:262-272`).
3. *Why parameters, why no model-written Cypher?* safety and plan reuse; the model only fills a schema (`query_type`, `name`).
4. *Why MERGE and constraints?* idempotent seed; unique `uid` per label (`sample_graph.cypher:23-27`, `graph_tool.py:380`).
5. *How are unknown topics handled?* `_resolve` with `difflib` suggestions (`:337-355`), error `topic_not_found`; the agent then asks the student (`graph.py:196`).
6. *What was the N+1 problem?* A subject's edges were fetched with one query per topic; now one query `Q_DIRECT_PREREQUISITES` (`:549-573`).

**About other components**
7. What does the adapter do for a subject name? `tools.py:131-148` returns `wrong_query_type` and `topics_covered` adds edges (`:197`).
8. What is a conditional edge? (D5). 9. How are results fed to the model? `compact_for_llm` (`tools.py:315`).

**Whole-system:** the five-decision limit; what is grounded and what is not (Q44).

---------------------------------------------------------------------------------------------------------------------
## Member 4 - Agent, LangGraph & decision quality
Own files: `src/agent/graph.py`, `state.py`, `prompts.py`, `cli.py`, `scripts/chat_agent.py`, `docs/architecture.md`, tests `test_agent.py`, `test_agent_reliability.py`, `test_architecture_doc.py`.

**About your own work**
1. *Walk through one request step by step.* (see the two-minute story, then D3-D13).
2. *What counts as a decision? How do retries count?* One model call in `decide`; retry nudges (max 2) use the same budget (`graph.py:172-183`).
3. *How does clarification resume?* `ask` appends the reply to the saved state (`:410-413`).
4. *Why is the system prompt constant?* So the model server can reuse its processed prompt prefix; the decision note is the last message (`prompts.py:24`, `graph.py:117-121`). Measured baseline: prompt processing was the slowest part (about 55 s per decision cold); the effect of the change is **not measured live yet**.
5. *What is guaranteed by code and what depends on the model?* Limit, validation, evidence = code; tool choice and wording = model.
6. *What are the known weaknesses?* The 3B model rarely uses `ask_user`; may skip a second tool; slow.

**About other components**
7. What does `run_tool` do before executing? (Q41). 8. How does the ML model get loaded? (D14). 9. How does the vector search work? (D16-D17).

**Whole-system:** why ML + RAG + Graph (Q53); why local model (Q9).

---------------------------------------------------------------------------------------------------------------------
## Member 5 - Backend, integration & reliability
Own files: `src/agent/tools.py`, `final.py`, `llm.py`, `src/config.py`, `src/schemas.py`, `src/logging_utils.py`, `docker-compose.yml`, `.env.example`, `requirements*.txt`, tests `test_grounding.py`, `test_llm_providers.py`, `test_ollama_provider.py`, `test_agent_integration.py`.

**About your own work**
1. *What is the envelope and why?* `{status, data, error}` (`schemas.py`).
2. *Validation before execution.* pydantic `extra="forbid"`, structured `invalid_arguments`, `ungrounded_arguments` guard (`tools.py:41-42`, `:239`, `:221`).
3. *Error classes.* correctable / ask-the-student / final (`tools.py:278-292`).
4. *How is the Evidence built and what can it not detect?* `final.py:89`, `:118`: only scores written as "N out of 100" and document file names are checked.
5. *How is the Ollama request configured?* `ChatOllama(model, base_url, temperature, num_ctx, num_predict, keep_alive, timeout)` (`llm.py:143-146`).
6. *What does Docker Compose do and which command is dangerous?* Neo4j + optional Ollama; `down -v` deletes volumes.

**About other components**
7. What is in `AgentState`? (D2). 8. How is the target defined in the ML tool? (Q12). 9. How is a document chunked? (Q20). 10. Show a Cypher query (D18).

**Whole-system:** explain the whole flow; limitations of the live evidence (Q60).

---------------------------------------------------------------------------------------------------------------------
## Member 6 - Frontend, testing & performance
Own files: `app.py`, `src/ui/logic.py`, `src/timing.py`, `tests/conftest.py`, `pytest.ini`, tests `test_ui_*.py`, `test_timing_and_performance.py`, `test_hermetic.py`, `README.md`, `docs/final_audit.md`, `logs/`.

**About your own work**
1. *How does the UI call the agent and avoid double submits?* `queue_user_message` then `process_pending` (`ui/logic.py:161-197`, `app.py:127-135`).
2. *How are sessions isolated?* One agent per `st.session_state`; only read-only resources are shared (`ensure_agent`, `prewarm_resources`).
3. *What do the timing spans measure?* request, model decisions (with Ollama's own load/prompt/generation numbers), tools, Neo4j, embedding, Chroma, ML (`timing.py`, `graph.py`).
4. *Why are the 5-15 s targets not reachable?* Measured 3-7 generated tokens per second on the laptop CPU; prompt processing about 36 tokens per second; each answer of 100 tokens costs 15-30 s generation alone.
5. *How are real and simulated tests distinguished?* markers and the summary at the end of the run (`conftest.py`).
6. *What is verified live and what is not?* Be exact: hand runs with `qwen2.5:3b` only; full suite not re-run after the last edits.

**About other components**
7. What is bound to the model? (Q8). 8. What does `route_after_tools` do? (D5). 9. How do embeddings find the right document? (Q18).

**Whole-system:** all of the above.

---------------------------------------------------------------------------------------------------------------------
## Cross-member questions anyone can get
- Who wrote the retry logic, and what does it protect against? (Member 4; it fixes a bad call but never exceeds five decisions.)
- If the Neo4j container is down, what does the student see? A structured `neo4j_unavailable` error, reported in the Notes; the other tools still work (tested).
- If the embedding model is missing offline? `embedding_error` from the search; tests fail with instructions rather than skip.
- What would you do first with one more week? Run the full suite, a live battery, a second-machine install, and enlarge the retrieval calibration set.

---------------------------------------------------------------------------------------------------------------------
## Mock viva rules (how we will run it)
- One question at a time. Answer out loud or in text, in English; the examiner may ask for Arabic clarification.
- Score out of 10: **accuracy** (4), **specific to our project** (3), **code location** (2), **honest about limits** (1).
- After each answer you get the correct points, the mistake to avoid, and a realistic follow-up.
- Bluffing costs points; "this is not implemented / not verified" earns the honesty point.
