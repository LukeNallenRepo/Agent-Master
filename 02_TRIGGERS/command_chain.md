---
created: 2026-10-26
status: "Canonical report-mode trigger"
title: Command Chain Trigger Instructions
trigger: "command_chain"
trigger_mode: "command-prefix"
type: command-trigger-instruction
updated: "2026-11-14"
version: "1.1"
destination_kind: "report-mode"
author: "Luke Nallen"
target_agent: "Auditor (02_AGENT_MASTER/01_AGENTS/Generalised/Auditor.md); Coordinator for workflow trace"
---

# Command Chain Trigger Instructions

## Purpose
When the user invokes `command_chain`, trace the actual authority, assignment, execution, review, and handoff relationships for the current task.

## Trigger behaviour
Recognise the command as a prefix at the beginning of a user message, ignoring leading whitespace and letter case. The command may be followed by punctuation or task instructions on the same or next line. Treat following text as task context. If invoked standalone, inspect the most recent relevant task in the current conversation; ask one concise question only if the task cannot be identified.

## Governing execution sequence
When `spawn_agents` or an ASCENSION agent workflow applies, evaluate the required sequence:
`Director → Prompt Engineer → Specialist(s) → Integration → QC → Correction/retest if needed → Approval/handoff`.

This is a required workflow specification, not evidence that separate runtime agents exist. Use actual role contracts and distinguish:
- `CONFIRMED`: tool/runtime invocation and returned evidence are available;
- `ROLE-BASED`: the assistant performed a labelled analysis pass using the role contract, without a separate agent invocation;
- `UNVERIFIED`: no reliable evidence of execution or handoff;
- `FAILED`: invocation occurred but failed;
- `BLOCKED`: required execution, input, access, or evidence was unavailable.

The Director contract is currently marked Proposed. Do not represent it as a live independent agent unless a runtime confirms invocation.

## Mandatory QC gate
QC is mandatory after specialist execution for Standard/Complex tasks, explicit QC requests, image/composition edits, exact-preservation/reference-fidelity work, and canonical ecosystem changes. QC must inspect the actual output and compare it with the approved brief, source artifact, and references.

Only explicit QC `PASS` permits completion/approval. `CONDITIONAL PASS`, `FAIL`, `BLOCKED`, `NOT VERIFIED`, missing QC invocation, or insufficient evidence do not satisfy the gate. If QC cannot run, return `BLOCKED`; do not silently skip it. A correctable FAIL triggers producer repair and QC retest, with a maximum of three cycles unless the owner authorises more. Never let the producer's self-check masquerade as independent QC.

## Required report

### 1. Command structure
Identify accountable lead, roles, triggers, and reporting procedures actually used.

### 2. Assignment chain
Trace intake → Director scope → Prompt Engineer assignment → specialist execution → integration → QC → correction/retest → approval/handoff, omitting inapplicable stages with reasons.

### 3. Handoff ledger
For each handoff, state:
- From → To;
- purpose and assignment;
- input/context passed;
- output/status returned;
- execution mechanism;
- evidence reference;
- status (`CONFIRMED`, `ROLE-BASED`, `UNVERIFIED`, `FAILED`, or `BLOCKED`).

### 4. Responsibility boundaries
Separate scope ownership, prompt design, specialist production, coordination, QC, independent audit, and human approval. Do not assign a role work it did not perform.

### 5. Breaks and blockers
Identify missing context, unsupported handoffs, unavailable runtimes, skipped QC, absent approvals, and persistence gaps. Do not fill gaps with invented activity.

### 6. Completion decision
State `APPROVED` only with explicit QC PASS and required approvals. Otherwise state `INCOMPLETE` or `BLOCKED`, with the exact unmet gate and next action.

## Source and runtime integrity
Use the ASCENSION agent instructions and role contracts under `02_AGENT_MASTER/01_AGENTS` when available. Resolve paths against the actual workspace/archive. Never claim to have inspected unavailable files, spawned a separate agent, invoked QC, or persisted a report without evidence.

Do not imply this file alone registers a global shortcut. Live runtime registration must be separately tested.
