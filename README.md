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

An agentic template-filling app: upload a Word, Excel or PDF template plus the files that hold the answers (photos, scans, PDFs, emails, spreadsheets), and HeyWrite fills in the template, checks every answer, and shows the exact quote it came from. Answers that cannot be proven stay blank instead of being guessed.

**Features**
- **Agentic row filling:** A **LangGraph** agent runs a think → use tools → check loop for each row (up to four rows in parallel), choosing between file search, web search, opening pages, law lookups, central-bank exchange rates and a calculator, within bounded steps and retries
- **Code-enforced verification:** Code checks that every quote exists in the source text and that every figure and date appears in its quotes or a recomputed calculation; a second model call judges whether the quote supports the answer, and a third looks for files that disagree
- **Conflict handling:** Amounts and dates are cross-checked across files; when two sources disagree, the user decides and dependent totals follow
- **Web evidence rules:** A web answer counts as verified only from an official source or two independent sites; pages are fetched server-side, so search summaries are never accepted as proof
- **Format-preserving output:** Writes reviewed answers back into the original template: Word and Excel keep their formatting and formulas; PDF forms keep their pages, with fillable fields left editable and answers written into the blanks of PDFs without fields; for photos, the source line is outlined on the image
- **Hybrid retrieval & OCR:** In-memory semantic search (OpenAI embeddings) + BM25 over numbered passages; RapidOCR on the server for photos and scans
- **Guardrails:** Personal data blocked from web queries, files and pages treated as data rather than instructions, restricted browsing that never reaches the server's own network, and per-visitor and daily caps
- **Evaluation:** Six hand-labelled cases (Danish rental contracts, multi-currency trips, receipts in photos): the full product got 93/98 values right with **0 wrong answers shown**, vs 62/98 and 8 wrong answers for a single-prompt baseline
- **Privacy & accounts:** Uploaded source files are never stored; optional Supabase sign-in to save forms, protected by PostgreSQL row-level security
- **Observability & CI/CD:** Langfuse tracing of steps, latency and tokens (never file text); GitHub Actions runs tests and Supabase migrations, then deploys Docker images to Azure Container Apps via OIDC; frontend on Vercel

**Tech:** React, TypeScript, Python, FastAPI, LangGraph, Langfuse, DeepSeek API, OpenAI Embeddings, BM25, RapidOCR, PDFium, python-docx, openpyxl, pdfplumber, pypdf, ReportLab, Supabase (Auth, PostgreSQL, RLS), Docker, GitHub Actions, OIDC, Azure Container Apps, Vercel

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

#### 👻 My Little Ghost — Anonymous Social Platform  
🔗 https://github.com/bowl1/social-chat-app  
🌐 https://social-chat-dk.vercel.app  
Figma: https://github.com/bowl1/Figma-Portfolio  (user case interview, UI design and mini component library)

- React **anonymous social sharing platform** , developing from user interview -> product requirement-> logo design -> UI design-> usability testing -> code implementing. 
- Supports text and media posts with **per-group aliases**, preserving user privacy.
- Implemented authentication, media uploads, and scalable feed interactions.

**Tech:** React, Tanstack Query, Zustand, TypeScript, Next.js, PostgreSQL, Prisma, Firebase Auth, Vercel, Figma, HTML,CSS, Styled component

---

#### 📄 AskMyDocs — Verified PDF Question Answering (RAG)

🔗 [GitHub](https://github.com/bowl1/AskMyDocs-AI-app)  
🌐 [Live Demo](https://askmydocument.vercel.app)

A retrieval-augmented Q&A app that answers questions about uploaded PDFs and shows the exact sentence behind each answer. The model drafts the answer as separate claims, a second model call checks each claim against the PDF, and code verifies citations, quotes and numbers. Only claims that pass are shown.

- **Hybrid retrieval:** Local E5 embeddings in Chroma fused with BM25 and widened with neighbouring text; one bounded follow-up search when part of a question is unanswered
- **Claim-level verification:** Every claim links to its source page with the supporting text highlighted; questions the documents cannot answer are refused
- **Robust PDF ingestion:** PDFium text extraction, bordered tables stored as separate chunks via pdfplumber, and Tesseract OCR for scanned pages (English, Danish, Chinese)
- **Guardrails:** Question screening, removal of instruction-like text from documents, masking of emails, phone, card and IBAN numbers before model calls, and daily cost caps
- **Streaming UX:** Server-sent events stream checked claims with progress and a stop button; cited whole-document summaries, follow-up question rewriting, and anonymous session isolation
- **Evaluation:** 40-question benchmark on real PDFs: page recall@4 0.85, citation precision 0.93 / recall 0.94, 4/4 correct refusals with 0 false refusals, 36/36 faithfulness by LLM-as-a-Judge, and 16/16 attack and privacy cases passed
- **Testing & delivery:** pytest, Playwright browser tests and container smoke tests in GitHub Actions; Dockerized backend on AWS EC2 behind nginx, frontend on Vercel

**Tech:** Python, FastAPI, LangChain, RAG, Chroma, BM25, HuggingFace Embeddings (intfloat/e5-small-v2), DeepSeek API, PDFium, pdfplumber, Tesseract OCR, server-sent events, SQLite, React, TypeScript, Vite, Tailwind CSS, Playwright, Docker, nginx, GitHub Actions, AWS EC2, Vercel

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

### Mobile App:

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

