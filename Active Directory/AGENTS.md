---
created: 2026-12-04T11:16:24-07:00
modified: 2026-12-14T14:48:41-07:00
---

## Introduction

This section documents Technology Toolbox's Active Directory forests through read-only PowerShell discovery and interviews. Technical infrastructure details are intended for public sharing. Do not add passwords, credentials, secrets, or unredacted personal data.

## Forests

Phase 1 is being completed across all forests before Phase 2 begins. Forests are listed in the agreed discovery order.

| Forest root NetBIOS name | Forest root DNS domain | Phase 1 status | Documentation |
| --- | --- | --- | --- |
| TECHTOOLBOX | corp.technologytoolbox.com | Complete (2026-12-07) | [[TECHTOOLBOX]] |
| FABRIKAM | corp.fabrikam.com | Complete (2026-12-07) | [[FABRIKAM]] |
| EXTRANET | extranet.technologytoolbox.com | Complete (2026-12-07) | [[EXTRANET]] |
| CONTOSO | corp.contoso.com | Complete (2026-12-07) | [[CONTOSO]] |

## Runbooks

Runbooks use sequential `RB-AD-###` identifiers followed by the phase and discovery topic.

| Phase | Runbook |
| --- | --- |
| 1. Forest topology and creation date | [[RB-AD-001 - Phase-1 (forest topology discovery)]] |
| 2. Sites, subnets, and domain controllers | [[RB-AD-002 - Phase-2 (sites, subnets, and domain controllers)]] |
| 3. DNS | [[RB-AD-003 - Phase-3 (DNS)]] |

## Discovery workflow

- Each phase is run for every forest in the order above before discovery advances to the next phase.
- This phase order does not require copying information between runbooks: each runbook must collect its required inputs during its own phase and must not require operators to copy values from earlier-phase notes into commands.
- Earlier-phase findings may provide context or a cross-check.
- If a needed value cannot be verified during the current phase, record it as unknown and mark affected coverage incomplete.
- The corresponding forest page records reviewed findings; the reusable PowerShell runbook records the read-only queries used to collect them.
- Raw command output is not automatically added to this public repository.

## Terminology

Use `domain controller` (plural `domain controllers`) or `DC` (plural `DCs`). Do not use `controller` or `controllers` as shorthand for a domain controller.

## Trust enum documentation values

When documenting trust relationships, use these human-friendly labels instead of the returned enum values:

| Source property | Enum value      | Documentation value                     |
| --------------- | --------------- | --------------------------------------- |
| `TrustType`     | `Uplevel`       | Windows domain running Active Directory |
| `Direction`     | `Inbound`       | Incoming                                |
| `Direction`     | `Outbound`      | Outgoing                                |
| `Direction`     | `Bidirectional` | Bidirectional                           |

## NETLOGON path wrapping

In Markdown tables with at least three columns, when a domain controller's NETLOGON path begins with the corresponding SYSVOL path (case-insensitive), insert one literal space immediately after the complete SYSVOL path portion.

If the table has no other blockquote notes, add the following as a single sentence under a blockquoted `**Note:**` heading. If the table already has blockquote notes, combine them under one heading as a bulleted list and add the NETLOGON note as the last item, converting existing standalone notes to bullets as needed:

> **Note:**
>
> The space in the NETLOGON path (after the SYSVOL path) is for line wrapping only. Remove it before using a NETLOGON path.
