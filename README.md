# Blueprint

**Blueprint is an experimental agentic workflow designed to turn early-stage project ideas into structured, actionable project blueprints.**

The project explores how specialized AI agents can collaborate with humans to transform loosely defined ideas into concrete project definitions, helping reduce the cognitive overhead of planning and making it easier to move from ideation towards execution.

The initial implementation is a personal experiment focused on software projects, investigations and experimental development initiatives. It aims to establish project objectives, functional and technical requirements, constraints, architectural drivers, and an initial roadmap.

Beyond the MVP, Blueprint explores the potential of evolving into a configurable project-planning tool for small teams and startups, incorporating capabilities such as team composition, resource allocation, milestones, delivery scheduling and integrations with different project management platforms.

## Project Status

**Current phase: Design**

Blueprint is currently in its design phase. The workflow's overall structure and intended responsibilities have been outlined, but several architectural and implementation decisions remain open.

Current design efforts focus on:

- Defining the responsibilities and boundaries of individual agents.
- Designing agent interactions, orchestration, and validation mechanisms.
- Establishing context management and information-sharing strategies.
- Defining persistence, approval, and integration mechanisms.
- Establishing the technical architecture and implementation approach.

The repository currently serves primarily as a workspace for design documentation and future implementation.

**The workflow is not yet implemented or ready for production use.**

## Workflow Overview

Blueprint is organized into five stages:

1. **Initialization:** Identifies the project, prepares its Notion workspace, and discovers the resources required by downstream agents.
2. **Requirement Analysis:** Uses parallel Business Analyst and Technical Consultant pipelines to identify and document functional and technical requirements.
3. **Refinement:** Facilitates iterative clarification between the agents and human stakeholders, allowing requirements to evolve as new information becomes available.
4. **Readiness Assessment:** Evaluates the maturity of the requirements and supports human decisions about whether the project is ready for roadmap planning.
5. **Roadmap Builder:** Generates a structured project blueprint consisting of a roadmap, epics, User Stories, and Technical Tasks.

Human oversight is incorporated throughout the workflow, particularly during requirements refinement, readiness assessment, and blueprint approval.

For a detailed description of each stage, see [Workflow Documentation](docs/workflow.md).

## Design Principles

Blueprint is being designed around the following principles:

- **Human-in-the-loop:** AI agents support project definition and planning, while critical decisions remain under human control.
- **Specialized agent responsibilities:** Each agent operates within a defined scope of responsibility.
- **Just-in-time context management:** Agents retrieve relevant information when needed rather than loading the entire project context.
- **Iterative refinement:** Requirements can be revisited and improved through stakeholder feedback and validation.
- **Traceability:** Generated artifacts should remain connected to their originating requirements.
- **Separation of planning and execution:** The blueprint establishes an initial project structure without requiring every work item to be development-ready.

## Documentation

| Document | Description |
|---|---|
| [Workflow](docs/workflow.md) | Detailed description of the workflow stages, agent responsibilities, and expected outputs. |
| Architecture *(planned)* | System components, agent interactions, orchestration, state management, and integration design. |
| [Responsible AI](RESPONSIBLE_AI.md) | Principles and guidelines for responsible AI use in the project. |

## Planned Integrations

The current workflow design includes:

- **Notion:** Project context, requirements documentation, generated blueprint artifacts, and review processes.
- **Azure DevOps:** Publication and management of approved work items during project execution.

Integration details and implementation technologies will be defined during subsequent design phases.

## Development Roadmap

The project is expected to progress through the following broad phases:

1. **Workflow Design:** Define the workflow stages, responsibilities, boundaries, and expected outputs.
2. **Architecture Design:** Define the technical architecture, agent orchestration, persistence, and integration strategies.
3. **Implementation:** Develop and integrate the workflow components.
4. **Validation and Testing:** Evaluate agent behavior, output quality, and end-to-end workflow reliability.

These phases describe the intended development direction and do not represent committed delivery dates.

## Responsible AI

Blueprint is intended to support human decision-making rather than replace it. Its design emphasizes transparency, traceability, validation, and human oversight.

Detailed principles governing the use of AI during development and within the workflow will be documented in [`RESPONSIBLE_AI.md`](RESPONSIBLE_AI.md).