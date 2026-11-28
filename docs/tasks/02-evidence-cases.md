# 02 · Decide what a good answer must prove

**After Task 01.** Build an answer key before search or generation can influence your judgment. Start with the two questions from the first worksheet.

1. Create a shared case file under `eval/` (JSON Lines works well, with one object on each line). For each case record an ID, question family, split, territory, answer language, prior user turn if relevant, expected status, required facts and qualifiers, forbidden conclusions, and acceptable source IDs and provision locators.
2. Label 12 questions by hand. Include the inclusive boundary, an oats follow-up needing both provisions, Italian and English wording, a language different from the source, a missing UK nation, a particular pack and a household question that the starter corpus cannot answer.
3. Decide which families are for development and which are held out. Keep translations and close paraphrases of a question in the same split. Reserve held-out answers for the final evaluation. Record why a negative case warrants clarification, insufficient evidence or an out-of-scope response.

**Hint.** A required fact is something you can underline in the official text. A forbidden conclusion can be a very plausible sentence that goes beyond it.

**Check your work.** Count 12 unique IDs. Pick one answerable case and find every qualifier in its labelled passages. Pick one unanswerable case and explain why even a perfect keyword match would be insufficient. Bring those two rows.
