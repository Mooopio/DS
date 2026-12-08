# Practical code challenges (none of these changes was applied to the repository)

For each task: what the examiner asks, where the code is, the **smallest safe modification**, and what else breaks or must be re-checked.
Line numbers: branch `perf-reliability-audit` (search the name if they moved). In a live viva, **say what you would change and which tests
you would run**, then make the edit only if asked.

---------------------------------------------------------------------------------------------------------------------
## C1. Change the maximum iteration count
- **Where:** `src/config.py:60` `MAX_ITERATIONS = 5`; the hard ceiling `src/agent/state.py:15`; validation `src/agent/graph.py:373-375`; UI text `app.py:102`.
- **Smallest change (lower it to 3):**
  ```python
  # src/config.py
  MAX_ITERATIONS = 3
  ```
  or, per agent: `AdvisorAgent(max_iterations=3)`. Everything reads the value (the guard `graph.py:112`, the router `:332`, the sidebar text).
- **You cannot raise it above 5:** `if isinstance(mi, bool) or not isinstance(mi, int) or not 1 <= mi <= st.MAX_ITERATIONS: raise ValueError(...)` - and five is the course requirement.
- **Re-check:** tests that assume five (`test_exactly_five_decisions_then_a_forced_grounded_answer`) would need `max_iterations=5` passed explicitly; `tests/test_agent.py::test_a_lower_limit_is_respected` already shows a lower limit works.
- **بالعربي:** بنغيّر `MAX_ITERATIONS` في `config.py` (أو نبعت `max_iterations=3` للـ AdvisorAgent). مينفعش نعدّي 5 لأن الـ constructor بيرفض وده شرط المشروع.

## C2. Add a new tool (example: `get_today`, returns today's date)
- **Where to touch (in this order):**
  1. New file `src/tools/clock_tool.py` - a plain function returning the envelope:
     ```python
     from datetime import date
     from src.schemas import ToolResult, ok
     def get_today() -> ToolResult:
         return ok({"today": date.today().isoformat()})
     ```
  2. `src/agent/tools.py`: add `CLOCK_TOOL = "get_today"`; add it to `DATA_TOOLS` (line 29, `run_tool` rejects names not in it); add `class ClockArgs(_Strict): pass`; in `build_tools` (line 120) add a closure `def clock(args): return clock_tool.get_today()` and the registry entry `CLOCK_TOOL: ToolSpec(CLOCK_TOOL, "Return today's date. Example: {}", ClockArgs, clock)`.
  3. `src/agent/prompts.py` `DECISION_PROMPT`: one line telling the model when to use it.
  4. Tests: a tool test file, and update the tests that assert the exact bound tool list (for example `tests/test_ollama_provider.py::test_requests_carry_the_four_tools_...`).
- **Why it works without touching the graph:** the workflow is generic - `bind_tools` sends whatever is in the registry, `_run_calls` runs whatever `run_tool` accepts.
- **بالعربي:** الأداة الجديدة = دالة بترجّع envelope + schema + تسجيل في `build_tools` + إضافتها لـ `DATA_TOOLS` + سطر في الـ prompt. الـ graph نفسه مش بيتغيّر.

## C3. Explain how a tool is registered
- **Where:** `tools.py:108-117` `ToolSpec` and `as_langchain_tool`; `:120` `build_tools`; `graph.py:76` `bind_tools`.
- **Say:** "`build_tools` returns a dict from tool name to a `ToolSpec` containing the description, the pydantic argument schema and the function. `as_langchain_tool` wraps name, description and schema in a LangChain `StructuredTool` with an empty function, and `bind_tools` sends those to the model. The real function runs later in `run_tool`."
- **بالعربي:** التسجيل = قاموس في `build_tools`. الموديل بياخد الوصف والـ schema بس (الدالة الفاضية)، والتنفيذ الحقيقي بيحصل في `run_tool` بعد التحقق.

## C4. Add a node to the graph (example: an `audit` node that records a log line after tools)
- **Where:** `graph.py:338-352` `build`.
- **Smallest change:**
  ```python
  def audit(self, state: AgentState) -> dict[str, Any]:       # new method of AgentRuntime
      entry = self._log(state, state["iteration"], "audit", summary="tools finished")
      return {"execution_log": [entry]}
  # in build():
  g.add_node("audit", self.audit)
  g.add_conditional_edges("execute_tools", self.route_after_tools,
                          {"decide": "audit", "clarify": "clarify", "finalize": "finalize"})   # was "decide": "decide"
  g.add_edge("audit", "decide")
  ```
  A node returns a **partial** state update; the reducer on `execution_log` appends it.
- **Re-check:** `tests/test_architecture_doc.py::test_every_compiled_node_is_in_the_workflow_diagram` expects exactly four nodes and the doc diagram - update both together; `test_graph_has_the_expected_nodes` in `tests/test_agent.py`.
- **بالعربي:** نضيف method جديد، `add_node`، ونغيّر الـ mapping اللي بيروح لـ `decide` عشان يعدّي عليه، وبعدين `add_edge("audit","decide")`. اللي بيرجّعه الـ node تحديث جزئي للـ state.

## C5. Connect two nodes
- **Where:** `graph.py:344` / `350-351`.
- **Fixed edge:** `g.add_edge("audit", "decide")` (as in C4). **Conditional edge:** `g.add_conditional_edges("node", router_function, {"label": "next_node", ...})` where the router returns one of the labels.
- **Rule to say:** a node with no outgoing edge cannot end the run - connect it to another node or to `END` (`g.add_edge("finalize", END)`).
- **بالعربي:** `add_edge(من, إلى)` للانتقال الثابت، و`add_conditional_edges` لما القرار بدالة بترجّع اسم الـ node.

## C6. Change a conditional routing rule (example: never ask the student about an unknown topic)
- **Where:** `graph.py:331-336` `route_after_tools`.
- **Current:**
  ```python
  if state.get("iteration", 0) >= state.get("max_iterations", st.MAX_ITERATIONS):
      return "finalize"
  if state.get("selected_action") == st.ASK_USER and state.get("clarification"):
      return "clarify"
  return "decide"
  ```
  **Change:** delete the `ASK_USER` branch (3 lines) so the run returns to `decide`.
- **Re-check:** `tests/test_agent_reliability.py::test_an_unknown_topic_with_similar_names_is_put_to_the_student_not_guessed` and `...resume...` will fail on purpose - they document the old rule; the architecture diagram mentions this edge.
- **Be careful (a trap):** routing to `finalize` right after a successful tool is *not* a safe change: `_finalize` (line 312-314) would find no draft answer and compose a forced answer, labelling it "limit reached".
- **بالعربي:** الـ routing كله في دالتين. تغيير القاعدة = تعديل الـ if. لازم نراجع الاختبارات اللي بتوثّق القاعدة القديمة.

## C7. Modify tool input validation (example: allow `top_k` at most 5)
- **Where:** `tools.py:69-72` `SearchArgs`; the tool also has its own limit `rag_tool.py:32` `MAX_TOP_K = 50`.
- **Change:** `top_k: int = Field(4, ge=1, le=5, ...)` (was `le=10`).
- **Effect:** a model call with `top_k=8` now returns a structured `invalid_arguments` error *before* the search runs (`tools.py:300-302`); the existing test with `top_k=99` still passes.
- **Where validation layers are:** schema (agent adapter) -> `ungrounded_ml_args` (ML only) -> the tool's own checks (`_validate`, `invalid_top_k`).
- **بالعربي:** الـ validation طبقتين: pydantic في `tools.py` قبل التنفيذ، وفحوصات الأداة نفسها. نغيّر الحد في الـ schema فيترفض الطلب قبل ما يوصل للأداة.

## C8. Handle an empty result
- **Where (already handled, explain it):**
  - RAG: `rag_tool.py:315-330` returns `sufficient: False`, empty `results`, and a `note`; `final.py:41` `_supports` makes it **not evidence**; `note_lines` adds "Document search found no passage relevant enough...".
  - Graph: `final.py:55-87` `_graph_line` prints "none found within depth ..." for an empty list.
  - ML: there is no "empty" case - missing required fields give `missing_fields`.
- **A change you might be asked for:** add a Note when a graph query returns zero rows - in `final.py` `note_lines`, loop over graph results and append a line when `n_results == 0`.
- **بالعربي:** النتيجة الفاضية مش خطأ، لكن مينفعش تتعامل كدليل. فيه كود بيعلّم الرد إن مفيش معلومة كفاية.

## C9. Handle a missing model file
- **Where (already handled):** `oulad_ml_tool.py:297-299`:
  ```python
  path = model_path(chosen, model_dir)
  if not path.exists():
      return error(f"model_not_trained: {path} not found; run scripts/train_oulad_model.py")
  ```
  A corrupt file gives `prediction_failed` (303-305). The UI turns the code into advice: `src/ui/logic.py:63`.
- **Test:** `tests/test_shipped_models.py::test_a_missing_model_directory_is_reported_not_raised` (pass `model_dir=tmp_path`).
- **Possible extra task:** a friendlier message - edit the text in `ui/logic.py:63` only.
- **بالعربي:** لو الملف مش موجود الأداة بترجّع خطأ منظّم مش exception، والـ UI بيقول للمستخدم يشغّل `train_oulad_model.py`.

## C10. Change the LLM provider
- **Where:** `config.py:18` (`LLM_PROVIDER`), `llm.py:183-223` `build_default_llm`.
- **No code change needed:** in `.env` set `LLM_PROVIDER=anthropic`, `ANTHROPIC_API_KEY=...`, (optional `LLM_MODEL=`) and restart; or `gemini` with `GOOGLE_API_KEY`. The graph, tools and tests are identical - only the chat model object differs.
- **Code path:** `if prov == "ollama": return _build_ollama(model)`; otherwise the key is read, the model name checked (`_check_model_belongs`), and `ChatAnthropic(...)` or `ChatGoogleGenerativeAI(...)` is returned.
- **Honesty:** Anthropic/Gemini were tested only with mocked clients (`tests/test_llm_providers.py`), not live.
- **بالعربي:** تغيير الـ provider بيتم من `.env` من غير ما نعدّل كود. الـ agent شغّال بنفس الطريقة لأن كله بيتعامل مع واجهة LangChain الموحّدة.

## C11. Add a new document to the RAG knowledge base
- **Steps (no code change):**
  1. Put a `.md`, `.txt` or `.pdf` file in `data/docs/`.
  2. Run `.\.venv\Scripts\python.exe scripts/ingest_docs.py` - new files are `ingested`, unchanged ones `unchanged`, changed ones `updated` (`rag_tool.py:208-237`).
  3. Check with the one-liner in the README ("Initialize ChromaDB").
- **Re-check:** the relevance threshold (0.36) was calibrated for the current 7 documents - re-run `tests/test_rag_relevance.py` (it rebuilds an index from `data/docs/`); `tests/test_chroma_rebuild.py` asserts at least 7 documents.
- **بالعربي:** نحط الملف في `data/docs/` ونشغّل `ingest_docs.py`. هو بيقطّعه، يحوّله embeddings، ويضيفه من غير ما يكرر الباقي. بعدها نراجع الـ threshold لأن المحتوى اتغيّر.

## C12. Add a new entity or relationship to Neo4j
- **New topic + prerequisite (no code change):** edit `data/graph/sample_graph.cypher`:
  - add a row to the topics `UNWIND [ ... ]` list (about line 64): `{id:'my-topic', subject:'python-programming', difficulty:2, name:'My Topic', description:'...'}`;
  - add a pair to the `PREREQUISITE_OF` list (about lines 140-158): `['python-basics','my-topic']`;
  - run `.\.venv\Scripts\python.exe scripts/seed_graph.py` (MERGE: adds only the new data, in one transaction - `graph_tool.py:410-414`).
- **Re-check:** `tests/test_graph_tool.py` hard-codes the expected counts (`EXPECTED_NODES`, Topic = 51) - update them; `Q_CYCLES` in the seed integrity check must still report 0 cycles.
- **A new relationship type** (for example `RELATED_TO` variants) also needs the `SCHEMA` dictionary (`graph_tool.py:57`) and a query function; new node labels need a uniqueness constraint line like `sample_graph.cypher:23-27`.
- **بالعربي:** إضافة Topic أو علاقة = سطر في ملف الـ Cypher + تشغيل `seed_graph.py` (MERGE بيضيف الجديد بس). لازم نعدّل أعداد الاختبارات.

---------------------------------------------------------------------------------------------------------------------
### How to answer "can you do it now?"
1. Say the files and lines you would touch. 2. Make the smallest edit. 3. Name the tests that document the old behaviour and run them
(for example `.\.venv\Scripts\python.exe -m pytest tests/test_agent.py -q`). 4. Say what you did **not** verify.
