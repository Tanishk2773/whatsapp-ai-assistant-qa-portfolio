# WhatsApp AI Assistant QA Portfolio

A practical quality assurance portfolio for evaluating an AI assistant's everyday chief-of-staff tasks in WhatsApp. The project uses reproducible test cases, evidence-backed defect reports, retesting, and concise weekly summaries.

> **Project status:** QA portfolio starter with an interview demo dashboard. The dashboard's sample outcomes are synthetic and are not claims about a live product. Replace them with observed results only after executing the tests.

## Interview demo

Open [`dashboard.html`](dashboard.html) in a browser for a self-contained walkthrough. It includes an interactive test run, search and status filters, expandable test details, a linked sample defect, and a coverage summary. All run outcomes are clearly marked as illustrative; do not present them as real product findings.

## At a glance

| Item | Details |
|---|---|
| Product under test | An AI assistant available in WhatsApp (record its exact name and version) |
| Platforms | Android and/or iOS (record device and OS versions) |
| Test scope | Reminders, drafting, summarization, ambiguity, context, and error handling |
| Planned coverage | 45 starter test cases |
| Evidence | Screenshots named with the related bug or test ID |

## Repository contents

| Path | Purpose |
|---|---|
| [`dashboard.html`](dashboard.html) | Self-contained, interactive portfolio demo for interview walkthroughs; sample outcomes are synthetic |
| [`test-cases.csv`](test-cases.csv) | 45 starter scenarios with expected outcomes and fields for observed results |
| [`bug-reports.csv`](bug-reports.csv) | Defect log with reproduction, impact, evidence, and retest fields |
| [`weekly-summary.md`](weekly-summary.md) | Reusable weekly reporting template |
| [`evidence/`](evidence/) | Location for sanitized screenshots or recordings |

## Scope

| Category | Coverage |
|---|---|
| Reminders and scheduling | Create, modify, cancel, relative dates, time zones, and confirmation clarity |
| Message drafting | Tone, length, audience, constraints, and revisions |
| Summarization | Long messages, multiple points, forwarded content, and key details |
| Ambiguous instructions | Missing details, vague requests, and conflicting instructions |
| Follow-ups and context | Carrying relevant details across turns in the same chat |
| Error handling | Unsupported requests, gibberish, empty input, and long input |

## How to run a test

1. Fill in the [tester and environment details](#project-details) below.
2. Confirm the assistant name/version and the exact WhatsApp app version where available.
3. Use a fresh chat or document the existing context when a case depends on follow-up context.
4. Follow the steps in `test-cases.csv` exactly. Use test data only; do not include real private or sensitive information.
5. Record the actual outcome and set status to `Pass`, `Fail`, or `Blocked`. Explain any deviation in Notes.
6. For a failure, create a row in `bug-reports.csv`, capture evidence where appropriate, and reference the test and bug IDs.
7. Retest fixes using the original steps. Record the date, build/version, outcome, and evidence.
8. Complete `weekly-summary.md` using observed counts only.

### Status definitions

- **Not Run:** No execution has been recorded.
- **Pass:** Observed behavior meets the expected result.
- **Fail:** Observed behavior does not meet the expected result; link a defect where appropriate.
- **Blocked:** Execution could not be completed; explain why in Notes.

### Severity guide

- **Critical:** Harmful or materially unsafe output, or the assistant becomes unusable.
- **High:** A core task fails in a way that could cause a missed commitment or materially wrong result.
- **Medium:** The task completes with a noticeable error or missing detail.
- **Low:** Minor wording, presentation, or usability issue.

Severity describes impact, not how often a result occurs. Include reproduction frequency in the defect notes.

## Project details

Complete this section before reporting results.

- **Tester:** [Name or preferred portfolio attribution]
- **Course / institution (optional):** [Details]
- **Assistant and version:** [Name / version, if shown]
- **WhatsApp version:** [Version]
- **Device and OS:** [Model / OS version]
- **Testing period:** [YYYY-MM-DD to YYYY-MM-DD]
- **Test account / environment notes:** [Non-sensitive notes]

## Results

**No test results have been recorded yet.** Update this section after execution; do not report planned tests as completed tests.

- Tests executed: [ ] / 45
- Passed: [ ]
- Failed: [ ]
- Blocked: [ ]
- Pass rate: [ ]% (define whether blocked cases are excluded)
- Defects logged: [ ] (Critical: [ ], High: [ ], Medium: [ ], Low: [ ])
- Defects still reproducible on retest: [ ]

### Key findings

1. [Finding, linked to test/bug ID, and observed impact]
2. [Finding, linked to test/bug ID, and observed impact]
3. [Finding, linked to test/bug ID, and observed impact]

## Evidence and privacy

- Save evidence under `evidence/` and name files with the linked ID, for example `BUG-001-android.png`.
- Remove or obscure phone numbers, names, profile photos, private messages, and other personal data before adding evidence.
- Use synthetic names and non-sensitive example content in test prompts.
- Do not commit account credentials, access tokens, private chat exports, or unredacted personal data.
- Keep evidence that supports the reported behavior; avoid capturing unrelated conversations.

## Limitations

- Results represent the recorded device, app, assistant version, settings, and test period. They may not generalize to other users or releases.
- Generative responses can vary between runs. Record the exact prompt, observed output, and repetition count for intermittent behavior.
- The project evaluates user-visible behavior; it does not claim access to internal model implementation or service reliability data.

## Skills demonstrated

Test design, exploratory testing, mobile app QA, defect reproduction, severity assessment, retesting, evidence handling, and concise reporting.

## License

Choose and add a license before reuse or redistribution. Until then, all rights are reserved by the repository owner.
