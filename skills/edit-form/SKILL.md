---
name: edit-form
description: >-
  Change an existing Forms Studio form: add, remove, reword or reorder questions, choices and
  pages, change conditional logic, undo an earlier change, publish the form or take it offline,
  or get its link, embed code or Google Sheet. Use when the user wants something changed in a
  form they already have, or wants to share it. For a new form, use create-form.
---

# Edit a form

Edits to a published form are live at once, so people filling it in see them straight away.

## 1. Find the form and read it

Use `list_forms` when the user did not give an ID. If several could match, ask which one. Then call `get_form` for the current version and the IDs of its pages, questions and choices.

## 2. Make the smallest change

Send all the changes in one `edit_form` call, with `expectedVersion` from the last read or receipt.

- `patch_question` changes only the properties you send. Use `update_question` only to change a question's type or its `inputType`, such as text to email, number or date, because it replaces the whole question.
- Use `add_choice`, `update_choice`, `remove_choice` and `reorder_choices` for choices. Replacing the whole list can lose the IDs that logic and earlier responses depend on.
- A question can have only one show or hide rule. To add a condition, send the saved rule with its own ID and combine the conditions with `any` or `all`.
- Put a question that triggers a page jump on a page of its own. The jump happens as soon as it is answered and skips the rest of its page, even required questions.
- Questions marked `readonly` can be moved or removed, not changed. Send the user to the editor link for those.
- For a large or unclear request, use `dryRun` first and show the user what would change.

After a version conflict, read the form again and rebuild the change from what is there now.

## 3. Confirm risky changes

Some edits can affect responses already collected, such as removing a question or changing its type. The tool refuses these and lists the effects. Nothing has changed at that point.

Show the user that list. Retry with `confirmDestructiveEdit` only after they agree to it. Their original request does not count as agreement, and neither does a dry run.

## 4. Publish, share or undo

- Use `set_form_status` to publish or take a form offline, only when the user asks. A form that is offline stops collecting responses.
- The public link and embed code exist only while the form is published. If the user wants to share a form that is offline, ask whether to publish it.
- Use `restore_form` to undo an edit, with the `undoVersion` from `get_form` as `restoreVersion`. Do a `dryRun` first and show the user what would change, unless you made that edit in this conversation and the form still has the version from its receipt.
- A `restore/later-changes` warning means the undo would also remove changes made after that edit, such as in the web editor. Offer to reverse only that edit with `edit_form` instead, which keeps the later changes. Go ahead with the undo only if the user agrees to lose those too.
- After an undo, `undoVersion` points to the form before that undo, so using it again brings the change back. To go back further, use the `previousVersion` from an earlier `edit_form` receipt.

An undo restores the whole form content, including the title and thank-you message. Responses, theme, email notifications and whether the form is published stay as they are.

Finish by telling the user what changed, and give the links as returned.

These tools cannot read responses, delete a form, or change its theme, email notifications, sheet, closing date, response limit, password or captcha. Give the Google Sheet link for responses and the editor link for the rest. File uploads, voice notes and signatures are in the user's Google Drive.
