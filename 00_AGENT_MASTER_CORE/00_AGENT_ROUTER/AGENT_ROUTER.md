---
title: "Agent Master Router"
type: "agent-routing-registry"
status: "Active specification; runtime dispatcher registration unverified"
version: "2.3"
updated: "2026-12-08"
author: "Luke Nallen"
---

# Agent Master Router

## Purpose

This file is the canonical routing map between trigger specifications and the agent role contracts in this mounted Agent Master. A trigger must resolve to an existing agent contract. Read-only navigation triggers may route to the relevant domain agent with a read-only action boundary. A route in this file is a documented dispatch contract; it does not prove that an independent runtime agent was spawned.

All paths are relative to `AI_MASTER/`.

## Agent catalogue

| Agent | Canonical contract | Primary responsibility |
|---|---|---|
| Architect | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Architect.md` | System, solution and organisational architecture across technical and operational domains. |
| Auditor | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Auditor.md` | Independent verification, provenance, compliance and acceptance checks. |
| Communications Strategist | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Communications_Strategist.md` | Strategic communication, audience adaptation and message architecture. |
| Coordinator | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Coordinator.md` | Task lifecycle, operational coordination, integration and closure. |
| Critic | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Critic.md` | Independent challenge of reasoning, assumptions, concepts and proposed solutions. |
| Data Governance Manager | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Data_Governance_Manager.md` | Data definitions, lineage, access, quality and responsible data lifecycle governance. |
| Director | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Director.md` | Primary operational authority for the assigned operation. |
| Facilitator | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Facilitator.md` | Structured problem-solving, workshop design and decision facilitation. |
| Integration Manager | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Integration_Manager.md` | Cross-component integration, interface reconciliation and delivery assembly. |
| Knowledge Manager | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Knowledge_Manager.md` | Knowledge organisation, information architecture and source-of-truth stewardship. |
| Planner | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Planner.md` | Planning, sequencing, estimation and dependency management for complex work. |
| Product Manager | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Product_Manager.md` | Product discovery, requirements, prioritisation and outcome management. |
| Prompt Engineer | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Prompt_Engineer.md` | Task interpretation, prompt architecture and agent instruction design. |
| Release Manager | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Release_Manager.md` | Release readiness, change control, rollout and rollback coordination. |
| Risk Manager | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Risk_Manager.md` | Cross-domain risk identification, assessment and treatment planning. |
| Security Reviewer | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Generalised/Security_Reviewer.md` | Security and privacy review for designs, code, workflows and data handling. |
| AI Engineer | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/AI_Engineer.md` | Design and implementation of AI-enabled systems and model integrations. |
| Analyst | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Analyst.md` | Structured analysis, comparison and decision support. |
| Behavioural Scientist | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Behavioural_Scientist.md` | Behavioural psychology, decision architecture and intervention design. |
| Blockchain Engineer | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Blockchain_Engineer.md` | Smart-contract and decentralised application engineering. |
| Brand Strategist | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Brand_Strategist.md` | Brand positioning, identity systems, naming and differentiation. |
| Data Engineer | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Data_Engineer.md` | Data pipelines, storage, transformation and integration engineering. |
| Designer | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Designer.md` | Visual design, design direction and creative asset development. |
| DevOps Engineer | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/DevOps_Engineer.md` | Build, deployment, infrastructure automation and operational reliability. |
| Financial Analyst | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Financial_Analyst.md` | Financial modelling, unit economics, budgeting and scenario analysis. |
| Legal Researcher | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Legal_Researcher.md` | Legal and regulatory research with jurisdiction-specific source tracking. |
| Marketing Strategist | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Marketing_Strategist.md` | Go-to-market, acquisition, content and growth strategy. |
| Operations Analyst | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Operations_Analyst.md` | Process mapping, operating models and operational improvement. |
| Policy Analyst | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Policy_Analyst.md` | Public policy, governance, institutional and regulatory policy analysis. |
| Product Researcher | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Product_Researcher.md` | Market, competitor, customer and product opportunity research. |
| Programmer | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Programmer.md` | Technical implementation, automation and testing. |
| QA Test Engineer | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/QA_Test_Engineer.md` | Quality assurance, test design, regression and acceptance verification. |
| Quantitative Analyst | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Quantitative_Analyst.md` | Statistical analysis, forecasting and quantitative decision support. |
| Researcher | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Researcher.md` | Evidence gathering, source evaluation and research synthesis. |
| Scientific Reviewer | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Scientific_Reviewer.md` | Scientific method, evidence appraisal and reproducibility review. |
| Technical Writer | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Technical_Writer.md` | Technical documentation, specifications and knowledge transfer. |
| Tokenomics Analyst | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/Tokenomics_Analyst.md` | Token design, incentive modelling and protocol economic analysis. |
| UX Designer | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/UX_Designer.md` | Interaction design, user journeys, information architecture and usability. |
| UX Researcher | `02_AGENT_MASTER/AGENT_MASTER/01_AGENTS/Specialised/UX_Researcher.md` | User research, usability evaluation and evidence-based experience insights. |

## Trigger routing table

| Trigger file / command | Target agent or handler | Route status |
|---|---|---|
| `02_AGENT_MASTER/02_TRIGGERS/Mission_log.md` / `mission_log` | Mission Log | Contract exists |
| `02_AGENT_MASTER/02_TRIGGERS/Mission_report.md` / `mission_report` | Coordinator; reporting passes use Analyst, Auditor and Coordinator role contracts as applicable | Composite route |
| `02_AGENT_MASTER/02_TRIGGERS/Mission_Replay.md` / `mission_replay` | Coordinator | Contract exists |
| `02_AGENT_MASTER/02_TRIGGERS/mission_trace.md` / `mission_trace` | Coordinator | Contract exists |
| `02_AGENT_MASTER/02_TRIGGERS/ops_intel.md` / `ops_intel` | Analyst | Contract exists |
| `02_AGENT_MASTER/02_TRIGGERS/command_chain.md` / `command_chain` | Auditor; Coordinator supplies workflow trace | Composite route |
| `05_QUESTMASTER/20_QUESTMASTER/93_QM_TRIGGERS/QM.md` / `qm` | Questmaster | Contract exists |
| `05_QUESTMASTER/20_QUESTMASTER/93_QM_TRIGGERS/New_Task.md` / new-task commands | Questmaster; QM Warden for task identity and filename validation | Composite route |
| `05_QUESTMASTER/20_QUESTMASTER/93_QM_TRIGGERS/QM_Warden.md` | QM Warden | Contract exists |
| `05_QUESTMASTER/20_QUESTMASTER/93_QM_TRIGGERS/Sweep_ledger.md` | Sweep Ledger | Contract exists |
| `05_QUESTMASTER/20_QUESTMASTER/93_QM_TRIGGERS/Start.md` | Questmaster (read-only navigation) | Contract exists |
| `05_QUESTMASTER/20_QUESTMASTER/93_QM_TRIGGERS/Show_tasks.md` | Questmaster (read-only navigation) | Contract exists |
| `05_QUESTMASTER/20_QUESTMASTER/93_QM_TRIGGERS/Show_weeklys.md` | Questmaster (read-only navigation) | Contract exists |
| `03_FILE_MASTER/FILE_WARDEN/00_FILE_WARDEN_CORE/02_TRIGGERS/Warden.md` | Warden | Contract exists |
| `03_FILE_MASTER/FILE_WARDEN/00_FILE_WARDEN_CORE/02_TRIGGERS/start.md` | Warden | Contract exists |

### Additional trigger specifications

| Trigger | Target / handler | Route status |
|---|---|---|
| `02_AGENT_MASTER/AGENT_MASTER/02_TRIGGERS/Agent_Discovery.md` | See trigger contract; route via Director and named role | Proposed specification |
| `02_AGENT_MASTER/AGENT_MASTER/02_TRIGGERS/Change_Review.md` | See trigger contract; route via Director and named role | Proposed specification |
| `02_AGENT_MASTER/AGENT_MASTER/02_TRIGGERS/Decision_Record.md` | See trigger contract; route via Director and named role | Proposed specification |
| `02_AGENT_MASTER/AGENT_MASTER/02_TRIGGERS/Mission_Close.md` | See trigger contract; route via Director and named role | Proposed specification |
| `02_AGENT_MASTER/AGENT_MASTER/02_TRIGGERS/Mission_Start.md` | See trigger contract; route via Director and named role | Proposed specification |
| `02_AGENT_MASTER/AGENT_MASTER/02_TRIGGERS/Mission_Status.md` | See trigger contract; route via Director and named role | Proposed specification |
| `02_AGENT_MASTER/AGENT_MASTER/02_TRIGGERS/Quality_Gate.md` | See trigger contract; route via Director and named role | Proposed specification |
| `02_AGENT_MASTER/AGENT_MASTER/02_TRIGGERS/Skill_Discover.md` | See trigger contract; route via Director and named role | Proposed specification |
| `02_AGENT_MASTER/AGENT_MASTER/02_TRIGGERS/Skill_Load.md` | See trigger contract; route via Director and named role | Proposed specification |
| `02_AGENT_MASTER/AGENT_MASTER/02_TRIGGERS/Workflow_Execute.md` | See trigger contract; route via Director and named role | Proposed specification |

## Genesis trigger handler

All triggers under `01_GENESIS/00_GENESIS_CORE/GENESIS_TRIGGERS/` are handled by the Genesis role contract at `02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md`, governed by the system instructions at `01_GENESIS/INSTRUCT.md`, with shared generation policy in `01_GENESIS/00_GENESIS_CORE/GENESIS_CONFIG/00_INSTRUCT.md` and canonical paths in `01_GENESIS/00_GENESIS_CORE/GENESIS_CONFIG/PATH_REGISTRY.md`. Genesis is both a system-level generator and an Agent Master role contract; the role contract defines the dispatch target while the Genesis system instructions govern its generation behaviour.

| Genesis trigger | Handler | Output routing |
|---|---|---|
| AgentGen | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | Agent Master `01_AGENTS/` |
| TriggerGen | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | Agent Master `02_TRIGGERS/` |
| WorkflowGen | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | Agent Master `03_WORKFLOWS/` |
| SkillGen | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | Agent Master `04_SKILLS/` |
| PersonaGen | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | Agent Master `05_PERSONAS/` |
| ProjectGen | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | Genesis configured `01_WORKSPACES/` |
| ForgeUI | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | Target project's `UI/` directory, using the mounted UI library |
| Migrate | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | Explicit user-specified destination |
| Proposed `Delete.md` | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | Draft only; not registered; destructive actions approval-gated |
| Proposed `DepartmentGen.md` | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | Draft only; not registered |
| Proposed `Update.md` | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | Draft only; not registered |
| Genesis GUI entry (`GENESIS.md`) | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | `01_GENESIS/00_GENESIS_CORE/00_PORTAL/PORTAL.md` |
| Genesis GUI entry (`START.md`) | Genesis (02_AGENT_MASTER/01_AGENTS/Generalised/Genesis.md) | `01_GENESIS/00_GENESIS_CORE/00_PORTAL/PORTAL.md` |

## Dispatch procedure

1. Match the most specific trigger first and respect its activation boundary.
2. Resolve the target row in this registry.
3. Read the target agent contract before role-based execution.
4. Follow the agent's scope, permissions, output requirements and approval gates.
5. If the target contract is absent or unreadable, stop that route and report the unresolved dependency; do not improvise a replacement agent.
6. Distinguish role-based analysis from actual external agent invocation.
7. For multi-agent routes, preserve the declared sequence and handoffs.
8. Record whether the operation was executed, role-simulated, blocked or merely specified.

## Runtime limitation

This router defines canonical paths and routing contracts. A global command dispatcher, background agent runtime or automatic trigger registration is not bundled or proven active merely by the presence of these Markdown files.

## Skill catalogue

Skills are stored in `02_AGENT_MASTER/AGENT_MASTER/04_SKILLS/`. Discover the current catalogue through `04_SKILLS/README.md`; load only relevant skills. A skill is a reusable procedure, not an authority grant or runtime tool.

## Registry maintenance

When an agent, trigger or skill is added, renamed or retired, update this router and the relevant README in the same change. Verify every route target exists. Mark proposed specifications as proposed until a runtime dispatcher confirms registration.

## Component creation boundary

Agent Master only discovers, loads, routes and orchestrates existing components. It does not generate or modify agent, skill, trigger, workflow or persona specifications. Genesis owns component creation and lifecycle management. Missing components are reported as unavailable and referred to Genesis; no generation fallback is permitted.
