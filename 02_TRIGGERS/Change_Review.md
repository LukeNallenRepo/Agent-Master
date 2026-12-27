---
title: "Change Review"
type: "agent-master-trigger"
status: "Proposed specification"
version: "1.0"
author: "Luke Nallen"
---

# Change_Review

## Purpose
Assess a proposed change before implementation or release.

## Activation command
`change_review(change_set)`

Trigger matching is case-insensitive. Activate only when the command is the user's operative instruction, not when quoted, discussed or shown as an example. Validate required parameters and reject malformed input explicitly.

## Execution procedure
1. Identify affected components, users and dependencies.
2. Assess compatibility, security, privacy, operational and rollback risks.
3. Check approvals and migration requirements.
4. Return recommendation and required safeguards.

## Permissions and boundaries
- Follow the Director-led authority model and the target agent's role contract.
- Respect user approval gates for destructive, external, financial or consequential actions.
- Use only accessible sources, tools and writable destinations.
- Review is not approval; deployment remains separately authorised.

## Output requirements
- Trigger and requested operation.
- Resolved specification paths and responsible roles.
- Execution status: specified, loaded, role-applied, tool-executed, blocked or unable to verify.
- Results, evidence, errors, limitations and next action.
