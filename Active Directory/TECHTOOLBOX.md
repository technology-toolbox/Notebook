---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-15T07:02:50-07:00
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
- **Initial Phase 3 queries:** completed without connectivity or access errors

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

Both domain controllers appeared in the domain's NS records. DNS server configuration queries also succeeded against both.

#### Trusts

TECHTOOLBOX has one trust relationship:

| Property               | Value                                   |
| ---------------------- | --------------------------------------- |
| This domain            | corp.technologytoolbox.com              |
| Other domain           | extranet.technologytoolbox.com          |
| Trust type             | Windows domain running Active Directory |
| Direction              | Incoming                                |
| Relevant DNS namespace | extranet.technologytoolbox.com          |

#### DNS zones relevant to Active Directory

| Zone | Purpose | Replication scope | Notes |
| --- | --- | --- | --- |
| \_msdcs.corp.technologytoolbox.com | Hosts SRV, CNAME, and A records required for domain controller location and replication | **Forest-wide** (All DNS servers in the forest) | Must remain forest-wide so all domains can locate DCs and Global Catalogs |
| corp.technologytoolbox.com | Hosts internal domain-joined computers, domain-specific SRV records, and private app records | **Domain-wide** (All DNS servers in the domain) | Forest root domain |
| extranet.technologytoolbox.com | Hosts records for partner-facing, DMZ, or remote-access services | N/A | Trusted DNS namespace represented by an AD-integrated stub zone |

### Domain controller DNS client configuration

#### DNS client interface-specific configuration

| Property | TT-DC12 | TT-DC13 |
| --- | --- | --- |
| Interface name | Management | Management |
| IPv4 DNS server addresses, in order | 10.1.30.3, 127.0.0.1 | 10.1.30.2, 127.0.0.1 |
| IPv6 DNS server addresses | ::1 | ::1 |
| DNS suffix for this connection | (blank) | (blank) |
| Register this connection's addresses in DNS | Yes | Yes |
| Use this connection's DNS suffix in DNS registration | No | No |

#### DNS client global configuration

| Property | TT-DC12 | TT-DC13 |
| --- | --- | --- |
| Append primary and connection-specific DNS suffixes | Yes | Yes |
| DNS suffixes to append | corp.technologytoolbox.com | corp.technologytoolbox.com |
| Use suffix search list | Yes | Yes |
| Suffix search list | corp.technologytoolbox.com | corp.technologytoolbox.com |
| Append parent suffixes of the primary DNS suffix | Yes | Yes |
| Use devolution | Yes | Yes |
| Devolution level | 0 | 0 |

The DNS client queries succeeded on both domain controllers. Pseudo-interface entries were excluded. Loopback resolver addresses are local to the domain controller that reported them.

### DNS server configuration

| Property | TT-DC12 | TT-DC13 |
| --- | --- | --- |
| Interfaces to listen on | All IP addresses | All IP addresses |
| Forwarders | 192.168.10.1 | 192.168.10.1 |
| Number of seconds before forward queries time out | 3 seconds | 3 seconds |
| Use root hints if no forwarders are available | Yes | Yes |
| DNS recursion - Enabled | Yes | Yes |
| DNS recursion - Additional timeout | 4 seconds | 4 seconds |
| DNS recursion - Retry interval | 3 seconds | 3 seconds |
| DNS recursion - Timeout | 8 seconds | 8 seconds |
| DNS recursion - Secure response | Yes | Yes |
| Enable BIND secondaries | No | No |
| Fail on load if bad zone data | No | No |
| Enable round robin | Yes | Yes |
| Enable netmask ordering | Yes | Yes |
| Secure cache against pollution | Yes | Yes |
| Enable DNSSEC validation for remote responses | Yes | Yes |
| Name checking | Multibyte (UTF8) (2) | Multibyte (UTF8) (2) |
| Load zone data on startup | From Active Directory and registry (3) | From Active Directory and registry (3) |
| Enable automatic scavenging of stale records | No | No |
| Scavenging period | 0 seconds | 0 seconds |
| Log packets for debugging | No | No |
| Event logging | All events (4) | All events (4) |
| Enable IPv6 | Yes | Yes |
| Directory partitions enabled | Yes | Yes |
| Log file path | (blank) | (blank) |
| Maximum log file size | 500000000 bytes | 500000000 bytes |

The listening-address properties `ListeningIPAddress` and `AllIPAddress` matched on each server, so the summary reports `All IP addresses`. Forwarder addresses use `ReorderedIPAddress` because reordering is enabled. All packet and query debug-logging flags returned `False`; file logging being enabled does not mean packet debugging is enabled.

#### Root hints

| Root server         | Address returned    | Record type | DNS responders   |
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

Root hints are configured fallback data; these results do not establish that a root hint was used for a particular query.

### DNS zone configuration

#### Name servers (zone apex NS responses)

| Zone | Name servers (NS set) | DNS responders |
| --- | --- | --- |
| \_msdcs.corp.technologytoolbox.com | tt-dc12.corp.technologytoolbox.com., tt-dc13.corp.technologytoolbox.com. | TT-DC12, TT-DC13 |
| corp.technologytoolbox.com | tt-dc12.corp.technologytoolbox.com., tt-dc13.corp.technologytoolbox.com. | TT-DC12, TT-DC13 |
| extranet.technologytoolbox.com | ext-dc12.extranet.technologytoolbox.com., ext-dc13.extranet.technologytoolbox.com. | TT-DC12, TT-DC13 |

Both TECHTOOLBOX DNS responders returned the same apex NS set for each zone.

#### Zone: \_msdcs.corp.technologytoolbox.com

| Property | Value |
| --- | --- |
| Type | Primary |
| AD-integrated | Yes |
| Directory partition | ForestDnsZones.corp.technologytoolbox.com |
| Replication scope | Forest |
| Dynamic updates | Secure |
| Zone transfers - allow zone transfers | No |
| Zone transfers - secondary servers | (none) |
| Zone transfers - automatically notify | No |
| Zone transfers - notify servers | (none) |
| Aging | No |
| No-refresh interval | 7 days |
| Refresh interval | 7 days |
| Master servers | (none) |
| Primary nameservers | TT-DC12: tt-dc12.corp.technologytoolbox.com.; TT-DC13: tt-dc13.corp.technologytoolbox.com. |
| SOA - refresh interval | 15 minutes |
| SOA - retry delay | 10 minutes |
| SOA - expiration | 1 day |
| SOA - minimum TTL | 1 hour |
| DNS responders | TT-DC12, TT-DC13 |

Both responders returned serial number `5382`. Each server's direct zone query reported itself as the SOA primary server.

#### Zone: corp.technologytoolbox.com

| Property | Value |
| --- | --- |
| Type | Primary |
| AD-integrated | Yes |
| Directory partition | MicrosoftDNS |
| Replication scope | Legacy |
| Dynamic updates | Secure |
| Zone transfers - allow zone transfers | No |
| Zone transfers - secondary servers | (none) |
| Zone transfers - automatically notify | No |
| Zone transfers - notify servers | (none) |
| Aging | No |
| No-refresh interval | 7 days |
| Refresh interval | 7 days |
| Master servers | (none) |
| Primary nameservers | TT-DC12: tt-dc12.corp.technologytoolbox.com.; TT-DC13: tt-dc13.corp.technologytoolbox.com. |
| SOA - refresh interval | 15 minutes |
| SOA - retry delay | 10 minutes |
| SOA - expiration | 1 day |
| SOA - minimum TTL | 1 hour |
| DNS responders | TT-DC12, TT-DC13 |

Both responders returned serial number `112175`. Each server's direct zone query reported itself as the SOA primary server.

#### Zone: extranet.technologytoolbox.com

| Property | Value |
| --- | --- |
| Type | Stub |
| AD-integrated | Yes |
| Directory partition | DomainDnsZones.corp.technologytoolbox.com |
| Replication scope | Domain |
| Dynamic updates | (blank) |
| Zone transfers - allow zone transfers | N/A (stub zone) |
| Zone transfers - secondary servers | N/A (stub zone) |
| Zone transfers - automatically notify | N/A (stub zone) |
| Zone transfers - notify servers | N/A (stub zone) |
| Aging | N/A (stub zone) |
| No-refresh interval | N/A (stub zone) |
| Refresh interval | N/A (stub zone) |
| Master servers | 10.1.20.2, 10.1.20.3 |
| Primary nameservers | TT-DC12: ext-dc13.extranet.technologytoolbox.com.; TT-DC13: ext-dc13.extranet.technologytoolbox.com. |
| SOA - refresh interval | 15 minutes |
| SOA - retry delay | 10 minutes |
| SOA - expiration | 1 day |
| SOA - minimum TTL | 1 hour |
| DNS responders | TT-DC12, TT-DC13 |

Both responders returned serial number `31876`. The SOA primary server was `ext-dc13.extranet.technologytoolbox.com.`. Delegation queries were not applicable to this stub zone.

### AD locator records and domain controller address records

#### AD locator records

All six configured DNS targets returned the listed SRV records. Each record had priority `0` and weight `100`; returned TTLs ranged from 597 to 600 seconds.

| Locator records | Targets and ports | DNS responders |
| --- | --- | --- |
| General and DC-specific LDAP, including site-specific and site-specific DC-specific LDAP | `_ldap._tcp.corp.technologytoolbox.com`, `_ldap._tcp.dc._msdcs.corp.technologytoolbox.com`, `_ldap._tcp.Technology-Toolbox-HQ._sites.corp.technologytoolbox.com`, and `_ldap._tcp.Technology-Toolbox-HQ._sites.dc._msdcs.corp.technologytoolbox.com`: TT-DC12 and TT-DC13, port 389 | 10.1.20.2, 10.1.20.3, ext-dc12, ext-dc13, TT-DC12, TT-DC13 |
| PDC LDAP | `_ldap._tcp.pdc._msdcs.corp.technologytoolbox.com`: TT-DC12, port 389 | 10.1.20.2, 10.1.20.3, ext-dc12, ext-dc13, TT-DC12, TT-DC13 |
| General, DC-specific, and site-specific Kerberos | `_kerberos._tcp.corp.technologytoolbox.com`, `_kerberos._tcp.dc._msdcs.corp.technologytoolbox.com`, and `_kerberos._tcp.Technology-Toolbox-HQ._sites.corp.technologytoolbox.com`: TT-DC12 and TT-DC13, port 88 | 10.1.20.2, 10.1.20.3, ext-dc12, ext-dc13, TT-DC12, TT-DC13 |
| General and site-specific global catalog; general and site-specific LDAP global catalog | `_gc._tcp.corp.technologytoolbox.com`, `_gc._tcp.Technology-Toolbox-HQ._sites.corp.technologytoolbox.com`, `_ldap._tcp.gc._msdcs.corp.technologytoolbox.com`, and `_ldap._tcp.Technology-Toolbox-HQ._sites.gc._msdcs.corp.technologytoolbox.com`: TT-DC12 and TT-DC13, port 3268 | 10.1.20.2, 10.1.20.3, ext-dc12, ext-dc13, TT-DC12, TT-DC13 |

#### Domain controller address records

| Domain controller | Record type | Addresses returned | DNS responders |
| --- | --- | --- | --- |
| TT-DC12 | A | 10.1.30.2 | 10.1.20.2, 10.1.20.3, 10.1.30.2, 10.1.30.3, 192.168.10.1, ext-dc12, ext-dc13, TT-DC12, TT-DC13 |
| TT-DC12 | AAAA | No records returned | 10.1.20.2, 10.1.20.3, 10.1.30.2, 10.1.30.3, 192.168.10.1, ext-dc12, ext-dc13, TT-DC12, TT-DC13 |
| TT-DC13 | A | 10.1.30.3 | 10.1.20.2, 10.1.20.3, 10.1.30.2, 10.1.30.3, 192.168.10.1, ext-dc12, ext-dc13, TT-DC12, TT-DC13 |
| TT-DC13 | AAAA | No records returned | 10.1.20.2, 10.1.20.3, 10.1.30.2, 10.1.30.3, 192.168.10.1, ext-dc12, ext-dc13, TT-DC12, TT-DC13 |

For both domain controllers, the AAAA queries returned an SOA record in the Authority section and no AAAA record in the Answer section.

#### Directory System Agent (DSA) records

| Domain controller | DSA GUID | CNAME target | DNS responders |
| --- | --- | --- | --- |
| TT-DC12 | `9cf57757-9870-4b73-8566-3768ac15a701` | tt-dc12.corp.technologytoolbox.com. | 10.1.20.2, 10.1.20.3, ext-dc12, ext-dc13, TT-DC12, TT-DC13 |
| TT-DC13 | `120bd2b2-018d-4519-94ca-cea037ea450e` | tt-dc13.corp.technologytoolbox.com. | 10.1.20.2, 10.1.20.3, ext-dc12, ext-dc13, TT-DC12, TT-DC13 |

#### DNS endpoint name and address reconciliation

| DNS endpoint FQDN | Candidate IP | Evidence source | Record type | Result | DNS responders | Status |
| --- | --- | --- | --- | --- | --- | --- |
| ext-dc12.extranet.technologytoolbox.com | 10.1.20.2 | Stub-zone master server address; PTR candidate | A | 10.1.20.2 | 10.1.20.2, 10.1.20.3, 10.1.30.2, 10.1.30.3, 192.168.10.1, ext-dc12, ext-dc13, TT-DC12, TT-DC13 | Verified DNS record association |
| ext-dc12.extranet.technologytoolbox.com | 10.1.20.2 | PTR lookup; forward-confirmed by A response | PTR | ext-dc12.extranet.technologytoolbox.com | 10.1.20.2, 10.1.20.3, ext-dc12, ext-dc13 | Verified DNS record association |
| No PTR name returned | 10.1.20.2 | PTR lookup | PTR | DNS name does not exist | 10.1.30.2, 10.1.30.3, 192.168.10.1, TT-DC12, TT-DC13 | Unknown |
| ext-dc12.extranet.technologytoolbox.com | 10.1.20.2 | Known endpoint FQDN | AAAA | No AAAA records returned | 10.1.20.2, 10.1.20.3, 10.1.30.2, 10.1.30.3, 192.168.10.1, ext-dc12, ext-dc13, TT-DC12, TT-DC13 | Unknown |
| ext-dc13.extranet.technologytoolbox.com | 10.1.20.3 | Stub-zone master server address; PTR candidate | A | 10.1.20.3 | 10.1.20.2, 10.1.20.3, 10.1.30.2, 10.1.30.3, 192.168.10.1, ext-dc12, ext-dc13, TT-DC12, TT-DC13 | Verified DNS record association |
| ext-dc13.extranet.technologytoolbox.com | 10.1.20.3 | PTR lookup; forward-confirmed by A response | PTR | ext-dc13.extranet.technologytoolbox.com | 10.1.20.2, 10.1.20.3, ext-dc12, ext-dc13 | Verified DNS record association |
| No PTR name returned | 10.1.20.3 | PTR lookup | PTR | DNS name does not exist | 10.1.30.2, 10.1.30.3, 192.168.10.1, TT-DC12, TT-DC13 | Unknown |
| ext-dc13.extranet.technologytoolbox.com | 10.1.20.3 | Known endpoint FQDN | AAAA | No AAAA records returned | 10.1.20.2, 10.1.20.3, 10.1.30.2, 10.1.30.3, 192.168.10.1, ext-dc12, ext-dc13, TT-DC12, TT-DC13 | Unknown |
| fw01.corp.technologytoolbox.com | 192.168.10.1 | DNS forwarder address; PTR candidate | A | 192.168.10.1 | 10.1.20.2, 10.1.20.3, 10.1.30.2, 10.1.30.3, 192.168.10.1, ext-dc12, ext-dc13, TT-DC12, TT-DC13 | Verified DNS record association |
| fw01.corp.technologytoolbox.com | 192.168.10.1 | PTR lookup | PTR | fw01.corp.technologytoolbox.com | 10.1.30.2, 10.1.30.3, TT-DC12, TT-DC13 | Discrepancy |
| fw01.corp.technologytoolbox.com | 192.168.10.1 | Known endpoint FQDN | AAAA | No AAAA records returned | 10.1.20.2, 10.1.20.3, 10.1.30.2, 10.1.30.3, 192.168.10.1, ext-dc12, ext-dc13, TT-DC12, TT-DC13 | Unknown |
| fw01.corp.techtoolbox.us | 192.168.10.1 | DNS forwarder address; PTR candidate | A | 192.168.10.1 | 10.1.20.2, 10.1.20.3, 10.1.30.2, 10.1.30.3, 192.168.10.1, ext-dc12, ext-dc13, TT-DC12, TT-DC13 | Verified DNS record association |
| fw01.corp.techtoolbox.us | 192.168.10.1 | PTR lookup | PTR | fw01.corp.techtoolbox.us | 10.1.20.2, 10.1.20.3, 192.168.10.1, ext-dc12, ext-dc13 | Discrepancy |
| fw01.corp.techtoolbox.us | 192.168.10.1 | Known endpoint FQDN | AAAA | No AAAA records returned | 10.1.20.2, 10.1.20.3, 10.1.30.2, 10.1.30.3, 192.168.10.1, ext-dc12, ext-dc13, TT-DC12, TT-DC13 | Unknown |

The A records for `ext-dc12` and `ext-dc13` returned the matching stub-zone master IPs from all nine responders. PTR queries for `10.1.20.2` and `10.1.20.3` returned the corresponding EXTRANET names from `10.1.20.2`, `10.1.20.3`, `ext-dc12`, and `ext-dc13`; the other listed responders returned the DNS negative response `DNS name does not exist`. These negative responses did not invalidate the matching forward records.

PTR queries for `192.168.10.1` returned two different names by responder: `fw01.corp.technologytoolbox.com` from `10.1.30.2`, `10.1.30.3`, `TT-DC12`, and `TT-DC13`; and `fw01.corp.techtoolbox.us` from `10.1.20.2`, `10.1.20.3`, `192.168.10.1`, `ext-dc12`, and `ext-dc13`. A queries for both candidate names returned `192.168.10.1` from all nine responders. The forward DNS associations are verified, but the inconsistent PTR results are recorded as a discrepancy; no canonical name is inferred. No AAAA records were returned for these endpoint FQDNs. These DNS record associations do not verify host interface configuration or service health.

The follow-up endpoint reconciliation used Step 9 of the working copy of [[RB-AD-003 - Phase-3 (DNS)|RB-AD-003]]. Its execution timestamp and committed runbook revision were not provided. The supplied results contained DNS negative PTR responses but no connectivity or access errors.

#### Phase 3 collection and verification

- **Collection timestamp recorded at start:** `2026-12-15T04:48:45-07:00`
- **Runbook:** [[RB-AD-003 - Phase-3 (DNS)|RB-AD-003]], revision `3508508`
- **Forest/domain covered:** TECHTOOLBOX / `corp.technologytoolbox.com`
- **Executing account:** `TECHTOOLBOX\jjameson-admin`
- **Collection workstation:** `TT-ADMIN05.corp.technologytoolbox.com`
- **PowerShell module versions:** ActiveDirectory `1.0.1.0`, DnsClient `1.0.0.0`, DnsServer `2.0.0.0`
- **Required queries:** completed for this forest without reported errors

The only warnings were the documented `EnableRegistryBoot` not-applicable warnings from `Get-DnsServerSetting`; they were ignored as instructed by the runbook. The operator confirmed that the PowerShell remoting path to both domain controllers was already approved.

The current-phase trust target and dotted DNS namespace candidate were both `extranet.technologytoolbox.com`. No unresolved or single-label trust targets were returned.

The DNS query targets were `tt-dc12.corp.technologytoolbox.com`, `tt-dc13.corp.technologytoolbox.com`, `ext-dc12.extranet.technologytoolbox.com`, `ext-dc13.extranet.technologytoolbox.com`, `10.1.20.2`, and `10.1.20.3`. Evidence included domain-controller DNS client resolver settings, domain and zone-apex NS responses, and the stub zone's configured master servers. The relationship between `10.1.20.2` / `10.1.20.3` and the two EXTRANET hostnames had not been independently verified during the initial collection; the follow-up endpoint reconciliation below verifies these as DNS record associations only.

The runbook's site-label assumption was used: the domain controller site value `Technology-Toolbox-HQ` was queried as the AD locator site label. That equivalence was not independently validated. DNS responses do not establish that the advertised services are reachable or healthy.

SOA queries and direct zone queries reported different primary server names for the `_msdcs` and root-domain zones depending on which TECHTOOLBOX DNS server was queried; the respective serial numbers matched across responders. This records the observed answers without inferring a cause. No required query was reported failed or unrun in the initial collection. The follow-up endpoint reconciliation's DNS negative PTR responses are documented above; no connectivity or access errors were included in the supplied results.
