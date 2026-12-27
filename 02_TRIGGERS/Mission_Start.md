---
title: "Mission Start"
type: "agent-master-trigger"
status: "Proposed specification"
version: "1.0"
author: "Luke Nallen"
---

# Mission_Start

## Purpose
Open a structured mission with scope, ownership and acceptance criteria.

## Activation command
`mission_start(objective)`

Trigger matching is case-insensitive. Activate only when the command is the user's operative instruction, not when quoted, discussed or shown as an example. Validate required parameters and reject malformed input explicitly.

## Execution procedure
1. Clarify objective, deliverable and constraints.
2. Assign Director ownership and Coordinator task-state tracking.
3. Define milestones, risks, dependencies and acceptance criteria.
4. Record initial status and next action.

## Permissions and boundaries
- Follow the Director-led authority model and the target agent's role contract.
- Respect user approval gates for destructive, external, financial or consequential actions.
- Use only accessible sources, tools and writable destinations.
- Do not imply durable logging unless the runtime confirms a write.

## Output requirements
- Trigger and requested operation.
- Resolved specification paths and responsible roles.
- Execution status: specified, loaded, role-applied, tool-executed, blocked or unable to verify.
- Results, evidence, errors, limitations and next action.
