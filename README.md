# extry-extry

A Google AI project to filter and summarize newsletters.

extry-extry sends you one briefing email at 8:05 a.m. and 5:05 p.m. Central. Gmail filters move your newsletters under a label. A Google Apps Script reads that label, sends the new newsletters to the Gemini API for a summary, and emails you the result. Each item in the briefing names its sender and subject line.

The full design is in [BUILD_SPEC.md](BUILD_SPEC.md). This README walks through setup. Follow the steps in order.

## What you need

- The Google account whose inbox receives the newsletters.
- A Google Cloud billing account. The Gemini API key must belong to a project with billing enabled.
- About 30 minutes for the first setup.

## Links

- [Gmail filter settings](https://mail.google.com/mail/u/0/#settings/filters): create the newsletter label and filter.
- [Google AI Studio](https://aistudio.google.com/): the web console for Gemini. You create the API key here.
- [AI Studio API keys](https://aistudio.google.com/app/apikey): the page that lists and creates keys.
- [Google Cloud Billing](https://console.cloud.google.com/billing): attach a billing account to your project.
- [Apps Script](https://script.google.com/): where the script runs.
- [Gemini model list](https://ai.google.dev/gemini-api/docs/models): the model IDs you can put in the script.
- [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing): what a briefing costs. Check this before you start.
- [Gemini API terms](https://ai.google.dev/gemini-api/terms): how Google uses data sent under each tier.
- [Apps Script triggers](https://developers.google.com/apps-script/guides/triggers): how the scheduled runs work.
- [Apps Script properties](https://developers.google.com/apps-script/guides/properties): where the API key is stored.
- [Apps Script quotas](https://developers.google.com/apps-script/guides/services/quotas): daily limits on mail and outside calls.

## Setup

Keep the API key out of this repository and out of chat. It lives in one place only: the Apps Script Script Properties screen.

### Step 1: Create the Gmail label and filter

1. Open [Gmail filter settings](https://mail.google.com/mail/u/0/#settings/filters). In Gmail, click the gear icon, choose **See all settings**, then open **Filters and Blocked Addresses**.
2. Click **Create a new filter**.
3. In **From**, enter your newsletter senders joined with ` OR `. For example: `news@example.com OR digest@example.org`. Add only senders whose mail is all newsletter content. Leave out banks, shops, and anything that sends account or login mail.
4. Click **Create filter**.
5. Check **Apply the label**, choose **New label**, and name it `newsletter`.
6. Check **Skip the Inbox (Archive it)**.
7. Check **Also apply filter to matching conversations** to include mail that already arrived.
8. Click **Create filter**.

To confirm it works, wait for the next newsletter. It should appear under the `newsletter` label and not in the Inbox.

### Step 2: Get a Gemini API key

1. Open [Google AI Studio](https://aistudio.google.com/) and sign in with the account that owns the inbox. If the account belongs to a Google Workspace, use a project inside that Workspace.
2. Open [the API keys page](https://aistudio.google.com/app/apikey).
3. Click **Create API key**. Pick a Google Cloud project. If that project has no billing, link a billing account in [Google Cloud Billing](https://console.cloud.google.com/billing) when AI Studio or Cloud asks.
4. Copy the key and keep it in your password manager. Do not paste it into chat, a file, a doc, or this repository.

The spec assumes a billed project. Google's data-use terms differ by tier, so read the [Gemini API terms](https://ai.google.dev/gemini-api/terms) before you rely on that.

### Step 3: Create the Apps Script project

1. Open [script.google.com](https://script.google.com/) and click **New project**.
2. Click the title **Untitled project** and rename it `Newsletter Briefing`.
3. Delete the default code in `Code.gs`.
4. Open [BUILD_SPEC.md](BUILD_SPEC.md), copy the JavaScript under **Step 4: Script**, and paste it into `Code.gs`.
5. Find `model: 'MODEL_NAME'` in the `CONFIG` block. Replace `MODEL_NAME` with a model ID from the [Gemini model list](https://ai.google.dev/gemini-api/docs/models). Use the ID exactly as the page shows it, without the `models/` prefix.
6. Save with Ctrl+S.

The spec also lists a `MODEL_NAME` Script Property. The script does not read it, so set the model in `CONFIG` as shown above.

### Step 4: Store the API key as a Script Property

1. In the Apps Script editor, click the gear icon for **Project Settings**.
2. Scroll to **Script Properties** and click **Add script property**.
3. Name: `GEMINI_KEY`. Value: the key from Step 2.
4. Click **Save script properties**.
5. Leave `LAST_RUN` unset. The script sets it on the first run.

### Step 5: Set the time zone

1. In **Project Settings**, find **Time zone** and choose `America/Chicago`. The triggers use this setting to decide when 8:05 a.m. and 5:05 p.m. happen.

### Step 6: Test by hand

1. In the editor toolbar, choose `briefing` from the function menu and click **Run**.
2. The first run asks for permissions. Review each one and approve it. The script reads Gmail, sends mail, and calls the Gemini API.
3. Check your inbox for a briefing email. If the `newsletter` label has no mail from the last 12 hours, the script sends nothing. To force a test, label one newsletter by hand and run again.
4. Open **Executions** in the left sidebar to see the log of each run. Errors show there.

### Step 7: Create the schedule

1. Choose `setupTriggers` from the function menu and click **Run**.
2. Click the clock icon in the left sidebar, labeled **Triggers**. You should see two `briefing` triggers, one near 8 a.m. and one near 5 p.m.

Apps Script runs time-based triggers within a window near the requested minute, not at the exact minute.

## Keep secrets out of the repository

[.gitignore](.gitignore) ignores common secret file names. It covers `.env` files, `*.key`, `*.pem`, `secrets/`, `credentials*.json`, `token*.json`, `.clasprc.json`, and `*.local.*` files. The one exception is `.env.example`, which may be committed with placeholder values only.

Check a path before you commit it with `git check-ignore -v <path>`. The command prints the rule that matches. It prints nothing when the file is not ignored.

`.gitignore` is a backstop. Keep the key in Script Properties. Never print it in a log or put it in a comment. If a key leaks, delete it in [AI Studio](https://aistudio.google.com/app/apikey), create a new one, and update `GEMINI_KEY`.

## Troubleshooting

- **No briefing arrived.** Check that the `newsletter` label has mail since the last run. An empty window sends nothing by design.
- **A failure email arrived.** Gemini returned an error, such as a bad key, a bad model ID, or a billing problem. The script does not advance `LAST_RUN`, so the next run covers the same window. Read the cause in the Executions log.
- **The failure email reports HTTP 404.** The `model` value does not match a current model. Copy the ID again from the [model list](https://ai.google.dev/gemini-api/docs/models).
- **The permissions prompt keeps returning.** Run the function once from the editor and approve every item on the screen.

## Maintenance

- To add a newsletter, edit the **From** field of the Gmail filter.
- To stop briefings, open **Triggers** and delete both triggers.
- To change the times, edit `setupTriggers` in the script and run it again. It removes the old triggers before it creates new ones.
- Check the Sources list in a briefing now and then. Confirm the filter still matches only newsletters.
