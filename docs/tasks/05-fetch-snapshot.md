# 05 · Fetch bytes you can reproduce

**After Task 04.** A snapshot lets you rerun a parser against exactly what the publisher returned. Start with a saved response fixture and a temporary directory.

1. Use your manifest reader to choose a known source. Fetch with HTTPX, approved destinations and redirects, a descriptive user agent, timeout, byte limit and bounded retries for transient failures.
2. Record the final URL, headers used for conditional checks, check time, raw SHA-256 and local path. Save permitted original bytes under the ignored snapshot mount. Check content type, document identity, language and expected structure.
3. Prepare recorded responses for a genuine edition, an unchanged response (304), and a harmless HTTP 200 fixture containing only a browser-verification notice. Compare the outcomes and timestamps.
4. Acquire both real starter editions through the interfaces listed in the register. If a publisher serves a challenge, use the documented publisher alternative or record a manual official download with its URL. Keep the retrieval method with each snapshot.

**Python hint.** Bytes, decoded text and a file path are three different values. Hash the bytes before decoding them. Inject a fake HTTP response in tests so a publisher outage cannot change their results.

**Check your work.** Both accepted snapshots have reproducible hashes. A repeat check records freshness without duplicating content. A challenge page records a failed check and leaves the approved edition available.
