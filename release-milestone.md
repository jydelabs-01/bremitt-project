
# Bremitt – Release Squad Two-Week Sprint Deliverables

**Squad:** Release  
**Squad Lead:** Taiwo  
**Sprint Duration:** December 7–21, 2026  
**Planning Status:** Proposed – Awaiting Instructor Review

## Release Squad Members

| Name | Role |
|---|---|
| Taiwo | Squad Lead |
| Toni | Squad Member |
| JohnKennedy | Squad Member |
| Amos | Squad Member |
| Tergi | Squad Member |

## Sprint Objective

Establish a reliable and repeatable software release process for the Bremitt Borderless Remittance Platform through source code management, automated CI/CD, containerization, artifact management, and deployment automation.

These deliverables are proposed for the initial two-week sprint and are submitted for instructor review and confirmation of scope and feasibility.

## Proposed Milestones

### Milestone 1: Source Code Management

**Tasks:**
- Establish GitHub repository structure.
- Define branching and pull request strategies.
- Establish code integration procedures.

**Expected Deliverables:**
- Documented branching strategy.
- Agreed pull request and code integration process.

**Completion Criteria:**
- Release squad branching and pull request workflow documented and demonstrated.

### Milestone 2: Continuous Integration (CI)

**Tasks:**
- Configure GitHub Actions workflows.
- Automate dependency installation and application builds.
- Integrate automated tests with the pipeline.

**Expected Deliverables:**
- Initial GitHub Actions CI workflow.
- Automated build and test execution.

**Completion Criteria:**
- CI pipeline executes successfully for the agreed application components.

### Milestone 3: Containerization

**Tasks:**
- Create Dockerfiles for available application components.
- Build and tag Docker images.
- Ensure images are suitable for deployment.

**Expected Deliverables:**
- Dockerfiles for agreed application components.
- Successfully built and tagged container images.

**Completion Criteria:**
- Application container images build successfully and are ready for deployment.

### Milestone 4: Container Registry

**Tasks:**
- Configure Amazon Elastic Container Registry (ECR).
- Establish image tagging and versioning conventions.
- Automate image publishing.

**Expected Deliverables:**
- ECR repository configuration.
- Image tagging and versioning conventions.
- Automated image publishing workflow.

**Completion Criteria:**
- Container images are successfully published to the designated ECR repository.

### Milestone 5: Deployment Automation

**Tasks:**
- Coordinate with Runtime to establish the staging deployment environment.
- Configure automated or controlled staging deployment.
- Validate successful application deployment.

**Expected Deliverables:**
- Staging deployment workflow.
- Deployment verification procedure.

**Completion Criteria:**
- Application deployment to staging is successfully demonstrated and verified.

### Milestone 6: Release Management and Documentation

**Tasks:**
- Establish release versioning conventions.
- Document deployment procedures.
- Define approval requirements and rollback procedures.

**Expected Deliverables:**
- Release versioning guidelines.
- Deployment documentation.
- Release approval and rollback procedures.

**Completion Criteria:**
- Release and rollback procedures are documented and reviewed.

## Cross-Squad Dependencies

- **Runtime:** Provide infrastructure and deployment environment requirements, AWS access and deployment platform readiness.
- **Assurance:** Provide automated testing, quality gates and security validation requirements.
- **Reliability:** Provide application health checks, monitoring and deployment verification requirements.

## Expected Outcomes by the End of the Sprint

1. Functional GitHub repository and branching strategy.
2. Working automated CI pipeline.
3. Docker image build and Amazon ECR integration, subject to application availability and AWS access.
4. Demonstrable staging deployment workflow, subject to Runtime readiness.
5. Initial release and rollback documentation.
6. Successful integration demonstration with the other squads.

## Definition of Done

Deliverables must be implemented, tested, documented and demonstrated.

Any blocked or incomplete integration must be clearly reported with:

- The outstanding task.
- The reason for the delay or dependency.
- The responsible squad or team.
- The next action required.

## Risks and Dependencies

The successful completion of these milestones within the two-week sprint depends on:

- Availability of application source code and build instructions.
- Access to the required AWS resources.
- Runtime squad readiness to provide the staging environment.
- Assurance squad readiness to provide testing and security requirements.
- Timely coordination and integration across all squads.

## Submission Note

This document represents the Release squad's proposed two-week sprint deliverables and is submitted for instructor review and confirmation.
