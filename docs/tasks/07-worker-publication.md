# 07 · Run one source through a worker

**After Task 06.** Turn your fetcher and parser into a manual refresh that can outlive the process that requested it. Begin with one worker and one source.

1. Add a job row with status, stage, attempt, lease owner, lease expiry, heartbeat, counts and a sanitized failure message. Write the Python operation that enqueues an allowlisted source ID.
2. In a separate Python process, claim one pending job transactionally. End the transaction before fetching. Feed the saved bytes to the parser and stage a candidate. Try a second worker while the first holds the lease.
3. Review the candidate's rights, applicability, required sections and expected locators. Publish a complete per-source build with one transaction. Keep the prior approved edition visible while a candidate is incomplete. Provide a way to disable withdrawn evidence immediately.
4. Run both starter sources. Repeat one unchanged run, then simulate a parser-version change with unchanged publisher bytes. Reuse the edition and rebuild the derived passages when its inputs change.

**Hint.** First implement a function that processes exactly one job and returns. Test it directly before putting it inside a worker loop.

**Check your work.** Each source has a complete published build. An unchanged run adds no duplicate edition or passages. A failed parse leaves the previous eligible evidence visible and the failed stage inspectable. Bring a pair of run IDs and the counts that explain the difference.
