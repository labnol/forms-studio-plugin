---
name: edit-form
description: >-
  Change an existing Forms Studio form: add, remove, reword or reorder questions, choices and
  pages, change conditional logic, undo an earlier change, or publish the form and take it
  offline. Use when the user wants something changed in a form they already have. For a new
  form, use create-form.
---

# Edit a form

Edits to a published form are live at once, so people filling it in see them straight away.

## 1. Find the form and read it

Use `list_forms` when the user did not give an ID. If several could match, ask which one. Then call `get_form` for the current version and the IDs of its pages, questions and choices.

## 2. Make the smallest change

Send all the changes in one `edit_form` call, with `expectedVersion` from the last read or receipt.

- `patch_question` changes only the properties you send. Use `update_question` only to change a question's type, because it replaces the whole question.
- Use `add_choice`, `update_choice`, `remove_choice` and `reorder_choices` for choices. Replacing the whole list can lose the IDs that logic and earlier responses depend on.
- Questions marked `readonly` can be moved or removed, not changed. Send the user to the editor link for those.
- For a large or unclear request, use `dryRun` first and show the user what would change.

After a version conflict, read the form again and rebuild the change from what is there now.

## 3. Confirm risky changes

Some edits can affect responses already collected, such as removing a question or changing its type. The tool refuses these and lists the effects. Nothing has changed at that point.

Show the user that list. Retry with `confirmDestructiveEdit` only after they agree to it. Their original request does not count as agreement, and neither does a dry run.

## 4. Publish or undo

- Use `set_form_status` to publish or take a form offline, only when the user asks. A form that is offline stops collecting responses.
- Use `restore_form` with the `previousVersion` from the receipt to undo an edit. It restores the questions and logic, and leaves responses and settings alone.

Finish by telling the user what changed, and give the links as returned.

These tools cannot read responses, delete a form, or change its theme, email notifications or sheet. Give the Google Sheet link for responses and the editor link for the rest. File uploads, voice notes and signatures are in the user's Google Drive.
