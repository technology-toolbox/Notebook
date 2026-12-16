---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-16T11:50:29-07:00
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

| Host | Site | Global catalog | Listed in domain NS response |
| --- | --- | --- | --- |
| TT-DC12 | Technology-Toolbox-HQ | Yes | Yes |
| TT-DC13 | Technology-Toolbox-HQ | Yes | Yes |

Both domain controllers appeared in the successful NS response for `corp.technologytoolbox.com`. This NS listing is candidate evidence and does not by itself establish the DNS Server role.

#### Trusts

TECHTOOLBOX has 1 trust relationship:

| Property               | Value                                   |
| ---------------------- | --------------------------------------- |
| This domain            | corp.technologytoolbox.com              |
| Other domain           | extranet.technologytoolbox.com          |
| Trust type             | Windows domain running Active Directory |
| Direction              | Incoming                                |
| Relevant DNS namespace | extranet.technologytoolbox.com          |

The trust target is a dotted DNS namespace candidate. Current-phase evidence confirmed an AD-integrated stub zone for that namespace.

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
| Append primary and connection specific DNS suffixes | Yes | Yes |
| DNS suffixes to append | corp.technologytoolbox.com | corp.technologytoolbox.com |
| Use suffix search list | Yes | Yes |
| Suffix search list | corp.technologytoolbox.com | corp.technologytoolbox.com |
| Append parent suffixes of the primary DNS suffix | Yes | Yes |
| Use devolution | Yes | Yes |
| Devolution level | 0 | 0 |

### DNS server configuration

The DNS Server configuration queries returned settings for both domain controllers, supporting their identification as DNS servers. The server settings reported `ListeningIPAddress` and `AllIPAddress` as identical on each server; the table uses `All IP addresses` as specified by the runbook.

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

The returned root hints were identical on both domain controllers:

| Root server | Address returned | Record type | DNS server configuration sources |
| --- | --- | --- | --- |
| a.root-servers.net. | 2001:503:ba3e::2:30 | AAAA | TT-DC12, TT-DC13 |
| b.root-servers.net. | 2001:500:84::b | AAAA | TT-DC12, TT-DC13 |
| c.root-servers.net. | 192.33.4.12 | A | TT-DC12, TT-DC13 |
| d.root-servers.net. | 199.7.91.13 | A | TT-DC12, TT-DC13 |
| e.root-servers.net. | 192.203.230.10 | A | TT-DC12, TT-DC13 |
| f.root-servers.net. | 192.5.5.241 | A | TT-DC12, TT-DC13 |
| g.root-servers.net. | 192.112.36.4 | A | TT-DC12, TT-DC13 |
| h.root-servers.net. | 128.63.2.53 | A | TT-DC12, TT-DC13 |
| i.root-servers.net. | 192.36.148.17 | A | TT-DC12, TT-DC13 |
| j.root-servers.net. | 192.58.128.30 | A | TT-DC12, TT-DC13 |
| k.root-servers.net. | 193.0.14.129 | A | TT-DC12, TT-DC13 |
| l.root-servers.net. | 199.7.83.42 | A | TT-DC12, TT-DC13 |
| m.root-servers.net. | 202.12.27.33 | A | TT-DC12, TT-DC13 |

Root hints are configured fallback data; this collection does not establish that they are used for any particular query. Packet and query diagnostic flags were all `False`; file logging was enabled, with no log file path returned.

### DNS zone configuration

#### Name servers (zone apex NS records)

| Zone | Name servers (NS set) | DNS server configuration sources |
| --- | --- | --- |
| \_msdcs.corp.technologytoolbox.com | tt-dc12.corp.technologytoolbox.com, tt-dc13.corp.technologytoolbox.com | TT-DC12, TT-DC13 |
| corp.technologytoolbox.com | tt-dc12.corp.technologytoolbox.com, tt-dc13.corp.technologytoolbox.com | TT-DC12, TT-DC13 |
| extranet.technologytoolbox.com | ext-dc12.extranet.technologytoolbox.com, ext-dc13.extranet.technologytoolbox.com | TT-DC12, TT-DC13 |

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
| Primary nameservers | TT-DC12: tt-dc12.corp.technologytoolbox.com; TT-DC13: tt-dc13.corp.technologytoolbox.com |
| SOA - refresh interval | 15 minutes |
| SOA - retry delay | 10 minutes |
| SOA - expiration | 1 day |
| SOA - minimum TTL | 1 hour |
| DNS server configuration sources | TT-DC12, TT-DC13 |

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
| Primary nameservers | TT-DC12: tt-dc12.corp.technologytoolbox.com; TT-DC13: tt-dc13.corp.technologytoolbox.com |
| SOA - refresh interval | 15 minutes |
| SOA - retry delay | 10 minutes |
| SOA - expiration | 1 day |
| SOA - minimum TTL | 1 hour |
| DNS server configuration sources | TT-DC12, TT-DC13 |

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
| Primary nameservers | TT-DC12: ext-dc12.extranet.technologytoolbox.com; TT-DC13: ext-dc13.extranet.technologytoolbox.com |
| SOA - refresh interval | 15 minutes |
| SOA - retry delay | 10 minutes |
| SOA - expiration | 1 day |
| SOA - minimum TTL | 1 hour |
| DNS server configuration sources | TT-DC12, TT-DC13 |

Both primary zones returned successful delegation queries with no delegation objects. Delegation is not applicable to the stub zone. SOA serials were `5403` for `_msdcs.corp.technologytoolbox.com`, `112201` for `corp.technologytoolbox.com`, and `31890` for `extranet.technologytoolbox.com` on both domain controllers. The SOA primary nameserver values returned by each domain controller are recorded separately above.

### DNS endpoint name and address reconciliation

| DNS endpoint IP address | FQDN                                    | Status   |
| ----------------------- | --------------------------------------- | -------- |
| 10.1.20.2               | ext-dc12.extranet.technologytoolbox.com | Verified |
| 10.1.20.3               | ext-dc13.extranet.technologytoolbox.com | Verified |
| 10.1.30.2               | tt-dc12.corp.technologytoolbox.com      | Verified |
| 10.1.30.3               | tt-dc13.corp.technologytoolbox.com      | Verified |
| 192.168.10.1            | fw01.corp.techtoolbox.us                | Verified |

These are DNS-record-based candidate mappings; they do not verify host identity, interface configuration, or service health.

### AD locator records and domain controller address records

#### AD locator records

| Locator records | Targets and ports | DNS responders |
| --- | --- | --- |
| General and DC-specific LDAP, including site-specific and site-specific DC-specific LDAP | TT-DC12: 389; TT-DC13: 389 | EXT-DC12, EXT-DC13, TT-DC12, TT-DC13 |
| PDC LDAP | TT-DC12: 389 | EXT-DC12, EXT-DC13, TT-DC12, TT-DC13 |
| General, DC-specific, and site-specific Kerberos | TT-DC12: 88; TT-DC13: 88 | EXT-DC12, EXT-DC13, TT-DC12, TT-DC13 |
| General and site-specific global catalog; general and site-specific LDAP global catalog | TT-DC12: 3268; TT-DC13: 3268 | EXT-DC12, EXT-DC13, TT-DC12, TT-DC13 |

All returned SRV records had priority `0`, weight `100`, and observed TTLs of 599-600 seconds. Site-specific records were returned using `Technology-Toolbox-HQ` as the site DNS label. The PDC LDAP record targeted TT-DC12, and both domain controllers were listed for global catalog records, consistent with the current domain controller inventory.

#### Domain controller address records

| Domain controller | Record type | Addresses returned | DNS responders |
| --- | --- | --- | --- |
| TT-DC12 | A | 10.1.30.2 | EXT-DC12, EXT-DC13, TT-DC12, TT-DC13 |
| TT-DC12 | AAAA | No records returned | EXT-DC12, EXT-DC13, TT-DC12, TT-DC13 |
| TT-DC13 | A | 10.1.30.3 | EXT-DC12, EXT-DC13, TT-DC12, TT-DC13 |
| TT-DC13 | AAAA | No records returned | EXT-DC12, EXT-DC13, TT-DC12, TT-DC13 |

The AAAA queries returned SOA records in the Authority section and no AAAA records in the Answer section.

#### Directory System Agent (DSA) records

| Domain controller | DSA GUID | CNAME target | DNS responders |
| --- | --- | --- | --- |
| TT-DC12 | 9cf57757-9870-4b73-8568-3768ac15a701 | tt-dc12.corp.technologytoolbox.com | EXT-DC12, EXT-DC13, TT-DC12, TT-DC13 |
| TT-DC13 | 120bd2b2-018d-4519-94ca-cea037ea450e | tt-dc13.corp.technologytoolbox.com | EXT-DC12, EXT-DC13, TT-DC12, TT-DC13 |

### Phase 3 collection and verification

- **Collection timestamp recorded at start:** `2026-12-16T11:42:48-07:00`
- **Runbook:** [[RB-AD-003 - Phase-3 (DNS)|RB-AD-003]], revision `9bf1389`
- **Executing account:** `TECHTOOLBOX\jjameson-admin`
- **Collection workstation:** `TT-ADMIN05.corp.technologytoolbox.com`
- **PowerShell module versions:** ActiveDirectory `1.0.1.0`, DnsClient `1.0.0.0`, DnsServer `2.0.0.0`
- **Forest and domain covered:** TECHTOOLBOX, `corp.technologytoolbox.com`
- **Trust and namespace evidence:** `Get-ADTrust` returned one inbound trust target, `extranet.technologytoolbox.com`. It was confirmed as an AD-integrated stub zone on both corp domain controllers. No unresolved trust target was returned.
- **DNS query targets:** The Step 5 and Step 9 targets were `10.1.30.2`, `10.1.30.3`, `tt-dc12.corp.technologytoolbox.com`, `tt-dc13.corp.technologytoolbox.com`, `ext-dc12.extranet.technologytoolbox.com`, and `ext-dc13.extranet.technologytoolbox.com`. The resolver addresses were reported by domain controller DNS client settings; the corp domain controller targets were listed in NS responses and returned DNS Server configuration; the extranet targets appeared in NS responses and the stub-zone apex NS records. Endpoint reconciliation also queried `10.1.20.2`, `10.1.20.3`, and `192.168.10.1`, identified respectively as stub-zone master servers and configured forwarder. The query-target list is evidence-based and scoped to this collection, not an exhaustive inventory of all DNS services. DNS Server configuration for external trusted-forest targets was intentionally out of scope.
- **Query outcomes and caveats:** Required queries completed without reported query failures or unrun steps. Some PTR queries returned DNS negative responses (`DNS name does not exist`); successful PTR responses returned no conflicting candidate names, and the endpoint mappings were forward-confirmed. AAAA queries returned no AAAA answer records, with SOA records in the Authority section. The `EnableRegistryBoot` applicability warning was returned for each DNS server settings query and was ignored as directed by the runbook. DNS responses do not establish service health.
