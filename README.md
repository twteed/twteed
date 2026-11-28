# Hey, I'm Tommy 👋

Data engineer turning ML pipelines into production realities. I come from a background of building robust data infrastructure — now I'm applying that same rigor to AI/ML systems that actually ship.

- 🔧 Data Engineering foundation with a focus on scale and reliability
- 🚀 Building toward AI/ML Engineering
- ☸️ Infrastructure-minded: Docker, Kubernetes, the whole container ecosystem
- 🗄️ Database optimization enthusiast (yes, I find query tuning satisfying)
- 🔒 Security-conscious by default

---

## 🛠️ Data Engineering

I build pipelines that don't break at 2am. My work focuses on orchestration, performance, and making data actually usable for downstream ML workloads.

**Orchestration & Pipelines**
- Apache Airflow for workflow orchestration
- ETL/ELT pipeline design and optimization
- Data quality monitoring and validation

**Databases & Performance**
- PostgreSQL, query optimization, indexing strategies
- Database performance tuning at scale
- Schema design for analytics and ML feature stores

---

## ☸️ Infrastructure & MLOps

Production ML isn't just models — it's the infrastructure that keeps them running. I bring a platform engineering mindset to ML systems.

**Container & Orchestration**
- Docker, Kubernetes, container security
- Microservices architecture
- CI/CD for ML pipelines

**Cloud & Deployment**
- AWS infrastructure design
- Infrastructure as Code
- Monitoring and observability

---

## 🤖 AI/ML Engineering

Currently deepening my work in applied ML, with a focus on retrieval-augmented generation and production ML pipelines.

**Focus Areas**
- 📄 RAG systems — hybrid retrieval over structured + unstructured data
- 🔗 ML pipeline orchestration with Airflow
- 📊 Vector databases and semantic search
- 🧪 Evaluation frameworks for LLM applications

---

## 📂 Projects

| Repo | What it does | Stack |
|------|--------------|-------|
| [hybrid-rag](https://github.com/twteed/hybrid-rag) | Routes questions to text-to-SQL, vector search, or both with a LangGraph state graph. Generated SQL is validated and then run read-only through an SQLite authorizer. Includes custom retrieval metrics and JSONL query tracing. | LangChain, LangGraph, SQLAlchemy, ChromaDB, Ollama |
| [RAG-Evaluation-Bench](https://github.com/twteed/RAG-Evaluation-Bench) | Benchmarks naive, semantic-chunking, and agentic RAG strategies on standard datasets, scoring faithfulness, relevance, correctness, and latency. | Python, BM25 + vector hybrid retrieval, LLM-as-judge |
| [ingest-sentinel](https://github.com/twteed/ingest-sentinel) | Go service on a Kafka stream that validates events against versioned JSON Schema contracts, scores per-field drift with PSI, and routes records to clean, dead-letter, and drift topics with at-least-once delivery. | Go, franz-go, Kafka, Prometheus, Testcontainers |
| [warehouse-contracts](https://github.com/twteed/warehouse-contracts) | dbt models over NYC 311 data that build on DuckDB in CI and BigQuery in the cloud, with enforced contracts, unit and data tests, an incremental merge, and source freshness. | dbt, DuckDB, BigQuery, sqlfluff |
| [toolcall-bench](https://github.com/twteed/toolcall-bench) | Regression harness for tool-using LLM agents: scores tool-call trajectories and final state in seeded sandboxes, traces runs with OpenTelemetry, and fails CI when a candidate regresses against a baseline. | Python, Pydantic, OpenTelemetry, Ollama |
| [airflow-ml-pipeline](https://github.com/twteed/airflow-ml-pipeline) | End-to-end churn-prediction pipeline orchestrated by Airflow: ingestion and validation, feature engineering, tuned training, champion/challenger evaluation, SHAP explainability, and a serving API. | Airflow, scikit-learn, XGBoost, MLflow, Docker |

---

## 📬 Let's Connect

Open to collaborating on MLOps tooling, RAG systems, or anything at the intersection of data engineering and ML infrastructure.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/twteed)
