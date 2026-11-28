# 17 · Restore the system and hand off search_guidance

**After Task 16.** The final demonstration starts from a fresh volume. Keep the working database intact while proving the backup can restore the same evidence.

1. Back up the database, release manifests and permitted snapshots together. Restore to a separate empty volume. Open the known citation from Task 16 and verify edition, text, locator and attribution. Document the exact restore commands you exercised.
2. Simulate a provider timeout and a rate-limited embedding run. Show the chat service error with eligible lexical cards, bounded worker concurrency, capped retries respecting Retry-After, and separate chat/ingest allowances. Inspect queue age, retrieval and generation timings, tokens, errors and costs by release.
3. Record only the IDs, timings, statuses and aggregate usage needed for diagnosis. Inspect a sample trace for question bodies or credentials. Estimate monthly cost using measured tokens, changed-document volume and the chosen deployment rates. Record the live-run limits and budget alert.
4. Gather the shared manifest, stable locators, retrieval contract, versioned prompt, fixtures and evaluation results for the future Desco repository. Write a short comparison describing a reproducible backend difference or the evidence for parity. List gaps that remain after the live and offline runs.

**Hint.** Reuse the exact same synthetic question, release and locator before and after the restore. A matching row count alone cannot show that the right citation still opens.

**Check your work.** Another developer can start either profile independently, ingest or restore, and replay the boundary question and product-specific abstention. They can tell which outputs were verified offline and which were observed against Foundry.
