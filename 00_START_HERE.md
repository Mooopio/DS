# SPA discussion preparation - START HERE

Every project-specific statement in this folder was checked against the code on branch `perf-reliability-audit`
(line numbers are from that state; if a file changes, search for the function name instead). Nothing here changes the project.
Language: **questions and model answers in English, explanations in Egyptian Arabic.**

## Honest status (say this if asked - it is better than being caught)
| Topic | What is true |
|---|---|
| Whole test suite | The last **complete** run was **682 passed, 0 failed, 0 skipped** (log `logs/test_runs/phase13_categories_pytest.log`). After the later performance/reliability edits only targeted runs were done, so the **full-suite result after those edits is not verified**. |
| Real model behaviour | Verified by hand with `qwen2.5:3b` through Ollama: single-tool questions, ML+RAG, Graph+RAG (once), clarification. Not verified: the optimised prompt/prefix, parallel tools and the new relevance filter on a live request. |
| Speed | Measured 3-7 generated tokens/second on the laptop CPU; answers take from about 35 s (warm, short) to several minutes. The 5-15 s targets are not reachable with this model on this CPU. |
| Cloud providers | Anthropic and Gemini are implemented (`src/agent/llm.py`) but were only tested with mocked clients. |
| What we predict | **Future Assessment Performance** (0-100) from the OULAD dataset. **Not** a final grade, **not** dropout/withdrawal. The folder `archive/uci_ml/` is an old, superseded experiment - not part of the running system. |

## A. Architecture overview (what to say in 60 seconds)

```
Streamlit chat (app.py, src/ui/logic.py)
        |  AdvisorAgent.ask(text)            src/agent/graph.py
        v
LangGraph StateGraph  ---------------------------------------------------------------
  START -> decide  --(tool calls)--> execute_tools --(budget left)--> decide ...
              |  \--(question)------> clarify -> END   (the student's reply resumes the same run)
              |   \-(final text)----> finalize -> END
              \--(prose after a failed call, retry budget left)--> decide
  decide      : ONE call to the language model (Ollama qwen2.5:3b by default) with the 4 tools bound
  execute_tools: validates arguments, runs the chosen tools (in parallel threads), returns ToolMessages
  finalize    : model's wording + code-built "Evidence" and "Notes" sections
  limit       : at most 5 decisions (counted in state["iteration"])
        |
        v
three independent tools (return {status, data, error})
  ML   : src/tools/oulad_ml_tool.py   -> saved scikit-learn pipelines in models/*.joblib
  RAG  : src/tools/rag_tool.py        -> ChromaDB + MiniLM embeddings (chroma_db/)
  Graph: src/tools/graph_tool.py      -> Neo4j (Cypher, docker-compose)
```

**بالعربي:** المستخدم بيسأل في واجهة Streamlit. الـ Agent (LangGraph) بيسأل الموديل اللغوي في كل "قرار": عايز أداة ولا هتسأل الطالب ولا هترد؟ لو اختار أداة، الكود (مش الموديل) هو اللي بينفذها ويرجّع النتيجة للـ State. بنكرر لحد 5 قرارات بالكتير. في الآخر الكود بيبني الرد النهائي + قسم "Evidence" من نتايج الأدوات الحقيقية.

## B. Implementation map (component -> file -> class/function -> responsibility)

| Component | File | Class / function (line) | Responsibility |
|---|---|---|---|
| Agent entry | `src/agent/graph.py` | `AdvisorAgent` (368), `ask` (405) | one student message in, `AgentResult` out; resumes a pending clarification |
| Graph definition | same | `AgentRuntime.build` (338-352) | `StateGraph`, nodes, edges, `compile()` |
| LLM decision | same | `_decide` (110-170), `self.decider = llm.bind_tools(...)` (76) | asks the model; turns its answer into an action |
| Tool execution | same | `_execute_tools` (243-269), `_run_calls` (228-241) | runs tools, builds `ToolMessage`s and log entries |
| Clarification | same | `clarify` (272), `ask` (410-413), `_is_prose_clarification` (186) | ask the student, resume the same run |
| Final answer | same + `src/agent/final.py` | `_finalize` (310), `assemble_final` (182) | model text + Evidence + Notes |
| Routing | same | `route_after_decide` (324), `route_after_tools` (331) | conditional edges |
| State | `src/agent/state.py` | `AgentState` (34-51), `initial_state` (54), constants (15-31) | typed state, reducers, `MAX_ITERATIONS = 5` |
| Prompts | `src/agent/prompts.py` | `DECISION_PROMPT` (3), `decision_note` (24), retry notes (35-38) | system rules for the model |
| Tool schemas and wrappers | `src/agent/tools.py` | `PredictArgs` (45), `SearchArgs` (69), `GraphArgs` (74), `build_tools` (120), `run_tool` (294) | validate before executing; call the tools |
| LLM providers | `src/agent/llm.py` | `build_default_llm` (183), `_build_ollama` (122) | Ollama / Anthropic / Gemini |
| ML tool | `src/tools/oulad_ml_tool.py` | `train_models` (86), `build_pipeline` (64), `predict_future_assessment` (286), `load_model` (185) | train, save, validate, predict |
| ML data | `src/tools/oulad_data.py` | `build_target` (167), `build_dataset` (212), `student_split` (248) | dataset, target, leakage rules |
| RAG | `src/tools/rag_loader.py`, `rag_tool.py` | `chunk_text` (128), `SentenceTransformerEmbedder` (63), `ingest_documents` (114), `search_knowledge_base` (256) | chunk, embed, store, retrieve |
| Graph | `src/tools/graph_tool.py` | `Q_PREREQUISITES` (262), `find_prerequisites` (466), `initialize_graph` (380), `get_driver` (118) | Cypher queries, seed |
| Graph data | `data/graph/sample_graph.cypher` | constraints (23-27), nodes, `PREREQUISITE_OF` (158) | the knowledge graph content |
| Logging | `src/logging_utils.py`, `graph.py` | `make_log_entry` (23), `write_log_entry` (47), `_log` (79) | one JSONL line per decision / tool call |
| Timing | `src/timing.py` | `collect`, `span`, `summarize` | spans of where the time goes |
| UI | `app.py`, `src/ui/logic.py` | `main` (105), `queue_user_message` (161), `process_pending` (173) | chat, session state, calls the agent |
| Infrastructure | `docker-compose.yml`, `.env.example` | services `neo4j`, `ollama` | local services and settings |
| Scripts | `scripts/` | `train_oulad_model.py`, `ingest_docs.py`, `seed_graph.py`, `chat_agent.py` | one command per setup step |

## C. Team contribution map (from `INDIVIDUAL_TASK_CARDS.md`, `TEAM_FILE_OWNERSHIP.md`)
Names were never provided: use the member numbers. **Everyone must still be able to answer about the whole system.**

| Member | Owns | Must also understand (cross-questions they will get) |
|---|---|---|
| 1 ML | `oulad_data.py`, `oulad_ml_tool.py`, `models/`, ML tests | how `PredictArgs` is validated before the tool runs; how the prediction appears in Evidence |
| 2 RAG | `rag_loader.py`, `rag_tool.py`, `data/docs/`, RAG tests | how the model decides to call the search; how failed/irrelevant results are handled |
| 3 Graph | `graph_tool.py`, `sample_graph.cypher`, graph tests | how `topic_not_found` becomes a clarification question |
| 4 Agent | `graph.py`, `state.py`, `prompts.py`, agent tests | what each tool returns; how the UI calls `ask` |
| 5 Backend | `tools.py`, `final.py`, `llm.py`, `config.py`, `docker-compose.yml` | the internals of each tool and of the graph routing |
| 6 UI/tests/perf | `app.py`, `ui/logic.py`, `timing.py`, `conftest.py`, README | the whole flow and the measured limits |

## D. The 20 highest-priority questions (short answers; full versions are in `01_QUESTION_BANK.md`)
| # | Question | Short answer | Where |
|---|---|---|---|
| 1 | What is an agent? | A program where a model chooses the next action (tool / question / answer) in a loop, using results of previous actions. | `graph.py` `_decide` |
| 2 | Does the LLM execute our Python functions? | No. It only returns the tool name and arguments; our code validates and runs them. | `tools.py:116` (`func=lambda **kw: ""`), `run_tool` 294 |
| 3 | What does `bind_tools` do? | Sends the tools' names, descriptions and argument schemas to the model so it can answer with a tool call. | `graph.py:76` |
| 4 | Why LangGraph and an LLM? | The LLM decides; LangGraph controls the loop, state, routing and the limit. | `graph.py:338-352` |
| 5 | Node vs tool? | A node is a step in the graph (a Python function over the state); a tool is a capability the model may request, executed inside the `execute_tools` node. | `build` 340-343 |
| 6 | What is the state? | A typed dict passed between nodes: messages, iteration, tool results, retry count, log, timings... | `state.py:34-51` |
| 7 | How do you stop infinite loops? | Max 5 decisions: guard in `_decide` (112), router in `route_after_tools` (332), hard ceiling `MAX_ITERATIONS = 5`. | `graph.py`, `state.py:15` |
| 8 | What happens at the limit? | `finalize` builds a forced answer and the Notes say the answer may be incomplete. | `_finalize` 310, `note_lines` |
| 9 | What if a tool fails? | It returns `{status:"error"}`; the model sees it; it is never used as evidence; Notes report it. | `run_tool` 294-311, `final.py` |
| 10 | Why structured results? | One envelope `{status, data, error}` so every tool can be validated, logged and shown the same way. | `src/schemas.py` |
| 11 | What is RAG? | Retrieve relevant passages first, then answer from them. | `rag_tool.py:256` |
| 12 | What are embeddings? | Vectors that represent the meaning of text; similar meaning = close vectors. | `rag_tool.py:77` |
| 13 | What is a vector DB? | A store that finds the nearest vectors quickly; we use ChromaDB with cosine distance. | `rag_tool.py:92-95,167` |
| 14 | ChromaDB vs Neo4j? | Chroma finds similar text by meaning; Neo4j follows explicit relationships (prerequisites) with Cypher. | both tools |
| 15 | What is a graph DB / node / relationship? | Data as nodes (Topic, Subject...) connected by typed relationships (PREREQUISITE_OF). | `sample_graph.cypher` |
| 16 | What do we predict and with what data? | Future Assessment Performance (0-100) from OULAD; a Random Forest in a scikit-learn pipeline; not dropout. | `oulad_data.py:1-25` |
| 17 | How do you avoid data leakage? | Features use only data up to the prediction day; the target uses only later assessments; student-level split. | `oulad_data.py:19-24`, `ml_tool.py:103` |
| 18 | How do you test tools independently? | Each tool has its own test file with no agent; the agent is tested with a scripted fake LLM. | `tests/test_*_tool.py`, `agent_helpers.py` |
| 19 | How do you know an answer is grounded? | Evidence is built by code from successful tool results; failed or irrelevant results are excluded; a note labels the rest as the model's wording. | `final.py:89,182` |
| 20 | Why these technologies? | Required by the course; local, free, reproducible with Docker; each fits one job. | README, `CLAUDE.md` |

## Files in this folder
`01_QUESTION_BANK.md` (60 questions, 8 fields each), `02_CODE_DEMO_EXAM.md` (20 live demonstrations),
`03_CODE_CHALLENGES.md` (12 practical changes, none applied), `04_TEAM_VIVA_PREP.md` (per member questions and the mock-viva rules),
`05_DEFINITIONS_MISTAKES_CHEATSHEET.md` (definitions, mistakes, one-page revision sheet).
