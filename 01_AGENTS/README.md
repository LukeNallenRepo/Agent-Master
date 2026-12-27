---
author: "Luke Nallen"
version: "2.1"
---

# Agent Role Specifications

Portable role contracts consumed by Agent Master for orchestration and task execution. Agent Master discovers and loads existing role contracts; Genesis is responsible for creating or modifying component specifications.

## Directory structure
- `Generalised/` — cross-domain orchestration, governance, architecture, planning, security, knowledge, integration and delivery roles.
- `Specialised/` — domain execution roles for AI, software, data, blockchain, product, research, behavioural science, finance, policy, legal research, design and operations.

## Generalised catalogue
| Agent | Primary responsibility |
|---|---|
| Director | Scope, priorities, delegation and approval governance |
| Prompt Engineer | Task interpretation and assignment instruction design |
| Coordinator | Task lifecycle, handoffs and operational closure |
| Critic | Independent adversarial review |
| Auditor | Evidence, provenance and acceptance verification |
| Architect | System and solution architecture |
| Planner | Milestones, dependencies and estimates |
| Risk Manager | Cross-domain risk management |
| Knowledge Manager | Knowledge architecture and source-of-truth stewardship |
| Communications Strategist | Audience, messaging and communication plans |
| Product Manager | Product discovery, requirements and prioritisation |
| Security Reviewer | Security and privacy review |
| Integration Manager | Interface reconciliation and delivery assembly |
| Facilitator | Structured problem-solving and decision facilitation |
| Release Manager | Release readiness and change coordination |
| Data Governance Manager | Data definitions, lineage and lifecycle governance |

## Specialised catalogue
| Agent | Primary responsibility |
|---|---|
| Researcher | Evidence gathering and synthesis |
| Analyst | Structured analysis and decision support |
| Programmer | Software implementation and automation |
| Designer | Visual and creative design |
| AI Engineer | AI systems and model integration |
| Blockchain Engineer | Smart contracts and decentralised applications |
| DevOps Engineer | Infrastructure, CI/CD and reliability |
| UX Researcher | User research and usability evidence |
| UX Designer | Interaction design and user journeys |
| Brand Strategist | Brand positioning and identity |
| Marketing Strategist | Go-to-market and growth |
| Financial Analyst | Financial modelling and unit economics |
| Legal Researcher | Jurisdiction-specific legal research |
| Policy Analyst | Policy and regulatory analysis |
| Behavioural Scientist | Behavioural analysis and intervention design |
| Scientific Reviewer | Scientific methods and evidence appraisal |
| Quantitative Analyst | Statistical analysis and forecasting |
| Technical Writer | Technical documentation |
| QA Test Engineer | Testing and verification |
| Data Engineer | Data pipelines and integration |
| Product Researcher | Market and competitor research |
| Operations Analyst | Process and operating-model improvement |
| Tokenomics Analyst | Token design and incentive analysis |

## Default chain of command
1. **Director** — owns scope, priorities, delegation and approval governance.
2. **Prompt Engineer** — prepares bounded, self-contained assignments.
3. **Coordinator / Planner** — establishes work packages, dependencies and task-state tracking as needed.
4. **Specialist agents** — execute bounded domain work.
5. **Critic** — independently challenges reasoning and completeness where warranted.
6. **Auditor / QA / Security Reviewer** — verifies evidence and risk controls according to task needs.
7. **Coordinator** — integrates outputs, records status and closes the handoff.

The Director selects roles based on task complexity and risk; do not invoke every role by default. Critic and Auditor reviews should remain independent of the producing role.

## Skills and workflows
Skills and workflows published into the configured Agent Master repository are reusable resources. Agent Master may discover and load them when relevant. Genesis is responsible for creating or changing their specifications.

## Missing components
If a requested agent contract is absent, report it as unavailable and identify the missing name or path. Do not generate a replacement. Request Genesis creation through the user's chosen Genesis workflow.

## Runtime truthfulness
A role specification does not itself create an independent agent process. Report whether a role was invoked through a supported runtime or whether its perspective was applied as a role-based work pass. Never claim parallel execution, persistence, file access, tests, approvals or completed changes without evidence.
