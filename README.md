# Hi there, I'm Sujat 👋

### **Data Scientist | MLOps Engineer | Data Engineer | AI/ML Practitioner**
*Building robust, end-to-end data & machine learning pipelines, scalable lakehouse architectures, production MLOps systems, and applied Generative AI solutions.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/sujatkhan)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sujatkhan24@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sujat-khan)

---

## 🚀 About Me

I am a Data Science and MLOps professional with over 5 years of experience turning raw, complex enterprise data into production-ready predictive systems and actionable business intelligence. Based in **Gurugram, India**, I specialize in closing the gap between machine learning experimentation and reliable software engineering in production.

My focus spans four interconnected pillars:
1. **Data Engineering & Lakehouse Architecture:** Building metadata-driven medallion pipelines on Databricks, Delta Lake, and Unity Catalog with incremental ingestion, orchestration, and run-level auditability.
2. **Production MLOps & Engineering:** Designing reproducible training pipelines, tracking experiments, containerizing inference services, and automating CI/CD workflows.
3. **Applied AI & LLM Systems:** Developing Agentic workflows, Hybrid RAG pipelines, and fine-tuning domain-specific models.
4. **Core Data Science & Analytics:** Feature engineering, predictive modeling, statistical analysis, and interactive executive reporting.

---

## ⚡ What I'm Building & Focusing On

### 1. Production MLOps & Model Deployment
- **Pipeline Orchestration & Versioning:** Building reproducible data & ML pipelines using **DVC** and scheduling automated retraining DAGs with **Apache Airflow** (CeleryExecutor, Redis, PostgreSQL).
- **Experiment Tracking & Governance:** Logging metrics, parameters, and versioning models with **MLflow** and **DagsHub Model Registry** across staging/production lifecycles.
- **Serving & Containerization:** Building high-throughput REST APIs with **FastAPI** and packaging services into lightweight **Docker** containers.
- **CI/CD Automation:** Implementing automated testing (`pytest`) and continuous Docker deployment pipelines using **GitHub Actions**.

### 2. Generative AI & Agentic Systems
- **Advanced RAG Architectures:** Implementing Hybrid Search, Vector-less Graph RAG (using `networkx`), and Self-Reflective retrieval pipelines.
- **Agentic Workflows:** Constructing autonomous ReAct agents and multi-step tool-calling systems with **LangGraph** and **LlamaIndex**.
- **Local LLMs & Fine-Tuning:** Running efficient local inference via **Ollama** (`llama3.2`, `qwen2.5`) and fine-tuning task-specific adapters using **LoRA / PEFT**.
- **RAG Evaluation:** Benchmarking retrieval fidelity and hallucination rates with **RAGAS**.

### 3. Data Engineering & Lakehouse Pipelines
- **Medallion Lakehouse Architecture:** Designing end-to-end **Bronze → Silver → Gold** Delta Lake pipelines on **Databricks** governed by **Unity Catalog** (catalogs, schemas, and landing volumes).
- **Metadata-Driven ETL / ELT:** Building config-driven ingestion frameworks backed by control tables (table registry, load parameters, watermarks, and run audits) so onboarding new tables requires metadata inserts instead of code changes.
- **Batch & Streaming Ingestion:** Combining watermark-based incremental/full **JDBC** loads from **SQL Server** with **Auto Loader** (`cloudFiles`) streaming CSV ingestion (`trigger(availableNow=True)`, schema & checkpoint management) from **Azure Blob Storage**.
- **Transformations & Modeling:** Writing **PySpark** and **Spark SQL** pipelines supporting `MERGE` (upsert), `APPEND`, and `FULL` load patterns alongside business-ready Gold models (Customer 360, branch performance, channel metrics, KPIs, and risk summaries).
- **Orchestration, Observability & Serving:** Chaining **Lakeflow Jobs** with parallel For-Each tasks and shared `run_id` audit tracking, automating HTML run-status email alerts, and serving insights via **Databricks AI/BI (Lakeview) Dashboards**.

---

## 🛠️ Technical Toolkit

| Domain | Technologies & Frameworks |
| :--- | :--- |
| **MLOps & DevOps** | ![DVC](https://img.shields.io/badge/DVC-945DD6?style=flat-square&logo=dvc&logoColor=white) ![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apache-airflow&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |
| **Machine Learning & Core Python** | ![Python](https://img.shields.io/badge/Python-3670A0?style=flat-square&logo=python&logoColor=ffdd54) ![Scikit-Learn](https://img.shields.io/badge/scikit_learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=flat-square&logo=PyTorch&logoColor=white) ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=flat-square&logo=numpy&logoColor=white) ![Django](https://img.shields.io/badge/django-%23092E20.svg?style=flat-square&logo=django&logoColor=white) |
| **Generative AI & LLM Ecosystem** | ![LangChain](https://img.shields.io/badge/🦜🔗%20LangChain-1C3C3A?style=flat-square) ![LlamaIndex](https://img.shields.io/badge/🦙%20LlamaIndex-000000?style=flat-square) ![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-FFD21E?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) |
| **Data Engineering & BI** | ![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white) ![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat-square) ![Unity Catalog](https://img.shields.io/badge/Unity%20Catalog-1B3139?style=flat-square&logo=databricks&logoColor=white) ![Azure Blob Storage](https://img.shields.io/badge/Azure%20Blob%20Storage-0078D4?style=flat-square) ![SQL](https://img.shields.io/badge/SQL-003B5C?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC292B?style=flat-square&logo=microsoft-sql-server&logoColor=white) ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Tableau](https://img.shields.io/badge/Tableau-E14337?style=flat-square&logo=tableau&logoColor=white) ![Alteryx](https://img.shields.io/badge/Alteryx-1E88E5?style=flat-square) |
| **Testing & Quality** | ![Pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |

---

## 📊 GitHub Analytics & Activity

![Profile Views](https://komarev.com/ghpvc/?username=sujat-khan&label=Profile%20Views&color=0e75b6&style=flat-square)

Here is a snapshot of my coding activity and contributions:

<a href="https://github.com/sujat-khan">
  <img src="https://ghchart.rshah.org/sujat-khan" alt="Sujat's GitHub Activity Graph" width="100%" />
</a>

---

*“Transforming raw data into actionable intelligence and bridging traditional machine learning with production AI systems.”*
