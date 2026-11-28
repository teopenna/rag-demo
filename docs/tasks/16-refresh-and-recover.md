# 16 · Keep a published release trustworthy during failure

**After Task 15.** Use disposable data. Pick one known citation and keep checking it while you interrupt a refresh.

1. Rehearse a crash halfway through embedding. Add bounded retries, heartbeats, expired-lease recovery and a lease-owner check before completion. Re-deliver the same job. Stage all new builds until complete.
2. Extend publication to switch a market's whole release in one transaction. Start two updates from the same active release. Require a retry or rebase on conflict. Add idempotent operator rollback with explicit release-ID confirmation.
3. Simulate a publisher change, a known withdrawal and loss of display permission. Separate last check from last content change. Review legal changes with a dated decision. Invalidate affected evidence in retrieval, direct citations, caches and rolled-back releases. Exercise removal of restricted text and derived data according to the rights record.
4. Try a new embedding profile alongside the old one. Use matching query and document profiles and a compatible column for a new dimension. Replay the evidence checks before switching. Add weekly and on-demand checks using the same manual refresh path.

**Hint.** Write down the active release ID, leased job owner and directly accessible passage before and after each interruption. Those three values reveal failures a success counter can hide.

**Check your work.** Readers see only complete releases. An expired worker cannot publish over its replacement. Rollback recovers eligible earlier evidence while a withdrawn citation stays inaccessible. The console explains what failed and which edition is still serving.
