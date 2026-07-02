# Hi, I'm Eduardo Puglisevich 👋

**Data Scientist & Data Engineer** specialized in semantic data warehousing and applied AI. I design production-grade cloud ingestion pipelines and dbt architectures — and occasionally step into NLP and Deep RL research.

📍 Lima, Peru · open to remote/hybrid

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/eduardo-puglisevich-vergara)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:eduardopugli2508@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/EduardoPuglisevich)

---

## 🚀 Featured Data Ecosystem: PropTech Data Platform

Instead of isolated scripts, I design production-ready data architectures. This is an enterprise-grade platform solving data fragmentation and multi-touch marketing attribution for real estate:

- **[`proptech-elt-pipeline`](https://github.com/EduardoPuglisevich/proptech-elt-pipeline)**
  Serverless ingestion layer (Azure Functions, Python 3.12, Polars, psycopg3). Multi-source API extraction with transient error handling, exponential backoff, and hybrid pagination. Load strategy — full refresh vs. incremental — chosen per source based on actual API capability and data volume, not applied uniformly.

- **[`proptech-analytics-warehouse`](https://github.com/EduardoPuglisevich/proptech-analytics-warehouse)**
  dbt-core architecture on PostgreSQL mapping Silver/Gold layers. Deterministic multi-touch attribution waterfall, cross-domain identity resolution, layered data quality testing, and a custom Reverse ETL pipeline to Google Sheets.

> *"Match the tool's complexity to the actual business constraint, not to what the tool is capable of in the abstract."* — the design principle behind both repos.

---

## 🧠 Applied Data Science

- **[Scientific Paper Recommendation Engine](https://github.com/EduardoPuglisevich/research-nodes)** — NLP + graph theory (Leiden community detection, PageRank, Closeness Centrality) over 20,000+ papers, with an interactive Flask/D3.js recommender app.
- **[ATM Cash Demand Forecasting & Optimization](https://github.com/EduardoPuglisevich/DataFest-2024)** — skforecast/LightGBM multi-series demand forecasting feeding a Google OR-Tools constraint-programming replenishment scheduler. DataFest 2024 (BCP × Universidad ESAN).
- **[Depression Detection in Reddit Posts](https://github.com/EduardoPuglisevich/depression-prediction-nlp)** — Fine-tuned DistilBERT (Optuna hyperparameter search) benchmarked against a TF-IDF + Logistic Regression baseline, with SHAP interpretability. Team project — my contribution was the full modeling pipeline.

---

## 📄 Publications

- **Lingua Forces: An Architectural Blueprint for an Adaptive English Tutor using NLP and Deep RL** — hybrid architecture integrating a multi-task RoBERTa encoder for automated CEFR essay scoring with a DQN + Elo-rating agent for dynamic difficulty adaptation. Short paper, ICI2ST 2025 — [IEEE Xplore](https://ieeexplore.ieee.org/document/11396750).

---

## 🛠️ Stack

`Python` `SQL` `dbt-core` `Polars` `PostgreSQL` `BigQuery` `GCP` `Azure` `GitHub Actions` `PyTorch` `TensorFlow` `Hugging Face Transformers` `scikit-learn`

---

## 📊 GitHub Activity

![](https://github-readme-stats.vercel.app/api?username=EduardoPuglisevich&theme=dark&hide_border=false&include_all_commits=false&count_private=false)<br/>
![](https://github-readme-streak-stats.herokuapp.com/?user=EduardoPuglisevich&theme=dark&hide_border=false)<br/>
![](https://github-readme-stats.vercel.app/api/top-langs/?username=EduardoPuglisevich&theme=dark&hide_border=false&include_all_commits=false&count_private=false&layout=compact)
