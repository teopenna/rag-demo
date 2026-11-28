# 12 · Validate every displayed citation

**After Task 11.** First hand a fake model two passages and have it cite a third. Your job is to decide exactly what the browser may receive.

1. Define the versioned prompt and structured model-output schema in `contracts/`. Assemble a small token-bounded context of up to five eligible passages plus a linked exception when needed. Give each a request-local ID. Treat passage text as data.
2. Ask for short factual claims with evidence IDs and a status. With Pydantic and ordinary Python checks, validate the shape, nonempty evidence for each claim, membership in this request and continuing eligibility. Construct links and locators on the server.
3. Expose `POST /api/chat`. Distinguish `answered`, `insufficient_evidence`, `needs_clarification`, `out_of_scope` and a temporary service error. Use the Task 02 cases to choose the appropriate response to a specific-pack request. Never issue an individual product verdict.
4. Exercise invented IDs, missing evidence, malformed output and provider timeout with offline fixtures. Suppress invalid claims. On outage, label the failure and return any eligible lexical evidence cards. Review one validly cited sentence by hand for support.

**Hint.** Write the validation function against a plain fixture first. Compare the set of IDs in a claim with the IDs assigned to the request. A separate human check asks whether the words at the locator justify the claim.

**Check your work.** The boundary answer retains the comparator, unit and food-as-sold qualifier. Each displayed claim has a resolvable citation. No text from the invalid fixtures reaches the answer as a claim, and losing the provider produces a distinct service state.
