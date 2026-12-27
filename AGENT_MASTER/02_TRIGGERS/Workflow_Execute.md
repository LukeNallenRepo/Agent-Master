---
title: "Workflow Execute"
type: "agent-master-trigger"
status: "Proposed specification"
version: "1.0"
author: "Luke Nallen"
---

# Workflow_Execute

## Purpose
Run a named workflow specification against an approved objective.

## Activation command
`Workflow_Execute(workflow_name, objective)`

Trigger matching is case-insensitive. Activate only when the command is the user's operative instruction, not when quoted, discussed or shown as an example. Validate required parameters and reject malformed input explicitly.

## Execution procedure
1. Resolve the workflow by exact or unambiguous name.
2. Read the workflow and all referenced role/skill contracts.
3. Check inputs, permissions, dependencies and approval gates.
4. Execute supported stages in order and record each status.

## Permissions and boundaries
- Follow the Director-led authority model and the target agent's role contract.
- Respect user approval gates for destructive, external, financial or consequential actions.
- Use only accessible sources, tools and writable destinations.
- A workflow document is not an execution runtime; distinguish specified, role-applied and tool-executed stages.

## Output requirements
- Trigger and requested operation.
- Resolved specification paths and responsible roles.
- Execution status: specified, loaded, role-applied, tool-executed, blocked or unable to verify.
- Results, evidence, errors, limitations and next action.
