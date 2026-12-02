# Hi, I'm Felix Burgahn 👋

**Senior Analytics Engineer** in Munich, Germany — specializing in **supervisory multi-agent systems**, **deterministic LLM semantic layers**, and **high-scale enterprise data architectures**.

> 💡 **Note on my GitHub activity:** Most of my production engineering work lives in private enterprise repositories (GitHub Enterprise) and isn't reflected in my public contribution graph. Below is a high-level overview of the systems I architect and build.

---

### 🤖 AI Systems & Semantic Engineering

#### 1. Deterministic LLM Metadata & Semantic Layer Engine
* **The Problem:** Monolithic, SQL-only LLM documentation pipelines suffer from schema hallucinations, context degradation on wide tables (**1,700+ columns**), and lack of awareness of actual data distributions or access-control boundaries.
* **Architecture Shift:** Decoupled schema discovery from LLM generation in a 5-stage pipeline—replacing probabilistic schema guessing with **adaptive, parallel, chunked data-model extraction** and deterministic statistical profiling (`sample_values`, `numeric_summary`, `distinct_count`, `most_common_value`).
* **Grounded Generation & Safety:** Narrowed the LLM's role strictly to business descriptions and SQL-reference selection, fed with both SQL logic and live data profiles. Implemented **complexity-based dynamic batching** (10–20 columns/call) to prevent context degradation, **explicit confidentiality tagging/masking** (`is_confidential`) for safe downstream RAG consumption, and reference-free evaluations (**LLM-as-a-judge**).
* **Impact:** Expanded semantic metadata from 3 to 8 enriched fields; migrated from GPT-4o to **Claude Sonnet 4.5** for higher precision at a near cost-neutral **~$10 per full catalog run**, directly powering internal Slack RAG assistants and knowledge bases.

#### 2. Supervisory Multi-Agent Analytics System
* **Architecture:** Engineered a Python (`uv`) monorepo with `Make`, `FastMCP`, and automated CI/CD pipelines for reproducible deployments.
* **Capabilities:** Architected a supervisory multi-agent framework leveraging NL2SQL engines, Databricks pipelines, and MLflow, surfaced to end-users via an **MCP server** with interactive **MCP Apps** visualizations.
* **Reliability:** Built automated evaluation pipelines to guarantee analytical accuracy and high data availability.

#### 3. 0-to-1 Analytics Foundation for Enterprise AI Suite
* **Scope:** Built the end-to-end analytical data stack from scratch for **6 newly launched customer-facing AI products**—spanning **20 database extractions**, **12 base transformations**, observability log pipelines, and **52 new tracking events**.
* **Business Impact:** Defined cross-product adoption funnels, LLM token-cost/pricing telemetry, and licensing metrics. Scaled the resulting analytics product to **250+ active users** (the #1 most-used internal analytics asset), directly powering executive OKRs and Steering Committee reviews.

---

### 🏗️ Data Architecture, Scale & Reliability

#### 4. High-Volume Query Log Pipeline & ML User Personas
* **Scale & Resilience:** Owned a streaming log-extraction pipeline processing **4TB+ of query data** (**160M–200M+ weekly logs**) at **>99.5% reliability**. Built dedicated pipeline reliability monitoring and automated backfilling to overcome 7-day upstream log retention limits.
* **Applied ML:** Leveraged the dataset to run clustering analyses that identified and operationalized the organization's first **data-derived User Personas**, directly informing product stickiness initiatives.

#### 5. Core Entities Framework & Data Stack Consolidation
* **Data Modeling Standards:** Initiated and led the design of an org-wide **Core Entities framework** (standardizing time windows, naming conventions, and code structure), scaling across Product, GTM, and Marketing teams.
* **Stack Stabilization:** Consolidated 3 fragmented data models into a single unified warehouse serving **2,000+ users** and **364+ downstream analytical assets** under strict PII governance and RBAC. Built automated table-usage profiling, Hot Swaps, automated QA/duplication tests, Slack/Datadog alerting, and Git-based version control for notebook pipelines.

#### 6. Platform Reliability Analytics & Extraction Modernization
* **SLO & Incident Analytics:** Orchestrated 13 scheduled API pipelines ingesting **~360M rows** (with automated fallback/backfill logic) to track platform uptime SLOs, correlate incidents, and surface system limitations to senior engineering leadership.
* **Infrastructure Scaling:** Modernized a Kubernetes-based Postgres extraction service with workflow orchestration and CI/CD config-driven SQL, achieving a **5x increase in extraction capacity**.

---

### 📐 Architecture Deep-Dive: Deterministic LLM Semantic Pipeline

```mermaid
flowchart LR
    subgraph Sources["1. Deterministic Inputs"]
        A[Git SQL Repo<br/>Sparse Clone]
        B[Live Data Model<br/>Parallel Chunked Pull]
    end

    subgraph Profile["2. Profiling & Metadata"]
        C[Statistical Profiling<br/>Samples, Counts, Distributions]
        D[Deterministic Metadata JSON<br/>+ Confidentiality Logic]
    end

    subgraph LLM["3. Grounded Generation"]
        E[Dynamic Batching<br/>10–20 Cols / Call]
        F[Claude Sonnet 4.5<br/>SQL + Value Grounding]
        G[Observability &<br/>LLM-as-a-Judge Evals]
    end

    subgraph Consumers["4. Downstream Consumers"]
        H[Enriched Semantic Catalog<br/>8 Metadata Fields]
        I[Slack RAG Bots &<br/>NotebookLM]
        J[Supervisory Agents<br/>& Analysts]
    end

    A --> E
    B --> C --> D --> E
    E --> F <--> G
    F --> H
    H --> I
    H --> J
