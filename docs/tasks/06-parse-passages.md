# 06 · Turn an annex into passages you can cite

**After Task 05.** Lay the original annex beside your extraction. Think of a passage as the smallest piece a reader could use to check a claim.

1. Begin with one permitted, attributed HTML or XML fixture. Use lxml to extract a heading and its paragraphs. Then cover the selected articles and Annex A and B in each starter format. If an official PDF is required, compare the extraction to the original page and retain its page number.
2. Give each provision a stable logical locator. Store the original-language text, heading path, source anchor or page, parent or adjacent provision references, edition and chunk ordinal. Preserve qualifiers, lists and cross-references. Keep short clauses whole. Split longer sections at paragraph boundaries, starting around 300–600 tokens.
3. Record parser and chunker versions, normalized text hash and the exact heading-plus-text input for future embedding. Test the inclusive boundary and the two separate oats conditions against your hand-labelled locators.
4. Remove Annex B from a test fixture or supply an empty extraction. Quarantine that candidate and produce a diff a reviewer can inspect.

**Hint.** First print the text of one selected node. Then print its locator beside it. When those are correct, try the same operation for every selected provision.

**Check your work.** Pick one extracted claim in each language and trace it back to the original section. Reprocessing the same snapshot yields identical text and locators. An incomplete annex cannot be published.
