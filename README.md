# Visaruth Punnium (Meg)
### Senior Software Engineer | Cloud & AI Platform

Full-Stack and Cloud Engineer experienced in Python, TypeScript, Go, and AWS across 35+ repositories. Led cloud migration PoCs, security approvals, and enterprise AI tooling (coding agents, MCP E2E testing, and hybrid search). Skilled in serverless microservices, AWS ECS Fargate, Terraform, CI/CD, and team technical enablement. Bridging the gap between deep learning research and practical enterprise applications.

---

## 🚀 Skills

**Programming Languages:**
- Python, TypeScript, JavaScript, Go, Dart, HCL (Terraform), SQL, Bash, PHP, HTML/CSS

**Frameworks & Libraries:**
- **Backend:** FastAPI, Django, Node.js, Bun, gRPC, SQLAlchemy, Laravel, VS Code API
- **Frontend:** React, Preact, Vue.js, Tailwind CSS, Flutter
- **AI/ML Tooling:** FastMCP, Playwright, Appium, PyTorch, Hugging Face, Whisper

**Cloud & Databases:**
- AWS (Lambda, ECS Fargate, API Gateway, Bedrock, OpenSearch, DynamoDB, S3, DataSync, SQS, Cognito, KMS, NLB, WAF, IAM, SSO)
- Cloudflare (Zero Trust, Tunnel), Redis, PostgreSQL, SQLite

**DevOps & Security:**
- Terraform, Serverless, Docker, Nginx, GoCD, GitLab CI, Prometheus, Grafana, Loki, Datadog
- Authentik, WireGuard, Trivy, Twistlock, SonarQube, OSV-Scanner, Checkov, Bandit, Pytest

**AI & Machine Learning:**
- AI Coding Agents, MCP, RAG, Hybrid Vector Search, Ollama
- Deep Learning, NLP, Computer Vision, LLM Knowledge Distillation, Thai LLMs, 1-Bit LLMs

**Quantitative Research:**
- Neural Network Modeling, Signal Processing (Peak Detection), Clustering (DBSCAN, K-Means, Mean Shift), Parallel Processing, Code Optimization (Vectorization)

**Languages:**
- Thai (Native), English (Professional Working Proficiency — TOEIC: 700)

---

## 💼 Technical Experience

### **Full-Stack Developer (Cloud & AI Platform)** | Krungsri Auto (BAY Auto)
*Apr 2023 — Present*
- **Enterprise AI Coding Agent (Kaida):** Co-developed an internal AI coding tool for VS Code, CLI, and Desktop (TypeScript, React, Go/gRPC) adapted from Cline, adopted across the "Go by Krungsri Auto" engineering team as a compliant AWS Bedrock fallback when GitHub Copilot quotas run out; built Bedrock proxy routing, AWS SSO login, budget/quota tracking, local codebase search, hybrid Knowledge Base (RAG), Rich Artifacts UI, and custom Skills/Rules with no external logs.
- **Automated E2E Testing (MCP):** Built tester-report-mcp (Python, FastMCP, Playwright, Appium) with 20 tools for auto journey discovery, 0-token YAML CI playback, HTML reports (screenshots, WebM, JUnit), and security guards; created a FastAPI/Preact/Flutter chaos-testing demo app (23 presets) to benchmark AI agents.
- **AI Hybrid Search (Company First):** Led research, planning, and delivery of OpenSearch Core (AWS Lambda, OpenSearch Serverless, Amazon Bedrock Cohere v3) with Thai autocomplete and hybrid vector/text search; designed a 2-layer memory/DynamoDB embedding cache to reuse vectors for frequent search suggestions without repeated Bedrock calls — first team in the company to adopt OpenSearch.
- **Cloud & AWS Thailand Migration:** Initiated the Singapore-to-Thailand (ap-southeast-7) migration PoC and wrote team guides for a zero-downtime, path-based rollout across all services; designed multi-container AWS ECS Fargate (Nginx Ingress/Sidecar, FireLens/Datadog, Twistlock) behind dual TLS 1.3 NLBs for NDID Wallet (5 envs) and bff-ddocument OTP APIs.
- **Marketplace Microservices:** Built and maintained 12+ Python/AWS Lambda services and Flutter screens for "Go by Krungsri Auto" (1M+ downloads) and LINE OA (2C2P/mPAY orders, refunds, promos, PDF/image/QR, personalization ETL, LINE OAuth).
- **3rd-Party Used-Car Sync:** Built Cognito/DynamoDB partner access, used-car data pipelines, and cross-account S3 / AWS DataSync / SQS migration flows syncing listings from One2car, Car4sure, FlexiAuction, iPartner, Rodbaan, and ZM5.
- **IaC Leadership & DevSecOps:** Defined the Serverless-to-Terraform migration standard by building reusable Lambda deployment submodules, writing guides, and leading a full-day team training workshop; act as the team's main Terraform reviewer, managing 25+ modules (60+ DynamoDB tables, API Gateway, KMS, SQS, IAM) and GoCD pipelines (SonarQube, OSV-Scanner, Bandit, Checkov, Newman).
- Proof-of-concept for automatic speech recognition (ASR) using the Whisper model.

### **Python Developer** | Greenline Synergy (BDMS Subsidiary)
*May 2022 — Mar 2023*
- Maintained and improved a production Django CRM serving the nationwide BDMS hospital network.
- Built a Django messaging platform unifying LINE, Facebook Messenger, WhatsApp, and Telegram chats.
- Built secure REST APIs for chatbots and automated digitally signed PDF/A-3 document exports.
- Optimized database queries and wrote custom SQL scripts for business reports in JasperReports.

### **IT Systems & Internal Developer** | Tinyunit Co., Ltd.
*Aug 2017 — Jan 2022*
- Managed office IT infrastructure, Ubuntu servers, and containerized Odoo ERP on Docker.
- Designed and built custom Django web tools to automate daily business and team workflows.

### **Software Developer Intern** | Aniccom Co., Ltd.
*Jun 2017 — Aug 2017*
- Developed front-end with Vue.js and back-end with Laravel.
- Built mobile applications using React Native.

---

## 🛠️ Selected Personal Projects

### **Self-Hosted AI Cloud, Observability & Autonomous Agents**
*Aug 2026 — Present — Production-Grade Personal Infrastructure & DevSecOps Lab (megtraordinary.com)*
- **4-Node Private AI Cloud & Zero-Trust Edge:** Built and run a 4-node cluster (3× Tesla P100 48 GB server + 3 Raspberry Pis) hosting Ollama, Authentik SSO (OIDC/Forward Auth), Matrix/Element (E2EE), Plane, and OpenCloud behind Nginx TLS, Cloudflare Tunnels, WireGuard VPN, and AdGuard Home.
- **Monitoring, E2EE Element Alerts & DevSecOps:** Set up Prometheus (node, cAdvisor, NVIDIA GPU metrics), Grafana, and Loki/Promtail across all nodes; built a fail-open PAM SSH hook (matrix-nio) sending E2EE Element alerts with MAC/key checks and GeoIP, plus GitLab CI, Trivy scans, security audits, and AES-256 backups/restore.
- **Hermes Autonomous Agent & FastMCP Suite:** Connected an E2EE Matrix/Element AI agent to local Ollama and 6 custom FastMCP servers, including a Kanban orchestrator (BA to Dev to QA) for Plane and GitLab, plus a sandboxed SSE worker.

---

## 🎓 Education

- **Ph.D. in Computer Science** | Thammasat University (2024 — Present)
  - *Scholarship for Talented Graduate Students, Faculty of Science and Technology*
- **Master of Science in Computer Science** | Thammasat University (GPA 3.75) (2018 — 2023)
  - *Scholarship for Talented Graduate Students, Faculty of Science and Technology (2018–2020)*
- **Bachelor of Science in Computer Science** | Thammasat University (GPA 3.19) (2014 — 2018)

---

## 🔬 Academic Experience & Research

### **Ph.D. Research — 1.58-bit Thai LLM Distillation**
*May 2026 — Present — Faculty of Science and Technology, Thammasat University*
- Developed Last-Layer Representation Distillation with lossless weight folding across 8 open-weight models (Qwen2.5, LLaMA-3.2, Typhoon2, Gemma-2; 0.5B–3B) on a 3× Tesla P100 pipeline with a 42-panel Prometheus/Grafana hub.
- Recovered Thai perplexity by 4–7 orders of magnitude while keeping 100% ternary weights (exposing ~56% FP16 leakage in attention baselines), with statistically significant gains across 2,697 Thai benchmark items.

### **Research Assistant — Aircraft Noise Event Identification (EAANEI)**
*Jan 2026 — Sep 2026 — Co-authored and published in Applied Acoustics (Elsevier)*
- Built a parallel Python signal-processing and clustering pipeline (Butterworth filter, energy segmentation, DBSCAN/Mean Shift, ISO 10 dB checks) over 68.3M 10 Hz audio samples and 599K flight logs (VTBS and VTCT).
- Reached 0.8210 F1 with 19×–25× faster runtime, ranking #1 across a 12-method × 11-station strict 1-to-1 benchmark, with automated comparison plots and GeoPandas station maps.

### **Teaching Assistant** | Thammasat University
*2018 — 2025*
- Led coding labs, mentored students, and taught core CS topics across AI Fundamentals (2025), Data Structures & Algorithms (2024), Database Systems (2020), OOP (2019), and Basic Programming (2018–2019).

### **Thai Occupation Image Classification Using Deep Learning**
*2019 — 2023 — Published and presented at JCSSE 2022 (Master's Thesis Project)*
- Designed a deep learning model with a Grayscale Feature Extractor (GFE) to classify Thai occupations from uniform images.
- Built and labeled a 40,000-image Thai uniform dataset across 9 occupation classes.

---

## 🏆 Publications & Awards

- **Applied Acoustics (Elsevier Journal):** Co-authored "Data-driven aircraft noise event identification from continuous monitoring data: An unsupervised clustering approach" — Sep 2026
- **JCSSE 2022:** Presented "Classifying Thai Occupation from Images Using Deep Learning with Grayscale Feature Extractor" — Silpakorn University, Bangkok, Thailand — Jun 2022
- **PRAGMA 34:** Presented "Cloud Scheduler" in "AI in Data Connected Communities" — Akihabara, Tokyo, Japan — May 2018
- **ACM-ICPC 2016:** Ranked 6th (Central Zone 2) — Thailand Programming Contest; Participant — Asia Thailand National Programming Contest
- **Certifications:**
  - Flutter & Dart - The Complete Guide (Udemy)
  - GitLab CI: Pipelines, CI/CD and DevOps (Udemy)
  - Complete Guide to Elasticsearch (Udemy)
  - FastAPI - The Complete Course (Beginner + Advanced) (Udemy)
  - REST API Design, Development & Management (Udemy)
  - Blockchain & Smart Contract With Solidity (Udemy)
  - Optimize website for Google SEO (FutureSkill)

---

## 📫 Contact Me

- 🌐 [Portfolio](https://meg-visaruthp.web.app)
- 🐙 [GitHub](https://github.com/visaruth)
- 🔗 [LinkedIn](https://linkedin.com/in/visaruthp)
- 📧 [visaruth.p@gmail.com](mailto:visaruth.p@gmail.com)
