---
created: 2026-12-04T11:16:24-07:00
modified: 2026-12-15T06:33:11-07:00
---

## Introduction

This section documents Technology Toolbox's Active Directory forests through read-only PowerShell discovery and interviews. Technical infrastructure details are intended for public sharing. Do not add passwords, credentials, secrets, or unredacted personal data.

## Forests

Discovery status is evaluated and updated independently for each forest. When a forest's reviewed note meets the current runbook's validation criteria and no required query remains failed or unrun, update its status here and in its forest profile to the latest completed phase, even if other forests are still working on that phase. Phase-wide progression is separate: do not begin the next phase until all four forest notes meet the current phase's validation criteria.

Forests are listed in the agreed discovery order.

| Forest root NetBIOS name | Forest root DNS domain | Discovery status | Documentation |
| --- | --- | --- | --- |
| TECHTOOLBOX | corp.technologytoolbox.com | Phase 3 complete | [[TECHTOOLBOX]] |
| FABRIKAM | corp.fabrikam.com | Phase 2 complete | [[FABRIKAM]] |
| EXTRANET | extranet.technologytoolbox.com | Phase 2 complete | [[EXTRANET]] |
| CONTOSO | corp.contoso.com | Phase 2 complete | [[CONTOSO]] |

## Runbooks

Runbooks use sequential `RB-AD-###` identifiers followed by the phase and discovery topic.

| Phase | Runbook |
| --- | --- |
| 1. Forest topology and creation date | [[RB-AD-001 - Phase-1 (forest topology discovery)]] |
| 2. Sites, subnets, and domain controllers | [[RB-AD-002 - Phase-2 (sites, subnets, and domain controllers)]] |
| 3. DNS | [[RB-AD-003 - Phase-3 (DNS)]] |

## Discovery workflow

- Complete each phase for every forest in the order above before discovery advances to the next phase. Update a forest's completion status as soon as its own reviewed note meets that phase's validation criteria; another forest's unfinished work does not delay the status update.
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
