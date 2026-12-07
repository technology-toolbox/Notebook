---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-07T14:20:12-07:00
---

## Forest profile

| Property                 | Value                      |
| ------------------------ | -------------------------- |
| Forest root NetBIOS name | TECHTOOLBOX                |
| Forest root DNS domain   | corp.technologytoolbox.com |
| Forest functional level  | Windows Server 2012        |
| Discovery status         | Phase 1 complete           |

## Phase 1: Forest topology and creation date

### Forest creation date

- **Evidence:** The root domain object (`DC=corp,DC=technologytoolbox,DC=com`) reports `whenCreated` as `8/16/2006 7:18:57 AM`. The output did not specify a time zone.
- **Interpretation:** This is the best-supported available proxy for the forest creation date; `whenCreated` is not a dedicated forest-creation timestamp.
- **Confidence:** High, based on the forest creator's firsthand statement that they created the forest in 2006 and are highly confident this timestamp is the actual creation date.
- **Caveat:** No independent corroborating source was available during this review. The exact forest-creation timestamp is therefore not independently established.

### Forest domains

The forest contains one domain:

| Domain | NetBIOS name | Parent domain | Domain mode |
| --- | --- | --- | --- |
| corp.technologytoolbox.com | TECHTOOLBOX | None (root domain) | Windows Server 2016 |

Flexible Single Master Operations (FSMO) roles:

| Scope       | FSMO role             | Holder  |
| ----------- | --------------------- | ------- |
| Forest      | Schema master         | TT-DC12 |
| Forest      | Domain naming master  | TT-DC12 |
| TECHTOOLBOX | PDC emulator          | TT-DC12 |
| TECHTOOLBOX | RID master            | TT-DC12 |
| TECHTOOLBOX | Infrastructure master | TT-DC12 |

### Trusts

Trust relationships for TECHTOOLBOX domain:

| Property                   | Value                                   |
| -------------------------- | --------------------------------------- |
| This domain                | corp.technologytoolbox.com              |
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
| Schema naming context | CN=Schema,CN=Configuration,DC=corp,DC=technologytoolbox,DC=com |

### Sites

| Site                  | Description   |
| --------------------- | ------------- |
| Technology-Toolbox-HQ | None reported |

### Domain controllers

TECHTOOLBOX domain controllers:

| Host | Site | Global catalog | Read-only | Operating system |
| --- | --- | --- | --- | --- |
| TT-DC12 | Technology-Toolbox-HQ | Yes | No | Windows Server 2022 Standard |
| TT-DC13 | Technology-Toolbox-HQ | Yes | No | Windows Server 2022 Standard |

### Certificate authorities

The AD configuration partition contains one returned enrollment-service registration:

| Property | Value |
| --- | --- |
| Host | CIPHER01.corp.technologytoolbox.com |
| Common name | Technology Toolbox Issuing Certificate Authority 01 |
| Distinguished name | CN=Technology Toolbox Issuing Certificate Authority 01,CN=Enrollment Services,CN=Public Key Services,CN=Services,CN=Configuration,DC=corp,DC=technologytoolbox,DC=com |

This is a directory registration inventory only. It does not establish that the service is running or that standalone/unpublished CAs do not exist.

### Machine account quotas

| Domain      | Machine account quota |
| ----------- | --------------------- |
| TECHTOOLBOX | 20                    |

### Collection and verification

- **Collection timestamp recorded at start:** `2026-12-07T06:33:00.820-07:00`
- **Runbook:** [[RB-AD-001 - Phase-1 (forest topology discovery)|RB-AD-001]], revision `5b7902b`
- **Executing account:** `TECHTOOLBOX\jjameson-admin`.
- **Collection workstation:** `TT-ADMIN05.corp.technologytoolbox.com`.
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors
