---
title: "Spawn Agent"
type: "agent-master-orchestration-trigger"
status: "Orchestration contract"
version: "1.1"
author: "Luke Nallen"
---

# Spawn_Agent

## Purpose
Retrieve and activate an existing agent role contract from Agent Master's configured component repository.

This trigger is strictly for discovery, loading and orchestration. It must never generate a missing agent.

## Activation
`Spawn_agent(agent_name)`

Case-insensitive. `agent_name` is required and must be non-empty.

## Execution procedure
1. Parse and validate the requested agent name.
2. Search the configured Agent Master agent registry and its Generalised, Specialised and any Genesis-published extension directories.
3. Resolve the best exact or unambiguous name match.
4. Load the existing role contract and identify its responsibilities, inputs, outputs, authority boundaries and dependencies.
5. Confirm whether the active runtime can independently spawn the agent. If not, apply the role as a bounded work pass and report that distinction.
6. Return the loaded agent identity, source path, execution mode and any limitations.

## Missing agent
If no matching contract exists:
- Do not invent or generate an agent.
- Do not invoke AgentGen or any Genesis generation function.
- Report `AGENT_NOT_FOUND`, the requested name and the searched locations.
- Identify Genesis as the system responsible for creating the missing component.
- Stop unless the user supplies an existing alternative.

## Permissions and boundaries
Respect Director authority, user approval gates and the role contract. Loading a specification does not grant new tools, permissions or external access.

## Output
Report requested name, resolved contract, source path, execution mode (`loaded`, `role-applied`, `runtime-spawned`, `not-found`, or `blocked`), limitations and next action.
