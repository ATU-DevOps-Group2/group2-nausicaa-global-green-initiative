# Process

## Social Contract

<<>>

## Communication

<<>>

## Agile way of working

<<>>

## Agile project management methods/principles (jira)

### Jira Working Process

Jira is used for work management, planning and delivery tracking.
GitHub is used for implementation, technical collaboration,
version control and code review.

#### Define

- Create work items in the backlog using the appropriate issue type.
- Define the objective, scope, acceptance criteria and expected deliverables where applicable.
- Identify relevant dependencies and known blockers.
- Use the [Jira Task Template](templates/JIRA_TASK_TEMPLATE.md).
- Work awaiting implementation remains in To Do.

#### Plan

- The Product Owner prioritises the backlog with input from the team.
- Clarify requirements and dependencies during backlog refinement.
- Agree the sprint goal.
- Select work items that satisfy the Definition of Ready.
- Estimate and allocate work, considering team availability.
- Include the agreed work items in the sprint.

#### Implement

- The assignee moves the work item to In Progress when work begins.
- Perform the work within the agreed scope.
- Follow the GitHub contribution workflow where applicable.
- Record technical discussions and implementation feedback in GitHub.
- Keep Jira status, progress and relevant blockers up to date.

#### Review

- Record deliverables and supporting verification evidence.
- Move the work item to In Review when ready for verification.
- Review code and documentation changes through GitHub pull requests where applicable.
- Verify acceptance criteria and applicable Definition of Done requirements.
- Return work requiring further corrections to In Progress.

#### Complete

- Record or link the required completion and verification evidence.
- Apply the existing Definition of Done and Evidence of Completion requirements.
- Move the work item to Done only when all applicable completion and review requirements have been satisfied.

### Sprint Progress and Unfinished Work

- Use the Jira Scrum Board and Dashboard to monitor sprint progress, work allocation, pending reviews and unassigned work.
- Discuss blockers and progress against the sprint goal.
- Review completed and unfinished work at the end of the sprint.
- Return unfinished work to the backlog or replan it for a subsequent sprint, as agreed by the team.

### Change and Blocker Handling

- Record technical discussions, implementation issues and review feedback in the relevant GitHub pull request or issue.
- Record defects requiring separate work, scope changes and blockers affecting project delivery in Jira.
- Link related Jira work items and GitHub resources where applicable.
- Identify ownership and required follow-up actions.
- Review and agree proposed scope changes with the Product Owner and affected team members before implementation.
- Record agreed decisions and update relevant work items.
- Avoid unnecessary duplication of information between Jira and GitHub.

Project-level risks are managed separately through the Risk
Register under KAN-125 and KAN-130.

### Project Delivery Dashboard

Use the following shared Jira resources:

- [Jira Scrum Board](https://group2prototype.atlassian.net/jira/software/projects/KAN/boards/2)
- [Jira Project Backlog](https://group2prototype.atlassian.net/jira/software/projects/KAN/boards/2/backlog)
- [Green Grants Dashboard](https://group2prototype.atlassian.net/jira/dashboards/10001)

The dashboard provides visibility of sprint progress,
team workload, pending reviews and unassigned work.

Dashboard and supporting filter sharing permissions are
configured for the project team.

### Jira Work Item Templates

Use the following templates to maintain consistent work item descriptions and progress reporting across the team:

- [Jira Task Template](templates/JIRA_TASK_TEMPLATE.md)
- [Jira Work Progress Comment Template](templates/JIRA_COMMENT_TEMPLATE.md)

## GitHub version control

<<Git>>

## Branching Strategy

<<>>

## Estimating Story Points

The team's velocity is calculated by <<>>.

The team's current story point velocity is "N/A".

## Definition of Ready

The Definition of Ready (DoR) establishes the minimum criteria a backlog item should meet before being selected for a sprint.

An item is considered ready when:

 - Its purpose and expected outcome and scope are clearly described.
 - Acceptance criteria are defined and testable.
 - Dependencies and known blockers are identified and recorded in Jira.
 - No unresolved blockers prevent the work from starting.
 - The team understands the work sufficiently to estimate it.
 - The item is small enough to complete within the intended sprint.
 - The item has been reviewed and prioritized for sprint planning.

Items that do not meet these criteria should be refined before being committed to a sprint.

## Definition of Done

The Definition of Done (DoD) establishes the shared conditions that must be satisfied before a Jira work item can be marked Done.

All work items must meet the following criteria:

 - The agreed acceptance criteria have been satisfied.
 - The completed work or deliverable has been verified.
 - Required peer reviews are completed, where applicable.
 - Relevant documentation has been updated.
 - No unresolved blocking defects or mandatory review comments remain.
 - Any remaining limitations for follow-up work are documented
 - Evidence of completion is recorded or linked in Jira.

For code, infrastructure and configuration changes, the following additional criteria apply where relevant:

 - Changes follow the branching and pull request process documented in [CONTRIBUTING.md](../CONTRIBUTING.md).
 - Required automated tests and quality/security checks pass.
 - No credentials, secrets or sensitive data are committed.
 - Relevant deployment or configuration changes are verified.

work should only move to Done once all applicable criteria have been met.

### Applying the Definition of Done in Jira

 - The assignee confirms that the applicable acceptance criteria and Definition of Done have been met.
 - The assignee records or links appropriate completion evidence in the Jira work item.
 - The reviewer verifies the deliverable and supporting evidence where review is required.
 - Work awaiting required review, verification or corrections remains In Review.
 - Once all applicable criteria are satisfied, the reviewer may move the work item to Done.

### Evidence of Completion

Evidence should demonstrate what was delivered and how completion was verified.

Depending on the type of work, this may include:

 - A direct link to the merged GitHub pull request.
 - A link to the relevant CI run or test report.
 - A link to applicable security or quality scan results.
 - A link to the updated document or relevant section.
 - Screenshots or demonstration results with a short explanation.
 - A link to meeting notes or recorded team decisions.
 - Deployment verification results, where applicable.

Evidence should be sufficient for another team member to understand what was delivered and how it was verified.

## Risk Register

<<>>
