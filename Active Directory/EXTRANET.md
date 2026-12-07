---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-07T16:02:26-07:00
---

## Forest profile

| Property                 | Value                             |
| ------------------------ | --------------------------------- |
| Forest root NetBIOS name | EXTRANET                          |
| Forest root DNS domain   | extranet.technologytoolbox.com   |
| Forest functional level  | Windows Server 2008 R2            |
| Discovery status         | Phase 1 complete                  |

## Phase 1: Forest topology and creation date

### Forest creation date

- **Evidence:** The root domain object (`DC=extranet,DC=technologytoolbox,DC=com`) reports `whenCreated` as `10/13/2013 7:57:50 AM`. The output did not specify a time zone.
- **Interpretation:** This is the best-supported available proxy for the forest creation date; `whenCreated` is not a dedicated forest-creation timestamp.
- **Confidence:** The attribute value was collected, but its interpretation as the forest creation date has not been independently corroborated.

### Forest domains

The forest contains one domain:

| Domain | NetBIOS name | Parent domain | Domain mode |
| --- | --- | --- | --- |
| extranet.technologytoolbox.com | EXTRANET | None (root domain) | Windows Server 2016 |

Flexible Single Master Operations (FSMO) roles:

| Scope | FSMO role | Holder |
| --- | --- | --- |
| Forest | Schema master | EXT-DC12 |
| Forest | Domain naming master | EXT-DC12 |
| EXTRANET | PDC emulator | EXT-DC12 |
| EXTRANET | RID master | EXT-DC12 |
| EXTRANET | Infrastructure master | EXT-DC12 |

### Trusts

EXTRANET has two trust relationships:

| Property | Value |
| --- | --- |
| This domain | extranet.technologytoolbox.com |
| Other domain | corp.fabrikam.com |
| Trust type | Windows domain running Active Directory |
| Direction | Outgoing |
| Forest transitive | No |
| Intra-forest | No |
| Selective authentication | No |
| Forest-aware SID filtering | No |
| Quarantine enabled | Yes |

| Property | Value |
| --- | --- |
| This domain | extranet.technologytoolbox.com |
| Other domain | corp.technologytoolbox.com |
| Trust type | Windows domain running Active Directory |
| Direction | Outgoing |
| Forest transitive | No |
| Intra-forest | No |
| Selective authentication | No |
| Forest-aware SID filtering | No |
| Quarantine enabled | Yes |

### Schema

| Property | Value |
| --- | --- |
| Schema version | Windows Server 2019/2022 [(88)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/find-active-directory-schema?tabs=gui#mapping-the-objectversion-attribute) |
| Schema naming context | CN=Schema,CN=Configuration,DC=extranet,DC=technologytoolbox,DC=com |

### Sites

| Site | Description |
| --- | --- |
| Azure-West-US | None reported |
| Technology-Toolbox-Extranet | None reported |

### Domain controllers

EXTRANET domain controllers:

| Host | Site | Global catalog | Read-only | Operating system |
| --- | --- | --- | --- | --- |
| EXT-DC12 | Technology-Toolbox-Extranet | Yes | No | Windows Server 2022 Standard |
| EXT-DC13 | Technology-Toolbox-Extranet | Yes | No | Windows Server 2022 Standard |

### Certificate authorities

The AD configuration partition query returned no enrollment-service registration objects. This is a directory-registration inventory only; it does not establish that no certificate authorities exist, and it does not discover standalone or unpublished CAs.

### Machine account quotas

| Domain | Machine account quota |
| --- | --- |
| EXTRANET | 10 |

### Collection and verification

- **Collection timestamp recorded at start:** `2026-12-07T15:59:19-07:00`
- **Runbook:** [[RB-AD-001 - Phase-1 (forest topology discovery)|RB-AD-001]], revision `1272087`
- **Executing account:** `EXTRANET\jjameson-admin`.
- **Collection workstation:** `EXT-DC12.extranet.technologytoolbox.com`.
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors; the certificate-authority query returned no enrollment-service objects.
