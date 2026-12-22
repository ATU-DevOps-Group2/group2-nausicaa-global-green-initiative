# Individual Project Contribution Log

**Author:** Maksym Voronianskyi

Use the [Contribution Log Template](TEMPLATE_LOG.md)
to record individual project contributions.

---

## Contribution Records

## 2026-12-18 | Establish individual project contribution logs

**Sprint:** Sprint 0
**Jira:** [KAN-189](https://group2prototype.atlassian.net/browse/KAN-189)  
**Activity type:** Documentation

### Contribution

- Proposed a standardised approach to recording individual
  project contributions.
- Created a Markdown contribution log template.
- Created individual contribution logs for all 10 team members.
- Defined guidelines for maintaining contribution logs.
- Organised the implementation into three Jira subtasks.

### Outcome

- A standard contribution log structure has been implemented.
- Each team member has a dedicated Markdown file.
- Documentation is ready for team review and approval.

### Evidence

- [KAN-190 – Contribution log template](https://group2prototype.atlassian.net/browse/KAN-190)
- [KAN-191 – Individual contribution logs](https://group2prototype.atlassian.net/browse/KAN-191)
- [KAN-192 – Maintenance process](https://group2prototype.atlassian.net/browse/KAN-192)
- [Contribution Log Template](TEMPLATE_LOG.md)
- [GitHub Pull Request #9](https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative/pull/9)

---

## 2026-12-18 | Application Architecture proposal

**Sprint:** Sprint 0<br>
**Jira:** [KAN-183](https://group2prototype.atlassian.net/browse/KAN-183)<br>
**Activity type:** Architecture

### Contribution

- Designed the proposed three-tier application architecture.
- Defined the internal layered backend structure.
- Analyzed independent component deployment compared
  with a single deployable monolithic application.
- Documented architectural advantages, trade-offs
  and additional implementation requirements.
- Created the architecture diagram and Markdown document.
- Established the system architecture overview and review process.
- Submitted the proposal for team discussion.

### Outcome

- Application Architecture proposal documented.
- Architecture Draft Pull Request created.
- Awaiting team feedback and agreement.

### Evidence

- [Application Architecture](../architecture/01-application.md)
- [System Architecture Overview](../ARCHITECTURE.md)
- [GitHub Draft PR #10](https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative/pull/10)

---

## 2026-12-19 | Component Deployment Architecture proposal

**Sprint:** Sprint 0<br>
**Jira:** [KAN-184](https://group2prototype.atlassian.net/browse/KAN-184)<br>
**Activity type:** Architecture

### Contribution

- Designed the proposed component deployment architecture.
- Defined the monorepo structure and independent deployment units.
- Proposed a base Compose file with environment-specific overrides.
- Defined staging and production environment isolation.
- Defined separate application and database networks.
- Analyzed architectural advantages, trade-offs and alternatives.
- Prepared the architecture diagram and supporting documentation.

### Outcome

- Component Deployment Architecture proposal documented.
- Documentation prepared for team review and discussion.

### Evidence

- [Component Deployment Architecture](../architecture/02-deployment.md)
- [System Architecture Overview](../ARCHITECTURE.md)
- [GitHub Draft PR #10](https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative/pull/10)

---

## 2026-12-19 | Local Development Architecture proposal

**Sprint:** Sprint 0<br>
**Jira:** [KAN-185](https://group2prototype.atlassian.net/browse/KAN-185)<br>
**Activity type:** Architecture

### Contribution

- Designed the proposed local development architecture.
- Defined the development-specific Compose configuration.
- Proposed reusing Dockerfiles across environments.
- Defined source code bind mounts and reload behavior.
- Defined the local development runtime using Werkzeug.
- Documented local access and persistent database storage.
- Analyzed architectural advantages, trade-offs and alternatives.
- Prepared the architecture diagram and documentation.

### Outcome

- Local Development Architecture proposal documented.
- Documentation prepared for team review and discussion.

### Evidence

- [Local Development Architecture](../architecture/03-local-development.md)
- [System Architecture Overview](../ARCHITECTURE.md)
- [GitHub Draft PR #10](https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative/pull/10)

---

## 2026-12-19 | Establish Sprint 0 and align project documentation

**Sprint:** Sprint 0<br>
**Jira:** [KAN-194](https://group2prototype.atlassian.net/browse/KAN-194)<br>
**Activity type:** Project Management / Documentation

### Contribution

- Reviewed the existing sprint allocation and identified preparatory work undertaken before the scheduled start of Sprint 1.
- Created Sprint 0: Project Foundations & Architecture, covering the period from 9 to 23 December 2026.
- Activated Sprint 0 in Jira on 19 December 2026.
- Reallocated preparatory project work, including 10 parent tasks and 53 associated subtasks.
- Separated architecture design, team organisation, project processes and documentation from the initial application development sprint.
- Updated the Sprint 1 goal to focus on the application skeleton and initial continuous integration.
- Preserved the original scheduled dates of Sprint 1.
- Verified sprint allocation and activation using the Jira REST API.
- Updated existing individual contribution records to reflect the revised sprint allocation.
- Synchronised architecture contribution records in Draft PR #10.
- Established traceability between KAN-194 and the relevant GitHub pull requests.

### Outcome

- Preparatory project work is allocated to a dedicated Sprint 0.
- Sprint 1 has a revised development-focused goal.
- Project documentation and contribution records have been updated in the relevant working branches.
- Documentation changes are awaiting peer review and approval.

### Evidence

- [KAN-194 - Align project documentation with revised sprint allocation](https://group2prototype.atlassian.net/browse/KAN-194)
- [Jira Sprint 0 Board](https://group2prototype.atlassian.net/jira/software/projects/KAN/boards/2)
- [Jira Project Backlog](https://group2prototype.atlassian.net/jira/software/projects/KAN/boards/2/backlog)
- [GitHub PR #11 - Sprint allocation](https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative/pull/11)
- [GitHub Draft PR #10 - System Architecture](https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative/pull/10)

---

## 2026-12-19 | Establish Jira work item templates

**Sprint:** Sprint 0<br>
**Jira:** [KAN-115](https://group2prototype.atlassian.net/browse/KAN-115)<br>
**Activity type:** Documentation

### Contribution

- Reviewed existing Jira work item descriptions and progress comments.
- Identified inconsistencies in task formatting and supporting evidence.
- Defined a standard structure for Jira work item descriptions.
- Created a reusable Jira Task Template.
- Created a reusable Jira Work Progress Comment Template.
- Added links to both templates in README.md and docs/PROCESS.md.

### Outcome

- Standardised templates for Jira work items and progress reporting are prepared.
- Both templates are accessible through the main project documentation.
- Changes are ready for team review and approval.

### Evidence

- [KAN-115 - Jira work item conventions](https://group2prototype.atlassian.net/browse/KAN-115)
- [Jira Task Template](../templates/JIRA_TASK_TEMPLATE.md)
- [Jira Work Progress Comment Template](../templates/JIRA_COMMENT_TEMPLATE.md)
- [Project README](../../README.md)
- [Project Process Documentation](../PROCESS.md)

---

## 2026-12-20 | Define Jira working process and configure project delivery tracking

**Sprint:** Sprint 0<br>
**Jira:** [KAN-113](https://group2prototype.atlassian.net/browse/KAN-113)<br>
**Activity type:** Project Management / Documentation

### Contribution

- Reviewed and standardised the Jira working process and its seven subtasks (KAN-114 to KAN-120).
- Defined sprint planning, backlog refinement, prioritisation and work allocation practices.
- Defined the work item lifecycle, status transitions and review responsibilities.
- Integrated existing Definition of Ready, Definition of Done and completion evidence requirements.
- Defined responsibilities for handling scope changes and blockers.
- Clarified the respective responsibilities of Jira and GitHub to avoid unnecessary duplication.
- Configured the Jira project board and created a shared project delivery dashboard.
- Created and configured six saved filters for Sprint 0 and Sprint 1 monitoring.
- Configured project sharing permissions for the dashboard and filters.
- Verified work item assignments, labels, descriptions and dashboard configuration.
- Updated the project process documentation and refined the Jira work item template.

### Outcome

- A consistent Jira and GitHub working process has been documented.
- Sprint progress, workload distribution, pending reviews and unassigned work are visible through the shared dashboard.
- Existing completion and project risk management responsibilities are preserved.
- Documentation is prepared for team review and approval.
- Independent confirmation of dashboard access by team members is pending.

### Evidence

- [KAN-113 - Define Jira working process](https://group2prototype.atlassian.net/browse/KAN-113)
- [KAN-114 - Sprint planning](https://group2prototype.atlassian.net/browse/KAN-114)
- [KAN-115 - Work item templates](https://group2prototype.atlassian.net/browse/KAN-115)
- [KAN-116 - Backlog refinement](https://group2prototype.atlassian.net/browse/KAN-116)
- [KAN-117 - Work item lifecycle](https://group2prototype.atlassian.net/browse/KAN-117)
- [KAN-118 - Completion evidence](https://group2prototype.atlassian.net/browse/KAN-118)
- [KAN-119 - Change and blocker handling](https://group2prototype.atlassian.net/browse/KAN-119)
- [KAN-120 - Jira board and workflow](https://group2prototype.atlassian.net/browse/KAN-120)
- [Project Process Documentation](../PROCESS.md)
- [Jira Scrum Board](https://group2prototype.atlassian.net/jira/software/projects/KAN/boards/2)
- [Green Grants Dashboard](https://group2prototype.atlassian.net/jira/dashboards/10001)

---

## 2026-12-20 | Complete social contract and response expectations

**Sprint:** Sprint 0<br>
**Jira:
** [KAN-100](https://group2prototype.atlassian.net/browse/KAN-100), [KAN-103](https://group2prototype.atlassian.net/browse/KAN-103), [KAN-104](https://group2prototype.atlassian.net/browse/KAN-104)<br>
**Activity type:** Project Management / Documentation

### Contribution

- Drafted the team social contract.
- Defined proposed response and absence expectations.
- Prepared the remaining working agreement sections for team review.

### Outcome

- Social contract and communication expectations documented.
- Team review and approval pending.

### Evidence

- [Project Process Documentation](../PROCESS.md)
- [KAN-100 - Complete the social contract](https://group2prototype.atlassian.net/browse/KAN-100)
- [KAN-103 - Define response and absence expectations](https://group2prototype.atlassian.net/browse/KAN-103)
- [KAN-104 - Review and approve the agreement](https://group2prototype.atlassian.net/browse/KAN-104)

---

## 2026-12-22 | CI/CD Pipeline Architecture proposal

**Sprint:** Sprint 0<br>
**Jira:** [KAN-187](https://group2prototype.atlassian.net/browse/KAN-187)<br>
**Activity type:** Architecture / DevOps

### Contribution

- Analysed the CI/CD requirements and proposed a modular<br>
  GitHub Actions architecture.
- Designed separate CI and CD orchestrators and reusable workflows.
- Defined the Early Security, Final Quality, Artifact Security<br>
  and Production Release Gates.
- Specified frontend, backend and ephemeral integration testing<br>
  using Docker Compose.
- Designed immutable image promotion using version tags<br>
  and SHA-256 digests.
- Defined staging smoke tests, Playwright E2E and OWASP ZAP DAST.
- Documented production approval, post-deployment verification<br>
  and rollback procedures.
- Addressed PostgreSQL migration compatibility, database backups<br>
  and recovery requirements.
- Defined Slack failure notifications and incident handling.
- Modelled pipeline dependencies as a directed acyclic graph (DAG).
- Performed preliminary PERT/CPM critical path analysis<br>
  using illustrative duration estimates.
- Prepared the CI/CD architecture diagram and Markdown documentation.
- Updated the KAN-187 Jira description and acceptance criteria.
- Added the architecture proposal to Draft PR #10.

### Outcome

- CI/CD Pipeline Architecture proposal documented.
- Architecture diagram and Markdown documentation submitted<br>
  for team review in Draft PR #10.
- Workflow dependencies, quality gates and recovery controls defined.
- Team feedback and architecture approval pending.

### Evidence

- [KAN-187 — CI/CD Pipeline Architecture](https://group2prototype.atlassian.net/browse/KAN-187)
- [CI/CD Architecture Documentation](../architecture/05-cicd.md)
- [CI/CD Architecture Diagram](../architecture/diagrams/05-cicd.png)
- [GitHub Draft PR #10](https://github.com/ATU-DevOps-Group2/group2-nausicaa-global-green-initiative/pull/10)
