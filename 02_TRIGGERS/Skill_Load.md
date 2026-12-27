---
title: "Skill Load"
type: "agent-master-trigger"
status: "Proposed specification"
version: "1.0"
author: "Luke Nallen"
---

# Skill_Load

## Purpose
Load one or more reusable skill specifications for the current task.

## Activation command
`Skill_Load(skill_name)`

Trigger matching is case-insensitive. Activate only when the command is the user's operative instruction, not when quoted, discussed or shown as an example. Validate required parameters and reject malformed input explicitly.

## Execution procedure
1. Resolve each skill in 04_SKILLS recursively.
2. Read the complete skill and check applicability.
3. Apply only relevant procedures and output standards.

## Permissions and boundaries
- Follow the Director-led authority model and the target agent's role contract.
- Respect user approval gates for destructive, external, financial or consequential actions.
- Use only accessible sources, tools and writable destinations.
- Do not claim external tool capability merely because a skill is loaded.

## Output requirements
- Trigger and requested operation.
- Resolved specification paths and responsible roles.
- Execution status: specified, loaded, role-applied, tool-executed, blocked or unable to verify.
- Results, evidence, errors, limitations and next action.
