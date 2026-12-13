---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-13T09:03:54-07:00
---

## Forest profile

| Property                 | Value                      |
| ------------------------ | -------------------------- |
| Forest root NetBIOS name | TECHTOOLBOX                |
| Forest root DNS domain   | corp.technologytoolbox.com |
| Forest functional level  | Windows Server 2012        |
| Discovery status         | Phase 3 complete           |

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

TECHTOOLBOX has one trust relationship:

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
| corp.technologytoolbox.com | AD domain zone; primary, AD-integrated, secure dynamic updates |
| \_msdcs.corp.technologytoolbox.com | Forest locator zone; primary, AD-integrated, secure dynamic updates |
| extranet.technologytoolbox.com | AD-integrated stub zone for the trusted DNS namespace; master servers 10.1.20.2 and 10.1.20.3 |

### Domain controller DNS client configuration

#### DNS client interface-specific configuration

| Property | TT-DC12 | TT-DC13 |
| --- | --- | --- |
| Interface name | Management | Management |
| IPv4 DNS server addresses, in order | 10.1.30.3, 127.0.0.1 | 10.1.30.2, 127.0.0.1 |
| IPv6 DNS server addresses | ::1 | ::1 |
| For resolution of unqualified names | Not reported by the collection query | Not reported by the collection query |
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

| Property | TT-DC12 | TT-DC13 |
| --- | --- | --- |
| Interfaces to listen on | fe80::67a3:b488:c47d:1cdc; 10.1.30.2 | fe80::bae9:2d19:b35c:ed2a; 10.1.30.3 |
| Forwarders | 192.168.10.1 | 192.168.10.1 |
| Number of seconds before forward queries time out | 3 seconds | 3 seconds |
| Use root hints if no forwarders are available | Yes | Yes |
| DNS recursion - Enabled | Yes | Yes |
| DNS recursion - Additional timeout | 4 seconds | 4 seconds |
| DNS recursion - Retry interval | 3 seconds | 3 seconds |
| DNS recursion - Timeout | 8 seconds | 8 seconds |
| DNS recursion - Secure response | Yes | Yes |
| Enable BIND secondaries | No | No |
| Fail on load if bad zone data | Not reported by the selected collection properties | Not reported by the selected collection properties |
| Enable round robin | Yes | Yes |
| Enable netmask ordering | Yes | Yes |
| Secure cache against pollution | Yes | Yes |
| Enable DNSSEC validation for remote responses | Yes | Yes |
| Name checking | Multibyte (UTF8) (2) | Multibyte (UTF8) (2) |
| Load zone data on startup | From Active Directory and registry (3) | From Active Directory and registry (3) |
| Strict file parsing | No | No |
| Enable IPv6 | Yes | Yes |
| Directory partitions enabled | Yes | Yes |
| Enable automatic scavenging of stale records | No | No |
| Scavenging no-refresh interval | 7 days | 7 days |
| Scavenging refresh interval | 7 days | 7 days |
| Scavenging period | 0 seconds | 0 seconds |
| Last scavenging time | No value displayed | No value displayed |
| Event logging | All events (4) | All events (4) |
| Packet and query diagnostic flags | No for all queried flags | No for all queried flags |
| Monitoring - simple query | Not reported by the selected collection properties | Not reported by the selected collection properties |
| Monitoring - recursive query | Not reported by the selected collection properties | Not reported by the selected collection properties |
| Save logs to persistent storage | No | No |
| Enable logging to file | Yes | Yes |
| Log file path | No value displayed; blank versus null was not distinguished in captured output | No value displayed; blank versus null was not distinguished in captured output |
| Maximum log file size | 500000000 bytes | 500000000 bytes |

Forwarder reordering was enabled on both DNS servers; the reported reordered forwarder list was `192.168.10.1` on each.

`Get-DnsServerSetting` also returned the warning `EnableRegistryBoot not applicable on DNS Server ... version` for both servers. The selected settings were returned; this warning was not treated as a failed query. The collected `EnableDnsSec` value is recorded as returned and is not interpreted beyond that property.

#### Root hints

Both servers returned the same root-hint name servers and addresses:

| Root server         | Address returned    | Record type | DNS servers      |
| ------------------- | ------------------- | ----------- | ---------------- |
| a.root-servers.net. | 2001:503:ba3e::2:30 | AAAA        | TT-DC12, TT-DC13 |
| b.root-servers.net. | 2001:500:84::b      | AAAA        | TT-DC12, TT-DC13 |
| c.root-servers.net. | 192.33.4.12         | A           | TT-DC12, TT-DC13 |
| d.root-servers.net. | 199.7.91.13         | A           | TT-DC12, TT-DC13 |
| e.root-servers.net. | 192.203.230.10      | A           | TT-DC12, TT-DC13 |
| f.root-servers.net. | 192.5.5.241         | A           | TT-DC12, TT-DC13 |
| g.root-servers.net. | 192.112.36.4        | A           | TT-DC12, TT-DC13 |
| h.root-servers.net. | 128.63.2.53         | A           | TT-DC12, TT-DC13 |
| i.root-servers.net. | 192.36.148.17       | A           | TT-DC12, TT-DC13 |
| j.root-servers.net. | 192.58.128.30       | A           | TT-DC12, TT-DC13 |
| k.root-servers.net. | 193.0.14.129        | A           | TT-DC12, TT-DC13 |
| l.root-servers.net. | 199.7.83.42         | A           | TT-DC12, TT-DC13 |
| m.root-servers.net. | 202.12.27.33        | A           | TT-DC12, TT-DC13 |

Root hints are configured fallback data; this collection does not establish that they are used for a particular query.

### DNS zone configuration

#### Name servers (zone apex NS responses)

| Zone | Name servers returned | DNS servers |
| --- | --- | --- |
| corp.technologytoolbox.com | TT-DC12, TT-DC13 | TT-DC12, TT-DC13 |
| \_msdcs.corp.technologytoolbox.com | TT-DC12, TT-DC13 | TT-DC12, TT-DC13 |
| extranet.technologytoolbox.com | ext-dc12, ext-dc13 | TT-DC12, TT-DC13 |

#### Zone: corp.technologytoolbox.com

| Property | Value |
| --- | --- |
| Type | Primary |
| AD-integrated | Yes |
| Directory partition | MicrosoftDNS |
| Replication scope | Legacy |
| Dynamic updates | Secure |
| Zone transfers | Secure secondaries: NoTransfer |
| Aging | Disabled on TT-DC12 and TT-DC13 |
| No-refresh interval | 7 days |
| Refresh interval | 7 days |
| Master servers | Not applicable to this primary zone |
| Primary nameservers | TT-DC12: tt-dc12.corp.technologytoolbox.com.; TT-DC13: tt-dc13.corp.technologytoolbox.com. |
| SOA refresh interval | 15 minutes |
| SOA retry delay | 10 minutes |
| SOA expiration | 1 day |
| SOA minimum TTL | 1 hour |
| SOA serial number | 112164 |
| DNS servers | TT-DC12, TT-DC13 |

Both local DNS servers returned no delegation objects for this primary zone.

#### Zone: \_msdcs.corp.technologytoolbox.com

| Property | Value |
| --- | --- |
| Type | Primary |
| AD-integrated | Yes |
| Directory partition | ForestDnsZones.corp.technologytoolbox.com |
| Replication scope | Forest |
| Dynamic updates | Secure |
| Zone transfers | Secure secondaries: NoTransfer |
| Aging | Disabled on TT-DC12 and TT-DC13 |
| No-refresh interval | 7 days |
| Refresh interval | 7 days |
| Master servers | Not applicable to this primary zone |
| Primary nameservers | TT-DC12: tt-dc12.corp.technologytoolbox.com.; TT-DC13: tt-dc13.corp.technologytoolbox.com. |
| SOA refresh interval | 15 minutes |
| SOA retry delay | 10 minutes |
| SOA expiration | 1 day |
| SOA minimum TTL | 1 hour |
| SOA serial number | 5382 |
| DNS servers | TT-DC12, TT-DC13 |

Both local DNS servers returned no delegation objects for this primary zone.

#### Zone: extranet.technologytoolbox.com

| Property | Value |
| --- | --- |
| Type | Stub |
| AD-integrated | Yes |
| Directory partition | DomainDnsZones.corp.technologytoolbox.com |
| Replication scope | Domain |
| Dynamic updates | No value displayed; blank versus null was not distinguished in captured output |
| Zone transfers | Not applicable to the stub zone |
| Aging | Not queried; the zone is not primary |
| No-refresh interval | Not queried; the zone is not primary |
| Refresh interval | Not queried; the zone is not primary |
| Master servers | 10.1.20.2, 10.1.20.3 |
| Primary nameservers | TT-DC12: ext-dc12.extranet.technologytoolbox.com.; TT-DC13: ext-dc13.extranet.technologytoolbox.com. |
| SOA refresh interval | 15 minutes |
| SOA retry delay | 10 minutes |
| SOA expiration | 1 day |
| SOA minimum TTL | 1 hour |
| SOA serial number | 31868 |
| DNS servers | TT-DC12, TT-DC13 |

Delegation was not applicable because this zone is a stub zone. The collected zone properties reported last successful transfer times of 12/12/2026 12:13:21 PM on TT-DC12 and 12/12/2026 12:23:48 PM on TT-DC13; the corresponding `LastZoneTransferResult` values were `0` and `4294967295`. The output did not include a time zone for these server-reported times, and no interpretation is inferred from the result values.

The `Resolve-DnsName` SOA responses for this namespace reported `ext-dc13` from TT-DC12/10.1.30.2 and `ext-dc12` from TT-DC13/10.1.30.3. The local zone SOA record queries instead reported `ext-dc12` on TT-DC12 and `ext-dc13` on TT-DC13. This difference is recorded without an inferred cause.

### AD locator records and domain controller address records

#### AD locator records

| Locator records | Targets and ports | DNS servers |
| --- | --- | --- |
| General and DC-specific LDAP, including site-specific and site-specific DC-specific LDAP | TT-DC12 and TT-DC13; port 389 | All eight targets listed in Phase 3 collection and verification |
| PDC LDAP | TT-DC12; port 389 | All eight targets listed in Phase 3 collection and verification |
| General, DC-specific, and site-specific Kerberos | TT-DC12 and TT-DC13; port 88 | All eight targets listed in Phase 3 collection and verification |
| General and site-specific global catalog; general and site-specific LDAP global catalog | TT-DC12 and TT-DC13; port 3268 | All eight targets listed in Phase 3 collection and verification |

Returned SRV records used priority `0` and weight `100`. The selected site label was `Technology-Toolbox-HQ`. All queried targets returned the listed locator records. DNS responses do not establish that the advertised services are reachable or healthy.

#### Domain controller address records

| Domain controller | Record type | Addresses returned | DNS servers |
| --- | --- | --- | --- |
| TT-DC12 | A | 10.1.30.2 | All eight targets listed in Phase 3 collection and verification |
| TT-DC12 | AAAA | No records returned; SOA was returned in the Authority section | All eight targets listed in Phase 3 collection and verification |
| TT-DC13 | A | 10.1.30.3 | All eight targets listed in Phase 3 collection and verification |
| TT-DC13 | AAAA | No records returned; SOA was returned in the Authority section | All eight targets listed in Phase 3 collection and verification |

#### Directory System Agent (DSA) records

| Domain controller | DSA GUID | CNAME target | DNS servers |
| --- | --- | --- | --- |
| TT-DC12 | 9cf57757-9870-4b73-8566-3768ac15a701 | tt-dc12.corp.technologytoolbox.com | All eight targets listed in Phase 3 collection and verification |
| TT-DC13 | 120bd2b2-018d-4519-94ca-cea037ea450e | tt-dc13.corp.technologytoolbox.com | All eight targets listed in Phase 3 collection and verification |

### Phase 3 collection and verification

- **Collection timestamp recorded at start:** `2026-12-12T15:50:00-07:00`
- **Runbook:** [[RB-AD-003 - Phase-3 (DNS)|RB-AD-003]], revision `1d9dcf4`
- **Executing account:** `TECHTOOLBOX\jjameson-admin`
- **Collection workstation:** `TT-ADMIN05.corp.technologytoolbox.com`
- **PowerShell module versions:** ActiveDirectory `1.0.1.0`; DnsClient `1.0.0.0`; DnsServer `2.0.0.0`
- **Forest and domain covered:** `corp.technologytoolbox.com` (TECHTOOLBOX)
- **Trust namespace:** `extranet.technologytoolbox.com`; no unresolved trust targets were returned
- **DNS query targets:** `10.1.30.3`, `TT-DC12.corp.technologytoolbox.com`, `10.1.30.2`, `TT-DC13.corp.technologytoolbox.com`, `ext-dc12.extranet.technologytoolbox.com`, `ext-dc13.extranet.technologytoolbox.com`, `10.1.20.2`, and `10.1.20.3`. These were drawn from domain controller resolver settings, returned NS targets, and the stub-zone master-server list.
- **Queries:** Required collection queries completed for the documented scope without reported query failures. Both remote DNS client queries succeeded over the approved remoting path.
- **Warnings and caveats:** `Get-DnsServerSetting` reported `EnableRegistryBoot not applicable` on both servers. The DNS query and local stub-zone SOA primary-server values differed as described above; no cause was established. Blank output values were not interpreted as null or empty strings when the captured output did not distinguish them.
