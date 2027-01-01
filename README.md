# extry-extry

A Google AI project to filter and summarize newsletters.

## Google AI Studio in brief

[Google AI Studio](https://aistudio.google.com/) is Google's browser console for Gemini models. You test prompts there, create Gemini API keys, and manage the billing behind them. Each key belongs to a Google Cloud project, and AI Studio creates one project and one key for new users by default ([billing guide](https://ai.google.dev/gemini-api/docs/billing)).

extry-extry sends you a briefing email three times a day, at about 6:05 a.m., 10:05 a.m., and 5:05 p.m. Central. Google runs each trigger within about 15 minutes of the target. Gmail filters move your newsletters under a label. An Apps Script reads that label, sends the new mail to the Gemini API in chunks, and emails you the result. Gemini lists the stories in each chunk, merges reports of the same event, and writes the briefing from the top stories, ranked by how many distinct senders covered each one. A run makes at most 8 Gemini calls. Each item names its sender and subject line. The full design is in [BUILD_SPEC.md](BUILD_SPEC.md).

## Billing for Google Workspace accounts

### Free tier and paid tier

New accounts start on the Free Tier, which allows certain models up to lower rate limits ([billing guide](https://ai.google.dev/gemini-api/docs/billing)). The Paid Tier gives higher rate limits and advanced models. It requires a linked billing account and a prepayment, usually $5 ([billing guide](https://ai.google.dev/gemini-api/docs/billing)). Paid Tier prompts and responses stay out of Google product improvement ([billing guide](https://ai.google.dev/gemini-api/docs/billing)).

Prepay works like a balance. The Gemini API serves requests only while the balance is above $0 ([billing guide](https://ai.google.dev/gemini-api/docs/billing#verify-billing)). The [AI Studio Billing page](https://aistudio.google.com/billing) shows the balance.

### What your Workspace admin must enable

Every Workspace edition gets AI Studio by default. The admin can limit it by organizational unit or group ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace)). If a user sees "You do not have access to Google AI Studio," the admin has most likely turned it off for that user ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#troubleshooting)).

An admin in the [Admin console](https://admin.google.com/) needs to check these settings for your organizational unit or group. Each path comes from Google's admin checklist ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#admin-checklist)).

1. **Apps > Additional Google services > AI Studio**: set Service status to **ON**. Turning AI Studio off also blocks Gemini API billing for those users ([Turn AI Studio on or off](https://knowledge.workspace.google.com/admin/users/access/turn-google-ai-studio-on-or-off-for-users)).
2. **Apps > Additional Google services > Google Cloud Platform**: set Service status to **ON**. AI Studio alone does not let users create projects or keys ([Control who uses Google Cloud](https://support.google.com/a/answer/9197205)).
3. **Cloud Resource Manager API settings > Project Creation Settings**: turn on **Allow users to create projects** ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#admin-checklist)).
4. If the domain removed the default **Project Creator** role, either grant that role to the user or create a project for them and have them import it into AI Studio ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#admin-checklist)).
5. Check that no organization policy blocks `generativelanguage.googleapis.com` ([restricting services](https://docs.cloud.google.com/organization-policy/restrict-services)).

A Workspace for Education account must belong to a user 18 or older ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#admin-checklist)).

An admin who wants only billing managers to have AI Studio can create a group, turn on its **Security** label, and set AI Studio to ON for that group only ([AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#billing-group)).

Domains start with the **Billing Account Creator** role for all users at the organization level ([Resource Manager docs](https://docs.cloud.google.com/resource-manager/docs/creating-managing-organization)). The admin changes this only if the domain has removed it.

### What you do to pay for the Paid Tier

1. Open [AI Studio API keys](https://aistudio.google.com/api-keys) or [Projects](https://aistudio.google.com/projects) and click **Set up billing** next to the project ([billing guide](https://ai.google.dev/gemini-api/docs/billing#setup-billing)).
2. Accept the Terms of Service for your country. Enter your contact details and payment method, or pick an existing billing account ([billing guide](https://ai.google.dev/gemini-api/docs/billing#setup-billing)).
3. Make the initial Prepay purchase, usually $5. Some accounts get a Postpay plan for a short period instead ([billing guide](https://ai.google.dev/gemini-api/docs/billing#setup-billing)).

The billing docs do not say whether a Workspace admin can see or block a billing account that you create. Ask your admin before you add a payment method with your work login.

## Setup

Keep the API key out of this repository and out of chat. Store it only in the Apps Script Script Properties screen.

### Step 1: Create the Gmail label and filter

1. Open [Gmail filter settings](https://mail.google.com/mail/u/0/#settings/filters). Click the gear icon, choose **See all settings**, then open **Filters and Blocked Addresses**.
2. Click **Create a new filter**.
3. In **From**, type one line that lists every sender inside `from:( )`, with `OR` in capital letters between addresses. Example:

   ```
   from:(dw@email.dailywire.com OR noreply@reply.statesman.com OR email.replies@newsletter.mobilize.us)
   ```

   Replace the example addresses with your own senders. Add only senders whose mail is all newsletter content. Leave out banks, shops, and anything that sends account or login mail.
4. Click **Create filter**.
5. Check **Apply the label**, choose **New label**, and name it `newsletter`.
6. Check **Skip the Inbox (Archive it)**.
7. Check **Also apply filter to matching conversations** to include mail that already arrived.
8. Click **Create filter**.

The next newsletter should appear under the `newsletter` label and not in the Inbox.

### Step 2: Get a Gemini API key

AI Studio creates a default project and a key when you first sign in ([API key docs](https://ai.google.dev/gemini-api/docs/api-key#google-cloud-projects)). You will make one new key in the billed project now. You will remove the default key in Step 8, after the script works.

1. Open the [AI Studio Projects page](https://aistudio.google.com/projects). Find the project whose **Billing Tier** column shows a paid tier, not Free. In a fresh account that is usually **Default Gemini Project**. Write down its name. If no project shows a paid tier, the billing steps above did not finish. Redo them on this page.
2. Open [AI Studio API keys](https://aistudio.google.com/api-keys) and click **Create API key**. In the dialog, pick the project from step 1. If the dialog asks for a key name, enter `extry-extry` so you can tell this key from the default one later. Create the key.
3. Copy the new key and store it in your password manager. Do not paste it into chat, a file, a doc, or this repository.
4. Leave the default key in place for now.

### Step 3: Create the Apps Script project

1. Open [script.google.com](https://script.google.com/) and click **New project**.
2. Click the title **Untitled project** and rename it `Newsletter Briefing`.
3. Delete the default code in `Code.gs`.
4. Open [src/Code.gs](src/Code.gs) on GitHub, copy the whole file, and paste it into `Code.gs`.
5. The `CONFIG` block already sets `model: 'gemini-3.5-flash-lite'`, the lowest-cost model in the spec. Leave it as is. The ID comes from the [Gemini model list](https://ai.google.dev/gemini-api/docs/models). If Google retires the model, copy a current Flash-Lite ID from that page.
6. Save with Ctrl+S.

The model is set in `CONFIG`, not in Script Properties. Only `GEMINI_KEY` goes there.

### Step 4: Store the API key as a Script Property

1. In the Apps Script editor, click the gear icon for **Project Settings**.
2. Scroll to **Script Properties** and click **Add script property**.
3. Name: `GEMINI_KEY`. Value: the key from Step 2.
4. Click **Save script properties**.

### Step 5: Set the time zone

1. In **Project Settings**, find **Time zone** and choose `America/Chicago`. The triggers use this setting to decide when the 6 a.m., 10 a.m., and 5 p.m. hours happen.

### Step 6: Test by hand

1. You are still on the Project Settings page. Click **Editor** in the left sidebar to go back to the code.
2. In the bar above the code, find the **Run** button, the **Debug** button, and the dropdown next to them that shows a function name. Open that dropdown and choose `briefing`, then click **Run**. Ignore the blue **Deploy** button at the top right. The script runs from the editor and does not need a deployment.
3. The first run asks for permissions. Review each one and approve it. The script reads Gmail, sends mail, and calls the Gemini API.

   ![Google consent screen listing four permissions: Gmail, external service, send email, and run when not present](docs/script-permissions.png)

   The script needs all four permissions. Each one comes from a call in the code, and Google assigns each call a fixed scope:

   - **Read, compose, send, and permanently delete all your email from Gmail.** The script uses `GmailApp` to read newsletters. That is wildly broad, and the script only reads mail. It is still the only way to give `GmailApp` access. Every `GmailApp` method requires the full `https://mail.google.com/` scope, so the choice is all or nothing ([GmailApp reference](https://developers.google.com/apps-script/reference/gmail/gmail-app)).
   - **Connect to an external service.** `UrlFetchApp` sends the newsletter text to the Gemini API. It requires `script.external_request` ([UrlFetchApp reference](https://developers.google.com/apps-script/reference/url-fetch/url-fetch-app)).
   - **Send email as you.** `MailApp` sends the briefing and the failure notice. It requires `script.send_mail` ([MailApp reference](https://developers.google.com/apps-script/reference/mail/mail-app)). Full Gmail access already includes sending, so this line adds no extra power.
   - **Allow this application to run when you are not present.** `ScriptApp` creates the three daily triggers. It requires `script.scriptapp` ([ScriptApp reference](https://developers.google.com/apps-script/reference/script/script-app)).
4. Check your inbox for a briefing email. If no new mail has reached the `newsletter` label since the last run, the script sends nothing. To run a fresh test on mail you have already seen, open **Project Settings > Script Properties**, set `LAST_RUN` to `0`, save, and run `briefing` again. A value of `0` makes the run look back 12 hours, as it does on a first run. The script creates `LAST_RUN` during the first run. A run moves it forward to the end of the window. If a briefing cannot fit every message, the run moves `LAST_RUN` back to just before the first message it left over, so that message arrives in the next briefing. You can also label one newsletter by hand and run again.
5. Open **Executions** in the left sidebar to see the log of each run. Errors show there.

### Step 7: Create the schedule

1. In the same bar above the code, open the function dropdown, choose `setupTriggers`, and click **Run**.
2. Click the clock icon in the left sidebar, labeled **Triggers**. You should see three `briefing` triggers. The overview list does not show their times.
3. Click into each trigger to see its time. Google shows an hour window, not a minute. Expect "6am to 7am," "10am to 11am," and "5pm to 6pm," all in the America/Chicago time zone you set in Step 5.

The script asks for minute 5 of each hour, but Google runs the trigger within 15 minutes either side of that minute, so a briefing can arrive a little before or after 6:05, 10:05, or 5:05 ([ClockTriggerBuilder reference](https://developers.google.com/apps-script/reference/script/clock-trigger-builder)). Google does not offer an exact time for a recurring trigger. The timing does not affect what the briefing contains, because each run covers all newsletters since the last successful run. To see when a run actually started, open **Executions** in the left sidebar.

### Step 8: Delete the old key and rename the project (after Steps 6 and 7 pass)

Do this only after a briefing arrives from the Step 6 test. Until then, the old key is your fallback.

In the usual case you now have one project, **Default Gemini Project**, with two keys: the old default key and the key you made in Step 2. The project holds your billing and your new key, so keep it. Do not click **Remove project** in the project details. Removing the project deletes both keys.

1. Open the [AI Studio API keys](https://aistudio.google.com/api-keys) page. You will see two keys. The older one is the default key. The newer one is the key from Step 2.
2. Delete only the older key. The key in Script Properties is the newer one. Deleting a key does not delete its project or its billing account.
3. Optional: rename the project so it no longer says "Default." Google's docs say you rename it from the **Projects** view in AI Studio ([API key docs](https://ai.google.dev/gemini-api/docs/api-key#google-cloud-projects)).
   1. Open the [AI Studio Projects page](https://aistudio.google.com/projects).
   2. In the row for **Default Gemini Project**, click the three-dot menu at the far right of the row, to the right of the billing account name (for example, **My Billing Account**).
   3. Choose **Rename project**, change the name to `extry-extry`, and save.

   The project name is a label. No Google API uses it, and the project ID and number stay the same, so your key keeps working ([Resource Manager docs](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects)).

## Keep secrets out of the repository

[.gitignore](.gitignore) ignores common secret file names. It covers `.env` files, `*.key`, `*.pem`, `secrets/`, `credentials*.json`, `token*.json`, `.clasprc.json`, and `*.local.*` files. The one exception is `.env.example`, which may be committed with placeholder values only.

Check a path before you commit it with `git check-ignore -v <path>`. The command prints the rule that matches. It prints nothing when the file is not ignored.

`.gitignore` is a backstop. Keep the key in Script Properties. Never print it in a log or put it in a comment. If a key leaks, delete it in [AI Studio](https://aistudio.google.com/api-keys), create a new one, and update `GEMINI_KEY`.

## Troubleshooting

- **No briefing arrived.** A run sends nothing when the `newsletter` label has no mail since the last run, or when none of that mail has text left after cleaning, so an empty window is normal. After three such runs in a row, the script emails one fixed alert that says 24 hours passed with no news. The alert sends once per streak. A run that finds mail and sends a briefing or a skip notice clears the count. A Gemini error leaves the count as it is. If you expected mail, check the Gmail filter from Step 1. Then open **Executions** in the left sidebar. A run that did not happen, or that stopped with an error, shows there.
- **The briefing has a "Seen N newsletters" line above Sources.** N counts every message the run read. The line also counts repeats merged into one, messages with no text after cleaning, and messages that were not reached. Messages not reached this run arrive in a later briefing. A run reads at most 120 threads. The line says when more matched, and those extra threads are not read or carried over.
- **The run stopped early.** A run stops reading and calling Gemini after 4.5 minutes, so Apps Script does not cut it off at six. Messages not reached arrive in the next briefing. Executions logs the elapsed time after each phase (`collect`, `extract`, `cluster`, `brief`, `send`). Use those times to tune `timeBudgetMs`.
- **A failure email arrived.** Gemini returned an error, such as a bad key, a bad model ID, or a billing problem. The script does not advance `LAST_RUN`, so the next run covers the same window. Read the cause in the Executions log.
- **A "Newsletter briefing skipped" email arrived.** Either Gemini found no news stories in the messages it read, or it answered the briefing request with no text, usually because it blocked the content.
- **A "Newsletter briefing failed" email says Gemini gave no readable story list.** The first chunk returned malformed JSON twice. The next run retries the same window. Messages not reached this run arrive in the next briefing. The email gives the reason Gemini reported. Check Executions if it happens often.
- **The failure email reports HTTP 404.** The `model` value does not match a current model. Copy the ID again from the [model list](https://ai.google.dev/gemini-api/docs/models).
- **The permissions prompt keeps returning.** Run the function once from the editor and approve every item on the screen.
- **AI Studio or project creation fails for a Workspace user.** Send your admin the admin steps above. The error messages and their fixes are listed in the [AI Studio Workspace guide](https://aistudio.google.com/docs/workspace#project-creation-errors).

## Maintenance

- To add a newsletter, edit the **From** field of the Gmail filter.
- To stop briefings, open **Triggers** and delete all three triggers.
- To change the times, edit `setupTriggers` in the script and run it again. It removes the old triggers before it creates new ones.
- Check the Sources list in a briefing now and then. Confirm the filter still matches only newsletters.
- When you change the script, bump `VERSION` at the top. Its format is `v1.YYYYMMDD.N`. Every digest ends with the version, so you can tell whether the copy pasted into Apps Script is current.
- Every digest also ends with a small gray link to the project page. To change where it points, edit `footerUrl` in the `CONFIG` block.
- To test the email formatting, run `rspec` in this folder. It needs Ruby, RSpec, and Node.js. The specs run `src/Code.gs` with stubbed Google services, so they send no mail and call no API.

## Future work

- [Test plan for a higher-cost model](docs/model-upgrade-test-plan.md): compare Flash-Lite with a Flash or Hydrogen model before you change the default.
