# Automation Requests

An n8n workflow that collects recurring tasks from internal teams, has Claude assess their automation potential, and applies fixed rules before a request reaches the backlog for human approval.

**Stack:** n8n · Airtable · Claude API · JavaScript · JSON

Requests come in through a German Airtable form, and Claude writes its suggestions in German. Field names, status values, code, and the decision log are in English.

## The Problem

Ideas for automation usually arrive as a short description: "Every Monday I copy data from three tools into a report." Someone has to decide whether the task is worth automating, what kind of solution fits, and whether personal data is involved.

Done by hand, every request gets judged a little differently. Handing the decision to a language model is not the answer either: its assessment can be wrong, and some requests should never reach a model.

This workflow prepares the assessment and leaves the decision to fixed rules and a person.

## The Workflow

New requests are locked, checked for sensitive data before any AI call, assessed by Claude, and checked again by fixed rules. Airtable calculates hours per month and a priority score, so the approved backlog sorts itself.

![Automation Requests workflow in n8n](images/n8n-workflow.png)

### Workflow overview

| Step | Node | Purpose |
|---|---|---|
| 1 | Schedule Trigger | Runs every 5 minutes when the workflow is active |
| 2 | Get New Requests | Loads up to five new or stuck requests |
| 3 | Check Status | Separates new requests from stuck ones |
| 4 | Set Processing | Locks the request before it is processed |
| 5 | Pre-Check | Applies the rules that run before any AI call |
| 6 | AI Allowed? | Sends the request to Claude or straight to review |
| 7 | Set Needs Review (Pre-Check) | Records why the AI was not called |
| 8 | Assess Request | Asks Claude for a structured assessment |
| 9 | Decide | Checks the answer and applies the decision rules |
| 10 | Write Result | Writes the result back to Airtable |
| 11 | Set Error (Timeout) | Closes stuck requests |

## Design Decisions

The model call is the easy part. The work was deciding what Claude may see, what it may suggest, and what happens when its answer is unusable.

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

**Let Claude suggest, not decide.** Claude never sets the status; the `Decide` node does, based on the rules above. Confidence is the model's own estimate, so it is only an extra signal.

**Check for sensitive data before the AI call.** A checkbox in the form and a fixed German word list (stems such as krank, Diagnose, Gehalt, or Kündigung) stop the request before anything is sent to Claude. Claude's own sensitive data flag is a second check for what the first two miss.

**Keep calculations out of the model.** Hours and priority are Airtable formulas. Claude only rates feasibility.

**Check every answer.** The response must be valid JSON with allowed values and a confidence between 0 and 1. Otherwise the request goes to `Error`, and the raw answer is kept for debugging.

**Record why.** Every request gets a decision log, for example `Rule 7: all checks passed (confidence 0.75) -> Proposed | prompt v2 | 2026-12-20 14:58`.

**Do not lose requests.** A failed Claude call is tried up to three times before the request moves to `Error`, and the other requests in the run continue. Requests left in `Processing` by a stopped run are closed by the timeout rule.

## Request Data

The workflow uses one Airtable table, `Requests`, with a form view and filtered views for new requests, pending approvals, reviews, and errors. The form asks for the task, team, tools, frequency, minutes per run, and whether sensitive data is involved. The workflow fills in Claude's assessment, the status, the review or error reason, the decision log, and Claude's raw answer.

The sample requests are included in `sample-requests.csv`.

## Tested Scenarios

I tested every path with fictional requests, two of them through the form.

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

"Not suitable" stays `Proposed` on purpose: a person confirms that the task should not be automated.

![Pending approval view in Airtable](images/airtable-pending-approval.png)

## Setup

1. Create an Airtable base with a `Requests` table and the fields above, or import `sample-requests.csv` and set the field types.
2. Import `workflow.json` into n8n.
3. Connect your own Airtable personal access token (`data.records:read`, `data.records:write`, `schema.bases:read`) and Anthropic API key.
4. Select your base and table in the five Airtable nodes.
5. Run the workflow manually, or activate it to check for new requests every 5 minutes.

The workflow and sample data are anonymized for portfolio use. The workflow export does not include credentials.

## Possible Extensions

Notifications by Slack or email, follow-up questions from Claude for vague requests, and tracking how often people overrule the suggestion to tune the prompt and threshold.

## Scope

This version prepares the assessment. It does not build or start any automation, and approval happens manually in Airtable.

The pre-check looks for sensitive topics, not for personal identifiers such as names or email addresses, so the form asks teams not to enter real names or confidential data. The word list only finds listed words: a sensitive request written in other words depends on Claude's flag, and harmless requests can end up in review. If a request is processed again, fields from the earlier run that the new result leaves empty are not cleared. The test set is small and fictional, so it shows that every path works, not how accurate the assessments are.
