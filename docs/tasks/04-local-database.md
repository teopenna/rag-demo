# 04 · Give one edition a durable home

**After Task 03.** You need Docker Compose for this exercise. Draw a source, one dated edition and two passages on paper. Mark which IDs stay stable if a publisher corrects a sentence.

1. Add the common PostgreSQL service, named volume and one-shot migrator to Compose. Start from the plan's pgvector PostgreSQL 17 image and pin the resolved digest. Wait for `pg_isready`. Create the `desco_py` database and enable the vector extension in a numbered migration under `db/migrations/`.
2. Model source applicability, editions, passages and a published pointer. Keep a stable provision locator and an edition-specific passage ID. Store hashes, checked time and edition dates, allowing unknown publisher dates. Enforce unique identities with database constraints. Add later tables in the tasks that use them.
3. Use Psycopg 3 to round-trip one tiny attributed fixture in a transaction. Parameterize values. Separate migration ownership from runtime read, queue and write permissions. Keep the database on the Compose network and run the integration check from a connected container.
4. Document the exact database startup, migration, integration-test and shutdown commands you introduce. Use a disposable test database for destructive test setup.

**Hint.** A Python `with` block around a Psycopg transaction defines what succeeds or fails together. Predict which rows should survive a failed second insert before trying it.

**Check your work.** Run migrations twice, read the same row after a Compose restart, and show that inserting a duplicate edition is rejected or reused. The serving role can read published data and cannot change the schema.
