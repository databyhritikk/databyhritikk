<h1 align="center">Hi, I'm Hritik Gupta 👋</h1>

<p align="center">
  <b>Data Engineer · Real-Time Streaming & ETL Pipelines · BFSI Domain · Pune, India</b>
</p>

<p align="center">
  <a href="https://linkedin.com/in/hritikgupta16">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:guptahrithik078@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=databyhritikk&style=for-the-badge&color=1F6FEB&label=PROFILE+VIEWS" />
</p>

---

## About Me

I build and operate **data infrastructure that moves, validates, and makes data reliable at scale.**

For the past 3 years at **LTIMindtree**, I've worked at the intersection of real-time data streaming and enterprise pipelines — managing **Solace PubSub+** infrastructure that processes **1M+ daily events** for BFSI clients with zero-data-loss guarantees.

I understand not just how to build pipelines, but what breaks them, why they fail, and how to make them robust enough that they don't.

Currently building hands-on expertise in **Python · Apache Airflow · Snowflake · AWS** through real end-to-end projects.

```python
hritik = {
    "currently_at"  : "LTIMindtree · Cloud & Infrastructure Engineer",
    "experience"    : "3 years · BFSI Production Environments",
    "domain"        : "Real-Time Streaming · ETL Pipelines · Data Quality",
    "core_stack"    : ["Python", "SQL", "Apache Airflow", "Snowflake", "Solace PubSub+"],
    "cloud"         : ["AWS S3", "AWS Lambda", "AWS Glue", "AWS Athena"],
    "targeting"     : "Data Engineer roles · Pune / Bengaluru / Remote",
    "open_to_work"  : True
}
```

---

## 🛠️ Tech Stack

**Languages & Data Processing**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**Data Engineering & Orchestration**

![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Solace PubSub+](https://img.shields.io/badge/Solace%20PubSub+-FF6B00?style=flat-square&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)

**Databases & Warehouses**

![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)

**Cloud & Visualization**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

## 🚀 Projects

### 📦 [Sales Analytics Pipeline](https://github.com/databyhritikk/sales-analytics-pipeline)
> **Python · Apache Airflow · MySQL · Snowflake · Power BI**

Automated end-to-end ETL pipeline processing 500K+ retail transaction records daily — with data validation, incremental loads, and failure alerting built in.

- 5-task Airflow DAG with retry logic and email alerts on failure
- Data quality layer: null checks, type validation, deduplication before load
- Snowflake staging + transformation layer with incremental load pattern
- Power BI dashboard: revenue trends, returns analysis, customer segments

---

### ⚡ [Real-Time Event Streaming Pipeline](https://github.com/databyhritikk/realtime-streaming-pipeline)
> **Python · Apache Kafka · AWS S3 · AWS Glue · AWS Athena**

Real-time event ingestion pipeline handling 10K+ events/hour — architecturally similar to the Solace PubSub+ systems I operate in production at LTIMindtree.

- Python Kafka producer/consumer with configurable batch sizes
- S3 partitioning by date and region for Athena query efficiency
- Glue crawler for automatic schema detection
- Event-to-query latency under 2 minutes end-to-end

---

### 🔍 [Data Quality Monitoring Framework](https://github.com/databyhritikk/data-quality-monitor)
> **Python · Great Expectations · Apache Airflow**

Automated data validation layer integrated into the ETL pipeline as a pre-load gate — stops bad data from reaching the warehouse before it causes downstream damage.

- 15+ expectation rules: nulls, schema drift, value ranges, row count anomalies
- Airflow integration: pipeline halts automatically if quality thresholds are breached
- HTML quality report generated and emailed after every pipeline run

---

### 📊 [Coffee Shop Sales Analysis](https://github.com/databyhritikk/coffee-shop-sales-analysis)
> **SQL · Python · Power BI**

Exploratory data analysis on retail coffee shop transactions — identifying sales patterns, peak hours, and product performance using SQL and visualised in Power BI.

---

## 💼 What I Do at Work

**Cloud & Infrastructure Engineer · LTIMindtree** *(Sep 2023 – Present)*

- Engineer and operate real-time event-driven pipelines using **Solace PubSub+** — 1M+ daily events, sub-5-second latency SLAs in BFSI production
- Manage messaging infrastructure: VPNs, queues, topic bridges — ensuring fault-tolerant, zero-data-loss delivery
- SQL-based data validation across upstream/downstream systems — caught and resolved 15+ critical data discrepancies
- Support and monitor ETL/data pipelines, collaborate with data engineering teams on reliability improvements
- Automate operational workflows, reducing manual effort by ~40%

---

## 📈 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=databyhritikk&show_icons=true&theme=github_dark&hide_border=true&count_private=true" width="48%" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=databyhritikk&layout=compact&theme=github_dark&hide_border=true" width="48%" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=databyhritikk&theme=github-dark-blue&hide_border=true" width="60%" />
</p>

---

## 📜 Certifications

- **AWS Cloud Technical Essentials** — Amazon Web Services
- **SQL for Data Science** — UC Davis / Coursera
- **AI For Everyone** — DeepLearning.AI

---

## 📫 Let's Connect

I'm actively looking for **Data Engineer** roles in Pune, Bengaluru, Hyderabad, Mumbai or Remote.

If you work in data engineering or are hiring — let's talk.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com/in/hritikgupta16)
[![Email](https://img.shields.io/badge/Email-guptahrithik078%40gmail.com-EA4335?style=for-the-badge&logo=gmail)](mailto:guptahrithik078@gmail.com)

---

<p align="center">
  <i>"I don't just move data. I make sure it arrives correctly, on time, every time."</i>
</p>
