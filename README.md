### Roman Romadin

Senior Backend Engineer · Go, Python · Payments, billing & distributed systems · Lisbon, Portugal

I build payment and billing systems in Go: idempotent processing, transactional outbox, sagas
and event-driven services on PostgreSQL, Kafka and Kubernetes.
Recently contributed to cutting billing incident MTTR from 6.5 hours to 38 minutes and
P99 latency of critical billing APIs by about 35%.

**What I care about:** money flows that survive failures, systems that are easy to operate,
and results that are measured.

#### Building in public: paytriage

[**paytriage**](https://github.com/romanitalian/paytriage) is a local assistant for payment support, in Go:
from a merchant's ticket to a cited diagnosis and a reply draft.

- Hybrid RAG on PostgreSQL + pgvector, with citations checked in code
- A diagnosis agent with read-only tools; card data and PII are redacted before any text reaches the model
- Runs on one laptop with local models (Ollama): no API keys, no data leaves the machine
- Measured, with the limits written down: 11 of 11 correct root causes on a small synthetic ticket set (playbooks
  were written knowing its failure modes), 14 of 17 turns right in conversations not used for tuning.
  [Results and limitations](https://github.com/romanitalian/paytriage#results)

#### More projects

| Project | What it shows |
|---|---|
| [durapay](https://github.com/romanitalian/durapay) | Reference payment pipeline on durable workflows in Go: resumes after a worker crash, idempotent charges, NATS events, OpenAPI + gRPC, observability |
| [shorty](https://github.com/romanitalian/shorty) | Serverless URL shortener in Go: AWS Lambda, DynamoDB, Redis, SQS, Terraform, OpenAPI |
| [osheet2xlsx](https://github.com/romanitalian/osheet2xlsx) | CLI converter from Synology Office sheets to Excel, with CI, CodeQL and security scanning |
| [GHOSTman](https://github.com/romanitalian/GHOSTman) | Desktop HTTP client in Go and Fyne that runs Postman collections |
| [img-generator](https://github.com/romanitalian/img-generator) | REST API in Go that renders images on the fly |

#### iOS apps

Nine apps published independently on the [App Store](https://apps.apple.com/pt/developer/roman-romadin/id1881348213). Five of them:

| App | What it does |
|---|---|
| [FlashCards1000](https://apps.apple.com/app/id6760964939) | Vocabulary cards for Portuguese, Spanish and English, A1 to B2, with FSRS spaced repetition |
| [Portuguese Verbs Master](https://apps.apple.com/app/id6759871080) | Portuguese verb tenses: short theory, conjugation tables and exercises on real sentences |
| [Accretion: Star Eater](https://apps.apple.com/app/id6831974640) | Physics game with gravity, a campaign, daily levels and generative music; no ads, works offline |
| [DailyLift](https://apps.apple.com/app/id6829446238) | Short daily quotes with a Home Screen widget and reminders, in 13 languages |
| [Clocker](https://apps.apple.com/app/id6762062284) | World clocks for up to 32 time zones on iPhone, iPad and Mac; no account, no cloud |

#### Writing

Articles in ITNEXT on [Medium](https://romanitalian.medium.com/), mostly Go internals and performance:

- [Structure size optimization in Go: alignment and padding](https://romanitalian.medium.com/structure-size-optimization-in-golang-alignment-padding-more-effective-memory-layout-linters-fffdcba27c61) (updated in 2026)
- [Redis vs etcd with Go](https://romanitalian.medium.com/redis-vs-etcd-with-golang-39e7325bc029)
- [WebAssembly with Go from scratch](https://romanitalian.medium.com/webassemply-with-golang-by-scratch-e05ec5230558)

#### Stack

Go · Python · PostgreSQL · pgvector · Kafka · NATS · RabbitMQ · Redis · ClickHouse · Kubernetes · AWS · GCP · OpenTelemetry · Ollama

#### Contact

[LinkedIn](https://www.linkedin.com/in/roman-romadin/) · [Medium](https://romanitalian.medium.com/)
