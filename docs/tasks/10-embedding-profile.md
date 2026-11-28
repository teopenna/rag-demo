# 10 · Embed one passage and reuse its vector

**After Task 09.** An embedding represents a text as a list of numbers. Start with an offline fake that counts calls and returns a vector of known length.

1. Define an embedding profile with deployment, underlying model version, dimensions and input preparation. Hash the actual heading-plus-text input. Reuse stored embeddings by that hash and profile. Validate every returned length and count before publishing a build.
2. Add the typed pgvector column and the Python adapter. The plan proposes 1,536 dimensions for the first profile. If the deployment returns a different length, reconcile the profile and schema before inserting anything.
3. For a live trial, confirm the EU processing geography, deployment access, quota and structured-output support. Set the planned €10 monthly alert and an application call limit. Configure the Foundry resource's `/openai/v1/` endpoint and separate chat and embedding deployment names. Verify runtime credentials from both API and worker containers.
4. Embed one Italian passage and one English query and inspect their lengths. Make one schema-valid chat smoke call. Keep synthetic, permitted fixtures for offline work. Record model versions and usage without logging questions, source bodies or credentials.

**Hint.** Use separate variables for the text, input hash, vector and vector length. A fake provider makes “zero calls on the second ingest” an assertion you can read.

**Check your work.** A repeated build with unchanged input causes zero new document embedding calls. A bad dimension prevents publication. Record offline results separately from the live smoke result. If Azure access is pending, Tasks 11–13 can use the recorded or fake provider while live verification remains open.
