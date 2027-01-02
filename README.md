# 👋 Hi, I’m Bowen Li

🧬 Carbon-based creature shipping bugs

📍 Copenhagen, Denmark  

📫 **Contact**  
Email: bowenivy0@gmail.com


## 🧩 Projects

---
### Full-stack & AI:

#### ✍️ HeyWrite — Turn Messy Files into a Finished, Checked Document

🔗 [GitHub](https://github.com/bowl1/Hey_write)  
🌐 [Live Demo](https://hey-write.vercel.app) (no account needed)

Upload a Word, Excel or PDF template plus the files that hold the answers (photos, scans, PDFs, emails, spreadsheets). HeyWrite's agent fills in the template, checks every answer, and shows the exact quote it came from. Answers it cannot prove stay blank instead of being guessed.

- **Agentic filling:** A **LangGraph** agent works row by row, choosing between file search, web search, law lookups, exchange rates and a calculator, within bounded steps
- **Code-enforced checks:** Quotes, figures and calculations are verified in code; further model calls judge whether each quote supports its answer and flag files that disagree, which the user then settles
- **Format-preserving output:** Answers are written back into the original Word, Excel or PDF file, keeping layout, formulas and form fields
- **Evaluation:** On six hand-labelled cases, 93/98 values correct with **0 wrong answers shown**, vs 62/98 and 8 wrong for a single-prompt baseline
- **Platform:** Hybrid retrieval (embeddings + BM25), RapidOCR, Langfuse tracing, Supabase Auth with row-level security; Docker on Azure Container Apps via GitHub Actions OIDC, frontend on Vercel

**Tech:** React, TypeScript, Python, FastAPI, LangGraph, Langfuse, DeepSeek API, OpenAI Embeddings, BM25, RapidOCR, python-docx, openpyxl, pypdf, Supabase (Auth, PostgreSQL, RLS), Docker, GitHub Actions, Azure Container Apps, Vercel

---

#### 👻 My Little Ghost — Anonymous Social Platform  
🔗 https://github.com/bowl1/social-chat-app  
🌐 https://social-chat-dk.vercel.app  
Figma: https://github.com/bowl1/Figma-Portfolio  (user case interview, UI design and mini component library)

- React **anonymous social sharing platform** , developing from user interview -> product requirement-> logo design -> UI design-> usability testing -> code implementing. 
- Supports text and media posts with **per-group aliases**, preserving user privacy.
- Implemented authentication, media uploads, and scalable feed interactions.

**Tech:** React, Tanstack Query, Zustand, TypeScript, Next.js, PostgreSQL, Prisma, Firebase Auth, Vercel, Figma, HTML,CSS, Styled component

---

#### 📞 Escape — Fake Incoming Call App &nbsp;![Android](https://img.shields.io/badge/Published_on-Google_Play-3DDC84?logo=google-play&logoColor=white)
🔗 https://github.com/bowl1/Escape_mobile_app  
📲 **Google Play:** https://play.google.com/store/apps/details?id=com.libowen.fakecall

A **published Android app** that generates convincing fake incoming calls to help users gracefully exit awkward situations. Tap once and your phone rings with a realistic ringtone, vibration, caller name — the works.

- One-tap call generation with random callers using relationship labels (Mom, Boss, etc.)
- Custom caller support — personalize name, number, and photo
- Scheduling — delay calls from seconds up to 8 hours, works even when the phone is asleep
- Lock-screen integration — calls appear as genuine incoming calls on the lock screen
- Contact management — save favorite fake callers with default selection

**Tech:** Kotlin, Jetpack Compose, Material Design 3, Hilt, Room, DataStore, AlarmManager, Foreground Service, Clean Architecture

---

#### 📄 AskMyDocs — Verified PDF Question Answering (RAG)

🔗 [GitHub](https://github.com/bowl1/AskMyDocs-AI-app)  
🌐 [Live Demo](https://askmydocument.vercel.app)

Ask questions about uploaded PDFs and see the exact sentence behind each answer. The model drafts the answer as separate claims, a second model call checks each claim against the PDF, and code verifies citations, quotes and numbers before anything is shown.

- **Retrieval:** Local E5 embeddings in Chroma fused with BM25, with one bounded follow-up search for unanswered parts
- **PDF ingestion:** PDFium text extraction, table chunks via pdfplumber, and Tesseract OCR for scanned pages
- **Guardrails & UX:** Prompt-injection screening, personal-data masking, daily cost caps, and streamed answers with highlighted sources
- **Evaluation:** On a 40-question benchmark: citation precision 0.93 / recall 0.94, 4/4 correct refusals, 16/16 attack and privacy cases passed
- **Delivery:** pytest and Playwright in GitHub Actions; Docker backend on AWS EC2 behind nginx, frontend on Vercel

**Tech:** Python, FastAPI, LangChain, RAG, Chroma, BM25, HuggingFace Embeddings (e5-small-v2), DeepSeek API, PDFium, Tesseract OCR, React, TypeScript, Tailwind CSS, Playwright, Docker, nginx, GitHub Actions, AWS EC2, Vercel

---

#### 🥗 FridgeOut — AI-Powered Recipe Mobile App &nbsp;![iOS](https://img.shields.io/badge/Published_on-App_Store-007AFF?logo=app-store&logoColor=white)

🔗 https://github.com/bowl1/Food-Mobile-App<br>
📲 **App Store:** https://apps.apple.com/us/app/fridgeout-recipe-wizard/id6821422636

A **published iOS app** that transforms fridge photos into personalized recipes to reduce food waste. Built with **React Native (Expo + TypeScript)** and a **Python/FastAPI** backend, integrating **OpenAI multimodal models, LangGraph, MCP, and Supabase**.

- **AI ingredient recognition** from fridge photos, with user review and editable inventory
- **Agentic recipe generation** using LangGraph, structured outputs, deterministic guardrails, LLM-as-a-Judge evaluation, and bounded retries
- **MCP-based tool integration** for authenticated access to user inventory and dietary preferences
- **Supabase Auth + PostgreSQL** with Row Level Security (RLS) for secure, user-specific data
- **Offline-aware favorites and inventory**, with per-account caching and offline deletions synchronized on foreground reconnection
- **AI-generated recipe images** with private storage and reuse; backend-verified subscriptions via RevenueCat and Apple in-app purchases
- **AI usage controls:** Backend-managed usage reservations, idempotency, and image leases to limit paid operations and reduce duplicate work
- **Testing & AI evaluation:** pytest, Node.js and SQL tests, TypeScript checks, custom offline evaluation pipelines for ingredient recognition and recipe quality, and regression testing
- **LLM observability:** Langfuse tracing for generation rounds, guardrail rejections, evaluation scores, and recipe selection outcomes during development
- **CI/CD & deployment:** Automated checks with GitHub Actions, FastAPI deployment on Render, and published on the Apple App Store

**Tech:** React Native, Expo, TypeScript, Python, FastAPI, OpenAI API, LangGraph, MCP, Supabase, PostgreSQL, RevenueCat, Langfuse, pytest, GitHub Actions, Render, Expo EAS

---

#### 🗂️ Ordkort — Danish Vocabulary Trainer

🔗 [GitHub](https://github.com/bowl1/ordkort)<br>
🌐 [Live App](https://learn-danish.bowen-dev.dk)

A Danish vocabulary trainer covering **515 verbs across six decks**, built with **C# / .NET 10, ASP.NET Core Minimal APIs, EF Core, PostgreSQL, and React**. Combines spaced repetition with transactional review updates and Azure infrastructure as code.

- **Vocabulary practice:** Searchable cards with Danish verb forms, English/Chinese meanings, examples, and usage notes; flip-card reviews with Again, Hard, Good, and Easy ratings
- **Spaced repetition:** Pure, testable SM-2 scheduler with due-card scheduling, daily review counts, and study streaks
- **Backend design:** Endpoint → service → EF Core layers, dependency injection, encapsulated card state, asynchronous database access, and atomic card/review-log updates
- **Testing:** xUnit, FakeTimeProvider, and PostgreSQL integration tests through Testcontainers cover scheduling, transactions, API validation, imports, and database permissions
- **Azure deployment:** React on Azure Static Web Apps, .NET API on App Service, and Azure PostgreSQL with managed identity and Microsoft Entra ID for password-free database access
- **Infrastructure & CI/CD:** Bicep, GitHub Actions OIDC deployments, and infrastructure PR what-if previews through a separate preview identity

**Tech:** C#, .NET 10, ASP.NET Core Minimal APIs, EF Core, Npgsql, PostgreSQL, React, TypeScript, Vite, xUnit, Testcontainers, Docker Compose, Azure Static Web Apps, Azure App Service, Managed Identity, Microsoft Entra ID, Bicep, GitHub Actions, OIDC

---

### ML & Data Engineering:

#### Behaviour-Aware Federated Wind Power Forecasting  
**Master’s Thesis Project**  
🔗 Strategy design and model training (Python, FL, LSTM): https://github.com/bowl1/Wind-and-AI

🔗 Published findings as a research paper: "A Behaviour-Aware Federated Forecasting Framework for Distributed Stand-Alone Wind Turbines" 
  https://arxiv.org/abs/2603.05263


🔗 Interface application: https://github.com/bowl1/Behaviour-Aware-Federated-Wind-Power-Forecasting-System-demo

- Built a **distributed wind power forecasting system** across **400+ independent wind turbines**.
- Data preprocessing and feature engineering 
- Designed a **behaviour-aware auto-split clustering strategy** to hierarchically group
  heterogeneous clients and privacy friendly.
- Trained **cluster-specific federated LSTM models** and evaluated metrics.
- Built a separate **React + Django demonstration app** with an interactive turbine map and 24-hour forecast charts, using synthetic turbine data, locations, and predictions

**Tech:** Python, PyTorch, Flower, Federated Learning, LSTM, Time-Series Forecasting, pandas, scikit-learn; **Demo:** Django, React, Vite, Leaflet, Chart.js, HDF5

---
#### Crypto Data Pipeline — Production-Style Lakehouse
🔗 https://github.com/bowl1/crypto-data-pipeline

A data engineering pipeline that ingests hourly BTC/ETH OHLCV candles from Binance and Coinbase on a daily schedule and transforms them into analysis-ready datasets using a modern lakehouse architecture.

- Designed a three-layer lakehouse architecture (Raw → Silver → Gold) on Databricks with Delta Tables and AWS S3
- Built Apache Airflow DAGs for orchestrated, scheduled ingestion from Binance and Coinbase APIs
- Implemented dbt transformation models for cross-source price reconciliation and business-ready aggregations
- Used checkpointed ingestion with a 48-hour overlap and incremental Delta MERGE for Gold marts; rebuilt the Silver staging layer each run
- Built automated data quality checks covering freshness, completeness, duplicates, and cross-source price differences, with daily health reports
- Containerised the full pipeline with Docker for reproducible local development

**Tech**: Python, Apache Airflow, dbt, Databricks, Delta Lake, AWS S3, Parquet, SQL, Docker

---

#### 📦 Olist E-commerce Analytics — Sales & Delivery Reporting Pipeline
🔗 https://github.com/bowl1/olist-ecommerce-analytics  
📊 [Interactive Power BI Report](https://app.powerbi.com/view?r=eyJrIjoiYThjNjY1MWMtMzcwYS00YmMyLTg5ZWYtODMwMzhhN2ViMTI0IiwidCI6IjFkNTUyY2EyLTQwMDAtNDc4OC1iOGMyLWM1ZDhmNTljNGQzNCIsImMiOjEwfQ%3D%3D&pageName=7798e14abb38e120a000) (no sign-in required)

An end-to-end analytics pipeline that turns raw order data from Olist, a Brazilian e-commerce platform, into tested, reconciled sales and delivery reporting. Validates **99,441 orders** and analyses the 7,269 placed in January 2018.

- **Dimensional modelling:** Built a star schema in Snowflake with dbt (4 dimensions, 2 fact tables), separating item-level sales from order-level delivery to prevent double counting
- **Reliable loading:** Python validates all five source tables before any write, then replaces them in a single transaction that rolls back on failure
- **Orchestration:** Dockerised Airflow DAG runs validation, loading, and the dbt build
- **Testing & reconciliation:** 33 dbt data tests, pytest coverage for pipeline logic, and 8 headline metrics reconciled between Snowflake and Power BI
- **Reporting & insights:** Power BI report with DAX measures covering product sales, seller performance, and regional logistics; found that the late-delivery rate rose from 3.8% for orders placed in the first half of the month to 7.4% in the second

**Tech:** Python, SQL, Snowflake, dbt, Apache Airflow, Docker, Power BI, DAX, pytest

---


### Cloud & Devops:

#### Wind Power Forecasting System
🔗 https://github.com/bowl1/short-time-wind-energy-forecasting-system  
📡 API Docs: http://13.60.68.102/docs  

An end-to-end wind power forecasting system for Scotland’s **Orkney Islands**, covering data preprocessing, model evaluation, experiment tracking, API serving, and cloud deployment. Serves a trained **Random Forest** model through FastAPI, with a separate local Kubernetes environment for scheduled forecasting and observability.

- **Data preparation & feature engineering:** Combined historical wind generation and weather data from InfluxDB, aligned hourly observations, handled missing values, and encoded wind direction and calendar features
- **Model training & evaluation:** Compared Linear Regression, Random Forest, and XGBoost using time-series cross-validation and MAE, MSE, and R²; tracked experiment parameters, metrics, model artifacts, and registered models with MLflow
- **Prediction API:** Built FastAPI endpoints for single-point and 24-hour predictions, with input validation, model availability checks, and interactive Swagger documentation
- **Cloud deployment & Terraform:** Containerized the API with Docker on AWS EC2; managed the instance, security group, and IAM roles with Terraform, with formatting, validation, and mock-provider tests in CI
- **Keyless CI/CD:** Automated application releases through GitHub Actions using AWS OIDC authentication and Systems Manager Run Command, without stored AWS access keys or SSH keys
- **Local Kubernetes & monitoring:** Added a minikube environment with Kustomize, health probes, and an hourly CronJob that fetches Open-Meteo forecasts for 24-hour batch prediction; used Prometheus and Grafana to monitor forecast freshness, model status, request rates, errors, and latency ([implementation branch](https://github.com/bowl1/short-time-wind-energy-forecasting-system/tree/feat/local-k8s-monitoring))

**Tech:** Python, FastAPI, Pydantic, pandas, NumPy, scikit-learn, Random Forest, XGBoost, MLflow, InfluxDB, Docker, AWS EC2, IAM, Systems Manager (SSM), Terraform, GitHub Actions, OIDC; **Local orchestration & monitoring:** Kubernetes (minikube), Prometheus, Grafana

---


### Java:

#### Search Engine with Different Index Structures  
🔗 https://github.com/bowl1/Search-Engine-with-different-index  

- Implemented a **mini search engine** using forward and inverted indexing.
- Indexed **25,000+ Wikipedia articles** and benchmarked query performance.

**Tech:** Java, SQLite, Indexing, JUnit testing, JMH benchmark, forward index, inverted index

---


