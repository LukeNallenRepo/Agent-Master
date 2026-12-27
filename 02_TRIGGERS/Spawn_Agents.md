---
title: "Spawn Agents"
type: "agent-master-orchestration-trigger"
status: "Orchestration contract"
version: "1.1"
author: "Luke Nallen"
---

# Spawn_Agents

## Purpose
Discover, load and coordinate multiple existing agents for a task. This trigger is an orchestration mechanism only.

It does not create missing agents. Genesis owns agent generation and component lifecycle management.

## Activation
`Spawn_agents(AGENT1,AGENT2,AGENT3)`

Case-insensitive. Accept an unlimited number of comma-separated agent names. Trim surrounding whitespace and preserve meaningful spaces within names. Reject empty parameters and malformed syntax.

## Execution procedure
1. Parse the complete requested agent list.
2. Deduplicate names without changing the user's intended ordering.
3. Search the configured Agent Master registry, including Generalised, Specialised and Genesis-published extension directories.
4. Resolve each requested name to an existing role contract.
5. Load each resolved contract and identify responsibilities, dependencies, authority boundaries and required skills.
6. Determine task-appropriate sequencing, parallel work opportunities, dependencies and review roles.
7. Dispatch through the supported runtime where available. Otherwise, apply each role as a clearly labelled work pass; do not claim independent parallel execution.
8. Coordinate outputs, reconcile conflicts, perform required review and report mission status.

## Missing agents
For every unresolved name:
- Mark it `AGENT_NOT_FOUND`.
- Do not generate a substitute or invoke AgentGen.
- Identify Genesis as the component creation system.
- Continue with available agents only when doing so remains safe and useful; clearly disclose omitted roles and resulting limitations.

## Empty-parameter behaviour
If invoked without named agents, infer the minimum useful set of existing roles from the task. Discover and load only contracts that already exist. Never create missing roles.

## Authority and safety
The Director governs scope, priorities and approvals. The Coordinator manages task lifecycle and handoffs. Specialist agents remain within their role contracts. Consequential actions retain their approval gates.

## Output
Report requested and resolved agents, missing agents, execution mode per agent, work allocation, dependencies, handoffs, review outcomes, blockers and final mission status.
