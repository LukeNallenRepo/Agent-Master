---
title: "Mission Close"
type: "agent-master-trigger"
status: "Proposed specification"
version: "1.0"
author: "Luke Nallen"
---

# Mission_Close

## Purpose
Close a mission after deliverables and required checks are complete.

## Activation command
`mission_close(mission_id)`

Trigger matching is case-insensitive. Activate only when the command is the user's operative instruction, not when quoted, discussed or shown as an example. Validate required parameters and reject malformed input explicitly.

## Execution procedure
1. Verify deliverables against acceptance criteria.
2. Check required reviews, approvals and unresolved risks.
3. Prepare final handoff and closure record.
4. Mark incomplete or blocked where evidence is missing.

## Permissions and boundaries
- Follow the Director-led authority model and the target agent's role contract.
- Respect user approval gates for destructive, external, financial or consequential actions.
- Use only accessible sources, tools and writable destinations.
- Do not close consequential work without required approval.

## Output requirements
- Trigger and requested operation.
- Resolved specification paths and responsible roles.
- Execution status: specified, loaded, role-applied, tool-executed, blocked or unable to verify.
- Results, evidence, errors, limitations and next action.
