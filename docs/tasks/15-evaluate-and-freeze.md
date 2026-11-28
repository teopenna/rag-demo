# 15 · Measure what broke and where

**After Task 14.** Use development cases to choose the retrieval configuration. Keep the held-out families sealed until the settings, prompt and release are frozen.

1. Compare lexical and exact vector search on the expanded corpus. If they miss different required passages, try reciprocal rank fusion. Record top-five locators, required-passage recall@5, first relevant rank and wrong-territory hits by territory and language. Include denominators and empty slices.
2. Run generation for a missed case twice, once with reviewer-selected passages and once with retrieved passages. Compare lost qualifiers, translation errors, citation coverage and whether the cited text supports each factual claim. Count correct and false abstentions.
3. Freeze the configuration. Run the held-out evaluation once for this release and manually inspect every material claim. Compare the same fixtures against both servers using stable locators, scope, statuses and citations. Keep offline comparisons separate from live variance, p50/p95 latency, tokens and estimated cost.
4. Check whether required-passage recall@5 meets the initial 90% target on answerable cases and whether every factual claim has a citation. On the fixed safety cases, flag any wrong-territory or withdrawn citation, unsupported product assurance, or incorrect threshold or oats answer. Record failures with case IDs and denominators.

**Hint.** If both generation runs omit the same qualifier, inspect the prompt and claim wording. If only the retrieved run misses it, examine the ranked passages and which ones entered the prompt.

**Check your work.** Save the exact rerun command, configuration, corpus release, fixture versions and results under `eval/`. A peer can reproduce the offline report and identify which stage caused one observed miss or a deliberately injected failure.
