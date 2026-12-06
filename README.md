# MindSense AI

MindSense is an independent, non-clinical wellbeing and reflection product. It helps people explore experiences through written and spoken reflection, transparent AI-assisted insights, and optional wellbeing activities. It is not a therapist, diagnostic system, treatment, or emergency service.

## Active development

The engineering foundation is on [`feat/production-foundation`](https://github.com/replyeshab/Mindsense-AI-Mental-Well-Being-App/tree/feat/production-foundation). The default `main` branch remains unchanged.

### Implemented in this foundation
- Premium React + TypeScript + Vite web interface.
- Overview, voice studio, journal, insights, and settings screens.
- Editable browser-based English speech transcription where supported.
- FastAPI scaffold with liveness and readiness probes.
- Local PostgreSQL, Redis, and Redpanda infrastructure definition.
- Architecture and privacy-boundary documentation.
- Initial CI workflow and frontend/backend container definitions.

### Not implemented yet
- Trained emotion-recognition models or multimodal fusion.
- Production speech recognition or acoustic emotion inference.
- Persistent journal/account data or authentication integration.
- Kafka event producers, consumers, outbox, retries, and dead-letter workflows.
- Agent orchestration and recommendation ranking.
- Production security, deployment, and operational verification.

Do not enter real sensitive journal content in the frontend preview: entries are held in browser memory and are not connected to secure persistent storage.

## Local development

### Frontend
```bash
cd apps/web
npm install
npm run dev
npm run typecheck
npm run build
```

### Backend
```bash
cd backend
python -m venv .venv
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
uvicorn app.main:app --reload
pytest
```

### Local infrastructure
Copy `.env.example` to `.env`, replace the local database password, then run:
```bash
docker compose --env-file .env -f infra/compose.yaml up -d
```

The infrastructure is for local development. Do not expose its ports publicly.

## Engineering principles
- Prefer a modular monolith for core transactional workflows; extract services only when independent scaling or isolation is justified.
- Use HTTP for interactive inference and Kafka-compatible events for asynchronous workflows.
- Do not publish raw journal text, audio, transcripts, or direct identifiers to event streams by default.
- Treat emotion predictions as uncertain model outputs, not facts or clinical assessments.
- Evaluate text, audio, fusion, and recommendation models separately before enabling them.
- Keep agents constrained to allow-listed tools and explicit policy boundaries.
- Make privacy, user consent, deletion, and data minimisation first-class requirements.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the initial system design.
