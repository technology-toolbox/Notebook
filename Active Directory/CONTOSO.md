---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-07T16:09:58-07:00
---

## Forest profile

| Property                 | Value               |
| ------------------------ | ------------------- |
| Forest root NetBIOS name | CONTOSO               |
| Forest root DNS domain   | corp.contoso.com      |
| Forest functional level  | Windows Server 2012 R2 |
| Discovery status         | Phase 1 complete      |

## Phase 1: Forest topology and creation date

### Forest creation date

- **Evidence:** The root domain object (`DC=corp,DC=contoso,DC=com`) reports `whenCreated` as `12/6/2016 9:42:04 AM`. The output did not specify a time zone.
- **Interpretation:** This is the best-supported available proxy for the forest creation date; `whenCreated` is not a dedicated forest-creation timestamp.
- **Confidence:** The attribute value was collected, but its interpretation as the forest creation date has not been independently corroborated.

### Forest domains

The forest contains one domain:

| Domain | NetBIOS name | Parent domain | Domain mode |
| --- | --- | --- | --- |
| corp.contoso.com | CONTOSO | None (root domain) | Windows Server 2016 |

Flexible Single Master Operations (FSMO) roles:

| Scope | FSMO role | Holder |
| --- | --- | --- |
| Forest | Schema master | CON-DC07 |
| Forest | Domain naming master | CON-DC07 |
| CONTOSO | PDC emulator | CON-DC07 |
| CONTOSO | RID master | CON-DC07 |
| CONTOSO | Infrastructure master | CON-DC07 |

### Trusts

The `Get-ADTrust` query for `corp.contoso.com` returned no trust objects.

### Schema

| Property | Value |
| --- | --- |
| Schema version | Windows Server 2019/2022 [(88)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/find-active-directory-schema?tabs=gui#mapping-the-objectversion-attribute) |
| Schema naming context | CN=Schema,CN=Configuration,DC=corp,DC=contoso,DC=com |

### Sites

| Site | Description |
| --- | --- |
| Contoso-HQ | None reported |

### Domain controllers

CONTOSO domain controllers:

| Host | Site | Global catalog | Read-only | Operating system |
| --- | --- | --- | --- | --- |
| CON-DC07 | Contoso-HQ | Yes | No | Windows Server 2022 Standard |
| CON-DC08 | Contoso-HQ | Yes | No | Windows Server 2022 Standard |

### Certificate authorities

The AD configuration partition query returned no enrollment-service registration objects. This is a directory-registration inventory only; it does not establish that no certificate authorities exist, and it does not discover standalone or unpublished CAs.

### Machine account quotas

| Domain | Machine account quota |
| --- | --- |
| CONTOSO | 10 |

### Collection and verification

- **Collection timestamp recorded at start:** `2026-12-07T16:06:11-07:00`
- **Runbook:** [[RB-AD-001 - Phase-1 (forest topology discovery)|RB-AD-001]], revision `1272087`
- **Executing account:** `CONTOSO\aparks-admin`.
- **Collection workstation:** `CON-DC07.corp.contoso.com`.
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors; the trust query returned no trust objects and the certificate-authority query returned no enrollment-service objects.
