# Project Risk Register

**Project:** Nausicaä's Global Green Initiative — Group 2
**Jira:** [KAN-125 — Establish project risk management](https://group2prototype.atlassian.net/browse/KAN-125)
**Status:** Proposed — awaiting team review

## Purpose and Ownership

This register tracks material project and technical risks, their assessment, response, ownership and verification
status.

The current Scrum Master coordinates risk reviews and maintains the register. Responsibility transfers with the Scrum
Master role.

Assignees of related Jira work items remain responsible for implementing their assigned controls.

Risk ratings and ownership are subject to team agreement.

Proposed architecture or an open Jira task is not evidence
that a mitigation has been implemented.

## Assessment Criteria

- **Likelihood:** 1 = unlikely; 2 = plausible; 3 = likely.
- **Impact:** 1 = minor rework; 2 = significant disruption, delay or cost; 3 = major loss, security impact or threat to
  delivery.
- **Score:** Likelihood × Impact.
- **Low:** 1–2.
- **Medium:** 3–4.
- **High:** 6–9.

## Risk Status

- **Open:** Required controls are not yet verified.
- **Controlled:** Controls have been implemented and verified.
- **Accepted:** Residual risk has been explicitly accepted by the team.
- **Closed:** The risk is no longer applicable.

## Risk Register

| ID   | Risk and Impact                                                                                   | L | I | Score    | Owner                | Mitigation                                                                                        | Contingency                                                                         | Related Jira                                                                                                                                                                                                                                                 | Status |
|------|---------------------------------------------------------------------------------------------------|---|---|----------|----------------------|---------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------|
| R-01 | Frontend, backend and database incompatibility disrupts application workflows.                    | 2 | 2 | 4 Medium | Current Scrum Master | Agree API contracts; test integrations and migrations; verify compatible releases.                | Restore compatible versions and follow agreed database recovery procedures.         | [KAN-183](https://group2prototype.atlassian.net/browse/KAN-183), [KAN-184](https://group2prototype.atlassian.net/browse/KAN-184), [KAN-187](https://group2prototype.atlassian.net/browse/KAN-187)                                                            | Open   |
| R-02 | PostgreSQL data loss or corruption affects grant applications and project delivery.               | 2 | 3 | 6 High   | Current Scrum Master | Define persistent storage, backups, migration safeguards and restore testing.                     | Restore verified backups and recover affected data.                                 | [KAN-184](https://group2prototype.atlassian.net/browse/KAN-184), [KAN-188](https://group2prototype.atlassian.net/browse/KAN-188), [KAN-165](https://group2prototype.atlassian.net/browse/KAN-165)                                                            | Open   |
| R-03 | Insufficient CPU, memory or storage causes application failures or deployment disruption.         | 2 | 2 | 4 Medium | Current Scrum Master | Assess capacity; define container limits; monitor resource consumption.                           | Recover resources, stop non-essential workloads or increase capacity.               | [KAN-184](https://group2prototype.atlassian.net/browse/KAN-184), [KAN-186](https://group2prototype.atlassian.net/browse/KAN-186), [KAN-188](https://group2prototype.atlassian.net/browse/KAN-188)                                                            | Open   |
| R-04 | Incorrect cloud provisioning or unmanaged resources cause unexpected costs or exposure.           | 2 | 2 | 4 Medium | Current Scrum Master | Review infrastructure changes, provisioning permissions, spending alerts and teardown procedures. | Disable unexpected resources and correct infrastructure configuration.              | [KAN-186](https://group2prototype.atlassian.net/browse/KAN-186), [KAN-187](https://group2prototype.atlassian.net/browse/KAN-187)                                                                                                                             | Open   |
| R-05 | Exposed credentials or excessive permissions allow unauthorised access.                           | 2 | 3 | 6 High   | Current Scrum Master | Apply least privilege, secret management, security scanning and access reviews.                   | Revoke and rotate credentials; investigate affected systems.                        | [KAN-73](https://group2prototype.atlassian.net/browse/KAN-73), [KAN-75](https://group2prototype.atlassian.net/browse/KAN-75), [KAN-187](https://group2prototype.atlassian.net/browse/KAN-187)                                                                | Open   |
| R-06 | Unverified builds or deployments introduce defects into staging or production.                    | 2 | 3 | 6 High   | Current Scrum Master | Require appropriate CI checks, build validation, smoke tests and deployment review.               | Roll back to a verified compatible release.                                         | [KAN-67](https://group2prototype.atlassian.net/browse/KAN-67), [KAN-70](https://group2prototype.atlassian.net/browse/KAN-70), [KAN-79](https://group2prototype.atlassian.net/browse/KAN-79), [KAN-187](https://group2prototype.atlassian.net/browse/KAN-187) | Open   |
| R-07 | Differences between local, staging and production environments cause integration failures.        | 2 | 2 | 4 Medium | Current Scrum Master | Reuse container configurations and validate packaged applications across environments.            | Reproduce issues in staging, correct configuration and redeploy.                    | [KAN-184](https://group2prototype.atlassian.net/browse/KAN-184), [KAN-185](https://group2prototype.atlassian.net/browse/KAN-185)                                                                                                                             | Open   |
| R-08 | Incomplete monitoring, logging or recovery procedures delay detection and restoration of service. | 2 | 2 | 4 Medium | Current Scrum Master | Define and test health checks, logging, alerts and recovery procedures.                           | Perform manual checks, recover affected services and escalate prolonged disruption. | [KAN-188](https://group2prototype.atlassian.net/browse/KAN-188), [KAN-170](https://group2prototype.atlassian.net/browse/KAN-170), [KAN-173](https://group2prototype.atlassian.net/browse/KAN-173)                                                            | Open   |
| R-09 | Insufficient integration and end-to-end testing allows critical application defects.              | 2 | 3 | 6 High   | Current Scrum Master | Define unit, integration and end-to-end testing for critical workflows and CI.                    | Revert defective changes and add regression tests.                                  | [KAN-183](https://group2prototype.atlassian.net/browse/KAN-183), [KAN-67](https://group2prototype.atlassian.net/browse/KAN-67), [KAN-70](https://group2prototype.atlassian.net/browse/KAN-70)                                                                | Open   |
| R-10 | Vulnerable dependencies or container images compromise the build or deployed services.            | 2 | 3 | 6 High   | Current Scrum Master | Scan dependencies and images; review findings; patch and rebuild affected components.             | Remove affected versions, patch, rebuild and redeploy.                              | [KAN-73](https://group2prototype.atlassian.net/browse/KAN-73), [KAN-74](https://group2prototype.atlassian.net/browse/KAN-74), [KAN-76](https://group2prototype.atlassian.net/browse/KAN-76), [KAN-187](https://group2prototype.atlassian.net/browse/KAN-187) | Open   |

## Risk Response and Escalation

Preventive actions reduce likelihood or impact. Contingency actions describe the response if a risk materialises.

High risks and material security, cost or scope implications must be discussed with the Product Owner and affected team
members.

Actual incidents, defects and blockers are tracked in relevant Jira work items. Risk records must be updated to reflect
changed exposure.

## Review Cadence

Risks are reviewed during existing sprint planning, progress or review discussions, and when the Scrum Master role
changes.

An additional review is triggered by a new material risk, architecture change, incident, reassessment or verified
control.

A separate risk meeting is not required.

## Jira Traceability

Use existing Jira implementation tasks for risk controls wherever possible.

Reference the risk ID in relevant Jira tasks, architecture documents or pull requests when useful. Avoid creating a
separate Jira task for every risk.

A risk moves to Controlled only when supporting verification evidence exists.

Related process
tasks: [KAN-126](https://group2prototype.atlassian.net/browse/KAN-126), [KAN-127](https://group2prototype.atlassian.net/browse/KAN-127), [KAN-128](https://group2prototype.atlassian.net/browse/KAN-128), [KAN-129](https://group2prototype.atlassian.net/browse/KAN-129), [KAN-130](https://group2prototype.atlassian.net/browse/KAN-130).
