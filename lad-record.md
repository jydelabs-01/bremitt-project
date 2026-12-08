# Lightweight Architecture Decision Record

This document keeps track of the architectural decisions made for the Bremitt project. Each decision is documented in this file in a structured format, allowing for easy reference and understanding of the rationale behind each choice.

## Use Monorepo

`BRR-LADR-001`

### Status

Accepted

### Context

The decision to use a monorepo for the Bremitt project was made to streamline development, improve code sharing, and simplify dependency management. A monorepo allows all the code for the project to be stored in a single repository, making it easier to manage and maintain. This is how we turn the limitation of single repo integration per pod in the Xtern program into a strength.

### Decision

Use a monorepo structure for the Bremitt project, consolidating all code, scripts, libraries, workflows, and services into a single repository.

### Consequences

Using a monorepo structure will improve code sharing and collaboration among team members, as all code will be in one place. It will also simplify dependency management and reduce the complexity of managing multiple repositories. However, it may increase the size of the repository and require more careful handling of code changes to avoid conflicts.
