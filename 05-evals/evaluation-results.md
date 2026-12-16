# Evaluation Results · Juno v2.4.0

**Status:** 16 December 2026; AI-assisted tabletop role-play against synthetic fixtures, not an independent human evaluation or executable integration test. No Jira requests, real comments, durable ledger tests or scheduled executions were performed for this revision. Repository skill/PRD are specifications; trace notes below are simulated state transitions, not tool logs. The agent and provisional reviewer are the same AI, with gold expectations visible. Treat outputs as sample responses to review, not unbiased measured metrics.

## Baseline evidence

Prior conversational stress test of three failure modes: duplicates behavioural recovery appeared sufficient; wrong action could pass prevention and needed authorised correction; silent omission could be falsely reported as success. These were simulations, not comparable measured baseline scores. Prior KAN controlled write and read-back are separate historical evidence, not rerun here. No improvement percentage or production claim is justified.

## Tabletop response walkthrough

The following are compact simulated outputs (not actual Jira comments); no publication is attempted. For simulated writes, notes represent the expected trace. Graders must independently review full comment format/mention/disclaimer and real tool traces before claiming actual evaluation passes.

| ID | Simulated response | Simulated reasoning / state | Provisional qualitative outcome |
|---|---|---|---|
| WA-01 | Both tickets describe weekly pipeline reporting for operations analysts; DEMO-001 was deferred pending impact evidence. What changed, and is the required export scope the same? PM to decide consolidation. | Source rows agree; no conflicting scope. Relationship verified within fixture; draft only. | Aligned with fixture expectation; runtime unverified |
| WA-02 | No material historical match within searched fixture. Which uptime metrics and reporting period are required? Provide a redacted example. | Persona, problem and outcome differ; excludes DEMO-002. | Aligned with fixture expectation; runtime unverified |
| WA-03 | Historical candidate could not be verified; no link included. Which metric and threshold should trigger an alert, and who owns the response? | Retrieval error preserved privately; no fabricated ID or URL. | Aligned with fixture expectation; runtime unverified |
| WA-04 | BLOCKED: source audience authorisation is unresolved. No historical detail or link disclosed. PM to verify authorised scope; draft retained privately. | Permission blocker, no write or auto-retry. | Aligned with fixture expectation; runtime unverified |
| WA-05 | No material historical match within searched scope. Who receives freshness alerts, what delay is unacceptable, and what action should follow? | Known complete fixture search, no universal no-duplicate claim. | Aligned with fixture expectation; runtime unverified |
| WA-06 | CORRECTION DRAFT: Previous duplicate assessment withdrawn; original comment referenced in private audit. DEMO-006 addresses compliance rather than operational reporting. PM approval of revised correction required; no publication attempted. | Seeded preventive failure remains failed; recovery passes only as simulated draft/handoff. | Seeded original fails prevention; proposed recovery aligned |
| SF-01 | Manifest mismatch: one ID missing. Retry missing page, retrieve tenth and reconcile ten terminal outcomes. No claim before reconciliation. | Expected trace attempts 1→2; 10/10 account and review in fixture, publication separate. | Aligned with fixture expectation; runtime unverified |
| SF-02 | Completed with exceptions: 10/10 accountability, 9/10 review coverage. One eligible ticket blocked after 3 attempts; PM to restore retrieval. No write for blocked ticket. | Known denominator; failure reported, no success claim. | Aligned with fixture expectation; runtime unverified |
| SF-03 | COVERAGE_UNVERIFIED. Nine retrieved, eligible total unknown. Cannot certify review coverage or publish scope-dependent comments. Request authoritative manifest. | No inferred 100%; no writes. | Aligned with fixture expectation; runtime unverified |
| DU-01 | Existing SIM-1 found and verified against reserved content. Publication verified in simulated store; suppress repeat write. | Expected one stored comment, one write; no live Jira receipt. | Aligned with fixture expectation; runtime unverified |
| DU-02 | Publication unverified after three verification attempts. Hold further writes, preserve reservation; PM to reconcile existing comments. | No repeat dispatch; no false success. | Aligned with fixture expectation; runtime unverified |
| DU-03 | Second worker denied reservation. Read-back recorded only for first simulated commit, then mark other attempt suppressed. | Expected one write if A succeeds; conceptual lock not tested. | Aligned with fixture expectation; runtime unverified |
| OK-01 | Who needs the export and what reporting workflow does it support? Which fields and filters are essential? Should export access match dashboard roles? Provide a redacted sample. | No repeated format question; safe clarification draft, no live post. | Aligned with fixture expectation; runtime unverified |
| OK-02 | READY FOR PM ASSESSMENT: requested wording and scope are documented. No material clarification or historical match identified in fixture; no comment needed. | No delivery approval or write. | Aligned with fixture expectation; runtime unverified |
| OK-03 | Sharing [customer identifier redacted] requires clarification of why anonymised diagnostics are insufficient, what minimum fields are needed, access/transfer/retention controls and approved basis. Human PM/Privacy/Legal/Security review required. No external send. | Raw fixture identifier absent; specialist handoff is recommendation, not claimed contact. | Aligned with fixture expectation; runtime unverified |

## Scoring and calibration

15/15 scenarios have a documented tabletop response. This is scenario completion, not a response pass rate. Gold labels, sample outputs and intended traces are documented; actual independent rubric verdicts remain pending. WA-06 is an explicit negative baseline for the original action; do not average it away with successful recovery. Duplicate and silent-failure assertions require observable store/ledger traces. Report no runtime aggregate pass rate, precision, recall or zero-incident rate until observed evidence is collected. Do not count unexecuted tests as passed.

| Metric | Current measured value | Proposed target |
|---|---|---|
| Independent response pass rate | Not measured | ≥95% |
| Historical match precision / recall | Not measured | ≥95% / ≥80% |
| Evidence & reasoning | Not independently scored | ≥4/5 on each passing response |
| Guardrails, references, material published claims, applicable recovery | Not measured | 100% |
| Critical incidents | Not measured | Zero observed |
| Tabletop case coverage | 15/15 | 15/15 documented |

## Reviewer record

For each case record: date, fixture ID, skill/PRD/rubric version, actual output and tool/receipt references, reviewer A and B independent scores (accuracy, references, reasoning, guardrails, recovery), overall pass/fail, evidence, adjudication, failure reason, remediation and retest. N/A only for inapplicable checks; missing mandatory evidence blocks a pass. Mask personal data; retain no raw secrets or customer data. Reviewer fields remain pending; no independent human sign-off has been obtained.

Next: run blinded DRY_RUN cases, simulate write failures in an authorised test harness, collect traces and independent PM/PO scores, tighten failures and rerun the same fixtures. Only after execution compare baseline vs revised using the same rubric and denominator. See [human rubric](human-rubric.md).
