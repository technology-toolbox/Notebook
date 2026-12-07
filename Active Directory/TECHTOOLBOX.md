---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-07T06:36:49-07:00
---

## Forest profile

| Property                 | Value                         |
| ------------------------ | ----------------------------- |
| Forest root NetBIOS name | `TECHTOOLBOX`                 |
| Forest root DNS domain   | `corp.technologytoolbox.com`  |
| Discovery status         | Phase 1 complete (2026-12-07) |

## Phase 1: Forest topology and creation date

Collected on 2026-12-07 using [[RB-AD-001 - Phase-1 (forest topology discovery)]]. The read-only queries completed without reported errors. Findings below are based on the operator-provided output reviewed in this session; no raw command output is retained.

### Forest creation date

The root domain object (`DC=corp,DC=technologytoolbox,DC=com`, class `domainDNS`) returned `whenCreated` as `8/16/2006 7:18:57 AM`. The output did not specify a time zone. This is evidence from the root domain object's creation timestamp, not a dedicated forest-creation timestamp. Confidence is high that this is the value returned by the query, but low that it represents the exact forest creation time; no corroborating source was provided.

### Forest and domains

The forest name and root domain are `corp.technologytoolbox.com`; forest mode is `Windows2012Forest`. The forest contains one domain:

| Domain | NetBIOS name | Parent domain | Domain mode | Distinguished name |
| --- | --- | --- | --- | --- |
| `corp.technologytoolbox.com` | `TECHTOOLBOX` | None (root domain) | `Windows2016Domain` | `DC=corp,DC=technologytoolbox,DC=com` |

The forest site list contains `Technology-Toolbox-HQ`. The listed global catalogs are `TT-DC12.corp.technologytoolbox.com` and `TT-DC13.corp.technologytoolbox.com`. The schema master and domain naming master are both `TT-DC12.corp.technologytoolbox.com`. The PDC emulator, RID master, and infrastructure master for the domain are also `TT-DC12.corp.technologytoolbox.com`.

### Trusts

The query of `corp.technologytoolbox.com` returned a trust with source `DC=corp,DC=technologytoolbox,DC=com` and target `extranet.technologytoolbox.com`. Reported properties: direction `Inbound`, type `Uplevel`, `ForestTransitive` false, `IntraForest` false, `IsTreeParent` false, `IsTreeRoot` false, `SelectiveAuthentication` false, `SIDFilteringForestAware` false, and `SIDFilteringQuarantined` false. These are the returned values; no further trust behavior was inferred.

### Schema

The schema object is `CN=Schema,CN=Configuration,DC=corp,DC=technologytoolbox,DC=com` (class `dMD`) and its `objectVersion` is `88`.

### Sites

The site query returned `Technology-Toolbox-HQ`; no description was returned.

### Domain controllers

The query returned two domain controllers, both in `Technology-Toolbox-HQ`, both global catalogs, and neither read-only. Both report `Windows Server 2022 Standard`.

| Host                                 | Domain                       |
| ------------------------------------ | ---------------------------- |
| `TT-DC12.corp.technologytoolbox.com` | `corp.technologytoolbox.com` |
| `TT-DC13.corp.technologytoolbox.com` | `corp.technologytoolbox.com` |

### Certificate authorities

The AD configuration partition contains one returned enrollment-service registration: `Technology Toolbox Issuing Certificate Authority 01`, host `CIPHER01.corp.technologytoolbox.com`, distinguished name `CN=Technology Toolbox Issuing Certificate Authority 01,CN=Enrollment Services,CN=Public Key Services,CN=Services,CN=Configuration,DC=corp,DC=technologytoolbox,DC=com`. This is a directory-registration inventory only; it does not establish that the service is running or that standalone/unpublished CAs do not exist.

### Machine account quotas

The domain's `ms-DS-MachineAccountQuota` value is `20`.

### Collection provenance and status

- Collection started: `2026-12-07T06:33:00.820-07:00`.
- Executing account: `TECHTOOLBOX\jjameson-admin`.
- Collection workstation: `TT-ADMIN05.corp.technologytoolbox.com`.
- Runbook: `RB-AD-001`, Phase 1 forest topology discovery.
- Required queries: completed for this forest without reported errors.
- Phase status: complete for TECHTOOLBOX. Do not begin Phase 2 until Phase 1 is complete for all four forests.
