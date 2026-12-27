---
created: 2026-10-29
updated: "2026-11-14"
status: "Canonical trigger contract — dispatcher registered"
title: Mission Log Trigger
trigger: "mission_log"
trigger_mode: "command-prefix"
type: command-trigger-instruction
version: "1.0"
target_agent: "AI_MASTER/02_AGENT_MASTER/01_AGENTS/Mission_Log.md"
author: "Luke Nallen"
---

# Mission Log Trigger Instructions

## Purpose

When the user invokes `mission_log`, invoke the **Mission Log agent**. The agent's responsibility is to run the `mission_report` workflow, capture its actual consolidated output, generate a descriptive filename using the canonical naming scheme, and save a new Markdown mission log.

This trigger delegates orchestration and filename decisions to the Mission Log agent. The trigger itself must not independently invent a filename or fabricate a report.

## Activation

Recognise `mission_log` as an actionable command prefix, case-insensitively, after ignoring leading whitespace. Allow punctuation or task instructions after the command, for example:

- `mission_log`
- `Mission_log: log the latest completed task`
- `spawn_agents, mission_log — create a log for the completed image replacement`

Do not activate when the command is only being discussed, quoted, or shown in inert code. An explicit request to run, invoke, or execute the command counts as activation.

If the user specifies a particular mission, use that mission. Otherwise, use the most recent relevant completed or attempted mission supported by the current conversation and available records. If the target cannot be identified confidently, ask one concise clarification.

## Required execution

1. Invoke the Mission Log agent defined in `AI_MASTER/02_AGENT_MASTER/01_AGENTS/Mission_Log.md`.
2. The agent must execute `mission_report` for the selected mission.
3. The agent must collect the actual consolidated report output and preserve its meaningful findings, status, evidence, limitations, and next actions.
4. The agent must choose a filename according to the naming scheme defined in its agent contract.
5. Save a **new** Markdown file to the canonical Agent_logs directory, without overwriting an existing log.
6. Verify that the file exists at the intended destination and that its contents contain the mission report and accurate status.
7. Return the exact filename and path, a short summary, and any incomplete or unverified steps.

## Canonical destination

`AI_MASTER/02_AGENT_MASTER/01_AGENTS/Agent_logs/`

Resolve `AI_MASTER/02_AGENT_MASTER/01_AGENTS/Agent_logs/` against the actual mounted master root before writing.

## Integrity and safety rules

- `mission_report` is the current canonical report trigger; do not substitute the retired name `mission_status`.
- Do not claim that `mission_report` or any underlying reporting procedure ran unless the execution is confirmed. If no trigger runtime exists, perform the documented report passes as clearly labelled role-based analysis and disclose that limitation.
- Never fabricate output from `mission_trace`, `ops_intel`, `Mission_Replay`, or `command_chain`.
- Do not claim a persistent file write succeeded until the file is verified.
- Do not overwrite or silently modify prior mission logs. If a filename collision occurs, use the documented collision procedure in `Mission_Log.md`.
- Preserve distinctions between complete, partial, blocked, and unverified work.
- This trigger describes intended behaviour; it does not itself register a global shortcut or provide a runtime.

## Completion response

Report:
- selected mission/task;
- final log filename;
- verified destination path;
- whether `mission_report` ran through a real trigger runtime or documented role-based passes;
- file verification result;
- any remaining limitations.
- 