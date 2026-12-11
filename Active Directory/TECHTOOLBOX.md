---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-11T05:26:00-07:00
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
| IP | (none) | No (`0x1` not set) | Enabled (`0x2` not set) |
| SMTP | 1 | Yes (`0x1` set) | Enabled (`0x2` not set) |

Transport `options` is a bit field. For IP and SMTP, bit `0x1` means ignore site link schedules and bit `0x2` means explicit site link bridges are required for transitive connectivity.

#### Site links using SMTP transport

(none)

#### Site links using IP transport

| Site link | Sites in link | Cost | Replication interval | Schedule | Reported `options` |
| --- | --- | --- | --- | --- | --- |
| DEFAULTIPSITELINK | Technology-Toolbox-HQ | 100 | 180 minutes | 24x7 | (none) |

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

| Subnet                  | Description | Location |
| ----------------------- | ----------- | -------- |
| 10.1.15.0/24            | (blank)     | (blank)  |
| 10.1.30.0/24            | (blank)     | (blank)  |
| 192.168.10.0/24         | (blank)     | (blank)  |
| 2603:300b:802:89e0::/64 | (blank)     | (blank)  |
| 2603:300b:802:89e1::/64 | (blank)     | (blank)  |

#### NTDS Site Settings

| Inter-Site Topology Generator server | Reported `options` |
| ------------------------------------ | ------------------ |
| TT-DC13                              | (none)             |

#### Servers

| Server object | Preferred bridgehead transports | Reported `options` |
| ------------- | ------------------------------- | ------------------ |
| TT-DC12       | (none)                          | (none)             |
| TT-DC13       | (none)                          | (none)             |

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

## Phase 3: DNS configuration and AD records

### Domain controllers, trusts, and DNS zones relevant to Active Directory

#### Domain controllers

TECHTOOLBOX domain controllers:

| Host | Site | Global catalog | DNS server |
| --- | --- | --- | --- |
| TT-DC12 | Technology-Toolbox-HQ | Yes | Yes |
| TT-DC13 | Technology-Toolbox-HQ | Yes | Yes |

#### Trusts

TECHTOOLBOX has 1 trust relationship:

| Property | Value |
| --- | --- |
| This domain | corp.technologytoolbox.com |
| Other domain | extranet.technologytoolbox.com |
| Trust type | Uplevel |
| Direction | Inbound |
| Relevant DNS namespace | extranet.technologytoolbox.com |

#### DNS zones relevant to Active Directory

| Zone | Comment |
| --- | --- |
| \_msdcs.corp.technologytoolbox.com | Forest DNS locator zone; AD-integrated in the ForestDnsZones partition. |
| corp.technologytoolbox.com | TECHTOOLBOX domain zone; AD-integrated in the legacy MicrosoftDNS partition. |
| extranet.technologytoolbox.com | Trusted DNS namespace represented on TT-DC12 and TT-DC13 by an AD-integrated stub zone; master servers are `10.1.20.2` and `10.1.20.3`. |

### Domain controller DNS client configuration

#### DNS client interface-specific configuration

No connection-specific DNS suffix was reported on either Management interface. Resolution of unqualified names uses the enabled global suffix search list shown below.

| Property | TT-DC12 Management | TT-DC13 Management |
| --- | --- | --- |
| Interface name | Management | Management |
| Interface index | 4 | 3 |
| IPv4 DNS server addresses, in order | `10.1.30.3`, `127.0.0.1` | `10.1.30.2`, `127.0.0.1` |
| IPv6 DNS server addresses | `::1` | `::1` |
| For resolution of unqualified names | Global suffix search list enabled | Global suffix search list enabled |
| DNS suffix for this connection | (blank) | (blank) |
| Register this connection's addresses in DNS | Yes | Yes |
| Use this connection's DNS suffix in DNS registration | No | No |

#### DNS client global configuration

| Property | TT-DC12 | TT-DC13 |
| --- | --- | --- |
| Use suffix search list | Yes | Yes |
| Suffix search list | corp.technologytoolbox.com | corp.technologytoolbox.com |
| Use devolution | Yes | Yes |
| Devolution level | 0 | 0 |

### DNS server configuration

DNS server configuration was returned for TT-DC12 and TT-DC13. All server-configuration queries to EXT-DC12 and EXT-DC13 failed with access denied (Win32 error `5`); their settings remain unavailable.

| Property | TT-DC12 | TT-DC13 | EXT-DC12 | EXT-DC13 |
| --- | --- | --- | --- | --- |
| Listening addresses | `10.1.30.2`, `fe80::67a3:b488:c47d:1cdc` | `10.1.30.3`, `fe80::bae9:2d19:b35c:ed2a` | Unavailable (Win32 error `5`) | Unavailable (Win32 error `5`) |
| IPv6 enabled | Yes | Yes | Unavailable (Win32 error `5`) | Unavailable (Win32 error `5`) |
| DNSSEC enabled | Yes | Yes | Unavailable (Win32 error `5`) | Unavailable (Win32 error `5`) |
| Directory partitions enabled | Yes | Yes | Unavailable (Win32 error `5`) | Unavailable (Win32 error `5`) |
| Recursion | Enabled; secure response Yes; timeout 8 seconds; retry interval 3 seconds; additional timeout 4 seconds | Enabled; secure response Yes; timeout 8 seconds; retry interval 3 seconds; additional timeout 4 seconds | Unavailable (Win32 error `5`) | Unavailable (Win32 error `5`) |
| Forwarders | `192.168.10.1`; reordering enabled; timeout 3 seconds; use root hint Yes | `192.168.10.1`; reordering enabled; timeout 3 seconds; use root hint Yes | Unavailable (Win32 error `5`) | Unavailable (Win32 error `5`) |
| Root hints enabled | Yes (`UseRootHint`) | Yes (`UseRootHint`) | Unavailable (Win32 error `5`) | Unavailable (Win32 error `5`) |
| Scavenging settings | Disabled; no-refresh and refresh intervals 7 days; scavenging interval 0; last scavenging time not returned | Disabled; no-refresh and refresh intervals 7 days; scavenging interval 0; last scavenging time not returned | Unavailable (Win32 error `5`) | Unavailable (Win32 error `5`) |

The server-settings query emitted an `EnableRegistryBoot not applicable` warning for each TT DNS server. Other requested settings for those servers were returned.

#### Root hints

`Get-DnsServerRootHint` returned nested record objects on TT-DC12 and TT-DC13, but the displayed output did not expose individual root-server names, addresses, or record types. Those record details remain unverified. `UseRootHint` was `True` in each server's forwarder settings; this identifies root hints as configured fallback data, not proof they are used for a particular query.

### DNS zone configuration

#### Name servers ([zone apex](https://datatracker.ietf.org/doc/draft-ietf-dnsop-dns-terminology/03/) NS responses)

| Zone | Name servers returned | DNS servers queried |
| --- | --- | --- |
| \_msdcs.corp.technologytoolbox.com | tt-dc12.corp.technologytoolbox.com, tt-dc13.corp.technologytoolbox.com | TT-DC12, TT-DC13 |
| corp.technologytoolbox.com | tt-dc12.corp.technologytoolbox.com, tt-dc13.corp.technologytoolbox.com | TT-DC12, TT-DC13 |
| extranet.technologytoolbox.com | ext-dc12.extranet.technologytoolbox.com, ext-dc13.extranet.technologytoolbox.com | TT-DC12, TT-DC13 |

The four query targets were `10.1.30.3`, TT-DC12, `10.1.30.2`, and TT-DC13. The A records returned with the NS responses mapped `10.1.30.3` to TT-DC13 and `10.1.30.2` to TT-DC12, so these targets represented the two TT DNS servers. The controllers' `127.0.0.1` and `::1` resolver entries were represented by their respective FQDNs rather than queried from the workstation. No `fec0:0:0:ffff::` resolver addresses appeared in the current DNS client configuration.

The detailed zone settings below were returned by TT-DC12 and TT-DC13. Their local SOA and NS record queries returned record objects without exposing the record data; apex nameserver and SOA values below come from the DNS responses. SOA refresh, retry, expiration, and minimum-TTL values were not returned.

#### Zone: \_msdcs.corp.technologytoolbox.com

| Property | Value |
| --- | --- |
| Type | Primary |
| AD-integrated | Yes |
| Directory partition | ForestDnsZones.corp.technologytoolbox.com |
| Replication scope | Forest |
| Dynamic updates | Secure |
| Zone transfers | NoTransfer |
| Aging | Disabled |
| No-refresh interval | 7 days |
| Refresh interval | 7 days |
| Master servers | Not applicable (primary zone) |
| Primary nameservers in SOA responses | Queries to `10.1.30.3` and TT-DC13 returned TT-DC13; queries to `10.1.30.2` and TT-DC12 returned TT-DC12 |
| SOA serial | 5382 on all four query targets |
| SOA - refresh interval | Not returned |
| SOA - retry delay | Not returned |
| SOA - expiration | Not returned |
| SOA - minimum TTL | Not returned |
| DNS servers with successful zone-configuration queries | TT-DC12, TT-DC13 |

#### Zone: corp.technologytoolbox.com

| Property | Value |
| --- | --- |
| Type | Primary |
| AD-integrated | Yes |
| Directory partition | MicrosoftDNS |
| Replication scope | Legacy |
| Dynamic updates | Secure |
| Zone transfers | NoTransfer |
| Aging | Disabled |
| No-refresh interval | 7 days |
| Refresh interval | 7 days |
| Master servers | Not applicable (primary zone) |
| Primary nameservers in SOA responses | Queries to `10.1.30.3` and TT-DC13 returned TT-DC13; queries to `10.1.30.2` and TT-DC12 returned TT-DC12 |
| SOA serial | 112160 on all four query targets |
| SOA - refresh interval | Not returned |
| SOA - retry delay | Not returned |
| SOA - expiration | Not returned |
| SOA - minimum TTL | Not returned |
| DNS servers with successful zone-configuration queries | TT-DC12, TT-DC13 |

#### Zone: extranet.technologytoolbox.com

| Property | Value |
| --- | --- |
| Type | Stub |
| AD-integrated | Yes |
| Directory partition | DomainDnsZones.corp.technologytoolbox.com |
| Replication scope | Domain |
| Dynamic updates | Not returned for stub zone |
| Zone transfers | Not returned for stub zone |
| Aging | Not applicable (stub zone) |
| No-refresh interval | Not applicable (stub zone) |
| Refresh interval | Not applicable (stub zone) |
| Master servers | `10.1.20.2` (EXT-DC12), `10.1.20.3` (EXT-DC13) |
| Last successful SOA check | TT-DC12: 12/11/2026 5:13:20 AM; TT-DC13: 12/11/2026 5:08:48 AM; time zone not specified |
| Last successful zone transfer | TT-DC12: 12/10/2026 3:43:20 PM; TT-DC13: 12/10/2026 3:53:49 PM; time zone not specified |
| Last transfer result | 0 on both servers |
| Last transfer attempt | TT-DC12: 12/10/2026 3:43:20 PM; TT-DC13: 12/10/2026 3:53:49 PM; time zone not specified |
| Primary nameserver in SOA responses | All four query targets returned EXT-DC12 |
| SOA serial | 31860 on all four query targets |
| SOA - refresh interval | Not returned |
| SOA - retry delay | Not returned |
| SOA - expiration | Not returned |
| SOA - minimum TTL | Not returned |
| DNS servers with successful zone-configuration queries | TT-DC12, TT-DC13 |

`Get-DnsServerZoneDelegation` returned no entries for the two primary zones on TT-DC12 and TT-DC13. On the `extranet` stub zone, it returned Win32 error `9611` because delegation queries apply only to primary or secondary zones. Zone-configuration and apex-record queries against EXT-DC12 and EXT-DC13 failed with access denied (Win32 error `5`). After failed `Get-DnsServerZone` calls, the command displayed an `extranet` stub-zone object whose provenance could not be verified; those displayed values were excluded.

### AD locator records and domain controller address records

#### AD locator records

The site DNS label `Technology-Toolbox-HQ` was verified by targeted site-specific SRV responses matching the current-phase controller inventory. General and site-specific LDAP, Kerberos, PDC, and global-catalog queries returned consistent results from all four DNS targets:

| Locator records | Targets and ports | DNS servers |
| --- | --- | --- |
| General and DC-specific LDAP, including site-specific and site-specific DC-specific LDAP | TT-DC12 and TT-DC13, port 389 | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| PDC LDAP | TT-DC12, port 389 | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| General, DC-specific, and site-specific Kerberos | TT-DC12 and TT-DC13, port 88 | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| General and site-specific global catalog; general and site-specific LDAP global catalog | TT-DC12 and TT-DC13, port 3268 | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |

The PDC LDAP record returned TT-DC12. Returned SRV priorities were `0`, weights were `100`, and TTLs were generally 600 seconds; some EXT server responses returned 599 seconds. The site-label verification probe was an additional targeted read-only query not specified in runbook revision `74bada3`; this runbook gap is tracked in [issue #33](https://github.com/technology-toolbox/Notebook/issues/33).

#### Domain controller address records

| Domain controller | Record type | Addresses returned | DNS servers |
| --- | --- | --- | --- |
| TT-DC12 | A | `10.1.30.2` | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| TT-DC12 | AAAA | SOA response for `corp.technologytoolbox.com`; IPv6 address unverified | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| TT-DC13 | A | `10.1.30.3` | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| TT-DC13 | AAAA | SOA response for `corp.technologytoolbox.com`; IPv6 address unverified | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |

The AAAA queries returned SOA responses rather than AAAA records; this does not establish that the address records are absent.

#### Directory System Agent (DSA) records

| Domain controller | DSA GUID | CNAME target | DNS servers |
| --- | --- | --- | --- |
| TT-DC12 | 9cf57757-9870-4b73-8568-3768ac15a701 | tt-dc12.corp.technologytoolbox.com | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| TT-DC13 | 120bd2b2-018d-4519-94ca-cea037ea450e | tt-dc13.corp.technologytoolbox.com | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |

These queries report DNS responses only and do not establish service availability.

### Phase 3 collection and verification

- **Collection timestamp recorded at start:** `2026-12-11T05:12:17-07:00`
- **Runbook:** [[RB-AD-003 - Phase-3 (DNS)|RB-AD-003]], revision `74bada3`
- **Executing account:** `TECHTOOLBOX\jjameson-admin`
- **Collection workstation:** `TT-ADMIN05.corp.technologytoolbox.com`
- **PowerShell module versions:** ActiveDirectory `1.0.1.0`, DnsClient `1.0.0.0`, DnsServer `2.0.0.0`
- **Forest/domain covered:** `corp.technologytoolbox.com` (`TECHTOOLBOX`)
- **Trust namespace:** the current trust target was `extranet.technologytoolbox.com`, confirmed as a relevant DNS namespace by NS and SOA responses. No unresolved single-label trust targets were returned.
- **DNS server targets:** TT-DC12 and TT-DC13 were identified from current resolver settings and `corp`/`_msdcs` NS responses. EXT-DC12 and EXT-DC13 were returned in the `extranet` NS responses with additional A records mapping them to `10.1.20.2` and `10.1.20.3`. All four targets returned selected DNS records. Server and zone configuration queries succeeded on the TT servers but failed with access denied (Win32 error `5`) on both EXT servers; configuration coverage is incomplete.
- **DNS zone coverage:** the `extranet` NS responses from all four seed queries returned EXT-DC12 and EXT-DC13. No other nameservers appeared in these responses. The observed target set is documented above; inaccessible server configuration remains unavailable.
- **Loopback resolver targets:** the current DNS client output listed `127.0.0.1` and `::1`; these were represented by the reporting controller FQDNs rather than queried from the workstation. No `fec0:0:0:ffff::` resolver addresses appeared in the current DNS client output.
- **Unavailable DNS server configuration:** server-configuration queries on EXT-DC12 and EXT-DC13 returned access denied (Win32 error `5`). No new privileges or remote services were requested or enabled.
- **Unavailable zone configuration:** zone and apex-record queries on EXT-DC12 and EXT-DC13 returned access denied (Win32 error `5`). The repeated `extranet` stub-zone object printed under failed EXT queries could not be attributed to those servers and was excluded.
- **Root hints:** individual root-server names, addresses, and record types were not exposed by the displayed `Get-DnsServerRootHint` output. `UseRootHint` was `True` on both TT DNS servers; this does not establish that root hints are used for a particular query.
- **AAAA coverage:** queries for TT-DC12 and TT-DC13 against all four DNS targets returned SOA responses rather than AAAA records; IPv6 host-address results remain unverified.
- **Site-specific locator coverage:** `Technology-Toolbox-HQ` was verified with targeted SRV responses from TT-DC12 and TT-DC13, then site-specific locator responses were returned by all four DNS targets. The candidate probe was not specified in runbook revision `74bada3`.
- **Other caveats:** `EnableRegistryBoot not applicable` warnings were returned on both TT servers. `Get-DnsServerZoneDelegation` on the `extranet` stub zone returned Win32 error `9611`, because delegation queries apply only to primary or secondary zones. The displayed SOA record objects did not expose SOA timer values. Individual failure timestamps were not captured.
- **Overall status:** Phase 3 remains incomplete for this forest because required server-configuration and zone-configuration queries for EXT-DC12 and EXT-DC13 failed. Failed or unavailable queries are not evidence that a DNS role, zone, or record is absent.
