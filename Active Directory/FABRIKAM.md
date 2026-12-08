---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-08T14:48:05-07:00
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

### Inter-Site Transports

| Transport | Reported `options` | Ignore schedules (`0x1`) | Bridge all site links (`0x2` absent) |
| --- | --- | --- | --- |
| IP | (blank) | No | Enabled |
| SMTP | `1` (`0x1`) | Yes | Enabled |

Transport `options` is a bit field. For IP and SMTP, bit `0x1` means ignore site link schedules and bit `0x2` means explicit site link bridges are required for transitive connectivity. The IP transport's `options` value was blank in the query output; `0x0` is its protocol-defined initial value, not a value returned by the query. The SMTP transport returned `1` (`0x1`). Based on the protocol-defined initial value for IP and the returned SMTP value, bit `0x2` is absent for both transports, so **Bridge all site links** is enabled for both.

#### Site links using SMTP transport

(none)

#### Site links using IP transport

| Site link | Sites included | Cost | Interval | Schedule | Transport |
| --- | --- | --- | --- | --- | --- |
| DEFAULTIPSITELINK | Azure-West-US, Fabrikam-HQ | 100 | 180 minutes | Schedule attribute absent; default availability is 24x7 | IP |

The link's `InterSiteTransportProtocol` property and `options` value were blank in the output. Its distinguished name places it under the `CN=IP` transport container. No site links using SMTP transport were returned. The site link schedule attribute was queried directly and was absent; the documented default availability is 24 hours a day, 7 days a week.

The site link bridge query succeeded and returned no explicit bridge objects. This does not mean automatic bridging is disabled. The transport options indicate **Bridge all site links** is enabled.

### Site: Azure-West-US

| Property                                           | Value   |
| -------------------------------------------------- | ------- |
| Description                                        | (blank) |
| Location                                           | (blank) |
| Automatic Inter-Site Topology Enabled              | (blank) |
| Windows Server 2003 KCC Site Link Bridging Enabled | (blank) |

| Subnet         | Description | Location |
| -------------- | ----------- | -------- |
| `10.71.0.0/16` | (blank)     | (blank)  |

#### NTDS Site Settings

| Site          | ISTG server | Reported `options` |
| ------------- | ----------- | ------------------ |
| Azure-West-US | (unknown)   | (blank)            |

The Azure-West-US value for `interSiteTopologyGenerator` distinguished name was not returned and is not inferred.

### Site: Fabrikam-HQ

| Site | Description | Location | Automatic inter-site topology generation | Windows Server 2003 KCC site link bridging |
| --- | --- | --- | --- | --- |
| Fabrikam-HQ | (blank) | (blank) | (blank) | (blank) |

| Subnet         | Site        | Description | Location |
| -------------- | ----------- | ----------- | -------- |
| `10.0.40.0/24` | Fabrikam-HQ | (blank)     | (blank)  |
| `10.1.20.0/24` | Fabrikam-HQ | (blank)     | (blank)  |

#### NTDS Site Settings

| Site        | ISTG server | Reported `options` |
| ----------- | ----------- | ------------------ |
| Fabrikam-HQ | FAB-DC09    | (blank)            |

| Server object | Preferred bridgehead transports | Reported `options` |
| ------------- | ------------------------------- | ------------------ |
| FAB-DC09      | Empty                           | (blank)            |
| FAB-DC10      | Empty                           | (blank)            |

### Replication connections

Both returned connection objects were reported as automatically generated and enabled. Each has one configured 15-minute interval at the start of every hour, every day, in UTC.

| Connection | Replicates from | Replicates to | KCC-generated | Enabled | Schedule |
| --- | --- | --- | --- | --- | --- |
| `ecdd1cf2-8137-4314-8a98-d60a4fea4aa6` | FAB-DC10 | FAB-DC09 | Yes | Yes | Daily, 00:00-00:15, 01:00-01:15, and so on hourly through 23:00-23:15 UTC |
| `7d48ce99-a744-4658-83bc-f560702ece8a` | FAB-DC09 | FAB-DC10 | Yes | Yes | Daily, 00:00-00:15, 01:00-01:15, and so on hourly through 23:00-23:15 UTC |

### Domain controller configuration

| Property | FAB-DC09 | FAB-DC10 |
| --- | --- | --- |
| Operating System | Windows Server 2022 Standard | Windows Server 2022 Standard |
| Operating system version | 10.0 (20348) | 10.0 (20348) |
| Computer object | `CN=FAB-DC09,OU=Domain Controllers,DC=corp,DC=fabrikam,DC=com` | `CN=FAB-DC10,OU=Domain Controllers,DC=corp,DC=fabrikam,DC=com` |
| AD DS database | `D:\Windows\NTDS\ntds.dit` | `D:\Windows\NTDS\ntds.dit` |
| AD DS log directory | `D:\Windows\NTDS` | `D:\Windows\NTDS` |
| SYSVOL path | `D:\Windows\SYSVOL\sysvol` | `D:\Windows\SYSVOL\sysvol` |
| NETLOGON path | `D:\Windows\SYSVOL\sysvol\corp.fabrikam.com\SCRIPTS` | `D:\Windows\SYSVOL\sysvol\corp.fabrikam.com\SCRIPTS` |

| Controller | Windows Time type | Configured peers returned | AnnounceFlags | Provider configuration |
| --- | --- | --- | --- | --- |
| FAB-DC09 | `NTP` | `ntp.extranet.technologytoolbox.com,0x1`; `time.windows.com,0x1` | `5` | NtpClient enabled (`1`), input provider (`1`); NtpServer enabled (`1`), input provider (`0`); VMICTimeProvider enabled (`1`), input provider (`1`) |
| FAB-DC10 | `NT5DS` | None returned | `10` | NtpClient enabled (`1`), input provider (`1`); NtpServer enabled (`1`), input provider (`0`); VMICTimeProvider enabled (`1`), input provider (`1`) |

These are reported configuration values, not evidence of time synchronization or replication health.

### Collection and verification

- **Collection timestamp recorded at start:** `2026-12-08T13:34:34-07:00`
- **Runbook used for collection:** [[RB-AD-002 - Phase-2 (sites, subnets, and domain controllers)|RB-AD-002]], revision `d3df3d3`
- **Executing account:** `FABRIKAM\jjameson-admin`
- **Collection workstation:** `FAB-DC09.corp.fabrikam.com`
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest. The remote query to FAB-DC09 failed because its HTTP endpoint did not provide the requested WS-Management URL; the same read-only configuration queries were run locally on FAB-DC09 and succeeded. The remote query to FAB-DC10 succeeded.
- **Caveat:** Site properties and some `options` and protocol properties were blank where noted above; no values were inferred. The Azure-West-US ISTG was not returned and remains unknown.

### References

- [MS-ADTS: IP Transport Container](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/66db6a63-52d2-4980-b87b-7b2d598dba81)
- [MS-ADTS: SMTP Transport Container](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/32d1d6f4-be5c-4275-93bb-b93e4c7a55d2)
- [Set-ADReplicationSiteLink](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adreplicationsitelink?view=windowsserver2025-ps)
- [ActiveDirectorySchedule.RawSchedule Property](https://learn.microsoft.com/en-us/dotnet/api/system.directoryservices.activedirectory.activedirectoryschedule.rawschedule?view=net-8.0)
