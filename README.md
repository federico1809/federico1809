### Federico Ceballos Torres
**AI Engineer | LLM & RAG Systems · Data & ML Engineering**

Python · LLMs · RAG · SQL · AWS · MLOps

I build production AI systems with a focus on evaluation, validation, and reliability. My background combines 5+ years in QA Engineering within Agile teams, which shaped a systems mindset (test what you ship, measure it, monitor it once it's live), with a Political Science degree that strengthened my research and quantitative reasoning.

Currently **Data Engineer & AI/LLM Engineer at PhysaFlow**, a climate-tech AI startup optimizing data centers in real time using biomimicry and edge-native AI. PhysaFlow is part of the Harvard Alumni Entrepreneurs Accelerator (2026 cohort) and is benchmarking against NERSC telemetry at Lawrence Berkeley National Lab.

- **LLM & RAG engineering**: built and operate the production RAG pipeline — document extraction, semantic chunking, SBERT embeddings, pgvector integration, MMR-based retrieval, and automated evaluation with RAGAS. Migrated the retrieval layer from ChromaDB to pgvector, re-ingesting 120K+ chunks across 19 tenants, with LLM inference on AWS Bedrock (Llama 3.1 8B).
- **Agentic systems**: work on the platform's multi-agent layer, where specialized agents propose recommendations and an independent supervision layer can veto them.
- **Reliability & MLOps**: responsible for the AWS environment, scaled from 20 to 30 production tenants — EC2 fleet across us-east-1/us-east-2, Docker deploy pipelines, CI/CD with GitHub Actions self-hosted runners, Airflow, and Prometheus/Grafana observability as code, plus PSI/KS drift monitoring. Diagnosed and resolved critical production incidents, including a compromised AWS credential rotated across 6 services in 2 regions and a full GitHub org migration re-registering 3 CI/CD runners.

Also a Teaching Assistant and project evaluator at Henry's bootcamps, supporting students through SQL, databases, and EDA, and reviewing capstone projects in Full Stack and AI Engineering (LLM apps with evals, guardrails, and observability).

### Featured Projects

**🛒 Insight Commerce — Next-Basket RecSys · Deployed on AWS**
Production-grade recommendation system built on the Instacart dataset (~2M transactions).
- LightGBM model with Optuna tuning: F1 0.42 · AUC-ROC 0.82 · +296% uplift vs. popularity baseline.
- REST API deployed on AWS ECS Fargate · Streamlit app · MLflow experiment tracking.
- CI/CD via GitHub Actions · automated drift monitoring (PSI/KS) with auto-retraining.
- Dual inference logic with cold-start fallback for full service availability.
- SonarCloud A ratings across all quality gates (84.6% coverage).
- **Tech:** Python · LightGBM · FastAPI · Streamlit · MLflow · Docker · AWS · PostgreSQL

**💳 Credit Risk Modeling — $17.5M Business Impact Optimization**
End-to-end ML system for loan default prediction.
- EDA, feature engineering, and model development with XGBoost.
- Threshold optimization framed as a business cost minimization problem (threshold 0.228).
- Probability calibration via Isotonic Regression — reduced ECL estimation error from 133% (baseline) to 2.6% (optimized).
- SHAP explainability, Optuna tuning, and Docker-based reproducibility.
- Projected 39.1% cost reduction ($17.5M).
- **Tech:** Python · XGBoost · SHAP · Optuna · Docker · scikit-learn

**🏆 World Cup 2026 Predictor — XGBoost + Monte Carlo Simulation**
End-to-end ML pipeline for tournament outcome prediction.
- XGBoost model trained on 93 features built from 150 years of international football.
- Features include: Elo ratings recalculated from 1872, form windows (5/10/20 matches), H2H with temporal decay, transitive H2H encoding, squad market value, rest days, and tournament importance tiers.
- 10,000 Monte Carlo simulations of the full 48-team bracket (~10 min, optimized from ~100 min via batch precomputation of all 2,256 team permutations).
- Live interactive Streamlit dashboard with symmetric neutral-ground predictions.
- Pre-match predictions committed before kick-off as portfolio proof of concept.
- **Tech:** Python · XGBoost · Monte Carlo · Streamlit · pandas · scikit-learn

### Tech Stack

**AI & LLMs:** RAG · LangChain · pgvector · ChromaDB · SBERT · RAGAS (LLM evaluation) · AWS Bedrock (Llama 3.1 8B) · OpenAI API · Prompt Engineering · MMR retrieval

**MLOps & Deployment:** Docker · GitHub Actions (CI/CD) · Airflow · FastAPI · Streamlit · MLflow · Prometheus/Grafana · Drift Monitoring (PSI/KS) · AWS EC2 · ECS Fargate · S3 · RDS · Bedrock

**Languages & Data:** Python · SQL · PostgreSQL · Pandas · NumPy · Jupyter Notebook · Excel · Power BI · Tableau

**Machine Learning:** scikit-learn · LightGBM · XGBoost · CatBoost · Optuna · SHAP · Feature Engineering · Model Validation

**Engineering & Quality:** Git · Linux · pytest · Zephyr · Agile/Scrum · Jira · Reproducible Pipelines

### Contact

**LinkedIn:** linkedin.com/in/federico-ceballos-torres
**Email:** federico.ct@gmail.com

If you're reviewing my profile for an AI Engineer, LLM/RAG, Data/ML Engineering, MLOps, or DevOps role, my resume is available on LinkedIn.
