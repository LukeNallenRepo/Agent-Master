---
created: 2026-10-26
status: "Canonical report-mode trigger"
title: Mission Trace Trigger Instructions
trigger: "mission_trace"
trigger_mode: "command-prefix"
type: command-trigger-instruction
updated: "2026-11-14"
version: 1.0
destination_kind: "report-mode"
author: "Luke Nallen"
target_agent: "Coordinator (02_AGENT_MASTER/01_AGENTS/Generalised/Coordinator.md)"
---

# Mission Trace Trigger Instructions

## Purpose

When the user invokes `mission_trace`, apply this report mode to the
current task: Trace the current task's workflow path, dependencies, and
evidence from request to final deliverable.

## Trigger behaviour

Recognise the command as a prefix at the beginning of a user message,
ignoring leading whitespace and letter case. The command may be followed
by a colon, dash, punctuation, or task instructions on the same or next
line. It is not restricted to standalone use.

Treat the text following the command as the work context. Inspect the
current task and available evidence; do not replace the task brief with
a generic explanation. If invoked standalone, inspect the most recent
relevant task in the current conversation. If the intended task cannot
be identified confidently, ask one concise clarification.

## Source and execution integrity

Use the ASCENSION agent instructions and role contracts when available
and relevant, including the canonical Agents directory:

`02_AGENT_MASTER/01_AGENTS`

Resolve the path against the actual workspace/archive. Do not claim to
have inspected unavailable files or to have spawned a separate agent
runtime unless confirmed. Distinguish actual tool/skill/agent
invocations from role-based passes, recommendations not used, and
unavailable/unverified capabilities. Never invent handoffs, skills,
execution steps, or verification.

When the ASCENSION agent system was explicitly invoked for the task,
respect its required **Director → Prompt Engineer → specialist
delegation** sequence. Report only what is supported by the available
conversation, tool results, and files.

## Required report

### Trace scope

Identify the task being traced and the evidence available.

### Step-by-step trace

For each evidenced step, report: 1. **Step / event** 2. **Actor or
role** 3. **Input and dependency** 4. **Action taken** 5. **Output or
state change** 6. **Evidence / confidence**

### Dependency path

Show the key dependencies and ordering constraints, including the
Director → Prompt Engineer requirement before specialist delegation when
the ASCENSION agent workflow is activated.

### Trace gaps

Identify steps that are missing, inferred, unavailable, or not
independently verified. Clearly label inferences and do not present an
intended workflow as proof of actual execution.

### End state

Report the final deliverable or current state, verification completed,
unresolved dependencies, and the next traceable action.

## Scope

Apply this report to the current task only. Keep the report
proportionate to the evidence and task complexity. State the next action
when useful, and do not imply that this file alone registers a global
ChatGPT shortcut. Link it from the master instructions or
command-trigger index for reliable discovery.
