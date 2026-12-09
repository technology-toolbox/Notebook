---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-09T09:46:21-07:00
---

## Forest profile

| Property                 | Value                          |
| ------------------------ | ------------------------------ |
| Forest root NetBIOS name | EXTRANET                       |
| Forest root DNS domain   | extranet.technologytoolbox.com |
| Forest functional level  | Windows Server 2008 R2         |
| Discovery status         | Phase 2 complete               |

## Phase 1: Forest topology and creation date

### Forest creation date

- **Evidence:** The root domain object (`DC=extranet,DC=technologytoolbox,DC=com`) reports `whenCreated` as `10/13/2013 7:57:50 AM`. The output did not specify a time zone.
- **Interpretation:** This is the best-supported available proxy for the forest creation date; `whenCreated` is not a dedicated forest-creation timestamp.
- **Confidence:** The attribute value was collected, but its interpretation as the forest creation date has not been independently corroborated.

### Forest domains

The forest contains one domain:

| Domain | NetBIOS name | Parent domain | Domain mode |
| --- | --- | --- | --- |
| extranet.technologytoolbox.com | EXTRANET | (none - root domain) | Windows Server 2016 |

Flexible Single Master Operations (FSMO) roles:

| Scope    | FSMO role             | Holder   |
| -------- | --------------------- | -------- |
| Forest   | Schema master         | EXT-DC12 |
| Forest   | Domain naming master  | EXT-DC12 |
| EXTRANET | PDC emulator          | EXT-DC12 |
| EXTRANET | RID master            | EXT-DC12 |
| EXTRANET | Infrastructure master | EXT-DC12 |

### Trusts

EXTRANET has two trust relationships:

| Property                   | Value                                   |
| -------------------------- | --------------------------------------- |
| This domain                | extranet.technologytoolbox.com          |
| Other domain               | corp.fabrikam.com                       |
| Trust type                 | Windows domain running Active Directory |
| Direction                  | Outgoing                                |
| Forest transitive          | No                                      |
| Intra-forest               | No                                      |
| Selective authentication   | No                                      |
| Forest-aware SID filtering | No                                      |
| Quarantine enabled         | Yes                                     |

| Property                   | Value                                   |
| -------------------------- | --------------------------------------- |
| This domain                | extranet.technologytoolbox.com          |
| Other domain               | corp.technologytoolbox.com              |
| Trust type                 | Windows domain running Active Directory |
| Direction                  | Outgoing                                |
| Forest transitive          | No                                      |
| Intra-forest               | No                                      |
| Selective authentication   | No                                      |
| Forest-aware SID filtering | No                                      |
| Quarantine enabled         | Yes                                     |

### Schema

| Property | Value |
| --- | --- |
| Schema version | Windows Server 2019/2022 [(88)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/find-active-directory-schema?tabs=gui#mapping-the-objectversion-attribute) |
| Schema naming context | CN=Schema,CN=Configuration,DC=extranet,DC=technologytoolbox,DC=com |

### Sites

| Site                        | Description |
| --------------------------- | ----------- |
| Azure-West-US               | (blank)     |
| Technology-Toolbox-Extranet | (blank)     |

### Domain controllers

EXTRANET domain controllers:

| Host | Site | Global catalog | Read-only | Operating system |
| --- | --- | --- | --- | --- |
| EXT-DC12 | Technology-Toolbox-Extranet | Yes | No | Windows Server 2022 Standard |
| EXT-DC13 | Technology-Toolbox-Extranet | Yes | No | Windows Server 2022 Standard |

### Certificate authorities

The AD configuration partition query returned no enrollment-service registration objects. This is a directory-registration inventory only; it does not establish that no certificate authorities exist, and it does not discover standalone or unpublished CAs.

### Machine account quotas

| Domain   | Machine account quota |
| -------- | --------------------- |
| EXTRANET | 10                    |

### Phase 1 collection and verification

- **Collection timestamp recorded at start:** `2026-12-07T15:59:19-07:00`
- **Runbook:** [[RB-AD-001 - Phase-1 (forest topology discovery)|RB-AD-001]], revision `1272087`
- **Executing account:** `EXTRANET\jjameson-admin`.
- **Collection workstation:** `EXT-DC12.extranet.technologytoolbox.com`.
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors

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

| Site link | Sites in link | Cost | Replication interval | Schedule | Reported `options` |
| --- | --- | --- | --- | --- | --- |
| DEFAULTIPSITELINK | Azure-West-US, Technology-Toolbox-Extranet | 100 | 180 minutes | 24x7 | `null` |

The site link schedule attribute was blank, which indicates the default site link availability (24 hours a day, 7 days a week).

#### Site link bridges

(none)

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

| Inter-site topology generator | Reported `options` |
| --- | --- |
| DN identifies `EXT-DC07`, but includes deleted-object (`\0ADEL`) markers; current ISTG is unverified | `null` |

### Site: Technology-Toolbox-Extranet

| Property                                           | Value   |
| -------------------------------------------------- | ------- |
| Description                                        | (blank) |
| Location                                           | (blank) |
| Automatic Inter-Site Topology Enabled              | (blank) |
| Windows Server 2003 KCC Site Link Bridging Enabled | (blank) |

| Subnet       | Description | Location |
| ------------ | ----------- | -------- |
| 10.1.20.0/24 | (blank)     | (blank)  |

#### NTDS Site Settings

| Inter-Site Topology Generator server | Reported `options` |
| ------------------------------------ | ------------------ |
| EXT-DC12                             | `null`             |

| Server object | Preferred bridgehead transports | Reported `options` |
| ------------- | ------------------------------- | ------------------ |
| EXT-DC12      | (none)                          | `null`             |
| EXT-DC13      | (none)                          | `null`             |

### Replication connections

| Connection | Source | Destination | KCC-generated | Enabled | Schedule |
| --- | --- | --- | --- | --- | --- |
| (automatically generated) | EXT-DC13 | EXT-DC12 | Yes | Yes | 00:00-00:15 UTC at the start of every hour, every day |
| (automatically generated) | EXT-DC12 | EXT-DC13 | Yes | Yes | 00:00-00:15 UTC at the start of every hour, every day |

### Domain controller configuration

| Property | EXT-DC12 | EXT-DC13 |
| --- | --- | --- |
| Operating system | Windows Server 2022 Standard | Windows Server 2022 Standard |
| Operating system version | 10.0 (20348) | 10.0 (20348) |
| Computer object | CN=EXT-DC12, OU=Domain Controllers, DC=extranet, DC=technologytoolbox, DC=com | CN=EXT-DC13, OU=Domain Controllers, DC=extranet, DC=technologytoolbox, DC=com |
| AD DS database | D:\Windows\NTDS\ntds.dit | D:\Windows\NTDS\ntds.dit |
| AD DS log directory | D:\Windows\NTDS | D:\Windows\NTDS |
| SYSVOL path | D:\Windows\SYSVOL\sysvol | D:\Windows\SYSVOL\sysvol |
| NETLOGON path | D:\Windows\SYSVOL\sysvol \extranet.technologytoolbox.com\SCRIPTS | D:\Windows\SYSVOL\sysvol \extranet.technologytoolbox.com\SCRIPTS |

> **Note:**
>
> - Spaces after commas in DNs are for line wrapping only. Remove them before using a DN.
> - The space in the NETLOGON path (after the SYSVOL path) is for line wrapping only. Remove it before using a NETLOGON path.

| Windows Time property | EXT-DC12 | EXT-DC13 |
| --- | --- | --- |
| Type | NTP | NT5DS |
| Configured peers | time.windows.com,0x1; time-nw.nist.gov,0x1; time-b.nist.gov,0x1; time.nist.gov,0x1; time-a.nist.gov,0x1 | (none) |
| Announce flags | 5 | 10 |
| NtpClient | Enabled | Enabled |
| NtpServer | Enabled | Enabled |
| VMICTimeProvider | Enabled | Enabled |

### Phase 2 collection and verification

- **Collection timestamp recorded at start:** `2026-12-09T06:36:06-07:00`
- **Runbook:** [[RB-AD-002 - Phase-2 (sites, subnets, and domain controllers)|RB-AD-002]], revision `db66139`
- **Executing account:** `EXTRANET\jjameson-admin`.
- **Collection workstation:** `EXT-DC12.extranet.technologytoolbox.com`.
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors. The domain controller configuration query ran locally on EXT-DC12 and remotely on EXT-DC13; both succeeded.
