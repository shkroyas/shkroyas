<h1>Hi, I'm Royas Shakya 👋</h1>

**Final-year Computer Engineering student @ Kathmandu University · Fusemachines AI Fellow 2026 · Kathmandu, Nepal 🇳🇵**

I like making messy data reliable: pipelines that check themselves, evaluations you can trust, and models that still hold up outside a notebook. My recent work covers data pipelines with contracts and monitoring, healthcare data (MIMIC-IV), and MLOps. I'm an AWS Certified Solutions Architect – Associate, currently preparing for the DataCamp Data Engineer Associate certification, and **open to Data Engineer / Data Intern roles**.

<a href="https://www.linkedin.com/in/royas-shakya/"><img src="https://img.shields.io/badge/LinkedIn-royas--shakya-0A66C2?style=flat&logo=linkedin&logoColor=white"/></a>
<a href="mailto:shkroyas@gmail.com"><img src="https://img.shields.io/badge/Email-shkroyas%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white"/></a>
<a href="https://royas.framer.website"><img src="https://img.shields.io/badge/Portfolio-royas.framer.website-111111?style=flat&logo=framer&logoColor=white"/></a>
<a href="https://x.com/shkroyas"><img src="https://img.shields.io/badge/X-@shkroyas-000000?style=flat&logo=x&logoColor=white"/></a>

---

### 🗄️ Data engineering & analytics

**Self-Healing Data Pipeline** — Fusemachines AI Fellowship capstone (team of 3; private repository)
- LangGraph agents run a daily OpenAQ → DuckDB → dbt pipeline for Kathmandu air-quality data
- YAML data contracts validate every table; a run halts and escalates when more than 1% of rows are bad
- Agents triage failures, find root causes with SQL, and propose reviewed fixes as GitHub PRs that a human must merge
- **My part:** the daily run, the SQL Investigator agent, the evaluation framework (22-question SQL benchmark, cross-family judges) and Datadog heartbeat monitoring
- 112/112 unsafe actions blocked · ~20/20 root causes found · 64 checks passed, 0 failed, in the final run

**[Telco Churn MLOps](https://github.com/shkroyas/w17-trackA-churn-mlops)** — reproducible data-to-model pipeline
- Checksum-pinned source data, split before fitting preprocessing to prevent leakage
- Five experiments tracked in MLflow; the selected model (F1 0.604, ROC-AUC 0.842) is served through FastAPI from a model registry
- Drift reports on shifted batches, and a daily Apache Airflow DAG that evaluates a challenger and promotes it only after measured improvement

**ICU Mortality Prediction on MIMIC-IV** — Data Mining elective, KU
- 668,862 raw chart events → 22,891 first-24-hour measurements → 66 engineered features
- Leakage-free 5-fold stratified group cross-validation; six models compared; Random Forest AUROC 0.789 (95% CI 0.698–0.877)
- SHAP shows age, creatinine and lactate as the top predictors, matching clinical thresholds

**[AI Assistant with MLOps pipeline](https://github.com/shkroyas/AI-assistant)** — Fusemachines fellowship (W15–W17)
- Evaluation-first: 23 configurations tracked in MLflow against a fixed golden set; golden-set truth rose from 44% to 100%
- Evidently LLM-judge gates, an Airflow nightly regression DAG and Docker-based CI/CD

### ☁️ Cloud & DevOps

**[Pacman AI — deployed on AWS](https://github.com/shkroyas/Pacman-Game)**
- 31 AWS resources in Terraform (EC2, ECR, IAM, SSM, CloudWatch), with S3 remote state and DynamoDB locking
- GitHub Actions: tests → Docker build → ECR → SSH-free deploy via SSM, with health-check rollback
- CloudWatch alarms, a Synthetics canary every 5 minutes and SNS alerts

### 🔐 AI & security

**[BankSentinel AI](https://github.com/shkroyas/DeerHack-Project)** — 🏆 Overall Winner, Global IME AI/ML Hackathon 2026 (Team EigenThreat)
Five-agent intrusion detection for banking networks, trained on 1M+ network flows (CTU-13, CICIDS-2017). Regime-aware Isolation Forests, a BiLSTM behavior model and Bayesian fusion into one risk score; 0.99% validation false-positive rate.

**[SmartKagazPatra](https://github.com/shkroyas/SmartKagazPatra)** — full-page OCR for handwritten Nepali on 1,456 collected documents (14.9% CER), plus BERTopic topic modelling.

**[CyberTrack](https://github.com/Ankit0581206/Cyber-Track)** — team project: cybercrime reporting platform; RoBERTa classification of 114K complaints across 10 categories.

### 🧰 Tools I've used in these projects

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)

### 🏅 Recognition & learning

- 🏆 Overall Winner — Global IME AI/ML Hackathon 2026 ([announcement](https://www.linkedin.com/posts/royas-shakya_participating-in-the-second-edition-of-global-activity-7482410995596959744-u8Lp))
- 🥈 First Runner-Up — Asian Hack 2025 (Mentor Matrix, team of four)
- ☁️ **AWS Certified Solutions Architect – Associate** · AWS Certified Cloud Practitioner (Sep 2026)
- ☁️ [AWS Academy Graduate – Cloud Foundations](https://www.credly.com/go/gVHQhSYL) · AWS Fellowship Cohort 2.0 (AWS Cloud Club TU)
- 📚 In progress: DataCamp Data Engineer Associate
- Top 60 Performer — Leapfrog 60 Days Challenge, 2025 and 2026
