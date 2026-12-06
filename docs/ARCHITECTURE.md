# MindSense architecture (initial foundation)

## Product boundary
MindSense is a non-clinical wellbeing and reflection product. It does not diagnose, treat, or replace professional care. Model outputs are probabilistic signals, never facts about a person.

## Architecture decisions
- Start as a modular FastAPI application with clear domain boundaries; split deployable services only when independent scaling or isolation is justified.
- Use synchronous HTTP for interactive requests that need an immediate result.
- Use Kafka-compatible event streaming (Redpanda locally; Kafka-compatible brokers in deployment) for durable asynchronous work: journal-derived insights, background evaluation, and notifications.
- Persist transactional state in PostgreSQL. Use Redis only for ephemeral caching, rate limits, and coordination—not as the source of truth.
- Keep model inference behind versioned interfaces. Text, audio, fusion, and recommendation models must be independently versioned and evaluated.
- Agents are optional orchestration components with allow-listed tools, strict schemas, budgets, and human/user confirmation for consequential actions. They do not determine diagnoses or override deterministic safety policy.

## Event and privacy rules
- Never publish raw journal text, transcripts, audio, credentials, or direct identifiers to Kafka by default.
- Events carry opaque IDs, tenant/user-scoped references, schema version, and minimal processing metadata.
- Consumers must be idempotent. Use an outbox when database transactions begin emitting domain events.
- Define retention and deletion propagation for derived features, cached values, and event references.
- Encrypt data in transit and at rest; manage encryption keys outside source control.

## Initial event vocabulary
- `journal.entry.created.v1`
- `journal.entry.deleted.v1`
- `analysis.completed.v1`
- `recommendations.generated.v1`
- `user.consent.changed.v1`

## Model evaluation gates
No model becomes the default solely because it is large or popular. Compare text-only, audio-only, and fusion systems on held-out, speaker-disjoint data. Report macro-F1, per-class precision/recall, calibration, abstention, subgroup performance where ethically and statistically appropriate, latency, and memory. Recommendation quality requires separate relevance and safety evaluation.

## Deployment stages
1. Local development: Docker Compose, PostgreSQL, Redis, Redpanda.
2. Hackathon deployment: a small number of containers with managed durable storage where available.
3. Production hardening: secret manager, backups/restore drills, tracing, alerting, security review, deletion verification, load tests, and documented incident response.

## Explicit non-goals for the first milestone
- Kubernetes, service mesh, multi-agent swarm, and microservice-per-feature.
- Sending sensitive user content to third-party model APIs.
- Treating emotion labels as clinical assessments.
