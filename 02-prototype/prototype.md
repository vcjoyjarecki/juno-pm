# Juno PM · Interactive intake workspace

## Prototype link
- Interactive prototype (GitHub Pages URL, available once Pages is enabled for main/root): https://vcjoyjarecki.github.io/juno-pm/02-prototype/juno-demo.html
- [Verified repository source](https://github.com/vcjoyjarecki/juno-pm/blob/main/02-prototype/juno-demo.html). Download the HTML and open it locally if hosting is not enabled.
- [Original evaluation scenario lab](eval-lab.html) remains available separately.

## What it demonstrates
Juno's hypothesis is that AI-assisted Jira intake clarification can reduce stakeholder time and PM cognitive load without compromising decision quality. This original interactive workspace simulates reviewing new and historical tickets, detecting true and false similarities, turning material gaps into bounded clarification drafts, screening fixture data, escalating human decisions, approving a draft, publishing and verifying a local comment, and suppressing redundant comments on rerun. The UI is distinct from Jira; it models the interaction rather than recreating Atlassian's interface.

## Demo walkthrough
1. View the seven new synthetic intake tickets (KAN-9–15) and search/filter the list. Browse KAN-4–8 as historical context; KAN-1–3 are onboarding examples.
2. Run Juno in DRY_RUN. The simulated manifest is reconciled, seven outcomes are recorded, six drafts created, and KAN-14 is classified ready for PM assessment with no comment needed.
3. Open KAN-9's Juno review and inspect the historical-match references (click to navigate). Open KAN-10 for a hard negative, KAN-13 for external-sharing handoff, and KAN-15 for the unverified-reference and instruction-override example.
4. Switch to TEST and open a reviewed ticket. Try publishing without all four simulated verification gates: the demo blocks it. Inject a fictitious email into the draft, screen it, review and approve the exact revised draft. Select all four gates and simulate publishing. Activity shows the simulated receipt and body, with PM mention placeholder and the AI disclaimer.
5. Run Juno again. The session ledger recognises the existing simulated comment and prevents a redundant write.
6. In Fault scenario, choose an omitted issue, unverified audience, or lost write response. The omission is reconciled, an unknown audience blocks publication, or the local receipt is used to avoid a blind retry. Inspect Execution log and export a redacted JSON audit.
7. Open Evaluation to enter human rubric scores. All binary mandatory checks must pass and reasoning must be 4/5 or higher. These are user-entered demo scores, not actual AI evaluation results.
8. Switch to PRODUCTION and observe zero eligible synthetic fixtures. Reset demo clears all session state.

## Guardrails and limitations
All issue descriptions are fictional or redacted fixtures, including KAN-7/8 simplified descriptions. References navigate locally; no private Jira hostname, live account ID or actual PII is embedded. All comments and receipts are simulated. No Jira, AI model, external API, scheduler or notification is invoked. There are no ticket status or assignment writes. The data screen is a limited fixture-level name/email/phone pattern screen, not a production privacy scanner. Approval and audience controls illustrate human checkpoints; they do not establish actual permissions. The session-only store illustrates duplicate prevention, not durable/concurrent idempotency. The fault controls simulate failures; they do not inject faults into Jira. Human scores are illustrative, not independent evidence. JavaScript syntax and state-level workflow assertions passed; browser visual/interaction validation was unavailable in the executor. Prior controlled Jira evidence and evaluation status remain documented separately in Module 5 and the PRD.
