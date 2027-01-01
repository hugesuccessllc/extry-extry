# Newsletter Briefing: Build Spec

## Goal

Newsletters are routed out of the inbox by Gmail filters. A script runs three times a day, reads the newsletters that arrived since the last run, summarizes them with the Gemini API, and emails one briefing to the account owner. Each item in the briefing names its source sender and email subject.

Schedule: 6:05 a.m. (overnight news), 10:05 a.m. (that day's news), and 5:05 p.m. (stragglers), America/Chicago, every day.

## Components

1. Gmail filter: applies the `newsletter` label and skips the inbox.
2. Apps Script project: reads the label, builds the corpus, calls Gemini, emails the briefing.
3. Three time-driven triggers: near 6:05 a.m., 10:05 a.m., and 5:05 p.m.
4. Gemini API key from a billed Google Cloud project.

## Step 1: Gmail label and filter (account owner)

1. Gmail → Settings → See all settings → Filters and Blocked Addresses → Create a new filter.
2. In **From**, enter newsletter senders joined with ` OR `, e.g. `news@example.com OR digest@example.org`. Only add senders whose mail is all newsletter content.
3. Click **Create filter**.
4. Check **Apply the label** → **New label** → name it `newsletter`.
5. Check **Skip the Inbox (Archive it)**.
6. Check **Also apply filter to matching conversations** to include existing mail.
7. Click **Create filter**.

Acceptance: a test newsletter appears under the `newsletter` label and not in the Inbox.

## Step 2: Gemini API key

1. In Google AI Studio, sign in with the account that owns the inbox. If the account is a Workspace account, use a project in that Workspace.
2. Create or select a Google Cloud project with billing enabled. Paid-tier use is not used to improve Google products.
3. Create an API key for that project. Copy it. Do not paste it into chat, a file, or a shared doc.

## Step 3: Apps Script project

1. script.google.com → **New project** → name it `Newsletter Briefing`.
2. Replace the default code with the script in Step 4.
3. Project Settings (gear) → **Script Properties** → add:
   - `GEMINI_KEY`: the API key from Step 2.
   - `LAST_RUN`: leave unset on first run. The script handles the default.

## Step 4: Script

The script lives in [src/Code.gs](src/Code.gs). Copy the whole file into `Code.gs` in the Apps Script project. That file is the only copy of the script in this repository.

Notes on the script:

- Apps Script triggers run within a window around the requested minute, not at the exact minute.
- Timezone comes from the project's setting. Set it to America/Chicago: Project Settings → Time zone.
- Emails are sent to the account running the script.

## Step 5: Initialize and test

1. Set the project timezone to America/Chicago.
2. Select `briefing` and click **Run**. Approve the requested permissions after reviewing them.
3. Check the inbox for a briefing. If the label has no recent mail, nothing is sent. To force a test, label one newsletter manually and run again.
4. Run `setupTriggers` once. Confirm three triggers exist under Triggers (clock icon).

## Acceptance criteria

- Newsletter mail skips the Inbox and carries the `newsletter` label.
- Each briefing email arrives near 6:05 a.m., 10:05 a.m., and 5:05 p.m. Central.
- The briefing leads with the stories covered by the most distinct sources, then groups the rest by topic, and cites each with a bracketed number.
- The Sources list gives the real sender and subject for every number cited.
- The email ends with a small gray footer that shows the script version and a link to the project page, set by `CONFIG.footerUrl`. The summary itself still contains no links.
- The email renders topic headings, bullets, and bold text. No raw `**` or leading `*` characters show. A plain-text version is included for clients that do not show HTML.
- No links or 6–8 digit numbers appear in the summary.
- Account, login, or security mail is not in the corpus. Verify by checking that no such sender is in the filter.
- If Gemini fails, the owner gets a failure email, and the next run covers the same window.
- If no newsletter arrived since the last run, nothing is sent and Gemini is not called. The next run starts from now.
- No newsletter in the window is dropped silently. Skipped counts appear in the footer.
- Each run finishes within the Apps Script time limit.

## Out of scope

- Slack or any other posting.
- Multiple users. Each user repeats this spec in their own account.
- Campaign accounts: mailboxes that belong to a campaign or company. Newsletters from other people's campaigns are in scope.
- Paid-subscription content beyond what the newsletter itself sends.

## Maintenance

- To add a newsletter, edit the filter's From field.
- To stop briefings, delete the triggers under Triggers.
- To change the times, delete and re-create the triggers with `setupTriggers`.
- Review the Sources list periodically to confirm the filter still matches only newsletters.