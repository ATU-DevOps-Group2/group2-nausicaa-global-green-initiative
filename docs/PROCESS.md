# Process

## Social Contract

<<>>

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

 - Its purpose and expected outcocme are clearly described.
 - Acceptance criteria are defined and testable.
 - Dependencies and known blockers are identified.
 - The team understands the work sufficiently to estimate it.
 - The item is small enough to complete within the intended sprint.
 - The item has been reviewed and prioritised for sprint planning.

Items that do not meet these criteria should be refined before being committed to a sprint.

### Applying the Definition of Ready in Jira

Before a work item is selected for a sprint, its description and acceptance criteria should provide sufficient information for the team to understand, estimate and begin the work.

Dependencies and known blockers should be recorded in Jira.

The team may use a standard Jira work item template to support consistent documentation.

## Definition of Done

The Definition of Done (DoD) establishes the shared conditions that must be satisfied before a Jira work item can be marked Done.

All work items must meet the following criteria:

 - The agreed acceptance criteria have been satisfied.
 - The completed work or deliverable has been verified.
 - Relevant documentation has been updated.
 - Evidence of completion is recorded or linked in Jira.
 - Any remaining limitations for follow-up work are documented.

For code, infrastructure and configuration changes, the following additional criteria apply where relevant:

 - Changes have been committed to the appropriate Git branch.
 - A pull request has been reviewed and approved.
 - Required automated tests and quality/security checks pass.
 - Changes have been merged into the agreed target branch.
 - Relevant deployment or configuration changes are verified.

work should only move to Done once all applicable criteria have been met.

### Applying the Definition of Done in Jira

Before movinng a work item to Done, the assignee should confirm that all applicable completion criteria are met.

Relevant evidence should be linked or recorded in Jira, including pull requests, test results or documentation.

Items awaiting review or verification should remain In Review until the required checks are complete.

### Evidence of Completion

Each completed Jira work item should contain or link to appropriate evidence demonstrating that its acceptance criteria have been met.

Depending on the type of work, this may include:

 - A merged GitHub pull request.
 - Automated test or CI workflow results.
 - Security or quality scan results.
 - Updated project documentation.
 - Screenshots or demonstration results.
 - Meeting notes or recorded team decisions.

Evidence should be sufficcient for another team member to understand what was delivered and how it was verified.

## Risk Register

<<>>