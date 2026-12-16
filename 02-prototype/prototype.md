# Juno PM — Jira-style weekly intake prototype

## Deliverable

Open [juno-demo.html](juno-demo.html) in a browser. The original Jira-style experience described below is historical; the v2.4.0 companion demo focuses on evaluation and failure handling. The file is self-contained and works offline, with no installation, account connection, external assets, network requests, live writes or notifications. This is a Jira-inspired prototype, not the Jira application or an Atlassian product.

## Experience

A Jira-style application shell brings together the KAN project sidebar, blue navigation, issue table, status badges, issue detail views, reviewer avatars and a comment activity stream.

| View | What it shows | Interactions |
| --- | --- | --- |
| Weekly dashboard | Illustrative week of 30 November–6 December 2026; eligible intake, clarification needs, potential duplicates, human handoffs; weekly signals and recent activity | Open tickets, read the saved comment, enter the review workflow |
| Intake tickets | KAN-4/5/6 synthetic summaries in a Jira-style table | Search by key or summary; filter by Juno assessment; open issue details |
| Ticket detail | Description, Juno assessment, Idea status, test labels, reviewer and read-only fields | Navigate to related tickets or the review workflow |
| Posted comment | The saved KAN-5 clarification, displayed in a Jira-style comment stream with @Configured PM highlighted | Open the locally reproduced KAN-4 reference; inspect evidence and limitations |
| Review workflow | Intake, chronological matching, fixture PII redaction, editable draft, human handoff and permission gates | Run simulation, inject synthetic PII, screen the draft, approve or withhold gates, simulate publication and retry |
| Audit & insights | Local action trail, synthetic weekly signals, simulated receipt and separate historical test evidence | Download the session audit as JSON |

## Dataset and metrics

| Ticket | Synthetic request | Expected assessment |
| --- | --- | --- |
| KAN-4 | Export pipeline monitoring metrics to CSV | Needs business-impact evidence; historical-reference fixture with fictional deferral |
| KAN-5 | Download monitoring dashboard data for reporting | Potential duplicate of KAN-4; PM decides whether to consolidate |
| KAN-6 | Share customer pipeline diagnostics with external partner | Privacy/Legal/Security handoff; no external sharing authorization |

Fixture creation times are illustrative: 2 December 2026 at 08:00, 09:00 and 10:00 SGT respectively. They are not copied from Jira. KAN-4 precedes KAN-5 in this demonstration; KAN-5 is a newer related request when reviewing KAN-4. KAN-6 has a materially different workflow.

The dashboard opens with the prepared fixture assessments: 3 eligible records, 3 needing clarification, 1 potential duplicate and 2 human handoffs. Reporting overlap involves 2 of 3 fixtures. These are scenario counts, not actual customer trends or evidence of a newly executed run. The workflow counters represent the current simulated run separately.

KAN-1/2/3 are excluded as onboarding examples. PRODUCTION simulation excludes KAN-4/5/6 from intake metrics, matching and trend counts as synthetic test data; their reference views remain accessible for demonstration. No eligible production records means no production trend inference.

## Recorded comment evidence

A read-only Jira retrieval during this refinement returned one KAN-5 comment:

- Comment ID: **10000**.
- Author shown by Jira: **Configured PM**.
- Creation timestamp: **4 December 2026, 11:22 SGT**.
- The retrieved body contains a native mention for **@Configured PM** and the KAN-4 hyperlink.
- Original saved comment link retained privately.
- Original KAN-4 reference retained privately.

The prototype preserves the comment's text and renders the mention as a blue local chip. The historical hyperlink becomes local KAN-4 navigation. It omits the account identifier and remote avatar. Jira displays the authenticated human account as the author; the AI authorship disclaimer identifies Juno's contribution. This refinement did not publish or edit any Jira comment.

Limitations remain explicit: notification delivery is not verified; audience authorization was human-confirmed; the Sunday schedule is not activated. The prior controlled live test is separate from new demo actions.

### Reproduced comment

**Yara AI-PM Apprentice (Juno) | Intake review**

**Understanding of the ask**

Enterprise users reportedly need to download pipeline monitoring data for weekly management reporting (KAN-5). The specific reporting requirements and business impact remain unclear.

**Related historical Jira requests**

- KAN-4: Export pipeline monitoring metrics to CSV (verified reference retained privately)
- Relationship: Potential duplicate
- Confidence: High

Both requests address exporting pipeline monitoring data for operational reporting. KAN-4 contains more detailed requirements and a simulated previous deferral pending business impact evidence.

**Clarification needed from the requestor**

1. Does this request address the same reporting workflow as KAN-4? If not, what is different?
2. Are the data fields, filters, file format and access requirements documented in KAN-4 sufficient?
3. What measurable customer or operational impact justifies revisiting this request?
4. Is there a specific business dependency or deadline driving the next-release request?

**Next step**

Provide the differences from KAN-4 and supporting business evidence.

**HUMAN DECISION REQUIRED**

Product Manager to determine whether to consolidate the requests or assess them separately. Consolidation may reduce duplicate discovery effort, but scope differences must first be validated. No release commitment should be made at this stage.

**@Configured PM** for visibility and follow-up.

*AI-generated by Yara AI-PM Apprentice (Juno). For human PM review; not an approved product decision.*

## Suggested demo walkthrough

1. Start on **Weekly dashboard**. Explain that the prepared metrics are synthetic and the schedule is inactive.
2. Open **Intake tickets**, search for “reporting”, then clear the search. Filter to “Potential duplicate” and open KAN-5.
3. Read the ticket assessment and the **recorded comment 10000**, including the verified mention label, four targeted questions, human decision handoff and disclaimer.
4. Open KAN-4 from the comment to demonstrate historical versus newer-related classification.
5. Open KAN-6 to explain the privacy boundary. Enter **Review workflow**, run the Sunday simulation and continue through matching.
6. Run the fixture PII screen. The known synthetic name, email and telephone are redacted while the purpose remains.
7. Review the draft. Optionally insert synthetic PII and screen it again. Edits invalidate screening and all approvals.
8. Try publication with approvals missing: it is blocked. Check all four simulated approvals and publish in TEST mode.
9. Retry publication: the duplicate is suppressed. Open KAN-5 to see the new **SIM-10000** comment below the recorded live comment.
10. Inspect or download the audit. Change to PRODUCTION simulation to see zero eligible records and fixture exclusions.

## State and guardrails

- DRY_RUN never creates simulated comments. TEST permits one approved simulated KAN-5 comment. PRODUCTION excludes all supplied fixtures.
- Mode changes reset the simulation. Refresh and Reset clear in-memory state; the immutable historical evidence remains.
- Four approval controls cover identity/native mention, audience equivalence, exact draft review and KAN-5-only scope. They simulate human decisions and do not verify real permissions.
- Final screening, required reference, mention label, handoff and exact disclaimer are prerequisites for simulated publication.
- The deterministic fixture screen uses email/phone patterns and an exact known-name rule. It cannot detect arbitrary names or all PII; it is not a production scanner.
- Simulated publication stores one local comment, checks the stored body against the draft and suppresses retries. This is not durable, concurrent or cross-session idempotency.
- Audit downloads contain actions and category/count results, not draft contents or raw fixture identifiers.
- No ticket fields, priority, status, assignment, schedule or source-system data are modified.

## Visual specification

Use a white top bar, light-gray project sidebar, Jira-like blue links and primary buttons, dark navy text, thin gray borders, compact rectangular status badges and generous content spacing. Keep tables horizontally scrollable on narrow screens, collapse side-by-side panels, retain keyboard focus indicators and use native labeled controls.

## Scope notes

This refinement updates the HTML prototype and this Markdown specification only. The current repository skill is v2.4.0. The original prototype evidence predates this revision. The new offline evaluation demo in [juno-demo.html](juno-demo.html) illustrates success and fault handling with synthetic fixtures; it does not call Jira, execute the PRD or independently grade agent behaviour. The demo is not a claim of production readiness or an activated automation.
