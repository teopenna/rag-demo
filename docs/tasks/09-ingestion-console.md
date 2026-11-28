# 09 · Inspect and publish a run in the browser

**After Task 08.** Make the worker's state visible at `/admin/ingestion`. Start with a page that can display just one source and its current edition.

1. Write the shared HTTP examples under `contracts/`. Implement `GET /api/sources`, `POST /api/ingestion/runs` (202 plus run ID) and `GET /api/ingestion/runs/{id}` with FastAPI and Pydantic. Limit requests to registered IDs. Add operator-only retry and publish actions with idempotency keys.
2. In `web/`, poll the status route. Show territory, rights, published and candidate editions, freshness, last check and last successful ingest. Opening a run should reveal stage, elapsed time, attempts, counts, safe errors, and a sample passage with its original locator. Add the embedding counts when Task 10 introduces them.
3. Expose eligible published evidence through `GET /api/passages/{id}`. Check current eligibility on direct access. Where display is restricted, return the permitted source link and locator. Keep candidate review access operator-only.
4. Wire the Python API and worker into the Compose profile. Bind the web port to loopback, protect operator actions, and keep mutations on POST routes. Serve the shared static files from the API.

**Hint.** Get the run lifecycle working through the HTTP routes first. Once you can explain each response, connect one browser button to the same request.

**Check your work.** Start with `docker compose --profile python up --build`. Refresh in the browser, close the tab, reopen it and find the completed run. Publish a reviewed candidate and open a sample citation after a restart. Verify a non-operator request cannot publish.
