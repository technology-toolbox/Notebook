---
created: 2026-12-09T11:19:21-07:00
modified: 2026-12-11T05:50:36-07:00
---

## Introduction

This runbook collects a read-only DNS configuration and Active Directory locator-record baseline for one forest during Phase 3 discovery. Run it once per forest in this order: `TECHTOOLBOX`, `FABRIKAM`, `EXTRANET`, then `CONTOSO`. Complete Phase 3 for all four forests before starting Phase 4.

## Scope

Collect the DNS zones and zone-level settings needed to understand Active Directory name resolution; DNS server configuration and relevant forwarding/delegation dependencies; DNS client resolver settings on every domain controller; and selected Active Directory locator records.

Review only AD locator records and the DNS records at the zone apex that identify SOA and name-server data. Do not inventory all records in a zone or unrelated application records. Include relevant trusted DNS namespaces and the forwarding, stub-zone, or delegation path used to resolve them. Reverse lookup zones and other DNS data are out of scope unless the operator confirms they are necessary to explain AD name resolution.

This is a configuration and name-resolution inventory, not a DNS health check or troubleshooting procedure. DNS query responses do not prove that a target service is running or that a DNS server is authoritative for a zone. Do not change DNS, AD, or domain controller settings.

## Trigger

Run once for each forest as part of Phase 3 discovery. Complete the phase for all four forests before beginning Phase 4.

## Safety

- Use the current logon credentials. Do not enter credentials into this runbook or save them in the repository.
- These queries can reveal DNS server addresses, internal namespaces, hostnames, AD topology, and security-related configuration. The reviewed infrastructure facts in this scope are approved for public documentation. Inspect output before sharing it; do not share unrelated zone names, unredacted personal data, credentials, secrets, or other information not approved for public sharing.
- Commands display results in the approved workstation's PowerShell console. Do not use `Start-Transcript`, `Out-File`, `Export-*`, or output redirection to save raw results. Share only reviewed, relevant results in the session; do not commit raw output.
- If unexpected personal data, credentials, secrets, or information outside the approved public scope appears, stop and discuss handling before sharing it. This runbook does not require a separate private data store.
- Do not run any `Set-*`, `Add-*`, `Remove-*`, `Register-DnsClient`, `Clear-DnsServerCache`, `ipconfig /registerdns`, or other configuration-changing or cache-clearing commands.
- Do not run `dcdiag`, `nltest`, replication diagnostics, or other health checks. A successful DNS query is evidence only of the response returned to that query at that time.
- Distinguish an empty result from a failed, inaccessible, or unrun query. A failed query is not evidence that a zone or record does not exist.
- Do not enable PowerShell remoting, Remote Server Administration Tools, firewall rules, services, or DNS features to make a query work. If the required access is not already approved, skip the query and record the limitation.

## Required access

- An approved Windows workstation with the Active Directory, DNS Server, and DNS Client PowerShell modules available.
- Network and DNS connectivity to the forest being documented, plus directory read access to each domain.
- An account authorized to read the relevant DNS server configuration. Do not request elevated access solely for this inventory.
- For remote DNS client queries, an already-approved PowerShell remoting path and permissions. If remoting is not approved, an authorized operator can run the read-only client queries locally on each domain controller.
- DNS server names or addresses from verified sources collected during this phase, such as domain controller DNS client configuration, authoritative NS records, or confirmation from the DNS operator. Do not assume every domain controller runs DNS.
- Access to the Notebook repository's commit history through Git or GitHub to identify the runbook revision used.

## Decision flow

- If RSAT or the required modules are unavailable, stop the affected query and record the blocker. Do not install modules as part of this runbook.
- If the forest name or root domain does not match the expected forest, stop.
- If a query succeeds, review and record the finding with its source and caveats.
- If a query fails because of connectivity or permissions, record the target, query, and sanitized error. Mark affected coverage incomplete; do not infer an empty result or missing DNS role.
- If the DNS server target list cannot be established from verified sources, record that limitation and keep the forest's DNS server coverage incomplete.
- After Phase 3 is complete for each forest in the agreed order, proceed to Phase 4.

## Procedure

### 1. Record execution details

Run this step first from the same PowerShell session, account, and workstation used for the remaining procedure. It stops if the workstation is not domain-joined or its FQDN cannot be determined.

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

Record the output and any errors. Account usernames may be included as-is.

From the Notebook repository root, identify the committed runbook revision used for collection:

```powershell
# READ-ONLY
git log -1 --format=%h -- "Active Directory/Runbooks/RB-AD-003 - *.md"
```

If Git is unavailable, use the runbook's GitHub file history to identify the same revision.

### 2. Import Active Directory modules and get forest information

Run this procedure using an account in the forest being documented.

```powershell
# READ-ONLY (module imports affect only this PowerShell session)
Import-Module ActiveDirectory
Import-Module DnsServer
Import-Module DnsClient

Get-Module ActiveDirectory, DnsServer, DnsClient |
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

### 3. Get DNS domain controllers and relevant DNS namespaces

The domain list and controller inventory determine the expected AD namespaces and locator targets. Query the current AD trust objects during this phase to identify candidate DNS namespaces for trusted domains.

```powershell
# READ-ONLY
Write-Output ""
Write-Output "## DNS domain controller and relevant DNS namespaces"
Write-Output ""

$DomainControllerTargets = foreach ($DomainName in $Forest.Domains) {
    $NameServerQuerySucceeded = $false
    $NameHosts = @()

    try {
        $NameHosts = @(
            Resolve-DnsName -Name $DomainName -Type NS -DnsOnly -NoHostsFile `
                -ErrorAction Stop |
                Where-Object Section -eq 'Answer' |
                Sort-Object NameHost |
                Select-Object -ExpandProperty NameHost
        )
        $NameServerQuerySucceeded = $true
    }
    catch {
        Write-Warning "Unable to query NS records for $DomainName; IsDnsServer is unknown: $($_.Exception.Message)"
    }

    Get-ADDomainController -Filter * -Server $DomainName |
        ForEach-Object {
            $DC = $_
            $DsaGuid = $null
            $IsDnsServer = $null

            if (-not [string]::IsNullOrWhiteSpace($DC.NTDSSettingsObjectDN)) {
                $NtdsSettings = Get-ADObject -Identity $DC.NTDSSettingsObjectDN `
                    -Server $DomainName -Properties objectGUID
                $DsaGuid = $NtdsSettings.ObjectGUID.Guid
            }

            if ($NameServerQuerySucceeded) {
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
            }

            [PSCustomObject]@{
                Domain = $DomainName
                HostName = $DC.HostName
                Site = $DC.Site
                IsGlobalCatalog = $DC.IsGlobalCatalog
                IsDnsServer = $IsDnsServer
                DsaGuid = $DsaGuid
            }
        }
}

Write-Output ""
Write-Output "### Domain controllers"
Write-Output ""

$DomainControllerTargets |
    Sort-Object Domain, HostName |
    Format-List
```

Query trust objects from each domain in the current forest. Dotted trust target values are candidates for the later SOA and NS queries, not verified DNS namespaces. Do not derive a DNS namespace from a single-label trust target. Use the current-phase DNS evidence to confirm candidates; if a target cannot be confirmed as a relevant DNS namespace, record it as unknown and mark the affected coverage incomplete. Record a successful empty trust query separately from a failed or unrun query.

```powershell
# READ-ONLY
Write-Output ""
Write-Output "### Trusts"
Write-Output ""

$TrustSummary = foreach ($DomainName in $Forest.Domains) {
    Get-ADTrust -Filter * -Server $DomainName |
        Select-Object @{Name = 'QueriedDomain'; Expression = { $DomainName }},
            Source, Target, Direction, TrustType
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

Add any verified parent-zone, conditional-forwarder, or stub-zone names that provide resolution for these trust namespaces. If a namespace or trust target cannot be verified, record it as unknown rather than inventing a value.

### 4. Get domain controller DNS client configuration

This step reads the configured DNS resolver addresses for each domain controller, interface-specific suffix and registration settings, and global suffix-search settings. Omit pseudo-interface entries whose aliases contain `Pseudo-Interface` from both interface-specific details and configured DNS server addresses. This step does not change client configuration.

Run remotely only over an already-approved PowerShell remoting path. If that path is unavailable, skip the remote query and have an authorized operator run the same read-only commands locally on the affected controller. Do not enable remoting.

```powershell
# READ-ONLY (remote query requires pre-approved PowerShell remoting)
Write-Output ""
Write-Output "## Domain controller DNS client configuration"
Write-Output ""

$DnsClientConfigurationQuery = {
    # Important: omit pseudo-interfaces from DNS client configuration

    Write-Output "DNS client interface-specific configuration:"
    Get-DnsClient |
        Where-Object { $_.InterfaceAlias -notlike '*Pseudo-Interface*' } |
        Select-Object InterfaceAlias, InterfaceIndex, ConnectionSpecificSuffix,
            RegisterThisConnectionsAddress, UseSuffixWhenRegistering |
        Format-List

    Write-Output "Configured DNS server addresses:"
    Get-DnsClientServerAddress |
        Where-Object { $_.InterfaceAlias -notlike '*Pseudo-Interface*' } |
        Select-Object InterfaceAlias, InterfaceIndex, AddressFamily, ServerAddresses |
        Format-List

    Write-Output "DNS client global configuration:"
    Get-DnsClientGlobalSetting | Format-List
}

$DomainControllerTargets |
    Sort-Object Domain, HostName |
    ForEach-Object {
        Write-Output "Domain controller: $($_.HostName)"
        Write-Output ("=" * 80)

        Invoke-Command -ComputerName $_.HostName `
            -ScriptBlock $DnsClientConfigurationQuery
    }
```

Record each controller's real network interfaces, configured resolver addresses and order, connection-specific suffix, address-registration settings, global suffix search list, and whether the query succeeded. Omit pseudo-interface entries whose aliases contain `Pseudo-Interface`; retain legitimate virtual adapters. Treat loopback addresses as local to the controller that reported them; do not query a loopback address from the workstation as if it identified that controller.

### 5. Get DNS records and verify configuration

Use resolver addresses from Step 4 as initial DNS query targets. Add verified DNS server names or addresses confirmed during this phase by the DNS operator. Query the SOA/NS data for the relevant namespaces against these known targets:

```powershell
# READ-ONLY
Write-Output ""
Write-Output "## DNS records and verification"
Write-Output ""

$DnsSeedServers = @(
    # Add verified resolver IP addresses or DNS server names from Step 4
    # or confirmed by the DNS operator during this phase. Map loopback
    # addresses to the controller that reported them.
)

foreach ($DnsServer in $DnsSeedServers) {
    Write-Output "DNS server: $DnsServer"
    Write-Output ("=" * 80)

    foreach ($ZoneName in $RelevantZoneNames) {
        Write-Output "Zone: $ZoneName"
        Write-Output ("-" * 80)

        Write-Output "NS response for $ZoneName from ${DnsServer}:"
        Resolve-DnsName -Name $ZoneName -Type NS -Server $DnsServer `
            -DnsOnly -NoHostsFile |
            Format-List

        Write-Output "SOA response for $ZoneName from ${DnsServer}:"
        Resolve-DnsName -Name $ZoneName -Type SOA -Server $DnsServer `
            -DnsOnly -NoHostsFile |
            Format-List
    }
}
```

Use the returned name-server targets, the controller resolver settings, and verified DNS inventory to construct the complete target list for this forest:

```powershell
# READ-ONLY (set this list from reviewed, verified sources before running later steps)
$DnsServerTargets = @(
    # Add every known DNS server that hosts relevant AD zones or is
    # configured as a resolver for a domain controller.
)
```

Do not assume every domain controller runs DNS or that the seed resolver list is complete. A DNS response does not by itself prove that the responding server hosts the zone. If the list of DNS servers cannot be established or a target cannot be queried, record the source and limitation; keep the affected server coverage incomplete.

### 6. Get DNS server configuration

Run the following read-only queries against each verified DNS server target. `Get-DnsServerZone` settings include zone type, AD integration and replication information where applicable, dynamic updates, and other returned zone-level properties. Conditional forwarders are represented as DNS zones; include those relevant to the trusted namespaces identified above.

```powershell
# READ-ONLY
Write-Output ""
Write-Output "## DNS server configuration"
Write-Output ""

foreach ($DnsServer in $DnsServerTargets) {
    Write-Output "DNS server: $DnsServer"
    Write-Output ("=" * 80)

    Write-Output "DNS server settings: $DnsServer"
    Get-DnsServerSetting -ComputerName $DnsServer -All |
        Select-Object ComputerName, ListeningIPAddress, AllIPAddress,
            EnableIPv6, EnableDnsSec, EnableDirectoryPartitions |
        Format-List

    Write-Output "DNS recursion settings: $DnsServer"
    Get-DnsServerRecursion -ComputerName $DnsServer | Format-List

    Write-Output "DNS forwarder settings: $DnsServer"
    Get-DnsServerForwarder -ComputerName $DnsServer | Format-List *

    Write-Output "DNS root hints: $DnsServer"
    Get-DnsServerRootHint -ComputerName $DnsServer | Format-List *

    Write-Output "DNS server scavenging settings: $DnsServer"
    Get-DnsServerScavenging -ComputerName $DnsServer | Format-List
}
```

Record the listening addresses, relevant server settings, recursion configuration, forwarder targets and timeouts, root hints where applicable, and server scavenging settings. Root hints are a configured fallback, not proof that they are used for a particular query. Preserve returned values; do not infer unreturned defaults.

### 7. Get zone configuration and apex records

For each DNS server, inspect only the AD domain zones, the forest `_msdcs` zone, and verified zones or forwarders needed for the relevant trust namespaces. Use `Format-List` so returned DNS details remain readable.

```powershell
# READ-ONLY
Write-Output ""
Write-Output "## Zone configuration and apex records"
Write-Output ""

foreach ($DnsServer in $DnsServerTargets) {
    Write-Output "DNS server: $DnsServer"
    Write-Output ("=" * 80)

    foreach ($ZoneName in $RelevantZoneNames) {
        Write-Output "Zone: $ZoneName"
        Write-Output ("-" * 80)

        Write-Output "Zone configuration: $ZoneName on $DnsServer"
        $Zone = Get-DnsServerZone -ComputerName $DnsServer -Name $ZoneName
        $Zone | Format-List *

        if ($Zone -and $Zone.ZoneType -eq 'Primary') {
            Write-Output "Zone aging settings: $ZoneName on $DnsServer"
            Get-DnsServerZoneAging -ComputerName $DnsServer -Name $ZoneName |
                Format-List *
        }

        Write-Output "Zone delegations: $ZoneName on $DnsServer"
        Get-DnsServerZoneDelegation -ComputerName $DnsServer -Name $ZoneName |
            Format-List *

        Write-Output "Zone SOA record: $ZoneName on $DnsServer"
        Get-DnsServerResourceRecord -ComputerName $DnsServer `
            -ZoneName $ZoneName -RRType SOA -Node |
            Format-List *

        Write-Output "Zone apex NS records: $ZoneName on $DnsServer"
        Get-DnsServerResourceRecord -ComputerName $DnsServer `
            -ZoneName $ZoneName -RRType NS -Node |
            Format-List *
    }
}
```

Record zone type, whether it is AD-integrated, its replication scope or directory partition when returned, dynamic update setting, relevant zone-transfer properties when returned, aging settings for primary zones, and any relevant delegation. Record the [zone apex](https://datatracker.ietf.org/doc/draft-ietf-dnsop-dns-terminology/03/) SOA and NS values. A successful query returning no delegation is different from a failed query. `Get-DnsServerZoneAging` applies to primary zones; do not treat it as a failure when the zone is not primary.

For any relevant conditional forwarder or stub zone whose name differs from the AD domain or `_msdcs` zone names, add its verified name to `$RelevantZoneNames` before running this step. Do not enumerate unrelated zone records.

### 8. Get AD locator records

First verify site DNS labels using only evidence collected during this phase. The `Site` values in `$DomainControllerTargets` are candidate site names, not verified DNS labels. For each candidate, query the targeted LDAP site locator name against every verified DNS server for each domain that has a current-phase domain controller in that site. Do not copy labels from Phase 2 notes, assume a site's display name is its DNS label, or transform or guess how special characters are encoded. A candidate is verified only when an SRV target matches a domain controller in the current-phase inventory with the queried domain and candidate site. Record mismatched targets as discrepancies; do not verify that candidate. A successful query with no SRV answer, a failed query, and a query that was unavailable or not run are different outcomes. Do not enumerate zone records.

The probe below tests candidate names exactly as collected. A candidate containing a dot or backslash is not queried because it cannot be tested as one unescaped DNS label without transforming it; record that probe as unrun and leave the candidate unverified. If no label is verified, `$SiteDnsLabels` remains empty.

```powershell
# READ-ONLY
$SiteNameCandidates = @(
    $DomainControllerTargets |
        Where-Object { -not [string]::IsNullOrWhiteSpace($_.Site) } |
        Select-Object -ExpandProperty Site -Unique |
        Sort-Object
)

$SiteDnsLabels = @()
$VerifiedSiteDnsLabels = @()

if ($SiteNameCandidates.Count -eq 0) {
    Write-Output "No site-name candidates were returned in the current-phase domain controller inventory."
}

if (@($DnsServerTargets).Count -eq 0) {
    Write-Output "Site-label probes were not run because no verified DNS server targets are available."
}

foreach ($SiteNameCandidate in $SiteNameCandidates) {
    $CandidateDomains = @(
        $DomainControllerTargets |
            Where-Object { $_.Site -eq $SiteNameCandidate } |
            Select-Object -ExpandProperty Domain -Unique |
            Sort-Object
    )
    $CandidateHasMatchingAnswer = $false
    $CandidateHasMismatch = $false

    if ($SiteNameCandidate.Contains('.') -or $SiteNameCandidate.Contains('\')) {
        Write-Output "Site-label probe not run: candidate cannot be queried as a single unescaped label: $SiteNameCandidate"
        continue
    }

    foreach ($DomainName in $CandidateDomains) {
        $ProbeName = "_ldap._tcp.$SiteNameCandidate._sites.$DomainName"

        foreach ($DnsServer in $DnsServerTargets) {
            Write-Output "Site-label SRV probe: $ProbeName from $DnsServer"

            try {
                $ProbeResults = @(
                    Resolve-DnsName -Name $ProbeName -Type SRV -Server $DnsServer `
                        -DnsOnly -NoHostsFile -ErrorAction Stop
                )
                $SrvAnswers = @(
                    $ProbeResults |
                        Where-Object { $_.Type -eq 'SRV' -and $_.Section -eq 'Answer' }
                )

                if ($SrvAnswers.Count -eq 0) {
                    Write-Output "No SRV answer returned for $ProbeName from $DnsServer."
                    $ProbeResults |
                        Select-Object Name, Type, Section, NameHost, NameTarget |
                        Format-List
                    continue
                }

                $SrvAnswers |
                    Select-Object Name, NameTarget, Port, Priority, Weight, TTL |
                    Format-List

                foreach ($SrvAnswer in $SrvAnswers) {
                    $Target = $SrvAnswer.NameTarget.TrimEnd('.')
                    $InventoryMatch = @(
                        $DomainControllerTargets |
                            Where-Object {
                                $_.Domain -eq $DomainName -and
                                $_.Site -eq $SiteNameCandidate -and
                                -not [string]::IsNullOrWhiteSpace($_.HostName) -and
                                [string]::Equals(
                                    $_.HostName.TrimEnd('.'),
                                    $Target,
                                    [StringComparison]::OrdinalIgnoreCase
                                )
                            }
                    )
                    $TargetMatchesInventory = $InventoryMatch.Count -gt 0

                    if ($TargetMatchesInventory) {
                        $CandidateHasMatchingAnswer = $true
                    }
                    else {
                        $CandidateHasMismatch = $true
                    }

                    [PSCustomObject]@{
                        CandidateSiteName = $SiteNameCandidate
                        ProbeName = $ProbeName
                        DnsServer = $DnsServer
                        SrvTarget = $Target
                        MatchesCurrentPhaseSiteInventory = $TargetMatchesInventory
                    } | Format-List
                }
            }
            catch {
                Write-Warning "Site-label SRV probe failed for $ProbeName on $DnsServer; record the sanitized error: $($_.Exception.Message)"
            }
        }
    }

    if ($CandidateHasMatchingAnswer -and -not $CandidateHasMismatch) {
        $VerifiedSiteDnsLabels += $SiteNameCandidate
        Write-Output "Site DNS label verified by targeted SRV responses and current-phase inventory: $SiteNameCandidate"
    }
    else {
        Write-Output "Site DNS label not verified; record site-specific locator coverage as unknown or incomplete: $SiteNameCandidate"
    }
}

$SiteDnsLabels = @($VerifiedSiteDnsLabels | Sort-Object -Unique)

Write-Output "Verified site DNS labels:"
$SiteDnsLabels | Format-List
```

Record each candidate's probe name, DNS server, returned SRV targets, inventory match or discrepancy, and whether the probe succeeded, returned no SRV answer, failed, was unavailable, or was not run. Sanitize errors before sharing them. A candidate is not verified by a successful empty response or by a matching name alone; at least one returned SRV target must match the current-phase domain and site inventory, and no returned target may contradict that inventory.

Query the following locator record names against each verified DNS server. These names are constructed from the forest's actual domains, root domain, and verified site DNS labels.

```powershell
# READ-ONLY
Write-Output ""
Write-Output "## AD locator records"
Write-Output ""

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

foreach ($DnsServer in $DnsServerTargets) {
    Write-Output "DNS server: $DnsServer"
    Write-Output ("=" * 80)

    foreach ($RecordName in $LocatorNames) {
        Write-Output "SRV query: $RecordName from $DnsServer"
        Resolve-DnsName -Name $RecordName -Type SRV -Server $DnsServer `
            -DnsOnly -NoHostsFile |
            Format-List
    }
}
```

Review SRV targets, ports, priorities, weights, and TTLs. Use the current-phase domain controller inventory to interpret whether a returned target is expected to provide LDAP, Kerberos, PDC, or global-catalog service. A missing site-specific global-catalog record is not by itself a failure if the site has no global catalog; verify against the current controller inventory.

Query A and AAAA records only for the domain controllers identified in Step 3, against the same DNS servers. The queries must not enumerate all A or AAAA records in a zone.

```powershell
# READ-ONLY
foreach ($DnsServer in $DnsServerTargets) {
    Write-Output "DNS server: $DnsServer"
    Write-Output ("=" * 80)

    foreach ($DC in $DomainControllerTargets) {
        if ([string]::IsNullOrWhiteSpace($DC.HostName)) {
            Write-Output "Unknown DNS host name for domain controller in $($DC.Domain)"
            continue
        }

        foreach ($RecordType in @('A', 'AAAA')) {
            Write-Output "$RecordType query: $($DC.HostName) from $DnsServer"
            Resolve-DnsName -Name $DC.HostName -Type $RecordType `
                -Server $DnsServer -DnsOnly -NoHostsFile |
                Format-List
        }

        if (-not [string]::IsNullOrWhiteSpace($DC.DsaGuid)) {
            $DsaCname = "$($DC.DsaGuid)._msdcs.$ForestRoot"
            Write-Output "DSA GUID CNAME query: $DsaCname from $DnsServer"
            Resolve-DnsName -Name $DsaCname -Type CNAME -Server $DnsServer `
                -DnsOnly -NoHostsFile |
                Format-List
        }
    }
}
```

Record the returned DC host addresses and DSA GUID CNAME targets where present. If an SRV response references a target not listed in the current-phase domain controller inventory, record the discrepancy and verify it before documenting an interpretation. These queries test DNS responses only; they do not test whether the advertised services are reachable or healthy.

### 9. Review and document this forest before continuing

Review the collected evidence with the operator. Share only reviewed results needed to confirm findings. Do not paste raw command output into the notebook. Record verified findings, provenance, caveats, and failed or unrun queries in the forest's note. Then repeat this procedure for the next forest in the agreed order.

Document the results for this phase in a separate section with heading `Phase 3: DNS configuration and AD records` and include the following subsections:

- `Domain controllers, trusts, and DNS zones relevant to Active Directory`
  - `Domain controllers`
    - `{{NetBIOS domain name}} domain controllers:`
      - Summary table
        - Columns: `Host`, `Site`, `Global catalog`, `DNS server`
        - One row per domain controller; use its short host name in `Host`
  - `Trusts`
    - `{{NetBIOS domain name}} has {{number}} trust relationship(s):`
      - Create a separate summary table for each trust
        - Columns: `Property`, `Value`
        - Rows: `This domain`, `Other domain`, `Trust type`, `Direction`, `Relevant DNS namespace`
  - `DNS zones relevant to Active Directory`
    - Summary table
      - Columns: `Zone`, `Comment`
      - One row per DNS zone relevant to Active Directory
- `Domain controller DNS client configuration`
  - `DNS client interface-specific configuration`
    - Summary table
      - Columns: `Property` followed by one column for each domain controller network interface
      - Rows: `Interface name`, `IPv4 DNS server addresses, in order`, `IPv6 DNS server addresses`, `For resolution of unqualified names`, `DNS suffix for this connection`, `Register this connection's addresses in DNS`, `Use this connection's DNS suffix in DNS registration`
  - `DNS client global configuration`
    - Summary table
      - Columns: `Property` followed by one column for each domain controller
      - Rows: `Use suffix search list`, `Suffix search list`, `Use devolution`, `Devolution level`
- `DNS server configuration`
  - Summary table
    - Columns: `Property` followed by one column for each verified DNS server
    - Rows: `Listening addresses`, `IPv6 enabled`, `DNSSEC enabled`, `Directory partitions enabled`, `Recursion`, `Forwarders`, `Root hints enabled`, `Scavenging settings`
  - `Root hints`
    - Summary table
      - Columns: `Root server`, `Address returned`, `Record type`, `DNS servers`
      - One row per root server; add DNS server short host name to `DNS servers` to indicate which DNS server(s) returned the record
- `DNS zone configuration`
  - `Name servers ([zone apex](https://datatracker.ietf.org/doc/draft-ietf-dnsop-dns-terminology/03/) NS responses)`
  - `Zone: {{zone name}}`
    - Summary table
      - Columns: `Property`, `Value`
      - Rows: `Type`, `AD-integrated`, `Directory partition`, `Replication scope`, `Dynamic updates`, `Zone transfers`, `Aging`, `No-refresh interval`, `Refresh interval`, `Master servers` (notably, for "stub" zones), `Primary nameservers` (the primary name server returned for this zone from a specific DNS server using the format "{{DNS server}}: {{primary nameserver}}"), `SOA - refresh interval`, `SOA - retry delay`, `SOA - expiration`, `SOA - minimum TTL`, `DNS servers`; add DNS server short host name to `DNS servers` to indicate which DNS server(s) returned the record
- `AD locator records and domain controller address records`
  - `AD locator records`
    - Summary table
      - Columns: `Locator records`, `Targets and ports`, `DNS servers`; add DNS server short host name to `DNS servers` to indicate which DNS server(s) returned the records
      - Rows: `General and DC-specific LDAP, including site-specific and site-specific DC-specific LDAP`, `PDC LDAP`, `General, DC-specific, and site-specific Kerberos`, `General and site-specific global catalog; general and site-specific LDAP global catalog`
    - Record each current-phase site-name candidate, the verified DNS label or unknown/incomplete status, the targeted probe and DNS servers queried, matching controller evidence, discrepancies, and whether each probe succeeded, returned no SRV answer, failed, was unavailable, or was not run. If no label is verified, keep `$SiteDnsLabels` empty and mark site-specific locator coverage unknown or incomplete rather than guessing.
  - `Domain controller address records`
    - Summary table
      - Columns: `Domain controller`, `Record type`, `Addresses returned`, `DNS servers`
      - One row per domain controller/record type/addresses returned result, listing the DNS servers that returned it; if a DNS query returns an empty response, substitute "No records returned" for the addresses returned
  - `Directory System Agent (DSA) records`
    - Summary table
      - Columns: `Domain controller`, `DSA GUID`, `CNAME target`, `DNS servers`; add DNS server short host name to `DNS servers` to indicate which DNS server(s) returned the record
      - One row per distinct controller/CNAME target result, listing the DNS servers that returned it
- `Phase 3 collection and verification`
  - Unordered list
    - `**Collection timestamp recorded at start:**` `{{timestamp}}`
    - `**Runbook:** [[{{runbook title}}|{{runbook ID}}]], revision` `{{commit hash}}`
    - `**Executing account:**` `{{username or UPN}}`
    - `**Collection workstation:**` `{{workstation FQDN}}`
    - `**PowerShell module versions:**` `{{module names and versions}}`
    - Record failed or unrun queries, sanitized errors, unresolved trust targets, discrepancies, caveats, and other coverage limitations

## Validation

Phase 3 discovery for a forest is complete when its reviewed forest note records the following and no required query remains failed or unrun:

- Collection timestamp, runbook revision, executing account, workstation, module versions, and the forest/domain covered.
- Current-phase AD trust target values, dotted trust namespace candidates, and any unresolved or unverified targets.
- The relevant DNS server target list and the evidence used to identify those targets; distinguish a verified list from an incomplete list.
- DNS client resolver addresses and order, per-interface suffix and registration settings, and global suffix-search settings for each domain controller, or a clear account of each failed or unrun query.
- DNS server listening settings, recursion, forwarders, relevant root-hint configuration, and server scavenging settings.
- Relevant AD domain and forest `_msdcs` zones, including zone type, AD integration and replication scope where applicable, dynamic updates, relevant transfer properties, aging settings, and SOA/NS apex data.
- Relevant conditional forwarders, stub zones, and delegations used for AD or trusted namespaces.
- Selected LDAP, Kerberos, PDC, global-catalog, site-specific, DC-host A/AAAA, and DSA GUID CNAME responses, with the DNS server queried and any discrepancies or unavailable records noted.
- For each site in the current-phase domain controller inventory, a verified site DNS label supported by targeted SRV responses and matching controller inventory, or an explicit unknown/incomplete status with successful-empty, failed, unavailable, and unrun probes distinguished. Do not infer labels; if none is verified, site-specific locator coverage is incomplete.
- Every failed or unrun query. Distinguish a successful empty response from a failure or an unrun query; do not infer missing facts.

Do not begin Phase 3 until Phase 2 is complete for all four forests. Do not begin Phase 4 until Phase 3 is complete for all four forests.

## Rollback

Not applicable. This procedure reads directory, DNS server, DNS client, and DNS query state; it does not change Active Directory, DNS, domain controllers, or the workstation configuration.

## Escalation

If a query is blocked by connectivity, permissions, or another error, record the forest/domain, DNS server or controller, query, sanitized error, and timestamp. Use the organization's normal support path. Do not request new privileges or enable remote services for this collection. Keep affected coverage incomplete until an authorized operator or approved method resolves the blocker. If a result contains unexpected personal or unapproved data, stop and discuss handling before sharing it.

## Evidence to retain

- Reviewed forest findings with collection timestamp, runbook revision, source, and caveats.
- Verified DNS server target list and the evidence used to identify it.
- Query failures or incomplete coverage, including the forest/domain, server or controller, query, sanitized error, and timestamp.
- Do not retain raw output in the public repository, or collect unrelated zone records, secrets, credentials, or unredacted personal data.

## References

- [Get-DnsServerZone](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverzone?view=windowsserver2025-ps)
- [Get-DnsServerZoneAging](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverzoneaging?view=windowsserver2025-ps)
- [Get-DnsServerScavenging](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverscavenging?view=windowsserver2025-ps)
- [Get-DnsServerZoneDelegation](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverzonedelegation?view=windowsserver2025-ps)
- [Get-DnsServerResourceRecord](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=windowsserver2025-ps)
- [Get-DnsServerSetting](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserversetting?view=windowsserver2025-ps)
- [Get-DnsServerRecursion](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverrecursion?view=windowsserver2025-ps)
- [Get-DnsServerForwarder](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverforwarder?view=windowsserver2025-ps)
- [Get-DnsServerRootHint](https://learn.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverroothint?view=windowsserver2025-ps)
- [Get-DnsClient](https://learn.microsoft.com/en-us/powershell/module/dnsclient/get-dnsclient?view=windowsserver2025-ps)
- [Get-DnsClientServerAddress](https://learn.microsoft.com/en-us/powershell/module/dnsclient/get-dnsclientserveraddress?view=windowsserver2025-ps)
- [Get-DnsClientGlobalSetting](https://learn.microsoft.com/en-us/powershell/module/dnsclient/get-dnsclientglobalsetting?view=windowsserver2025-ps)
- [Resolve-DnsName](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname?view=windowsserver2025-ps)
- [Get-ADTrust](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adtrust?view=windowsserver2025-ps)
- [Verify that SRV DNS records have been created](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/verify-srv-dns-records-have-been-created)
- [Locating Active Directory Domain Controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/dc-locator)
- [MS-ADTS: DNSRegistrationSettings](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/76bc11f0-8bc2-4d6c-a643-328f479aae1b)
- [DNS Terminology](https://datatracker.ietf.org/doc/draft-ietf-dnsop-dns-terminology/03/)
- [[RB-AD-001 - Phase-1 (forest topology discovery)]]
- [[RB-AD-002 - Phase-2 (sites, subnets, and domain controllers)]]
