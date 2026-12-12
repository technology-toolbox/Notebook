---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-11T16:53:56-07:00
---

## Forest profile

| Property                 | Value                         |
| ------------------------ | ----------------------------- |
| Forest root NetBIOS name | TECHTOOLBOX                   |
| Forest root DNS domain   | corp.technologytoolbox.com    |
| Forest functional level  | Windows Server 2012           |
| Discovery status         | Phase 3 complete (2026-12-11) |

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

| Host    | Site                  | Global catalog | DNS server |
| ------- | --------------------- | -------------- | ---------- |
| TT-DC12 | Technology-Toolbox-HQ | Yes            | Yes        |
| TT-DC13 | Technology-Toolbox-HQ | Yes            | Yes        |

#### Trusts

TECHTOOLBOX has 1 trust relationship:

| Property               | Value                          |
| ---------------------- | ------------------------------ |
| This domain            | corp.technologytoolbox.com     |
| Other domain           | extranet.technologytoolbox.com |
| Trust type             | Uplevel                        |
| Direction              | Inbound                        |
| Relevant DNS namespace | extranet.technologytoolbox.com |

#### DNS zones relevant to Active Directory

| Zone | Comment |
| --- | --- |
| \_msdcs.corp.technologytoolbox.com | Forest locator zone; AD-integrated in the ForestDnsZones partition. |
| corp.technologytoolbox.com | TECHTOOLBOX domain zone; AD-integrated in the legacy MicrosoftDNS partition. |
| extranet.technologytoolbox.com | Trusted DNS namespace confirmed by NS and SOA responses; represented on TT-DC12 and TT-DC13 by an AD-integrated stub zone in DomainDnsZones with master servers `10.1.20.2` and `10.1.20.3`. |

### Domain controller DNS client configuration

#### DNS client interface-specific configuration

| Property | TT-DC12 Management | TT-DC13 Management |
| --- | --- | --- |
| Interface name | Management | Management |
| IPv4 DNS server addresses, in order | `10.1.30.3`, `127.0.0.1` | `10.1.30.2`, `127.0.0.1` |
| IPv6 DNS server addresses | `::1` | `::1` |
| For resolution of unqualified names | Global suffix search list enabled | Global suffix search list enabled |
| DNS suffix for this connection | No value displayed; empty versus null was not determined | No value displayed; empty versus null was not determined |
| Register this connection's addresses in DNS | Yes | Yes |
| Use this connection's DNS suffix in DNS registration | No | No |

#### DNS client global configuration

| Property | TT-DC12 | TT-DC13 |
| --- | --- | --- |
| Use suffix search list | Yes | Yes |
| Suffix search list | corp.technologytoolbox.com | corp.technologytoolbox.com |
| Use devolution | Yes | Yes |
| Devolution level | 0 | 0 |

Pseudo-interfaces were omitted. The loopback resolver addresses `127.0.0.1` and `::1` were represented by the reporting controller FQDNs in DNS queries, not queried from the workstation as if they identified those controllers. No `fec0:0:0:ffff::` resolver addresses appeared in the current DNS client output.

### DNS server configuration

| Property | TT-DC12 | TT-DC13 |
| --- | --- | --- |
| Listening addresses | `10.1.30.2`, `fe80::67a3:b488:c47d:1cdc` | `10.1.30.3`, `fe80::bae9:2d19:b35c:ed2a` |
| IPv6 enabled | Yes | Yes |
| DNSSEC enabled | Yes | Yes |
| Directory partitions enabled | Yes | Yes |
| Recursion | Enabled; secure response Yes; timeout 8 seconds; retry interval 3 seconds; additional timeout 4 seconds | Enabled; secure response Yes; timeout 8 seconds; retry interval 3 seconds; additional timeout 4 seconds |
| Forwarders | `192.168.10.1`; reordering Yes; timeout 3 seconds; use root hint Yes | `192.168.10.1`; reordering Yes; timeout 3 seconds; use root hint Yes |
| Root hints enabled | Yes (`UseRootHint`) | Yes (`UseRootHint`) |
| Scavenging settings | Scavenging disabled; no-refresh and refresh intervals 7 days; scavenging interval 0; last scavenging time had no displayed value (empty versus null not determined) | Scavenging disabled; no-refresh and refresh intervals 7 days; scavenging interval 0; last scavenging time had no displayed value (empty versus null not determined) |

The server-settings query emitted an `EnableRegistryBoot not applicable` warning for each TT DNS server. The other requested server settings were returned. Root hints are configured fallback data; their presence does not establish that they are used for a particular query.

#### Root hints

| Root server         | Address returned      | Record type | DNS servers      |
| ------------------- | --------------------- | ----------- | ---------------- |
| a.root-servers.net. | `2001:503:ba3e::2:30` | AAAA        | TT-DC12, TT-DC13 |
| b.root-servers.net. | `2001:500:84::b`      | AAAA        | TT-DC12, TT-DC13 |
| c.root-servers.net. | `192.33.4.12`         | A           | TT-DC12, TT-DC13 |
| d.root-servers.net. | `199.7.91.13`         | A           | TT-DC12, TT-DC13 |
| e.root-servers.net. | `192.203.230.10`      | A           | TT-DC12, TT-DC13 |
| f.root-servers.net. | `192.5.5.241`         | A           | TT-DC12, TT-DC13 |
| g.root-servers.net. | `192.112.36.4`        | A           | TT-DC12, TT-DC13 |
| h.root-servers.net. | `128.63.2.53`         | A           | TT-DC12, TT-DC13 |
| i.root-servers.net. | `192.36.148.17`       | A           | TT-DC12, TT-DC13 |
| j.root-servers.net. | `192.58.128.30`       | A           | TT-DC12, TT-DC13 |
| k.root-servers.net. | `193.0.14.129`        | A           | TT-DC12, TT-DC13 |
| l.root-servers.net. | `199.7.83.42`         | A           | TT-DC12, TT-DC13 |
| m.root-servers.net. | `202.12.27.33`        | A           | TT-DC12, TT-DC13 |

### DNS zone configuration

#### Name servers (zone apex NS responses)

| Zone | Name servers returned | DNS servers queried |
| --- | --- | --- |
| \_msdcs.corp.technologytoolbox.com | TT-DC12, TT-DC13 | `10.1.30.3`, TT-DC12, `10.1.30.2`, TT-DC13 |
| corp.technologytoolbox.com | TT-DC12, TT-DC13 | `10.1.30.3`, TT-DC12, `10.1.30.2`, TT-DC13 |
| extranet.technologytoolbox.com | EXT-DC12, EXT-DC13 | `10.1.30.3`, TT-DC12, `10.1.30.2`, TT-DC13 |

The following zone configuration and apex-record queries ran on TT-DC12 and TT-DC13 only. The DNS query responses in the tables above were obtained from all four listed targets.

#### Zone: \_msdcs.corp.technologytoolbox.com

| Property | Value |
| --- | --- |
| Type | Primary |
| AD-integrated | Yes |
| Directory partition | ForestDnsZones.corp.technologytoolbox.com |
| Replication scope | Forest |
| Dynamic updates | Secure |
| Zone transfers | NoTransfer |
| Aging | No (disabled) |
| No-refresh interval | 7 days |
| Refresh interval | 7 days |
| Master servers | Not applicable (primary zone) |
| Primary nameservers in SOA responses | `10.1.30.3`: TT-DC13; TT-DC12: TT-DC12; `10.1.30.2`: TT-DC12; TT-DC13: TT-DC13 |
| SOA serial | 5382 on all four query targets |
| SOA - refresh interval | 1 day |
| SOA - retry delay | 1 hour |
| SOA - expiration | 15 minutes |
| SOA - minimum TTL | 10 minutes |
| DNS servers with successful zone-configuration queries | TT-DC12, TT-DC13 |
| Delegations | Successful queries returned no delegation objects on TT-DC12 and TT-DC13 |

#### Zone: corp.technologytoolbox.com

| Property | Value |
| --- | --- |
| Type | Primary |
| AD-integrated | Yes |
| Directory partition | MicrosoftDNS |
| Replication scope | Legacy |
| Dynamic updates | Secure |
| Zone transfers | NoTransfer |
| Aging | No (disabled) |
| No-refresh interval | 7 days |
| Refresh interval | 7 days |
| Master servers | Not applicable (primary zone) |
| Primary nameservers in SOA responses | `10.1.30.3`: TT-DC13; TT-DC12: TT-DC12; `10.1.30.2`: TT-DC12; TT-DC13: TT-DC13 |
| SOA serial | 112160 on all four query targets |
| SOA - refresh interval | 1 day |
| SOA - retry delay | 1 hour |
| SOA - expiration | 15 minutes |
| SOA - minimum TTL | 10 minutes |
| DNS servers with successful zone-configuration queries | TT-DC12, TT-DC13 |
| Delegations | Successful queries returned no delegation objects on TT-DC12 and TT-DC13 |

#### Zone: extranet.technologytoolbox.com

| Property | Value |
| --- | --- |
| Type | Stub |
| AD-integrated | Yes |
| Directory partition | DomainDnsZones.corp.technologytoolbox.com |
| Replication scope | Domain |
| Dynamic updates | No value displayed; the output did not establish whether the value is empty or null |
| Zone transfers | Stub zone; transfer settings were not displayed. Last transfer result was 0 on both servers |
| Aging | Not applicable (stub zone) |
| No-refresh interval | Not applicable (stub zone) |
| Refresh interval | Not applicable (stub zone) |
| Master servers | `10.1.20.2` (EXT-DC12), `10.1.20.3` (EXT-DC13) |
| Primary nameservers in SOA responses | `10.1.30.3`: EXT-DC12; TT-DC12: EXT-DC13; `10.1.30.2`: EXT-DC13; TT-DC13: EXT-DC12 |
| Primary nameservers in local apex SOA records | TT-DC12: EXT-DC12; TT-DC13: EXT-DC12 |
| SOA serial | 31864 on all four query targets |
| SOA - refresh interval | 1 day |
| SOA - retry delay | 1 hour |
| SOA - expiration | 15 minutes |
| SOA - minimum TTL | 10 minutes |
| Last successful SOA check | TT-DC12: 12/11/2026 4:43:20 PM; TT-DC13: 12/11/2026 4:38:49 PM; time zone not specified |
| Last successful zone transfer | TT-DC12: 12/11/2026 12:13:21 PM; TT-DC13: 12/11/2026 12:08:49 PM; time zone not specified |
| DNS servers with successful zone-configuration queries | TT-DC12, TT-DC13 |
| Delegations | Not applicable; both servers reported the zone type as Stub |

The SOA query to TT-DC12 in Step 5 returned EXT-DC13 as the primary nameserver, while the local apex SOA record read from TT-DC12 in Step 7 named EXT-DC12. Both reported serial 31864. The query to TT-DC13 and its local apex SOA record both named EXT-DC12. This discrepancy is recorded without inferring a cause.

### AD locator records and domain controller address records

#### AD locator records

The site label `Technology-Toolbox-HQ` from the current domain controller inventory was used for site-specific queries, following the runbook assumption that AD site names match DNS locator labels.

| Locator records | Targets and ports | DNS servers |
| --- | --- | --- |
| General and DC-specific LDAP, including site-specific and site-specific DC-specific LDAP | TT-DC12 and TT-DC13, port 389 | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| PDC LDAP | TT-DC12, port 389 | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| General, DC-specific, and site-specific Kerberos | TT-DC12 and TT-DC13, port 88 | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| General and site-specific global catalog; general and site-specific LDAP global catalog | TT-DC12 and TT-DC13, port 3268 | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |

All returned SRV records had priority 0 and weight 100. TTLs were generally 600 seconds; one 599-second response was observed. No unexpected SRV targets or query failures were reported. DNS responses do not establish service availability.

#### Domain controller address records

| Domain controller | Record type | Addresses returned | DNS servers |
| --- | --- | --- | --- |
| TT-DC12 | A | `10.1.30.2` | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| TT-DC12 | AAAA | SOA response for `corp.technologytoolbox.com`; IPv6 address unverified | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| TT-DC13 | A | `10.1.30.3` | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| TT-DC13 | AAAA | SOA response for `corp.technologytoolbox.com`; IPv6 address unverified | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |

The AAAA queries returned SOA responses rather than AAAA records. IPv6 host addresses remain unverified; these responses do not establish that AAAA records are absent.

#### Directory System Agent (DSA) records

| Domain controller | DSA GUID | CNAME target | DNS servers |
| --- | --- | --- | --- |
| TT-DC12 | `9cf57757-9870-4b73-8568-3768ac15a701` | tt-dc12.corp.technologytoolbox.com | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |
| TT-DC13 | `120bd2b2-018d-4519-94ca-cea037ea450e` | tt-dc13.corp.technologytoolbox.com | TT-DC12, TT-DC13, EXT-DC12, EXT-DC13 |

These queries report DNS responses only and do not establish service availability.

### Phase 3 collection and verification

- **Collection timestamp recorded at start:** `2026-12-11T16:47:52-07:00`
- **Runbook:** [[RB-AD-003 - Phase-3 (DNS)|RB-AD-003]], revision `af2777e`
- **Executing account:** `TECHTOOLBOX\jjameson-admin`
- **Collection workstation:** `TT-ADMIN05.corp.technologytoolbox.com`
- **PowerShell module versions:** ActiveDirectory `1.0.1.0`, DnsClient `1.0.0.0`, DnsServer `2.0.0.0`
- **Forest/domain covered:** `corp.technologytoolbox.com` (`TECHTOOLBOX`)
- **Trust namespace:** the current trust target was `extranet.technologytoolbox.com`; NS and SOA responses confirmed it as a relevant DNS namespace. No unresolved trust targets were returned.
- **DNS server targets:** TT-DC12 and TT-DC13 were identified from current resolver settings and `corp`/`_msdcs` NS responses. EXT-DC12 and EXT-DC13 were named by the `extranet` NS responses, with additional A records mapping them to `10.1.20.2` and `10.1.20.3`. All four targets returned the selected locator, A/AAAA, and DSA queries; the initial NS/SOA queries used the resolver seed targets listed in the zone-apex table.
- **DNS server configuration scope:** server and zone configuration queries ran on TT-DC12 and TT-DC13, the DNS domain controllers in the forest being documented. External trusted-forest DNS server configuration is excluded by the runbook and will be documented for the corresponding forest.
- **Loopback resolver targets:** DNS client output listed `127.0.0.1` and `::1`; these were represented by the reporting controller FQDNs rather than queried from the workstation. No `fec0:0:0:ffff::` resolver addresses appeared in the current DNS client output.
- **Root hints:** root server names, addresses, and address record types were returned on both TT DNS servers. `UseRootHint` was `True`; this does not establish that root hints are used for a particular query.
- **SOA and apex records:** DNS responses supplied NS targets, SOA primary nameservers, and serials. Local apex SOA records exposed refresh, retry, expiration, and minimum-TTL values. The `extranet` SOA primary-name discrepancy between the TT-DC12 DNS response and its local apex record is recorded above.
- **AAAA coverage:** queries for TT-DC12 and TT-DC13 against all four DNS targets returned SOA responses rather than AAAA records; IPv6 host-address results remain unverified.
- **Other caveats:** `EnableRegistryBoot not applicable` warnings were returned on both TT servers. Primary-zone delegation queries succeeded with no delegation objects; delegation was not applicable to the `extranet` stub zone. Blank formatted values whose empty-versus-null status was not established are identified above.
- **Required query status:** all required query blocks were run. No query failures were reported. Fields not exposed by the returned output, the SOA primary-name discrepancy, and unverified IPv6 values are explicitly recorded above.
- **Overall status:** Phase 3 is complete for this forest based on the required queries in runbook revision `af2777e`; output limitations and the observed SOA discrepancy are recorded above.
