# Definitions, common mistakes and the one-page revision sheet

## 1. Important technical definitions (English, with an Arabic hint and where it appears in SPA)

| Term | Definition | بالعربي | In our project |
|---|---|---|---|
| LLM | A neural network that generates text token by token | موديل لغوي بيولّد نص | `qwen2.5:3b` via Ollama (`llm.py:143`) |
| Token | A piece of text the model reads/writes | وحدة نص (جزء كلمة) | generation speed 3-7 tokens/s measured |
| Tool calling | The model returns a tool name and JSON arguments instead of text | الموديل بيرجّع اسم أداة وarguments | `ai.tool_calls` (`graph.py:132`) |
| Agent | A loop where a model picks actions and sees their results | حلقة قرار-تنفيذ-نتيجة | `AdvisorAgent` (`graph.py:368`) |
| LangGraph | Library to define workflows as graphs over a shared state | مكتبة لتعريف الـ workflow كـ graph | `build()` (`graph.py:338`) |
| State | The data passed between nodes | البيانات اللي بتتنقل بين الـ nodes | `AgentState` (`state.py:34`) |
| Reducer | Rule for merging a node's update into a state field | قاعدة دمج التحديث في الـ state | `operator.add`, `add_messages` |
| Node / edge | A step / a transition of the workflow | خطوة / انتقال | `add_node`, `add_edge` |
| Conditional edge | Transition chosen by a function of the state | انتقال بقرار من دالة | `route_after_decide/tools` |
| Envelope | Common result shape `{status, data, error}` | شكل موحّد للنتيجة | `src/schemas.py` |
| Pydantic schema | Typed description that validates arguments | وصف بيتحقق من المدخلات | `PredictArgs` etc. (`tools.py:45`) |
| Idempotent | Running it again does not change the result | تكراره مبيغيّرش النتيجة | ingestion, seeding (`MERGE`, `upsert`) |
| RAG | Retrieve passages, then answer from them | استرجاع ثم إجابة | `search_knowledge_base` |
| Embedding | Numeric vector representing meaning | vector بيمثّل المعنى | MiniLM (`rag_tool.py:63`) |
| Cosine similarity | Closeness of two vectors by angle | قرب vectors بالزاوية | `similarity = 1 - distance` |
| Chunk | A piece of a document stored as one vector | قطعة من المستند | 800 chars, overlap 100 |
| Vector database | Stores vectors and finds nearest ones | قاعدة بتدور على أقرب vectors | ChromaDB `chroma_db/` |
| Graph database | Stores nodes and typed relationships | nodes وعلاقات | Neo4j |
| Cypher | Neo4j's query language | لغة استعلام Neo4j | `Q_PREREQUISITES` |
| Constraint | Rule enforced by the database (uniqueness) | قاعدة بتفرضها القاعدة | 5 `uid` constraints |
| MERGE | Create only if missing | أنشئ لو مش موجود | seed file |
| Regression | Predict a number | تنبؤ برقم | Future Assessment Performance |
| Random Forest | Many decision trees averaged | مجموعة أشجار قرار | `RF_PARAMS` (`ml_tool.py:56`) |
| Pipeline | Preprocessing + model saved together | المعالجة + الموديل مع بعض | `build_pipeline` (`:64`) |
| Imputation | Filling missing values | ملء القيم الناقصة | median / most frequent |
| Data leakage | Using future/unavailable information | استخدام معلومة مش متاحة وقت التنبؤ | rules `oulad_data.py:19-24` |
| Baseline | A trivial model used for comparison | موديل بسيط للمقارنة | mean predictor |
| MAE / RMSE / R2 | average error / error with big-error penalty / variance explained | مقاييس الخطأ | early 11.69 / 15.32 / 0.17 |
| Grounding | Answer based on retrieved/tool facts | الرد مبني على نتايج حقيقية | `final.py` |
| Hallucination | Fluent but unsupported statement | معلومة مش مدعومة | possible in the model's wording |
| Docker volume | Persistent storage of a container | تخزين دائم | `neo4j_data`, `ollama_data` |
| Ollama | Local server running open models | سيرفر موديلات محلي | `student-advisor-ollama` |
| `keep_alive` | How long the server keeps the model in memory | مدة بقاء الموديل في الرام | default `30m` (`config.py:29`) |
| Streamlit `session_state` | Per-browser-session storage | تخزين لكل جلسة | `ui/logic.py:71` |
| JSONL | One JSON object per line | JSON في كل سطر | `logs/agent_runs.jsonl` |

## 2. Common mistakes that could cost marks
1. **Saying we predict dropout or the final grade.** We predict *Future Assessment Performance* (0-100) of later TMA/CMA assessments.
2. **Mixing the archived UCI model with OULAD.** `archive/uci_ml/` is old and unused.
3. **Saying the LLM executes tools or Cypher.** It only returns a tool call; our code validates and runs it.
4. **Saying iteration = tool calls.** It counts **decisions**; several tools can run in one decision; retries count too.
5. **Saying all three tools run for every question.** They do not; the model chooses (and may choose none).
6. **Calling ChromaDB and Neo4j the same.** Meaning-based similarity search vs explicit relationships.
7. **Calling the similarity score a probability/accuracy.**
8. **Claiming the answer is always grounded.** Evidence is built by code from successful results; the model's wording can still contain unsupported statements (we label it).
9. **Claiming tests prove live behaviour.** Scripted/fake tests prove our logic; live runs were few and hand-done.
10. **Quoting "682 passed" as the current state.** That was the last *complete* run before the final edits; say the full suite was not re-run afterwards.
11. **Claiming cloud providers or a clean-machine install were verified.** They were not.
12. **Saying the vector database is in git.** `chroma_db/` is rebuilt by `scripts/ingest_docs.py` (needs a one-time 87 MB model download).
13. **Saying optional ML fields are "defaults we set".** They are imputed by the saved pipeline from training data, and reported.
14. **Describing only your own component.** Everyone must explain the whole flow.
15. **Bluffing about code.** Open the file and read it; say "not implemented" when it is not.

## 3. One-page last-minute revision sheet

**Flow:** Streamlit -> `AdvisorAgent.ask` -> LangGraph (`decide` -> `execute_tools` -> ... -> `finalize`) -> tools -> envelope -> Evidence + Notes -> log.

**Numbers to remember**
- 5 decisions max (`state.py:15`, guard `graph.py:112`, router `:332`); up to 4 tools per decision (`:48`); 2 retries max (`state.py:31`).
- Tools: ML `predict_student_performance`, RAG `search_knowledge_base`, graph `query_knowledge_graph`, plus `ask_user`.
- ML: OULAD, 28,785 students; early (day 0) MAE 11.69 / R2 0.17; midterm (day 100) MAE 8.67 / R2 0.53; Random Forest in a scikit-learn pipeline; required: module + presentation.
- RAG: 7 documents -> 19 chunks; MiniLM; chunk 800 / overlap 100; cosine; threshold 0.36 (covered 0.39-0.78, uncovered 0.02-0.33).
- Graph: 120 nodes, 247 relationships; 5 labels, 6 relationship types, 5 uniqueness constraints.
- Model: `qwen2.5:3b`, temperature 0, `num_ctx` 8192, `keep_alive` 30 min; 3-7 tokens/s on the laptop CPU.

**Where things are:** state `state.py:34` | build/compile `graph.py:338-352` | decide `graph.py:110` | run tools `graph.py:228` and `tools.py:294` | clarify `graph.py:272` | finalize `graph.py:310` + `final.py:182` | ML load `oulad_ml_tool.py:179` | predict `:313` | embeddings `rag_tool.py:77` | Chroma query `:301` | Cypher `graph_tool.py:262` | UI call `ui/logic.py:187` | logs `logging_utils.py:23`, `graph.py:79`.

**Honesty list (say it before they ask):** local 3B model is slow and not always right about tools; Graph+RAG verified live once; `ask_user` rarely used natively (prose fallback); cloud providers only mocked; no clean-machine install; full suite not re-run after the last edits; relevance threshold calibrated on 38 queries, not verified live through the agent.

**If you forget an answer:** say the flow in order (question -> decision -> tool -> result in state -> evidence -> answer), name the file, then say what is verified and what is not.
