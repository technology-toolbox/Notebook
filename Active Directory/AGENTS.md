---
created: 2026-12-04T11:16:24-07:00
modified: 2026-12-07T17:48:00-07:00
---

## Introduction

This section documents Technology Toolbox's Active Directory forests through read-only PowerShell discovery and interviews. Technical infrastructure details are intended for public sharing. Do not add passwords, credentials, secrets, or unredacted personal data.

## Forests

Phase 1 is being completed across all forests before Phase 2 begins. Forests are listed in the agreed discovery order.

| Forest root NetBIOS name | Forest root DNS domain | Phase 1 status | Documentation |
| --- | --- | --- | --- |
| `TECHTOOLBOX` | `corp.technologytoolbox.com` | Complete (2026-12-07) | [[TECHTOOLBOX]] |
| `FABRIKAM` | `corp.fabrikam.com` | Complete (2026-12-07) | [[FABRIKAM]] |
| `EXTRANET` | `extranet.technologytoolbox.com` | Complete (2026-12-07) | [[EXTRANET]] |
| `CONTOSO` | `corp.contoso.com` | Complete (2026-12-07) | [[CONTOSO]] |

## Runbooks

Runbooks use sequential `RB-AD-###` identifiers followed by the phase and discovery topic.

| Phase | Runbook |
| --- | --- |
| 1. Forest topology and creation date | [[RB-AD-001 - Phase-1 (forest topology discovery)]] |
| 2. Sites, subnets, and domain controllers | [[RB-AD-002 - Phase-2 (sites, subnets, and domain controllers)]] |

## Discovery workflow

Each phase is run for every forest in the order above before discovery advances to the next phase. The corresponding forest page records reviewed findings; the reusable PowerShell runbook records the read-only queries used to collect them. Raw command output is not automatically added to this public repository.
