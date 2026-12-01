# Trace worksheet: inbound document triage

Follow one behavior from intent to evidence. Keep the headings and the labels in the first column: Mona reads them
to check your work.

## Trace 1

| Link | What you found |
| --- | --- |
| Intent | Brief prompt: "Classify each document with a confidence score; auto-route confident ones, send the rest to people." |
| Requirement | 003-FR-004: auto-route only non-Other documents at or above their type's threshold; the rest go to human review with a reason |
| Scenario | 003-US1-AS1: claim forms at 0.96 and 0.72 against a 0.90 threshold |
| Feature | features/document-triage.feature, "Confidence determines who routes a claim form" (0.96, 0.90 and 0.72) |
| Code | src/document-triage.js, triageDocument: confidence < threshold sends the document to human-review |
| Evidence | npm run test:bdd -- --tags @003-US1-AS1: 3 scenarios (3 passed) |
| Not proven by the evidence | That a document sent to human review carries a reason, and that Operations can change a type's threshold (003-FR-005) |

## Trace 2

| Link | What you found |
| --- | --- |
| Intent | Brief prompt: "Time prior-authorization requests and appeals; flag expedited ones; alert at half the window." |
| Requirement | 003-FR-016: alert the supervisor when half a window passes unassigned, and alert the on-call queue when expedited documents arrive outside business hours |
| Scenario | 003-US4-AS3: an expedited appeal received at 11:40 p.m. on Saturday starts its clock at 11:40 p.m. and the on-call queue is notified |
| Feature | features/document-triage.feature, "An expedited weekend appeal keeps its original clock" |
| Code | src/document-triage.js: clockStartsAt uses receivedAt, and priority is expedited for expedited or urgency-uncertain documents |
| Evidence | npm run test:bdd -- --tags @003-US4-AS3: 1 scenario (1 passed) |
| Not proven by the evidence | The passing scenario checks the deadline clock, but does not check that the on-call queue is notified |

## Gaps

- **Scenario with no automated evidence:** 003-FR-018-review
- **Why it matters:** Missing fax pages may not be detected and reported to the intake supervisor, creating incomplete-document and processing risk.
- **Unconfirmed capability:** An upstream system can provide the document classification result and member/claim match flags.
- **Who could confirm it:** Engineering lead for the upstream document classification/integration service.
