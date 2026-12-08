---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-08T15:12:43-07:00
---

## Forest profile

| Property                 | Value                   |
| ------------------------ | ----------------------- |
| Forest root NetBIOS name | FABRIKAM                |
| Forest root DNS domain   | corp.fabrikam.com       |
| Forest functional level  | Windows Server 2008 R2  |
| Discovery status         | Phases 1 and 2 complete |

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

FABRIKAM has one trust relationship:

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
| FAB-DC09 | Fabrikam-HQ | Yes | No | Windows Server 2022 Standard |
| FAB-DC10 | Fabrikam-HQ | Yes | No | Windows Server 2022 Standard |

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

## Phase 2: Sites, subnets, replication topology, and DC details

### Inter-site transports

| Transport | Reported `options` | Ignore schedules | Bridge all site links |
| --- | --- | --- | --- |
| IP | `null` | No (`0x1` not set) | Enabled (`0x2` not set) |
| SMTP | 1 | Yes (`0x1` set) | Enabled (`0x2` not set) |

Transport `options` is a bit field. For IP and SMTP, bit `0x1` means ignore site link schedules and bit `0x2` means explicit site link bridges are required for transitive connectivity.

#### Site links using SMTP transport

(none)

#### Site links using IP transport

| Site link | Sites | Cost | Replication interval | Schedule | Reported `options` |
| --- | --- | --- | --- | --- | --- |
| DEFAULTIPSITELINK | Azure-West-US, Fabrikam-HQ | 100 | 180 minutes | Schedule attribute absent; default availability is 24x7 | `null` |

The bridge query returned no explicit site link bridges.

### Site: Azure-West-US

| Property                                           | Value   |
| -------------------------------------------------- | ------- |
| Description                                        | (blank) |
| Location                                           | (blank) |
| Automatic Inter-Site Topology Enabled              | (blank) |
| Windows Server 2003 KCC Site Link Bridging Enabled | (blank) |

| Subnet       | Description | Location |
| ------------ | ----------- | -------- |
| 10.71.0.0/16 | (blank)     | (blank)  |

#### NTDS Site Settings

| Site          | Inter-site topology generator | Reported `options` |
| ------------- | ----------------------------- | ------------------ |
| Azure-West-US | (unknown)                     | `null`             |

The Azure-West-US value for `interSiteTopologyGenerator` distinguished name was not returned and is not inferred.

### Site: Fabrikam-HQ

| Property                                           | Value   |
| -------------------------------------------------- | ------- |
| Description                                        | (blank) |
| Location                                           | (blank) |
| Automatic Inter-Site Topology Enabled              | (blank) |
| Windows Server 2003 KCC Site Link Bridging Enabled | (blank) |

| Subnet       | Description | Location |
| ------------ | ----------- | -------- |
| 10.0.40.0/24 | (blank)     | (blank)  |
| 10.1.20.0/24 | (blank)     | (blank)  |

#### NTDS Site Settings

| Site        | ISTG server | Reported `options` |
| ----------- | ----------- | ------------------ |
| Fabrikam-HQ | FAB-DC09    | `null`             |

| Server object | Preferred bridgehead transports | Reported `options` |
| ------------- | ------------------------------- | ------------------ |
| FAB-DC09      | Empty                           | `null`             |
| FAB-DC10      | Empty                           | `null`             |

### Replication connections

| Connection | Source | Destination | KCC-generated | Enabled | Schedule |
| --- | --- | --- | --- | --- | --- |
| (automatically generated) | FAB-DC10 | FAB-DC09 | Yes | Yes | 00:00-00:15 UTC at the start of every hour, every day |
| (automatically generated) | FAB-DC09 | FAB-DC10 | Yes | Yes | 00:00-00:15 UTC at the start of every hour, every day |

### Domain controller configuration

| Property | FAB-DC09 | FAB-DC10 |
| --- | --- | --- |
| Operating System | Windows Server 2022 Standard | Windows Server 2022 Standard |
| Operating system version | 10.0 (20348) | 10.0 (20348) |
| Computer object | CN=FAB-DC09,OU=Domain Controllers,DC=corp,DC=fabrikam,DC=com | CN=FAB-DC10,OU=Domain Controllers,DC=corp,DC=fabrikam,DC=com |
| AD DS database | D:\Windows\NTDS\ntds.dit | D:\Windows\NTDS\ntds.dit |
| AD DS log directory | D:\Windows\NTDS | D:\Windows\NTDS |
| SYSVOL path | D:\Windows\SYSVOL\sysvol | D:\Windows\SYSVOL\sysvol |
| NETLOGON path | D:\Windows\SYSVOL\sysvol\corp.fabrikam.com\SCRIPTS | D:\Windows\SYSVOL\sysvol\corp.fabrikam.com\SCRIPTS |

| Domain controller | Windows Time type | Configured peers | AnnounceFlags | NtpServer provider | VMICTimeProvider |
| --- | --- | --- | --- | --- | --- |
| FAB-DC09 | NTP | ntp.extranet.technologytoolbox.com,0x1; time.windows.com,0x1 | 5 | Enabled | Enabled |
| FAB-DC10 | NT5DS | (none) | 10 | Enabled | Enabled |

These are reported configuration values, not evidence of time synchronization or replication health.

### Collection and verification

- **Collection timestamp recorded at start:** `2026-12-08T15:09:37-07:00`
- **Runbook used for collection:** [[RB-AD-002 - Phase-2 (sites, subnets, and domain controllers)|RB-AD-002]], revision `6633004`
- **Executing account:** `FABRIKAM\jjameson-admin`
- **Collection workstation:** `FAB-DC09.corp.fabrikam.com`
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors. The domain controller configuration query ran locally on FAB-DC09 and remotely on FAB-DC10; both succeeded.
- **Caveat:** Site properties and some `options` and protocol properties were blank where noted above; no values were inferred. The Azure-West-US ISTG was not returned and remains unknown.

### References

- [MS-ADTS: IP Transport Container](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/66db6a63-52d2-4980-b87b-7b2d598dba81)
- [MS-ADTS: SMTP Transport Container](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/32d1d6f4-be5c-4275-93bb-b93e4c7a55d2)
- [Set-ADReplicationSiteLink](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adreplicationsitelink?view=windowsserver2025-ps)
- [ActiveDirectorySchedule.RawSchedule Property](https://learn.microsoft.com/en-us/dotnet/api/system.directoryservices.activedirectory.activedirectoryschedule.rawschedule?view=net-8.0)
