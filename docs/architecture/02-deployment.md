# 02. Component Deployment Architecture

**Author:** Maksym Voronianskyi  
**Jira:** [KAN-184](https://group2prototype.atlassian.net/browse/KAN-184)  
**Decision Status:** Proposed  
**Date:** 2026-12-19

---

## Architecture Diagram

<img src="diagrams/02-deployment.png" alt="Component Deployment Architecture" width="600">

---

## 1. Architecture Approach

Monorepo architecture with independently buildable,<br>
versioned and deployable application components.

Application source code, infrastructure configuration,<br>
CI/CD workflows and documentation are maintained<br>
in a single Git repository.

Staging and production operate as separate Docker Compose<br>
projects, each containing three deployment units:<br>
frontend, backend and database.

The logical application structure is described in the<br>
[Application Architecture](01-application.md).

## 2. Implementation

<table width="600">
  <tr>
    <th width="120">Component</th>
    <th width="180">Technology</th>
    <th width="300">Responsibility</th>
  </tr>
  <tr>
    <td>Repository</td>
    <td>Git / GitHub</td>
    <td>Centralised source code<br>and configuration</td>
  </tr>
  <tr>
    <td>Frontend</td>
    <td>Nginx Docker Image</td>
    <td>Static frontend assets<br>and API request routing</td>
  </tr>
  <tr>
    <td>Backend</td>
    <td>Python / Flask<br>Docker Image</td>
    <td>Independent backend<br>deployment unit</td>
  </tr>
  <tr>
    <td>Database</td>
    <td>Official PostgreSQL<br>Docker Image</td>
    <td>Persistent application<br>data storage</td>
  </tr>
  <tr>
    <td>Container<br>Management</td>
    <td>Docker Compose</td>
    <td>Service deployment,<br>networks and volumes</td>
  </tr>
  <tr>
    <td>Container<br>Registry</td>
    <td>GitHub Container<br>Registry (GHCR)</td>
    <td>Versioned frontend<br>and backend images</td>
  </tr>
  <tr>
    <td>Infrastructure</td>
    <td>Terraform</td>
    <td>Infrastructure<br>configuration</td>
  </tr>
  <tr>
    <td>CI/CD</td>
    <td>GitHub Actions</td>
    <td>Automated component<br>builds and deployments</td>
  </tr>
</table>

### Repository Structure

```text
repository/
├── frontend/
│   ├── src/
│   ├── tests/
│   └── Dockerfile
├── backend/
│   ├── src/
│   ├── tests/
│   └── Dockerfile
├── infrastructure/
│   └── terraform/
├── .github/
│   └── workflows/
├── docs/
├── compose.yml
├── compose.staging.yml
└── compose.prod.yml
```

The structure shows the directories and configuration files<br>
relevant to staging and production deployments.

Frontend and backend maintain separate source code,<br>
test directories and Dockerfiles.

The internal directory structure of each component<br>
will be agreed with the responsible developers.

### Docker Compose Configuration

Three configuration files are used to define<br>
staging and production deployments.

<table width="600">
  <tr>
    <th width="200">Configuration File</th>
    <th width="400">Responsibility</th>
  </tr>
  <tr>
    <td><b>compose.yml</b><br>Base Configuration</td>
    <td>Common services, networks, volumes,<br>
        dependencies and health checks.</td>
  </tr>
  <tr>
    <td><b>compose.staging.yml</b><br>Staging Configuration</td>
    <td>Staging-specific image versions,<br>
        port mappings, variable references,<br>
        secret references and resource limits.</td>
  </tr>
  <tr>
    <td><b>compose.prod.yml</b><br>Production Configuration</td>
    <td>Production-specific image versions,<br>
        port mappings, variable references,<br>
        secret references and resource limits.</td>
  </tr>
</table>

Only settings that differ between environments<br>
are defined in the corresponding override files.

Docker Compose combines the base configuration<br>
with the selected environment-specific override.

**Staging:**

```bash
docker compose -p staging \
  -f compose.yml \
  -f compose.staging.yml up -d
```

**Production:**

```bash
docker compose -p production \
  -f compose.yml \
  -f compose.prod.yml up -d
```

Separate override files make environment differences<br>
explicit and easier for team members to review,<br>
understand and maintain.

This avoids duplicating complete service definitions<br>
or introducing unnecessary conditional configuration logic.

Sensitive values must not be stored directly<br>
in version-controlled Compose files.

### Deployment Environments

<table width="600">
  <tr>
    <th width="180">Configuration</th>
    <th width="210">Staging</th>
    <th width="210">Production</th>
  </tr>
  <tr>
    <td>Git Branch</td>
    <td>develop</td>
    <td>main</td>
  </tr>
  <tr>
    <td>Compose Project</td>
    <td>staging</td>
    <td>production</td>
  </tr>
  <tr>
    <td>Application Network</td>
    <td>app-net-staging</td>
    <td>app-net-prod</td>
  </tr>
  <tr>
    <td>Database Network</td>
    <td>db-net-staging</td>
    <td>db-net-prod</td>
  </tr>
  <tr>
    <td>Database Volume</td>
    <td>db-data-staging</td>
    <td>db-data-prod</td>
  </tr>
  <tr>
    <td>Runtime Configuration</td>
    <td>Staging variables<br>and secrets</td>
    <td>Production variables<br>and secrets</td>
  </tr>
</table>

Changes integrated into `develop` are delivered to staging<br>
after successful pipeline validation.

Approved releases are deployed to production through `main`,<br>
using the same image versions validated in staging.

### Container Networking

Each environment uses two separate container networks.

<table width="600">
  <tr>
    <th width="200">Container</th>
    <th width="200">Application Network</th>
    <th width="200">Database Network</th>
  </tr>
  <tr>
    <td>Frontend</td>
    <td>Connected</td>
    <td>Not connected</td>
  </tr>
  <tr>
    <td>Backend</td>
    <td>Connected</td>
    <td>Connected</td>
  </tr>
  <tr>
    <td>PostgreSQL</td>
    <td>Not connected</td>
    <td>Connected</td>
  </tr>
</table>

Nginx forwards API requests to the backend<br>
through the Application Network.

The backend accesses PostgreSQL through<br>
the Database Network.

The frontend has no direct access to PostgreSQL<br>
through the defined container networks.

Backend and database ports are not directly<br>
exposed to the public internet.

External traffic routing is addressed separately<br>
in the Infrastructure Architecture.

### Component Lifecycle and Persistent Data

- Frontend and backend images are stored in GHCR.
- Compatible components can be updated independently.
- Previous image versions can be restored when required.
- Each environment maintains its own PostgreSQL volume.
- Database migrations are managed separately from<br>
  application image replacement.
- Seed data is applied where appropriate.

Detailed release automation, rollback and database recovery<br>
are addressed in the CI/CD and Operational Architectures.

## 3. Rationale

A monorepo keeps related project changes together<br>
while preserving independent deployment units.

This reduces repository management overhead<br>
and simplifies coordination between application,<br>
infrastructure and CI/CD development.

Docker Compose provides an appropriate level of<br>
deployment orchestration for the project without<br>
introducing unnecessary platform complexity.

Separate environment configurations support consistent<br>
and controlled delivery from staging to production.

## 4. Advantages

<table width="600">
  <tr>
    <th width="200">Advantage</th>
    <th width="400">Description</th>
  </tr>
  <tr>
    <td><b>Centralised<br>Repository</b></td>
    <td>Related code, configuration and<br>
        documentation changes are tracked together.</td>
  </tr>
  <tr>
    <td><b>Independent<br>Deployment Units</b></td>
    <td>Components have separate images,<br>
        versions and deployment lifecycles.</td>
  </tr>
  <tr>
    <td><b>Configuration<br>Consistency</b></td>
    <td>Common service definitions are shared,<br>
        reducing configuration duplication.</td>
  </tr>
  <tr>
    <td><b>Configuration<br>Clarity</b></td>
    <td>Override files clearly identify<br>
        environment-specific settings.</td>
  </tr>
  <tr>
    <td><b>Environment<br>Isolation</b></td>
    <td>Staging and production maintain separate<br>
        containers, networks and application data.</td>
  </tr>
  <tr>
    <td><b>Network Isolation</b></td>
    <td>Database access is restricted to<br>
        the backend through container networking.</td>
  </tr>
  <tr>
    <td><b>Persistent Data</b></td>
    <td>Database data is retained independently<br>
        of application container replacement.</td>
  </tr>
  <tr>
    <td><b>Controlled<br>Releases</b></td>
    <td>Versioned images support reproducible<br>
        deployments and component-level rollback.</td>
  </tr>
</table>

## 5. Trade-offs

<table width="600">
  <tr>
    <th width="200">Trade-off</th>
    <th width="400">Required Implementation</th>
  </tr>
  <tr>
    <td><b>Repository<br>Organisation</b></td>
    <td>Define component boundaries,<br>
        directory ownership and shared settings.</td>
  </tr>
  <tr>
    <td><b>Change Detection</b></td>
    <td>Identify affected components and shared<br>
        files before triggering CI/CD workflows.</td>
  </tr>
  <tr>
    <td><b>Image Management</b></td>
    <td>Configure GHCR access, image versioning,<br>
        retention and deployment references.</td>
  </tr>
  <tr>
    <td><b>Compose<br>Maintenance</b></td>
    <td>Maintain the base file and two overrides.<br>
        Validate the merged configuration<br>
        for both environments.</td>
  </tr>
  <tr>
    <td><b>Network<br>Configuration</b></td>
    <td>Configure two networks per environment,<br>
        service discovery and backend access<br>
        to both networks.</td>
  </tr>
  <tr>
    <td><b>Environment<br>Management</b></td>
    <td>Maintain separate project names,<br>
        port mappings, volumes and secrets.</td>
  </tr>
  <tr>
    <td><b>Service<br>Dependencies</b></td>
    <td>Configure service health checks,<br>
        database readiness and startup order.</td>
  </tr>
  <tr>
    <td><b>Deployment<br>Compatibility</b></td>
    <td>Verify compatibility between deployed<br>
        component versions and database schemas.</td>
  </tr>
  <tr>
    <td><b>Resource<br>Consumption</b></td>
    <td>Provide sufficient CPU, memory and storage<br>
        for both environments running simultaneously.</td>
  </tr>
</table>

## 6. Alternative Considered

### Alternative A: Multiple Git Repositories

Separate repositories could be maintained<br>
for frontend, backend and infrastructure.

<table width="600">
  <tr>
    <th width="300">Advantages</th>
    <th width="300">Limitations</th>
  </tr>
  <tr>
    <td>Independent repository access</td>
    <td>Additional repository management</td>
  </tr>
  <tr>
    <td>Separate development histories</td>
    <td>Distributed project history</td>
  </tr>
  <tr>
    <td>Repository-level ownership</td>
    <td>Cross-repository coordination</td>
  </tr>
  <tr>
    <td>Independent release management</td>
    <td>Additional pipeline integration</td>
  </tr>
</table>

Multiple repositories provide stronger repository-level<br>
separation but require additional coordination.

For this project, independent component delivery<br>
can be achieved within a single repository.

### Alternative B: Single Parameterised Compose File

Both environments could use a single Compose file<br>
with environment-specific variables and parameters.

<table width="600">
  <tr>
    <th width="300">Advantages</th>
    <th width="300">Limitations</th>
  </tr>
  <tr>
    <td>Fewer configuration files</td>
    <td>Less visible environment differences</td>
  </tr>
  <tr>
    <td>Centralised service definitions</td>
    <td>Additional parameterisation</td>
  </tr>
  <tr>
    <td>Shared deployment structure</td>
    <td>Harder structural customisation</td>
  </tr>
  <tr>
    <td>Simpler file management</td>
    <td>Harder environment-specific review</td>
  </tr>
</table>

A single parameterized file is a valid approach<br>
when environment differences are limited.

Separate override files are proposed to make configuration<br>
differences more explicit and easier for the team to review.

## 7. Decision Status

**Status:** Proposed — awaiting team review and approval.

The proposed repository structure, deployment units,<br>
network configuration and environment isolation<br>
will be reviewed by the team before acceptance.

Implementation-specific tools and configuration details<br>
that have not yet been agreed will be selected<br>
in consultation with the responsible team members.
