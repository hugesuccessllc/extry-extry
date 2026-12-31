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
   - `MODEL_NAME`: a current Gemini model name from AI Studio (set in the script constant if preferred).
   - `LAST_RUN`: leave unset on first run. The script handles the default.

## Step 4: Script

```javascript
const CONFIG = {
  label: 'newsletter',
  maxThreads: 60,              // cap per briefing
  maxCharsPerEmail: 3000,      // cap per message body sent to the model
  model: 'MODEL_NAME',         // replace with a current Gemini model name
  defaultLookbackHours: 12,    // used only on the first run
  recipient: Session.getActiveUser().getEmail(),
};

// Remove links and long digit runs before any text leaves Gmail.
function scrub(text) {
  return text
    .replace(/https?:\/\/\S+/gi, '[link removed]')
    .replace(/\b\d{6,8}\b/g, '[number removed]');
}

function briefing() {
  const props = PropertiesService.getScriptProperties();
  const now = Date.now();
  const lastRun = Number(props.getProperty('LAST_RUN') || 0);
  const sinceMs = lastRun || now - CONFIG.defaultLookbackHours * 3600 * 1000;
  const since = Math.floor(sinceMs / 1000);

  const threads = GmailApp.search(
    `label:${CONFIG.label} after:${since}`, 0, CONFIG.maxThreads);

  if (threads.length === 0) {
    props.setProperty('LAST_RUN', String(now));
    return; // send nothing when there is nothing new
  }

  // Build the numbered source list from real metadata, not from model output.
  const sources = [];
  let corpus = '';
  threads.forEach(thread => thread.getMessages().forEach(msg => {
    if (msg.getDate().getTime() < sinceMs) return;
    const n = sources.length + 1;
    sources.push({ n, from: msg.getFrom(), subject: msg.getSubject(),
                   date: msg.getDate() });
    corpus += `\n[${n}] From: ${msg.getFrom()} | Subject: ${msg.getSubject()}\n` +
      scrub(msg.getPlainBody()).slice(0, CONFIG.maxCharsPerEmail) + '\n';
  }));

  const prompt =
    'Write a short briefing of these newsletter emails. Group related items by ' +
    'topic. One or two sentences per item. Flag anything time-sensitive. ' +
    'Cite each item with its bracketed number, like [3]. ' +
    'Do not quote or summarize account, security, or login messages. ' +
    'Do not include links.\n' + corpus;

  const res = UrlFetchApp.fetch(
    `https://generativelanguage.googleapis.com/v1beta/models/${CONFIG.model}:generateContent` +
    `?key=${props.getProperty('GEMINI_KEY')}`,
    { method: 'post', contentType: 'application/json', muteHttpExceptions: true,
      payload: JSON.stringify({ contents: [{ parts: [{ text: prompt }] }] }) });

  if (res.getResponseCode() !== 200) {
    // Do not advance LAST_RUN, so the next run retries the same window.
    MailApp.sendEmail(CONFIG.recipient, 'Newsletter briefing failed',
      'Gemini returned HTTP ' + res.getResponseCode() + '. The next run will retry.');
    return;
  }

  const summary = JSON.parse(res.getContentText())
    .candidates[0].content.parts[0].text;

  const sourceList = sources.map(s =>
    `[${s.n}] ${s.from} — "${s.subject}" (${Utilities.formatDate(
      s.date, Session.getScriptTimeZone(), 'MMM d, h:mm a')})`
  ).join('\n');

  const body = summary + '\n\nSources\n' + sourceList;
  const period = Utilities.formatDate(new Date(now),
    Session.getScriptTimeZone(), 'MMM d, h:mm a');

  MailApp.sendEmail(CONFIG.recipient,
    `Newsletter briefing — ${period}`, body);

  props.setProperty('LAST_RUN', String(now));
}

function setupTriggers() {
  // Remove old triggers for this function first.
  ScriptApp.getProjectTriggers().forEach(t => {
    if (t.getHandlerFunction() === 'briefing') ScriptApp.deleteTrigger(t);
  });
  // 6:05 a.m.: overnight news. 10:05 a.m.: that day's news. 5:05 p.m.: stragglers.
  [6, 10, 17].forEach(hour => {
    ScriptApp.newTrigger('briefing').timeBased().everyDays(1)
      .atHour(hour).nearMinute(5).create();
  });
}
```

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
- The briefing groups items by topic and cites each with a bracketed number.
- The Sources list gives the real sender and subject for every number cited.
- No links or 6–8 digit numbers appear in the summary.
- Account, login, or security mail is not in the corpus. Verify by checking that no such sender is in the filter.
- If Gemini fails, the owner gets a failure email, and the next run covers the same window.
- If the label is empty, nothing is sent.

## Out of scope

- Slack or any other posting.
- Multiple users. Each user repeats this spec in their own account.
- Campaign or work mailboxes.
- Paid-subscription content beyond what the newsletter itself sends.

## Maintenance

- To add a newsletter, edit the filter's From field.
- To stop briefings, delete the triggers under Triggers.
- To change the times, delete and re-create the triggers with `setupTriggers`.
- Review the Sources list periodically to confirm the filter still matches only newsletters.