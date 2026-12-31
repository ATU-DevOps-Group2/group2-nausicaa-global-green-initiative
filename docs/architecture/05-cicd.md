# 05. CI/CD Pipeline Architecture

**Author:** Maksym Voronianskyi  
**Jira:** [KAN-187](https://group2prototype.atlassian.net/browse/KAN-187)  
**Decision Status:** Proposed  
**Date:** 2026-12-22

---

## Architecture Diagram

<img src="diagrams/05-cicd.png" alt="CI/CD Pipeline Architecture" width="600">

---

## 1. Architecture Approach

The proposed architecture separates Continuous Integration (CI) and Continuous<br>
Delivery (CD) into two GitHub Actions orchestrators. Both invoke modular reusable<br>
workflows using `workflow_call`. CI blocks unsafe changes before merge; CD builds,<br>
verifies and promotes immutable frontend and backend images through staging to<br>
production. Deployment failures use verified rollback and recovery procedures.

This is an architecture proposal, not an already implemented CI/CD system.

### Application and Deployment Context

The GitHub monorepo contains independently built frontend and backend deployment<br>
units. The frontend is served by **Nginx**, the backend uses **Python/Flask**, and the<br>
database uses **PostgreSQL**. Docker Compose combines a base `compose.yml` with<br>
environment-specific overrides such as `compose.dev.yml`, `compose.test.yml`,<br>
`compose.staging.yml` and `compose.prod.yml`. Staging and production have separate<br>
Compose projects, networks, database volumes, configuration and secrets.<br>
Infrastructure provisioning is covered by Terraform, with Ansible where configuration<br>
automation is required. The database is **not** bundled in either application image.

This design is aligned with application architecture (KAN-183), component deployment<br>
architecture (KAN-184), local development architecture (KAN-185), infrastructure<br>
architecture (KAN-186), operational architecture (KAN-188), and test architecture<br>
(KAN-195). These are architectural interfaces, not an assertion that all linked<br>
designs have been approved.

## 2. Implementation

### Continuous Integration

#### CI orchestration and triggers

The CI entry point is `.github/workflows/ci-quality-gate.yml`, triggered by<br>
appropriate `pull_request`, selected `push`, and controlled `workflow_dispatch`<br>
events. It invokes reusable workflows and defines dependencies using `needs`.

#### Early Security Gate — `security-ci.yml`

The first mandatory stage validates security before running more expensive application<br>
checks:

- **Workflow syntax**<br>
  **Tool:** **actionlint**<br>
  **Purpose:** Detect invalid GitHub Actions configuration and expressions
- **Workflow security**<br>
  **Tool:** **zizmor**<br>
  **Purpose:** Detect insecure workflow patterns and permissions
- **Secret scanning**<br>
  **Tool:** **Gitleaks**<br>
  **Purpose:** Detect inadvertently committed credentials
- **SAST**<br>
  **Tool:** Appropriate source scanner<br>
  **Purpose:** Identify risky code patterns
- **Software composition analysis**<br>
  **Tool:** Dependency scanner<br>
  **Purpose:** Identify vulnerable libraries
- **IaC security**<br>
  **Tool:** Terraform/IaC scanner<br>
  **Purpose:** Identify insecure infrastructure configuration

Mandatory findings are evaluated against a documented policy, including severity<br>
thresholds and approved exceptions. **Failure blocks downstream CI validation and<br>
merge.** Early sequencing saves resources on failed runs but can increase latency on<br>
successful runs; this trade-off is revisited using measured CI durations.

#### Application validation

Following security approval, three mandatory workflows can execute concurrently:

- `frontend-ci.yml`: install dependencies, lint, unit/component tests, build<br>
  Nginx-served frontend assets.
- `backend-ci.yml`: install Python dependencies, lint, unit tests,<br>
  input/business-rule and authorisation tests, and coverage report.
- `integration-tests.yml`: test real API–database interactions, migrations, relevant<br>
  authentication/authorisation paths, and expected data persistence.

**Integration test environment.** The integration job runs on a GitHub Actions runner.<br>
It checks out the repository, starts isolated Flask and PostgreSQL test containers<br>
with the following command:

```bash
docker compose -f compose.yml -f compose.test.yml \
  -p "app-ci-${GITHUB_RUN_ID}" up -d --build --wait
```

The job applies test migrations, runs `pytest`, captures reports, then executes<br>
`docker compose ... down -v --remove-orphans` in a cleanup step that also runs after<br>
test failure. Test data and secrets must never point to staging or production. The<br>
integration workflow owns its own prerequisites; where it consumes a built artifact,<br>
the corresponding `needs` edge must be added.

These **ephemeral Docker Compose containers** run inside the CI runner and do not<br>
require a separate permanent integration-test server.

#### Final Quality Gate — single required merge check

`Final Quality Gate` aggregates the Early Security Gate and all mandatory frontend,<br>
backend, integration, coverage and build results. Only `success` is accepted.<br>
`failure`, `skipped`, `cancelled` and missing mandatory results must not produce a<br>
successful merge check.

Ordinary dependent jobs may be skipped when an upstream job fails. Therefore, the<br>
aggregator is explicitly configured to run after failed/skipped dependencies (for<br>
example with `if: ${{ always() }}`) and to evaluate every `needs.<job>.result`. A<br>
fully cancelled workflow may not finish an aggregator, so branch protection must<br>
demand a **successful required status for the current revision**. The stable status<br>
name reduces the need to edit branch protection whenever internal checks change.<br>
Checks must be configured so that a similarly named but unrelated workflow cannot<br>
satisfy the protected requirement.

CI failures produce GitHub Checks, logs/test reports, a blocked merge and<br>
notifications according to the alert policy. There is **no production rollback in CI**<br>
because CI has not deployed a production release.

### Continuous Delivery

#### CD orchestration and release authority

`.github/workflows/cd-orchestrator.yml` starts only for an eligible, validated<br>
revision according to release policy; `workflow_dispatch` may request a controlled<br>
release but **cannot bypass** source, artefact or environment protections.<br>
Within-workflow `needs` dependencies are distinct from cross-workflow triggers: a<br>
release must verify the exact commit and its successful required checks before<br>
proceeding.

#### Build once; promote immutable images

`release.yml` creates a version, release notes, frontend and backend images, and<br>
publishes them once to GHCR. A release manifest records source commit, version, both<br>
image digests, configuration reference and related security attestations. Example<br>
image references (illustrative registry namespace and abbreviated hashes):

```text
ghcr.io/atu/green-grants-frontend:v0.3.0@sha256:<full-frontend-digest>
ghcr.io/atu/green-grants-backend:v0.3.0@sha256:<full-backend-digest>
```

The tag is human-readable; **the digest selects the immutable image contents**.<br>
Staging and production deploy the **same verified frontend and backend digests**;<br>
neither environment rebuilds the release. Previously verified digests and manifests<br>
are retained for rollback. A controlled release must also pin or record its deployment<br>
configuration and migration revision.

#### Artifact Security Gate — `artifact-security.yml`

After image publication and before staging deployment, this gate performs container<br>
vulnerability scanning (for example, **Trivy**), generates an **SBOM**, signs<br>
artifacts (for example, **Cosign**), produces build provenance/attestations, and<br>
**verifies** the signatures, digests and provenance against policy. Producing an SBOM<br>
or provenance file alone is not proof of trust, and using provenance does not<br>
automatically establish a particular SLSA level. A failed gate **blocks all new<br>
deployment of that release**.

#### Staging deployment and validation

`deploy-staging.yml` deploys the pinned images with staging configuration and a<br>
staging database. It applies tested migrations according to the release plan and<br>
checks container startup. After staging becomes ready, these workflows run as<br>
appropriate:

- **`smoke-tests.yml`**<br>
  **Tool:** `curl` plus lightweight shell/JSON assertions<br>
  **Depth and expected result:** Verify externally reachable frontend, backend<br>
  liveness/readiness, key HTTP status codes and a minimal API response
- **`e2e-tests.yml`**<br>
  **Tool:** **Playwright**<br>
  **Depth and expected result:** Open the browser, select a grant, complete the<br>
  application form, submit, and confirm the application reference
- **`dast.yml`**<br>
  **Tool:** **OWASP ZAP** under a safe staging scan policy<br>
  **Depth and expected result:** Probe the running service for relevant web security<br>
  issues

**Health check versus smoke test.** A Docker container health check indicates<br>
process/container readiness and can run continuously; it is **not** evidence that the<br>
whole application works. A post-deployment smoke test is an external, short-lived<br>
request against the deployed URL. It verifies HTTP behaviour and basic dependency<br>
availability. E2E tests are deeper browser-driven business journeys, and DAST tests<br>
dynamic security behaviour. The deployment checks run after rollout and may also be<br>
invoked on demand.

The proposed Flask contract includes `/api/health` (liveness), `/api/ready` (required<br>
dependency readiness), and a safe grant-list GET for a minimal API assertion; exact<br>
paths must match the Application Architecture and code. Smoke test code belongs in<br>
version control, for example `scripts/smoke-test.sh`, and is called by the GitHub<br>
Actions smoke workflow. Failed mandatory staging checks block promotion to production;<br>
a staging rollback or reset can restore that environment without altering production.

#### Production Release Gate and approval

The **Production Release Gate occurs before deployment**. It verifies the approved CI<br>
status for the exact revision, Artifact Security Gate, staging deployment, mandatory<br>
smoke/E2E/DAST outcomes, immutable manifest, and migration readiness. A production<br>
GitHub Environment enforces any required human approval and environment-specific<br>
credentials. A failed gate or denied approval blocks the release; no rollback of<br>
production is necessary because it has not changed.

#### Deployment and post-deployment verification

`deploy-production.yml` uses the approved image digests, separate production secrets<br>
and controlled `concurrency` to avoid overlapping deployments. After rollout,<br>
health/readiness and lightweight API smoke checks validate the live service and the<br>
deployed digests. A release is marked complete only after the required post-deployment<br>
checks pass.

### Database Migration, Backup and Recovery

For Flask/PostgreSQL the proposed migration tool is **Alembic / Flask-Migrate**, with<br>
migration files reviewed and tested in CI and staging. Schema evolution follows an<br>
**expand–migrate–contract** strategy where practical: introduce compatible schema<br>
additions; deploy code and migrate data; remove obsolete schema only in a later<br>
controlled release. This reduces the risk that restoring the previous backend image<br>
will fail against the newer schema.

For production changes with material data risk, a protected pre-deployment step<br>
creates a PostgreSQL backup (for example, `pg_dump --format=custom`), stores it in<br>
restricted persistent backup storage, and verifies its presence and integrity.<br>
**Periodic test restoration into an isolated non-production database using<br>
`pg_restore` is required**: a successful backup command alone does not demonstrate<br>
restorability. The deployment is blocked if a required backup fails. Database<br>
credentials must not appear in logs or artifacts.

If a migration fails, deployment stops, migration logs and current schema revision are<br>
captured, and application compatibility is assessed. **Restoring the container image<br>
does not restore PostgreSQL data or schema.** Automatic production database<br>
restoration is not assumed: restoring a snapshot can destroy data written since the<br>
backup. Data recovery is a separately authorised procedure with a documented recovery<br>
point and explicit verification.

### Failure Handling, Rollback and Incident Response

The failure policy distinguishes **pre-deployment blocking** from **post-deployment<br>
recovery**:

- **Early Security / CI validation**<br>
  **Required response:** Block merge, retain checks and reports, notify according to<br>
  policy
- **Artifact Security**<br>
  **Required response:** Block release before staging deployment
- **Staging deployment, E2E, DAST or smoke**<br>
  **Required response:** Block production promotion; diagnose and restore/reset<br>
  staging if necessary
- **Production deployment or post-deployment verification**<br>
  **Required response:** Run `rollback.yml` to redeploy the previous verified image<br>
  digests and configuration compatible with the database
- **Rollback verification fails**<br>
  **Required response:** Escalate as a critical incident and use the manual recovery<br>
  procedure

`rollback.yml` records the failed release, retrieves the **previous verified<br>
manifest**, restores that frontend/backend combination, and runs readiness and smoke<br>
checks. Recovery is successful only when checks pass, not merely when<br>
`docker compose up` returns zero. Database migrations/backups have a separate recovery<br>
decision path.

**Notifications:** GitHub Actions sends Slack messages through a restricted webhook<br>
for significant protected-branch CI failures, artifact failures, staging failures,<br>
production failures, rollback start/outcome and completed releases. Messages contain<br>
severity, environment, workflow/run URL, commit/release and recovery status—never<br>
secrets. Ordinary failing PRs can remain in GitHub Checks to avoid alert fatigue.<br>
Notification failures are logged separately and must not mask the original release<br>
failure.

**Incident record:** A material production failure generates or updates an incident in<br>
the team's agreed tracker (GitHub Issue with an `incident` label or Jira issue), keyed<br>
by run/deployment identifier to avoid duplication. The record includes time, stage,<br>
affected release, link to logs, actions, owner/status and verification outcome. Slack<br>
links to that persistent record. The tracker choice must be fixed in the<br>
implementation task; the design does not assume an already configured incident<br>
service.

### Repository and Execution Security

Relevant repository-level controls include branch protection, required reviews,<br>
CODEOWNERS, approved actions, secrets/push protection where available, least-privilege<br>
`GITHUB_TOKEN` permissions, environment permissions, short-lived credentials where<br>
supported and runner hardening. They are **governance controls**, not sequential DAG<br>
jobs. The logical promotion path is<br>
`feature/* → PR → develop → staging → approved production`;<br>
`staging` and `production` are deployment environments, not necessarily Git<br>
branches. The final branch strategy must agree with the repository's existing<br>
policies.

### Dependency Graph (DAG)

#### Work breakdown and dependencies

The successful automated path has these **12 logical nodes**:

| ID | Stage | Direct predecessors |
| --- | --- | --- |
| S | Early Security Gate | — |
| F | Frontend CI | S |
| B | Backend CI | S |
| I | Integration Tests | S |
| Q | Final Quality Gate | S, F, B, I |
| R | Release build and publish | Q |
| A | Artifact Security Gate | R |
| ST | Staging deployment | A |
| V | Staging validation<br>(smoke, E2E, DAST) | ST |
| P | Production Release Gate | V |
| D | Production deployment | P |
| H | Post-deployment<br>verification | D |

The graph has **12 nodes** (stages S, F, B, I, Q, R, A, ST, V, P, D, H) and<br>
**14 directed edges** (the explicitly listed prerequisite connections). These<br>
counts come from the architecture model, not Jira or a NetworkX default.<br>
The successful path is<br>
deliberately separated from conditional failure/retry/rollback branches; a later<br>
workflow rerun is a new execution rather than a cycle in the `needs` graph.

#### Cycle detection and topological order

The explicit dependency graph can be checked with<br>
`nx.is_directed_acyclic_graph(G)`, which returns **True**. Thus, the graph has<br>
**no cycles**. One valid topological order is<br>
`S, F, B, I, Q, R, A, ST, V, P, D, H`; F/B/I have no relative ordering requirement<br>
and may run concurrently.

This graph describes **logical workflow dependencies**. Within a GitHub Actions<br>
workflow these are expressed by `needs`; across workflow runs the orchestrator must<br>
additionally enforce exact release identity and upstream check status.

#### Reproducible verification code

```python

import networkx as nx  # nx is the conventional alias for NetworkX

edges = [
  ('S', 'F'), ('S', 'B'), ('S', 'I'), ('S', 'Q'),
  ('F', 'Q'), ('B', 'Q'), ('I', 'Q'),
  ('Q', 'R'), ('R', 'A'), ('A', 'ST'),
  ('ST', 'V'), ('V', 'P'), ('P', 'D'), ('D', 'H')
]
G = nx.DiGraph(edges)  # G is the directed graph built from edge pairs
assert G.number_of_nodes() == 12  # Check expected model size
assert G.number_of_edges() == 14
assert nx.is_directed_acyclic_graph(G)  # No circular dependencies
print(list(nx.topological_sort(G)))  # One valid execution order

```

The node/edge counts and cycle result refer only to this explicitly supplied graph,<br>
**not an automatic discovery of technical dependencies from Jira task names**.

### Illustrative PERT / CPM Analysis

PERT estimates are used as initial architectural assumptions, **not observed GitHub<br>
Actions runtimes**. For optimistic (O), most likely (M) and pessimistic (P) durations,<br>
`TE = (O + 4M + P) / 6`.

**O (optimistic)** is a plausible fast duration; **M (most likely)** is the<br>
central estimate; **P (pessimistic)** is a plausible slow duration. Classical<br>
PERT gives the central estimate four times the weight of each extreme, so the<br>
weights are 1 + 4 + 1 = 6. This is a modelling convention, not a measured<br>
statistical law or a guarantee. For integration tests (I), the illustrative<br>
inputs are O = 6, M = 10 and P = 18 minutes, giving<br>
`TE = (6 + 4 × 10 + 18) / 6 = 64 / 6 ≈ 10.67 minutes`.

All durations in the following table are **illustrative planning inputs**;<br>
they are not observed pipeline timings.

| Node | O (min) | M (min) | P (min) | Expected TE<br>(min) |
| --- | ---: | ---: | ---: | ---: |
| S | 3 | 5 | 8 | 5.17 |
| F | 4 | 7 | 12 | 7.33 |
| B | 5 | 9 | 15 | 9.33 |
| I | 6 | 10 | 18 | 10.67 |
| Q | 0 | 0 | 0 | 0.00 |
| R | 2 | 4 | 8 | 4.33 |
| A | 3 | 6 | 10 | 6.17 |
| ST | 2 | 5 | 8 | 5.00 |
| V | 8 | 12 | 20 | 12.67 |
| P | 0 | 0 | 0 | 0.00 |
| D | 3 | 5 | 10 | 5.50 |
| H | 2 | 4 | 8 | 4.33 |

Q and P are modelled as zero-duration **logical decisions**; actual job<br>
scheduling/check overhead will not be zero. The longest CI branch is I (integration),<br>
therefore the modelled **critical path is S → I → Q → R → A → ST → V → P → D → H**,<br>
with total expected duration **53.83 minutes (~54 minutes)** using unrounded<br>
estimates. F has approximately **3.33 minutes** total float and B **1.33 minutes**; I<br>
has zero float. Parallel work is not added sequentially.

This 54-minute figure covers the **modelled complete successful CI-to-production<br>
automated path**, not just CI, and excludes runner queue time, human approval,<br>
backup/restore overhead, network delays and unexpected recovery. It is not a<br>
service-level target. In particular, backup and approval durations must be added to a<br>
more complete operational schedule once known. The diagram must be checked<br>
against these values before team approval.
**This table is the authoritative set of assumed inputs**.

**Potential optimisation:** cache dependencies and Docker layers, keep<br>
integration-test container startup efficient, minimise duplicate scanning, split fast<br>
staging smoke from deeper E2E/DAST where policy permits, and use safe parallel<br>
execution. Actual job timing should be captured using GitHub Actions metrics and the<br>
critical path recalculated after implementation.

## 3. Rationale

Separating CI from CD keeps pull-request validation distinct from privileged<br>
release and production operations. A single final CI quality gate simplifies<br>
branch protection, while independent frontend, backend and integration jobs<br>
allow parallel execution. Reusing verified image digests across environments<br>
reduces uncertainty about what is deployed.

Security gates, safe database migrations, staging tests, approval, rollback and<br>
incident recording support repeatable and auditable delivery. The design makes<br>
its delivery assumptions explicit through a dependency DAG and illustrative<br>
PERT/CPM analysis. These choices must be reviewed by the implementing team.

## 4. Advantages

- **Separation of responsibilities:** CI validates changes; CD owns releases<br>
  and protected environment access.
- **Parallel validation:** Frontend, backend and integration jobs can run<br>
  concurrently after the early security gate.
- **Stable merge protection:** One required Final Quality Gate aggregates all<br>
  mandatory CI results.
- **Reusable workflows:** Shared building blocks reduce duplication across<br>
  environments and services.
- **Isolated integration tests:** Ephemeral Compose environments exercise<br>
  realistic Flask/PostgreSQL behaviour without shared test databases.
- **Immutable releases:** Staging and production deploy identical verified<br>
  image digests, enabling traceable promotion and rollback.
- **Defence in depth:** Source, artifact, staging and production security<br>
  controls catch different failure classes.
- **Recoverability:** Verified manifests, health checks and incident records<br>
  support controlled diagnosis and recovery.

## 5. Trade-offs

- **Workflow orchestration:** Cross-workflow identity, status and artifact<br>
  handoff need explicit contracts and permissions.
- **Pipeline latency:** Early scans and staging E2E/DAST tests add time to a<br>
  successful release; performance must be measured after implementation.
- **Merge gate correctness:** The final aggregator must handle skipped, failed,<br>
  cancelled and missing required jobs safely.
- **Container test setup:** Ephemeral integration stacks require runner time,<br>
  resource limits, migration setup and guaranteed cleanup.
- **Release management:** Immutable promotion needs digest-pinned manifests,<br>
  retention policies, attestation verification and configuration tracking.
- **Database compatibility:** Application image rollback does not revert<br>
  PostgreSQL schema or data; expand–migrate–contract and recovery procedures<br>
  introduce additional work.
- **Operational ownership:** Slack alerts, incident records, backups and manual<br>
  approvals require maintained policies and assigned responsibilities.

## 6. Alternative Considered

### Single Combined CI/CD Workflow

An alternative is one GitHub Actions workflow that validates pull requests,<br>
builds images and deploys releases. It reduces orchestration and cross-workflow<br>
status handoff but couples unprivileged source validation to deployment logic<br>
and can complicate permissions, reruns and release promotion.

The proposed separate orchestrators are preferred because CI can enforce its<br>
required merge checks independently of protected production credentials and<br>
release approvals. Reusable workflows retain shared implementation while keeping<br>
the authority boundary explicit. The additional orchestration effort must be<br>
justified and reviewed by the team.

## 7. Decision Status

**Status:** Proposed — awaiting team review and approval.

This document describes intended behaviour, not controls already operating<br>
in GitHub Actions or a deployed production environment.

### Verification and Acceptance Evidence

Implementation is considered aligned with this design when test evidence demonstrates<br>
that: an early security failure skips unnecessary application work and prevents merge;<br>
any failed/skipped mandatory CI job prevents Final Quality Gate success; artifact<br>
rejection blocks deployment; staging tests block promotion on failure; staging and<br>
production image digests match; production failure triggers rollback to the preceding<br>
verified manifest; recovery requires passing readiness/smoke checks; failed recovery<br>
produces a critical alert; migrations/backups have separate recovery evidence; and<br>
high-severity failures produce a traceable Slack alert and incident record.

These are **future execution tests of the designed system**, not claims of currently<br>
implemented controls.

The architecture and diagram must be checked for matching stage names,<br>
gate ordering, PERT inputs and rollback paths before approval. The estimated<br>
53.83-minute critical path is an illustrative scenario.

The team will review implementation-specific tools, repository permissions,<br>
release conditions, ownership and environment policies before acceptance.
