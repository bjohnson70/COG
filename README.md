# Common Operations Guide (COG)

> Define once. Reference everywhere.

## Purpose

The Common Operations Guide (COG) is the reusable cross-project standards and governance layer for BSJ projects. It provides a concise home for practices that are genuinely shared across projects, so each project does not need to define or maintain duplicate guidance.

## Adopt COG by reference

Use COG, an individual standard, or other applicable guidance for a discrete activity or a broader project. Start with the relevant document below. Reference-based adoption requires no installation, separate bootstrap artifact, Markdown download or upload, repository integration, programming runtime, or particular AI provider. [ADR-0005](governance/ADR-0005-reference-based-framework-adoption.md) and [COG-STD-006](standards/CORE_PORTABILITY_STANDARD.md) establish the authoritative adoption and portability rules.

### Find guidance for your task

| Task | Where to start |
| --- | --- |
| Executive reports and operational reports | [COG-STD-005 · Information Presentation](standards/INFORMATION_PRESENTATION_STANDARD.md) |
| Static dashboards | [COG-STD-005 · Information Presentation](standards/INFORMATION_PRESENTATION_STANDARD.md) |
| Interactive dashboards | [COG-STD-005 · Information Presentation](standards/INFORMATION_PRESENTATION_STANDARD.md) |
| Visual presentation and design | [COG-GDE-001 · Presentation Design Guide](guides/PRESENTATION_DESIGN_GUIDE.md) (advisory) |
| Documentation | [COG-STD-004 · Documentation](standards/DOCUMENTATION_STANDARD.md) |
| Repository organization | [COG-STD-001 · Repository](standards/REPOSITORY_STANDARD.md) |
| Naming conventions | [COG-STD-002 · Naming](standards/NAMING_STANDARD.md) |
| Architectural decisions | [COG-STD-003 · Decision Records](standards/DECISION_RECORD_STANDARD.md) |
| AI-assisted and dependency-neutral adoption | [COG-STD-006 · Core Portability](standards/CORE_PORTABILITY_STANDARD.md) and [ADR-0005 · Reference-Based Adoption](governance/ADR-0005-reference-based-framework-adoption.md) |
| Shared versus project-specific governance | [COG-GOV-001 · Shared vs. Project-Specific](governance/SHARED_VS_PROJECT_SPECIFIC.md) |
| GitHub development workflow, when applicable | [COG-DEV-002 · GitHub Workflow](development/GITHUB_WORKFLOW.md) |
| Complete controlled-document inventory | [Document Catalog](DOCUMENT_CATALOG.md) |
| Planned development | [Roadmap](roadmap/ROADMAP.md) |

### Using COG with an AI assistant

These copyable examples are optional conveniences.

**Reference-based adoption**

```text
Use the applicable guidance from https://github.com/bjohnson70/COG for [task].
Identify the sources you accessed and disclose any applicable guidance you could not access.
```

**Create a report or dashboard**

```text
Use COG-STD-005 from https://github.com/bjohnson70/COG to draft a [report or dashboard]
from [authorized sources]. Identify the applicable profile and flag missing evidence.
```

**Use COG in an existing project**

```text
Use applicable guidance from https://github.com/bjohnson70/COG for [project task].
Keep project-specific rules and approvals in force and identify any conflicts or exceptions.
```

### Authority and evidence

The README helps you find guidance. The [Document Catalog](DOCUMENT_CATALOG.md) identifies controlled documents, and each source retains its authority within its scope. [COG-STD-006](standards/CORE_PORTABILITY_STANDARD.md) distinguishes four evidence states:

- **Referenced:** The source was identified.
- **Accessed:** The relevant content was obtained.
- **Applied:** Applicable guidance was used for the authorized task.
- **Verified:** Sufficient applicable evidence was inspected or executed to determine conformance.

If applicable guidance is inaccessible or required evidence is missing, disclose the gap and leave verification incomplete. Use the requirements you can substantiate.

### Optional project initialization and recovery

NEW and CONTINUE are optional capabilities used when requested and authorized. NEW establishes a governed work scope. CONTINUE resumes an existing authorized context while preserving decisions, approvals, evidence, and unresolved matters. Discrete activities can proceed without either.

## What COG Is

COG defines reusable concepts, practices, and outcomes for project operations, development, documentation, repository organization, and governance. It is authoritative for the common practices it explicitly establishes.

Existing projects such as EIB, POG, and VOG provide evidence and lessons for developing COG standards. Their conventions do not automatically become COG standards.

## What COG Is Not

COG is not a copy of each project's documentation, a project-specific requirements repository, or a mandate for identical physical repository layouts. It does not standardize practices merely because they exist in an existing project, and it should not introduce bureaucracy or premature standardization.

## Core Principles

- Define once. Reference everywhere.
- Standardize genuinely reusable cross-project practices.
- Standardize required concepts and outcomes before prescribing identical repository layouts.
- Keep project-specific requirements within the project.
- Allow projects to adopt applicable COG standards and document exceptions or non-applicability.
- Maintain one authoritative source for each governed concept.
- Use existing projects as evidence, not as automatic templates.
- Avoid unnecessary bureaucracy and premature standardization.

## Repository Organization

- [`development/`](development/) contains shared development workflow guidance, including [`GITHUB_WORKFLOW.md`](development/GITHUB_WORKFLOW.md).
- [`governance/`](governance/) contains governance guidance, including [`SHARED_VS_PROJECT_SPECIFIC.md`](governance/SHARED_VS_PROJECT_SPECIFIC.md).
- [`roadmap/`](roadmap/) records planned direction in [`ROADMAP.md`](roadmap/ROADMAP.md).
- [`standards/`](standards/) contains established reusable standards, including [repository](standards/REPOSITORY_STANDARD.md), [documentation](standards/DOCUMENTATION_STANDARD.md), and [naming](standards/NAMING_STANDARD.md) standards.
- [`templates/`](templates/) contains reusable document starting points, including the [ADR template](templates/ADR_TEMPLATE.md) and [project README template](templates/PROJECT_README_TEMPLATE.md).

## Using COG

1. Identify the COG standard or governance document relevant to the work.
2. Apply it when it is applicable to the project.
3. Keep project-specific requirements in the project repository.
4. Record justified exceptions or non-applicability in the project's authoritative documentation.
5. Link to COG rather than copying shared requirements into project documents.

Contributors and coding agents should inspect the applicable COG documents and the target project before making changes. The [GitHub Development Workflow](development/GITHUB_WORKFLOW.md) provides the current shared workflow guidance.

## Relationship to Projects

A COG reference does not authorize repository mutations, access to private data, or disclosure. Projects retain authority over their requirements, data, and approvals.

Projects may adopt applicable COG standards and may supplement them with project-specific requirements. A project remains responsible for its own architecture, product decisions, requirements, and other concerns that are not genuinely reusable across BSJ projects.

COG may evolve as projects provide evidence, but project history alone does not establish a COG standard. Changes to a shared practice belong in COG so that projects can reference one authoritative source.

## Current Status

The published [reference-based adoption decision](governance/ADR-0005-reference-based-framework-adoption.md) and [Core Portability Standard](standards/CORE_PORTABILITY_STANDARD.md) establish reference-first adoption and optional portability. The [roadmap](roadmap/ROADMAP.md) tracks future work, including optional integrations, F3 report implementation, and cross-provider acceptance testing.
