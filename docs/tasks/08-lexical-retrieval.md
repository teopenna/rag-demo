# 08 · Retrieve evidence before calling a model

**After Task 07.** Implement `search_guidance(question, territory, language)`, the retrieval function that will eventually move into Desco.

1. Start with the Italian boundary question. Resolve the active release once. Query ordered passage IDs, original text, source type and locators. Filter territory, legal regime, rights and effective dates inside the SQL query before ranking. Apply the same rules to exact provision lookups.
2. Add PostgreSQL full-text search with Italian and English configurations and a GIN index. Use parameterized SQL. A user can request an English answer from an Italian passage.
3. Run the development cases and inspect the first five passages for each. Record the required locators found, the first relevant rank and any wrong-territory hits. Save these results under `eval/` as your baseline.
4. Add a database test where a wrong-market passage matches the wording perfectly. Add an unpublished candidate and a withdrawn edition to the fixture. Test both keyword and identifier lookup.

**Hint.** Print five rows with rank, source ID and locator before looking at scores. For an oats question, count how many distinct required provisions you got back.

**Check your work.** You can retrieve Annex A for Italy and explain a miss on a development question. Every returned passage belongs to an eligible published edition. Keep the baseline run for the later vector comparison.
