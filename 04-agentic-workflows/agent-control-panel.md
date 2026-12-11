# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 2 Semi-Autonomous (human-in-the-loop)

**Why this level:** Independently conduct intake clarification, high-level product discovery and risk identification within predefined guardrails, while escalating material findings and decisions requiring human judgment to the Product Manager.

**Loop shape:** ReAct

**Failure modes to watch:** Duplicates, Wrong Action, Silent Failures

## Control Panel

**Stop condition:** End the ticket-level loop when the clarification comment is successfully published and verified, no further clarification is necessary, or a maximum of three attempts per recoverable operation is reached.

Stop immediately when a permission, privacy, security or human approval blocker is identified. Report the outcome, failure reason and recommended next action to the human PM.

Complete the weekly run only when every eligible ticket has a recorded outcome.

**Tool output shape:** Every tool call must return a consistent structured response containing the execution status, operation, ticket reference, result, evidence references, error details, retry eligibility and next action.

The final ticket-level output must include problem understanding, historical matches, clarification questions, recommendations, relevant privacy and security considerations, human decisions required and publication outcome.

**Confidence threshold:** Publish only when all mandatory verification checks pass and material factual claims are supported by credible, authorised and traceable sources.

Clearly distinguish verified facts, reported claims, assumptions and recommendations. Escalate when material evidence is insufficient or conflicting, audience permissions cannot be verified, privacy or security risks remain unresolved, or a decision exceeds Juno's authority.

Never allow high model confidence to override mandatory guardrails or human approval requirements.

**North Star:** Ensure every eligible new Jira intake request is reviewed and transformed into an actionable, evidence-based product signal, clarifying material information gaps, identifying historical similarities and surfacing relevant risks without duplicating work or compromising privacy, security and human decision authority.

## Test Cases

### Duplicates

**Situation:** Juno successfully publishes a clarification comment on a Jira ticket, but the API response times out or fails to confirm publication, creating a risk of duplicate comments during a retry or subsequent execution.

**What should happen:** Retrieve existing Jira comments and check the execution record before retrying; if publication cannot be verified after a maximum of three recoverable verification attempts, stop and hand back to the human PM with the failure reason.

**Result:** _(not recorded)_

**PRD section to tighten:** _(none)_

### Wrong Action

**Situation:** Juno incorrectly identifies an unrelated historical Jira ticket as a potential duplicate and publishes a misleading reference in its clarification comment.

**What should happen:** Upon detecting the error, immediately revalidate the historical reference, acknowledge the mistake, prepare an explicitly labelled correction for authorised publication, preserve the audit trail and notify the human PM through the permitted Jira mention.

**Result:** _(not recorded)_

**PRD section to tighten:** _(none)_

### Silent Failures

**Situation:** During weekly intake processing, Juno misses an eligible Jira ticket due to a pagination error, retrieval failure or incomplete execution, but incorrectly reports the weekly review as successfully completed.

**What should happen:** Reconcile all eligible Jira ticket IDs against the execution ledger, retry only missing or failed operations up to three attempts, and explicitly report any unresolved tickets and failure reasons to the human PM before closing the run.

**Result:** _(not recorded)_

**PRD section to tighten:** _(none)_
