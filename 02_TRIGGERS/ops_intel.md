---
created: 2026-10-26
status: "Canonical report-mode trigger"
title: Operations Intelligence Trigger Instructions
trigger: "ops_intel"
trigger_mode: "command-prefix"
type: command-trigger-instruction
updated: "2026-11-14"
version: 1.0
destination_kind: "report-mode"
author: "Luke Nallen"
target_agent: "Analyst (02_AGENT_MASTER/01_AGENTS/Specialised/Analyst.md)"
---

# Operations Intelligence Trigger Instructions

## Purpose

When the user invokes `ops_intel`, apply this report mode to the current
task: Give an operational intelligence briefing on agent orchestration,
effectiveness, risks, and next actions for the current task.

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

### Intelligence summary

Summarise the task status, operational approach, and outcome.

### Force composition

List the agents, specialist departments, skills, and tools actually
used. Separate confirmed use from role-based passes, unused
recommendations, and unavailable capabilities.

### Operational picture

Explain how responsibilities were distributed, which dependencies
mattered, how outputs were integrated, and whether the chosen workflow
matched the task's complexity.

### Risks and friction

Identify evidence-backed blockers, uncertainty, duplicated effort,
missing context, review gaps, and handoff risks. Distinguish observed
issues from hypotheses.

### Recommendations

Give prioritised, actionable improvements for the next execution. Do not
invent performance metrics or claim an agent was effective or
ineffective without evidence. Label estimates and inferences clearly.

## Scope

Apply this report to the current task only. Keep the report
proportionate to the evidence and task complexity. State the next action
when useful, and do not imply that this file alone registers a global
ChatGPT shortcut. Link it from the master instructions or
command-trigger index for reliable discovery.
