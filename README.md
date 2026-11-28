# Desco RAG learning project

Build a guidance assistant that can show the exact passage behind a claim, then implement the same journey in Python and .NET. Begin with [Task 01 — Read and register two sources](docs/tasks/01-source-register.md). You can do it with a browser and a text editor.

The [task index](docs/tasks/README.md) lists the worksheets in order. Bring a task number and your attempt to a tutoring session. The [repository instructions](AGENTS.md) describe how the tutor should help. The [implementation plan](docs/Desco_RAG_Implementation_Plan.md) and [source register](docs/Desco_RAG_Source_Register.md) supply the design and the official source leads.

## Python setup

Use Python 3.13 and uv (setup verified with uv 0.13.8). From the repository root, run the local quality gate.

```sh
./python/scripts/check
```

The script creates the project environment and checks the lockfile. Initially pytest exits with code 5 because there are no application tests. Task 03 introduces the first behavior and test. Branch coverage is collected from `desco/`. A numeric coverage target and CI setup are pending. When adding CI, pin uv and run the same script, retaining reports even on failure.

For individual checks, run these from `python/`.

```sh
uv sync --locked --group dev
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked mypy .
uv run --locked python -m pytest -m 'not integration' --cov --cov-report=term-missing --cov-report=xml:artifacts/coverage.xml --junitxml=artifacts/pytest.xml
```

For deliberate edits use `uv run --locked ruff check --fix .` and `uv run --locked ruff format .`, then review the diff. Reports are written to `python/artifacts/`.

The first three tasks can run without Docker or Azure. Task 04 introduces the Compose database and migrator. At that point, run marked database tests against a migrated disposable database using `uv run --locked python -m pytest -m integration` from `python/` in an environment with database connectivity. Task 10 introduces an opt-in Foundry smoke test.
