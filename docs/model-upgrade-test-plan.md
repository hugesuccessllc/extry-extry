# Plan: test a higher-cost Gemini model against Flash-Lite

Goal: decide whether a more expensive model is worth its cost for the briefing. The default stays `gemini-3.5-flash-lite` until this test says otherwise.

Candidates: `gemini-3.8-flash` or `gemini-3.6-flash` (same price, $0.75 input and $3.75 output per 1M tokens until December 31, 2026, then $1.50 and $7.50), and Hydrogen or Helium ($1.50 and $7.50 per 1M tokens). Use Flash-Lite as the baseline.

Step 1. Save five to ten real batches from different days. Include a heavy day, a quiet day, and one with a time-sensitive item.

Step 2. Run each batch through the spec's prompt in AI Studio with each model. Keep the prompt and the corpus identical.

Step 3. Strip model names and label the outputs A and B before scoring.

Step 4. Score each output on the spec's acceptance criteria: citations match real senders and subjects, items are grouped by topic, time-sensitive items are flagged, and no links or 6 to 8 digit numbers appear.

Step 5. Record token counts from AI Studio for each run. Compare the measured cost per day with the estimates in the README.

Decision rule, set before the test: upgrade only if Flash-Lite fails a citation check or misses a time-sensitive item in two or more batches.

If the upgrade wins, change the `model` line in the spec's `CONFIG` block and the README step that names the model. Then rerun the schedule check.

Watch the date. Flash prices double on January 1, 2027, so a test run after that date costs twice the 2026 rate.

Open questions: whether the corpus needs to be captured from the live script or can be copied by hand, and how many batches are enough to trust the result.
