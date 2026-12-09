---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-09T14:00:51-07:00
---

## Forest profile

| Property                 | Value                      |
| ------------------------ | -------------------------- |
| Forest root NetBIOS name | TECHTOOLBOX                |
| Forest root DNS domain   | corp.technologytoolbox.com |
| Forest functional level  | Windows Server 2012        |
| Discovery status         | Phase 3 incomplete         |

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
| corp.technologytoolbox.com | TECHTOOLBOX | (none - root domain) | Windows Server 2016 |

Flexible Single Master Operations (FSMO) roles:

| Scope       | FSMO role             | Holder  |
| ----------- | --------------------- | ------- |
| Forest      | Schema master         | TT-DC12 |
| Forest      | Domain naming master  | TT-DC12 |
| TECHTOOLBOX | PDC emulator          | TT-DC12 |
| TECHTOOLBOX | RID master            | TT-DC12 |
| TECHTOOLBOX | Infrastructure master | TT-DC12 |

### Trusts

TECHTOOLBOX has one trust relationship:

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

| Site                  | Description |
| --------------------- | ----------- |
| Technology-Toolbox-HQ | (blank)     |

### Domain controllers

TECHTOOLBOX domain controllers:

| Host | Site | Global catalog | Read-only | Operating system |
| --- | --- | --- | --- | --- |
| TT-DC12 | Technology-Toolbox-HQ | Yes | No | Windows Server 2022 Standard |
| TT-DC13 | Technology-Toolbox-HQ | Yes | No | Windows Server 2022 Standard |

### Certificate authorities

The AD configuration partition contains one enrollment-service registration:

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

### Phase 1 collection and verification

- **Collection timestamp recorded at start:** `2026-12-07T06:33:00-07:00`
- **Runbook:** [[RB-AD-001 - Phase-1 (forest topology discovery)|RB-AD-001]], revision `5b7902b`
- **Executing account:** `TECHTOOLBOX\jjameson-admin`.
- **Collection workstation:** `TT-ADMIN05.corp.technologytoolbox.com`.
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
| DEFAULTIPSITELINK | Technology-Toolbox-HQ | 100 | 180 minutes | 24x7 | `null` |

The site link schedule attribute was blank, which indicates the default site link availability (24 hours a day, 7 days a week).

#### Site link bridges

(none)

### Site: Technology-Toolbox-HQ

| Property                                           | Value   |
| -------------------------------------------------- | ------- |
| Description                                        | (blank) |
| Location                                           | (blank) |
| Automatic Inter-Site Topology Enabled              | (blank) |
| Windows Server 2003 KCC Site Link Bridging Enabled | (blank) |

#### Subnets

| Subnet                    | Description | Location |
| ------------------------- | ----------- | -------- |
| `10.1.15.0/24`            | (blank)     | (blank)  |
| `10.1.30.0/24`            | (blank)     | (blank)  |
| `192.168.10.0/24`         | (blank)     | (blank)  |
| `2603:300b:802:89e0::/64` | (blank)     | (blank)  |
| `2603:300b:802:89e1::/64` | (blank)     | (blank)  |

#### NTDS Site Settings

| Inter-Site Topology Generator server | Reported `options` |
| ------------------------------------ | ------------------ |
| TT-DC13                              | `null`             |

#### Servers

| Server object | Preferred bridgehead transports | Reported `options` |
| ------------- | ------------------------------- | ------------------ |
| TT-DC12       | (none)                          | `null`             |
| TT-DC13       | (none)                          | `null`             |

### Replication connections

| Connection | Source | Destination | KCC-generated | Enabled | Schedule |
| --- | --- | --- | --- | --- | --- |
| (automatically generated) | TT-DC13 | TT-DC12 | Yes | Yes | 00:00-00:15 UTC at the start of every hour, every day |
| (automatically generated) | TT-DC12 | TT-DC13 | Yes | Yes | 00:00-00:15 UTC at the start of every hour, every day |

### Domain controller configuration

| Property | TT-DC12 | TT-DC13 |
| --- | --- | --- |
| Operating system | Windows Server 2022 Standard | Windows Server 2022 Standard |
| Operating system version | 10.0 (20348) | 10.0 (20348) |
| Computer object | CN=TT-DC12, OU=Domain Controllers, DC=corp, DC=technologytoolbox, DC=com | CN=TT-DC13, OU=Domain Controllers, DC=corp, DC=technologytoolbox, DC=com |
| AD DS database | D:\Windows\NTDS\ntds.dit | D:\Windows\NTDS\ntds.dit |
| AD DS log directory | D:\Windows\NTDS | D:\Windows\NTDS |
| SYSVOL path | D:\Windows\SYSVOL\sysvol | D:\Windows\SYSVOL\sysvol |
| NETLOGON path | D:\Windows\SYSVOL\sysvol \corp.technologytoolbox.com\SCRIPTS | D:\Windows\SYSVOL\sysvol \corp.technologytoolbox.com\SCRIPTS |

> **Note:**
>
> - Spaces after commas in DNs are for line wrapping only. Remove them before using a DN.
> - The space in the NETLOGON path (after the SYSVOL path) is for line wrapping only. Remove it before using a NETLOGON path.

| Windows Time property | TT-DC12 | TT-DC13 |
| --- | --- | --- |
| Type | NTP | NT5DS |
| Configured peers | ntp.extranet.technologytoolbox.com,0x1; time.windows.com,0x1 | (none) |
| Announce flags | 5 | 10 |
| NtpClient | Enabled | Enabled |
| NtpServer | Enabled | Enabled |
| VMICTimeProvider | Enabled | Enabled |

### Phase 2 collection and verification

- **Collection timestamp recorded at start:** `2026-12-09T05:50:40-07:00`
- **Runbook used for collection:** [[RB-AD-002 - Phase-2 (sites, subnets, and domain controllers)|RB-AD-002]], revision `48a6310`
- **Executing account:** `TECHTOOLBOX\jjameson-admin`
- **Collection workstation:** `TT-ADMIN05.corp.technologytoolbox.com`
- **PowerShell module:** ActiveDirectory `1.0.1.0`
- **Required queries:** completed for this forest without reported errors

## Phase 3: DNS configuration and AD locator records

### Forest, trust, and collection details

The current forest query returned `corp.technologytoolbox.com` with root domain `corp.technologytoolbox.com` and NetBIOS name `TECHTOOLBOX`. It returned two domain controllers, TT-DC12 and TT-DC13, both in site `Technology-Toolbox-HQ` and marked as global catalogs.

The trust query returned one inbound Uplevel trust targeting `extranet.technologytoolbox.com`. DNS SOA and NS responses confirmed that target as a relevant DNS namespace. The relevant zones queried were `corp.technologytoolbox.com`, `_msdcs.corp.technologytoolbox.com`, and `extranet.technologytoolbox.com`.

- **Collection timestamp recorded at start:** `2026-12-09T13:46:21-07:00`
- **Runbook:** [[RB-AD-003 - Phase-3 (DNS)|RB-AD-003]], revision `60880bf`
- **Executing account:** `TECHTOOLBOX\jjameson-admin`
- **Collection workstation:** `TT-ADMIN05.corp.technologytoolbox.com`
- **PowerShell modules:** ActiveDirectory `1.0.1.0`, DnsClient `1.0.0.0`, DnsServer `2.0.0.0`

### Domain controller DNS client settings

Both controllers reported `Management` and `Loopback Pseudo-Interface 1` interfaces. The connection-specific suffix was `(blank)` on each interface; address registration was enabled and suffix-based registration was disabled.

| Controller | Interface | Index | IPv4 DNS server addresses, in order | IPv6 DNS server addresses |
| --- | --- | --- | --- | --- |
| TT-DC12 | Management | 4 | `10.1.30.3`, `127.0.0.1` | `::1` |
| TT-DC12 | Loopback Pseudo-Interface 1 | 1 | None returned | `fec0:0:0:ffff::1`, `fec0:0:0:ffff::2`, `fec0:0:0:ffff::3` |
| TT-DC13 | Management | 3 | `10.1.30.2`, `127.0.0.1` | `::1` |
| TT-DC13 | Loopback Pseudo-Interface 1 | 1 | None returned | `fec0:0:0:ffff::1`, `fec0:0:0:ffff::2`, `fec0:0:0:ffff::3` |

`RegisterThisConnectionsAddress` was `True` and `UseSuffixWhenRegistering` was `False` on all reported interfaces. Both controllers returned `UseSuffixSearchList: True`, suffix search list `corp.technologytoolbox.com`, `UseDevolution: True`, and devolution level `0`.

### DNS server targets and configuration

The resolver settings and zone-apex NS responses identified these DNS server targets:

- `corp.technologytoolbox.com`: TT-DC12 and TT-DC13.
- `_msdcs.corp.technologytoolbox.com`: TT-DC10, TT-DC11, TT-DC12, and TT-DC13.
- `extranet.technologytoolbox.com`: EXT-DC11, EXT-DC12, and EXT-DC13.

DNS configuration queries succeeded on TT-DC12 and TT-DC13. The following settings were returned:

| Property | TT-DC12 | TT-DC13 |
| --- | --- | --- |
| Listening addresses | `10.1.30.2`, `fe80::67a3:b488:c47d:1cdc` | `10.1.30.3`, `fe80::bae9:2d19:b35c:ed2a` |
| IPv6 enabled | Yes | Yes |
| DNSSEC enabled | Yes | Yes |
| Directory partitions enabled | Yes | Yes |
| Recursion enabled | Yes; secure response `True`; timeout 8 seconds, retry interval 3 seconds, additional timeout 4 seconds | Same |
| Forwarder | `192.168.10.1`; reordering enabled; timeout 3 seconds; root hints enabled | Same |
| Scavenging | Disabled; no-refresh and refresh intervals 7 days; scavenging interval 0 | Same |
| Last scavenging time | Not returned | Not returned |

The root hints returned on both servers listed `a.root-servers.net` through `m.root-servers.net`. The query returned the following address records:

| Root server | Address returned |
| --- | --- |
| `a.root-servers.net` | `2001:503:ba3e::2:30` |
| `b.root-servers.net` | `2001:500:84::b` |
| `c.root-servers.net` | `192.33.4.12` |
| `d.root-servers.net` | `199.7.91.13` |
| `e.root-servers.net` | `192.203.230.10` |
| `f.root-servers.net` | `192.5.5.241` |
| `g.root-servers.net` | `192.112.36.4` |
| `h.root-servers.net` | `128.63.2.53` |
| `i.root-servers.net` | `192.36.148.17` |
| `j.root-servers.net` | `192.58.128.30` |
| `k.root-servers.net` | `193.0.14.129` |
| `l.root-servers.net` | `199.7.83.42` |
| `m.root-servers.net` | `202.12.27.33` |

The queries displayed AAAA records for `a` and `b`, and A records for `c` through `m`; no other address families were returned in this output.

### Relevant zone configuration

| Zone | Configuration returned on TT-DC12 and TT-DC13 |
| --- | --- |
| `_msdcs.corp.technologytoolbox.com` | Primary, AD-integrated, `ForestDnsZones.corp.technologytoolbox.com` partition, forest replication scope, secure dynamic updates, transfers disabled. Aging was disabled; no-refresh and refresh intervals were 7 days. |
| `corp.technologytoolbox.com` | Primary, AD-integrated, `MicrosoftDNS` partition, legacy replication scope, secure dynamic updates, transfers disabled. Aging was disabled; no-refresh and refresh intervals were 7 days. |
| `extranet.technologytoolbox.com` | AD-integrated stub zone in `DomainDnsZones.corp.technologytoolbox.com`, domain replication scope, with master servers `10.1.20.2` and `10.1.20.3`. Both servers reported successful SOA checks and zone transfers with result `0`. |

`Get-DnsServerZoneDelegation` returned no entries for the primary zones. That query was not applicable to the `extranet` stub zone; the cmdlet reported that delegation queries are valid only for primary or secondary zones.

The apex SOA values returned by `Get-DnsServerResourceRecord` were:

| Zone | `PrimaryServer` on TT-DC12 | `PrimaryServer` on TT-DC13 | Responsible person | Serial | Refresh | Retry | Expire | Minimum TTL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `_msdcs.corp.technologytoolbox.com` | `tt-dc12.corp.technologytoolbox.com.` | `tt-dc13.corp.technologytoolbox.com.` | `hostmaster.` | `5380` | 15 minutes | 10 minutes | 1 day | 1 hour |
| `corp.technologytoolbox.com` | `tt-dc12.corp.technologytoolbox.com.` | `tt-dc13.corp.technologytoolbox.com.` | `hostmaster.` | `112152` | 15 minutes | 10 minutes | 1 day | 1 hour |
| `extranet.technologytoolbox.com` | `ext-dc12.extranet.technologytoolbox.com.` | `ext-dc13.extranet.technologytoolbox.com.` | `hostmaster.extranet.technologytoolbox.com.` | `31855` | 15 minutes | 10 minutes | 1 day | 1 hour |

The apex NS sets were:

| Zone | Name servers |
| --- | --- |
| `_msdcs.corp.technologytoolbox.com` | `tt-dc10.corp.technologytoolbox.com.`, `tt-dc11.corp.technologytoolbox.com.`, `tt-dc12.corp.technologytoolbox.com.`, `tt-dc13.corp.technologytoolbox.com.` |
| `corp.technologytoolbox.com` | `tt-dc12.corp.technologytoolbox.com.`, `tt-dc13.corp.technologytoolbox.com.` |
| `extranet.technologytoolbox.com` | `ext-dc11.extranet.technologytoolbox.com.`, `ext-dc12.extranet.technologytoolbox.com.`, `ext-dc13.extranet.technologytoolbox.com.` |

On each TECHTOOLBOX DNS server, the local SOA records for `corp` and `_msdcs` named that server as `PrimaryServer`. The `extranet` stub-zone record named EXT-DC12 on TT-DC12 and EXT-DC13 on TT-DC13. In contrast, `Resolve-DnsName` SOA responses for `extranet` from the TECHTOOLBOX resolver targets named EXT-DC13. This difference is recorded without inferring its cause.

### AD locator records and controller address records

The site DNS label `Technology-Toolbox-HQ` was confirmed by successful SRV responses from the TECHTOOLBOX resolver addresses and TT-DC12/TT-DC13. Selected LDAP, Kerberos, PDC, and global-catalog SRV queries returned consistent results from TT-DC12, TT-DC13, EXT-DC12, and EXT-DC13:

- General and DC-specific LDAP records, including site-specific LDAP records, targeted TT-DC12 and TT-DC13 on port `389`.
- The PDC LDAP record targeted TT-DC12 on port `389`.
- General, DC-specific, and site-specific Kerberos records targeted both controllers on port `88`.
- General, site-specific, and LDAP global-catalog records targeted both controllers on port `3268`.
- Returned priorities were `0`, weights were `100`, and TTLs were generally 600 seconds (some responses showed 599 seconds).

The A queries returned TT-DC12 as `10.1.30.2` and TT-DC13 as `10.1.30.3`. DSA GUID CNAME responses mapped as follows:

| Domain controller | DSA GUID | CNAME target |
| --- | --- | --- |
| TT-DC12 | `9cf57757-9870-4b73-8566-3768ac15a701` | `tt-dc12.corp.technologytoolbox.com` |
| TT-DC13 | `120bd2b2-018d-4519-94ca-cea037ea450e` | `tt-dc13.corp.technologytoolbox.com` |

The AAAA queries returned an SOA response for `corp.technologytoolbox.com` rather than an AAAA record; IPv6 host-address results remain unverified. These queries report DNS responses only and do not establish service availability.

### Phase 3 collection and verification

- **Required queries:** incomplete; DNS server configuration could not be collected for all NS targets, and the AAAA queries returned SOA records instead of AAAA records.
- **Unavailable DNS server configuration queries:** `Get-DnsServerSetting`, `Get-DnsServerRecursion`, `Get-DnsServerForwarder`, `Get-DnsServerRootHint`, and `Get-DnsServerScavenging` returned Win32 error `1722` on TT-DC10, TT-DC11, and EXT-DC11, and access denied (Win32 error `5`) on EXT-DC12 and EXT-DC13. No new privileges or remote services were requested or enabled.
- **Unavailable locator queries:** selected SRV queries through TT-DC10, TT-DC11, and EXT-DC11 returned `No such host is known`; this does not establish that the queried records are absent. Individual failure timestamps were not captured; the collection start timestamp is recorded above.
- **Unresolved NS targets:** TT-DC10 and TT-DC11 appeared in the `_msdcs` NS set but were not returned by the current AD domain-controller inventory. Their DNS configuration could not be verified.
- **Coverage limitation:** zone configuration was inspected only on TT-DC12 and TT-DC13. Zone queries on TT-DC10, TT-DC11, and EXT-DC11 were not run after their server-configuration queries returned error `1722`; zone queries on EXT-DC12 and EXT-DC13 were not run after the server-configuration queries returned access denied. DNS queries through EXT-DC12 and EXT-DC13 did return locator records. AAAA queries for both controllers against the four responding DNS targets returned an SOA response instead of an AAAA record.
- **Overall status:** Phase 3 remains incomplete for this forest. Failed or unavailable queries are not evidence that a DNS role, zone, or record is absent.
