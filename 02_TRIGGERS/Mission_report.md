---
created: 2026-10-29
status: "Canonical report orchestrator"
title: Mission Report Trigger Instructions
trigger: "mission_report"
trigger_mode: "command-prefix"
type: command-trigger-instruction
updated: "2026-11-14"
version: 1.1
destination_kind: "report-mode"
author: "Luke Nallen"
target_agent: "Coordinator (02_AGENT_MASTER/01_AGENTS/Generalised/Coordinator.md); composite Analyst/Auditor reporting passes"
---

# Mission Status Trigger Instructions

## Purpose

When the user invokes `mission_report`, produce one consolidated operational status report for the current task by applying the four existing reporting triggers in the prescribed order:

1. `mission_trace`
2. `ops_intel`
3. `Mission_Replay`
4. `command_chain`

Canonical trigger files:

- `AI_MASTER/02_AGENT_MASTER/02_TRIGGERS/mission_trace.md`
- `AI_MASTER/02_AGENT_MASTER/02_TRIGGERS/ops_intel.md`
- `AI_MASTER/02_AGENT_MASTER/02_TRIGGERS/Mission_Replay.md`
- `AI_MASTER/02_AGENT_MASTER/02_TRIGGERS/command_chain.md`

## Trigger behaviour

Recognise `mission_report` as a command prefix at the beginning of a user message, ignoring leading whitespace and letter case. The command may be followed by a colon, dash, punctuation, or task instructions on the same or next line. If invoked standalone, report on the most recent relevant task in the current conversation. If the intended task cannot be identified confidently, ask one concise clarification.

## Execution sequence

Run each reporting mode against the same current task and available evidence, in this exact order:

1. **mission_trace** — trace the task, dependencies, evidence, state changes, and gaps.
2. **ops_intel** — assess the operational picture, roles/tools actually used, risks, friction, and recommended next actions.
3. **Mission_Replay** — reconstruct the evidenced task timeline from intake through delivery.
4. **command_chain** — report the command/trigger sequence, dependencies, handoffs, and execution status.

Treat these as four distinct analysis passes. Preserve their useful findings, then integrate them into one final `MISSION STATUS` report. Avoid repeating the same observation across sections; retain any meaningful disagreement or difference in scope.

## Required consolidated output

### 1. Mission status

State the objective, current state, outcome, and whether the task is complete, partial, blocked, or unverified. Do not label work complete without evidence.

### 2. Mission trace

Summarise the actual sequence of steps, actors/roles, inputs, outputs, dependencies, and evidence. Identify trace gaps and unverified state changes.

### 3. Operations intelligence

Summarise the operational picture, confirmed tools/skills/agents used, risks and friction, and prioritised next actions. Separate observed facts from hypotheses.

### 4. Mission replay

Give a concise chronological replay from intake through planning, prompt preparation, source inspection, execution, integration, review, and handoff, including only stages supported by evidence.

### 5. Command chain

List the actual trigger/command sequence and relevant dependencies. Distinguish commands requested, commands interpreted, tools actually invoked, and external agent/runtime execution that is unavailable or unverified.

### 6. Verification and next actions

List what was checked, what remains uncertain or incomplete, and the smallest useful next actions.

## Integrity and workflow rules

- Use the four source trigger files as the authority for their respective report modes whenever they are available.
- Resolve the canonical paths against the actual workspace/archive; do not claim to have read a file that is unavailable.
- Do not claim that a separate agent runtime, shell command, or trigger engine executed unless that execution is confirmed. When no external trigger runtime is available, apply the four reporting modes as sequential analysis passes and state that distinction when relevant.
- Distinguish **actually invoked**, **role-based pass**, **recommended but not used**, and **unavailable / unverified**.
- If the ASCENSION agent system is explicitly activated for the task, preserve the required **Director → Prompt Engineer → specialist delegation** order before specialist work.
- Do not modify source trigger files as part of `mission_report`; this trigger is an orchestration/reporting layer only.
- Keep the consolidated report proportionate to task complexity and grounded in available conversation, tool results, and files.

## Scope

Apply all four reporting modes to the same current task. This file defines the intended `mission_report` behaviour; it does not by itself register a global ChatGPT shortcut or execute external code. Link it from the ecosystem's master instructions or command-trigger index so it can be discovered reliably.
