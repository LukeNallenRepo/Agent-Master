---
title: "Quality Gate"
type: "agent-master-trigger"
status: "Proposed specification"
version: "1.0"
author: "Luke Nallen"
---

# Quality_Gate

## Purpose
Run a structured quality review on a specified deliverable.

## Activation command
`quality_gate(artifact)`

Trigger matching is case-insensitive. Activate only when the command is the user's operative instruction, not when quoted, discussed or shown as an example. Validate required parameters and reject malformed input explicitly.

## Execution procedure
1. Identify artifact requirements and acceptance criteria.
2. Check completeness, consistency, evidence, provenance and usability.
3. Record defects by severity and remediation.
4. Return Pass, Fail or Unable to Verify.

## Permissions and boundaries
- Follow the Director-led authority model and the target agent's role contract.
- Respect user approval gates for destructive, external, financial or consequential actions.
- Use only accessible sources, tools and writable destinations.
- Do not modify the artifact unless revision is separately authorised.

## Output requirements
- Trigger and requested operation.
- Resolved specification paths and responsible roles.
- Execution status: specified, loaded, role-applied, tool-executed, blocked or unable to verify.
- Results, evidence, errors, limitations and next action.
