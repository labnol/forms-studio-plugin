# Forms Studio

Create, edit, test and publish [Forms Studio](https://forms.studio) forms from Claude, ChatGPT, Grok Build (formerly Cursor) or Antigravity. Responses are saved to your own Google Sheet, and file uploads, voice notes and signatures to your own Google Drive.

## What you can ask

**Create a form**

- "Create a job application form with a resume upload, a short voice introduction and a signature"
- "Turn this document into a registration form, and ask about meals only if the guest is staying for lunch"
- "Copy last year's workshop form for our 2027 event"

**Change a form**

- "Make the phone number optional in my contact form and add a question about budget"
- "Undo the last change to my feedback form"

**Test and publish**

- "Check that a low rating in my feedback form leads to the follow-up question"
- "Publish my workshop form and give me the code to embed it on my website"

New forms stay offline until you ask to publish them. Changes that could affect responses you already have need your approval first.

The plugin cannot read responses, delete forms, or change a form's theme and email notifications. Use your Google Sheet and the Forms Studio editor for those.

## Where responses are saved

- **Google Sheets:** every response is saved to your own Google Sheet. The sheet is created when you first publish the form.
- **Google Drive:** file uploads, voice notes and signatures are saved to your own Google Drive, with links to them in the sheet.

## What is included

| Skill | What it does |
| :-- | :-- |
| `create-form` | Builds a new form from a description or document, or copies one you have |
| `edit-form` | Changes, publishes or restores a form |
| `test-form` | Checks logic and validation with sample answers |

The plugin connects to the Forms Studio server at `https://mcp.forms.studio`. You sign in with your Google account the first time you use it. In Claude on the web, desktop or mobile, you can build a form first and sign in when you publish it.

## Install

### Claude Code

```bash
claude plugin install forms-studio --marketplace labnol/forms-studio-plugin
```

Then type `/mcp` in Claude Code, select `forms-studio` and sign in.

### Codex

```bash
codex plugin marketplace add labnol/forms-studio-plugin
codex plugin add forms-studio@forms-studio
codex mcp login forms-studio
```

The last command opens your browser to sign in.

### Antigravity

```bash
agy plugin install https://github.com/labnol/forms-studio-plugin
```

Then type `/plugin` in Antigravity CLI, expand `forms-studio` under **Installed** and choose **Sign in**.

### Other apps

To connect Claude, ChatGPT, Grok Build, VS Code or another app, follow the [setup guide](https://forms.studio/mcp/clients). In Claude, the guide installs this plugin. In the other apps, it connects the Forms Studio server without the skills above.

## Help

[Support](https://forms.studio/support.html) · [Privacy policy](https://forms.studio/privacy.html) · [Terms](https://forms.studio/terms.html)

## License

Code is [MIT licensed](LICENSE). The Forms Studio name and logo are trademarks of Digital Inspiration and are not covered by the license.
