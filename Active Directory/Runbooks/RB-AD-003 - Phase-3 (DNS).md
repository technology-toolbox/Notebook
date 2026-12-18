---
created: 2026-12-09T11:19:21-07:00
modified: 2026-12-18T09:54:14-07:00
---

## Introduction

This runbook collects the DNS configuration related to Active Directory for one forest during Phase 3 discovery. Run it once per forest in this order: `TECHTOOLBOX`, `FABRIKAM`, `EXTRANET`, then `CONTOSO`. Complete Phase 3 for all four forests before starting Phase 4.

## Scope

Collect the following information:

- DNS zones and zone-level settings needed to understand Active Directory name resolution
- DNS server configuration and relevant forwarding/delegation dependencies
- DNS client resolver settings on every domain controller
- selected Active Directory locator records

Review only AD locator records and the DNS records at the zone apex that identify SOA and name server data. Do not inventory all records in a zone or unrelated application records. Include relevant trusted DNS namespaces and the forwarding, stub-zone, or delegation path used to resolve them. Reverse lookup zones and other DNS data are out of scope.

This is a configuration and name-resolution inventory, not a DNS health check or troubleshooting procedure. No changes are made to DNS, domain controller settings, or Active Directory.

## Terminology

- [RFC 9499](https://www.rfc-editor.org/rfc/rfc9499.html) notes that "DNS server" has no formal definition, although it is generally assumed a system that listens for DNS queries and sends responses.
- In this runbook:
  - **DNS server** is any name or IP address that may be supplied to `Resolve-DnsName -Server <server> ...`; name is preferred, but IP address may be used when the name is unknown or unverified
  - **DNS resolver address** refers to any IP address listed in the DNS client settings for a network interface; it identifies an address configured for name resolution
  - **DNS responder** refers to a DNS server from which a successful DNS response was received with at least one answer record for the requested record type
- A successful response with no answer for the requested record type (including a DNS negative response such as NXDOMAIN or NODATA), a query failure (for example, when specifying an invalid DNS server), and an unrun query are distinct outcomes. Record each according to the evidence; do not treat failures or unrun queries as empty results.

## Trigger

Run once for each forest as part of Phase 3 discovery. Complete the phase for all four forests before beginning Phase 4.

## Safety

- Use the current logon credentials. Do not enter credentials into this runbook or save them in the repository.
- These queries reveal DNS server addresses, internal namespaces, hostnames, AD topology, and security-related configuration. The reviewed infrastructure facts in this scope are approved for public documentation. Inspect output before sharing it; do not share unrelated zone names, unredacted personal data, credentials, secrets, or other information not approved for public sharing.
- Commands display results in the PowerShell console. Do not use `Start-Transcript`, `Out-File`, `Export-*`, or output redirection to save raw results. Share only reviewed, relevant results in the session; do not commit raw output.
- If unexpected personal data, credentials, secrets, or information outside the approved public scope appears, stop and discuss handling before sharing it. This runbook does not use a separate private data store.
- Do not run any `Set-*`, `Add-*`, `Remove-*`, `Register-DnsClient`, `Clear-DnsServerCache`, `ipconfig /registerdns`, or other configuration-changing or cache-clearing commands.
- Do not run `dcdiag`, `nltest`, replication diagnostics, or other health checks.
- Do not enable PowerShell remoting, Remote Server Administration Tools, firewall rules, services, or DNS features to complete this runbook. If prerequisites are not already met, skip the step and record the limitation.

## Required access

- An approved Windows workstation with the Active Directory, DNS Server, and DNS Client PowerShell modules available
- Network connectivity to the forest being documented
- An account authorized to read the relevant DNS server configuration; do not request elevated access solely for this inventory
- For remote DNS client queries, PowerShell remoting is required or an authorized operator can run the client queries locally on each domain controller
- Access to the Notebook repository's commit history through Git or GitHub to identify the runbook revision used

## Decision flow

- If RSAT or the required modules are unavailable, stop the affected query and record the blocker. Do not install modules as part of this runbook.
- If the forest name or root domain does not match the expected forest, stop.
- If a query succeeds, review and record the finding with its source and caveats.
- If a query fails because of connectivity or permissions, record the target, query, and sanitized error. Mark affected coverage incomplete; do not infer an empty result or missing DNS role.
- If the DNS server list cannot be established from available evidence, record that limitation and keep the forest's DNS server coverage incomplete.
- After Phase 3 is complete for each forest in the agreed order, proceed to Phase 4.

## Procedure

### 1. Record execution details

#### 1a. Record collection execution details

Run this step on a workstation joined to the forest being documented. A Remote Desktop session to that workstation is acceptable. Except where explicitly noted, use the same PowerShell session for the remainder of the runbook. This step stops if the workstation is not domain-joined or its FQDN cannot be determined.

```powershell
# READ-ONLY
$RunStartTime = [DateTimeOffset]::Now.ToString(
    "yyyy-MM-dd'T'HH:mm:sszzz",
    [System.Globalization.CultureInfo]::InvariantCulture
)
$ExecutingAccount = [System.Security.Principal.WindowsIdentity]::GetCurrent().Name
$ComputerSystem = Get-CimInstance -ClassName Win32_ComputerSystem `
    -Property DNSHostName, Domain, PartOfDomain

if (
    $null -eq $ComputerSystem -or
    -not $ComputerSystem.PartOfDomain -or
    [string]::IsNullOrWhiteSpace($ComputerSystem.DNSHostName) -or
    [string]::IsNullOrWhiteSpace($ComputerSystem.Domain)
) {
    throw 'Unable to determine the workstation FQDN. Stop the runbook.'
}

$WorkstationFqdn = "$($ComputerSystem.DNSHostName).$($ComputerSystem.Domain)"

[PSCustomObject]@{
    ExecutingAccount = $ExecutingAccount
    RunStartTime = $RunStartTime
    WorkstationFqdn = $WorkstationFqdn
} | Format-List
```

Record `ExecutingAccount`, `RunStartTime`, and `WorkstationFqdn` for documentation purposes. Account usernames may be included as-is.

#### 1b. Identify the runbook revision

Run this Git command locally from the Notebook repository root, which may be on the workstation joined to the forest or on another workstation. If using Remote Desktop to the forest member, run Git from the local workstation, not inside the Remote Desktop session.

```powershell
# READ-ONLY
git log -1 --format=%h -- "Active Directory/Runbooks/RB-AD-003 - *.md"
```

Record the short commit hash for documentation purposes. If Git is unavailable, use the runbook's GitHub file history to identify the same revision.

### 2. Import Active Directory modules and get forest information

Run this procedure using an account in the forest being documented.

```powershell
# READ-ONLY (module imports affect only this PowerShell session)
Import-Module ActiveDirectory
Import-Module DnsServer
Import-Module DnsClient

Get-Module ActiveDirectory, DnsClient, DnsServer |
    Select-Object Name, Version |
    Format-List

$Forest = Get-ADForest

Write-Output "AD forest: $($Forest.Name)"

Write-Output "AD forest root domain:"

Get-ADDomain -Identity $Forest.RootDomain -Server $Forest.RootDomain |
    Sort-Object DNSRoot |
    Select-Object DNSRoot, NetBIOSName |
    Format-List
```

If a module is unavailable or the returned domain does not match the forest being documented, stop and record the issue.

### 3. Get domain controllers and relevant DNS namespaces

The domain list and domain controller inventory determine the expected AD namespaces and locator targets. Query the current AD trust objects during this phase to identify candidate DNS namespaces for trusted domains.

```powershell
# READ-ONLY
Write-Output ""
Write-Output "## Domain controllers and DNS namespaces relevant to Active Directory"
Write-Output ""

Write-Output ""
Write-Output "### Domain controllers"
Write-Output ""

$DomainControllerTargets = @()

foreach ($DomainName in $Forest.Domains) {
    Write-Output "Domain: $DomainName"
    Write-Output ("=" * 80)

    $NameHosts = @(
        # Intentionally omit -Server and use the workstation-selected
        # resolver to bootstrap discovery of DNS servers for this
        # forest
        Resolve-DnsName -Name $DomainName -Type NS -DnsOnly -NoHostsFile |
            Where-Object Section -eq 'Answer' |
            Sort-Object NameHost |
            Select-Object -ExpandProperty NameHost
    )

    if ($NameHosts.Count -eq 0) {
        Write-Warning "No name servers found for domain ($DomainName). DNS discovery for this domain is incomplete."
    }

    Write-Output "Name servers:"
    $NameHosts | Format-List
    Write-Output ""

    Get-ADDomainController -Filter * -Server $DomainName |
        ForEach-Object {
            $DC = $_
            $DsaGuid = $null
            $IsDnsServer = $null

            if (-not [string]::IsNullOrWhiteSpace($DC.NTDSSettingsObjectDN)) {
                $NtdsSettings = Get-ADObject `
                    -Identity $DC.NTDSSettingsObjectDN `
                    -Server $DomainName `
                    -Properties objectGUID

                $DsaGuid = $NtdsSettings.ObjectGUID.Guid
            }

            $IsDnsServer = $false

            foreach ($NameHost in $NameHosts) {
                if ([string]::Equals(
                    $NameHost.TrimEnd('.'),
                    $DC.HostName.TrimEnd('.'),
                    [StringComparison]::OrdinalIgnoreCase
                )) {
                    $IsDnsServer = $true
                    break
                }
            }

            $DomainControllerTargets += (
                [PSCustomObject]@{
                    Domain = $DomainName
                    HostName = $DC.HostName
                    Site = $DC.Site
                    IsGlobalCatalog = $DC.IsGlobalCatalog
                    IsDnsServer = $IsDnsServer
                    DsaGuid = $DsaGuid
                })
        }
    }

Write-Output "Domain controllers:"
$DomainControllerTargets |
    Sort-Object Domain, HostName |
    Format-List
```

Note that a domain controller with a corresponding NS record for its domain is _assumed_ to be a DNS server for queries in this runbook. This does not verify the DNS Server role is installed or that the DC hosts every queried zone. When `IsDnsServer` is `False`, the NS query succeeded but did not list the DC; `$null` means the query failed or was not run.

Query trust objects from each domain in the current forest. Dotted trust target values are candidates for the later SOA and NS queries, not verified DNS namespaces. Do not derive a DNS namespace from a single-label trust target. Use the current-phase DNS evidence to confirm candidates. If a target cannot be confirmed as a DNS namespace relevant to Active Directory, record it as unknown and mark the affected coverage incomplete. Record a successful empty trust query separately from a failed or unrun query.

```powershell
# READ-ONLY
Write-Output ""
Write-Output "### Trusts"
Write-Output ""

$TrustSummary = foreach ($DomainName in $Forest.Domains) {
    Get-ADTrust -Filter * -Server $DomainName |
        Select-Object @{Name = 'QueriedDomain'; Expression = { $DomainName }},
            Target, Direction, TrustType
}

$TrustSummary |
    Sort-Object QueriedDomain, Target |
    Format-List

$TrustNamespaceCandidates = @(
    $TrustSummary |
        Where-Object {
            -not [string]::IsNullOrWhiteSpace($_.Target) -and $_.Target -match '\.'
        } |
        Select-Object -ExpandProperty Target -Unique |
        Sort-Object
)

$UnresolvedTrustTargets = @(
    $TrustSummary |
        Where-Object {
            [string]::IsNullOrWhiteSpace($_.Target) -or $_.Target -notmatch '\.'
        } |
        Select-Object QueriedDomain, Target |
        Sort-Object QueriedDomain, Target
)

Write-Output "Dotted trust target candidates:"
$TrustNamespaceCandidates | Format-List
Write-Output ""

Write-Output "Trust targets without a fully qualified name:"
$UnresolvedTrustTargets | Format-List
Write-Output ""

Write-Output "Relevant DNS zones:"
$RelevantZoneNames = @($Forest.Domains) +
    @("_msdcs.$($Forest.RootDomain)") +
    $TrustNamespaceCandidates |
    Sort-Object -Unique

$RelevantZoneNames | Format-List
Write-Output ""
```

Add any verified parent-zone, conditional-forwarder, or stub-zone names that provide resolution for these trust namespaces.

### 4. Get domain controller DNS client configuration

This step reads:

- DNS resolver addresses for each domain controller
- DNS client interface-specific settings (e.g. suffix)
- DNS client global settings (e.g. suffix search list)

Omit pseudo-interface entries whose aliases contain `Pseudo-Interface`.

If remote PowerShell to domain controllers in unavailable, skip the remote query and have an authorized operator run the same read-only commands locally on the domain controllers. Do not enable remoting for the sole purpose of executing the runbook.

```powershell
# READ-ONLY (requires PowerShell remoting)
Write-Output ""
Write-Output "## Domain controller DNS client configuration"
Write-Output ""

$DomainControllerConfigurationQuery = {
    # Important: omit pseudo-interfaces from DNS client configuration

    Write-Output "DNS resolver addresses:"
    Get-DnsClientServerAddress |
        Where-Object { $_.InterfaceAlias -notlike '*Pseudo-Interface*' } |
        Select-Object InterfaceAlias, InterfaceIndex, AddressFamily, ServerAddresses |
        Format-List

    Write-Output "DNS client interface-specific configuration:"
    Get-DnsClient |
        Where-Object { $_.InterfaceAlias -notlike '*Pseudo-Interface*' } |
        Select-Object InterfaceAlias, ConnectionSpecificSuffix,
            RegisterThisConnectionsAddress, UseSuffixWhenRegistering |
        Format-List

    Write-Output "DNS client global configuration:"
    Get-DnsClientGlobalSetting |
        Select-Object AppendPrimarySuffixes, DNSSuffixesToAppend,
            UseSuffixSearchList, SuffixSearchList, AppendParentSuffixes,
            UseDevolution, DevolutionLevel |
        Format-List

    Write-Output "IP address configuration:"
    Get-NetIPAddress |
        Where-Object {
          $_.IPAddress -notlike '127.*' -and $_.IPAddress -ne '::1' } |
        Select-Object InterfaceAlias, AddressFamily, IPAddress |
        Format-List
}

$DomainControllerTargets |
    Sort-Object Domain, HostName |
    ForEach-Object {
        Write-Output "Domain controller: $($_.HostName)"
        Write-Output ("=" * 80)

        Invoke-Command -ComputerName $_.HostName `
            -ScriptBlock $DomainControllerConfigurationQuery
    }
```

Record each domain controller's network interface DNS settings, global DNS settings, and IP address configuration.

### 5. Get DNS records and verify configuration

Use the DNS resolver addresses from Step 4 as initial DNS servers. Query the SOA/NS data for the namespaces relevant to Active Directory.

> **Important:**
>
> For an IPv4 loopback DNS resolver address (i.e. 127.0.0.1) use the primary IPv4 address of the domain controller that reported it only when Step 4 establishes one unambiguous primary IPv4 address. For an IPv6 loopback DNS resolver address (i.e. ::1) use the primary IPv6 address of the domain controller that reported it only when Step 4 establishes one unambiguous primary IPv6 address. If either mapping is unknown or ambiguous, do not infer an address or query the loopback; record the limitation and mark affected coverage incomplete.

Build the initial `$DnsServers` candidates from the DNS resolver addresses reported in Step 4. Before initializing the list, manually apply the duplicate and preference rules below and include only the retained candidates. For each candidate, use a verified FQDN for `Server` when available; otherwise use the known IP address. Set `Fqdn` to `$null` when it is unknown, and retain the known address in `IPAddress`. Set `Source` to the reporting domain controller, interface, address family, and resolver-list position for the retained candidate. For a loopback candidate, also record the original loopback address in `Source`. `Source` records how the candidate was first added and must not be changed after it is added.

Keep `$DnsServers` unique throughout Steps 5 through 7. Candidates are duplicates if their known IP addresses match (compare parsed values) or their known FQDNs match (case-insensitively, ignoring a trailing dot); ignore null or blank values when comparing. For duplicate candidates from the initial resolver addresses, prefer non-loopback candidates over loopback mappings. Among non-loopback candidates, prefer earlier resolver-list entries. Break ties by reporting controller FQDN (case-insensitive), interface index (numeric), address family (numeric), then resolver-list position. Keep only the preferred candidate and set `Source` from that candidate; do not merge sources from discarded candidates.

When adding candidates in Steps 5 through 7, compare each batch both with the existing `$DnsServers` list and within the batch. Append only unique candidates, with one object per candidate. Omit duplicates without changing any property of an existing candidate, including `Source`; do not maintain a separate list of corroborating sources. The corresponding DNS and configuration results remain the evidence for those observations. If the duplicate or preference rules do not resolve a case, do not guess; record the limitation and mark affected coverage incomplete.

Manually order the initial candidates and each batch of new candidates by FQDN, then IP address. Do not reorder candidates already in `$DnsServers` when appending a new batch.

When executing this runbook interactively, provide the `$DnsServers` initializer populated from the reviewed Step 4 results. Do not present an empty array or copy the illustrative sample values as ready-to-run data.

```powershell
# READ-ONLY
Write-Output ""
Write-Output "## DNS records and verification"
Write-Output ""

$DnsServers = @(
    # Add one object per retained DNS server candidate from Step 4.
    # Set Source from the retained candidate's resolver input; do not merge
    # sources from resolver inputs discarded as duplicates.
    # Add DNS resolver addresses from Step 4. Map loopback addresses to
    # the domain controller that reported them. Use "Server" to specify the
    # value to use with `Resolve-DnsName -Server` -- using a server name
    # (preferred) or an IP address (when the server name is unknown).
    #
    # [pscustomobject]@{
    #     Server = '192.168.0.3'
    #     IPAddress = '192.168.0.3'
    #     Fqdn = $null
    #     Source = 'First DNS resolver address on DC-01'
    # }
    #
    # [pscustomobject]@{
    #     Server = '192.168.0.2'
    #     IPAddress = '192.168.0.2' # originally '127.0.0.1'
    #     Fqdn = $null
    #     Source = 'Second DNS resolver address on DC-01 (loopback)'
    # }
)

Write-Output "DNS servers (start of step 5):"
$DnsServers | Format-List
Write-Output ""

foreach ($DnsServer in $DnsServers) {
    Write-Output "DNS server: $($DnsServer.Server)"
    Write-Output ("=" * 80)

    foreach ($ZoneName in $RelevantZoneNames) {
        Write-Output "Zone: $ZoneName"
        Write-Output ("-" * 80)

        foreach ($QueryType in @('NS', 'SOA')) {
            Write-Output "$QueryType query:"

            Resolve-DnsName -Name $ZoneName -Type $QueryType `
                -Server $DnsServer.Server -DnsOnly -NoHostsFile |
                Where-Object Section -eq 'Answer' |
                Format-List
        }
    }
}
```

Use the returned name servers from NS and SOA queries to identify additional DNS server candidates. Append only candidates not already present in `$DnsServers`. Omit duplicates without changing the existing candidate, including its `Source`. Manually order only the new candidates in the append block by FQDN, then IP address; leave existing list entries in place.

```powershell
# READ-ONLY
$DnsServers += @(
    # Add only unique DNS server candidates from NS and SOA query results.
    # Omit candidates that match an existing entry; do not update that entry.
    # Manually order only these new objects by FQDN, then IP address.
    #
    # [pscustomobject]@{
    #     Server = 'dc-01.corp.example.com'
    #     IPAddress = $null
    #     Fqdn = 'dc-01.corp.example.com'
    #     Source = 'NS query response for _msdcs.corp.example.com from DNS server DC-01'
    # }
    #
    # An FQDN-only candidate:
    # [pscustomobject]@{
    #     Server = 'dc-02.corp.example.com'
    #     IPAddress = $null
    #     Fqdn = 'dc-02.corp.example.com'
    #     Source = 'NS query response for _msdcs.corp.example.com from DNS server DC-01'
    # }
)

Write-Output "DNS servers (end of step 5):"
$DnsServers | Format-List
```

### 6. Get domain controller DNS server configuration

Run the following read-only DNS Server configuration queries only using domain controllers listed in the successful NS response for their domain. This NS match selects candidates; it does not verify the DNS Server role. External trusted-forest DNS servers are intentionally excluded from this configuration inventory. Those are documented when executing this runbook for the corresponding forest.

If no domain controllers are listed in their domain's NS response, skip these queries and record configuration coverage as incomplete. If a DNS Server configuration query fails, record the failure; do not infer from the NS match alone that the role is installed or absent.

`Get-DnsServerSetting -All` may warn that `EnableRegistryBoot` is not applicable. When settings are returned, ignore this specific warning and do not record it as a caveat or failure. Leave other warnings visible and assess them.

```powershell
# READ-ONLY
Write-Output ""
Write-Output "## Domain controller DNS server configuration"
Write-Output ""

$DomainControllersListedInNsResponse = @(
    $DomainControllerTargets |
        Where-Object { $_.IsDnsServer -eq $true } |
        Select-Object -ExpandProperty HostName -Unique |
        Sort-Object
)

if ($DomainControllersListedInNsResponse.Count -eq 0) {
    Write-Warning "DNS Server configuration discovery cannot be completed because no domain controllers are listed in their domain's NS response."
}

foreach ($DnsServer in $DomainControllersListedInNsResponse) {
    Write-Output "Domain controller listed in domain NS response: $DnsServer"
    Write-Output ("=" * 80)

    Write-Output "DNS server settings:"
    Get-DnsServerSetting -ComputerName $DnsServer -All |
        Select-Object ComputerName, ListeningIPAddress, AllIPAddress,
            BindSecondaries, RoundRobin, EnableDnsSec, NameCheckFlag,
            BootMethod, StrictFileParsing, LocalNetPriority,
            EnableIPv6, EnableDirectoryPartitions |
        Format-List

    Write-Output "DNS recursion settings:"
    Get-DnsServerRecursion -ComputerName $DnsServer |
        Select-Object Enable, AdditionalTimeout, RetryInterval, Timeout,
            SecureResponse |
        Format-List

    Write-Output "DNS forwarder settings:"
    Get-DnsServerForwarder -ComputerName $DnsServer |
        Select-Object UseRootHint, Timeout, EnableReordering, IPAddress,
            ReorderedIPAddress | Format-List

    Write-Output "DNS server cache settings:"
    Get-DnsServerCache -ComputerName $DnsServer |
        Select-Object EnablePollutionProtection |
        Format-List

    # Get-DnsServerRootHint returns the address records under IPAddress;
    # their RecordType is 'A' for IPv4 and 'AAAA' for IPv6.
    #
    # Project the name server and each address record into a new object, then
    # pipe to Format-List
    Write-Output "DNS root hints:"
    Get-DnsServerRootHint -ComputerName $DnsServer |
        ForEach-Object {
            $rootHint = $_
            $nameServer = $rootHint.NameServer.RecordData.NameServer

            if ($rootHint.IPAddress.Count -gt 0)
            {
              foreach ($ipRecord in $rootHint.IPAddress) {
                  [pscustomobject]@{
                      NameServer = $nameServer
                      IPAddress  = if ($ipRecord.RecordData.IPv4Address) {
                          $ipRecord.RecordData.IPv4Address.IPAddressToString
                      } else {
                          $ipRecord.RecordData.IPv6Address.IPAddressToString
                      }
                      RecordType = $ipRecord.RecordType
                  }
              }
            }
            else
            {
                [pscustomobject]@{
                    NameServer = $nameServer
                    IPAddress = "(no IP address returned)"
                    RecordType = "(unknown)"
                }
            }
        } |
        Format-List

    Write-Output "DNS server scavenging settings:"
    Get-DnsServerScavenging -ComputerName $DnsServer |
        Select-Object ScavengingState, ScavengingInterval, NoRefreshInterval,
            RefreshInterval |
        Format-List

    Write-Output "DNS server diagnostics settings:"
    Get-DnsServerDiagnostics -ComputerName $DnsServer |
        Select-Object EventLogLevel, SendPackets, ReceivePackets, TcpPackets,
            UdpPackets, Queries, Answers, Notifications, Update,
            QuestionTransactions, UnmatchedResponse, FullPackets,
            FilterIPAddressList, LogFilePath, MaxMBFileSize |
        Format-List
}
```

Record the DNS server configuration for each domain controller.

Append only new, unique forwarder candidates from DNS server configuration to `$DnsServers`. Omit duplicates without changing any existing candidate, including its `Source`. Manually order only the new candidates in the append block by FQDN, then IP address; leave existing list entries in place.

```powershell
# READ-ONLY
$DnsServers += @(
    # Add only unique forwarder candidates from DNS server configuration.
    # Omit candidates that match an existing entry; do not update that entry.
    # Manually order only these new objects by FQDN, then IP address.
    #
    # [pscustomobject]@{
    #     Server = '192.168.0.1' # server name (preferred) or IP address
    #     IPAddress = '192.168.0.1'
    #     Fqdn = $null
    #     Source = 'Forwarder setting on DC-01'
    # }
)

Write-Output "DNS servers (end of step 6):"
$DnsServers | Format-List
```

### 7. Get zone configuration and apex records

For each domain controller DNS server in the current forest, inspect only the AD domain zones, the forest `_msdcs` zone, and verified zones or forwarders needed for the relevant trust namespaces.

`Get-DnsServerZone` settings include zone type, AD integration and replication information where applicable, dynamic updates, and other returned zone-level properties. Conditional forwarders are represented as DNS zones; include those relevant to the trusted namespaces identified above.

```powershell
# READ-ONLY
Write-Output ""
Write-Output "## Zone configuration and apex records"
Write-Output ""

if ($DomainControllersListedInNsResponse.Count -eq 0) {
    Write-Warning "Zone configuration and apex records discovery cannot be completed because no domain controllers are listed in their domain's NS response."
}

foreach ($DnsServer in $DomainControllersListedInNsResponse) {
    Write-Output "Domain controller listed in domain NS response: $DnsServer"
    Write-Output ("=" * 80)

    foreach ($ZoneName in $RelevantZoneNames) {
        Write-Output "Zone: $ZoneName"
        Write-Output ("-" * 80)

        Write-Output "Zone configuration:"
        $Zone = $null
        $ZoneQuerySucceeded = $false

        try {
            $Zone = Get-DnsServerZone -ComputerName $DnsServer `
                -Name $ZoneName -ErrorAction Stop

            if ($Zone) {
                $ZoneQuerySucceeded = $true
                $Zone |
                    Select-Object ZoneType, IsDsIntegrated,
                        DirectoryPartitionName, ReplicationScope, DynamicUpdate,
                        SecureSecondaries, SecondaryServers, Notify, NotifyServers,
                        MasterServers |
                    Format-List
            }
            else {
                Write-Output "Zone configuration query returned no results."
            }
        }
        catch {
            Write-Output "Zone configuration query failed: $($_.Exception.Message)"
        }

        if ($ZoneQuerySucceeded -and $Zone.ZoneType -eq 'Primary') {
            Write-Output "Zone aging settings:"
            Get-DnsServerZoneAging -ComputerName $DnsServer -Name $ZoneName |
                Select-Object AgingEnabled, NoRefreshInterval, RefreshInterval |
                Format-List
        }

        if (-not $ZoneQuerySucceeded -or
            [string]::IsNullOrWhiteSpace($Zone.ZoneType)) {
            Write-Output "Delegation query status: Not run (zone type could not be verified.)"
        }
        elseif ($Zone.ZoneType -in @('Primary', 'Secondary')) {
            try {
                $Delegations = @(
                    Get-DnsServerZoneDelegation -ComputerName $DnsServer `
                        -Name $ZoneName -ErrorAction Stop
                )

                if ($Delegations.Count -gt 0) {
                    Write-Output "Zone delegations: $ZoneName on $DnsServer"
                    $Delegations | Format-List
                }
            }
            catch {
                Write-Output "Delegation query status: Failed: $($_.Exception.Message)"
            }
        }

        Write-Output "Zone SOA record:"
        Get-DnsServerResourceRecord -ComputerName $DnsServer `
            -ZoneName $ZoneName -RRType SOA -Node |
            Select-Object -ExpandProperty RecordData |
            Select-Object PrimaryServer, RefreshInterval, RetryDelay, ExpireLimit,
                MinimumTimeToLive, SerialNumber |
            Format-List

        Write-Output "Zone apex NS records:"
        Get-DnsServerResourceRecord -ComputerName $DnsServer `
            -ZoneName $ZoneName -RRType NS -Node |
            Select-Object -ExpandProperty RecordData |
            Select-Object NameServer |
            Format-List
    }
}
```

Record zone configuration, [zone apex](https://www.rfc-editor.org/rfc/rfc9499.html) records, and zone delegation information.

For any relevant conditional forwarder or stub zone whose name differs from the AD domain or `_msdcs` zone names, add its verified name to `$RelevantZoneNames` before running this step. Do not enumerate unrelated zone records.

Before Step 8, review the verified zone, conditional-forwarder, and delegation findings from this step. If they identify additional DNS servers, including zone master-server names or delegation targets, append only candidates that are not already in `$DnsServers`. These names are candidates; do not infer that they returned a response. Omit duplicates without changing any existing candidate, including its `Source`. Manually order only the new candidates in the append block by FQDN, then IP address; leave existing list entries in place.

```powershell
# READ-ONLY
$DnsServers += @(
    # Add only unique DNS server candidates discovered from zone configuration,
    # including zone master servers or delegation targets.
    # Omit candidates that match an existing entry; do not update that entry.
    # Manually order only these new objects by FQDN, then IP address.
    #
    # [pscustomobject]@{
    #     Server = '192.168.0.1' # server name (preferred) or IP address
    #     IPAddress = '192.168.0.1'
    #     Fqdn = $null
    #     Source = 'Zone master-server setting for zone-name on DNS server DC-01'
    # }
)

Write-Output "DNS servers (end of step 7):"
$DnsServers | Format-List
```

### 8. Verify IP address to FQDN mappings for DNS servers

Use the reviewed results from Steps 3 through 7 to list DNS servers. These candidates are references to reconcile, not verified hosts or running DNS services. Include:

- FQDNs from reviewed evidence, such as domain controllers listed as NS targets, zone-apex NS targets, and relevant delegation targets.
- IP addresses returned by domain controller DNS client resolver settings, DNS forwarder settings, zone master servers, and relevant NS or delegation targets.
- Any name/address pairings directly returned by these DNS configuration queries.

Do not infer a pairing from list order. Exclude loopback addresses and arbitrary host A/AAAA records. Do not add root-hint addresses or unrelated host records as endpoint candidates. Enter each candidate name, address, or direct pairing below with its evidence source. Use a separate row for each source when useful.

```powershell
# READ-ONLY
$DnsEndpointCandidates = @(
    # Add only reviewed DNS endpoint candidates from this forest's discovery.
    # A name-only candidate:
    # [pscustomobject]@{
    #     Fqdn = 'dns.example.com'
    #     IPAddress = $null
    #     Source = 'Zone-apex NS response from DNS responder name'
    # }
    #
    # An address-only reference:
    # [pscustomobject]@{
    #     Fqdn = $null
    #     IPAddress = '192.0.2.53'
    #     Source = 'DNS forwarder setting on DNS server name'
    # }
    #
    # A directly reported name/address pairing:
    # [pscustomobject]@{
    #     Fqdn = 'dns.example.com'
    #     IPAddress = '192.0.2.53'
    #     Source = 'Name/address pairing returned by relevant DNS configuration query'
    # }
)

Write-Output "DNS endpoint candidates (start of step 8):"
$DnsEndpointCandidates |
    Select-Object Fqdn, IPAddress, Source |
    Format-List

Write-Output "DNS candidate IP addresses with missing FQDNs:"
$DnsEndpointCandidatesMissingFqdns = $DnsEndpointCandidates |
    Where-Object Fqdn -eq $null

$DnsEndpointCandidatesMissingFqdns |
    Sort-Object IPAddress |
    Select -ExpandProperty IPAddress |
    Format-List

Write-Output ""

$DnsEndpointCandidatesMissingFqdns |
    ForEach-Object {
      $IPAddress = $_.IPAddress

      $CandidateFqdns = @($DnsEndpointCandidates |
          Where-Object IPAddress -eq $IPAddress |
          Select -ExpandProperty Fqdn -Unique)

      if ($CandidateFqdns.Count -eq 1) {
          $CandidateFqdn = $CandidateFqdns[0]
          Write-Verbose "Found FQDN for ${IPAddress}: $CandidateFqdn"
          $_.Fqdn = $CandidateFqdn
          $_.Source += "; FQDN was obtained from another candidate"
      }
      elseif ($CandidateFqdns.Count -gt 1) {
          Write-Warning "Multiple FQDNs found for IP address ($IPAddress)."
      }
  }

Write-Output "DNS candidate FQDNs with missing IP addresses:"
$DnsEndpointCandidatesMissingIPAddresses = $DnsEndpointCandidates |
    Where-Object IPAddress -eq $null

$DnsEndpointCandidatesMissingIPAddresses |
    Sort-Object Fqdn |
    Select -ExpandProperty Fqdn |
    Format-List

Write-Output ""

$DnsEndpointCandidatesMissingIPAddresses |
    ForEach-Object {
        $Fqdn = $_.Fqdn

        $CandidateIPAddresses = @($DnsEndpointCandidates |
            Where-Object Fqdn -eq $Fqdn |
            Select -ExpandProperty IPAddress -Unique)

        if ($CandidateIPAddresses.Count -eq 1) {
            $CandidateIPAddress = $CandidateIPAddresses[0]
            Write-Verbose "Found IPAddress for ${Fqdn}: $CandidateIPAddress"
            $_.IPAddress = $CandidateIPAddress
            $_.Source += "; IP address was obtained from another candidate"
        }
        elseif ($CandidateIPAddresses.Count -gt 1) {
            Write-Warning "Multiple candidate IP addresses found for FQDN ($Fqdn): $CandidateIPAddresses"
        }
    }

Write-Output "Remaining DNS candidates with missing IP address:"
$DnsEndpointCandidatesMissingIPAddresses = $DnsEndpointCandidates |
    Where-Object IPAddress -eq $null

$DnsEndpointCandidatesMissingIPAddresses |
    Sort-Object Fqdn |
    Select-Object -ExpandProperty Fqdn |
    Format-List

Write-Output ""

$DnsEndpointCandidatesMissingIPAddresses |
    ForEach-Object {
        $Fqdn = $_.Fqdn

        $ResolvedIPAddresses = @(
            Resolve-DnsName -Name $Fqdn -Type A -Server $Fqdn -DnsOnly -NoHostsFile |
                Where-Object Section -eq 'Answer' |
                Select-Object -ExpandProperty IPAddress)

        if ($ResolvedIPAddresses.Count -eq 1) {
            $ResolvedIPAddress = $ResolvedIPAddresses[0]
            Write-Verbose "Found IP address for ${Fqdn}: $ResolvedIPAddress"
            $_.IPAddress = $ResolvedIPAddress
            $_.Source += "; IP address was resolved from 'A' query"
        }
        elseif ($ResolvedIPAddresses.Count -gt 1) {
            Write-Warning "Multiple IP addresses found for FQDN ($Fqdn): $ResolvedIPAddresses"
        }
    }

Write-Output "Remaining DNS candidates with missing FQDN:"
$DnsEndpointCandidatesMissingFqdns = $DnsEndpointCandidates |
    Where-Object Fqdn -eq $null

$DnsEndpointCandidatesMissingFqdns |
    Sort-Object IPAddress |
    Select-Object -ExpandProperty IPAddress |
    Format-List

Write-Output ""

$DnsEndpointCandidatesMissingFqdns |
    ForEach-Object {
        $IPAddress = $_.IPAddress

        $ResolvedNames = @(
            Resolve-DnsName -Name $IPAddress -Type PTR -Server $IPAddress -DnsOnly -NoHostsFile |
                Where-Object Section -eq 'Answer' |
                Select-Object -ExpandProperty NameHost)

        if ($ResolvedNames.Count -eq 1) {
            $ResolvedName = $ResolvedNames[0]
            Write-Verbose "Found name for ${IPAddress}: $ResolvedName"
            $_.Fqdn = $ResolvedName
            $_.Source += "; FQDN was resolved from 'PTR' query"
        }
        elseif ($ResolvedNames.Count -gt 1) {
            Write-Warning "Multiple names found for IP address ($IPAddress): $ResolvedNames"
        }
    }

Write-Output "DNS endpoint candidates (end of step 8):"
$DnsEndpointCandidates |
    Select-Object Fqdn, IPAddress, Source |
    Format-List
```

Review each candidate mapping across DNS responses for its FQDN and address family. A forward mapping is verified when at least one A or AAAA answer contains the candidate IP and no other successful, non-empty response for that FQDN and record type excludes it. A DNS response with no answer records for the requested type does not invalidate a matching answer from another responder. Also compare candidate FQDNs for each endpoint IP: if successful PTR responses for the same IP return different FQDNs, the IP-to-FQDN mapping is unverified and is a discrepancy, even when each candidate FQDN forward-confirms to that IP. Do not select a canonical name or present either candidate as the verified IP-to-name mapping. Missing PTR data alone does not invalidate a forward-confirmed mapping when there are no conflicting PTR candidates. Leave other mappings unknown rather than infer them. DNS record associations do not verify a host's actual interface configuration or service health.

### 9. Get AD locator records

Query the following locator record names using each DNS server. These names are constructed from the forest's actual domains, root domain, and site DNS labels.

> **Note:**
>
> This runbook assumes AD site names reported for domain controllers match the corresponding site labels in AD locator SRV records. If this assumption is false for any domain in the forest, set `$SiteDnsLabels` explicitly while executing the runbook. Validating this assumption is outside the runbook's scope.

```powershell
# READ-ONLY
Write-Output ""
Write-Output "## AD locator records"
Write-Output ""

$SiteDnsLabels = @(
    $DomainControllerTargets |
        Where-Object { -not [string]::IsNullOrWhiteSpace($_.Site) } |
        Select-Object -ExpandProperty Site -Unique |
        Sort-Object
)

if ($SiteDnsLabels.Count -eq 0) {
    Write-Warning "Site-specific locator coverage is incomplete because no site DNS labels were found in the domain controller inventory."
}

$LocatorNames = @()

foreach ($DomainName in $Forest.Domains) {
    $LocatorNames += "_ldap._tcp.$DomainName"
    $LocatorNames += "_ldap._tcp.dc._msdcs.$DomainName"
    $LocatorNames += "_ldap._tcp.pdc._msdcs.$DomainName"
    $LocatorNames += "_kerberos._tcp.$DomainName"
    $LocatorNames += "_kerberos._tcp.dc._msdcs.$DomainName"

    foreach ($SiteLabel in $SiteDnsLabels) {
        $LocatorNames += "_ldap._tcp.$SiteLabel._sites.$DomainName"
        $LocatorNames += "_ldap._tcp.$SiteLabel._sites.dc._msdcs.$DomainName"
        $LocatorNames += "_kerberos._tcp.$SiteLabel._sites.$DomainName"
    }
}

$ForestRoot = $Forest.RootDomain
$LocatorNames += "_gc._tcp.$ForestRoot"
$LocatorNames += "_ldap._tcp.gc._msdcs.$ForestRoot"

foreach ($SiteLabel in $SiteDnsLabels) {
    $LocatorNames += "_gc._tcp.$SiteLabel._sites.$ForestRoot"
    $LocatorNames += "_ldap._tcp.$SiteLabel._sites.gc._msdcs.$ForestRoot"
}

$LocatorNames = $LocatorNames | Sort-Object -Unique

$DnsRecordQueries = @(
    foreach ($DnsServer in $DnsServers) {
        foreach ($RecordName in $LocatorNames) {
            [pscustomobject]@{
                QueryName = $RecordName
                QueryType = 'SRV'
                DNSQueryTarget = $DnsServer.Server
                NotRunReason = $null
            }
        }

        foreach ($DC in $DomainControllerTargets) {
            if ([string]::IsNullOrWhiteSpace($DC.HostName)) {
                foreach ($RecordType in @('A', 'AAAA')) {
                    [pscustomobject]@{
                        QueryName = $null
                        QueryType = $RecordType
                        DNSQueryTarget = $DnsServer.Server
                        NotRunReason = "Unknown DNS host name for domain controller in $($DC.Domain)"
                    }
                }
                continue
            }

            foreach ($RecordType in @('A', 'AAAA')) {
                [pscustomobject]@{
                    QueryName = $DC.HostName
                    QueryType = $RecordType
                    DNSQueryTarget = $DnsServer.Server
                    NotRunReason = $null
                }
            }

            if (-not [string]::IsNullOrWhiteSpace($DC.DsaGuid)) {
                [pscustomobject]@{
                    QueryName = "$($DC.DsaGuid)._msdcs.$ForestRoot"
                    QueryType = 'CNAME'
                    DNSQueryTarget = $DnsServer.Server
                    NotRunReason = $null
                }
            }
        }
    }
)

$DnsRecordQueryResults = @(
    foreach ($Query in $DnsRecordQueries) {
        if ($Query.NotRunReason) {
            [pscustomobject]@{
                QueryName = '(unknown)'
                QueryType = $Query.QueryType
                DNSQueryTarget = $Query.DNSQueryTarget
                Outcome = 'Not run'
                AnswerValues = @()
                FailureDetails = $Query.NotRunReason
            }
            continue
        }

        $DnsResponse = @()
        $FailureDetails = $null
        $QueryFailed = $false

        try {
            $DnsResponse = @(
                Resolve-DnsName -Name $Query.QueryName -Type $Query.QueryType `
                    -Server $Query.DNSQueryTarget -DnsOnly -NoHostsFile `
                    -ErrorAction Stop
            )
        }
        catch {
            $QueryFailed = $true
            $FailureDetails = $_.Exception.Message
        }

        $AnswerRecords = @(
            $DnsResponse |
                Where-Object {
                    $_.Section -eq 'Answer' -and $_.Type -eq $Query.QueryType
                }
        )
        $AnswerValues = @(
            foreach ($Record in $AnswerRecords) {
                switch ($Query.QueryType) {
                    'SRV' {
                        "$($Record.NameTarget) (priority $($Record.Priority), weight $($Record.Weight), port $($Record.Port))"
                    }
                    'A' {
                        $Record.IPAddress
                    }
                    'AAAA' {
                        $Record.IP6Address
                    }
                    'CNAME' {
                        $Record.NameHost
                    }
                }
            }
        )
        $AuthoritySoa = @(
            $DnsResponse |
                Where-Object {
                    $_.Section -eq 'Authority' -and $_.Type -eq 'SOA'
                }
        )

        $Outcome = if ($QueryFailed) {
            'Error returned; inspect FailureDetails to classify as DNS negative response or query failure'
        }
        elseif ($AnswerValues.Count -gt 0) {
            'Requested-type answer returned'
        }
        elseif ($AuthoritySoa.Count -gt 0) {
            'DNS negative response; no requested-type answer returned'
        }
        else {
            'DNS response; no requested-type answer returned'
        }

        [pscustomobject]@{
            QueryName = $Query.QueryName
            QueryType = $Query.QueryType
            DNSQueryTarget = $Query.DNSQueryTarget
            Outcome = $Outcome
            AnswerValues = $AnswerValues
            FailureDetails = $FailureDetails
        }
    }
)

$DnsRecordQueryResults |
    Sort-Object QueryName, QueryType, DNSQueryTarget |
    Format-List
```

This step queries A and AAAA records only for the domain controllers identified in Step 3, plus DSA GUID CNAME records when the GUID is known; it does not enumerate all A or AAAA records in a zone. Each result includes its query name, type, target, outcome, requested-type answer values, and any failure or not-run details. Only records in the `Answer` section with the requested type are presented as answers. An Authority-section SOA identifies a DNS negative response when `Resolve-DnsName` returns that response; when the command returns an error, inspect `FailureDetails` and record whether it represents a DNS negative response or a query failure.

Review SRV targets and ports using the current-phase domain controller inventory to interpret whether a returned target is expected to provide LDAP, Kerberos, PDC, or global-catalog service. Compare priority and weight when needed to identify conflicting successful responses; they are not routine note fields. TTL is not required for the summary tables. A missing site-specific global-catalog record is not by itself a failure if the site has no global catalog; verify using the current domain controller inventory. Record a DNS responder only when a DNS response was received with at least one answer record for the requested record type. Queries not run are not responders and must be recorded separately.

Record the returned DC host addresses and DSA GUID CNAME targets where present.

If an SRV response references a target not listed in the current-phase domain controller inventory, record the discrepancy and verify it before documenting an interpretation.

### 10. Review and document this forest before continuing

Review the collected evidence with the operator. Share only reviewed results needed to confirm findings. Do not paste raw command output into the notebook. Populate the specified tables from successful results. Add prose only for a discrepancy, unknown, failed or unrun query, or material qualification that the tables cannot express. Do not repeat table values, summarize routine successful queries, or restate caveats already explained in this runbook. Then repeat this procedure for the next forest in the agreed order.

Document the results for this phase in a separate section with heading `Phase 3: DNS configuration and AD records` and include the following subsections:

Use only the rows specified for each summary table below. Do not add rows ad hoc to capture a collected property. Add prose after a table only when needed to explain a discrepancy, unknown, failed or unrun query, or material qualification that cannot be represented in the specified rows.

Sort values in cells identified by `DNS responders` (as a column heading or row label). A DNS server is a responder only when a DNS response was received with at least one answer record for the requested record type. For successful queries, use the required source and responder columns instead of adding a separate query-target inventory. Record explicit targets with failures, unrun queries, ambiguities, or discrepancies.

- `Domain controllers, trusts, and DNS zones relevant to Active Directory`
  - `Domain controllers`
    - `{{NetBIOS domain name}} domain controllers:`
      - Summary table
        - Columns: `Host`, `Site`, `Global catalog`, `Listed in domain NS response`
        - One row per domain controller; use its short host name in `Host`
        - Populate `Listed in domain NS response` from `IsDnsServer`: `Yes` means the hostname appeared in that domain's NS response, `No` means a successful query did not list it, and `(unknown)` means the query failed or was not run. `Yes` does not independently verify the DNS Server role or hosted zones.
  - `Trusts`
    - `{{NetBIOS domain name}} has {{number}} trust relationship(s):`
      - Create a separate summary table for each trust
        - Columns: `Property`, `Value`
        - Rows: `This domain`, `Other domain`, `Trust type`, `Direction`, `Relevant DNS namespace`
        - Use the shared trust type and direction mappings in [[Active Directory/AGENTS]] for the `Trust type` and `Direction` rows.
  - `DNS zones relevant to Active Directory`
    - Summary table
      - Columns: `Zone`, `Purpose`, `Replication scope`, `Notes`
      - One row per DNS zone relevant to Active Directory, sorted by zone name
      - `Purpose`:
        - When the zone name starts with `_msdcs`, use `Hosts SRV, CNAME, and A records required for domain controller location and replication`
        - When the zone is the current forest root domain, use `Hosts internal domain-joined computers, domain-specific SRV records, and private app records`
        - When the zone name is exactly `extranet.technologytoolbox.com`, use `Hosts records for partner-facing, DMZ, or remote-access services`. If this is also the current forest root domain, use the forest-root purpose instead.
      - `Replication scope`:
        - `Forest`: `**Forest-wide** (All DNS servers in the forest)`
        - `Legacy` or `MicrosoftDNS`: `**Domain-wide** (All DNS servers in the domain)`
        - When not applicable (for example, a DNS stub zone), use `N/A`
        - For any other case, use `(unknown) (<returned result>)`
      - `Notes`:
        - When the zone name starts with `_msdcs`, use `Must remain forest-wide so all domains can locate DCs and Global Catalogs`
        - When the zone is the current forest root domain, use `Forest root domain`
        - For any other case, use a short description, such as `Trusted DNS namespace represented by an AD-integrated stub zone`
- `Domain controller DNS client configuration`
  - `DNS client interface-specific configuration`
    - Summary table
      - Columns: `Property` followed by one column for each domain controller network interface; label each interface column with the domain controller's short host name only
      - If a domain controller has multiple interfaces, repeat its short host name for each interface column; the `Interface name` row distinguishes them
      - Rows: `Interface name`, `IPv4 DNS server addresses, in order`, `IPv6 DNS server addresses`, `DNS suffix for this connection`, `Register this connection's addresses in DNS`, `Use this connection's DNS suffix in DNS registration`
  - `DNS client global configuration`
    - Summary table
      - Columns: `Property` followed by one column for each domain controller
      - Rows: `Append primary and connection specific DNS suffixes`, `DNS suffixes to append`, `Use suffix search list`, `Suffix search list`, `Append parent suffixes of the primary DNS suffix`, `Use devolution`, `Devolution level`
- `DNS server configuration`

  - Summary table

    - Columns: `Property` followed by one column for each target whose DNS Server configuration query returned settings
    - A successful DNS Server configuration query supports identifying that target as a DNS server; an NS-response match alone does not
    - Rows: `Interfaces to listen on`, `Forwarders`, `Number of seconds before forward queries time out`, `Use root hints if no forwarders are available`, `DNS recursion - Enabled`, `DNS recursion - Additional timeout`, `DNS recursion - Retry interval`, `DNS recursion - Timeout`, `DNS recursion - Secure response`, `Enable BIND secondaries`, `Fail on load if bad zone data`, `Enable round robin`, `Enable netmask ordering`, `Secure cache against pollution`, `Enable DNSSEC validation for remote responses`, `Name checking`, `Load zone data on startup`, `Enable automatic scavenging of stale records`, `Scavenging period`, `Scavenging no-refresh interval`, `Scavenging refresh interval`, `Log packets for debugging`, `Packet direction - Outgoing`, `Packet direction - Incoming`, `Transport protocol - UDP`, `Transport protocol - TCP`, `Packet contents - Queries/Transfers`, `Packet contents - Updates`, `Packet contents - Notifications`, `Packet type - Request`, `Packet type - Response`, `Log unmatched incoming response packets`, `Details`, `Filter packets by IP address`, `Filter`, `Event logging`, `Enable IPv6`, `Directory partitions enabled`, `Log file path`, `Maximum log file size`
    - Non-obvious mappings from row labels to Step 6 properties:

      - `Interfaces to listen on`: If the returned `ListeningIPAddress` and `AllIPAddress` values are identical, enter `All IP addresses`; otherwise, list the `ListeningIPAddress` values.
      - `Forwarders`: If `EnableReordering` is `true`, use `ReorderedIPAddress`; if it is `false`, use `IPAddress`. If reordering is enabled but `ReorderedIPAddress` is empty or unavailable, document that result instead of falling back to `IPAddress`.
      - `Enable netmask ordering`: `LocalNetPriority`
      - `Enable DNSSEC validation for remote responses`: `EnableDnsSec`
      - `Fail on load if bad zone data`: `StrictFileParsing`
      - `Load zone data on startup`: Populate from `BootMethod`. Map `0` to `Uninitialized`, `1` to `From file`, `2` to `From registry`, and `3` to `From Active Directory and registry`. Include the returned number in parentheses, such as `From Active Directory and registry (3)`. If the value is `Uninitialized`, add the following note after the table:

        > **Note:**
        >
        > `Uninitialized` is not a DNS Manager option. [MS-DNSP](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-dnsp/dc737abd-3e84-4814-a62a-9398c770f28f) specifies fallback through file-based persistent storage, then the directory server, then the local persistent DNS Zone Table.

      - `Event logging`: Map `EventLogLevel` to the DNS Manager Event Logging label: `0` is `No events`, `1` is `Errors only`, `2` is `Errors and warnings`, and values `3` through `7` are `All events`. Include the returned number in parentheses, such as `All events (4)`.
      - `Event logging` is separate from packet and query diagnostic flags such as `SendPackets`, `ReceivePackets`, `TcpPackets`, `UdpPackets`, and `Queries`; do not use those flags to determine the event logging label.
      - `Name checking`: Populate from `NameCheckFlag`. Map `0` to `Strict RFC (ANSI)`, `1` to `Non RFC (ANSI)`, `2` to `Multibyte (UTF8)`, and `3` to `All names`. Include the returned number in parentheses, such as `Multibyte (UTF8) (2)`.
      - `Scavenging period`: `ScavengingInterval`, recorded with its unit, such as `1 day` or `0 seconds`.
      - `Packet direction - Outgoing` and `Packet direction - Incoming`: `SendPackets` and `ReceivePackets`, respectively.
      - `Transport protocol - UDP` and `Transport protocol - TCP`: `UdpPackets` and `TcpPackets`, respectively.
      - `Packet contents - Queries/Transfers`: use `Queries` for the combined console option; `Get-DnsServerDiagnostics` returns no separate transfer property.
      - `Packet contents - Updates` and `Packet contents - Notifications`: `Update` and `Notifications`, respectively.
      - `Packet type - Request` and `Packet type - Response`: `QuestionTransactions` and `Answers`, respectively.
      - `Log packets for debugging`: This is active when any packet or query debug-logging flag returned by `Get-DnsServerDiagnostics` is true (`SendPackets`, `ReceivePackets`, `TcpPackets`, `UdpPackets`, `Queries`, `Answers`, `Notifications`, `Update`, `QuestionTransactions`, `UnmatchedResponse`, or `FullPackets`); otherwise, it is inactive.
      - `Details`: `FullPackets`
      - `Filter packets by IP address`: Filtering is active when `FilterIPAddressList` contains one or more addresses; otherwise, it is inactive.
      - `Filter`: `FilterIPAddressList`
      - `Maximum log file size`: `MaxMBFileSize`, recorded in bytes, such as `500000000 bytes`

  - `Root hints`
    - Summary table
      - Columns: `Root server`, `Address returned`, `Record type`, `DNS server configuration sources`
      - One row per root server; list the short host names of DNS servers whose `Get-DnsServerRootHint` configuration query returned that root hint

- `DNS zone configuration`
  - `Name servers ([zone apex](https://www.rfc-editor.org/rfc/rfc9499.html) NS records)`
    - Summary table
      - Columns: `Zone`, `Name servers` ("NS set"), `DNS server configuration sources`
      - Use one row per zone and NS set. Sort rows by `Zone`; for repeated zones, sort by `Name servers`. Sort names in each NS set. Source the name servers and configuration sources from zone apex NS records returned by `Get-DnsServerResourceRecord`. List only the domain controllers whose configuration query returned that NS set. If the returned NS sets differ by source, use a separate row for each set and its sources. Use `unknown` for unavailable details.
  - `Zone: {{zone name}}`
    - Summary table
      - Columns: `Property`, `Value`
      - Rows: `Type`, `AD-integrated`, `Directory partition`, `Replication scope`, `Dynamic updates`, `Zone transfers - allow zone transfers`, `Zone transfers - secondary servers`, `Zone transfers - automatically notify`, `Zone transfers - notify servers`, `Aging`, `No-refresh interval`, `Refresh interval`, `Master servers` (notably, for "stub" zones), `Primary nameservers` (the primary name server returned for this zone by `Get-DnsServerResourceRecord` on a specific DNS server, using the format "{{DNS server}}: {{primary nameserver}}"), `SOA - refresh interval`, `SOA - retry delay`, `SOA - expiration`, `SOA - minimum TTL`, `DNS server configuration sources`; list the DNS server short host names whose configuration queries returned the specified record
      - Populate `Zone transfers - allow zone transfers` from `SecureSecondaries` and `Zone transfers - automatically notify` from `Notify`. For `SecureSecondaries`, map `NoTransfer` to `No` and `TransferAnyServer`, `TransferToZoneNameServer`, and `TransferToSecureServers` to `Yes`. For `Notify`, map `NoNotify` to `No` and `Notify` and `NotifyServers` to `Yes`. Populate `Zone transfers - secondary servers` from `SecondaryServers` and `Zone transfers - notify servers` from `NotifyServers`; both are `string[]` properties, so use `(none)` when a returned list has no server entries. For stub zones, report these rows as `N/A (stub zone)`.
- `DNS endpoint name and address reconciliation`
  - Summary table
    - Columns: `DNS endpoint IP address`, `FQDN`, `Status`
    - Use one row per candidate IP, sorted by IP address; list multiple candidate FQDNs in the same cell, separated by commas. Use `(unknown)` when no candidate FQDN is known.
    - `Verified`: one unique, forward-confirmed FQDN with no conflicting successful DNS results
    - `Discrepancy`: multiple candidate FQDNs for one IP or other conflicting successful DNS results
    - `Unverified`: available evidence does not establish a candidate mapping
    - Put per-responder details in prose immediately below the summary table for `Discrepancy` rows only. Identify which responders returned each conflicting result. Do not list per-responder details for `Verified` or `Unverified` rows.
- `AD locator records and domain controller address records`
  - `AD locator records`
    - Summary table
      - Columns: `Locator records`, `Targets and ports`, `DNS responders`; add DNS server short host name to `DNS responders` to indicate which responders returned the records
      - Rows: `General and DC-specific LDAP, including site-specific and site-specific DC-specific LDAP`, `PDC LDAP`, `General, DC-specific, and site-specific Kerberos`, `General and site-specific global catalog; general and site-specific LDAP global catalog`
      - For `Targets and ports`, compare each returned SRV target FQDN case-insensitively with the domain controller FQDNs in the current forest inventory. When it matches, display that inventory entry's short `Host` value. When it does not match, retain the returned FQDN and record the discrepancy for verification; do not strip suffixes blindly. Sort target-and-port entries alphabetically by displayed host name.
  - `Domain controller address records`
    - Summary table
      - Columns: `Domain controller`, `Record type`, `Addresses returned`, `DNS responders`
      - One row per domain controller/record type/addresses returned result; add DNS server short host name to `DNS responders` only for servers that returned the record; if a DNS query succeeds with no requested-type answer, substitute "No records returned" for the addresses returned. Record a DNS negative response, query failure, or unrun query distinctly; do not report a failure or unrun query as an empty response.
  - `Directory System Agent (DSA) records`
    - Summary table
      - Columns: `Domain controller`, `DSA GUID`, `CNAME target`, `DNS responders`
      - One row per distinct domain controller/CNAME target result, add DNS server short host name to `DNS responders` to indicate which responders returned the record
- `Phase 3 collection and verification`
  - Unordered list
    - `**Collection timestamp recorded at start:**` `{{timestamp}}`
    - `**Runbook:** [[{{runbook title}}|{{runbook ID}}]], revision` `{{commit hash}}`
    - `**Executing account:**` `{{username or UPN}}`
    - `**Collection workstation:**` `{{workstation FQDN}}`
    - `**PowerShell module versions:**` `{{module names and versions, sorted by module name}}`
    - Record only failed or unrun queries, sanitized errors, unresolved trust targets, discrepancies, and coverage limitations when present

## Validation

Phase 3 discovery for a forest is complete when its reviewed forest note records the following and no required query remains failed or unrun:

- Collection timestamp, runbook revision, executing account, workstation, and module versions.
- Trust relationships and relevant DNS namespaces in the trust table; identify unresolved or unverified targets only when present.
- Required source and responder columns for successful results; record servers with failures, unrun queries, ambiguities, or discrepancies.
- DNS client resolver addresses and order, per-interface suffix and registration settings, and global suffix-search settings for each domain controller, or a clear account of each failed or unrun query.
- DNS server listening settings, recursion, forwarders, root hints (name servers, addresses, and record types), cache pollution protection, and server scavenging settings.
- Relevant AD domain and forest `_msdcs` zones, including zone type, AD integration and replication scope where applicable, dynamic updates, relevant transfer properties, aging settings, and SOA/NS apex data (SOA refresh, retry, expiration, and minimum-TTL).
- Relevant conditional forwarders, stub zones, and delegations used for AD or trusted namespaces.
- Selected LDAP, Kerberos, PDC, global-catalog, site-specific, DC-host A/AAAA, and DSA GUID CNAME outcomes and responders in the prescribed tables. For failures, unrun queries, ambiguities, or discrepancies, record the DNS server and relevant details.
- DNS endpoint mapping summary for IPs from the specified configuration sources, with each candidate FQDN, its `Verified`, `Discrepancy`, or `Unverified` status, and per-responder details in prose for discrepancies only.
- Every failed or unrun query. Distinguish a successful empty response from a failure or an unrun query when it affects a required summary result; do not infer missing facts.

As soon as a forest meets these criteria, update `Discovery status` in the forest profile and [[Active Directory/AGENTS|AGENTS]] to `Phase 3 complete`.

Do not begin Phase 3 until Phase 2 is complete for all four forests. Do not begin Phase 4 until Phase 3 is complete for all four forests.

## Rollback

Not applicable. This procedure reads directory, DNS server, DNS client, and DNS query state; it does not change Active Directory, DNS, domain controllers, or the workstation configuration.

## Escalation

If a query is blocked by connectivity, permissions, or another error, record the forest/domain, DNS server or domain controller, query, sanitized error, and timestamp. Use the organization's normal support path. Do not request new privileges or enable remote services for this collection. Keep affected coverage incomplete until an authorized operator or approved method resolves the blocker. If a result contains unexpected personal or unapproved data, stop and discuss handling before sharing it.

## Evidence to retain

- Reviewed forest findings summarized in the prescribed tables, with collection provenance; include caveats only when they explain an exception.
- Required table sources and responders; include target and evidence details for query failures or incomplete coverage.
- Query failures or incomplete coverage, including the forest/domain, server or domain controller, query, sanitized error, and timestamp.
- Do not retain raw output in the public repository, or collect unrelated zone records, secrets, credentials, or unredacted personal data.

## References

- [Get-DnsServerZone](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverzone?view=windowsserver2025-ps)
- [Set-DnsServerPrimaryZone](https://learn.microsoft.com/en-us/powershell/module/dnsserver/set-dnsserverprimaryzone?view=windowsserver2025-ps)
- [Manage DNS zones using DNS server in Windows Server](https://learn.microsoft.com/en-us/windows-server/networking/dns/manage-dns-zones)
- [Get-DnsServerZoneAging](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverzoneaging?view=windowsserver2025-ps)
- [Get-DnsServerScavenging](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverscavenging?view=windowsserver2025-ps)
- [Get-DnsServerZoneDelegation](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverzonedelegation?view=windowsserver2025-ps)
- [Get-DnsServerResourceRecord](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=windowsserver2025-ps)
- [Get-DnsServerSetting](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserversetting?view=windowsserver2025-ps)
- [Get-DnsServerRecursion](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverrecursion?view=windowsserver2025-ps)
- [Get-DnsServerForwarder](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverforwarder?view=windowsserver2025-ps)
- [Get-DnsServerCache](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsservercache?view=windowsserver2025-ps)
- [Get-DnsServerDiagnostics](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverdiagnostics?view=windowsserver2025-ps)
- [Enable DNS Logging and Diagnostics in Windows Server](https://learn.microsoft.com/en-us/windows-server/networking/dns/dns-logging-and-diagnostics)
- [Dnscmd `/namecheckflag`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dnscmd)
- [Change the name-checking method used by the DNS server (Windows Server 2003)](<https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2003/cc779394(v=ws.10)>)
- [Complying with Name Restrictions for Hosts and Domains (Windows 2000 Server)](<https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-2000-server/cc959336(v=technet.10)>)
- [Verifying DNS server configuration](<https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2003/cc784883(v=ws.10)>)
- [Get-DnsServerRootHint](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverroothint?view=windowsserver2025-ps)
- [Get-DnsClient](https://learn.microsoft.com/en-us/powershell/module/dnsclient/get-dnsclient?view=windowsserver2025-ps)
- [Get-DnsClientServerAddress](https://learn.microsoft.com/en-us/powershell/module/dnsclient/get-dnsclientserveraddress?view=windowsserver2025-ps)
- [Get-DnsClientGlobalSetting](https://learn.microsoft.com/en-us/powershell/module/dnsclient/get-dnsclientglobalsetting?view=windowsserver2025-ps)
- [Resolve-DnsName](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname?view=windowsserver2025-ps)
- [Get-ADTrust](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adtrust?view=windowsserver2025-ps)
- [Verify that SRV DNS records have been created](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/verify-srv-dns-records-have-been-created)
- [Locating Active Directory Domain Controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [MS-ADTS: DNSRegistrationSettings](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/76bc11f0-8bc2-4d6c-a643-328f479aae1b)
- [DNS Terminology (RFC 9499)](https://www.rfc-editor.org/rfc/rfc9499.html)
- [[RB-AD-001 - Phase-1 (forest topology discovery)]]
- [[RB-AD-002 - Phase-2 (sites, subnets, and domain controllers)]]
