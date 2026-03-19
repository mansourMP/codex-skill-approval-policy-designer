# Approval risk matrix

## Low risk
Typical examples:
- read-only connector access
- summarization
- internal draft generation
- internal notes and task creation

Typical policy:
- allowed in balanced mode
- allowed in experimental mode
- usually does not need approval

## Medium risk
Typical examples:
- file edits that are recoverable
- connector writes in safe internal systems
- draft creation in shared systems
- repetitive workflow actions with bounded scope

Typical policy:
- approval in strict mode
- selective allowance in balanced mode
- allowed in experimental mode with logging

## High risk
Typical examples:
- external sends
- destructive edits or deletes
- legal, financial, or customer-impacting actions
- privilege changes, infrastructure changes, purchases, transfers

Typical policy:
- always ask
- some should remain blocked even in experimental mode
