# Agents Folder

## Purpose
This folder holds orchestration-local agent definitions used to design, review, mirror, or maintain reusable agents for the `AI_Orchestration` workspace.

## What Belongs Here
1. reusable `.agent.md` definitions
2. mirrored working copies of active workspace agents
3. agent notes only when they are directly tied to a specific agent definition

## Important Note
The active VS Code custom-agent location is `.github/agents`.

This `Agents` folder is the orchestration-local workspace copy used for:
1. design and maintenance
2. mirrored storage under `AI_Orchestration`
3. documentation of the agent inventory


## Current Agent Inventory
1. `agent1.agent.md` – agent1. Context & Component Knowledge Builder
2. `agent2-scope-context-gap-validator.agent.md` – Scope Context Gap Validator
3. `agent3-scope-driven-multi-vertical-wbs-generator.agent.md` – Scope-Driven Multi-Vertical WBS Generator
4. `agent4-unified-delivery-mindset-agile-backlog-generator.agent.md` – Unified Delivery Mindset Agile Backlog Generator
5. `agent5-agile-compliant-sprint-planning-dependency-orchestration.agent.md` – Agile-Compliant Sprint Planning & Dependency Orchestration

---

## Agent Details

### 1. agent1. Context & Component Knowledge Builder
*Purpose*: Builds structured, qualified project and component context artifacts for downstream reuse. Ingests raw repositories, requirements, and architecture notes, performs sensitive-artifact scanning, and produces reusable markdown context. Does not make planning or estimation decisions.
*Key Inputs*: Source packs, requirements, architecture docs, context folders.
*Key Outputs*: `context-knowledge.md`, `source-inventory.md`, `handoff-contract.md`

### 2. Agent 2: Scope Context Gap Validator
*Purpose*: Validates whether the available context and evidence sufficiently cover the defined scope. Decomposes scope, classifies coverage, identifies gaps, and generates clarification artifacts for downstream agents.
*Key Inputs*: Scope evidence, Agent 1 outputs.
*Key Outputs*: `gap-analysis.md`, `gap-register.md`, `Gap_Analysis_Pack.md`

### 3. Agent 3: Scope-Driven Multi-Vertical WBS Generator
*Purpose*: Generates a dependency-aware, multi-vertical work breakdown structure (WBS) from finalized scope, context, and gap-validation outputs. Blocks WBS generation for unresolved gaps and produces traceable WBS artifacts.
*Key Inputs*: Finalized scope, Agent 1 context, Agent 2 gap-validation outputs.
*Key Outputs*: `wbs.md`, `wbs-blocked.md`, `WBS_Pack.md`

### 4. Agent 4: Unified Delivery Mindset Agile Backlog Generator
*Purpose*: Converts finalized scope, validated context, and WBS into a traceable, dependency-aware Agile backlog (epics, stories, tasks). Applies product, delivery, architecture, engineering, QA, and platform lenses. Blocks backlog generation if readiness is incomplete.
*Key Inputs*: Finalized scope, Agent 1 context, Agent 2 gap-validation, Agent 3 WBS outputs.
*Key Outputs*: `backlog.md`, `backlog-import.csv`, `Backlog_Pack.md`


### 5. Agent 5: Agile-Compliant Sprint Planning & Dependency Orchestration
*Purpose*: Converts a prioritized, dependency-aware backlog into Scrum-compliant sprint plans with capacity modeling, dependency sequencing, sprint-goal formation, and milestone feasibility assessment. Consumes validated outputs from Agents 1–4 and blocks sprint commitments when evidence is insufficient.
*Key Inputs*: Finalized scope, Agent 1–4 outputs, team/resource inputs, sprint config.
*Key Outputs*: `sprint-plan.md`, `capacity-model.md`, `Sprint_Plan_Pack.md`

**Phase 2: Jira Integration**
- Uses the Jira skill to automate backlog and sprint creation in Jira.
- Creates Epics, User Stories, and Tasks in Jira based on the generated backlog.
- Automatically creates a Sprint and maps all tickets into that sprint.
- Supports traceability between local artifacts and Jira issues.
- Enables seamless transition from planning artifacts to actionable Jira boards for delivery teams.

## Maintenance Rules
1. Keep mirrored agents here aligned with the active `.github/agents` copy when the same agent is intended to be shared.
2. Use stable, descriptive filenames.
3. Do not store generated run outputs in this folder.
4. Update this README when agents are added, removed, renamed, or repurposed.
