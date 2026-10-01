<h1>Hi, I'm Royas Shakya 👋</h1>

**Final-year Computer Engineering student @ Kathmandu University · Fusemachines AI Fellow 2026 · Kathmandu, Nepal 🇳🇵**

AWS Certified Cloud Practitioner, working toward CloudOps / DevOps roles. My recent projects focus on deploying and operating what I build: Terraform-managed AWS infrastructure, Docker containers behind Nginx, CI/CD with GitHub Actions, and monitoring with CloudWatch. Before this I worked mostly on AI/ML and security projects, and I still do; several of the projects below combine the two.

<a href="https://www.linkedin.com/in/royas-shakya/"><img src="https://img.shields.io/badge/LinkedIn-royas--shakya-0A66C2?style=flat&logo=linkedin&logoColor=white"/></a>
<a href="mailto:shkroyas@gmail.com"><img src="https://img.shields.io/badge/Email-shkroyas%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white"/></a>
<a href="https://royas.framer.website"><img src="https://img.shields.io/badge/Portfolio-royas.framer.website-111111?style=flat&logo=framer&logoColor=white"/></a>
<a href="https://x.com/shkroyas"><img src="https://img.shields.io/badge/X-@shkroyas-000000?style=flat&logo=x&logoColor=white"/></a>

---

### ☁️ Cloud & DevOps work

**[Pacman AI — deployed on AWS](https://github.com/shkroyas/Pacman-Game)**
A FastAPI app demonstrating A\* search and Alpha-Beta pruning, used as a vehicle for a full deployment setup:
- AWS infrastructure in Terraform (EC2, ECR, IAM instance role, SSM, CloudWatch, security groups), with S3 remote state and DynamoDB locking
- GitHub Actions pipeline: pytest + flake8 → Docker build tagged by commit SHA → push to ECR → deploy via SSM Run Command (no SSH access)
- Deploy script runs a health check after each release and rolls back to the last good image on failure
- CloudWatch logs and CPU alarm, a Synthetics canary hitting `/api/health` every 5 minutes, and SNS email alerts
- Nginx reverse proxy, an ECR lifecycle policy for untagged images, a recovery runbook, and a cost estimate (Nginx instead of an ALB for a single small instance)

**[AI Assistant with MLOps pipeline](https://github.com/shkroyas/AI-assistant)** — Fusemachines fellowship coursework (W15–W17), consolidated into one deployable system
- FastAPI service with a Streamlit dashboard; Qdrant for retrieval, Redis for response caching, MLflow for experiment tracking and prompt versions
- LLM routing through litellm with retries, fallback across hosted providers, and a local Ollama fallback
- Evaluation harness that scores agent traces, an Evidently-based regression judge, and a promotion gate that decides whether a new prompt version goes live
- Packaged with Docker Compose; Kubernetes manifests (Kustomize) and a Helm chart; scripts for running on k3s on EC2

**Self-Healing ETL Assistant** — Data Engineering Intern, Fusemachines (Aug 2026 – present, team project in progress)
- Assistant that turns architecture diagrams and schema evidence into verifier-gated Airflow/Pandas ETL pipelines, with drift detection, bounded repair and rollback
- My role: Diagram & Schema Understanding Lead; I also work on deployment with Docker, Kubernetes, Prometheus and Grafana

### 🔐 AI & security projects

**[BankSentinel AI](https://github.com/shkroyas/DeerHack-Project)** — 🏆 Overall Winner, Global IME AI/ML Hackathon 2026 (Team EigenThreat)
Five-agent intrusion detection system for banking networks: TLS fingerprinting (JA3/JA3S) for C2 detection, Isolation Forest on flow data, a PyTorch BiLSTM behavior model calibrated to Nepal's banking calendar, and Bayesian fusion into a single risk score to cut alert noise. SHAP explainability, MITRE ATT&CK mapping, a documented 0.99% validation false-positive rate, and a React SOC dashboard over WebSockets with a red-team simulator and SHA-256 hash-chained audit log.

**[SmartKagazPatra](https://github.com/shkroyas/SmartKagazPatra)** — OCR for handwritten Nepali documents (DAN / CRNN + CTC), with text detection and semantic analysis.

**[CyberTrack](https://github.com/Ankit0581206/Cyber-Track)** — Team project: React/Django cybercrime reporting platform with RoBERTa complaint classification and LLM-based urgency scoring.

**[Decent Chat](https://github.com/shkroyas/Project_DecentChat)** — Team semester project: React/Node chat app with a Flask API that flags offensive messages (logistic regression) and reports them by email.

### 🧰 Tools I've used in these projects

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)

### 🏅 Recognition & learning

- 🏆 Overall Winner — Global IME AI/ML Hackathon 2026 ([announcement](https://www.linkedin.com/posts/royas-shakya_participating-in-the-second-edition-of-global-activity-7482410995596959744-u8Lp))
- 🥈 First Runner-Up — Asian Hack 2025 (Mentor Matrix, team of four)
- ☁️ Top 60 Performer — Leapfrog 60 Days Challenge, 2025 and 2026
- ☁️ **AWS Certified Cloud Practitioner** (Sep 2026)
- ☁️ [AWS Academy Graduate – Cloud Foundations](https://www.credly.com/go/gVHQhSYL) · AWS Fellowship Cohort 2.0 (AWS Cloud Club TU)
- 📚 Currently studying for AWS Solutions Architect – Associate (SAA-C03)
