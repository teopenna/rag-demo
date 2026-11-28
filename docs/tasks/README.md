# Python learning path

Start with [01 · Read and register two sources](01-source-register.md). Open one worksheet per session. Each has a starting point, a small first action and something observable to bring back. If a worksheet takes several sessions, stop at a numbered step and resume there.

| Task | What you will be able to demonstrate |
| --- | --- |
| [01 · Read and register two sources](01-source-register.md) | Locate the threshold and oats provisions in the Italian and GB editions. |
| [02 · Label 12 evidence cases](02-evidence-cases.md) | Describe what each answer must prove before writing the search. |
| [03 · Write your first Python test](03-first-python-test.md) | Load the source manifest, find a record and explain a failing test. |
| [04 · Set up local PostgreSQL](04-local-database.md) | Read an edition after a restart and keep its identity stable. |
| [05 · Save publisher snapshots](05-fetch-snapshot.md) | Recognize a genuine document, an unchanged response and a challenge page. |
| [06 · Extract citable passages](06-parse-passages.md) | Trace a chunk back to its original annex with its qualifiers intact. |
| [07 · Run and publish one ingest](07-worker-publication.md) | Repeat or interrupt an ingest while keeping published evidence usable. |
| [08 · Build lexical search](08-lexical-retrieval.md) | Inspect the first five eligible passages for a real question. |
| [09 · Inspect runs in the console](09-ingestion-console.md) | Enqueue a refresh in the browser and open the published evidence. |
| [10 · Add an embedding profile](10-embedding-profile.md) | Reuse an unchanged vector and check a live deployment separately. |
| [11 · Compare vector and lexical search](11-vector-search.md) | Explain a ranking difference using the passages themselves. |
| [12 · Validate generated claims](12-validated-generation.md) | Catch invented citations and distinguish an outage from an evidence gap. |
| [13 · Demonstrate the browser journey](13-browser-journey.md) | Run the first complete Python slice and capture it for the .NET port. |

**Port checkpoint.** Replay Task 13 in the independent .NET profile before broadening the corpus, following milestone 4 of the [implementation plan](../Desco_RAG_Implementation_Plan.md). The next four worksheets cover the shared experiments and operational work once both versions can run the same journey.

| Task | What you will be able to demonstrate |
| --- | --- |
| [14 · Expand reviewed coverage](14-expand-coverage.md) | Test around 40 cases across Italy and the four UK nations. |
| [15 · Evaluate and freeze a release](15-evaluate-and-freeze.md) | Separate retrieval misses from poorly supported generation and compare both servers. |
| [16 · Recover from refresh failures](16-refresh-and-recover.md) | Handle concurrent publication, withdrawal, rollback and a model change. |
| [17 · Restore and hand off search](17-restore-and-handoff.md) | Open a citation after recovery and replay the comparison from shared fixtures. |

The first demo uses England as the starter GB nation. Tasks 01 and 02 need only a browser and a text editor. Task 03 uses the local Python environment. Docker enters in Task 04 and Foundry in Task 10. The plan estimates 13–21 hours for its first Python slice. Use the worksheet checks to set your own pace as you learn Python.
