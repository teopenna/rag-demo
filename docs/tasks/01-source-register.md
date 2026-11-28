# 01 · Read and register two sources

**Start here.** All you need is the [source register](../Desco_RAG_Source_Register.md), a browser and a text editor. By the end you should be able to point to the sentence you would trust a future answer to quote.

1. Begin with just the Italian `eu-828` link in the register. Open its annex and find the words that decide whether exactly 20 mg/kg qualifies. Read the rest of that sentence. What does the limit measure, and at what point of sale?
2. Find the oats provision. Write down how you would lead another reader back to each provision even if a web page later changes its layout. Repeat the exercise using the revised English `gb-828` edition for England.
3. Create `corpus/manifest.yaml` with one record per starter source. Give each its register ID, publisher, title, language, canonical and acquisition URLs, legal regime, reviewed territories, audience, allowed sections (articles 1–5 and annex), rights notice, attribution, review cadence and enabled state. Distinguish permission to retain, embed and display text. Record open review questions explicitly.
4. In your session notes, answer the boundary question with the source and locator. Beside it, describe what evidence is missing for “Posso mangiare questa particolare confezione?”

**YAML hint.** A record groups named fields. A list lets a source hold several allowed sections. Sketch one record as a two-column table on paper first.

**Check your work.** A reader can open both editions, find Annex A and B and tell which record applies in Italy. Reading aloud your answer to the first question should preserve the comparator, unit and food-as-sold condition. Bring one record and your two locators to the tutor.
