# Process

## Social Contract

Team members are expected to:

- Attend agreed team meetings.
- Communicate absences, delays and blockers.
- Take responsibility for assigned tasks.
- Keep Jira work items and completion evidence up to date.
- Communicate respectfully and participate in peer reviews.

### Response and Absence Expectations

- Aim to respond to project-related messages within one working day.
- Notify the team of expected absences as early as possible.
- Communicate delays that may affect sprint commitments.
- Record important decisions and agreed actions in Jira or project documentation.

## Communication

<<>>

## Agile way of working

<<>>

## Agile project management methods/principles (jira)

Jira workflow: To Do, In Progress, Review, Done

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
 - The item has been reviewed and prioritised for sprint planning.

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
