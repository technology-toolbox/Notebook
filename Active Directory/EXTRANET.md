---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-08T15:56:46-07:00
---

## Forest profile

| Property                 | Value                             |
| ------------------------ | --------------------------------- |
| Forest root NetBIOS name | EXTRANET                          |
| Forest root DNS domain   | extranet.technologytoolbox.com   |
| Forest functional level  | Windows Server 2008 R2            |
| Discovery status         | Phase 2 complete                  |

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

## Phase 2: Sites, subnets, and domain controllers

### Sites and subnets

| Site | Description | Location | Returned site properties |
| --- | --- | --- | --- |
| Azure-West-US | Not returned | Not returned | `AutomaticInterSiteTopologyGenerationEnabled` and `WindowsServer2003KCCSiteLinkBridgingEnabled` were blank |
| Technology-Toolbox-Extranet | Not returned | Not returned | `AutomaticInterSiteTopologyGenerationEnabled` and `WindowsServer2003KCCSiteLinkBridgingEnabled` were blank |

| Subnet | Assigned site | Location | Description |
| --- | --- | --- | --- |
| `10.1.20.0/24` | Technology-Toolbox-Extranet | Not returned | Not returned |
| `10.71.0.0/16` | Azure-West-US | Not returned | Not returned |

### Inter-site transports, site links, and bridges

| Transport | Raw `options` | Ignore site link schedules | Bridge all site links |
| --- | --- | --- | --- |
| IP | `null` (blank in command output) | No | Yes |
| SMTP | `1` | Yes | Yes |

The IP transport's blank `options` output is treated as `null`, per the collection review. The documented initial value of `0x0` applies. SMTP has `options` value `1`. For both transports, bit `0x2` is absent, so **Bridge all site links** is enabled. No site link using SMTP was returned.

| Site link | Sites | Cost | Replication interval | Schedule | Transport |
| --- | --- | --- | --- | --- | --- |
| `DEFAULTIPSITELINK` | Azure-West-US; Technology-Toolbox-Extranet | 100 | 180 minutes | Schedule attribute absent; default availability is 24/7 | IP |

The site link's `options` field was blank in the output. The bridge query returned no explicit site link bridges.

### NTDS Site Settings and site server objects

| Site | Inter-site topology generator | `options` |
| --- | --- | --- |
| Azure-West-US | DN identifies `EXT-DC07`, but includes deleted-object (`\0ADEL`) markers; current ISTG is unverified | Blank in output |
| Technology-Toolbox-Extranet | `EXT-DC12` | Blank in output |

The site server-object query returned `EXT-DC12` and `EXT-DC13`, both in `Technology-Toolbox-Extranet`. Their `serverReference` values point to computer objects in the `Domain Controllers` OU, and their `bridgeheadTransportList` values were empty. The server-object `options` fields were blank in the output.

### Replication connections

| Connection | Source | Destination | KCC-generated | Enabled | Schedule |
| --- | --- | --- | --- | --- | --- |
| `e7eea3fa-190f-4d39-a9e3-35e718908885` | `EXT-DC13` | `EXT-DC12` | Yes | Yes | 00:00-00:15 UTC at the start of every hour, every day |
| `8d826608-f5c1-4ec7-b8ec-67a1868da4da` | `EXT-DC12` | `EXT-DC13` | Yes | Yes | 00:00-00:15 UTC at the start of every hour, every day |

Connection distinguished names:

- `CN=e7eea3fa-190f-4d39-a9e3-35e718908885,CN=NTDS Settings,CN=EXT-DC12,CN=Servers,CN=Technology-Toolbox-Extranet,CN=Sites,CN=Configuration,DC=extranet,DC=technologytoolbox,DC=com`
- `CN=8d826608-f5c1-4ec7-b8ec-67a1868da4da,CN=NTDS Settings,CN=EXT-DC13,CN=Servers,CN=Technology-Toolbox-Extranet,CN=Sites,CN=Configuration,DC=extranet,DC=technologytoolbox,DC=com`

These are configured connection objects and schedules, not replication health results.

### Domain controller computer objects

| Domain controller | Computer-object DN | Operating system | Version |
| --- | --- | --- | --- |
| EXT-DC12 | `CN=EXT-DC12,OU=Domain Controllers,DC=extranet,DC=technologytoolbox,DC=com` | Windows Server 2022 Standard | `10.0 (20348)` |
| EXT-DC13 | `CN=EXT-DC13,OU=Domain Controllers,DC=extranet,DC=technologytoolbox,DC=com` | Windows Server 2022 Standard | `10.0 (20348)` |

### Domain controller configuration

Both controllers reported the AD DS database at `D:\Windows\NTDS\ntds.dit` and the log directory at `D:\Windows\NTDS`. Both reported the SYSVOL share at `D:\Windows\SYSVOL\sysvol` and the NETLOGON share at `D:\Windows\SYSVOL\sysvol\extranet.technologytoolbox.com\SCRIPTS`.

| Domain controller | Windows Time NtpClient | NtpServer provider | VMICTimeProvider |
| --- | --- | --- | --- |
| EXT-DC12 | Enabled; type `NTP`; configured peers: `time.windows.com,0x1`, `time-nw.nist.gov,0x1`, `time-b.nist.gov,0x1`, `time.nist.gov,0x1`, and `time-a.nist.gov,0x1` | Enabled | Enabled |
| EXT-DC13 | Enabled; type `NT5DS`; no peer list returned | Enabled | Enabled |

These are Windows Time configuration values, not evidence of synchronization status.

### Phase 2 collection and verification

- **Collection timestamp recorded at start:** `2026-12-08T15:47:23-07:00`
- **Runbook:** [[RB-AD-002 - Phase-2 (sites, subnets, and domain controllers)|RB-AD-002]], revision `a0b1574`
- **Executing account:** `EXTRANET\jjameson-admin`.
- **Collection workstation:** `EXT-DC12.extranet.technologytoolbox.com`.
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors. The Azure-West-US ISTG result contains deleted-object markers, so the active ISTG could not be verified. Blank `options` values are preserved as displayed, except the IP transport `options` value, which is treated as `null` per the collection review.
