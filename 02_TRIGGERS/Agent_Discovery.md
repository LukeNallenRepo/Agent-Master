---
title: "Agent Discovery"
type: "agent-master-trigger"
status: "Proposed specification"
version: "1.0"
author: "Luke Nallen"
---

# Agent_Discovery

## Purpose
Discover and compare available agent role specifications for a task.

## Activation command
`Agent_Discovery(query)`

Trigger matching is case-insensitive. Activate only when the command is the user's operative instruction, not when quoted, discussed or shown as an example. Validate required parameters and reject malformed input explicitly.

## Execution procedure
1. Scan Generalised and Specialised directories recursively.
2. Read candidate contracts and compare mission, scope and boundaries.
3. Return ranked matches with rationale and gaps.

## Permissions and boundaries
- Follow the Director-led authority model and the target agent's role contract.
- Respect user approval gates for destructive, external, financial or consequential actions.
- Use only accessible sources, tools and writable destinations.
- Do not claim agents were spawned; discovery is read-only.

## Output requirements
- Trigger and requested operation.
- Resolved specification paths and responsible roles.
- Execution status: specified, loaded, role-applied, tool-executed, blocked or unable to verify.
- Results, evidence, errors, limitations and next action.
