# Quickstart: Job Aggregator (local dev)

Requirements: Node 18+, npm, Docker (optional)

1. Install dependencies (monorepo root):

```bash
npm install
```

2. Start local MongoDB (option A: Docker):

```bash
docker run --rm -p 27017:27017 --name job-aggregator-mongo -e MONGO_INITDB_DATABASE=jobs mongo:6
```

3. Run backend (development):

```bash
# from repo root
cd apps/backend
npm install
npm run dev
```

4. Run frontend (development):

```bash
cd apps/frontend
npm install
npm run dev
```

5. Run E2E tests (example):

```bash
# from repo root
npm run test:e2e
```

6. Build and run with Docker (example):

```bash
# Build images
docker build -t job-aggregator-frontend -f docker/frontend.Dockerfile .
docker build -t job-aggregator-backend -f docker/backend.Dockerfile .

# Run with compose (recommended)
docker compose up --build
```

Notes:

-   The project uses environment variables for configuration (see `.env.example` in each app).
-   CI must run linters, unit tests, and Playwright accessibility smoke checks for UI changes.
