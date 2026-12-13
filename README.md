# Ibrahem Ali

**AI Engineer · Software Engineering · LLM Infrastructure · Data Engineering**

I build AI-enabled software that connects models, business processes and data infrastructure. My focus is on grounded retrieval, reliable APIs, controlled automation, measurable model behavior and systems that make their decisions inspectable.

[LinkedIn](https://www.linkedin.com/in/ibrahem-ali-723059280/) · [Email](mailto:ibrahemali773@gmail.com) · [All repositories](https://github.com/Ibrahem-Ali-99?tab=repositories)

---

## Selected engineering projects

| Project | Engineering focus |
| :--- | :--- |
| **[ATLAS 2.0](https://github.com/Ibrahem-Ali-99/ATLAS)** | Agentic RAG, multi-tenant CRM and business workflow execution |
| **[NEXUS](https://github.com/Ibrahem-Ali-99/nexus)** | Policy-aware LLM routing, governance and evaluation infrastructure |
| **[NEXUS OPS](https://github.com/Ibrahem-Ali-99/nexus-ops)** | Private AI inference and human-controlled business automation |
| **[TITAN](https://github.com/Ibrahem-Ali-99/TITAN)** | Streaming data, lake processing and reliable analytics publication |
| **[VocalMind](https://github.com/Ibrahem-Ali-99/VocalMind)** | Conversational AI, speech processing and evidence-based explainability |

### 01 / ATLAS 2.0 — AI Business Workspace

*Independent engineering project · Release candidate*

[![ATLAS workspace overview with synthetic business records](https://raw.githubusercontent.com/Ibrahem-Ali-99/ATLAS/main/apps/web-rebuild/public/portfolio/01-overview.png)](https://github.com/Ibrahem-Ali-99/ATLAS)

A multi-tenant workspace combining customer management, document and CRM-grounded assistants, operational intelligence and visual workflow automation. Agent runs investigate inquiries, propose actions and pause for human approval before consequential writes or external effects.

**Engineering:** FastAPI modular monolith · Next.js · TypeScript · PostgreSQL/pgvector · hybrid retrieval · MCP tools · approval checkpoints · tenant isolation.

**Evidence:** Recall@5 of **92.86%** on Plover Dock and **80.56%** on the later Orry Beacon acceptance set. Orry Beacon recorded 100% abstention and 50% factual correctness under the evaluated configuration; retrieval and answer quality remain distinct. The release is not a commercial deployment.

[Repository](https://github.com/Ibrahem-Ali-99/ATLAS) · [Architecture](https://github.com/Ibrahem-Ali-99/ATLAS/blob/main/docs/architecture.md) · [Retrieval evaluation](https://github.com/Ibrahem-Ali-99/ATLAS/blob/main/docs/assistant-rag-evaluation.md) · [Interactive showcase](https://ibrahem-ali-99.github.io/ATLAS/) · [Static showcase documentation](https://github.com/Ibrahem-Ali-99/ATLAS/blob/main/docs/SHOWCASE.md)

### 02 / NEXUS — Enterprise AI Gateway

*Independent engineering project · Self-hosted evaluation release candidate*

[![NEXUS gateway overview with synthetic tenant traffic and usage](https://raw.githubusercontent.com/Ibrahem-Ali-99/nexus/main/docs/evidence/screenshots/overview/overview.png)](https://github.com/Ibrahem-Ali-99/nexus)

An OpenAI-compatible gateway that routes requests through tenant-specific privacy, residency, capability and budget constraints. It records routing decisions, enforces policy across fallbacks and gates routing changes on evaluation evidence. The management console exposes model behavior, usage, cost and regression results.

**Engineering:** Python · FastAPI · PostgreSQL/pgvector · Redis · Next.js · provider adapters · streaming · evaluation gates.

**Evidence:** **711 requests/s** with zero errors at concurrency 64 in a local mock-upstream benchmark on four pinned CPUs—not production throughput. Learned routing remains disabled because its acceptance gate failed.

[Repository](https://github.com/Ibrahem-Ali-99/nexus) · [Architecture](https://github.com/Ibrahem-Ali-99/nexus/blob/main/docs/ARCHITECTURE.md) · [Benchmarks](https://github.com/Ibrahem-Ali-99/nexus/tree/main/benchmarks) · [Local showcase documentation](https://github.com/Ibrahem-Ali-99/nexus/blob/main/docs/SHOWCASE.md)

### 03 / NEXUS OPS — Private AI Business Automation

*Independent engineering project · Self-hosted stack and static public showcase*

[![NEXUS OPS operations command center with synthetic records](https://raw.githubusercontent.com/Ibrahem-Ali-99/nexus-ops/main/docs/assets/screenshots/operations-overview.png)](https://github.com/Ibrahem-Ali-99/nexus-ops)

A self-hosted automation platform for email triage, finance, sales and customer support. Local models propose structured decisions; deterministic rules validate them; operators review consequential actions through an auditable approval interface.

**Engineering:** n8n · Ollama/Qwen · PostgreSQL · EspoCRM · FastAPI · React · Docker Compose.

**Evidence:** **100%** email label accuracy on a frozen synthetic holdout of 120 records; **75/75** correct automatic routes (62.5% automation coverage); **15/15** correct invoice reconciliations on a separate fixture matrix. Invoice extraction still requires human verification.

[Repository](https://github.com/Ibrahem-Ali-99/nexus-ops) · [Architecture](https://github.com/Ibrahem-Ali-99/nexus-ops/blob/main/docs/architecture.md) · [Technical evaluation](https://github.com/Ibrahem-Ali-99/nexus-ops/blob/main/docs/phase-7b-final-evaluation.md) · [Interactive showcase](https://nexus-ops-xf9.pages.dev) · [Showcase verification](https://github.com/Ibrahem-Ali-99/nexus-ops/blob/main/docs/phase-9f-public-showcase.md)

### 04 / TITAN — Real-Time Data Intelligence Platform

*Independent engineering project · Workstation-scale stack and static public showcase*

<a href="https://github.com/Ibrahem-Ali-99/TITAN"><img src="https://raw.githubusercontent.com/Ibrahem-Ali-99/TITAN/master/docs/assets/v021-portfolio/overview-dark-1440x900-full.png" alt="TITAN operations console showing synthetic commerce data and publication health" width="460"></a>

An event-driven commerce analytics platform covering ingestion, lake processing, warehouse modeling, data quality, orchestration and demand forecasting. It implements at-least-once delivery with idempotent persistence and publishes warehouse snapshots only after validation.

**Engineering:** Kafka · Spark · MinIO/Parquet · PostgreSQL · ClickHouse · dbt · Dagster · FastAPI · Next.js.

**Evidence:** Approximately **1,185 Kafka producer acknowledgements/s** across 5,000 records on a local benchmark topic—not end-to-end throughput. Recorded recovery tests cover an interrupted Spark batch and failed warehouse publication.

[Repository](https://github.com/Ibrahem-Ali-99/TITAN) · [Architecture](https://github.com/Ibrahem-Ali-99/TITAN/blob/master/docs/architecture.md) · [Benchmark record](https://github.com/Ibrahem-Ali-99/TITAN/blob/master/benchmarks/day7-5000.json) · [Interactive showcase](https://ibrahem-ali-99.github.io/TITAN/) · [Showcase documentation](https://github.com/Ibrahem-Ali-99/TITAN/blob/master/docs/SHOWCASE.md)

### 05 / VocalMind — Conversational AI & Speech Intelligence

*Collaborative engineering project*

A modular speech intelligence system designed around call-center and telecom use cases. It combines voice activity detection, transcription, speaker diarization, emotion recognition, retrieval-augmented generation and dashboards for reviewing conversational sessions.

The explainability layer connects triggers and compliance verdicts to transcript spans and retrieved policy evidence.

**Engineering:** WhisperX · pyannote · Silero VAD · LlamaIndex · Qdrant · Groq/Ollama · FastAPI · React · Docker Compose.

[Repository and architecture](https://github.com/Ibrahem-Ali-99/VocalMind)

---

## Applied AI & research

| Project | Technical contribution |
| :--- | :--- |
| [NexusRAG](https://github.com/Ibrahem-Ali-99/NexusRAG) | Multimodal PDF retrieval with CLIP, BLIP, ChromaDB and Streamlit. |
| [LegalMind AI](https://github.com/Ibrahem-Ali-99/LegalMind-AI) | Arabic legal question answering over Egyptian legal texts, with retrieval, citations and abstention. |
| [Advanced IR Benchmarking](https://github.com/Ibrahem-Ali-99/Advanced-IR-System-Benchmark) | Comparative classical and neural retrieval experiments using PyTerrier and the Vaswani collection. |
| [Explainable Employee Attrition Prediction](https://github.com/Ibrahem-Ali-99/XAI-in-Employee-Attrition-Prediction) | Comparative study of 12 ML models on the IBM attrition dataset with explainability analysis. |
| [Nature-Inspired Computation](https://github.com/Ibrahem-Ali-99/Nature-Inspired-Computation) | Metaheuristic optimization of deep learning and explainability on image classification. |
| [Deep Learning Optimizer Study](https://github.com/Ibrahem-Ali-99/A-Comparative-Study-of-Deep-Learning-Optimizers-Adam-AdamW-and-Adamax) | From-scratch Adam, AdamW and Adamax implementations and comparative experiments. |
| [Computer Vision Projects](https://github.com/Ibrahem-Ali-99/Computer-Vision-Projects) | Object tracking, SIFT feature matching, frequency-domain filtering and morphological operations. |

## Engineering toolkit

| Discipline | Technologies and methods |
| :--- | :--- |
| **AI & LLM systems** | Agentic RAG, hybrid retrieval, embeddings, reranking, model routing, evaluation, MCP, Ollama, LlamaIndex |
| **Backend & architecture** | Python, SQL, FastAPI, Pydantic, SQLAlchemy, Alembic, REST APIs, modular monoliths, microservices |
| **Data engineering** | Kafka, Spark, ClickHouse, PostgreSQL, MinIO, Parquet, dbt, Dagster, ETL, data quality and lineage |
| **Automation & integration** | n8n, human-in-the-loop workflows, CRM integration, deterministic validation, approval and audit trails |
| **Frontend & product** | TypeScript, React, Next.js, Tailwind CSS, Streamlit, Gradio |
| **ML & speech/vision** | PyTorch, TensorFlow, scikit-learn, Transformers, WhisperX, OpenCV, explainable AI |
| **Delivery & reliability** | Docker Compose, GitHub Actions, pytest, Playwright, Prometheus, Grafana, reproducible benchmarks |

## Engineering principles

- **Measure before claiming:** keep benchmark scope, holdouts, acceptance thresholds and negative results visible.
- **Control consequential actions:** separate model proposals from authorization, validation and execution.
- **Design for failure:** make retries, recovery, data consistency and operational boundaries explicit.

The featured platforms are engineering portfolio projects, not claims of commercial deployments or customer outcomes. Screenshots use synthetic or recorded demonstration data. Public interactive showcases are static, fixture-backed interfaces rather than live inference or workflow services.

---

## Connect

Interested in AI engineering, LLM infrastructure, business automation and data-intensive software projects.

[LinkedIn](https://www.linkedin.com/in/ibrahem-ali-723059280/) · [Email](mailto:ibrahemali773@gmail.com)
