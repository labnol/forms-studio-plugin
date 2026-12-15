---
name: test-form
description: >-
  Check a Forms Studio form with sample answers before it is published: conditional logic, page
  skips, required questions and validation. Use when the user asks to test, check or review a
  form, or after building a form that has logic. No responses are saved.
---

# Test a form

`test_form` runs a form with sample answers. It saves nothing and sends no emails.

1. Call `get_form` for the version, question IDs, choice IDs and logic.
2. Work out the cases that matter:
   - For each logic rule, one set of answers that triggers it and one that does not.
   - One complete, valid set of answers.
   - One set for each mistake: a required answer missing, or a value just outside a limit (length, number, date). Put only one mistake in each set, because the run stops at the first page with an error and does not report errors on later pages.
3. Run `test_form` for each case. Key the answers by question ID, use choice IDs, and send an array for a question that takes several choices.
4. Compare the result with what the form should do:
   - `path` lists the pages a person would go through. `visiblePages` also lists pages that a jump skipped, so use it only to see which questions are shown on the pages in `path`.
   - `canComplete` says whether the answers reach the end. If not, `blockedAt` is the page that stopped them, and `errors` says why.
   - `unusedAnswerIds` lists answers to questions the run never asked, because they were hidden, skipped or after the page that stopped it.

Also read the questions as a person filling in the form would. Look for unclear wording, overlapping choices, a missing "none" or "other" choice, and questions nobody can reach. Check that a question that triggers a page jump is alone on its page, because the jump skips the others there, even required ones, and the test still passes.

Report what failed first, with the answers that cause it, then what passed. Suggest a fix for each problem, and change the form only if the user asked you to.

File uploads, voice notes, signatures and choices loaded from another site are not fully covered. Give the user the preview link to try those by hand.
