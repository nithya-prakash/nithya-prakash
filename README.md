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
| [IndustrialAICopilot](https://github.com/nithya-prakash/IndustrialAICopilot) | Maintenance copilot: LangGraph multi-agent supervisor with human approval, hybrid search over equipment manuals, MCP server | Retrieval MRR 0.959 on 53 questions · citation precision 0.91 |
| [HybridRAG](https://github.com/nithya-prakash/HybridRAG) | Multi-user RAG assistant: dense + BM25 retrieval with RRF fusion, cross-encoder reranking, and a guard that declines questions it can't back up | Recall@1 0.817 on 30 hard questions (dense alone: 0.483) · 284 tests |
| [ClauseGuard](https://github.com/nithya-prakash/ClauseGuard) | First-pass compliance screening of German contracts against BGB and DSGVO, every finding tied to a verified citation | Recall@5 1.00 on 15 queries · 135 tests · its LoRA classifier lost to TF-IDF, and the README says so |
| [FleetOps](https://github.com/nithya-prakash/FleetOps) | MLOps for edge AI: quality-gated canary rollout with automatic rollback, drift detection, inference over MQTT | F1 0.85 on 662 held-out real rig cycles · 367 tests |

## More work

- **Data platforms & IoT:** [InduSense](https://github.com/nithya-prakash/InduSense) (MQTT + Kafka telemetry, anomaly detection, Grafana, Kubernetes + Helm), [FinSight](https://github.com/nithya-prakash/FinSight) (fraud analytics on synthetic data: streaming scoring, dbt + Dagster, guarded Text-to-SQL), [InferenceStack](https://github.com/nithya-prakash/InferenceStack) (C++17 ONNX Runtime engine, Java 21 Spring Boot gateway)
- **Forecasting & ML:** [GreenGridOptimizer](https://github.com/nithya-prakash/GreenGridOptimizer) (wind/solar forecasting), [PredictiveMaintenanceAI](https://github.com/nithya-prakash/PredictiveMaintenanceAI) (NASA C-MAPSS remaining useful life, [project page](https://nithya-prakash.github.io/PredictiveMaintenanceAI/)), [AirQualityCascade](https://github.com/nithya-prakash/AirQualityCascade) (PM2.5/NO2 for 315 German stations, plus an Airflow DAG with a data-quality gate)
- **Vision & RL:** [DefectVisionAI](https://github.com/nithya-prakash/DefectVisionAI) (MVTec AD anomaly detection, plus a YOLOv8 weld-defect detector: mAP50 0.59), [ForgeRL](https://github.com/nithya-prakash/ForgeRL) (PPO vs. OR-Tools on job-shop scheduling)
- **LLM fine-tuning:** [LegalLoRA](https://github.com/nithya-prakash/LegalLoRA) (LoRA on a 3B model with MLX, German legal entity extraction: F1 0.72 vs. 0.37 for a 5-shot prompt)
- **Data & NLP:** [JobIntelGermany](https://github.com/nithya-prakash/JobIntelGermany) (German job-market analysis: skill-extraction precision 0.949 on 106 ads, Power BI-ready output)
- **Voice & agents:** [DeutschAI](https://github.com/nithya-prakash/DeutschAI) (voice German tutor, LangGraph)

## Skills

- **Core:** Python, SQL, Docker, Git, GitHub Actions
- **GenAI:** RAG, LangGraph, Qdrant, Ollama, MCP, Langfuse, LoRA fine-tuning
- **ML:** PyTorch, MLX, scikit-learn, XGBoost, MLflow, SHAP, time series, computer vision
- **Data:** PostgreSQL, DuckDB, dbt, Dagster, Prefect, Airflow, Power BI-ready exports
- **Engineering:** FastAPI, Next.js, TypeScript, Java (Spring Boot), C++, Kubernetes, Helm, Kafka, MQTT, Prometheus, Grafana

## Background

- 🎓 M.Sc. Artificial Intelligence, BTU Cottbus-Senftenberg · B.Tech Computer Science, Presidency University, Bengaluru (2020–2024)
- 💼 AI Intern, LaunchED Global (2025) · Java Full Stack Developer Trainee, Palle Technologies (2024–2025)
