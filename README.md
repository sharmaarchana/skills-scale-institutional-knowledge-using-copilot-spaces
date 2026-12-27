# OctoAcme Project Management Docs

This repository provides the operating guide for OctoAcme project teams. It connects the project's business need, delivery plan, execution practices, release controls, roles, communication, and continuous improvement into one consistent, lightweight process.

## Process summary

OctoAcme starts each project by validating the business need and aligning stakeholders. Initiation produces a project one-pager, success metrics, stakeholders and champions, a high-level timeline, initial risks, resource needs, and a go/no-go decision. Approved work moves into planning, where the team runs a kickoff, prioritizes an estimated backlog with acceptance criteria, defines the Definition of Done, maps dependencies and milestones, and establishes the test and release approach.

Delivery is tracked through a project board and a predictable team rhythm. Work moves across Backlog, Ready, In Progress, In Review, QA, and Done. Teams deliver small pull requests that link to issues and acceptance criteria, run automated tests and linting in CI, obtain review approval, and complete unit, integration, end-to-end smoke, security, and manual QA checks as appropriate. Daily standups focus on progress and blockers, weekly delivery syncs report status and risks, and demos review completed work at sprint or milestone boundaries.

Release and operations require all acceptance criteria to be met, CI and security checks to pass, release notes and rollback plans to be ready, and smoke tests to verify staging and production. Teams document incidents, notify the appropriate responders, and communicate outcomes and next steps to stakeholders. Risks remain visible in a risk register with impact, likelihood, ownership, mitigation, and status; blockers escalate from team triage through the Project Manager and Product Lead to sponsor-level support when needed.

The PM coordinates delivery, schedules, risks, resources, and communications; the PdM owns the problem, outcomes, backlog priority, and success measures; developers implement, test, review, estimate, and mitigate technical risks; and QA validates quality and acceptance. Stakeholders provide input and approvals. Retrospectives after sprints, releases, milestones, or incidents capture successes and gaps, assign owned action items with due dates, and review their impact in regular delivery updates.

## Documentation index

- [Project Management Overview](docs/octoacme-project-management-overview.md)
- [Project Initiation](docs/octoacme-project-initiation.md)
- [Project Planning](docs/octoacme-project-planning.md)
- [Execution and Tracking](docs/octoacme-execution-and-tracking.md)
- [Risk Management and Communication](docs/octoacme-risks-and-communication.md)
- [Release and Deployment](docs/octoacme-release-and-deployment.md)
- [Retrospective and Continuous Improvement](docs/octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](docs/octoacme-roles-and-personas.md)

## How to use this documentation

Start with the Project Management Overview for the shared lifecycle and principles. Use the initiation and planning guides before work begins, execution and risk guides while delivery is underway, and the release and retrospective guides for launch and follow-up. Keep project plans, status, risks, and decisions in the repository's project README or the relevant release and planning documents so every team member has a current source of truth.
