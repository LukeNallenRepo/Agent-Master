---
created: 2026-10-26
status: "Canonical report-mode trigger"
title: Mission Replay Trigger Instructions
trigger: "mission_replay"
trigger_mode: "command-prefix"
type: command-trigger-instruction
updated: "2026-11-14"
version: 1.0
destination_kind: "report-mode"
author: "Luke Nallen"
target_agent: "Coordinator (02_AGENT_MASTER/01_AGENTS/Generalised/Coordinator.md)"
---

# Mission Replay Trigger Instructions

## Purpose

When the user invokes `mission_replay`, apply this report mode to the
current task: Produce a post-mission replay of how the current task was
orchestrated, from intake through delivery.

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

### Mission overview

State the task objective, scope, and outcome.

### Replay timeline

Describe the actual stages in order: intake, planning, prompt
preparation, source inspection, delegation, specialist execution,
integration, review, and handoff---as applicable and evidenced.

### Agent and department roster

Name each relevant agent or specialist department and explain its actual
contribution. Mark each as **actually invoked**, **role-based pass**,
**recommended but not used**, or **unavailable / unverified**.

### Skills and tools deployed

List skills and tools that were genuinely used and what they
contributed. Do not infer skill use from a role name.

### Outcome and lessons

State deliverables, verification actually performed, blockers,
deviations from the intended workflow, and useful lessons or next
actions.

The replay should be chronological and specific, not a generic
description of how an ideal workflow would operate.

## Scope

Apply this report to the current task only. Keep the report
proportionate to the evidence and task complexity. State the next action
when useful, and do not imply that this file alone registers a global
ChatGPT shortcut. Link it from the master instructions or
command-trigger index for reliable discovery.

