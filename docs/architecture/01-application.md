# 01. Application Architecture

**Author:** Maksym Voronianskyi  
**Jira:** [KAN-183](https://group2prototype.atlassian.net/browse/KAN-183)  
**Decision Status:** Proposed  
**Date:** 2026-12-18

---

## Architecture Diagram

<img src="diagrams/01-application.png" alt="Application Architecture" width="600">

---

## 1. Architecture Approach

Three-tier architecture separating the presentation, application<br>
and data tiers, with a layered backend consisting of API,<br>
Service and Repository layers.

The frontend and backend are independently buildable and<br>
deployable components of a single application.<br>

## 2. Implementation

<table width="600">
  <tr>
    <th width="120">Component</th>
    <th width="180">Technology</th>
    <th width="300">Responsibility</th>
  </tr>
  <tr>
    <td>Frontend</td>
    <td>HTML, CSS,<br>JavaScript</td>
    <td>User interface and<br>client-side validation</td>
  </tr>
  <tr>
    <td>Backend</td>
    <td>Python,<br>Flask</td>
    <td>REST API, business logic<br>and data access</td>
  </tr>
  <tr>
    <td>Database</td>
    <td>PostgreSQL</td>
    <td>Data persistence<br>and integrity</td>
  </tr>
  <tr>
    <td>Web Server /<br>Reverse Proxy</td>
    <td>Nginx</td>
    <td>Static content delivery<br>and API request routing</td>
  </tr>
</table>

The frontend communicates with the backend through a REST API.<br>
The backend accesses PostgreSQL through the Repository layer.

## 3. Rationale

The proposed architecture supports separation of responsibilities,<br>
parallel development and independent component delivery.

It provides opportunities to implement independent testing,<br>
builds, containerisation, versioning, deployment and rollback.

This approach supports the DevOps learning objectives of the<br>
project without introducing unnecessary microservices complexity.

## 4. Advantages

<table width="600">
  <tr>
    <th width="200">Advantage</th>
    <th width="400">Description</th>
  </tr>
  <tr>
    <td><b>Separation of<br>Responsibilities</b></td>
    <td>Presentation, business logic and data<br>
        access are organised into distinct layers.</td>
  </tr>
  <tr>
    <td><b>Parallel<br>Development</b></td>
    <td>Frontend and backend developers can work<br>
        against an agreed REST API contract.</td>
  </tr>
  <tr>
    <td><b>Independent<br>Testing</b></td>
    <td>Separate test suites and CI workflows<br>
        for frontend and backend components.</td>
  </tr>
  <tr>
    <td><b>Independent<br>Builds</b></td>
    <td>Separate Dockerfiles and container images<br>
        for frontend and backend components.</td>
  </tr>
  <tr>
    <td><b>Independent<br>Deployment</b></td>
    <td>Individual components can be updated<br>
        without redeploying the entire application.</td>
  </tr>
  <tr>
    <td><b>Versioning<br>and Rollback</b></td>
    <td>Separate component releases and rollbacks,<br>
        provided compatibility is maintained.</td>
  </tr>
  <tr>
    <td><b>Maintainability</b></td>
    <td>Changes to presentation, business logic<br>
        and data access can be isolated.</td>
  </tr>
  <tr>
    <td><b>Scalability</b></td>
    <td>Components can be scaled independently<br>
        if future infrastructure supports it.</td>
  </tr>
</table>

## 5. Trade-offs

<table width="600">
  <tr>
    <th width="200">Trade-off</th>
    <th width="400">Required Implementation</th>
  </tr>
  <tr>
    <td><b>Build and Deployment<br>Configuration</b></td>
    <td>Maintain separate Dockerfiles, images,<br>
        CI/CD workflows and Compose services.</td>
  </tr>
  <tr>
    <td><b>Request Routing</b></td>
    <td>Configure Nginx to serve frontend content<br>
        and forward API requests to Flask.</td>
  </tr>
  <tr>
    <td><b>Network<br>Dependencies</b></td>
    <td>Configure container networks and service<br>
        discovery. Handle browser-to-API and<br>
        backend-to-database connection failures.</td>
  </tr>
  <tr>
    <td><b>API Compatibility</b></td>
    <td>Maintain REST API contracts and ensure<br>
        compatibility between component versions.</td>
  </tr>
  <tr>
    <td><b>Database<br>Compatibility</b></td>
    <td>Manage database schema migrations and<br>
        compatibility with backend versions.</td>
  </tr>
  <tr>
    <td><b>Integration Testing</b></td>
    <td>Verify frontend-to-API communication,<br>
        backend-to-database interactions and<br>
        compatibility between component versions.</td>
  </tr>
  <tr>
    <td><b>End-to-End Testing</b></td>
    <td>Verify complete applicant and administrator<br>
        workflows across all three tiers.</td>
  </tr>
  <tr>
    <td><b>Operational<br>Complexity</b></td>
    <td>Maintain service health checks, logging,<br>
        monitoring and environment configuration.</td>
  </tr>
  <tr>
    <td><b>Coordinated<br>Releases</b></td>
    <td>Coordinate deployments when incompatible<br>
        API or database schema changes occur.</td>
  </tr>
</table>

## 6. Alternative Considered

### Single Deployable Monolithic Application

An alternative approach is to package the frontend and backend<br>
together as a single deployable application.

This would simplify packaging, networking, configuration<br>
and deployment management.

<table width="600">
  <tr>
    <th width="300">Advantages</th>
    <th width="300">Limitations</th>
  </tr>
  <tr>
    <td>Single application package</td>
    <td>Coupled release cycles</td>
  </tr>
  <tr>
    <td>Simpler deployment configuration</td>
    <td>Reduced deployment independence</td>
  </tr>
  <tr>
    <td>Fewer deployable components</td>
    <td>Whole-application rebuilds</td>
  </tr>
  <tr>
    <td>Simpler operational management</td>
    <td>Whole-application rollback</td>
  </tr>
</table>

A single deployable monolith can support a complete DevOps<br>
lifecycle, including automated testing, CI/CD, containerisation<br>
and rollback.

Independently deployable components provide greater<br>
flexibility for demonstrating component-level DevOps practices.

For this project, these benefits justify the additional<br>
configuration and operational complexity.

## 7. Decision Status

**Status:** Proposed — awaiting team review and approval.

The architecture will be reviewed by the team before acceptance.

Implementation-specific tools, libraries and technical approaches<br>
that have not yet been agreed will be selected in consultation<br>
with the team members responsible for implementing and<br>
maintaining the relevant components.
