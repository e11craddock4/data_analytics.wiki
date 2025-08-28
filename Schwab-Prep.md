## 1️⃣ Business Intelligence Fundamentals  
| Topic | What to Know | Quick Check‑Question |
|-------|--------------|----------------------|
| **BI vs BI‑Ops** | Difference between ad‑hoc reporting and production BI pipelines | *Why is a BI pipeline more expensive than a one‑time dashboard?* |
| **Data Warehouse Architecture** | Star, Snowflake, and dimensional modeling; OLAP cubes | *What advantages do fact tables bring in a treasury data model?* |
| **ETL vs ELT** | When to transform during load vs post‑load; cloud warehousing | *Why would you pick ELT with Snowflake for treasury analytics?* |
| **Metadata & Governance** | Line‑of‑sight, lineage, data cataloging | *How do you ensure that a treasury rate change propagates correctly?* |

> **Pro tip:** Show you can map a raw “Treasury Rate” feed into a fact table that is joined to a dimension of “Treasury Instrument”.

---

## 2️⃣ Statistics & Quantitative Skills  
| Concept | Typical Application in Treasury BI | Practice Question |
|---------|----------------------------------|-------------------|
| **Descriptive Stats** | Summary of yield curves, spreads | *Compute mean & median of 10‑yr Treasury yields over the past 5 years.* |
| **Moving Averages & EWMA** | Trend analysis of overnight repo rates | *Write a SQL window function to calculate a 30‑day EWMA of the repo rate.* |
| **Hypothesis Testing** | Detect unusual high coupon vs market average | *How would you set up a t‑test comparing new bond issuance yields to benchmark yields?* |
| **Correlation & Regression** | Asset‑liability matching; duration sensitivity | *Explain regression of bond duration against yield curve slope.* |
| **Outliers & Anomalies** | Detect abnormal cash flow entries | *Propose an automated rule to flag cash outflows exceeding 3× with five‑year safeguard.* |

> **Tool‑tip:** Sketch out formulas on paper or scribble on a whiteboard; interviewer may ask you to vectorize the logic in Python or SQL.

---

## 3️⃣ Data Retrieval & Engineering  
| Skill | Key Points | Sample Query |
|-------|------------|--------------|
| **SQL Mastery** | JOINS, CTEs, Window functions, Performance tuning | `SELECT TS, SUM(CashFlow) OVER (ORDER BY TS ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS RollingNetCash FROM TreasuryFlows;` |
| **Indexing & Partitioning** | Partition by date or instrument; reduce query latency | *Which type of partitioning is most suitable for daily Treasury market data?* |
| **ETL Tools** | Informatica, Talend, dbt, Airflow | *Design an Airflow DAG that pulls Bloomberg feeds, transforms, loads into Snowflake.* |
| **Streaming / Real‑Time** | Kafka, Kinesis, Flink | *Explain how you would ingest real‑time Treasury rate data and keep a “last‑price” table current.* |
| **Data Quality** | Profiling, Validation rules, Skew detection | *What rules would you enforce for incoming treasury data?* |

> **Hands‑on:** Create a quick demo in Snowflake or BigQuery: load a sample CSV, create a fact table, and write a query that computes "Net Cash Position" per instrument.

---

## 4️⃣ Data Visualization & Storytelling  
| Area | What to Master | Design Insight |
|------|---------------|----------------|
| **Tool Choices** | Tableau, Power BI, Looker, Superset | *Which tool is best for highly interactive Treasury dashboards?* |
| **KPI Design** | Duration, Yield, Cash Coverage Ratio | *List 3 essential KPIs for the Treasury team.* |
| **Chart Types** | Line (yield curves), Bar (instrument volume), Heatmaps (spreads) | *Why avoid pie charts when showing portfolio allocation?* |
| **Interactivity** | Drill‑down, Parameter controls | *How would you let a risk analyst explore sensitivity scenarios?* |
| **Performance** | Avoid over‑draw, use extracts | *What is the benefit of a Tableau Extract for large government bond sets?* |

> **Show‑case:** Prepare a 2–3‑slide deck with a mock dashboard: a yield‑curve chart + a rolling‑cash position bar chart. Highlight sample filters and annotations.

---

## 5️⃣ Treasury‑Specific Domain Knowledge  
| Topic | Why It Matters | Example Question |
|-------|----------------|------------------|
| **Cash & Liquidity Forecasting** | Critical for short‑term repo decisions | *Explain how you would forecast daily cash needs using ARIMA or LSTM.* |
| **Debt Issuance & Pricing** | Power of market‑making data | *What metrics would you extract to monitor a new bond issue's market interest spread?* |
| **Collateral Management** | Managing repo & securities‑lending | *Describe the data flows between collateral valuation and treasury scheduling.* |
| **Risk Metrics** | VaR, duration, stress testing | *How would you compute VaR for the Treasury portfolio with skewed returns?* |
| **Regulatory & Compliance** | Dodd‑Frank, Basel III | *Which data points are required for the Treasury’s FPCS reporting?* |

> **Tip:** Read recent Schwab Treasury‑white papers, e.g., “Treasury Risk Management Best Practices (2024)”.

---

## 6️⃣ Sample Interview Questions (Mixed)  

| Category | Practice Question | Suggested Answer Outline |
|----------|-------------------|--------------------------|
| **Statistics** | *What is the difference between variance and standard deviation?* | Variance is the average squared deviation; SD is the square root of variance (units same as data). |
| **SQL Retrieval** | *Write a query to calculate the cumulative net cash flow per instrument after Jan 1, 2024.* | Use `SUM(CashFlow) OVER (PARTITION BY Instrument ORDER BY Date)`; filter on date. |
| **ETL Design** | *Explain how you would ingest Bloomberg rate feeds, transform, and load into your data warehouse with minimal latency.* | Pull via API → Kafka topic → Spark Streaming → Write to Snowflake; use CDC to keep changes synced. |
| **Visualization** | *Which chart type is best for displaying the 10‑year Treasury yield curve and why?* | Line chart: shows continuous trend over time, easily interprets slope changes. |
| **Treasury Domain** | *How would you detect potential mispricing of a new Treasury bond issue using BI tools?* | Compare issue price to market yield; create deviation metric; set alert thresholds in Tableau. |

> **Be ready to walk through your code or queries interactively or share a test notebook.**

---

## 7️⃣ Practical Steps to Prepare  

| Action | Deadline | Resources |
|--------|----------|-----------|
| **Review your résumé** – highlight BI projects, dashboards, ETL pipelines | 48 h before interview | Include screenshots, GitHub links. |
| **Create a 3‑slide PowerPoint demo** with a mock dashboard | 24 h before interview | Use public Treasury data from FRED (e.g., 10‑yr yield). |
| **Master 5 SQL queries** covering joins, windows, aggregates | 24 h before interview | Test in Snowflake or BigQuery. |
| **Revisit statistics fundamentals** – focus on portfolio metrics | 24 h before interview | Khan Academy, Stats Tutorials. |
| **Read Schwab Treasury articles** (e.g., recent press releases) | 12 h before interview | Swatchlink, treasury newsletters. |
| **Practice “Why & How” answers** – be concise, use the STAR format | 1 h before interview | Record yourself or rehearse with a friend. |

---

## 8️⃣ Final Checklist (10 Minutes Before the Call)

1. **Tech Connection** – Zoom link, camera, mic, speaker volume.  
2. **Whiteboard/Explain Tool** – bring a flowchart template.  
3. **Back‑Up Data Sources** – link to a GitHub repo or Kaggle dataset.  
4. **Resume PDF** – at hand, ready to share.  
5. **Positive Attitude** – confidence without arrogance; ask clarifying questions.  

---

### Quick Recap  
- **BI Mastery:** pipeline design, data warehousing, governance.  
- **Statistical Toolkit:** descriptive, time‑series, anomaly detection.  
- **SQL & ETL:** performant queries, data modeling for treasury.  
- **Visualization:** KPI‑driven dashboards, storytelling, interactivity.  
- **Treasury Know‑How:** cash flow, yields, risk metrics, compliance.  
- **Practice** with one‑minute “elevator pitches” for each topic.

Good luck—you’ll make a strong case that you can turn raw treasury feeds into decision‑ready dashboards! 🚀