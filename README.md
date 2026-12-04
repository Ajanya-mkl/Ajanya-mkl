<h1 align="center">Hi, I'm Ajanya 👋</h1>
<h3 align="center">Data Engineer · Data Scientist · Data Analyst</h3>

<p align="center">
I build data systems from start to finish: pipelines that ingest and check data, models that predict from it, and dashboards and APIs that people use.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ajanya-m"><img src="https://img.shields.io/badge/LinkedIn-ajanya--m-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:YOUR_EMAIL@example.com"><img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>

---

### 🔎 What I work on

- **Data engineering:** batch and streaming pipelines, medallion warehouses, data quality gates, SCD Type 2, orchestration
- **Machine learning:** regression, anomaly detection, deep learning for images, recommender systems
- **Analytics:** EDA, SQL business analysis, KPI dashboards and forecasting
- **Production:** REST APIs, Docker, tests and CI, LLM agents with guardrails

---

### 🛠 Tech stack

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

**Data engineering**<br/>
![Apache Spark](https://img.shields.io/badge/Spark_Streaming-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Dagster](https://img.shields.io/badge/Dagster-4F43DD?style=flat-square&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Great Expectations](https://img.shields.io/badge/Great_Expectations-FF6310?style=flat-square&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Machine learning & AI**<br/>
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square&logoColor=white)
![TensorFlow / Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![LLM Agents](https://img.shields.io/badge/LLM_Agents-Groq-F55036?style=flat-square&logoColor=white)

**Apps, deployment & visualisation**<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)

---

### 🚀 Featured projects

#### 🛰 [Provenance: Supply-chain risk platform with grounded LLM agents](https://github.com/Ajanya-mkl/Provenance)
`Data Engineering` `Agentic AI` `dbt` `Dagster` `DuckDB` `FastAPI` `React`

- Medallion warehouse (bronze → silver → gold) built on **180K+ order items**, with data quality gates that send bad batches to quarantine, and **SCD Type 2** supplier history
- A rule-based engine scores suppliers every quarter. Smoothing and hysteresis cut the number of flags from **43 to 20**.
- An LLM investigation agent uses read-only tools. A grounding check rejects any report with a number the tools did not return, and nothing takes effect without a named person's approval. Results: **94% of reports grounded, 0 guardrail violations** across 18 test cases.
- CI tests, and a fresh clone reproduces exactly the same 211 scores

#### 🔧 [Predictive Maintenance: Remaining Useful Life prediction](https://github.com/Ajanya-mkl/predictive-maintenance)
`Machine Learning` `XGBoost` `FastAPI` `Streamlit` `Docker`

- Predicts turbofan engine Remaining Useful Life on **NASA CMAPSS FD004** and sorts each engine into Healthy, Warning or Critical
- XGBoost was the best model, with **RMSE 19.46 and R² 0.77**. It trained **150× faster** than Gradient Boosting.
- Served as a REST API, with a fleet monitoring dashboard and Docker Compose deployment

<img src="https://raw.githubusercontent.com/Ajanya-mkl/predictive-maintenance/main/screenshots/fleet_overview.png" width="720"/>

#### ⚡ [Industrial IoT AI Energy Monitoring Platform](https://github.com/Ajanya-mkl/industrial-iot-ai-energy-monitoring-platform)
`Streaming` `Kafka` `Spark Streaming` `Isolation Forest` `Streamlit`

- Simulated factory sensors stream data through **Kafka** into **Spark Structured Streaming**
- An Isolation Forest model detects power and temperature anomalies as the data arrives
- A live Streamlit dashboard shows alerts as they happen

#### 🌍 [Carbon Emission Impact Analysis: ESG Intelligence Platform](https://github.com/Ajanya-mkl/carbon-emission-analysis)
`Data Analytics` `SQL` `Forecasting` `Streamlit` `Docker`

- Combines World Bank GDP, population, CO₂, renewable energy and energy-use datasets
- SQL business analysis, KPI dashboards, and emission forecasts using XGBoost
- Delivered as a Dockerised Streamlit dashboard with ESG recommendations

#### 🏔 [Landslide Detection from Satellite Images](https://github.com/Ajanya-mkl/Landslide-Detection-using-cnn-network)
`Deep Learning` `Computer Vision` `U-Net`

- A U-Net-style CNN labels each pixel of a satellite image as landslide or not

#### 🗺 [Tourist Place Recommendation System](https://github.com/Ajanya-mkl/Tourist-Place-Recommendation-System)
`Recommender Systems` `KNN` `Django`

- Item-based collaborative filtering using cosine-similarity KNN, served through a Django web app

---

### 📊 GitHub stats

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=Ajanya-mkl&show_icons=true&hide_border=true&count_private=true"/>
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ajanya-mkl&layout=compact&hide_border=true"/>
</p>

---

<p align="center"><i>Open to Data Engineer, Data Scientist and Data Analyst roles. Feel free to reach out on LinkedIn.</i></p>
