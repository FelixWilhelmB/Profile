# Hi, I'm Felix Burgahn 👋

**Senior Analytics Engineer** based in Munich, Germany — specializing in **supervisory multi-agent systems**, **LLM-driven semantic layers**, and **high-scale enterprise data architectures**.

> 💡 **Note on my GitHub activity:** Most of my recent engineering work lives in private enterprise repositories (GitHub Enterprise) and isn't reflected in my public contribution graph. Below is a high-level overview of the systems I architect and build.

---

### 🏗️ Selected Enterprise Work (High-Level)

#### 1. Supervisory Multi-Agent Analytics System
* **Architecture:** Engineered a Python (`uv`) monorepo with `Make`, `FastMCP`, and automated CI/CD pipelines for reproducible deployments.
* **Capabilities:** Built a supervisory multi-agent framework leveraging NL2SQL engines, Databricks pipelines, and MLflow, surfaced to end-users via an **MCP server** with interactive **MCP Apps** visualizations.
* **Reliability:** Implemented automated evaluations to guarantee high data availability and analytical trust.

#### 2. LLM-Driven Semantic Layer & Evaluation Engine
* **Challenge:** Grounding LLMs in enterprise truth across massive datasets (**1,700+ columns**) without suffering context degradation.
* **Approach:** Engineered an automated metadata engine with dynamic batching optimization, custom pipeline observability, and reference-free evaluations (**LLM-as-a-judge**) to ensure output faithfulness.

#### 3. Enterprise Data Warehouse & High-Volume Streaming
* **Data Platform:** Architected a unified enterprise data warehouse integrating CRM, product telemetry, and transactional logs for **2,000+ users**, enforcing strict PII compliance, data governance, and RBAC.
* **Streaming & Scale:** Designed a high-volume streaming pipeline (**200M+ weekly logs**) with automated backfill rules, and modernized a Kubernetes-based Postgres extraction service via config-driven SQL and workflow orchestration—achieving a **5x increase in extraction capacity**.
* **AI Product Analytics:** Built foundational analytics powering 6 customer-facing AI products, scaling adoption to **250+ active users**.

---

### 📐 Reference Architecture: Agentic Analytics & Semantic Layer

```mermaid
flowchart LR
    subgraph Sources["Enterprise Data"]
        A[CRM & App Data]
        B[Streaming Logs<br/>200M+ / wk]
    end

    subgraph Platform["Data & Semantic Layer"]
        C[Data Warehouse<br/>RBAC & Governance]
        D[LLM Metadata Engine<br/>1,700+ Columns]
    end

    subgraph Agents["Agentic Layer"]
        E[Supervisory Multi-Agent<br/>NL2SQL & FastMCP]
        F[Observability &<br/>LLM-as-a-Judge Evals]
    end

    subgraph UX["End-User Interface"]
        G[MCP Server &<br/>Interactive MCP Apps]
    end

    A --> C
    B --> C
    C --> D
    D --> E
    E <--> F
    E --> G
