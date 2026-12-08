# Code demonstration exam: "Show me where..."

How to use: open the file, go to the line, read the pointed code aloud, then explain. Line numbers are from branch `perf-reliability-audit`;
if they moved, search the function name. Quotes are copied from the code. Items that do **not** exist are listed at the end.

---------------------------------------------------------------------------------------------------------------------
## D1. "Show me where you build the agent"
- **File / class:** `src/agent/graph.py` - `AdvisorAgent.__init__` (lines 371-383) and `AgentRuntime.__init__` (71-76).
- **Point at:**
  ```python
  self.llm = llm if llm is not None else build_default_llm()
  self.tools = tools if tools is not None else build_tools(tool_config)
  self.runtime = AgentRuntime(self.llm, self.tools, mi, path)
  self.graph = self.runtime.build()
  ```
- **Examiner expects:** the model, the tools and the compiled graph are created here; `max_iterations` is validated (374-375).
- **بالعربي:** هنا بنبني الـ Agent: بنجيب الموديل (`build_default_llm`)، بنسجّل الأدوات (`build_tools`)، وبنبني الـ graph ونعمله compile. وبنتأكد إن الحد الأقصى بين 1 و5.
- **English:** "`AdvisorAgent` creates the language model, registers the tools and builds the LangGraph workflow. It also rejects an iteration limit above five."
- **Follow-up:** Where does the model object come from? -> `src/agent/llm.py:183` `build_default_llm`.

## D2. "Show me where you define the state"
- **File / class:** `src/agent/state.py` - `AgentState` (34-51); initial values in `initial_state` (54).
- **Point at:** `messages: Annotated[list[BaseMessage], add_messages]` (37), `iteration: int` (38), `tool_results: Annotated[list[dict[str, Any]], operator.add]` (43), `retry_count: int` (46).
- **Examiner expects:** a typed dict with messages, tool results and an iteration counter; reducers on list fields.
- **بالعربي:** الـ State هو الـ TypedDict اللي بيتنقل بين الـ nodes. فيه الرسائل، عداد القرارات `iteration`، نتايج الأدوات، وعدد المحاولات. الحقول اللي عليها `Annotated[..., operator.add]` بتتضاف عليها نتايج جديدة بدل ما تتبدل.
- **English:** "The state is a typed dictionary: the conversation, the decision counter, tool results, the retry count, logs and timings. List fields use reducers so new items are appended."
- **Follow-up:** Why is `max_iterations` in the state? -> so the router can compare `iteration` against it (`graph.py:332`).

## D3. "Show me how you register the nodes"
- **File / function:** `src/agent/graph.py` - `AgentRuntime.build` (338-343).
- **Point at:**
  ```python
  g = StateGraph(AgentState)
  g.add_node("decide", self.decide)
  g.add_node("execute_tools", self.execute_tools)
  g.add_node("clarify", self.clarify)
  g.add_node("finalize", self.finalize)
  ```
- **Examiner expects:** four nodes, each a method taking and returning state updates.
- **بالعربي:** هنا بنسجّل 4 nodes: `decide` (بيسأل الموديل)، `execute_tools` (بينفّذ الأدوات)، `clarify` (بيسأل الطالب)، `finalize` (بيبني الرد النهائي). كل node دالة بتاخد الـ state وبترجّع التحديث.
- **English:** "`build` creates a `StateGraph` over `AgentState` and adds four nodes: decide, execute_tools, clarify and finalize."
- **Follow-up:** Which node calls the LLM? -> only `decide` (and `_compose` in `finalize` when a forced answer is needed).

## D4. "Show me how you connect the nodes"
- **File / function:** `graph.py:344-351`.
- **Point at:** `g.add_edge(START, "decide")`, `g.add_edge("clarify", END)`, `g.add_edge("finalize", END)`.
- **Examiner expects:** a fixed entry (START -> decide), fixed ends, and conditional edges between.
- **بالعربي:** الـ edge العادي بيوصل node بـ node بشكل ثابت: البداية لـ `decide`، و`clarify` و`finalize` بينتهوا. اللي بين `decide` و`execute_tools` شرطي (الـ D5).
- **English:** "The run always starts at `decide`; `clarify` and `finalize` end the run; the transitions in between are conditional."
- **Follow-up:** What happens after `clarify`? -> the run ends and waits; the student's reply starts the graph again with the saved state (`ask`, 410-413).

## D5. "Show me a conditional edge"
- **File / function:** `graph.py:345-349`, routing functions `route_after_decide` (324-328) and `route_after_tools` (331-336).
- **Point at:**
  ```python
  g.add_conditional_edges("decide", self.route_after_decide, {"execute_tools": "execute_tools", "clarify": "clarify", "finalize": "finalize", "decide": "decide", END: END})
  ```
  and
  ```python
  if state.get("iteration", 0) >= state.get("max_iterations", st.MAX_ITERATIONS):
      return "finalize"
  ```
- **Examiner expects:** a routing function that reads the state and returns the next node name.
- **بالعربي:** الـ conditional edge بياخد دالة بتقرأ الـ state وبترجّع اسم الـ node الجاي. `route_after_decide` بتبص على `selected_action` (أداة؟ سؤال؟ رد؟ retry؟). `route_after_tools` لو العداد وصل 5 بتروّح `finalize` وإلا بترجع `decide`.
- **English:** "A conditional edge calls a routing function over the state and maps the returned string to a node. After tools, we go back to `decide` unless the limit is reached."
- **Follow-up:** What is the `RETRY` route? -> `route_after_decide` returns `"decide"` again if retries are allowed (325-326).

## D6. "Show me where the graph is compiled"
- **File / function:** `graph.py:352` `return g.compile()`; used at `:381` `self.graph = self.runtime.build()`; invoked at `:419`.
- **Point at:** `out: AgentState = self.graph.invoke(start, config={"recursion_limit": 60})`.
- **Examiner expects:** compile returns a runnable; `invoke` runs it from the initial state.
- **بالعربي:** `compile()` بتحوّل تعريف الـ graph لحاجة قابلة للتشغيل. و`invoke` بتشغّله بالـ state الابتدائي. الـ `recursion_limit` شبكة أمان من LangGraph، لكن الحد الحقيقي هو 5 قرارات.
- **English:** "`build()` ends with `g.compile()`. `ask()` runs it with `graph.invoke`; the recursion limit is only a safety net - the real limit is five decisions."
- **Follow-up:** What does `invoke` return? -> the final state.

## D7. "Show me how the LLM selects a tool"
- **File / function:** `graph.py:76` (`bind_tools`), `:121` (`invoke`), `:132` (reading `ai.tool_calls`).
- **Point at:**
  ```python
  self.decider = llm.bind_tools([spec.as_langchain_tool() for spec in tools.values()])
  ...
  ai = self.decider.invoke([SystemMessage(DECISION_PROMPT)] + list(state["messages"]) + [note])
  calls = [{"id": c["id"], "name": c["name"], "args": dict(c.get("args") or {})} for c in (ai.tool_calls or [])]
  ```
- **Examiner expects:** tools are described to the model; its answer contains `tool_calls` with a name and arguments.
- **بالعربي:** الموديل بيشوف وصف الأدوات (bind_tools) ومعاه الرسائل والـ prompt، وبيرد بـ `tool_calls` فيها اسم الأداة والـ arguments. إحنا بنقرأهم هنا. هو ما بينفّذش حاجة.
- **English:** "We bind the tool schemas to the model, call it with the system prompt and the conversation, and read `tool_calls` from its reply. The model only chooses; it does not execute."
- **Follow-up:** Where is the prompt that guides the choice? -> `src/agent/prompts.py:3` `DECISION_PROMPT`.

## D8. "Show me where the selected tool is executed"
- **File / function:** `graph.py:228-241` `_run_calls`; line 233 `result = run_tool(self.tools, call["name"], call["args"], student_text)`; `tools.py:294-311` `run_tool`.
- **Point at:** `args = spec.args_schema.model_validate(raw_args or {}).model_dump(exclude_none=True)` (tools.py:300) then `return spec.func(args)` (309).
- **Examiner expects:** validation first, then the real function; parallel threads when several calls.
- **بالعربي:** `_run_calls` بينفّذ كل أداة عن طريق `run_tool`. `run_tool` بيتحقق من الـ arguments بـ pydantic الأول، وبعدين بينادي الدالة الحقيقية. لو فيه أكتر من أداة بتشتغل في threads بالتوازي والترتيب بيفضل زي ما هو.
- **English:** "`run_tool` validates the arguments against the schema and only then calls the real function. Several calls of one decision run in parallel threads, and results keep their order."
- **Follow-up:** What if validation fails? -> `validation_error` returns a structured `invalid_arguments`; the tool never runs (302).

## D9. "Show me how results return to the state"
- **File / function:** `graph.py:243-269` `_execute_tools`.
- **Point at:**
  ```python
  results.append({"iteration": i, "tool": call["name"], "call_id": call["id"], "args": call["args"], "result": result})
  messages.append(ToolMessage(content=compact_for_llm(call["name"], result), tool_call_id=call["id"], ...))
  ...
  out = {"tool_results": results, "messages": messages, ...}
  ```
- **Examiner expects:** the full result goes to `tool_results`; a compact version goes to the model as a `ToolMessage`.
- **بالعربي:** النتيجة الكاملة بتتخزن في `tool_results` (وبيها الـ Evidence بعدين)، ونسخة مختصرة بتتبعت للموديل كـ ToolMessage عشان يشوفها في القرار الجاي. الـ node بيرجّع dict والـ reducers بيضيفوه للـ state.
- **English:** "The full result is appended to `tool_results` for grounding and logging, and a compact JSON version is added to the messages so the model sees it in the next decision."
- **Follow-up:** Why compact? -> fewer tokens and no echoing of private fields (`tools.py:315` `compact_for_llm`).

## D10. "Show me how you handle tool errors"
- **File / function:** `tools.py:294-311` (`run_tool` never raises), `:278-292` (`CORRECTABLE_ERRORS`, `ASK_ERRORS`, `error_kind`), `graph.py:172-183` (`_retry_note`), `final.py:141` (`note_lines`).
- **Point at:** `except Exception as exc: return error(f"tool_exception: {type(exc).__name__}: {exc}")` (310-311).
- **Examiner expects:** exceptions become structured errors; correctable ones can be retried; failures are reported, never used as evidence.
- **بالعربي:** أي خطأ بيتحوّل لـ `{status:"error"}`. الأخطاء اللي ممكن تتصلح (arguments غلط) بنعمل لها retry محدود (2) وبيتحسب من الـ 5. وفي الآخر بتظهر في Notes كفشل ومبتتحسبش Evidence.
- **English:** "Every failure becomes a structured error. Correctable ones trigger at most two counted retries; all failures are reported in the Notes and never used as evidence."
- **Follow-up:** Which errors are not retried? -> database unavailable, not-found, invalid values.

## D11. "Show me how you implement clarification"
- **File / function:** `graph.py:147-150` (`ask_user` branch), `:186-193` (`_is_prose_clarification`), `:272-280` (`clarify`), `:410-413` (resume in `ask`).
- **Point at:**
  ```python
  if self.awaiting_clarification:   # the student is answering our question: same request
      prev = self.state
      start = AgentState(**{**prev, "messages": list(prev["messages"]) + [HumanMessage(content=text)], "status": st.RUNNING, ...})
  ```
- **Examiner expects:** the graph stops at `clarify`; the next message continues the same state (counter preserved).
- **بالعربي:** لما الموديل يسأل، الـ graph بيوصل لـ `clarify` وبيقف بـ status = needs_clarification. لما الطالب يرد، `ask` بيلاقي إن فيه clarification شغّال فبياخد الـ state القديم ويضيف الرد ويكمّل — العداد `iteration` مش بيتصفّر.
- **English:** "The run stops at `clarify`. The student's reply is appended to the saved state and the same run continues, so the decision counter is preserved."
- **Follow-up:** Test? -> `tests/test_agent.py::test_missing_information_triggers_a_clarification_and_then_resumes`.

## D12. "Show me where the iteration limit is enforced"
- **File / function:** `graph.py:112` (`_decide` guard), `:332` (`route_after_tools`), `:374-375` (constructor), `state.py:15` (`MAX_ITERATIONS = 5`), `config.py:60`.
- **Point at:** `if i >= self.max_iterations:     # a sixth decision is never made` (112) and `if state.get("iteration", 0) >= state.get("max_iterations", st.MAX_ITERATIONS): return "finalize"` (332-333).
- **Examiner expects:** more than one defence; counting decisions not tool calls.
- **بالعربي:** الحد متحمي في 3 أماكن: الـ node نفسه بيرفض قرار سادس، والـ router بيروّح `finalize` عند 5، والـ constructor بيرفض أي قيمة أكبر من 5. الـ `iteration` بتزيد مرة لكل قرار حتى لو الأدوات أكتر من واحدة.
- **English:** "`_decide` refuses to run a sixth decision, `route_after_tools` sends the run to `finalize` at five, and the constructor rejects values above five."
- **Follow-up:** What do tests show? -> `test_exactly_five_decisions_then_a_forced_grounded_answer`.

## D13. "Show me how you generate the final response"
- **File / function:** `graph.py:310-320` `_finalize`; `final.py:182` `assemble_final`, `:89` `evidence_lines`, `:141` `note_lines`.
- **Point at:** `final = assemble_final(answer, state, limit_reached=limit)` (315).
- **Examiner expects:** model text plus code-built Evidence and Notes; forced composition at the limit.
- **بالعربي:** لو الموديل رد بنص نهائي بنستخدمه، ولو وصلنا الحد بنعمل `_compose` (استدعاء بدون أدوات). بعدين `assemble_final` بيضيف قسم Evidence (من نتايج الأدوات الناجحة) وقسم Notes (تنبيهات).
- **English:** "The final answer is the model's text, or a forced composition at the limit, followed by an Evidence section and a Notes section that code builds from the tool results."
- **Follow-up:** What goes in Notes? -> prediction scope, failed tools, filled-in fields, relevance warnings, 'limit reached'.

## D14. "Show me where the ML model is loaded"
- **File / function:** `src/tools/oulad_ml_tool.py:179-187` `_load_bundle` / `load_model`, called at `:301-302`.
- **Point at:**
  ```python
  @functools.lru_cache(maxsize=4)
  def _load_bundle(path: str, mtime_ns: int, size: int) -> dict:
      return joblib.load(path)
  ```
- **Examiner expects:** `joblib.load` of the saved file; caching.
- **بالعربي:** الموديل بيتحمّل من `models/oulad_early.joblib` أو midterm بـ `joblib.load`. عملنا cache بحيث يتحمّل مرة، ولو الملف اتغيّر (mtime/size) بيتحمّل من جديد.
- **English:** "The saved pipeline is loaded with `joblib.load`, cached by file path, modification time and size, so a retrained file is never stale."
- **Follow-up:** What if the file is missing? -> `model_not_trained` error (298-299).

## D15. "Show me where the prediction happens"
- **File / function:** `oulad_ml_tool.py:286` `predict_future_assessment`; line 313.
- **Point at:** `pred = float(np.clip(bundle["pipeline"].predict(row)[0], 0, 100))`.
- **Examiner expects:** validation, then one row to the saved pipeline, clipped to 0-100.
- **بالعربي:** بعد التحقق (`_validate`) بنبني صف واحد (`_feature_row`) ونديه للـ pipeline المحفوظ (preprocessing + Random Forest) ونقصّ الناتج بين 0 و100.
- **English:** "After validation we build one feature row and call `predict` on the saved pipeline, clipping the result to 0-100."
- **Follow-up:** What is returned? -> a structured result with the value, scenario, label 'PREDICTION - not an actual result', caveats and inputs used.

## D16. "Show me where embeddings are created or used"
- **File / function:** `src/tools/rag_tool.py:63-78` `SentenceTransformerEmbedder`; used in `_embed` (98) and at search (295).
- **Point at:** `vecs = self._load().encode(texts, batch_size=32, normalize_embeddings=True, show_progress_bar=False)` (78) and `qvec = embedder([query.strip()])[0]` (295).
- **Examiner expects:** the same model embeds documents at ingestion and the question at search time.
- **بالعربي:** نفس الموديل (`all-MiniLM-L6-v2`) بيحوّل المقاطع لـ vectors وقت الـ ingestion، وبيحوّل السؤال لـ vector وقت البحث. التحميل lazy يعني أول مرة بس.
- **English:** "The same Sentence-Transformers model embeds the document chunks at ingestion and the user's query at search time."
- **Follow-up:** What if the collection was built with another model? -> `_model_mismatch` returns an error (105).

## D17. "Show me where ChromaDB retrieves documents"
- **File / function:** `rag_tool.py:256` `search_knowledge_base`; lines 299-303 (query), 315-330 (relevance).
- **Point at:** `res = col.query(query_embeddings=[qvec], n_results=min(top_k, n_chunks), include=["documents", "metadatas", "distances"])` (301-302).
- **Examiner expects:** vector query, metadata and distances returned; similarity = 1 - distance.
- **بالعربي:** بنبعت الـ vector بتاع السؤال لـ Chroma وهو بيرجّع أقرب المقاطع مع الـ metadata (الاسم، الـ chunk id) والمسافة. بعدين بنحسب similarity وبنقارنها بالـ threshold.
- **English:** "We query the collection with the question's embedding and get the nearest chunks with metadata and distances; then similarity is computed and compared with the relevance threshold."
- **Follow-up:** Where is the collection created? -> `rag_tool.py:167` (cosine space, `upsert` at 237).

## D18. "Show me an actual Neo4j query"
- **File / function:** `src/tools/graph_tool.py:262-272` `Q_PREREQUISITES`, `:451` `_traverse`, `:466` `find_prerequisites`, driver call `:189` (`execute_query`).
- **Point at:** `MATCH path = (p:Topic)-[:PREREQUISITE_OF*1..6]->(t)` and `WHERE length(path) <= $max_depth`.
- **Examiner expects:** a real Cypher pattern with parameters.
- **بالعربي:** ده query بيدور على أي Topic وصل للموضوع عن طريق سلسلة PREREQUISITE_OF (من 1 لـ 6 خطوات)، وياخد أقصر مسار، ويرجّع الاسم والمسافة والمسار. `$uid` و`$max_depth` parameters مش نص متركّب.
- **English:** "This Cypher query finds every topic that leads to the requested topic through one to six PREREQUISITE_OF steps, keeps the shortest path and returns name, distance and path. Values are parameters."
- **Follow-up:** Where is the seed data? -> `data/graph/sample_graph.cypher`, loaded by `scripts/seed_graph.py` -> `initialize_graph` (380).

## D19. "Show me how the UI calls the agent"
- **File / function:** `app.py:105-135` `main`; `src/ui/logic.py:173-197` `process_pending`; call at line 187.
- **Point at:** `result = agent.ask(text)` (logic.py:187); `ui.process_pending(ss)` (app.py:134).
- **Examiner expects:** the UI has no agent logic; one call per queued message; the result is stored in session state.
- **بالعربي:** الـ UI بيحط الرسالة في `pending_input` ويعيد الرسم، وفي الـ rerun التاني بينادي `agent.ask(text)` مرة واحدة ويحفظ الرد. الـ agent عايش في `st.session_state`، يعني لكل مستخدم واحد.
- **English:** "`app.py` queues the message, reruns, then `process_pending` calls `agent.ask(text)` once and stores the reply in the session."
- **Follow-up:** Where is the agent created? -> `ensure_agent` (`ui/logic.py:141`), called at `app.py:108`.

## D20. "Show me how the logs are generated"
- **File / function:** `graph.py:79-87` `_log`; `src/logging_utils.py:23-54` (`make_log_entry`, `write_log_entry`).
- **Point at:** the dictionary with `timestamp`, `run_id`, `iteration`, `action`, `tool`, `tool_input`, `tool_output`, `status`, `error` (logging_utils.py:34-44).
- **Examiner expects:** every decision and tool call writes one JSON line; inputs are sanitised.
- **بالعربي:** `_log` بيعمل entry بالحقول المطلوبة ويكتبه سطر JSON في `logs/agent_runs.jsonl`. الـ input بيتحجب منه الحقول الديموغرافية (`redact_input`). ومعاه ملف تاني للتوقيتات.
- **English:** "`_log` builds an entry with iteration, action, tool, sanitised input, summarised output, status and error and appends it as one JSON line."
- **Follow-up:** Where is a real sample? -> `logs/samples/live_qwen2.5-3b_agent_runs.jsonl`.

---------------------------------------------------------------------------------------------------------------------
## Extra demonstrations an examiner may add
- **Tool registry:** `tools.py:120-150` `build_tools`, tool constants `:25-28`.
- **Argument schema with `extra="forbid"`:** `tools.py:41-42`; ML required fields `oulad_ml_tool.py:164`.
- **Temperature / provider:** `llm.py:143-146`, `config.py:18`.
- **Leakage rules text:** `oulad_data.py:19-24`.
- **Student-level split:** `oulad_data.py:248`, used at `oulad_ml_tool.py:103`.
- **Chunking:** `rag_loader.py:128`.
- **Constraints:** `sample_graph.cypher:23-27`.

## Things that do NOT exist (say so, do not bluff)
- No long-term memory or database of conversations (history is in memory; the app keeps the last 3 exchanges - `graph.py` `HISTORY_MESSAGES`).
- No user authentication, no streaming of the answer, no GPU configuration.
- No dropout/withdrawal model; no per-prediction explanation (feature importance).
- The UCI model in `archive/uci_ml/` is not used by the running system.
- No CI pipeline and no clean-machine install test.
- Cloud providers (Anthropic, Gemini) were not run live.
