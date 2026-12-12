# Blueprint agentic workflow

## **Purpose**

The Blueprint Agentic Workflow aims to transform an initial idea for a product, investigation or experimental development project into a structured project blueprint.

Through collaboration between specialized AI agents and the user, the workflow helps establish an initial project definition by identifying business objectives, functional and technical requirements, constraints, and architectural drivers.

Based on this definition, the workflow generates a structured project roadmap composed of epics, User Stories and Technical Tasks, establishing their relationships, dependencies and implementation priorities.

The resulting blueprint provides a foundation for understanding the project's scope, organizing the work ahead and guiding its subsequent execution. It is intended to support project planning and decision-making rather than produce a fully specified, development-ready backlog.

## Workflow
![Diagram](/docs/diagrams/flow-diagram.png)

The workflow consists of five stages coordinated through specialized agent roles. Some agents execute independently or in parallel, and certain roles, such as Task Writer, may have multiple executions depending on the number of generated epics.

Stages:
1. Initialization
2. Requirement Analysis
3. Refinement
4. Readiness Assessment
5. Roadmap builder

### **Initialization Stage**

The Initialization stage establishes the project context and prepares the resources required for the subsequent stages of the workflow.

It is responsible for identifying the target project, initializing or retrieving its project hub in Notion, discovering existing project information and tracking relevant metadata. It also generates a directory of available context resources, allowing downstream agents to retrieve the information relevant to their responsibilities.

#### **Execution**

The Initializer agent starts by identifying the target project using the information provided by the user. If the corresponding project task or reference cannot be identified, the workflow must stop and request clarification rather than assuming which project should be initialized.

Once the project has been identified, the agent retrieves its project hub in Notion. If the hub does not exist, it creates the necessary structure. If it already exists, the agent retrieves its available information and metadata.

The agent then discovers the existing project resources, including the functional and technical requirements pages, and records their identifiers and available metadata, such as their last modification timestamps. Missing resources are identified and registered as unavailable or uninitialized, rather than being populated with assumed information.

Finally, the Initializer generates a directory of resources that acts as a reference for downstream agents. This directory includes the available resource identifiers, descriptions and relevant metadata, enabling Just-in-Time context loading throughout the workflow.

#### **Agents involved**
- Initializer

#### **Resources**
- Notion
- User input

#### **Output**
- Initialized or retrieved project hub in Notion.
- Directory of available context resources.
- Initial metadata and resource discovery information.

### **Requirement Analysis**

The Requirement Analysis stage aims to understand the project's objectives, scope and expected value, translating the initial project idea into a structured set of business and technical requirements.

The analysis is performed through two specialized pipelines that execute in parallel: the Business Analyst pipeline and the Technical Consultant pipeline.

#### **Execution**

Both pipelines receive the project context prepared during the Initialization stage. Each agent analyzes the available information within its area of responsibility and produces its corresponding requirements documentation.

During the analysis, agents also identify ambiguities, assumptions, missing information and questions that require clarification from the business owner. These findings are recorded in individual, run-scoped notes files for further processing during the Refinement stage.

Each pipeline includes a dedicated validation agent responsible for evaluating its corresponding outputs against the standards and quality criteria defined for the workflow. If validation identifies issues, the validator returns its findings to the responsible analyst for revision. The analyst must address the findings and resubmit its output for validation. This cycle is repeated until the output satisfies the defined validation criteria.

#### **Business Analyst Pipeline**

The Business Analyst is responsible for analyzing the project from a business perspective, identifying the needs and expected outcomes of the proposed solution. Its primary responsibility is to translate the project idea into functional requirements, covering business objectives, user needs, processes, business rules and expected system behavior.

#### **Technical Consultant Pipeline**

The Technical Consultant is responsible for identifying the technical requirements and constraints that the proposed solution must satisfy. Its analysis covers non-functional requirements, quality attributes, technical constraints, data requirements, security and privacy, and operational considerations.

Additionally, the Technical Consultant identifies architectural drivers that may influence subsequent architecture decisions, without prescribing specific implementation solutions.

Agents Involved:
- Business Analyst 
- Technical Consultant
- Business Analyst Validator
- Technical Consultant Validator

Resources:
- Directory of resources
- Notion pages

Output:
- Functional requirements page in notion
- Technical requirements page in notion
- Business Analyst notes markdown file
- Technical Consultant notes markdown file

### **Refinement Phase**

The Refinement phase aims to resolve ambiguities, assumptions and open questions identified during the Requirement Analysis stage through an iterative interaction between the Aggregator agent and the business owner or an equivalent stakeholder.

#### **Execution**

The Aggregator collects the findings recorded by the Business Analyst and Technical Consultant, consolidating related questions, identifying dependencies and prioritizing the information that requires clarification.

The Aggregator conducts an iterative conversation with the stakeholder, presenting questions in manageable groups and requesting further clarification when answers are incomplete or ambiguous.

Answers and clarifications are recorded in the corresponding analyst notes and made available to the responsible analysts for further processing. Once the clarifications have been collected, the Aggregator triggers a new execution of the entire Requirement Analysis stage (Phase 2). Both the Business Analyst and Technical Consultant pipelines are executed again, including their respective validation processes, to incorporate the new information and update the requirements documentation.

The Aggregator does not independently define or approve business or technical requirements, nor does it modify the canonical requirements pages; these remain under the responsibility of their respective analysts.

This process may be repeated until the identified clarifications have been addressed sufficiently to proceed to the Readiness Assessment stage. Any remaining unresolved questions or assumptions are preserved for evaluation during the assessment.

Agents involved:
- Aggregator

Resources:
- Functional Requirements page
- Technical Requirements page
- Business Analyst notes Markdown files
- Technical Consultant notes Markdown files

Output:
- Recorded clarifications and updated analyst notes.
- Updated requirements pages, following analyst refinement.

### **Readiness Assessment**

The Readiness Assessment stage evaluates whether the functional and technical requirements are sufficiently mature to support roadmap planning.

The assessment is performed by the Quality Gate agent, which analyzes the requirements documentation and provides a readiness recommendation based on its completeness, consistency, traceability, testability and remaining uncertainties.

#### **Readiness Levels**

The assessment uses a three-level classification:

**Red — Not Ready**

Critical information is missing, or unresolved blockers prevent meaningful or reliable roadmap planning. Further refinement is recommended before proceeding.

**Yellow — Ready with Significant Uncertainties**

Some requirements or decisions remain unresolved, introducing risks that may affect project scope, estimates or timelines. However, no identified blocker prevents roadmap planning from starting. The project may proceed with human approval and documented risks.

**Green — Ready to Start**

The requirements are sufficiently complete, consistent and traceable to support roadmap planning. Remaining uncertainties do not represent significant blockers to the next stage.

#### **Execution**

The Quality Gate agent evaluates the requirements pages, identifies blockers and risks, and produces a readiness recommendation supported by its findings.

The Quality Gate does not independently authorize the transition to the next stage. A human stakeholder must review the assessment and explicitly approve progression to the Roadmap Builder stage.

If the assessment returns Red, further refinement is recommended before another readiness assessment is performed. Yellow and Green assessments may proceed with human approval.

A human stakeholder may override a Red assessment and authorize progression to the Roadmap Builder stage. Such overrides must include an explicit acknowledgment of the identified blockers, accepted risks and justification for proceeding. The original readiness classification must remain unchanged and the override decision must be recorded in the readiness report.

Agents involved:
- Quality Gate

Resources:
- Functional Requirements page
- Technical Requirements page

Output:
- Readiness report, including classification, findings, blockers, risks and recommendation.
- Human approval decision.

### **Roadmap Builder**

The Roadmap Builder stage aims to transform the approved functional and technical requirements into a structured project blueprint, defining the major work areas and their associated implementation tasks.

The output represents a high-level plan for the project rather than a collection of development-ready Product Backlog Items (PBIs). Its purpose is to establish scope, organization, dependencies and traceability, while allowing implementation details to evolve during subsequent development.

#### **Execution**

The Roadmap Builder analyzes the requirements and groups related work into epics, primarily organized around business capabilities. Technical requirements that represent substantial standalone work may be organized into independent technical epics.

The generated epics are ordered according to their dependencies and implementation priorities, forming a high-level project roadmap.

Once the epics have been generated, a Task Writer agent is executed in parallel for each epic. Each Task Writer receives the context of its assigned epic and the relevant requirements, and is responsible for breaking down the epic into User Stories and Technical Tasks.

The generated work items should provide enough detail to communicate the intended work, its expected outcomes and its relationship to the corresponding requirements. They do not need to be fully refined or development-ready, as they may be modified, split or expanded during implementation.

#### **Review and Approval**

The generated roadmap, epics and work items are persisted in dedicated Notion databases under the project's hub. They remain in a pending review state until the corresponding human approval decisions are recorded.

The approval process follows three levels:

- **Roadmap approval:** Requires all epics within the roadmap to have been individually approved. The reviewer evaluates the overall scope, structure, dependencies and coverage of the project.
- **Epic approval:** Each epic requires explicit human approval. The reviewer evaluates its objective, scope, requirement traceability and dependencies.
- **Task review:** User Stories and Technical Tasks do not require individual approval for their parent epic or roadmap to be approved. They remain flexible artifacts that can be refined as the project progresses.

Approval decisions are associated with specific artifact versions. Changes to an approved epic's objective, scope or requirement coverage invalidate its previous approval and require a new review. Minor changes to its associated tasks do not automatically invalidate the epic's approval.

For the MVP, the workflow generates Markdown exports of the roadmap and its associated artifacts to support human review. A dedicated user interface for reviewing and managing approvals is outside the current scope.

#### **Publication**

Once the roadmap has been approved, its epics, User Stories and Technical Tasks can be published to Azure DevOps for project execution.

The publication process must preserve the relationships between work items and their corresponding requirements and parent epics.

After successful publication has been verified, the corresponding Notion records are moved to an archive database under the project's hub. Archived records retain their approval history, original artifact information and Azure DevOps work item references, allowing them to be retrieved for traceability and auditing.

Azure DevOps becomes the source of truth for published work items and their subsequent execution.

#### **Scope**

The MVP focuses on generating an ordered project roadmap, identifying dependencies and producing a structured hierarchy of epics, User Stories and Technical Tasks.

Detailed delivery scheduling, including resource allocation, duration estimates, capacity planning and Gantt timelines, is outside the current scope.

#### **Agents involved**
- Roadmap Builder
- Task Writer (one execution per epic)

#### **Resources**
- Functional Requirements page
- Technical Requirements page
- Project Notion hub and databases

#### **Output**
- High-level project roadmap.
- Epics with requirement traceability and dependencies.
- User Stories and Technical Tasks associated with their parent epics.
- Markdown review exports.
- Approval records and artifact version history.
- Published work items in Azure DevOps.
- Archived Notion records with Azure DevOps references.


