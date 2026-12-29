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
| [HybridRAG](https://github.com/nithya-prakash/HybridRAG) · [try it](https://nithya-prakash.github.io/HybridRAG/) | Answers staff questions from company documents with sources, declines what the documents don't cover, and keeps each department's files apart: hybrid search with reranking, prompt-injection guardrails, Postgres row-level security | Recall@1 0.817 on 30 hard questions (dense alone: 0.483) · injected attacks succeeded in 4 of 24 runs with the guardrails, 17 of 24 without · 0 chunks leaked between departments |
| [IndustrialAICopilot](https://github.com/nithya-prakash/IndustrialAICopilot) | Helps maintenance technicians find out why a machine fails: LangGraph agents cite every cause to a retrieved passage, a second person approves uncertain or unsafe answers, and n8n turns tickets into work orders | Retrieval MRR 0.959 on 53 questions, 0.730 on 50 paraphrased ones |
| [InvoiceMatch](https://github.com/nithya-prakash/InvoiceMatch) · [try it](https://nithya-prakash.github.io/InvoiceMatch/) | Checks German supplier invoices against purchase orders and deliveries: ZUGFeRD/XRechnung e-invoices, Azure Document Intelligence for PDFs, an SAP sandbox client, DATEV export | 0 of 80 faulty invoices approved among 200, and 0 of 4,000 among 10,000 at 508 decisions per second (synthetic invoices) |
| [DefectVisionAI](https://github.com/nithya-prakash/DefectVisionAI) · [try it](https://nithya-prakash.github.io/DefectVisionAI/) | Checks parts for surface defects and decides alone only when it is confident; uncertain parts go to a person | Image AUROC 0.944 on 115 MVTec AD test images · 15 of 35 held-out parts decided automatically, all correctly; the other 20 sent for review |
| [GridCast](https://github.com/nithya-prakash/GridCast_ElectricityForecasting) | Forecasts Germany's next-day electricity prices on a tested Delta lakehouse on Databricks, with data-quality gates, MLflow tracking and a model registry | 12.88% lower error (MAE) than "same hour yesterday" on a year the model had never seen · 76 tests |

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

- **LLM systems:** [ClauseGuard](https://github.com/nithya-prakash/ClauseGuard) (first-pass risk screening of German contracts against BGB and DSGVO: an evidence gate decides when the LLM may assess a clause, and every citation it makes is checked; 8 of 10 LLM citations verified, and its LoRA classifier lost to TF-IDF, which the README says), [DeutschAI](https://github.com/nithya-prakash/DeutschAI) (voice German tutor, LangGraph)
- **MLOps & platforms:** [FleetOps](https://github.com/nithya-prakash/FleetOps) (quality-gated canary rollout to edge devices with automatic rollback, drift alerts and a Go CLI: F1 0.85 on 662 held-out real rig cycles, a faulty canary rolled back in about 1 s), [InduSense](https://github.com/nithya-prakash/InduSense) (MQTT + Kafka telemetry, anomaly detection, Grafana, Kubernetes + Helm deployed with Argo CD, a C#/.NET MQTT monitor), [InferenceStack](https://github.com/nithya-prakash/InferenceStack) (C++17 ONNX Runtime engine, Java 21 + Kotlin Spring Boot gateway, a locust load test, CodeQL and Trivy scans in CI), [FinSight](https://github.com/nithya-prakash/FinSight) (fraud analytics on synthetic data: streaming scoring, dbt + Dagster, a PySpark + Delta job on Databricks that matches dbt exactly, guarded Text-to-SQL)
- **Forecasting & ML:** [GreenGridOptimizer](https://github.com/nithya-prakash/GreenGridOptimizer) (wind and solar forecasts 1 to 72 h ahead, XGBoost vs zero-shot Chronos-2 and Holt-Winters, a [forecast page rebuilt every morning](https://nithya-prakash.github.io/GreenGridOptimizer/)), [PredictiveMaintenanceAI](https://github.com/nithya-prakash/PredictiveMaintenanceAI) (NASA C-MAPSS remaining useful life, deep-learning benchmark in PyTorch and Keras/TensorFlow, [project page](https://nithya-prakash.github.io/PredictiveMaintenanceAI/)), [AirQualityCascade](https://github.com/nithya-prakash/AirQualityCascade) (PM2.5/NO2 for 315 German stations, plus an Airflow DAG with a data-quality gate)
- **LLM fine-tuning:** [LegalLoRA](https://github.com/nithya-prakash/LegalLoRA) (LoRA on a 3B model with MLX, German legal entity extraction: F1 0.72 vs. 0.37 for a 5-shot prompt; then DPO with TRL logged to W&B, and a 4-bit GGUF in llama.cpp at F1 0.725)
- **Data & NLP:** [JobIntelGermany](https://github.com/nithya-prakash/JobIntelGermany) (342,058 German job ads: bilingual skill extraction, precision 0.949 and recall 0.640 on 106 ads, CV-to-job matching, a [Power BI report](https://github.com/nithya-prakash/JobIntelGermany/blob/main/docs/powerbi.md))
- **Reinforcement learning:** [ForgeRL](https://github.com/nithya-prakash/ForgeRL) (PPO vs. OR-Tools on job-shop scheduling)

## Skills

- **Core:** Python, SQL, Docker, Git, GitHub Actions
- **GenAI:** RAG, LangGraph, LangChain, Qdrant, FAISS, Chroma, Pinecone, Elasticsearch, Ollama, MCP, LoRA fine-tuning, DPO with TRL, llama.cpp (GGUF), RAGAS, Langfuse, Arize Phoenix, Azure AI Document Intelligence, EU AI Act checklists
- **ML:** PyTorch, TensorFlow/Keras, MLX, scikit-learn, XGBoost, Chronos-2, statsmodels, MLflow, Weights & Biases, SHAP, spaCy, NLTK, time series, computer vision
- **Data:** PostgreSQL (row-level security), Supabase (Edge Functions), DuckDB, dbt, Dagster, Prefect, Airflow, PySpark, Delta Lake, Databricks, Excel, Power BI
- **Engineering:** FastAPI, Gradio, Next.js, TypeScript (Node.js), Java (Spring Boot), Kotlin, Go, C# (.NET), C++, Kubernetes, Helm, Argo CD, Kafka, MQTT, ROS 2, n8n, Prometheus, Grafana, locust, CodeQL, Trivy
- **Business systems:** SAP S/4HANA OData (sandbox), DATEV export, ZUGFeRD/XRechnung e-invoices

## Background

- 🎓 M.Sc. Artificial Intelligence, BTU Cottbus-Senftenberg · B.Tech Computer Science, Presidency University, Bengaluru (2020–2024)
- 💼 AI Intern, LaunchED Global (2025) · Java Full Stack Developer Trainee, Palle Technologies (2024–2025)
