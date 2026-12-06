# MindSense API

## Local setup

1. Create a virtual environment and install the API with development dependencies:

   ```bash
   cd backend
   python -m venv .venv
   # Windows PowerShell: .venv\\Scripts\\Activate.ps1
   # macOS/Linux: source .venv/bin/activate
   pip install -e ".[dev]"
   ```

2. Start local infrastructure from the repository root:

   ```bash
   docker compose --env-file .env -f infra/compose.yaml up -d
   ```

3. Run the API:

   ```bash
   uvicorn app.main:app --reload
   ```

4. Run tests:

   ```bash
   pytest
   ```

The current API scaffold provides liveness/readiness endpoints only. Database, Kafka, authentication, and inference integrations are deliberately not represented as complete until they are implemented and tested.
