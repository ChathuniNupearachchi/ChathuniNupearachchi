<h1 align="center">Hi, I'm Chathuni Nupearachchi 👋</h1>

<p align="center">
  <b>Software Engineer building AI, ML &amp; agentic AI systems</b><br/>
  LLM agents · RAG · Machine learning · Python · Java &amp; Spring Boot<br/>
  BSc (Hons) IT – Software Engineering, SLIIT · Sri Lanka 🇱🇰
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/chathuni-nupearachchi-540053225/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://ieeexplore.ieee.org/document/11361537"><img src="https://img.shields.io/badge/IEEE-Published%20paper-00629B?style=for-the-badge&logo=ieee&logoColor=white" alt="IEEE paper"/></a>
</p>

---

## About me

- 🤖 I build **agentic AI systems** — tool-using LLM agents, RAG pipelines and multi-step workflows with LangGraph — designed so their answers can be traced and trusted
- 📊 I train and ship **machine learning models** — predictive maintenance, forecasting and churn prediction — and take them from notebook to API
- 🔬 **Research Assistant** at the University of Colombo School of Computing (UCSC), working on AI for education
- 📄 Co-author of an **IEEE ICAC 2025** paper on an ML-driven digital twin for wind turbines
- 💼 Former **Software Engineering Intern** at Zebra Technologies — Android/Java features, C++ debugging on Linux
- 🛠️ Strong software engineering foundation: microservices, REST APIs, Docker and CI/CD
- 🌱 Currently exploring MLOps and data engineering — MLflow, Kafka, Airflow

---

## What I work on

| 🤖 Agentic AI | 🧠 Machine learning | ⚙️ Engineering for AI |
|---|---|---|
| LLM agents with tool calling | Predictive maintenance &amp; anomaly detection | FastAPI / Flask model serving |
| LangGraph workflows &amp; state machines | Time-series forecasting | Microservices &amp; event streaming |
| RAG with hybrid vector + full-text search | Classification (XGBoost, Random Forest) | Docker, CI/CD, cloud deployment |
| Multi-provider LLM routing (LiteLLM) | Deep learning (LSTM) | Experiment tracking &amp; monitoring |

---

## Featured projects

### 🏛️ [GovAssist](https://github.com/ChathuniNupearachchi/GovAssist) — Agentic AI assistant for Sri Lankan government services
Turns a citizen's situation into a personalised, source-traced document checklist, fee and office for government services, starting with the Department of Immigration & Emigration.
- **LangGraph agent workflow:** each chat turn is classified, facts are recorded, follow-up questions are asked, and then the turn goes to a tool-using agent or to the resolver
- **Tool-using LLM agent** answers open questions only from what its read-only tools return (retrieval, fee lookup, office lookup)
- **Hybrid RAG** over scraped government pages and PDFs (pgvector + full-text search, local sentence-transformer embeddings)
- **Deterministic rules engine** works out each citizen's exact checklist and fees, so the LLM never invents a requirement
- **LiteLLM gateway** routes each AI job (classification, rephrasing, OCR fallback, the agent itself) to a configurable model across Claude, Gemini and Groq, with fallback

`Python` `LangGraph` `LiteLLM` `Claude API` `Gemini` `RAG` `pgvector` `sentence-transformers` `FastAPI` `Celery` `Redis` `React Native (Expo)`

### 🌬️ [Wind Turbine Digital Twin](https://github.com/ChathuniNupearachchi/Wind-turbine) — ML-driven predictive maintenance · [IEEE paper](https://ieeexplore.ieee.org/document/11361537)
Final-year research: real-time optimisation and maintenance of wind turbines using IoT data, machine learning and a 3D digital twin.
- **ML models** for weather-risk forecasting, power optimisation, noise analysis and failure prediction (XGBoost, Random Forest, Gradient Boosting, LSTM)
- Real-time sensor data streamed through an IoT gateway over **MQTT** into a Python inference backend
- Live dashboard with a **Three.js** 3D turbine model that reflects turbine state

`Python` `XGBoost` `LSTM` `scikit-learn` `Flask` `MQTT` `PostgreSQL` `TypeScript` `Three.js`

### 🛒 [Microservices E-Commerce System](https://github.com/ChathuniNupearachchi/Microservices-E-Commerce-System) — Cloud-native Spring Boot
- User, product, order and inventory services communicating over REST
- Containerised with Docker, CI/CD with GitHub Actions, deployed to Azure Container Apps with Terraform

`Java` `Spring Boot` `MongoDB` `PostgreSQL` `Docker` `GitHub Actions` `Terraform` `Azure`

### More projects
- 📉 [**Telecom Churn MLOps**](https://github.com/ChathuniNupearachchi/telecom-churn-mlops) *(in progress)*: an end-to-end churn prediction pipeline with MLflow tracking, FastAPI serving and Evidently drift monitoring
- 📈 [**Price Intelligence Platform**](https://github.com/ChathuniNupearachchi/price-intelligence): price forecasting with Prophet and percentile-based deal scoring over ~540K records in TimescaleDB
- 🏠 [**PropertyPulse**](https://github.com/ChathuniNupearachchi/PropertyPulse): a cross-platform real estate CRM built with .NET MAUI and ASP.NET Core, with offline sync

---

## Tech stack

**AI &amp; agentic AI**<br/>
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LiteLLM](https://img.shields.io/badge/LiteLLM-0F172A?style=flat)
![Claude API](https://img.shields.io/badge/Claude%20API-D97757?style=flat&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-pgvector-4169E1?style=flat&logo=postgresql&logoColor=white)
![Hugging Face](https://img.shields.io/badge/sentence--transformers-FFD21E?style=flat&logo=huggingface&logoColor=black)

**Machine learning &amp; data**<br/>
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat)
![LSTM](https://img.shields.io/badge/LSTM-Deep%20learning-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Prophet](https://img.shields.io/badge/Prophet-Forecasting-0668E1?style=flat)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)

**Backend &amp; frontend**<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/React%20Native%20(Expo)-000020?style=flat&logo=expo&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat&logo=mqtt&logoColor=white)

**Databases**<br/>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)

**DevOps &amp; cloud**<br/>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

## Experience

| Role | Organisation | When |
|---|---|---|
| Research Assistant (AI for education) | University of Colombo School of Computing | Oct 2026 – present |
| Software Engineering Intern | Zebra Technologies, Colombo | Jul 2024 – Jan 2025 |

## Education &amp; publication

- 🎓 **BSc (Hons) in Information Technology, Software Engineering**, SLIIT (2022 – 2026)
- 📄 *Real-Time Optimization and Maintenance of Wind Turbine Performance Using Digital Twin Technology*, IEEE ICAC 2025 · [Read on IEEE Xplore](https://ieeexplore.ieee.org/document/11361537)

---

<p align="center"><i>Thanks for stopping by. Feel free to explore the repos.</i></p>
