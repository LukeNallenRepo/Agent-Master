---
title: "Skill Discover"
type: "agent-master-trigger"
status: "Proposed specification"
version: "1.0"
author: "Luke Nallen"
---

# Skill_Discover

## Purpose
Find suitable reusable skills for a task.

## Activation command
`Skill_Discover(query)`

Trigger matching is case-insensitive. Activate only when the command is the user's operative instruction, not when quoted, discussed or shown as an example. Validate required parameters and reject malformed input explicitly.

## Execution procedure
1. Search skill titles, purpose and procedures.
2. Compare relevance and prerequisites.
3. Return the best matches and explain gaps.

## Permissions and boundaries
- Follow the Director-led authority model and the target agent's role contract.
- Respect user approval gates for destructive, external, financial or consequential actions.
- Use only accessible sources, tools and writable destinations.
- Read-only discovery; do not generate or modify skills.

## Output requirements
- Trigger and requested operation.
- Resolved specification paths and responsible roles.
- Execution status: specified, loaded, role-applied, tool-executed, blocked or unable to verify.
- Results, evidence, errors, limitations and next action.
