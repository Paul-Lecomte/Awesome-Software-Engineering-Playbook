# Learning Roadmaps

Fifteen structured roadmaps that sequence this repository's categories into complete learning journeys. Each roadmap lists prerequisites, phases with milestones, and relative links into the category READMEs that hold the resources.

## Contents

- [How to Use These Roadmaps](#how-to-use-these-roadmaps)
- [1. Complete CS Foundations](#1-complete-cs-foundations)
- [2. Backend Engineer](#2-backend-engineer)
- [3. Frontend Engineer](#3-frontend-engineer)
- [4. Full-Stack Engineer](#4-full-stack-engineer)
- [5. Mobile Engineer](#5-mobile-engineer)
- [6. DevOps / Platform Engineer](#6-devops--platform-engineer)
- [7. Cloud Architect](#7-cloud-architect)
- [8. Machine Learning Engineer](#8-machine-learning-engineer)
- [9. AI / LLM Engineer](#9-ai--llm-engineer)
- [10. Data Engineer](#10-data-engineer)
- [11. Cybersecurity Engineer](#11-cybersecurity-engineer)
- [12. Systems Programmer](#12-systems-programmer)
- [13. QA / Test Engineer](#13-qa--test-engineer)
- [14. Engineering Manager Track](#14-engineering-manager-track)
- [15. Interview Crash Course (12 Weeks)](#15-interview-crash-course-12-weeks)
- [Cross-Cutting Habits](#cross-cutting-habits)

## How to Use These Roadmaps

- Pick the roadmap closest to your target role; merge two if your goal spans domains.
- Work the phases in order — each phase assumes the previous one's milestone is met.
- Every phase links to the category README containing the actual resources, books, and courses.
- Budget 5–10 hours/week per roadmap; these are multi-month plans, not weekend sprints.

---
- [Developer Roadmap (GitHub)](https://github.com/kamranahmedse/developer-roadmap) — Community-driven visualization of developer career paths. *(GitHub · Beginner · Free)*
- [roadmap.sh](https://roadmap.sh/) — Interactive roadmaps for developer learning paths. *(Tools · Beginner · Free)*

## 1. Complete CS Foundations

**Target:** self-taught developers closing the formal-CS gap. **Prerequisites:** basic programming in any language.

| Phase | Focus | Milestone | Resources |
|-------|-------|-----------|-----------|
| 1 | Programming & math maturity | Solve 50 easy problems in one language | [03-programming-languages](../03-programming-languages/README.md), [19-mathematics-statistics](../19-mathematics-statistics/README.md) |
| 2 | Architecture & algorithms | Implement a sorting + searching suite from scratch | [01-computer-science-fundamentals](../01-computer-science-fundamentals/README.md), [02-data-structures-algorithms](../02-data-structures-algorithms/README.md) |
| 3 | Systems | Explain how code runs, from transistor to process | [08-operating-systems-linux](../08-operating-systems-linux/README.md), [09-computer-networking](../09-computer-networking/README.md) |
| 4 | Data | Design and query a relational schema; understand indexes | [07-databases-storage](../07-databases-storage/README.md) |

## 2. Backend Engineer

**Prerequisites:** one programming language (see [03](../03-programming-languages/README.md)).

1. **Language mastery** — pick Go, Java, Python, or Node; complete an official tutorial → milestone: build a CRUD CLI. ([03](../03-programming-languages/README.md))
2. **Data layer** — SQL deeply + one NoSQL store → milestone: normalize a schema, write window-function queries. ([07](../07-databases-storage/README.md))
3. **APIs & engineering practice** — REST design, tests, code review → milestone: published API with 80%+ coverage. ([04](../04-software-engineering/README.md), [16](../16-testing-software-quality/README.md), [17](../17-git-developer-tools/README.md))
4. **Distribution & scale** — caching, queues, microservice trade-offs → milestone: design doc for a URL shortener at 10k RPS. ([05](../05-system-design/README.md), [06](../06-software-architecture/README.md))
5. **Operations** — containers, CI/CD, observability → milestone: deploy your API with health checks and dashboards. ([14](../14-devops-cloud-infrastructure/README.md))

## 3. Frontend Engineer

**Prerequisites:** none.

1. **HTML/CSS fundamentals** — Flexbox, Grid, responsive design → milestone: pixel-accurate landing page clone. ([10](../10-web-development/README.md))
2. **JavaScript depth** — javascript.info fully; DOM, events, async → milestone: interactive dashboard with vanilla JS. ([10](../10-web-development/README.md), [03](../03-programming-languages/README.md))
3. **Framework** — React via react.dev + TypeScript → milestone: multi-page app with routing and state. ([10](../10-web-development/README.md))
4. **Quality & performance** — testing, Core Web Vitals, accessibility → milestone: Lighthouse 95+ scores. ([10](../10-web-development/README.md), [16](../16-testing-software-quality/README.md))

## 4. Full-Stack Engineer

Merge roadmaps 2 and 3, then add: **Phase 5** — end-to-end ownership: auth, payments, deployment, monitoring. Milestone: shipped SaaS MVP with real users. ([10](../10-web-development/README.md), [05](../05-system-design/README.md), [14](../14-devops-cloud-infrastructure/README.md))

## 5. Mobile Engineer

**Prerequisites:** programming basics.

1. Choose native track: Kotlin ([11](../11-mobile-development/README.md)) or Swift ([11](../11-mobile-development/README.md)) → milestone: Todo app with persistence.
2. Platform design systems: Material 3 or HIG → milestone: app passing store review guidelines.
3. Cross-platform evaluation: Flutter or React Native + Expo → milestone: one codebase, two stores. ([11](../11-mobile-development/README.md))
4. Release automation: Fastlane, store consoles, Firebase → milestone: automated release pipeline. ([11](../11-mobile-development/README.md), [14](../14-devops-cloud-infrastructure/README.md))

## 6. DevOps / Platform Engineer

**Prerequisites:** Linux comfort ([08](../08-operating-systems-linux/README.md)) + one language.

1. **Linux & networking** — shell, systemd, DNS, TLS → milestone: harden and administer a VPS. ([08](../08-operating-systems-linux/README.md), [09](../09-computer-networking/README.md))
2. **Containers & orchestration** — Docker, Kubernetes, Helm → milestone: deploy HA app on a self-managed cluster. ([14](../14-devops-cloud-infrastructure/README.md))
3. **IaC & CI/CD** — Terraform, GitHub Actions, GitOps → milestone: recreate all infrastructure from code. ([14](../14-devops-cloud-infrastructure/README.md))
4. **Observability** — Prometheus, Grafana, OpenTelemetry → milestone: SLOs with alerting on a production-like system. ([14](../14-devops-cloud-infrastructure/README.md))
5. **Security** — secrets management, least privilege, scanning → milestone: Trivy + secrets scan clean pipeline. ([15](../15-cybersecurity/README.md))

## 7. Cloud Architect

**Prerequisites:** roadmap 6 phases 1–3.

1. One cloud deeply (AWS Well-Architected or Azure) → milestone: three-tier architecture deployed via IaC. ([14](../14-devops-cloud-infrastructure/README.md))
2. Architecture patterns — microservices, event-driven, hexagonal → milestone: migration plan monolith→services. ([06](../06-software-architecture/README.md))
3. Scale & resilience — caching, replication, failure domains → milestone: chaos-test a deployed system. ([05](../05-system-design/README.md))
4. Cost & governance → milestone: cost-optimized reference architecture doc. ([14](../14-devops-cloud-infrastructure/README.md))

## 8. Machine Learning Engineer

**Prerequisites:** [19-mathematics-statistics](../19-mathematics-statistics/README.md) phases 1–2 + Python.

1. **Math & Python for ML** — linear algebra, probability, pandas/numpy → milestone: EDA notebook on a real dataset. ([19](../19-mathematics-statistics/README.md))
2. **Classical ML** — scikit-learn, feature engineering, evaluation → milestone: end-to-end model with honest validation. ([12](../12-artificial-intelligence-machine-learning/README.md))
3. **Deep learning** — CS231n/d2l.ai, PyTorch → milestone: train and fine-tune a CNN/transformer. ([12](../12-artificial-intelligence-machine-learning/README.md))
4. **MLOps** — MLflow, deployment, monitoring → milestone: model served behind an API with drift checks. ([12](../12-artificial-intelligence-machine-learning/README.md), [14](../14-devops-cloud-infrastructure/README.md))

## 9. AI / LLM Engineer

**Prerequisites:** roadmap 8 phases 1–3.

1. **Transformer internals** — Karpathy Zero to Hero, Illustrated Transformer → milestone: implement a mini-GPT. ([13](../13-generative-ai-agentic-systems/README.md))
2. **Prompting & RAG** — DAIR guide, LlamaIndex, vector DBs → milestone: production-quality RAG app with citations. ([13](../13-generative-ai-agentic-systems/README.md))
3. **Agents & tools** — LangChain/CrewAI, MCP, Anthropic's Building Effective Agents → milestone: multi-tool agent with evaluation harness. ([13](../13-generative-ai-agentic-systems/README.md))
4. **Fine-tuning & serving** — PEFT/LoRA, Ollama/llama.cpp, evals (RAGAS, HELM) → milestone: fine-tuned local model beating a prompt-only baseline. ([13](../13-generative-ai-agentic-systems/README.md))

## 10. Data Engineer

**Prerequisites:** SQL + Python.

1. **SQL mastery** — window functions, query plans, indexing → milestone: optimize a slow production-like schema. ([07](../07-databases-storage/README.md))
2. **Pipelines & orchestration** — batch/stream concepts, Airflow-class tools → milestone: idempotent ETL with retries. ([06](../06-software-architecture/README.md))
3. **Storage & warehouses** — columnar stores, object storage, formats → milestone: analytics warehouse with modeled facts/dims. ([07](../07-databases-storage/README.md))
4. **Reliability** — data contracts, testing, lineage → milestone: pipeline with schema tests and alerting. ([16](../16-testing-software-quality/README.md))

## 11. Cybersecurity Engineer

**Prerequisites:** [09](../09-computer-networking/README.md) + [08](../08-operating-systems-linux/README.md) basics.

1. **Web security** — OWASP Top 10, PortSwigger Academy → milestone: find and fix XSS/SQLi in Juice Shop. ([15](../15-cybersecurity/README.md))
2. **Practice platforms** — TryHackMe paths, picoCTF, Hack The Box → milestone: first flagged machine/CTF solve. ([15](../15-cybersecurity/README.md))
3. **Cryptography** — CryptoHack, Crypto 101 → milestone: implement JWT auth correctly from scratch. ([15](../15-cybersecurity/README.md), [19](../19-mathematics-statistics/README.md))
4. **Defensive engineering** — secure SDLC, scanning, standards → milestone: security checklist integrated into CI. ([15](../15-cybersecurity/README.md), [04](../04-software-engineering/README.md))

## 12. Systems Programmer

**Prerequisites:** C + [01](../01-computer-science-fundamentals/README.md).

1. **Memory & architecture** — CS:APP, pointers, cache behavior → milestone: write a malloc and a cache simulator. ([01](../01-computer-science-fundamentals/README.md))
2. **OS internals** — OSTEP + MIT 6.S081 xv6 labs → milestone: implement a scheduler or filesystem lab. ([08](../08-operating-systems-linux/README.md))
3. **Systems programming** — TLPI, sockets, concurrency → milestone: multi-threaded HTTP server. ([08](../08-operating-systems-linux/README.md), [09](../09-computer-networking/README.md))
4. **Compilers (optional capstone)** — Crafting Interpreters → milestone: working tree-walk interpreter. ([01](../01-computer-science-fundamentals/README.md))

## 13. QA / Test Engineer

**Prerequisites:** one language + [17](../17-git-developer-tools/README.md).

1. **Testing fundamentals** — pyramid, TDD, test doubles → milestone: refactor legacy code under a safety net. ([16](../16-testing-software-quality/README.md), [04](../04-software-engineering/README.md))
2. **Automation** — pytest/JUnit + Playwright/Cypress → milestone: E2E suite for a real web app. ([16](../16-testing-software-quality/README.md), [10](../10-web-development/README.md))
3. **Advanced practices** — property-based testing, fuzzing, contract tests → milestone: contract tests between two services. ([16](../16-testing-software-quality/README.md))
4. **Quality metrics** — coverage, DORA, SonarQube → milestone: quality dashboard for a team repo. ([16](../16-testing-software-quality/README.md))

## 14. Engineering Manager Track

**Prerequisites:** 3+ years IC experience.

1. **Craft retention** — stay current via [04](../04-software-engineering/README.md) and code review practice.
2. **Delivery & flow** — DORA metrics, CI/CD, incident management → milestone: run a blameless postmortem. ([14](../14-devops-cloud-infrastructure/README.md), [16](../16-testing-software-quality/README.md))
3. **Architecture leadership** — ADRs, trade-off facilitation → milestone: lead a design review end-to-end. ([06](../06-software-architecture/README.md))
4. **People** — hiring loops ([18](../18-engineering-interviews/README.md)), coaching, performance conversations.

## 15. Interview Crash Course (12 Weeks)

**Prerequisites:** basic programming fluency.

- **Weeks 1–4:** Data structures & Big-O daily — [02](../02-data-structures-algorithms/README.md); start the Coding Interview University plan.
- **Weeks 5–8:** NeetCode 150 / Blind 75 grind with pattern grouping — [18](../18-engineering-interviews/README.md); 2 problems/day, spaced repetition.
- **Weeks 9–10:** System design fundamentals — System Design Primer + Alex Xu with junfanz1 free notes — [05](../05-system-design/README.md), [18](../18-engineering-interviews/README.md).
- **Weeks 11–12:** Mock interviews, behavioral STAR stories, then apply.
- **Milestone:** 150+ problems solved, 10 system designs written, 3 mocks completed.

## Cross-Cutting Habits

- **Version control always:** every roadmap assumes Git fluency from [17](../17-git-developer-tools/README.md).
- **Write to learn:** keep notes in a public repo — it doubles as portfolio evidence.
- **Ship something per phase:** tutorials teach, projects certify.
- **Re-read quarterly:** the categories interlock; revisiting [01](../01-computer-science-fundamentals/README.md) after [05](../05-system-design/README.md) compounds understanding.
- [Every Programmer Should Know](https://github.com/mtdvio/every-programmer-should-know) — Comprehensive list of things every programmer should learn. *(GitHub · Intermediate · Free)*
