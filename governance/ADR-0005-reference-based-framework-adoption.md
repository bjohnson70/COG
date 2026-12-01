---
document_id: ADR-0005
title: "Reference-Based Framework Adoption"
status: Active
version: 1.0
owner: COG Project
last_updated: 2026-11-30
---

# ADR-0005: Reference-Based Framework Adoption

## ADR Decision Status

Accepted

## Decision Date

2026-11-28

## Context

COG is a centrally maintained, reusable governance framework. Its users may
work on a project, report, dashboard, document, assessment, conversation, or
other activity without creating or changing a project repository.

ADR-0004 established a dependency-neutral, AI-provider-agnostic Core and
preserved project authority, evidence, privacy, and reporting semantics.
It also made a Markdown bootstrap the universal Core entry point and
established Core-wide NEW and CONTINUE support. COG-STD-006 implemented
those requirements.

The owner has clarified that a user should be able to reference COG and use
applicable guidance without downloading, uploading, copying, or maintaining a
separate Markdown bootstrap. The format of COG's maintained documentation
must not be confused with a mandatory adoption mechanism.

A reference alone does not establish that the referenced material was
accessible, applied, or independently verified. Activities with unavailable
applicable authority require explicit limitations rather than invented
requirements or unsupported conformance claims.

## Decision

### Reference-First Adoption

COG may be adopted by referencing the framework, an individual standard, or
other applicable guidance. A user may request application of applicable COG
guidance to a discrete activity or a broader project scope.

No separate bootstrap artifact, installation, project template, local copy,
repository integration, or Markdown download or upload is a prerequisite for
referencing or adopting COG. Markdown remains a suitable format for
maintaining COG documents and an optional portable representation.

Where applicable authoritative guidance is accessible, a reference and an
authorized task are sufficient to initiate its application. A reference does
not itself establish application or verified conformance.

### Discovery and Authority

The COG README provides human-oriented discovery and the Document Catalog
identifies controlled documents, their status, versions, and material
dependencies. These navigation surfaces do not replace the authoritative
requirements in the applicable documents.

Users and implementations evaluate applicability and access the relevant
authoritative guidance and material dependencies before claiming verified
conformance. Applicable standards and advisory guides retain their stated
authority and scope.

### Optional Initialization and Recovery

NEW and CONTINUE are optional project-management capabilities. NEW may
establish an authorized new work scope when requested. CONTINUE may recover
an existing authorized context when requested and must not silently recreate
decisions, approvals, evidence, or unresolved matters.

A report, dashboard, documentation activity, or other discrete request does
not require project initialization or a NEW/CONTINUE question merely because
it references COG.

### Access, Evidence, and Traceability

Referenced, accessed, applied, and verified are distinct evidence states, not
mandatory onboarding stages or maturity levels. A URL is not evidence that
content was retrieved; retrieval is not evidence that it was applied; and
application alone is not independent verification of conformance.

Unavailable or incomplete applicable authority and material capability
limitations must be disclosed. Requirements must not be invented. An
affected verification outcome is INCOMPLETE when required authority or
evidence is unavailable. Accessible alternatives, including authorized
excerpts or copies, may be offered without becoming prerequisites.

Source and version identification should be proportionate to the activity.
An immutable version pin may be used when desired or separately required by
applicable project or governance obligations.

### Project Authority, Privacy, and Dependency Neutrality

Projects retain authority over their own scope, requirements, structure,
implementation, data, approvals, and release. A COG reference does not
authorize project or repository changes, access to private information, or
disclosure of that information.

Private evidence and protected information remain in authorized Local
Context. Reference-first adoption does not require a particular programming
runtime, package manager, Git client, repository host, operating system,
filesystem, AI provider, or execution technology. Optional delivery and
integration mechanisms do not become Core prerequisites.

### Separation from F3

Reference-based adoption and discovery are separate from implementation,
validation, and publication of the F3 executive-report example. Approval of
one does not authorize the other. Existing presentation, provenance,
temporal, metric, denominator, and information-state semantics remain
unchanged.

## Partial Supersession of ADR-0004

This decision supersedes only the following ADR-0004 requirements:

- Core Requirements item 2 and the following restriction that accessible
  delivery must derive from and cannot replace a universal Markdown
  bootstrap source.
- The Markdown Bootstrap section's mandatory canonical bootstrap artifact,
  mandatory bootstrap contents, and Core-wide NEW/CONTINUE requirement.
  Its definitions of NEW and CONTINUE apply when those optional capabilities
  are invoked; its separation of public adoption and F3 remains in force.
- Core Requirements item 4 to the extent it requires every Core adoption or
  implementation to support NEW and CONTINUE.
- Adoption and Transition item 1 recommending that adopting projects provide
  a Markdown bootstrap entry as the default adoption mechanism.
- The D02 mapping to a mandatory Markdown bootstrap and bootstrap-specific
  terminology in D10, insofar as that terminology implies a mandatory
  bootstrap workstream.

ADR-0004 remains authoritative for its unaffected decisions, including
dependency neutrality, capability and limitation disclosure, optional
technologies, evidence categories, project authority, Local Context,
privacy, reporting semantics, and separation of public adoption from F3.
Its original context, decision date, alternatives, and rationale remain
historical evidence and are not rewritten by this decision.

## Rationale

A direct reference reduces adoption friction and permits selective use in
existing work without imposing a project artifact or technology. Maintaining
canonical COG documentation and optional portable copies can support
discovery and offline use without making a bootstrap a prerequisite.

Explicit access and evidence distinctions prevent a reference or an AI
summary from being mistaken for verified application. Project authorization
and Local Context preserve independent project ownership and privacy.

## Alternatives Considered

### Retain a Universal Markdown Bootstrap

Rejected for general adoption. It imposes a separate entry artifact or
derived bootstrap even when the relevant authoritative guidance is already
accessible by reference.

### Existing Navigation Without Reconciliation

Rejected as a complete solution. Existing README and catalog navigation are
useful, but they do not resolve the published universal-bootstrap
requirements or sufficiently explain task-oriented discovery and access
limitations.

### Mandatory New Onboarding File or Integration

Rejected. A mandatory file, connector, API, or executable integration would
introduce an unnecessary adoption dependency and could exclude otherwise
capable environments.

### Enhanced Existing Discovery with Optional Portability

Selected. Improve existing README and catalog discovery as appropriate
after governed reconciliation; allow optional representations and
integrations without establishing another canonical authority.

## Consequences

### Benefits

- Lower-friction, selective adoption for projects and discrete activities.
- No mandatory bootstrap, provider, runtime, repository service, or local file.
- Central authority and independent project ownership remain distinct.
- Access, application, and verification limitations remain visible.

### Tradeoffs and Risks

- Referenced sources may be inaccessible, partial, stale, or changed.
- Manual and provider-assisted interpretation may vary.
- Optional copies require provenance and version care.
- Discovery summaries must not compete with controlled authority.
- Separate approval and validation are needed before implementation or
  publication; this decision does not itself demonstrate cross-provider
  behavior.

## Implementation Notes

After formal acceptance and separate authorization, reconcile COG-STD-006,
the affected historical notice and catalog metadata. Review materially
affected informational references and planning language. Improve existing
discovery separately as authorized.

Do not weaken COG-STD-005, ADR-0002, or ADR-0003 presentation and lifecycle
requirements. Do not treat this decision as authorization to implement or
publish the F3 report example.

## Related Documents

- [ADR-0001](ADR-0001-cog-operating-model.md): COG operating model and project authority.
- [ADR-0002](ADR-0002-information-lifecycle-architecture.md): information lifecycle, provenance, and Local Context.
- [ADR-0003](ADR-0003-shared-information-presentation-architecture.md): shared information-presentation architecture.
- [ADR-0004](ADR-0004-dependency-neutral-framework-architecture.md): dependency-neutral architecture, partially superseded as above.
- [COG-STD-004](../standards/DOCUMENTATION_STANDARD.md): documentation authority, metadata, and lifecycle.
- [COG-STD-005](../standards/INFORMATION_PRESENTATION_STANDARD.md): information-presentation requirements.
- [COG-STD-006](../standards/CORE_PORTABILITY_STANDARD.md): Core portability requirements implementing this decision.
- [COG-GOV-001](SHARED_VS_PROJECT_SPECIFIC.md): shared versus project-specific authority.
- [COG Document Catalog](../DOCUMENT_CATALOG.md): controlled-document inventory.

## Supersedes

The specified portions of ADR-0004 only. ADR-0004 is not superseded in full.

## Superseded By

Not applicable.
