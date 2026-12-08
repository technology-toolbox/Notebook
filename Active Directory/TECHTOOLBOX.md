---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-08T08:21:06-07:00
---

## Forest profile

| Property                 | Value                      |
| ------------------------ | -------------------------- |
| Forest root NetBIOS name | TECHTOOLBOX                |
| Forest root DNS domain   | corp.technologytoolbox.com |
| Forest functional level  | Windows Server 2012        |
| Discovery status         | Phases 1 and 2 complete    |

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

- **Collection timestamp recorded at start:** `2026-12-07T06:33:00-07:00`
- **Runbook:** [[RB-AD-001 - Phase-1 (forest topology discovery)|RB-AD-001]], revision `5b7902b`
- **Executing account:** `TECHTOOLBOX\jjameson-admin`.
- **Collection workstation:** `TT-ADMIN05.corp.technologytoolbox.com`.
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors

## Phase 2: Sites, subnets, replication topology, and DC details

### Sites and subnet assignments

The site query returned one site. Its description, location, `AutomaticInterSiteTopologyGenerationEnabled`, and `WindowsServer2003KCCSiteLinkBridgingEnabled` values were blank in the output.

| Site | Description | Location |
| --- | --- | --- |
| Technology-Toolbox-HQ | Not reported | Not reported |

All returned subnets are assigned to `Technology-Toolbox-HQ`. Their descriptions and locations were blank in the output.

| Subnet | Assigned site |
| --- | --- |
| `10.1.15.0/24` | Technology-Toolbox-HQ |
| `10.1.30.0/24` | Technology-Toolbox-HQ |
| `192.168.10.0/24` | Technology-Toolbox-HQ |
| `2603:300b:802:89e0::/64` | Technology-Toolbox-HQ |
| `2603:300b:802:89e1::/64` | Technology-Toolbox-HQ |

### Transports, site links, and bridges

Transport `options` is a bit field. For IP and SMTP, bit `0x1` means ignore site-link schedules; bit `0x2` means explicit site-link bridges are required for transitive connectivity. Because bit `0x2` is absent for both returned transports, **Bridge all site links** is enabled for both.

| Transport | Reported `options` | Ignore schedules (`0x1`) | Bridge all site links (`0x2` absent) |
| --- | --- | --- | --- |
| IP | Blank; initial value is `0x0` | No | Enabled |
| SMTP | `1` (`0x1`) | Yes | Enabled |

No site link using SMTP was returned. One IP site link was returned:

| Site link | Sites included | Cost | Interval | Schedule | Transport |
| --- | --- | --- | --- | --- | --- |
| DEFAULTIPSITELINK | Technology-Toolbox-HQ | 100 | 180 minutes | Schedule attribute absent; default availability is 24/7 | IP |

The site-link schedule attribute was queried directly and was absent. The Active Directory cmdlet documentation defines the default site-link availability as 24 hours a day, 7 days a week. The site-link `options` value was blank in the output and is not interpreted here.

The site-link bridge query succeeded and returned no explicit bridge objects. This does not mean automatic bridging is disabled; the transport options show **Bridge all site links** enabled.

### NTDS Site Settings and server objects

The `Technology-Toolbox-HQ` NTDS Site Settings object reported the following ISTG:

`CN=NTDS Settings,CN=TT-DC13,CN=Servers,CN=Technology-Toolbox-HQ,CN=Sites,CN=Configuration,DC=corp,DC=technologytoolbox,DC=com`

Its `options` value was blank in the output.

| Server object | Referenced computer object | Preferred bridgehead transports |
| --- | --- | --- |
| TT-DC12 | `CN=TT-DC12,OU=Domain Controllers,DC=corp,DC=technologytoolbox,DC=com` | Empty |
| TT-DC13 | `CN=TT-DC13,OU=Domain Controllers,DC=corp,DC=technologytoolbox,DC=com` | Empty |

The `options` values for both server objects were blank in the output.

### Domain controller computer objects

| Computer object | Operating system | Version |
| --- | --- | --- |
| `CN=TT-DC12,OU=Domain Controllers,DC=corp,DC=technologytoolbox,DC=com` | Windows Server 2022 Standard | `10.0 (20348)` |
| `CN=TT-DC13,OU=Domain Controllers,DC=corp,DC=technologytoolbox,DC=com` | Windows Server 2022 Standard | `10.0 (20348)` |

### Replication connections

Both returned connection objects were reported as automatically generated. Each has one configured 15-minute interval at the start of every hour, every day, in UTC. The `EnabledConnection` value was blank in the output and is not interpreted.

| Connection | Replicates from | Replicates to | KCC-generated | Schedule |
| --- | --- | --- | --- | --- |
| `4db91502-9942-445f-bc88-5697a0047f4a` | TT-DC13 | TT-DC12 | Yes | Daily, 00:00-00:15, 01:00-01:15, and so on hourly through 23:00-23:15 UTC |
| `ae9875ce-8d0e-4dcd-9747-ff6b716c3db7` | TT-DC12 | TT-DC13 | Yes | Daily, 00:00-00:15, 01:00-01:15, and so on hourly through 23:00-23:15 UTC |

These are configured connection objects and schedules; they do not establish that replication is succeeding.

### Domain controller configuration

| Controller | AD DS database | AD DS log directory | SYSVOL path | NETLOGON path |
| --- | --- | --- | --- | --- |
| TT-DC12 | `D:\Windows\NTDS\ntds.dit` | `D:\Windows\NTDS` | `D:\Windows\SYSVOL\sysvol` | `D:\Windows\SYSVOL\sysvol\corp.technologytoolbox.com\SCRIPTS` |
| TT-DC13 | `D:\Windows\NTDS\ntds.dit` | `D:\Windows\NTDS` | `D:\Windows\SYSVOL\sysvol` | `D:\Windows\SYSVOL\sysvol\corp.technologytoolbox.com\SCRIPTS` |

| Controller | Windows Time type | Configured peers returned | AnnounceFlags | Provider configuration |
| --- | --- | --- | --- | --- |
| TT-DC12 | `NTP` | `ntp.extranet.technologytoolbox.com,0x1`; `time.windows.com,0x1` | `5` | NtpClient enabled (`1`), input provider (`1`); NtpServer enabled (`1`), input provider (`0`); VMICTimeProvider enabled (`1`), input provider (`1`) |
| TT-DC13 | `NT5DS` | Not returned | `10` | NtpClient enabled (`1`), input provider (`1`); NtpServer enabled (`1`), input provider (`0`); VMICTimeProvider enabled (`1`), input provider (`1`) |

These are reported configuration values, not evidence of time synchronization or replication health.

### Collection and verification

- **Collection timestamp recorded at start:** `2026-12-08T08:09:04-07:00`
- **Runbook used for collection:** [[RB-AD-002 - Phase-2 (sites, subnets, and domain controllers)|RB-AD-002]], revision `98e561d`
- **Executing account:** `TECHTOOLBOX\jjameson-admin`
- **Collection workstation:** `TT-ADMIN05.corp.technologytoolbox.com`
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors
- **Caveat:** `EnabledConnection` and some site/server option properties were blank in the returned output; no values were inferred.

### References

- [MS-ADTS: IP Transport Container](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/66db6a63-52d2-4980-b87b-7b2d598dba81)
- [MS-ADTS: SMTP Transport Container](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/32d1d6f4-be5c-4275-93bb-b93e4c7a55d2)
- [Set-ADReplicationSiteLink](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adreplicationsitelink?view=windowsserver2025-ps)
- [ActiveDirectorySchedule.RawSchedule Property](https://learn.microsoft.com/en-us/dotnet/api/system.directoryservices.activedirectory.activedirectoryschedule.rawschedule?view=net-8.0)
