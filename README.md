![Chicago skyline with knowledge graph connections — Kevin Zhu](https://raw.githubusercontent.com/Kev1nzzy/Kev1nzzy.github.io/main/banner.jpeg)

# Kevin Zhu
### Data Analytics · Data Engineering · Applied AI
**MS in Applied Data Science, University of Chicago · Expected May 2028**

[Portfolio](https://kev1nzzy.github.io) · [LinkedIn](https://www.linkedin.com/in/kevin-zhu-32856b3a3/) · [Email](mailto:kev1nz@uchicago.edu) · [Résumé (PDF)](https://kev1nzzy.github.io/Kevin-Zhu-Resume.pdf)

I’m Zhenyu (Kevin) Zhu, a data science graduate student in Chicago. I work with language models, knowledge graphs, data pipelines, and quantitative models to turn complex information into useful systems and better decisions.

My background combines applied AI research with internships in investment research, technology, and banking. I’m interested in data, analytics, applied AI, and quantitative roles, and I’m looking for Summer 2027 internships in Chicago.

**Just completed:** led a 4-person team building a 10.7 TB GCP → Snowflake pipeline that benchmarks Chicago health-care prices ([repository](https://github.com/ChrisgwTang/chicago-health-price-benchmarking)).

## Selected work

### Chicago health price benchmarking · *completed December 2026*
I led a 4-person team that turned 48 public insurer price-transparency files (UMR and BCBSIL) into a benchmark employers and employees can use to compare negotiated rates across insurers, networks, and Chicago providers. · [Repository](https://github.com/ChrisgwTang/chicago-health-price-benchmarking)

- **Pipeline (team):** streamed and parsed **10.7 TB** of decoded JSON (0.54 TB compressed) through Cloud Storage and Cloud SQL into a reconciled **Snowflake star schema** with an SCD2 provider dimension and idempotent MERGE loads — **79.8M fact rows**; 99.998% of 36,474 Chicago NPIs matched.
- **Serving layer (mine):** five pre-aggregated Snowflake benchmark tables, rebuilt idempotently, so the app and Claude answer in **under a second** instead of 3.4 s.
- **Like-for-like prices (mine):** tagged every price by component and setting. A naive comparison put BCBSIL at 0.38× UMR for an MRI brain; the aligned comparison shows **1.32×**.
- **Streamlit app and MCP server (mine):** employer benchmark, employee provider lookup, and data-coverage pages; five read-only Claude tools running parameterized SQL through a SELECT-only Snowflake role.
- **Reliability (mine):** Cloud SQL (PostgreSQL 16) operational store with a transactional audit trail, 24/24 serving-layer checks, Docker / docker-compose, and **51 pytest tests**.

**Finding:** at the same Chicago providers, BCBSIL PPO pays more than UMR Choice Plus for every comparable service (MRI brain 1.32×, colonoscopy 1.16–1.31×, office visit 1.14–1.28×), and within a UMR network the 90th-percentile provider costs 2.4–3.4× the 10th.

University of Chicago, Cloud-Native Data Engineering (ADSP 31011) · Autumn 2026.

### Graph-rationale-guided RAG for medical question answering
Developed a research framework combining UMLS–Neo4j knowledge graphs, multi-source retrieval, hallucination detection, and QLoRA. Evaluated on MedQA, MedMCQA, and RareDisease-MedQuAD. The project reported 10–12% higher accuracy, approximately 20% lower hallucination rates, and over 80% graph fidelity.

Published in *Academic Journal of Science and Technology*, Vol. 19, No. 2 (2026), pp. 321–331. Developed through an online LLM research seminar supervised by Dr. Pavlos Protopapas. Metrics reflect the research results described in my résumé; this is not a clinical product.

### Xi’an tourism knowledge graph
Processed **1,000 Ctrip travel notes** into **477 analytical samples**, using entity extraction, synonym normalization, FP-Growth, and sequential pattern mining. Produced **335 association rules** and **1,448 sequential patterns**; deployed a Neo4j graph with **35 nodes and 460 directed relationships**.

Graduation thesis at Xidian University, supervised by Dr. Lei Sun · October 2025–June 2026.

### WNBA team management optimization
Led Python coding, data processing, and visualization for **2026 MCM/ICM Problem D — Honorable Award**. Supported roster optimization under salary-cap constraints using EWC, EASV, TBR, and ILP components, with scenario and sensitivity analysis. The modeled second-superstar scenario projected 30–40% valuation upside, a model estimate rather than an observed return.

### AI teaching assistant
Built a RAG assistant on the UnivAI platform with **LangChain, Haystack, reranking, and Streamlit**, retrieving course materials to answer recurring student questions. Online LLM research seminar · June–August 2025.

## Industry experience

| Organization | Role | Work |
| --- | --- | --- |
| **Bringspring Science & Technology** · Jun–Aug 2025 | R&D Intern | MySQL schemas, Flink ingestion, SQL metrics, Datart visualization, Python API error handling |
| **Orient Securities** · Jul–Oct 2024 | FOF Investment Research Intern | Python asset allocation and cycle rotation models, Wind backtesting, automated fund holdings and industry analysis |
| **Bank of Guangzhou** · Jan–Feb 2024 | System Operation & Maintenance Intern | Linux-based ELK log analysis and Filebeat ingestion |

## Toolkit

| Area | Technologies |
| --- | --- |
| Programming & analytics | Python (Pandas, NumPy) · SQL · R · Excel · SPSS |
| Cloud & data engineering | GCP (Cloud Storage, Cloud SQL) · Snowflake · PostgreSQL · MySQL · Docker / docker-compose · pytest · Apache Flink · ELK · Filebeat · DBeaver · Git · Linux |
| Visualization & BI | Streamlit · Altair · Tableau · Datart · Matplotlib · Seaborn |
| Modeling | XGBoost · Random Forest · K-means / RFM segmentation · Monte Carlo · SHAP · Integer programming |
| AI & machine learning | LLMs · RAG · MCP servers · PyTorch · Transformers · QLoRA |
| Knowledge & retrieval | Neo4j · Knowledge graphs · LangChain · Haystack |

## Education

- **University of Chicago** — MS in Applied Data Science, Sep 2026–May 2028 (expected). Coursework: Cloud-Native Data Engineering, Statistical Models, R for Data Science; 2027: Machine Learning I & II, Time Series.
- **Virginia Tech** — BS in Business Administration, Entrepreneurship, Innovation & Technology Management, Sep 2022–Jun 2026. Joint program with Xidian University. GPA: 3.8/4.0.
- **Xidian University** — B.Mgt. in Big Data Management & Application, Sep 2022–Jun 2026. Joint program with Virginia Tech. GPA: 3.8/4.0. 2023 School Scholarship, top 6%.

## Let’s connect

Interested in applied AI, data engineering, analytics, or quantitative research? See my [portfolio](https://kev1nzzy.github.io), [connect on LinkedIn](https://www.linkedin.com/in/kevin-zhu-32856b3a3/) or [send me an email](mailto:kev1nz@uchicago.edu).
