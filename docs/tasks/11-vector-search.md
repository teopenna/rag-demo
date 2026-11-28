# 11 · Compare lexical and vector retrieval

**After Task 10.** Predict which search will find an Italian provision when asked in English. Keep the Task 08 rankings for comparison.

1. Embed the question with the profile bound to the active release. Add an exact cosine-distance query in pgvector and return the same evidence fields as the lexical query. Share the scope filters and use the same release throughout the request.
2. Run both searches on the same development questions, snapshots and build. Make a table with required locators, top five returned, recall@5, first relevant rank and wrong-territory hits. Recall here is the fraction of *required locators* present in the first five.
3. Inspect one disagreement. Calibrate evidence sufficiency with both answerable and unanswerable questions. A threshold needs a comparator and units. An oats follow-up also needs the oats provision. A high cosine score cannot fill in a missing condition.

**Hint.** Use deterministic vectors to test SQL ordering and scope. Use real multilingual embeddings for the quality comparison and label fake-vector results as plumbing checks.

**Check your work.** Explain a rank change by opening the returned passages. Both paths exclude unpublished, disabled and inapplicable evidence even when it would rank first. Select a provisional retrieval method for the demo and record the development evidence for that choice.
