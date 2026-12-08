# Question bank (60 questions, 14 areas)

Format of every question: English question, meaning in Egyptian Arabic, explanation in Egyptian Arabic, a short English model answer you can say
aloud, an example from our project, the exact code location, a follow-up an examiner may ask, and a common mistake.
**IMPLEMENTED** = in our code. **NOT IMPLEMENTED / NOT VERIFIED** is stated explicitly where it matters.
Line numbers are from the current branch; search the function name if they moved.

---------------------------------------------------------------------------------------------------------------------
## Area 1 - General data science and AI

### Q1. What is the difference between regression and classification?
- **معنى السؤال:** الفرق بين التنبؤ برقم والتنبؤ بفئة.
- **الشرح:** Regression بيتنبأ برقم مستمر (زي درجة من 0 لـ 100). Classification بيختار فئة (ناجح/راسب). إحنا عملنا Regression لأن الهدف رقم.
- **Model answer:** Regression predicts a continuous number; classification predicts a category. Our target, Future Assessment Performance, is a number from 0 to 100, so we used regression.
- **Example in SPA:** The prediction 68.82 / 100 for module AAA, presentation 2013J (a real run).
- **Code:** `src/tools/oulad_ml_tool.py:56` `RandomForestRegressor`, `:313` `np.clip(... predict(row)[0], 0, 100)`.
- **Follow-up:** Could you turn it into classification? (Yes: threshold the score; not implemented.)
- **Avoid:** Saying we predict "pass/fail" or "dropout". We do not.

### Q2. Why do we split data into train and test sets, and what is overfitting?
- **معنى السؤال:** ليه بنقسم الداتا؟ وإيه هو الـ overfitting؟
- **الشرح:** بنتدرّب على جزء ونقيس على جزء الموديل ماشافهوش، عشان نعرف أداءه الحقيقي. Overfitting إن الموديل يحفظ التدريب ويفشل على داتا جديدة.
- **Model answer:** We train on one part and evaluate on unseen data to estimate real performance. Overfitting means the model memorises the training data and does badly on new data.
- **Example in SPA:** 80/20 split by student (23,028 train, 5,757 test students); Random Forest limited with `max_depth=10`, `min_samples_leaf=25`.
- **Code:** `oulad_ml_tool.py:103` `od.student_split(...)`, `:56` `RF_PARAMS`; `oulad_data.py:248`.
- **Follow-up:** Why not a random row split? (Rows of the same student would be in both sets - leakage.)
- **Avoid:** Saying the test set was used to choose parameters. The parameters were chosen on a validation split taken from the training students only (comment above `RF_PARAMS`).

### Q3. What do MAE, RMSE and R2 mean?
- **معنى السؤال:** معنى مقاييس التقييم.
- **الشرح:** MAE متوسط الخطأ المطلق (بنفس وحدة الدرجة). RMSE بيعاقب الأخطاء الكبيرة أكتر. R2 بيقول الموديل فسّر قد إيه من التباين مقارنة بالمتوسط (0 = زي المتوسط، 1 = مثالي).
- **Model answer:** MAE is the average absolute error; RMSE penalises large errors more; R2 says how much variance the model explains compared with always predicting the mean.
- **Example in SPA:** Early scenario: MAE 11.69, RMSE 15.32, R2 0.17 (baseline MAE 13.15, R2 0). Midterm: MAE 8.67, RMSE 11.82, R2 0.53.
- **Code:** `models/oulad_metrics.json`; `oulad_ml_tool.py:80` `_metrics`.
- **Follow-up:** Is R2 0.17 good? (Weak but better than the baseline; before the module starts there is little information.)
- **Avoid:** Calling the early model accurate. Be honest: it is a rough estimate.

### Q4. What is a baseline and why do we use one?
- **معنى السؤال:** إيه الـ baseline وليه؟
- **الشرح:** موديل بسيط جداً (بيتنبأ بالمتوسط) نقارن بيه. لو موديلنا مش أحسن منه يبقى ملوش لازمة.
- **Model answer:** A baseline is a trivial model, here "always predict the mean". A real model must beat it.
- **Example in SPA:** We train `DummyRegressor`, `LinearRegression` and `RandomForestRegressor` and save the Random Forest.
- **Code:** `oulad_ml_tool.py:132-134`.
- **Follow-up:** Why Random Forest? (Best test metrics among the three; non-linear; robust.)
- **Avoid:** Saying the forest was picked "because it is advanced".

---------------------------------------------------------------------------------------------------------------------
## Area 2 - LLMs and AI agents

### Q5. What is a Large Language Model?
- **معنى السؤال:** إيه هو LLM؟
- **الشرح:** موديل متدرّب على نصوص كتير بيتنبأ بالكلمة/التوكن اللي بعد كده. بيولّد نص ومن الممكن يطلب أداة. ممكن يغلط أو "يهلوس".
- **Model answer:** An LLM is a neural network trained on large text that generates the next tokens. It can write answers and request tools, but it can make mistakes.
- **Example in SPA:** Local `qwen2.5:3b` run by Ollama (3 billion parameters), temperature 0.
- **Code:** `src/agent/llm.py:122` `_build_ollama` (`ChatOllama(... temperature ...)` 143-146); `config.py:18`.
- **Follow-up:** Why a small local model? (Free, private, reproducible; the cost is speed and weaker tool use.)
- **Avoid:** Claiming it "knows" our data. It only sees what we send.

### Q6. What is an AI agent?
- **معنى السؤال:** إيه هو الـ Agent؟
- **الشرح:** برنامج بيستخدم LLM يقرر الخطوة الجاية في حلقة: يستدعي أداة، يسأل المستخدم، أو يرد. وبيشوف نتيجة كل خطوة قبل ما يقرر اللي بعدها.
- **Model answer:** An agent is a loop where a model chooses the next action, observes the result, and repeats until it can answer.
- **Example in SPA:** For "predict my performance in BBB 2014J" decision 1 calls the ML tool, decision 2 writes the answer.
- **Code:** `src/agent/graph.py:110` `_decide`, `:338` `build`.
- **Follow-up:** Is a fixed pipeline an agent? (No - the order is not chosen by a model.)
- **Avoid:** Saying "all three tools run for every question". They do not.

### Q7. Does the LLM execute our Python functions?
- **معنى السؤال:** الموديل بينفذ الدوال؟
- **الشرح:** لأ. الموديل بيرجّع اسم الأداة وArguments (JSON). الكود بتاعنا بيتحقق منها وبينفذ الدالة الحقيقية.
- **Model answer:** No. The model only returns a tool name and arguments; our code validates and executes the real function.
- **Example in SPA:** The registered LangChain tool has an empty function (`lambda **kw: ""`); the real call happens in `run_tool`.
- **Code:** `tools.py:115-117` `as_langchain_tool`; `tools.py:294-311` `run_tool`; `graph.py:233`.
- **Follow-up:** Why does that matter for safety? (Validation happens before any execution; the model cannot run arbitrary code or Cypher.)
- **Avoid:** Saying "the LLM calls the database".

### Q8. What does `bind_tools` do?
- **معنى السؤال:** وظيفة bind_tools.
- **الشرح:** بتبعت للموديل وصف الأدوات (الاسم، الوصف، schema الـ arguments) مع كل طلب، فيقدر يرد بـ tool call منظّم.
- **Model answer:** `bind_tools` attaches the tools' names, descriptions and argument schemas to every request so the model can answer with a structured tool call.
- **Example in SPA:** Four tools are bound: the ML predictor, document search, graph query and `ask_user`.
- **Code:** `graph.py:76` `self.decider = llm.bind_tools([...])`; schemas `tools.py:45-92`.
- **Follow-up:** What if the model sends an unknown field? (`extra="forbid"` rejects it before execution - `tools.py:41-42`.)
- **Avoid:** Confusing it with executing tools.

### Q9. Why a local model (Ollama, qwen2.5:3b) and not a cloud model?
- **معنى السؤال:** ليه موديل محلي؟
- **الشرح:** مجاني، مفيش API key، الداتا ما بتخرجش من الجهاز، ويشتغل على جهاز الطلبة. العيب: بطيء (3-7 توكن/ثانية على الـ CPU) وأضعف في اختيار الأدوات.
- **Model answer:** It is free, private and reproducible without an API key. The trade-off is speed and weaker tool use compared with large cloud models.
- **Example in SPA:** About 35 s for a short warm answer; minutes for multi-tool answers on the 8 GB laptop.
- **Code:** `config.py:18` (`LLM_PROVIDER` default `ollama`), `llm.py:183` `build_default_llm` (also `anthropic`, `gemini`).
- **Follow-up:** Did you test Anthropic/Gemini live? (No - only with mocked clients.)
- **Avoid:** Claiming cloud providers were verified.

### Q10. What is temperature, and why 0?
- **معنى السؤال:** معنى temperature.
- **الشرح:** بتتحكم في العشوائية. 0 = الأكثر ثباتاً، مناسب لاستدعاء الأدوات.
- **Model answer:** Temperature controls randomness; 0 makes output as deterministic as possible, which helps reliable tool calling.
- **Example in SPA:** `OLLAMA_TEMPERATURE=0`.
- **Code:** `config.py` (`OLLAMA_TEMPERATURE`), `llm.py:143`.
- **Follow-up:** Is the output then always identical? (Mostly, but not guaranteed on every machine.)
- **Avoid:** Saying temperature 0 guarantees correctness.

---------------------------------------------------------------------------------------------------------------------
## Area 3 - Machine learning and OULAD

### Q11. What is OULAD?
- **معنى السؤال:** إيه الـ OULAD؟
- **الشرح:** Open University Learning Analytics Dataset: بيانات حقيقية لطلاب جامعة مفتوحة (تسجيل، درجات واجبات، نشاط على الموقع). 28,785 طالب و32,593 تسجيل في الموديولات.
- **Model answer:** OULAD is a real, public dataset from the Open University: student demographics, assessments and clicks on the course site.
- **Example in SPA:** Tables such as `studentInfo` and the click logs are loaded and aggregated.
- **Code:** `oulad_data.py:94` `load_tables`, `:101` `aggregate_clicks`; `docs/oulad_dataset_inspection.md`.
- **Follow-up:** Where is the raw data in the repo? (Not committed - 450 MB, downloaded by README steps; only the trained models are committed.)
- **Avoid:** Confusing it with the archived UCI student-math data in `archive/uci_ml/` (old, not used).

### Q12. What exactly is the prediction target?
- **معنى السؤال:** إيه الـ target بالظبط؟
- **الشرح:** Future Assessment Performance = متوسط مرجّح لدرجات الواجبات (TMA/CMA) اللي ميعادها بعد يوم التنبؤ. مش درجة نهائية.
- **Model answer:** The weighted mean (0-100) of the student's future TMA/CMA scores, i.e. assessments due after the prediction day. It is not a final course grade.
- **Example in SPA:** Early scenario: day 0; midterm scenario: day 100.
- **Code:** `oulad_data.py:5-13`, `build_target` (167), `SCENARIO_DAYS` (36).
- **Follow-up:** Does it predict dropout? (No: only students who keep submitting work are included - `oulad_data.py:15-17`.)
- **Avoid:** Saying "we predict the final result" or "dropout risk".

### Q13. What is data leakage and how do you prevent it?
- **معنى السؤال:** تسريب البيانات.
- **الشرح:** لما الموديل يشوف معلومة من المستقبل وقت التدريب فيطلع أداء وهمي. إحنا بنستخدم نشاط ودرجات لحد يوم التنبؤ فقط، والتارجت من واجبات بعده، والتقسيم على مستوى الطالب.
- **Model answer:** Leakage means using information that would not be available at prediction time. We use only clicks and scores up to day T, the target uses later assessments only, and the split is by student.
- **Example in SPA:** `final_result` and `date_unregistration` are never features.
- **Code:** `oulad_data.py:19-24` (rules), `ml_tool.py:103-104`.
- **Follow-up:** How is it verified? (Tests in `tests/test_oulad_data.py`.)
- **Avoid:** Describing leakage only as "duplicates between train and test".

### Q14. What are the two scenarios, and which fields are required?
- **معنى السؤال:** السيناريوهات والحقول المطلوبة.
- **الشرح:** Early (قبل بداية المادة): محتاج `code_module` و`code_presentation`. Midterm (يوم 100): كمان `n_submitted` و`score_mean`. باقي الحقول اختيارية.
- **Model answer:** Early needs the module and presentation codes; midterm also needs the number of submitted assessments and their mean score. Everything else is optional.
- **Example in SPA:** "BBB 2014J" alone gives an early prediction (73.03 in one live run).
- **Code:** `oulad_ml_tool.py:164` `REQUIRED`, `:201` `_select_scenario`, `:217` `_validate`.
- **Follow-up:** What if the student gives only `n_submitted`? (`missing_fields` error - half of the midterm pair.)
- **Avoid:** Saying demographics are required.

### Q15. What happens to optional fields the student did not give?
- **معنى السؤال:** الحقول الاختيارية اللي ماتدخلتش.
- **الشرح:** الـ pipeline المحفوظ فيه SimpleImputer: بيملأها بالـ median (أرقام) أو أكتر قيمة تكراراً (فئات) من بيانات التدريب. إحنا بنعلن ده في الرد (Notes) ومبنخترعش قيم.
- **Model answer:** The saved pipeline imputes them with training medians (numbers) or most frequent values (categories). We report which fields were filled in and never invent values for required fields.
- **Example in SPA:** The Notes line "Not provided, so filled by the model's preprocessing with typical training values: ...".
- **Code:** `oulad_ml_tool.py:67-77` (imputers), `:192` `IMPUTATION_NOTE`, `final.py:141` `note_lines`.
- **Follow-up:** Does that change accuracy? (Yes, less personal - a sensitivity study is a planned task, not done.)
- **Avoid:** Saying "the tool uses defaults we chose". The imputation is learned from training data.

### Q16. What is inside the saved model file?
- **معنى السؤال:** إيه جوه ملف joblib؟
- **الشرح:** dictionary فيه الـ pipeline كامل (preprocessing + RandomForest)، والسيناريو، واليوم، وقايمة الـ features، والفئات المسموحة، ومدد المواد، ومقاييس التقييم.
- **Model answer:** A dictionary with the whole scikit-learn pipeline, the scenario and day, feature lists, allowed categories, course lengths and the evaluation results.
- **Example in SPA:** `models/oulad_early.joblib` and `oulad_midterm.joblib` (about 1.5 MB each).
- **Code:** `oulad_ml_tool.py:149-152` (`joblib.dump`), `:185` `load_model`.
- **Follow-up:** Why one file per scenario? (Different features and prediction day.)
- **Avoid:** Saying only the Random Forest is saved - the preprocessing is saved too.

---------------------------------------------------------------------------------------------------------------------
## Area 4 - RAG, embeddings and ChromaDB

### Q17. What is RAG?
- **معنى السؤال:** إيه الـ RAG؟
- **الشرح:** Retrieval-Augmented Generation: الأول نجيب مقاطع مناسبة من مستنداتنا، وبعدين الرد يعتمد عليها بدل ما الموديل يجاوب من ذاكرته.
- **Model answer:** RAG retrieves relevant passages from our documents first, then the answer is based on them instead of the model's memory.
- **Example in SPA:** "How can I manage my study time?" retrieves passages from `time_management_and_planning.md`; the Evidence section lists them.
- **Code:** `rag_tool.py:256` `search_knowledge_base`, `final.py:89` `evidence_lines`.
- **Follow-up:** Does the model quote the passages? (The Evidence section quotes excerpts built by code, not by the model.)
- **Avoid:** Saying retrieval proves the answer is correct.

### Q18. What are embeddings?
- **معنى السؤال:** إيه هي الـ embeddings؟
- **الشرح:** تمثيل النص كـ vector من أرقام بحيث المعاني المتقاربة تبقى vectors قريبة. بنستخدم `all-MiniLM-L6-v2`.
- **Model answer:** Embeddings turn text into numeric vectors so that texts with similar meaning are close together. We use `sentence-transformers/all-MiniLM-L6-v2`.
- **Example in SPA:** "why do I forget when I stay up late" finds the sleep document with no shared keywords.
- **Code:** `rag_tool.py:63-78` `SentenceTransformerEmbedder` (`encode(... normalize_embeddings=True)`), used at ingest (98) and search (295).
- **Follow-up:** Is it keyword search? (No - it matches meaning; test `tests/test_chroma_rebuild.py`.)
- **Avoid:** Saying the embedding model is trained by us. It is pre-trained and downloaded (about 87 MB).

### Q19. What is a vector database, and why ChromaDB?
- **معنى السؤال:** إيه الـ vector DB؟
- **الشرح:** قاعدة بيانات بتخزن vectors وبتدور على الأقرب بسرعة. Chroma خفيفة، محلية، وبتحفظ على القرص (persistent) بدون سيرفر.
- **Model answer:** A vector database stores embeddings and finds the nearest ones quickly. ChromaDB is lightweight, local and persists to disk.
- **Example in SPA:** `chroma_db/` holds 7 documents as 19 chunks, collection `educational_docs`.
- **Code:** `rag_tool.py:95` `PersistentClient`, `:167` `metadata={"hnsw:space": "cosine"}`, `:237` `upsert`.
- **Follow-up:** Is `chroma_db/` in git? (No; it is rebuilt with `scripts/ingest_docs.py`.)
- **Avoid:** Saying Chroma is the same as Neo4j.

### Q20. What is chunking and why overlap?
- **معنى السؤال:** تقطيع المستندات.
- **الشرح:** بنقسم المستند لقطع 800 حرف بتداخل 100 حرف، عشان كل قطعة تتحط في vector واحد، والتداخل يمنع قطع الجملة من نص معناها.
- **Model answer:** We split documents into 800-character chunks with 100 characters of overlap so each vector covers a focused passage and sentences cut at a boundary still appear whole in a neighbour.
- **Example in SPA:** 7 documents become 19 chunks.
- **Code:** `rag_loader.py:128` `chunk_text`; `config.py` `CHUNK_SIZE`, `CHUNK_OVERLAP`.
- **Follow-up:** Was the chunk size optimised? (Not yet; a comparison study is a planned task.)
- **Avoid:** Claiming 800 is proven best.

### Q21. What is cosine similarity and what does the score mean?
- **معنى السؤال:** معنى similarity.
- **الشرح:** بنقيس الزاوية بين vectors. Chroma بترجع distance، وإحنا بنحسب similarity = 1 - distance. كل ما قرب لـ 1 يبقى أقرب في المعنى.
- **Model answer:** Cosine similarity measures the angle between two vectors. Chroma returns a distance; we report similarity = 1 - distance, where higher means closer in meaning.
- **Example in SPA:** Relevant passages scored about 0.39-0.78; unrelated questions scored below 0.34.
- **Code:** `rag_tool.py:167` (cosine), `search_knowledge_base` result building (`similarity`).
- **Follow-up:** Does 0.4 mean 40% correct? (No - it is a similarity score, not a probability.)
- **Avoid:** Treating the score as accuracy.

### Q22. A search always returns neighbours. How do you know the knowledge base does not contain the answer?
- **معنى السؤال:** الـ retrieval دايماً بيرجّع حاجة، ازاي نعرف إنها مش مناسبة؟
- **الشرح:** حطينا threshold = 0.36 لموديل MiniLM، مأخوذ من قياس 38 سؤال (المغطّى 0.39-0.78، غير المغطّى 0.02-0.33). لو مفيش قطعة فوق الحد، `sufficient=False` والرد بيقول إن المعلومة مش موجودة وبلاش نعتبر القطع دليل.
- **Model answer:** Retrieval always returns nearest passages, so we compare each score with a threshold calibrated for our embedding model (0.36, measured on 38 labelled questions). If nothing reaches it, the tool says so and the answer states that the knowledge base does not contain the information.
- **Example in SPA:** "What does the knowledge base say about Pandas DataFrames?" has best similarity about 0.19-0.29 -> insufficient.
- **Code:** `rag_tool.py:39` `CALIBRATED_MIN_SIMILARITY`, `:44` `relevance_threshold`, `:317-330`; `final.py:41` `_supports`; `tests/test_rag_relevance.py`.
- **Follow-up:** How safe is 0.36? (The gap is narrow, about 0.057; a differently phrased question could fall below it. Not verified live through the agent.)
- **Avoid:** Calling the threshold "perfect" or "arbitrary" - it is calibrated but limited.

### Q23. How is ingestion repeatable (idempotent)?
- **معنى السؤال:** ازاي الـ ingestion ماتتكررش الداتا؟
- **الشرح:** كل مستند له id ثابت من اسمه؛ لو الملف ما اتغيرش بيتخطى؛ لو اتغير بيتبدل بس chunks بتاعته؛ `upsert` بدل `add`.
- **Model answer:** Each document has a stable id; unchanged files are skipped, changed files replace only their own chunks, and we use `upsert`.
- **Example in SPA:** Running `scripts/ingest_docs.py` twice reports `unchanged` the second time.
- **Code:** `rag_loader.py:44` `make_doc_id`, `rag_tool.py:208-237` `_ingest_one`; `tests/test_chroma_rebuild.py`.
- **Follow-up:** How do you rebuild from scratch? (`--reset` deletes only the named collection.)
- **Avoid:** Saying it deletes and recreates every time.

---------------------------------------------------------------------------------------------------------------------
## Area 5 - Neo4j and knowledge graphs

### Q24. What is a graph database, a node and a relationship?
- **معنى السؤال:** تعريفات الـ graph.
- **الشرح:** البيانات بتتخزن كـ nodes (كيانات: Topic، Subject...) وبينهم relationships ليها نوع واتجاه (PREREQUISITE_OF). بتناسب أسئلة "إيه اللي لازم أتعلمه قبل X".
- **Model answer:** A graph database stores entities as nodes and connections as typed, directed relationships. It is ideal for questions that follow links, such as prerequisites.
- **Example in SPA:** `(Python Basics)-[:PREREQUISITE_OF]->(Control Flow)` means learn Basics before Control Flow.
- **Code:** `data/graph/sample_graph.cypher:10` (schema comment), `:158` `MERGE (a)-[:PREREQUISITE_OF]->(b)`.
- **Follow-up:** Could SQL do it? (Yes, with recursive joins - clumsier.)
- **Avoid:** Saying relationships have no direction.

### Q25. What is in our graph?
- **معنى السؤال:** إيه محتوى الـ graph؟
- **الشرح:** 5 أنواع nodes: Course, Subject, Topic, Skill, LearningResource. و6 أنواع relationships: HAS_SUBJECT, CONTAINS_TOPIC, PREREQUISITE_OF, RELATED_TO, TEACHES, RECOMMENDS. 120 node و247 relationship. المحتوى sample للعرض مش منهج رسمي.
- **Model answer:** Five node labels and six relationship types: 120 nodes and 247 relationships in total. It is sample demonstration content, not an official curriculum.
- **Example in SPA:** 51 topics, 67 PREREQUISITE_OF edges, 50 learning resources.
- **Code:** `sample_graph.cypher`; `graph_tool.py:433` `get_graph_schema`.
- **Follow-up:** Is it real curriculum data? (No - illustrative.)
- **Avoid:** Presenting the content as authoritative.

### Q26. Show or explain a Cypher query from the project.
- **معنى السؤال:** اشرح query فعلي.
- **الشرح:** `Q_PREREQUISITES`: بيدور على كل مسارات PREREQUISITE_OF لحد عمق معين بتوصل للموضوع، ياخد أقصر مسار لكل موضوع، ويرجّع الاسم والمسافة والمسار. الـ `$uid` و`$max_depth` parameters.
- **Model answer:** `Q_PREREQUISITES` matches variable-length `PREREQUISITE_OF` paths ending at the topic, keeps the shortest path per prerequisite, and returns its name, distance and path. Values are passed as parameters.
- **Example in SPA:** Prerequisites of "Machine Learning Concepts": Pandas DataFrames (distance 1), NumPy Arrays (2), ...
- **Code:** `graph_tool.py:262-272` (query), `:451` `_traverse`, `:466` `find_prerequisites`.
- **Follow-up:** Why parameters? (Safety and query-plan reuse; the model never writes Cypher.)
- **Avoid:** Building queries by string concatenation with user text.

### Q27. What are constraints and why MERGE?
- **معنى السؤال:** constraints وMERGE.
- **الشرح:** 5 uniqueness constraints على `uid` (واحد لكل نوع node). MERGE بينشئ لو مش موجود فقط، فالـ seed idempotent وماتتكررش nodes.
- **Model answer:** Each label has a uniqueness constraint on `uid`. `MERGE` creates a node or relationship only if it does not exist, so seeding can be repeated safely.
- **Example in SPA:** Running `scripts/seed_graph.py` twice creates 0 new nodes the second time.
- **Code:** `sample_graph.cypher:23-27`; `graph_tool.py:380` `initialize_graph` (one transaction, 414).
- **Follow-up:** How do tests avoid touching the real graph? (Throw-away namespaces `test_...`.)
- **Avoid:** Saying MERGE and CREATE are the same.

### Q28. Why did "Python programming" fail as a prerequisite query?
- **معنى السؤال:** مشكلة Python programming.
- **الشرح:** "Python Programming" هو Subject مش Topic. استعلام prerequisites شغال على Topics. دلوقتي الأداة بترجع `wrong_query_type` ونصيحة تستخدم `topics_covered`، وlist الـ topics بيرجع معاه العلاقات المباشرة بينهم.
- **Model answer:** "Python Programming" is a Subject, not a Topic, so a topic query finds nothing. The adapter now returns `wrong_query_type` pointing to `topics_covered`, which also returns the direct prerequisite edges among the subject's topics.
- **Example in SPA:** Control Flow requires Python Basics; Pandas DataFrames requires NumPy Arrays.
- **Code:** `tools.py:131-148` (`graph`), `:197` `with_prerequisite_edges`, `graph_tool.py:549-573` `find_direct_prerequisites`.
- **Follow-up:** Is the live behaviour verified? (Tested with scripted and real-Neo4j tests; a live re-run after the final change is not done.)
- **Avoid:** Saying the model "understood" the difference on its own.

---------------------------------------------------------------------------------------------------------------------
## Area 6 - LangGraph architecture

### Q29. What is LangGraph and what is a StateGraph?
- **معنى السؤال:** إيه LangGraph؟
- **الشرح:** مكتبة بتعرّف الـ workflow كـ graph: nodes (دوال بتاخد الـ state وبترجع تحديث)، edges (انتقالات)، conditional edges (القرار بدالة)، وبتعمل compile.
- **Model answer:** LangGraph lets you define a workflow as a graph of nodes over a shared state, with normal and conditional edges, then compile it into a runnable.
- **Example in SPA:** Four nodes: `decide`, `execute_tools`, `clarify`, `finalize`.
- **Code:** `graph.py:339-352`.
- **Follow-up:** Why not a plain while-loop? (State, routing and the limit are explicit, testable and drawable.)
- **Avoid:** Saying LangGraph is the LLM.

### Q30. What is in AgentState?
- **معنى السؤال:** محتوى الـ state.
- **الشرح:** `messages`, `iteration`, `max_iterations`, `selected_action`, `pending_tool_calls`, `tool_results`, `clarification`, `draft_answer`, `retry_count`, `final_response`, `status`, `execution_log`, `timings`, `errors`.
- **Model answer:** A typed dictionary holding the conversation, the decision counter, the chosen action, tool calls and results, clarification, retry count, the final answer, status, logs and timings.
- **Example in SPA:** After a prediction, `tool_results` has one record with `iteration=1`, the arguments and the full result envelope.
- **Code:** `state.py:34-51`, `initial_state` (54).
- **Follow-up:** What are reducers? (`Annotated[..., operator.add]` appends lists; `add_messages` merges messages.)
- **Avoid:** Forgetting that `iteration` counts decisions, not tool calls.

### Q31. What is the difference between a node and a tool?
- **معنى السؤال:** node ضد tool.
- **الشرح:** الـ node خطوة في الـ graph. الـ tool قدرة بيطلبها الموديل وبتتنفذ جوه node اسمه `execute_tools`.
- **Model answer:** A node is a step of the workflow; a tool is a capability the model may request. Tools run inside the `execute_tools` node.
- **Example in SPA:** The `decide` node asks the model; it may request `search_knowledge_base`; `execute_tools` runs it.
- **Code:** nodes `graph.py:340-343`; tools `tools.py:120` `build_tools`.
- **Follow-up:** Is `ask_user` a tool? (It is bound as a tool for the model but handled by the graph, not executed - `tools.py:28`, `graph.py:141`.)
- **Avoid:** Calling nodes "tools".

### Q32. Show me the conditional edges.
- **معنى السؤال:** الـ conditional edges.
- **الشرح:** بعد `decide`: `route_after_decide` بيختار execute_tools أو clarify أو finalize أو يرجع decide (retry). بعد `execute_tools`: `route_after_tools` بيختار decide أو clarify أو finalize لو الحد وصل.
- **Model answer:** After `decide`, `route_after_decide` returns the next node name; after `execute_tools`, `route_after_tools` either loops back to `decide`, asks the student, or finalises when the five-decision limit is reached.
- **Example in SPA:** Decision 5 selects a tool: it runs, then `route_after_tools` sends the run to `finalize`.
- **Code:** `graph.py:324-336`, registration `:345-349`.
- **Follow-up:** What does the dictionary argument do? (Maps the returned string to a node.)
- **Avoid:** Saying the LLM decides the edges. Our functions do, based on the action.

### Q33. Where is the graph compiled and invoked?
- **معنى السؤال:** الـ compile والتشغيل.
- **الشرح:** `g.compile()` في آخر `build()`. والتشغيل `self.graph.invoke(start, config={"recursion_limit": 60})` في `ask`.
- **Model answer:** `build()` ends with `g.compile()`; `AdvisorAgent.ask` calls `self.graph.invoke` with the initial state.
- **Example in SPA:** One call to `ask` runs all decisions and tools for a question.
- **Code:** `graph.py:352`, `:380-381`, `:419`.
- **Follow-up:** What is `recursion_limit`? (A LangGraph safety net on steps; our real limit is five decisions.)
- **Avoid:** Confusing it with the iteration limit.

### Q34. How does the iteration limit work?
- **معنى السؤال:** الحد الأقصى 5.
- **الشرح:** `iteration` بتزيد في كل قرار. حماية من 3 أماكن: `_decide` بيرفض لو `i >= max`، `route_after_tools` بيروّح finalize لو وصلنا 5، و`AdvisorAgent` بيرفض أي قيمة أكبر من 5.
- **Model answer:** `iteration` increases once per decision. `_decide` refuses to run past the limit, `route_after_tools` sends the run to `finalize` at five, and the constructor rejects values above five.
- **Example in SPA:** A test with an always-searching model shows exactly 5 decisions and one forced answer.
- **Code:** `graph.py:112`, `:332`, `:374-375`; `state.py:15`; `tests/test_agent.py::test_exactly_five_decisions_then_a_forced_grounded_answer`, `::test_sixth_decision_is_blocked_at_node_level`.
- **Follow-up:** Do tools chosen in decision 5 run? (Yes, then the forced answer is written.)
- **Avoid:** Saying five tool calls. It is five **decisions**.

---------------------------------------------------------------------------------------------------------------------
## Area 7 - Agent behaviour and tool selection

### Q35. How does the agent choose a tool?
- **معنى السؤال:** ازاي بيختار الأداة؟
- **الشرح:** الموديل بيقرأ السؤال + وصف الأدوات + نتائج سابقة ويرجّع tool call. مفيش كود ثابت بيحدد الأداة. الـ prompt بيشرح متى تستخدم كل أداة.
- **Model answer:** The model reads the question, the tool descriptions and earlier results and returns a tool call. No hard-coded rule picks the tool; the prompt only explains when each tool fits.
- **Example in SPA:** "What should I learn before Machine Learning Concepts?" -> graph tool; a greeting -> no tool.
- **Code:** `graph.py:121` (invoke), `:137-150`; `prompts.py:3` `DECISION_PROMPT`.
- **Follow-up:** Is it always right? (No: the 3B model can skip a needed tool; e.g. Graph+RAG once called only the graph.)
- **Avoid:** Saying selection is guaranteed.

### Q36. What happens when two tools are needed?
- **معنى السؤال:** لو محتاج أداتين؟
- **الشرح:** الموديل ممكن يطلب أكتر من أداة في نفس القرار (لحد 4)، وبتتنفذ بالتوازي في threads، والنتايج بترجع بنفس الترتيب.
- **Model answer:** The model can request several tools in one decision (up to four). They run in parallel threads and results come back in the same order.
- **Example in SPA:** ML + document search for "predict my performance and give me study tips" - one decision, two tools (observed live).
- **Code:** `graph.py:48` `MAX_CALLS_PER_DECISION`, `:228-241` `_run_calls`; test `test_two_tools_of_one_decision_run_in_parallel_...`.
- **Follow-up:** Is parallel execution verified live? (With scripted/fake tools and a real-tool integration test; not measured live.)
- **Avoid:** Saying tools always run in parallel (one call runs directly).

### Q37. How does the agent ask for missing information?
- **معنى السؤال:** الـ clarification.
- **الشرح:** الموديل بينادي `ask_user` بسؤال واحد، أو (لو رد بنص بدل الأداة وده طلب prediction من غير presentation) الكود بيعتبر النص سؤال. الـ graph بيروح لـ `clarify` وبيقف. رد الطالب بيكمّل نفس الـ run بنفس العداد.
- **Model answer:** The model calls `ask_user` with one question, or we accept a prose question for a prediction request. The graph goes to `clarify` and stops; the student's reply resumes the same run with the counter preserved.
- **Example in SPA:** "Can you predict my performance?" -> "Which module and presentation?" -> "BBB 2014J" -> prediction (iterations 1 -> 3).
- **Code:** `graph.py:147-150`, `:186-193`, `:272-280`, `:410-413`.
- **Follow-up:** Does the 3B model use `ask_user` natively? (Rarely; the prose fallback handled it in live runs.)
- **Avoid:** Saying clarification restarts the counter.

### Q38. How do retries work and do they count?
- **معنى السؤال:** الـ retries.
- **الشرح:** لو الموديل رد بنص بعد أداة فشلت بخطأ ممكن يتصلّح (arguments غلط)، بنضيف ملاحظة وبنرجع لـ `decide`. بحد أقصى مرتين، وكل محاولة بتتحسب قرار من الـ 5.
- **Model answer:** If the model answers in prose after a correctable tool failure, we add a short note and loop back to `decide`. At most two such retries, and each one uses one of the five decisions.
- **Example in SPA:** Invalid first call (missing `query_type`) -> structured error -> retry -> valid call: 4 decisions in total.
- **Code:** `graph.py:172-183` `_retry_note`, `:325-326`; `state.py:30-31`; `tools.py:278-292`.
- **Follow-up:** Which errors are retried? (`invalid_arguments`, `wrong_query_type`, ...; never database-down or "not found".)
- **Avoid:** Saying retries are free.

### Q39. What if the user's topic does not exist in the graph?
- **معنى السؤال:** موضوع مش موجود.
- **الشرح:** لو كل الأدوات في القرار فشلت بـ `topic_not_found` ومعاها أسماء مشابهة، الكود بيسأل الطالب بسؤال جاهز بدل ما نخمّن. الأسماء المقترحة "مشابهة" مش بالضرورة prerequisites.
- **Model answer:** When every call failed with "topic not found" but similar names exist, the code asks the student which topic they mean instead of guessing; the suggestions are only similar spellings.
- **Example in SPA:** "Mathematics" -> suggestions such as Matrices; the question says they may not be what you mean.
- **Code:** `graph.py:196-220` `_unknown_topic_question`, `:266-268`, `:334-335`.
- **Follow-up:** Verified live? (Only with scripted tools and one real-Neo4j test.)
- **Avoid:** Presenting suggested names as findings.

---------------------------------------------------------------------------------------------------------------------
## Area 8 - Backend and tool integration

### Q40. What is the tool result envelope and why use it?
- **معنى السؤال:** الـ structured result.
- **الشرح:** كل أداة بترجّع `{status, data, error}`. الخطأ كود ثابت (`missing_fields: ...`). ده بيخلي الـ agent يسجّل ويعرض ويقرر نفس الطريقة مع أي أداة.
- **Model answer:** Every tool returns `{status: "ok"|"error", data, error}` with an error text that starts with a stable code. That lets the agent validate, log and display all tools the same way.
- **Example in SPA:** `error: "invalid_values: gender='Q' not in ['F','M']"`.
- **Code:** `src/schemas.py`; `ok`/`error` helpers.
- **Follow-up:** Does a tool ever raise? (The adapters catch exceptions: `tool_exception` - `tools.py:310-311`.)
- **Avoid:** Saying errors are plain exceptions.

### Q41. How are tool arguments validated before execution?
- **معنى السؤال:** الـ validation.
- **الشرح:** pydantic models بـ `extra="forbid"`: حقل مجهول أو ناقص أو بقيمة غلط بيرجع `invalid_arguments` منظّم (missing/invalid/unknown + مثال صحيح)، والأداة ماتتنفذش. كمان بنمنع قيم ML مش موجودة في كلام الطالب (`ungrounded_arguments`).
- **Model answer:** Pydantic schemas reject missing, invalid or unknown fields with a structured `invalid_arguments` error and a valid example, before any tool runs. For the ML tool we also block values the student never wrote.
- **Example in SPA:** `query_type` missing -> hint "Did you mean query_type='prerequisites'?".
- **Code:** `tools.py:41-42`, `:239-275` `validation_error`, `:221` `ungrounded_ml_args`, `:300-307`.
- **Follow-up:** Why the grounding guard? (A small model may invent a module code.)
- **Avoid:** Saying validation is done by the tool itself only.

### Q42. How does the adapter layer connect the agent to the tools?
- **معنى السؤال:** طبقة الـ adapters.
- **الشرح:** `build_tools` بيرجّع dict اسم -> `ToolSpec` (اسم + وصف + schema + دالة). الدوال `ml`, `rag`, `graph` بتنادي الأدوات الأصلية من غير ما نعيد كتابتها.
- **Model answer:** `build_tools` returns a registry of `ToolSpec`s (name, description, schema, function). The functions call the independent tools unchanged.
- **Example in SPA:** `rag()` calls `rag_tool.search_knowledge_base(args["query"], top_k=..., ...)`.
- **Code:** `tools.py:108-150`, `:120`.
- **Follow-up:** Can the tools run without the agent? (Yes: no agent imports; scripts call them directly.)
- **Avoid:** Saying the tools depend on LangGraph.

---------------------------------------------------------------------------------------------------------------------
## Area 9 - Error handling and reliability

### Q43. What happens when a tool fails?
- **معنى السؤال:** لو أداة فشلت؟
- **الشرح:** النتيجة `status=error` بترجع للموديل كـ ToolMessage، وبتتسجل، وبتظهر في Notes كفشل. مش بتتحسب Evidence أبداً. لو ممكن تتصلح الموديل بيتحاول تاني.
- **Model answer:** The error result goes back to the model as a message, is logged, and is reported in the Notes. It is never used as evidence; if correctable, the model may retry.
- **Example in SPA:** Neo4j down -> "Knowledge-graph query failed (neo4j_unavailable...); no result from it was used."
- **Code:** `final.py:141-180` `note_lines`, `:37` `_ok`; `graph.py:243-258`.
- **Follow-up:** Does one failing tool stop the others? (No; tested.)
- **Avoid:** Saying the agent hides the failure.

### Q44. How do you make sure answers are grounded?
- **معنى السؤال:** الـ grounding.
- **الشرح:** قسم Evidence بيتبني بالكود من نتايج الأدوات الناجحة فقط (مصادر، علاقات، قيمة التنبؤ + inputs المستخدمة). وNotes بتقول إن باقي الكلام صياغة الموديل. وفيه فحص لأي "N out of 100" أو اسم مستند مش موجود في النتايج.
- **Model answer:** The Evidence section is built by code from successful tool results only; Notes label the rest as the model's wording; and we flag a score or document name in the wording that no tool returned.
- **Example in SPA:** A made-up "sleep_secrets.md" in the wording is flagged as a document no search returned.
- **Code:** `final.py:89` `evidence_lines`, `:118` `unsupported_claims`, `:182` `assemble_final`; `tests/test_grounding.py`.
- **Follow-up:** Can the model still say something unsupported? (Yes - the checks only cover scores and document names; other claims are not detected.)
- **Avoid:** Claiming zero hallucination.

### Q45. What if the language model itself is unavailable?
- **معنى السؤال:** لو الموديل واقع؟
- **الشرح:** `decide` بتمسك الاستثناء، بتسجّل الخطأ (من غير أي API key)، وبترجّع status=error ورسالة واضحة. الـ UI بيعرض hint مناسب.
- **Model answer:** `_decide` catches the exception, logs a redacted error, and returns an error status with a clear message; the UI shows a hint.
- **Example in SPA:** A 600-second timeout appears as "could not get a decision from the language model (ReadTimeout)".
- **Code:** `graph.py:123-130`, `llm.py:235` `redact_secrets`, `ui/logic.py:252` `llm_error_hint`.
- **Follow-up:** Can it hang forever? (No: `OLLAMA_TIMEOUT` bounds each request.)
- **Avoid:** Saying we fall back to another provider (we do not).

---------------------------------------------------------------------------------------------------------------------
## Area 10 - Testing and logging

### Q46. How do you test each tool independently?
- **معنى السؤال:** اختبار الأدوات لوحدها.
- **الشرح:** كل أداة ليها ملفات اختبار من غير agent: `test_oulad_*`, `test_shipped_models` (الموديلات الحقيقية), `test_rag_*` (embeddings حقيقية في ملف واحد), `test_graph_tool` (Neo4j حقيقي بـ namespace مؤقت).
- **Model answer:** Each tool has its own test files with no agent: ML (including the shipped models), RAG (fake embedder plus real-embedding tests) and Neo4j (real database in a throw-away namespace).
- **Example in SPA:** `tests/test_shipped_models.py` loads `models/oulad_early.joblib` and predicts.
- **Code:** `tests/test_oulad_ml_tool.py`, `test_shipped_models.py`, `test_rag_tool.py`, `test_chroma_rebuild.py`, `test_graph_tool.py`.
- **Follow-up:** Which tests are not live proof? (Scripted-LLM and fake-embedder tests - labelled simulated/mixed.)
- **Avoid:** Saying "all tests use real services".

### Q47. How do you test the agent without a real model?
- **معنى السؤال:** اختبار الـ agent.
- **الشرح:** `ScriptedLLM` موديل مزيف بيرد بقايمة جاهزة (tool calls أو نص). الـ graph والـ routing والحد 5 والـ validation كلهم حقيقيين. ده بيثبت المنطق، مش سلوك الموديل الحقيقي.
- **Model answer:** A scripted fake model returns prepared tool calls or text, while the graph, routing, limits and validation are real. This proves our logic, not the real model's behaviour.
- **Example in SPA:** A script of five tool calls proves exactly five decisions and a forced answer.
- **Code:** `tests/agent_helpers.py` `ScriptedLLM`, `FakeTools`; `tests/test_agent.py`.
- **Follow-up:** What proves live behaviour? (Hand runs with Ollama - documented in `docs/final_audit.md` and `logs/samples/`.)
- **Avoid:** Presenting scripted tests as live evidence.

### Q48. What do the logs contain?
- **معنى السؤال:** محتوى الـ logs.
- **الشرح:** سطر JSON لكل قرار/أداة: timestamp, run_id, iteration, action, tool, tool_input (الحقول الديموغرافية بتتحجب), tool_output (ملخص), status, error, summary. في `logs/agent_runs.jsonl`. والتوقيتات في `logs/agent_timings.jsonl`.
- **Model answer:** One JSON line per decision or tool call with timestamp, run id, iteration, action, tool, sanitised input, summarised output, status and error; timings go to a separate file.
- **Example in SPA:** `logs/samples/live_qwen2.5-3b_agent_runs.jsonl` (real runs).
- **Code:** `graph.py:79-87` `_log`, `logging_utils.py:23-54`, `tools.py:340` `redact_input`.
- **Follow-up:** Where are secrets handled? (Never logged; errors are redacted - `llm.py:235`.)
- **Avoid:** Saying the logs contain the model's reasoning. They do not.

### Q49. What does the test report categorise?
- **معنى السؤال:** تصنيف الاختبارات.
- **الشرح:** في آخر كل run: real / simulated / mixed / offline / other. ده علشان ما نخلطش بين اختبار حقيقي ومزيف.
- **Model answer:** At the end of every run, tests are counted as real, simulated, mixed or offline so mocked tests are never presented as live proof.
- **Example in SPA:** Last full run: 71 real, 258 simulated, 97 mixed, 91 offline, 165 other (682 passed).
- **Code:** `tests/conftest.py` (`pytest_collection_modifyitems`, `pytest_terminal_summary`).
- **Follow-up:** Was the suite re-run after the latest changes? (Not completely - say so honestly.)
- **Avoid:** Quoting 682 as the result of the current code.

---------------------------------------------------------------------------------------------------------------------
## Area 11 - Streamlit and application integration

### Q50. How does the UI call the agent?
- **معنى السؤال:** الـ UI بينادي الـ agent ازاي؟
- **الشرح:** `app.py` بيعمل chat. أول rerun: `queue_user_message` بيحط النص في `pending_input` ويعطّل الإدخال. تاني rerun: `process_pending` بينادي `agent.ask(text)` مرة واحدة ويحفظ الرد في `session_state`.
- **Model answer:** The first rerun queues the message and disables input; the second calls `agent.ask(text)` exactly once and stores the reply in session state.
- **Example in SPA:** A double click on send cannot send the request twice.
- **Code:** `app.py:127-135`, `ui/logic.py:161-197` (call at 187).
- **Follow-up:** How is a clarification answered? (Same `ask`; it detects a pending clarification itself.)
- **Avoid:** Putting agent logic in the UI file.

### Q51. How do you keep users separate in Streamlit?
- **معنى السؤال:** عزل الجلسات.
- **الشرح:** كل جلسة browser ليها `AdvisorAgent` خاص في `st.session_state`. اللي بيتشارك بين الجلسات هو بس موارد القراءة (موديلات ML، driver الـ Neo4j، موديل الـ embeddings) وبتتحمل مرة واحدة (prewarm).
- **Model answer:** Each browser session has its own agent in `st.session_state`. Only read-only resources, such as the ML models, the Neo4j driver and the embedding model, are shared and loaded once.
- **Example in SPA:** Two tabs have separate conversations.
- **Code:** `ui/logic.py:71` `init_state`, `:141` `ensure_agent`, `:95` `prewarm_resources`; `tests/test_timing_and_performance.py` (session tests).
- **Follow-up:** Tested in a real browser? (Logic-level tests only; a real two-tab test is a planned task.)
- **Avoid:** Saying conversations are saved to a database. They are in memory only.

### Q52. What does the "Execution details" panel show?
- **معنى السؤال:** تفاصيل التنفيذ.
- **الشرح:** بيعرض لكل قرار الأداة والـ input والـ output والحالة، من نفس الـ log الحقيقي.
- **Model answer:** For each decision it shows the tool, input, output and status, taken from the same execution log.
- **Example in SPA:** A test checks that the UI details equal the agent log.
- **Code:** `ui/logic.py:310` `build_trace`, `:341` `message_from_result`; `tests/test_ui_app.py`.
- **Follow-up:** Are demographics shown? (Masked as `<redacted>` in logs.)
- **Avoid:** Saying it shows the model's private reasoning.

---------------------------------------------------------------------------------------------------------------------
## Area 12 - Architecture and design decisions

### Q53. Why use ML, RAG and a graph together?
- **معنى السؤال:** ليه التلات أدوات؟
- **الشرح:** كل واحدة بتجاوب نوع سؤال مختلف: ML = تقدير رقمي، RAG = نصايح من مستندات، Graph = علاقات ومتطلبات سابقة. الـ agent بيختار اللي يناسب.
- **Model answer:** Each answers a different kind of question: ML gives a numeric estimate, RAG finds study advice in documents, and the graph follows prerequisite relationships.
- **Example in SPA:** "Predict my performance and give me study tips" needs ML + RAG.
- **Code:** `tools.py:25-28`, `prompts.py:3-22`.
- **Follow-up:** Why not only an LLM? (It would invent predictions and sources.)
- **Avoid:** Saying they overlap.

### Q54. Why do we need both an LLM and LangGraph?
- **معنى السؤال:** ليه الاتنين؟
- **الشرح:** الـ LLM بيقرر "إيه الخطوة"، لكن LangGraph بيضمن الـ state والـ routing والحد الأقصى والـ clarification. من غيره الحلقة كلها كانت هتبقى في prompt بس.
- **Model answer:** The LLM decides what to do next; LangGraph guarantees the structure: shared state, routing, the five-decision limit and clarification.
- **Example in SPA:** Even if the model keeps asking for tools, the router stops at five decisions.
- **Code:** `graph.py:324-352`.
- **Follow-up:** What do we trust the model for? (Tool choice and wording, not for limits or evidence.)
- **Avoid:** Saying the graph "thinks".

### Q55. Why is evidence built by code and not by the model?
- **معنى السؤال:** ليه Evidence بالكود؟
- **الشرح:** عشان الموديل الصغير ممكن يغلط أو يختلق. الكود بيطبع بس اللي رجع فعلاً من الأدوات.
- **Model answer:** A small model can misquote or invent, so code prints only what the tools actually returned.
- **Example in SPA:** The prediction value and the document names always come from `tool_results`.
- **Code:** `final.py:89-116`.
- **Follow-up:** What is the trade-off? (The wording may still add unsupported details; we label it.)
- **Avoid:** Saying the Evidence section is written by the LLM.

---------------------------------------------------------------------------------------------------------------------
## Area 13 - Docker, configuration and deployment

### Q56. What does Docker Compose do in this project?
- **معنى السؤال:** الـ docker compose.
- **الشرح:** بيشغّل Neo4j (دايماً) وOllama (اختياري بـ profile). بيانات Neo4j في volume `neo4j_data`، وموديلات Ollama في `ollama_data`.
- **Model answer:** It starts Neo4j and, optionally under a profile, Ollama. Their data live in named volumes, so they survive container restarts.
- **Example in SPA:** `docker compose up -d` (Neo4j); `docker compose up -d ollama` (the model server).
- **Code:** `docker-compose.yml` (services `neo4j`, `ollama`, volumes).
- **Follow-up:** Which command would destroy data? (`docker compose down -v` - we never run it.)
- **Avoid:** Saying the Python app runs in Docker; it runs locally.

### Q57. How are secrets and settings handled?
- **معنى السؤال:** الأسرار والإعدادات.
- **الشرح:** كل الإعدادات من متغيرات البيئة عبر `.env` (مش في git). `.env.example` فيه الأسماء بقيم فاضية. مفيش password في الكود.
- **Model answer:** Settings come from environment variables loaded from `.env`, which is git-ignored; `.env.example` lists names without secrets.
- **Example in SPA:** `NEO4J_PASSWORD` is required by Compose (`${NEO4J_PASSWORD:?...}`).
- **Code:** `src/config.py`, `.gitignore:1`, `docker-compose.yml:9`.
- **Follow-up:** How do tests avoid your `.env`? (`tests/conftest.py` pins settings and blocks the network.)
- **Avoid:** Pasting `.env` content anywhere.

### Q58. How does someone run the project from scratch?
- **معنى السؤال:** خطوات التشغيل.
- **الشرح:** venv، `pip install -r requirements.txt`، نسخ `.env.example`، `docker compose up -d`، `seed_graph.py`، `ingest_docs.py`، (اختياري Ollama + pull)، ثم streamlit. الموديلات المدرّبة موجودة في الريبو.
- **Model answer:** Create a virtual environment, install requirements, copy `.env.example` to `.env`, start Neo4j, seed the graph, ingest the documents, start Ollama and pull the model, then run Streamlit.
- **Example in SPA:** README "Setup from a clean checkout".
- **Code:** `README.md`, `scripts/*.py`.
- **Follow-up:** Was a clean-machine install tested? (No - not done on a second machine.)
- **Avoid:** Claiming it was tested on a fresh PC.

---------------------------------------------------------------------------------------------------------------------
## Area 14 - Individual contribution and teamwork

### Q59. What was your contribution and how did you test it?
- **معنى السؤال:** مساهمتك.
- **الشرح:** اتكلم عن ملفاتك بالظبط (من `TEAM_FILE_OWNERSHIP.md`)، إيه اللي عملته، وإيه الاختبارات بتاعتك، وإيه اللي مش متأكد منه.
- **Model answer:** I owned these files (name them), implemented these features, and tested them with these test files; these parts are still unverified live.
- **Example in SPA:** e.g. Member 3: `graph_tool.py`, `sample_graph.cypher`, `tests/test_graph_tool.py`.
- **Code:** see `TEAM_FILE_OWNERSHIP.md` section 2.
- **Follow-up:** Explain a part you did not write. (Everyone must be able to describe the whole flow.)
- **Avoid:** Describing only your component.

### Q60. What does not work or is unverified in your project?
- **معنى السؤال:** إيه حدود المشروع؟
- **الشرح:** الصراحة بتكسب. الموديل الصغير بطيء ومش دايماً بيختار الأدوات صح، Graph+RAG اتجرّب مرة واحدة live، الـ ask_user نادراً بيتستخدم، الـ providers السحابية متجربتش live، مفيش clean install، والـ full test suite ما اتعادش بعد آخر تعديلات.
- **Model answer:** The local 3B model is slow and sometimes picks tools poorly; Graph+RAG was verified live only once; cloud providers were tested only with mocks; no clean-machine install was done; and the whole test suite was not re-run after the last changes.
- **Example in SPA:** `docs/final_audit.md`, `AUDIT_PROGRESS_RECOVERY.md`.
- **Code:** n/a.
- **Follow-up:** What would you do with more time? (Live battery, second-machine install, larger calibration set.)
- **Avoid:** Overclaiming.

---------------------------------------------------------------------------------------------------------------------
## The 50 most likely questions (ranked index into this bank)
1. Q6 agent - 2. Q7 LLM executes? - 3. Q8 bind_tools - 4. Q54 LLM + LangGraph - 5. Q31 node vs tool - 6. Q30 state - 7. Q32 conditional edges -
8. Q34 iteration limit - 9. Q43 tool fails - 10. Q40 envelope - 11. Q17 RAG - 12. Q18 embeddings - 13. Q19 vector DB - 14. Q21 cosine -
15. Q22 relevance - 16. Q24 graph DB - 17. Q26 Cypher query - 18. Q53 ML+RAG+Graph - 19. Q12 target - 20. Q13 leakage -
21. Q14 scenarios/required - 22. Q15 optional fields - 23. Q44 grounded - 24. Q35 tool choice - 25. Q36 two tools - 26. Q37 clarification -
27. Q38 retries - 28. Q41 validation - 29. Q46 test tools - 30. Q47 test agent - 31. Q48 logs - 32. Q50 UI calls agent -
33. Q51 sessions - 34. Q56 Docker - 35. Q57 secrets - 36. Q9 local model - 37. Q2 train/test - 38. Q3 metrics - 39. Q4 baseline -
40. Q20 chunking - 41. Q23 idempotent ingest - 42. Q27 constraints/MERGE - 43. Q28 subject vs topic - 44. Q29 LangGraph - 45. Q33 compile -
46. Q42 adapters - 47. Q55 evidence by code - 48. Q45 LLM down - 49. Q49 test categories - 50. Q60 limitations.
Also review Q1, Q5, Q10, Q11, Q16, Q25, Q39, Q52, Q58, Q59 (they complete the 14 areas).
