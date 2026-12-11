# Guilherme Machado
**Product & Fullstack engineer · Co-founder & CTO at Fikko**

I build products end to end. I talk to users, set pricing, and ship the code, data pipelines and ML behind each feature. Then I measure what changed.

I've been building software since 2017. I started with stochastic optimization at PSR and energy trading software at Statkraft. Now I'm building a fintech from zero.

📍 Rio de Janeiro, Brazil · 🌎 Open to remote roles in **fullstack and product or data engineering**

---
data
## Now: Fikko

Fikko is a fintech for shared personal and family finances. I co-founded it and own both the product and the full stack. The code is private, so it doesn't show up in the contribution graph here.

**Engineering**

- Django and PostgreSQL REST API, a Next.js / TypeScript frontend with a BFF, and background jobs on Celery and Redis.
- Payment and Open Finance integrations (Mercado Pago, TecnoSpeed) that receive webhooks, with idempotency in the integration layer.
- Database performance: removed N+1 queries, keyset (cursor) pagination, and connection pooling through PgBouncer.
- Financial fields encrypted at rest with AES-256-GCM and data keys.
- Importers that turn bank and credit card statements (XLSX, CSV, PDF, with OCR for scans) into transactions.
- Transaction categorization in production, plus an ML pipeline with temporal validation, probability calibration, champion/challenger promotion and drift checks.
- GitLab CI that picks the tests to run from the apps a change touches; deployment, monitoring and alerting on Railway, PostHog and Better Stack.

**Product & growth**

- Redesigned onboarding to get new users to value sooner. Completion went from **~7% to ~62%** of new sign-ups (before/after comparison in PostHog, early sample).
- Grew organic traffic from **3 sessions** in the first 30 days to **284 in October 2026**, mostly from SEO/GEO optimization.
- Defined the subscription plans and pricing, and run user interviews.

## Projects

| Project | What it is | Stack |
| --- | --- | --- |
| **[BatteryPlan](https://github.com/GuilhermePFM/BatteryPlan)** · [live](https://batteryplan.gmachado.dev) | Values a battery against Brazil's hourly spot price (PLD) in four submarkets, as a capacity contract and as a merchant asset. A serverless web app on AWS: a Go API on Lambda behind CloudFront, an SQS job queue with a dead-letter queue and a Go handler that fails and refunds the job, a Python MILP solver on Lambda (container image), DynamoDB, S3 and Cognito. All infrastructure in Terraform, deployed by GitHub Actions with OIDC. | Go · Python · TypeScript · Terraform · AWS |
| **[Simplex Benchmark](https://github.com/GuilhermePFM/Simplex)** | The two-phase revised simplex method, implemented from scratch in six languages and benchmarked on Netlib LP problems for solve time and peak memory. | Rust · Python · Julia · C++ · Go · TypeScript |

**Open source:** two merged pull requests to [mlflow-modal-deploy](https://github.com/debu-sinha/mlflow-modal-deploy), an MLflow deployment plugin for Modal: Proxy Auth Token support and MLflow schema type coercion, with tests.

## Before

**Statkraft Brazil · Senior Digitalisation Analyst → Head of Digitalisation** (2020–2025)
I joined as the first BI hire in Brazil, with no team and no data platform. I built the data platform, risk software and revenue-projection tools for energy trading, and integrated the ETRM with our risk engine through REST APIs and Azure Service Bus workers. Later I led a team of three and worked with the digitalisation and IT teams in Oslo.

**PSR · Power Systems Optimisation Modeller** (2017–2020)
I worked on R&D for SDDP, a stochastic optimization model used for power-system planning. I built its CI/CD pipeline with automated tests and model validation, used by engineers across three teams. I also developed models for energy-sector clients in Peru, Colombia and the US.

## Stack

- **Backend & product:** Python, Django, Go, TypeScript, Next.js, PostgreSQL
- **Infra:** AWS (Lambda, SQS, DynamoDB, S3, CloudFront, Cognito, IAM), Terraform, Docker, Redis, Celery, Azure, Railway, GitHub Actions, GitLab CI
- **Data & ML:** SQL, dbt, PySpark, pandas, scikit-learn, MLflow, Julia, Power BI
- **Product analytics:** PostHog, Metabase

## Education

- M.Sc. in Decision Support Methods, PUC-Rio
- Postgraduate specialization in Software Engineering, PUC-Rio
- Diplôme d'Ingénieur (Master's-level), CentraleSupélec, France
- B.Eng. in Electrical Engineering, UFRJ

---

🌐 [gmachado.dev](https://gmachado.dev) · 💼 [LinkedIn](https://www.linkedin.com/in/guilhermepereirafreiremachado/) · ✉️ gui@gmachado.dev

