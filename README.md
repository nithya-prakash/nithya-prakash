# Hi, I'm Nithya 👋

M.Sc. Artificial Intelligence student at BTU Cottbus-Senftenberg. I build RAG, LLM-agent and MLOps systems, and I care about honest evaluation: every project reports measured results, including the negative ones.

- 🎯 **Looking for:** Werkstudent and internship roles in AI, ML, data and software engineering
- 📍 **Location:** Germany · open to relocate
- 🗣️ **Languages:** English C1 · German A1–A2 (learning)
- 🔗 [Portfolio](https://nithya-portfolio-silk.vercel.app) · [LinkedIn](https://www.linkedin.com/in/nithya-prakash1209/) · [Resume](https://nithya-portfolio-silk.vercel.app/resume.pdf) · [Email](mailto:nithyamadalakoteprakash12@gmail.com)
- ▶️ **Try it:** [Ask my portfolio](https://nithya-portfolio-silk.vercel.app/#ask), a tiny retrieval system (BM25 + evidence gate) that runs in your browser

## Start here

| Project | What it does | Measured result |
|---|---|---|
| [IndustrialAICopilot](https://github.com/nithya-prakash/IndustrialAICopilot) | Maintenance copilot: LangGraph multi-agent supervisor with human approval, hybrid search over equipment manuals, MCP server | Retrieval MRR 0.959 on 53 questions, 0.730 on 50 paraphrased ones |
| [HybridRAG](https://github.com/nithya-prakash/HybridRAG) | RAG over your own documents: hybrid search (vectors + Postgres full-text or Elasticsearch, RRF fusion), cross-encoder reranking, a guard that declines questions it can't back up, and departments enforced by Postgres row-level security | Recall@1 0.817 on 30 hard questions (dense alone: 0.483) · declined 13 of 17 unanswerable questions · 0 chunks leaked between departments |
| [ClauseGuard](https://github.com/nithya-prakash/ClauseGuard) | First-pass risk screening of German contracts against BGB and DSGVO: an evidence gate decides when the LLM may assess a clause, and every citation it makes is checked against the statute | Evidence gate 0.79 on 63 labeled clauses · 8 of 10 LLM citations verified · its LoRA classifier lost to TF-IDF, and the README says so |
| [FleetOps](https://github.com/nithya-prakash/FleetOps) | MLOps for edge AI: quality-gated canary rollout with automatic rollback, drift detection, inference over MQTT | F1 0.85 on 662 held-out real rig cycles · a faulty canary rolled back in about 1 s |

### See them run

Real-time recordings of the current versions, no cuts. Click one for the full-size GIF in its repo.

<table>
  <tr>
    <td><a href="https://github.com/nithya-prakash/IndustrialAICopilot"><img src="https://raw.githubusercontent.com/nithya-prakash/IndustrialAICopilot/main/docs/images/demo.gif" width="100%" alt="IndustrialAICopilot in the browser: a diagnosis with every cause cited to the manual waits for a second person's approval"></a><br><sub><b>IndustrialAICopilot</b>: cited diagnosis, then a second person approves</sub></td>
    <td><a href="https://github.com/nithya-prakash/HybridRAG"><img src="https://raw.githubusercontent.com/nithya-prakash/HybridRAG/main/docs/demo.gif" width="100%" alt="HybridRAG in the browser: upload documents, answers stream in with their sources, a question the documents don't cover is declined"></a><br><sub><b>HybridRAG</b>: streamed answers with sources, and an honest decline</sub></td>
    <td><a href="https://github.com/nithya-prakash/FleetOps"><img src="https://raw.githubusercontent.com/nithya-prakash/FleetOps/main/docs/demo.gif" width="100%" alt="FleetOps in Prometheus while the demo runs: canary rollback, an edge device's offline buffer, drift and alerts firing"></a><br><sub><b>FleetOps</b>: canary rollback, offline buffer and drift alerts in Prometheus</sub></td>
  </tr>
</table>

## More work

- **Data platforms & IoT:** [InduSense](https://github.com/nithya-prakash/InduSense) (MQTT + Kafka telemetry, anomaly detection, Grafana, Kubernetes + Helm), [FinSight](https://github.com/nithya-prakash/FinSight) (fraud analytics on synthetic data: streaming scoring, dbt + Dagster, guarded Text-to-SQL), [InferenceStack](https://github.com/nithya-prakash/InferenceStack) (C++17 ONNX Runtime engine, Java 21 Spring Boot gateway)
- **Forecasting & ML:** [GreenGridOptimizer](https://github.com/nithya-prakash/GreenGridOptimizer) (wind/solar forecasting), [PredictiveMaintenanceAI](https://github.com/nithya-prakash/PredictiveMaintenanceAI) (NASA C-MAPSS remaining useful life, [project page](https://nithya-prakash.github.io/PredictiveMaintenanceAI/)), [AirQualityCascade](https://github.com/nithya-prakash/AirQualityCascade) (PM2.5/NO2 for 315 German stations, plus an Airflow DAG with a data-quality gate)
- **Vision & RL:** [DefectVisionAI](https://github.com/nithya-prakash/DefectVisionAI) (MVTec AD anomaly detection, plus a YOLOv8 weld-defect detector: mAP50 0.59), [ForgeRL](https://github.com/nithya-prakash/ForgeRL) (PPO vs. OR-Tools on job-shop scheduling)
- **LLM fine-tuning:** [LegalLoRA](https://github.com/nithya-prakash/LegalLoRA) (LoRA on a 3B model with MLX, German legal entity extraction: F1 0.72 vs. 0.37 for a 5-shot prompt)
- **Data & NLP:** [JobIntelGermany](https://github.com/nithya-prakash/JobIntelGermany) (342,058 German job ads: bilingual skill extraction, precision 0.949 and recall 0.640 on 106 ads, CV-to-job matching, Power BI star schema)
- **Voice & agents:** [DeutschAI](https://github.com/nithya-prakash/DeutschAI) (voice German tutor, LangGraph)

## Skills

- **Core:** Python, SQL, Docker, Git, GitHub Actions
- **GenAI:** RAG, LangGraph, Qdrant, FAISS, Chroma, Pinecone, Elasticsearch, Ollama, MCP, LoRA fine-tuning, DPO with TRL, RAGAS, Langfuse, EU AI Act checklists
- **ML:** PyTorch, TensorFlow/Keras, MLX, scikit-learn, XGBoost, MLflow, SHAP, spaCy, NLTK, time series, computer vision
- **Data:** PostgreSQL (row-level security), Supabase, DuckDB, dbt, Dagster, Prefect, Airflow, Excel and Power BI-ready exports
- **Engineering:** FastAPI, Gradio, Next.js, TypeScript, Java (Spring Boot), C++, Kubernetes, Helm, Kafka, MQTT, Prometheus, Grafana

## Background

- 🎓 M.Sc. Artificial Intelligence, BTU Cottbus-Senftenberg · B.Tech Computer Science, Presidency University, Bengaluru (2020–2024)
- 💼 AI Intern, LaunchED Global (2025) · Java Full Stack Developer Trainee, Palle Technologies (2024–2025)
