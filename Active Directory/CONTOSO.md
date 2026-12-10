---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-10T05:59:33-07:00
---

## Forest profile

| Property                 | Value                  |
| ------------------------ | ---------------------- |
| Forest root NetBIOS name | CONTOSO                |
| Forest root DNS domain   | corp.contoso.com       |
| Forest functional level  | Windows Server 2012 R2 |
| Discovery status         | Phase 2 complete       |

## Phase 1: Forest topology and creation date

### Forest creation date

- **Evidence:** The root domain object (`DC=corp,DC=contoso,DC=com`) reports `whenCreated` as `12/6/2016 9:42:04 AM`. The output did not specify a time zone.
- **Interpretation:** This is the best-supported available proxy for the forest creation date; `whenCreated` is not a dedicated forest-creation timestamp.
- **Confidence:** The attribute value was collected, but its interpretation as the forest creation date has not been independently corroborated.

### Forest domains

The forest contains one domain:

| Domain           | NetBIOS name | Parent domain        | Domain mode         |
| ---------------- | ------------ | -------------------- | ------------------- |
| corp.contoso.com | CONTOSO      | (none - root domain) | Windows Server 2016 |

Flexible Single Master Operations (FSMO) roles:

| Scope   | FSMO role             | Holder   |
| ------- | --------------------- | -------- |
| Forest  | Schema master         | CON-DC07 |
| Forest  | Domain naming master  | CON-DC07 |
| CONTOSO | PDC emulator          | CON-DC07 |
| CONTOSO | RID master            | CON-DC07 |
| CONTOSO | Infrastructure master | CON-DC07 |

### Trusts

(none)

### Schema

| Property | Value |
| --- | --- |
| Schema version | Windows Server 2019/2022 [(88)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/deploy/find-active-directory-schema?tabs=gui#mapping-the-objectversion-attribute) |
| Schema naming context | CN=Schema,CN=Configuration,DC=corp,DC=contoso,DC=com |

### Sites

| Site       | Description |
| ---------- | ----------- |
| Contoso-HQ | (blank)     |

### Domain controllers

CONTOSO domain controllers:

| Host | Site | Global catalog | Read-only | Operating system |
| --- | --- | --- | --- | --- |
| CON-DC07 | Contoso-HQ | Yes | No | Windows Server 2022 Standard |
| CON-DC08 | Contoso-HQ | Yes | No | Windows Server 2022 Standard |

### Certificate authorities

The AD configuration partition query returned no enrollment-service registration objects. This is a directory-registration inventory only; it does not establish that no certificate authorities exist, and it does not discover standalone or unpublished CAs.

### Machine account quotas

| Domain  | Machine account quota |
| ------- | --------------------- |
| CONTOSO | 10                    |

### Phase 1 collection and verification

- **Collection timestamp recorded at start:** `2026-12-07T16:06:11-07:00`
- **Runbook:** [[RB-AD-001 - Phase-1 (forest topology discovery)|RB-AD-001]], revision `1272087`
- **Executing account:** `CONTOSO\aparks-admin`.
- **Collection workstation:** `CON-DC07.corp.contoso.com`.
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors

## Phase 2: Sites, subnets, replication topology, and DC details

### Inter-site transports

| Transport | Reported `options` | Ignore schedules | Bridge all site links |
| --- | --- | --- | --- |
| IP | (none) | No (`0x1` not set) | Enabled (`0x2` not set) |
| SMTP | 1 | Yes (`0x1` set) | Enabled (`0x2` not set) |

Transport `options` is a bit field. For IP and SMTP, bit `0x1` means ignore site link schedules and bit `0x2` means explicit site link bridges are required for transitive connectivity.

#### Site links using SMTP transport

(none)

#### Site links using IP transport

| Site link | Sites in link | Cost | Replication interval | Schedule | Reported `options` |
| --- | --- | --- | --- | --- | --- |
| DEFAULTIPSITELINK | Contoso-HQ | 100 | 180 minutes | 24x7 | (none) |

The site link schedule attribute was blank, which indicates the default site link availability (24 hours a day, 7 days a week).

#### Site link bridges

(none)

### Site: Contoso-HQ

| Property                                           | Value   |
| -------------------------------------------------- | ------- |
| Description                                        | (blank) |
| Location                                           | (blank) |
| Automatic Inter-Site Topology Enabled              | (blank) |
| Windows Server 2003 KCC Site Link Bridging Enabled | (blank) |

| Subnet       | Description | Location |
| ------------ | ----------- | -------- |
| 10.0.60.0/24 | (blank)     | (blank)  |

#### NTDS Site Settings

| Inter-Site Topology Generator server | Reported `options` |
| ------------------------------------ | ------------------ |
| CON-DC08                             | (none)             |

| Server object | Preferred bridgehead transports | Reported `options` |
| ------------- | ------------------------------- | ------------------ |
| CON-DC07      | (none)                          | (none)             |
| CON-DC08      | (none)                          | (none)             |

### Replication connections

| Connection | Source | Destination | KCC-generated | Enabled | Schedule |
| --- | --- | --- | --- | --- | --- |
| (automatically generated) | CON-DC08 | CON-DC07 | Yes | Yes | 00:00-00:15 UTC at the start of every hour, every day |
| (automatically generated) | CON-DC07 | CON-DC08 | Yes | Yes | 00:00-00:15 UTC at the start of every hour, every day |

### Domain controller configuration

| Property | CON-DC07 | CON-DC08 |
| --- | --- | --- |
| Operating system | Windows Server 2022 Standard | Windows Server 2022 Standard |
| Operating system version | 10.0 (20348) | 10.0 (20348) |
| Computer object | CN=CON-DC07, OU=Domain Controllers, DC=corp, DC=contoso, DC=com | CN=CON-DC08, OU=Domain Controllers, DC=corp, DC=contoso, DC=com |
| AD DS database | D:\Windows\NTDS\ntds.dit | D:\Windows\NTDS\ntds.dit |
| AD DS log directory | D:\Windows\NTDS | D:\Windows\NTDS |
| SYSVOL path | D:\Windows\SYSVOL\sysvol | D:\Windows\SYSVOL\sysvol |
| NETLOGON path | D:\Windows\SYSVOL\sysvol \corp.contoso.com\SCRIPTS | D:\Windows\SYSVOL\sysvol \corp.contoso.com\SCRIPTS |

> **Note:**
>
> - Spaces after commas in DNs are for line wrapping only. Remove them before using a DN.
> - The space in the NETLOGON path (after the SYSVOL path) is for line wrapping only. Remove it before using a NETLOGON path.

| Windows Time property | CON-DC07 | CON-DC08 |
| --- | --- | --- |
| Type | NTP | NT5DS |
| Configured peers | time.windows.com,0x1; time-nw.nist.gov,0x1; time-b.nist.gov,0x1; time.nist.gov,0x1; time-a.nist.gov,0x1 | (none) |
| Announce flags | 5 | 10 |
| NtpClient | Enabled | Enabled |
| NtpServer | Enabled | Enabled |
| VMICTimeProvider | Enabled | Enabled |

### Phase 2 collection and verification

- **Collection timestamp recorded at start:** `2026-12-09T06:46:42-07:00`
- **Runbook used for collection:** [[RB-AD-002 - Phase-2 (sites, subnets, and domain controllers)|RB-AD-002]], revision `db66139`
- **Executing account:** `CONTOSO\aparks-admin`
- **Collection workstation:** `CON-DC07.corp.contoso.com`
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors. The domain controller configuration query ran locally on CON-DC07 and remotely on CON-DC08; both succeeded.
- **Caveat:** Site properties and some `options` values were blank where noted above; no values were inferred.
