---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-07T15:19:13-07:00
---

## Forest profile

| Property                 | Value                  |
| ------------------------ | ---------------------- |
| Forest root NetBIOS name | FABRIKAM               |
| Forest root DNS domain   | corp.fabrikam.com      |
| Forest functional level  | Windows Server 2008 R2 |
| Discovery status         | Phase 1 complete       |

## Phase 1: Forest topology and creation date

### Forest creation date

- **Evidence:** The root domain object (`DC=corp,DC=fabrikam,DC=com`) reports `whenCreated` as `5/9/2013 5:32:16 PM`. The output did not specify a time zone.
- **Interpretation:** This is the best-supported available proxy for the forest creation date; `whenCreated` is not a dedicated forest-creation timestamp.
- **Confidence:** The attribute value was collected, but its interpretation as the forest creation date has not been independently corroborated.

### Forest domains

The forest contains one domain:

| Domain            | NetBIOS name | Parent domain      | Domain mode         |
| ----------------- | ------------ | ------------------ | ------------------- |
| corp.fabrikam.com | FABRIKAM     | None (root domain) | Windows Server 2016 |

Flexible Single Master Operations (FSMO) roles:

| Scope    | FSMO role             | Holder   |
| -------- | --------------------- | -------- |
| Forest   | Schema master         | FAB-DC09 |
| Forest   | Domain naming master  | FAB-DC09 |
| FABRIKAM | PDC emulator          | FAB-DC09 |
| FABRIKAM | RID master            | FAB-DC09 |
| FABRIKAM | Infrastructure master | FAB-DC09 |

### Trusts

Trust relationships for FABRIKAM domain:

| Property                   | Value                                   |
| -------------------------- | --------------------------------------- |
| This domain                | corp.fabrikam.com                       |
| Other domain               | extranet.technologytoolbox.com          |
| Trust type                 | Windows domain running Active Directory |
| Direction                  | Incoming                                |
| Forest transitive          | No                                      |
| Intra-forest               | No                                      |
| Selective authentication   | No                                      |
| Forest-aware SID filtering | No                                      |
| Quarantine enabled         | No                                      |

### Schema

| Property | Value |
| --- | --- |
| Schema version | Windows Server 2019/2022 [(88)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/find-active-directory-schema?tabs=gui#mapping-the-objectversion-attribute) |
| Schema naming context | CN=Schema,CN=Configuration,DC=corp,DC=fabrikam,DC=com |

### Sites

| Site          | Description   |
| ------------- | ------------- |
| Azure-West-US | None reported |
| Fabrikam-HQ   | None reported |

### Domain controllers

FABRIKAM domain controllers:

| Host | Site | Global catalog | Read-only | Operating system |
| --- | --- | --- | --- | --- |
| FAB-DC09.corp.fabrikam.com | Fabrikam-HQ | Yes | No | Windows Server 2022 Standard |
| FAB-DC10.corp.fabrikam.com | Fabrikam-HQ | Yes | No | Windows Server 2022 Standard |

### Certificate authorities

The AD configuration partition query returned no enrollment-service registration objects. This is a directory-registration inventory only; it does not establish that no certificate authorities exist, and it does not discover standalone or unpublished CAs.

### Machine account quotas

| Domain   | Machine account quota |
| -------- | --------------------- |
| FABRIKAM | 10                    |

### Collection and verification

- **Collection timestamp recorded at start:** `2026-12-07T15:04:47-07:00`
- **Runbook:** [[RB-AD-001 - Phase-1 (forest topology discovery)|RB-AD-001]], revision `5b9f956`
- **Executing account:** `FABRIKAM\jjameson-admin`.
- **Collection workstation:** `FAB-DC09.corp.fabrikam.com`.
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors; the certificate-authority query returned no enrollment-service objects.
