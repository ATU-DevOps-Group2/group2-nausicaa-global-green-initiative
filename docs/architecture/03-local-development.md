# 03. Local Development Architecture

**Author:** Maksym Voronianskyi  
**Jira:** [KAN-185](https://group2prototype.atlassian.net/browse/KAN-185)  
**Decision Status:** Proposed  
**Date:** 2026-12-19

---

## Architecture Diagram

<img src="diagrams/03-local-development.png" alt="Local Development Architecture" width="600">

---

## 1. Architecture Approach

Container-based local development using Docker Compose<br>
to run the complete application on each developer's machine.

Developers edit source code in a local repository,<br>
while application components run inside containers.

The development environment reuses the Dockerfiles<br>
and common configuration defined in the<br>
[Component Deployment Architecture](02-deployment.md).

Development-specific behaviour is configured<br>
through a dedicated Compose override.

## 2. Implementation

<table width="600">
  <tr>
    <th width="120">Component</th>
    <th width="180">Technology</th>
    <th width="300">Responsibility</th>
  </tr>
  <tr>
    <td>Developer<br>Workspace</td>
    <td>Git, VS Code,<br>PyCharm or equivalent</td>
    <td>Source code editing,<br>testing and debugging</td>
  </tr>
  <tr>
    <td>Container<br>Management</td>
    <td>Docker,<br>Docker Compose</td>
    <td>Local builds and<br>container execution</td>
  </tr>
  <tr>
    <td>Frontend</td>
    <td>Nginx</td>
    <td>Static content delivery<br>from local source files</td>
  </tr>
  <tr>
    <td>Backend</td>
    <td>Python / Flask,<br>Werkzeug</td>
    <td>Development runtime,<br>debugging and auto-reload</td>
  </tr>
  <tr>
    <td>Database</td>
    <td>PostgreSQL</td>
    <td>Local application data</td>
  </tr>
  <tr>
    <td>Source Code<br>Mounting</td>
    <td>Bind Mounts</td>
    <td>Immediate access to<br>locally edited source files</td>
  </tr>
  <tr>
    <td>Database<br>Storage</td>
    <td>Named Volume</td>
    <td>Persistent development data</td>
  </tr>
</table>

### Local Repository Structure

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
├── compose.yml
├── compose.dev.yml
└── .env.local
```

Only files and directories relevant to local development<br>
are shown in this architecture.

### Docker Compose and Local Builds

<table width="600">
  <tr>
    <th width="200">Configuration File</th>
    <th width="400">Responsibility</th>
  </tr>
  <tr>
    <td><b>compose.yml</b></td>
    <td>Common service definitions,<br>
        database storage, dependencies<br>
        and health checks.</td>
  </tr>
  <tr>
    <td><b>compose.dev.yml</b></td>
    <td>Local image builds, bind mounts,<br>
        development startup commands<br>
        and local port mappings.</td>
  </tr>
  <tr>
    <td><b>.env.local</b></td>
    <td>Local environment variables<br>
        and development credentials.</td>
  </tr>
</table>

Frontend and backend images are built locally using<br>
their existing Dockerfiles.

Separate development Dockerfiles are not required.

Development-specific settings are added or overridden<br>
in `compose.dev.yml`.

```bash
docker compose -p local \
  --env-file .env.local \
  -f compose.yml \
  -f compose.dev.yml up -d --build
```

The `.env.local` file must not be committed<br>
to the Git repository.

### Bind Mounts and Reload Behaviour

<table width="600">
  <tr>
    <th width="150">Component</th>
    <th width="200">Local Source</th>
    <th width="250">Container Destination</th>
  </tr>
  <tr>
    <td>Frontend</td>
    <td>./frontend/src/</td>
    <td>/usr/share/nginx/html<br>(read-only)</td>
  </tr>
  <tr>
    <td>Backend</td>
    <td>./backend/src/</td>
    <td>/app</td>
  </tr>
</table>

Bind mounts make local source files available<br>
inside the running containers without modifying<br>
the original Docker images.

<table width="600">
  <tr>
    <th width="150">Component</th>
    <th width="200">Runtime</th>
    <th width="250">Reload Behaviour</th>
  </tr>
  <tr>
    <td>Frontend</td>
    <td>Nginx</td>
    <td>Browser refresh</td>
  </tr>
  <tr>
    <td>Backend</td>
    <td>Werkzeug<br>Development Server</td>
    <td>Flask debug mode<br>and automatic reload</td>
  </tr>
</table>

The backend startup command is overridden<br>
in `compose.dev.yml` to enable development mode.

Werkzeug is used exclusively for local development.

Changes to dependencies or Dockerfiles may require<br>
rebuilding the affected application image.

### Local Access

<table width="600">
  <tr>
    <th width="130">Component</th>
    <th width="190">Local Address</th>
    <th width="280">Purpose</th>
  </tr>
  <tr>
    <td>Frontend</td>
    <td>localhost:8080</td>
    <td>Browser-based development<br>and UI testing</td>
  </tr>
  <tr>
    <td>Backend</td>
    <td>localhost:5000</td>
    <td>Direct API testing<br>and debugging (optional)</td>
  </tr>
  <tr>
    <td>PostgreSQL</td>
    <td>localhost:5432</td>
    <td>Direct database access<br>(optional)</td>
  </tr>
</table>

Published development ports are bound to `127.0.0.1`<br>
to restrict access to the local machine.

### Persistent Database Storage

PostgreSQL uses a Docker-managed named volume<br>
inherited from the common Compose configuration.

<table width="600">
  <tr>
    <th width="200">Configuration</th>
    <th width="400">Value</th>
  </tr>
  <tr>
    <td>Storage Type</td>
    <td>Docker Named Volume</td>
  </tr>
  <tr>
    <td>Proposed Volume Name</td>
    <td>db-data-local</td>
  </tr>
  <tr>
    <td>Mount Destination</td>
    <td>/var/lib/postgresql/data</td>
  </tr>
  <tr>
    <td>Purpose</td>
    <td>Persistent local development data</td>
  </tr>
</table>

Database data survives container restarts and replacement,<br>
provided the named volume is retained.

Local development data remains independent<br>
of staging and production data.

### Local Testing and Debugging

Developers can execute tests on the host<br>
or inside appropriately configured containers.

The running application supports local UI testing,<br>
API testing and debugging before changes<br>
are submitted for review.

Detailed testing requirements and tools are addressed<br>
in the Testing Architecture.

## 3. Rationale

Running all application components in containers reduces<br>
differences between individual developer environments.

Reusing Dockerfiles and common Compose configuration<br>
reduces development and deployment configuration drift.

Bind mounts and development-specific runtime settings<br>
provide a faster development feedback cycle.

## 4. Advantages

<table width="600">
  <tr>
    <th width="200">Advantage</th>
    <th width="400">Description</th>
  </tr>
  <tr>
    <td><b>Environment<br>Consistency</b></td>
    <td>Developers use a common<br>
        container-based setup.</td>
  </tr>
  <tr>
    <td><b>Reusable<br>Configuration</b></td>
    <td>Existing Dockerfiles and common<br>
        Compose configuration are reused.</td>
  </tr>
  <tr>
    <td><b>Fast Feedback</b></td>
    <td>Source code changes do not require<br>
        rebuilding images each time.</td>
  </tr>
  <tr>
    <td><b>Local Debugging</b></td>
    <td>Development runtime settings support<br>
        debugging and automatic reloading.</td>
  </tr>
  <tr>
    <td><b>Reduced Host<br>Dependencies</b></td>
    <td>Application dependencies are primarily<br>
        managed inside containers.</td>
  </tr>
  <tr>
    <td><b>Simplified<br>Onboarding</b></td>
    <td>Team members can start development<br>
        using a shared Compose configuration.</td>
  </tr>
</table>

## 5. Trade-offs

<table width="600">
  <tr>
    <th width="200">Trade-off</th>
    <th width="400">Required Implementation</th>
  </tr>
  <tr>
    <td><b>Local Docker<br>Requirements</b></td>
    <td>Maintain compatible Docker versions<br>
        and sufficient local resources.</td>
  </tr>
  <tr>
    <td><b>Cross-platform<br>Compatibility</b></td>
    <td>Verify bind mount paths, permissions<br>
        and file change detection across<br>
        developer operating systems.</td>
  </tr>
  <tr>
    <td><b>Dependency<br>Management</b></td>
    <td>Rebuild images when dependencies<br>
        or Dockerfiles change.</td>
  </tr>
  <tr>
    <td><b>Local Configuration</b></td>
    <td>Manage local ports, variables<br>
        and development credentials.</td>
  </tr>
  <tr>
    <td><b>Database<br>Management</b></td>
    <td>Manage migrations, seed data<br>
        and controlled database resets.</td>
  </tr>
  <tr>
    <td><b>Runtime<br>Differences</b></td>
    <td>Verify packaged application images<br>
        separately from the bind-mounted<br>
        development environment.</td>
  </tr>
</table>

## 6. Alternative Considered

### Alternative A: Host-based Development

All application components could run directly<br>
on the developer's operating system.

<table width="600">
  <tr>
    <th width="300">Advantages</th>
    <th width="300">Limitations</th>
  </tr>
  <tr>
    <td>Lower container resource usage</td>
    <td>Manual dependency management</td>
  </tr>
  <tr>
    <td>Direct IDE integration</td>
    <td>Operating system differences</td>
  </tr>
  <tr>
    <td>Direct process debugging</td>
    <td>Reduced environment consistency</td>
  </tr>
</table>

### Alternative B: Hybrid Development

Frontend and backend could run directly on the host,<br>
while PostgreSQL runs inside a Docker container.

<table width="600">
  <tr>
    <th width="300">Advantages</th>
    <th width="300">Limitations</th>
  </tr>
  <tr>
    <td>Direct application debugging</td>
    <td>Mixed runtime management</td>
  </tr>
  <tr>
    <td>Containerised database</td>
    <td>Host application dependencies</td>
  </tr>
  <tr>
    <td>Fewer running containers</td>
    <td>Reduced deployment consistency</td>
  </tr>
</table>

Both alternatives are valid development approaches.

Full container-based development is proposed to provide<br>
a consistent team environment and reduce differences<br>
between development and deployed application components.

## 7. Decision Status

**Status:** Proposed — awaiting team review and approval.

The proposed architecture will be reviewed<br>
by the team before acceptance.

Implementation-specific tools and configuration details<br>
that have not yet been agreed will be selected<br>
in consultation with the responsible team members.
