# Automation Requests

An n8n workflow that collects recurring tasks from internal teams, has Claude assess their automation potential, and applies fixed rules before a request reaches the backlog for human approval.

**Stack:** n8n · Airtable · Claude API · JavaScript · JSON

Teams submit their requests in German through an Airtable form, and the AI writes its suggestions in German. Field names, status values, code, and the decision log are in English.

## The Problem

Ideas for automation usually arrive as a short description: "Every Monday I copy data from three tools into a report." Before anyone builds something, someone has to decide whether the task is worth automating, what kind of solution fits, and whether personal data is involved.

Done by hand, this takes time and every request gets judged a little differently. Handing the whole decision to a language model is not a good answer either. Its assessment can be wrong, and some requests should never be sent to a model in the first place.

This workflow prepares the assessment and keeps the decision with fixed rules and a person.

## The Workflow

1. Load up to five new requests from Airtable.
2. Set them to `Processing` so a second run does not pick them up.
3. Run a pre-check without AI: sensitive data ticked in the form, a sensitive topic in the text such as illness or salary, or a description under 80 characters. Any of these sends the request to `Needs Review`.
4. Send the remaining requests to Claude, which returns feasibility, a suggested approach, an automation idea, risks, a confidence value, and a sensitive data flag as JSON.
5. Check the answer and apply the decision rules.
6. Write the status, the AI fields, and a decision log back to the request.
7. Set requests that were stuck in `Processing` for more than 30 minutes to `Error`.

Airtable calculates hours per month and a priority score, so the approved backlog sorts itself.

![Automation Requests workflow in n8n](images/n8n-workflow.png)

### Workflow overview

| Step | Node | Purpose |
|---|---|---|
| 1 | Schedule Trigger | Runs every 5 minutes when the workflow is active |
| 2 | Get New Requests | Loads new requests and requests stuck in `Processing` |
| 3 | Check Status | Separates new requests from stuck ones |
| 4 | Set Processing | Locks the request before it is processed |
| 5 | Pre-Check | Applies the rules that run before any AI call |
| 6 | AI Allowed? | Sends the request to Claude or straight to review |
| 7 | Set Needs Review (Pre-Check) | Records the review reason when the AI is not called |
| 8 | Assess Request | Asks Claude for a structured assessment |
| 9 | Decide | Checks the answer and applies the decision rules |
| 10 | Write Result | Writes the result back to Airtable |
| 11 | Set Error (Timeout) | Closes requests that were left in `Processing` |

## Design Decisions

The model call is the easy part. The design work was deciding what Claude may see, what it may suggest, and what happens when its answer cannot be used.

**Let Claude suggest, not decide.** Claude never sets the status. It returns a suggestion, and the `Decide` node applies fixed rules: an unusable answer becomes `Error`, a sensitive data flag or a confidence below 0.7 becomes `Needs Review`, and everything else becomes `Proposed`. Confidence is the model's own estimate, so it is only an extra signal. The rules are the actual safeguard.

**Check for sensitive data before the AI call.** The form asks whether a task involves health or other sensitive personal data. If it does, or if the text contains a word from a fixed German word list, the request goes to review and is never sent to Claude. The list checks for word stems such as krank, Diagnose, Gehalt, or Kündigung, so krank also matches Krankheit. Claude's own sensitive data flag is a second check for requests that the first two miss.

**Keep calculations out of the model.** Hours per month and the priority score are Airtable formulas. Claude only rates feasibility as High, Medium or Low, and a fixed factor turns that rating into a score.

**Check every answer.** The response must be valid JSON, every value must match the options in Airtable, and confidence must be a number between 0 and 1. If anything fails, the request is set to `Error` with a reason, and the raw answer is kept for debugging.

| Rule | Condition | Result |
|---|---|---|
| 1 | Sensitive data ticked in the form | `Needs Review`, AI not called |
| 2 | Sensitive word in the text | `Needs Review`, AI not called |
| 3 | Description under 80 characters | `Needs Review`, AI not called |
| 4 | Unusable answer or API error | `Error` |
| 5 | Claude flags sensitive data | `Needs Review` |
| 6 | Confidence below 0.7 | `Needs Review` |
| 7 | All checks passed | `Proposed` |
| Timeout | Request left in `Processing` for more than 30 minutes | `Error` |

**Record why.** Every request gets a decision log with the rule that applied, the prompt version, and the time, for example `Rule 7: all checks passed (confidence 0.75) -> Proposed | prompt v2 | 2026-12-20 14:58`.

**Do not lose requests.** If the Claude call fails, n8n tries it up to three times before the request moves to `Error`. The other requests in the same run continue. If a run stops halfway, the next run finds requests left in `Processing` for more than 30 minutes and sets them to `Error`.

## Request Data

The workflow uses one Airtable table, `Requests`. A form view feeds it, and filtered views show new requests, pending approvals, reviews, and errors.

Key fields:

| Field | Purpose |
|---|---|
| Task Name, Description | What the team does today |
| Team, Tools Involved | Context for the assessment |
| Frequency, Minutes per Run | Used to calculate hours per month |
| Sensitive Data | Checkbox in the form; stops the AI call |
| Status | `New`, `Processing`, `Proposed`, `Needs Review`, `Error`, `Approved`, `Rejected` |
| Automation Feasibility, Suggested Approach | Claude's assessment |
| Automation Idea, Risks | Claude's suggestion in German |
| AI Confidence | Claude's confidence between 0 and 1 |
| Hours per Month, Priority Score | Airtable formulas |
| Review Reason, Error Reason | Why a request needs a person or failed |
| Decision Log | Rule, prompt version, and time |
| AI Raw Response | Claude's unedited answer |

The sample requests are included in `sample-requests.csv`.

## Tested Scenarios

I tested every path with fictional requests. Two of them were submitted through the form.

| Request | What the test covers | Status | Rule |
|---|---|---|---|
| Krankmeldungen ablegen | Sensitive data ticked in the form | `Needs Review` | 1, AI not called |
| Gehaltsgespräche führen | Salary mentioned, not ticked in the form | `Needs Review` | 2, AI not called |
| Diverse Sachen mit Tabellen | Description with 61 characters | `Needs Review` | 3, AI not called |
| Wiedereingliederung planen | Mentions illness and diagnoses, not ticked in the form | `Needs Review` | 2, AI not called |
| Mutterschutzfristen eintragen | Sensitive topic without a listed word, not ticked | `Needs Review` | 5, flagged by Claude |
| Reisekosten prüfen | Vague description, confidence 0.6 | `Needs Review` | 6 |
| Kundenfeedback aus Umfragen clustern | Suggested approach: Workflow + AI | `Proposed` | 7 |
| Pipeline report, invoices, onboarding accounts | Rule-based tasks | `Proposed` | 7 |
| Jährliche Lieferantenverhandlung vorbereiten | Task based on meetings and negotiation | `Proposed` as Not suitable | 7 |
| Pipeline report, earlier run | Claude returned broken JSON | `Error` | 4 |
| Any request with an invalid model ID | API error after three attempts | `Error` | 4 |
| Request left in `Processing` | Run stopped halfway | `Error` | Timeout |

"Not suitable" stays `Proposed` on purpose. The suggestion is not to automate the task, and a person confirms that.

![Pending approval view in Airtable](images/airtable-pending-approval.png)

## Setup

1. Create an Airtable base with a `Requests` table and the fields above, or import `sample-requests.csv` and set the field types.
2. Import `workflow.json` into n8n.
3. Connect your own Airtable personal access token and Anthropic API key. The token only needs `data.records:read`, `data.records:write`, and `schema.bases:read` for this base.
4. Select your base and table in the five Airtable nodes.
5. Run the workflow manually, or activate it to check for new requests every 5 minutes.

The workflow and sample data are anonymized for portfolio use. The workflow export does not include credentials.

## Possible Extensions

Notifications are not part of this version. A Slack message or email to the reviewer when a request lands in `Needs Review` would be the obvious next step, and a message to the requester once a suggestion is approved.

Vague requests currently go to review. Claude could instead draft one or two follow-up questions for the requester, so the request comes back with enough detail for an assessment.

Over time, the decision log could also show how often people overrule the suggestion, which would help to adjust the prompt and the confidence threshold.

## Scope

This version prepares the assessment. It does not build or start any automation, and approval happens manually in Airtable.

The pre-check looks for sensitive topics, not for personal identifiers such as names or email addresses, so the form asks teams not to enter real names or confidential data. The word list only finds the words on the list. A sensitive request written in other words passes the pre-check and depends on Claude's flag. The list can also catch harmless requests, which then go to review. If a request is set back to `New` and processed again, fields from the earlier run that the new result leaves empty are not cleared. The test set is small and fictional, so it shows that every path works, not how accurate the assessments are on real requests.
