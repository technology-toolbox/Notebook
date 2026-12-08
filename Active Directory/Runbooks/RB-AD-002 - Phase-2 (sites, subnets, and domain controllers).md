---
created: 2026-12-07T17:47:21-07:00
modified: 2026-12-08T05:50:24-07:00
---

## Introduction

This runbook supplements Phase 1 with a read-only inventory of sites, subnets, site links, replication topology configuration, and additional domain controller details for one Active Directory forest. Run it once per forest in this order: `TECHTOOLBOX`, `FABRIKAM`, `EXTRANET`, then `CONTOSO`. Complete Phase 2 for all four forests before starting Phase 3.

## Scope

Collect Active Directory site and subnet assignments; site-link and site-link-bridge settings; configured inter-site transports; NTDS Site Settings, including the intersite topology generator (ISTG) and options; replication connection objects; domain controller computer-object placement and OS version; and selected local domain controller settings, including Windows Time configuration and AD DS database, log, and SYSVOL paths.

This is a configuration inventory, not a replication-health check. Do not collect replication status, partner metadata, failure data, event logs, or troubleshoot replication. This procedure does not change Active Directory or domain controller settings.

## Trigger

Run once for each forest as part of Phase 2 discovery. Record the collection date, runbook revision, forest, and any queries that are unavailable or fail.

## Safety

- **Topology and system configuration are sensitive.** Even though real infrastructure names and topology are approved for this notebook, review all results before sharing. Do not commit raw command output, secrets, credentials, or unredacted personal data. Keep detailed evidence in an approved local/private location.
- Use only an account and workstation approved for read-only directory collection. Do not request elevated access or change permissions to complete this inventory.
- Remote domain controller queries require separately approved remoting and administrative access. Do not enable WinRM, Remote Registry, firewall rules, or services to make a query work. If the required access is not already approved, skip that query, record it as unavailable, and ask an authorized operator to collect it locally or through an approved method.
- Do not run any `Set-*`, `New-*`, `Remove-*`, `repadmin`, `dcdiag`, `w32tm /resync`, or other configuration, repair, or health-diagnostic commands as part of this phase.
- Distinguish an empty result from a failed or unrun query. A failure or inaccessible host is not evidence that an object or setting does not exist.
- The `w32tm /query /configuration` output may include configured time-source names. Review it before sharing.

## Required access

- A Windows workstation with the Active Directory PowerShell module (RSAT) available.
- Network and DNS connectivity to the forest being documented, plus directory read access to its configuration naming context and domains.
- For the optional remote domain controller details step: an approved PowerShell remoting path and permissions to read the specified registry values, share paths, and Windows Time configuration. Microsoft documents that `w32tm` requires local Administrators membership when run locally and Domain Admin membership for its remote `/computer` query mode. This runbook invokes `w32tm` locally within the remote session, not with `/computer`; do not obtain or use elevated membership solely for this inventory. If required access is not already approved, mark the data unavailable or have an authorized operator run the read-only commands locally on the controller.
- An approved local/private location for any detailed evidence retained during review. Do not save raw output to this public repository.

## Decision flow

- If RSAT is unavailable, the forest cannot be reached, or the returned forest identity is not the expected one, stop and record the blocker.
- Run the directory queries with the approved read-only account. Record successful empty results as empty; record failed, inaccessible, or unrun queries separately.
- Run the remote controller configuration query only where the required access is already approved. Never weaken controls to collect it.
- Review the results with the operator for each forest before moving to the next forest. Do not begin Phase 3 until Phase 2 is complete for all four forests.

## Procedure

### 1. Record execution details

Run this step first from the same PowerShell session, account, and machine that will run the remaining directory queries. It stops if the machine is not domain-joined or its FQDN cannot be determined.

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
    throw 'Unable to determine the execution host FQDN. Stop the runbook.'
}

$MachineFqdn = "$($ComputerSystem.DNSHostName).$($ComputerSystem.Domain)"

[PSCustomObject]@{
    ExecutingAccount = $ExecutingAccount
    RunStartTime = $RunStartTime
    MachineFqdn = $MachineFqdn
} | Format-List
```

### 2. Connect to and identify the forest

Set `$ExpectedForest` to the forest DNS name for this run. Use the agreed order:

| Forest      | Expected forest DNS name         |
| ----------- | -------------------------------- |
| TECHTOOLBOX | `corp.technologytoolbox.com`     |
| FABRIKAM    | `corp.fabrikam.com`              |
| EXTRANET    | `extranet.technologytoolbox.com` |
| CONTOSO     | `corp.contoso.com`               |

Run once in a session authenticated to the forest being documented. Do not enter credentials in the script or notebook.

```powershell
# READ-ONLY (module import affects only this PowerShell session)
$ExpectedForest = '<forest DNS name from the table above>'

Import-Module ActiveDirectory
Get-Module ActiveDirectory |
    Select-Object Name, Version |
    Format-List

$Forest = Get-ADForest
if ($Forest.Name -ne $ExpectedForest) {
    throw "Connected forest '$($Forest.Name)' does not match expected forest '$ExpectedForest'. Stop."
}

$RootDomain = $Forest.RootDomain
$RootDSE = Get-ADRootDSE -Server $RootDomain
$ConfigurationNamingContext = $RootDSE.ConfigurationNamingContext
$SitesContainer = "CN=Sites,$ConfigurationNamingContext"
$InterSiteTransportsContainer = "CN=Inter-Site Transports,$SitesContainer"

[PSCustomObject]@{
    ExpectedForest = $ExpectedForest
    Forest = $Forest.Name
    RootDomain = $RootDomain
    ConfigurationNamingContext = $ConfigurationNamingContext
} | Format-List
```

If the module import, forest discovery, or identity check fails, stop and record the exact query and a sanitized error. Do not continue using a default forest or a different identity.

### 3. Collect sites and subnet assignments

Sites describe logical locations; subnet objects associate network prefixes with sites. Record returned values as configured, without inferring physical locations or current network reachability.

```powershell
# READ-ONLY
$SiteSummary = Get-ADReplicationSite -Filter * -Server $RootDomain `
    -Properties Location, AutomaticInterSiteTopologyGenerationEnabled,
        WindowsServer2003KCCSiteLinkBridgingEnabled |
    Select-Object Name, Description, Location, DistinguishedName,
        AutomaticInterSiteTopologyGenerationEnabled,
        WindowsServer2003KCCSiteLinkBridgingEnabled

$SubnetSummary = Get-ADReplicationSubnet -Filter * -Server $RootDomain `
    -Properties Location, Description |
    Select-Object Name, Site, Location, Description, DistinguishedName

$SiteSummary | Sort-Object Name | Format-List
$SubnetSummary | Sort-Object Name | Format-List
```

Record each site's name, description, location if present, and returned site properties. Record each subnet prefix and its assigned site. If a subnet has no site assignment or a property is not returned, state that explicitly rather than inferring an assignment.

### 4. Collect inter-site transports, site links, and site-link bridges

Site links identify the configured sites, cost, interval, schedule, and transport. The inter-site transport objects and their `options` values are under the Inter-Site Transports container. Microsoft documents `options` unset or zero for a transport as the **Bridge all site links** setting being enabled; preserve the raw value and report the interpretation per transport. Do not infer that the physical network is fully routed from this setting.

```powershell
# READ-ONLY
$TransportSummary = Get-ADObject -Filter * `
    -SearchBase $InterSiteTransportsContainer `
    -SearchScope OneLevel `
    -Server $RootDomain `
    -Properties options |
    Select-Object Name, ObjectClass, options, DistinguishedName

$SiteLinkSummary = Get-ADReplicationSiteLink -Filter * -Server $RootDomain `
    -Properties * |
    Select-Object Name, SitesIncluded, Cost, ReplicationFrequencyInMinutes,
        ReplicationSchedule, InterSiteTransportProtocol, options,
        DistinguishedName

$SiteLinkBridgeSummary = Get-ADReplicationSiteLinkBridge -Filter * `
    -Server $RootDomain -Properties * |
    Select-Object Name, SiteLinksIncluded, options, DistinguishedName

$TransportSummary | Sort-Object Name | Format-List
$SiteLinkSummary | Sort-Object Name | Format-List
$SiteLinkBridgeSummary | Sort-Object Name | Format-List
```

Record transport objects returned, the raw `options` value and the verified Bridge all site links interpretation for each transport, every site's membership in each site link, cost, replication interval, schedule, transport, and each bridge's member links. A successful empty bridge result means no explicit bridge objects were returned; it does not mean automatic site-link bridging is disabled.

### 5. Collect NTDS Site Settings and other site-related configuration

There is one NTDS Site Settings object per site. The following query collects its ISTG and raw `options` value. The server-object query also collects any configured preferred bridgehead transport list; it does not determine current bridgehead operation.

```powershell
# READ-ONLY
$NtdsSiteSettingsSummary = Get-ADObject `
    -LDAPFilter '(objectClass=nTDSSiteSettings)' `
    -SearchBase $SitesContainer `
    -SearchScope Subtree `
    -Server $RootDomain `
    -Properties interSiteTopologyGenerator, options |
    Select-Object Name, interSiteTopologyGenerator, options,
        DistinguishedName

$SiteServerSummary = Get-ADObject `
    -LDAPFilter '(objectClass=server)' `
    -SearchBase $SitesContainer `
    -SearchScope Subtree `
    -Server $RootDomain `
    -Properties serverReference, bridgeheadTransportList, options |
    Select-Object Name, serverReference, bridgeheadTransportList, options,
        DistinguishedName

$NtdsSiteSettingsSummary | Sort-Object DistinguishedName | Format-List
$SiteServerSummary | Sort-Object DistinguishedName | Format-List
```

Record the ISTG distinguished name and `options` value for each site. Preserve option values as returned; decode individual bits only when verified against authoritative documentation for the relevant setting. Record whether `bridgeheadTransportList` is populated or empty; do not describe it as a live replication result.

### 6. Collect new domain controller computer-object details

Phase 1 already records each domain controller's name, domain, site, global-catalog/read-only status, OS name, and the domain operations-master role holders. Reuse those findings; do not collect or repeat them here. This step uses controller names only to locate each AD computer object, then collects the object's OU/container distinguished name and `OperatingSystemVersion`.

```powershell
# READ-ONLY
$DomainControllerTargets = foreach ($DomainName in $Forest.Domains) {
    Get-ADDomainController -Filter * -Server $DomainName |
        Select-Object Domain, HostName, ComputerObjectDN
}

$DomainControllerComputerSummary = foreach ($DomainController in $DomainControllerTargets) {
    if (-not [string]::IsNullOrWhiteSpace($DomainController.ComputerObjectDN)) {
        Get-ADComputer -Identity $DomainController.ComputerObjectDN `
            -Server $DomainController.Domain `
            -Properties OperatingSystemVersion |
            Select-Object OperatingSystemVersion, DistinguishedName
    }
}

$DomainControllerComputerSummary |
    Sort-Object DistinguishedName |
    Format-List
```

The distinguished name identifies the controller computer object and its OU/container placement. Record `OperatingSystemVersion` only when returned; reuse the Phase 1 OS name rather than repeating it. If a query fails for a domain or controller, identify the affected scope and leave it incomplete.

### 7. Inventory configured replication connection objects

Connection objects are configuration objects that define one-way inbound routes. The `AutoGenerated` property distinguishes KCC-generated from manually configured or administratively modified connections. This is a configuration inventory only; do not query replication partner status or health.

```powershell
# READ-ONLY
$ReplicationConnectionSummary = Get-ADReplicationConnection -Filter * `
    -Server $RootDomain |
    Select-Object Name, AutoGenerated, EnabledConnection,
        ReplicateFromDirectoryServer, ReplicateToDirectoryServer,
        ReplicationSchedule, DistinguishedName

$ReplicationConnectionSummary |
    Sort-Object ReplicateToDirectoryServer, Name |
    Format-List
```

Record source and destination, whether each connection is reported as automatically generated, its enabled setting, schedule, and distinguished name. If `AutoGenerated` is missing or null, do not classify the object as KCC-generated or manual without corroboration. Do not interpret the configured connection as proof that replication is succeeding.

### 8. Collect selected local domain controller settings

This optional step reads the AD DS database and log paths from the NTDS registry key, the SYSVOL and NETLOGON share paths, and Windows Time's runtime configuration. It does not collect replication health or Windows Time status. Run it only if the remote access and permissions are already approved. Otherwise, skip it and mark the fields unavailable; an authorized operator may run the same read-only block locally on the domain controller.

Run the block once for each domain controller from the approved workstation. `$DomainController` must be a `HostName` value returned by Step 6. If remote access fails, record the controller and query that failed; do not enable or reconfigure remote access.

```powershell
# READ-ONLY (remote PowerShell session; requires pre-approved access)
$DomainController = '<domain controller DNS host name from Step 6>'

Invoke-Command -ComputerName $DomainController -ScriptBlock {
    $NtdsParameters = Get-ItemProperty `
        -LiteralPath 'HKLM:\SYSTEM\CurrentControlSet\Services\NTDS\Parameters'
    $SysvolShares = Get-CimInstance -ClassName Win32_Share `
        -Filter "Name='SYSVOL' OR Name='NETLOGON'" |
        Select-Object Name, Path
    $W32TimeConfiguration = & "$env:SystemRoot\System32\w32tm.exe" `
        /query /configuration 2>&1

    if ($LASTEXITCODE -ne 0) {
        throw "w32tm /query /configuration failed with exit code $LASTEXITCODE."
    }

    [PSCustomObject]@{
        Controller = $env:COMPUTERNAME
        AdDsDatabaseFile = $NtdsParameters.'DSA Database file'
        AdDsLogDirectory = $NtdsParameters.'Database log files path'
        SysvolAndNetlogonShares = ($SysvolShares | ConvertTo-Json -Compress)
        W32TimeConfiguration = ($W32TimeConfiguration -join [Environment]::NewLine)
    }
} | Format-List
```

Record the database file, log directory, SYSVOL/NETLOGON share names and paths, and relevant Windows Time configuration, including its type, configured peers when present, and whether the NTP client/server providers are enabled. Treat the displayed values as configuration, not as evidence of correct time synchronization. Do not run `/status`, `/peers`, `/source`, `/monitor`, or any time synchronization command in this phase.

If the command returns an access error or a missing value, record the exact controller and field/query, the sanitized error, and whether an authorized local query remains possible. Do not replace missing data with presumed defaults.

### 9. Review and document this forest before continuing

Review the collected evidence with the operator. Share only the output needed to review findings, after removing secrets and any unredacted personal data. Do not paste raw detailed output into the notebook. Record verified findings, provenance, caveats, and failed or unavailable queries in the forest's note. Then repeat Steps 1–9 for the next forest in the agreed order.

## Validation

Phase 2 for a forest is complete only after the reviewed forest note records, with provenance and caveats:

- Sites and their returned descriptions, locations, and relevant properties.
- Subnet prefixes and their assigned sites.
- Configured inter-site transports and the raw transport options, including the verified Bridge all site links setting for each transport.
- Site links, with member sites, cost, replication interval and schedule, and transport.
- Explicit site-link bridges and member links, including a clear statement if a successful query returned none.
- NTDS Site Settings for each site, including ISTG and raw options values.
- Other queried site/server configuration, including any preferred bridgehead transport list.
- Domain controller computer-object distinguished names and `OperatingSystemVersion` values. Reuse Phase 1 findings for controller names, domains, sites, global-catalog/read-only status, OS names, and domain role holders; do not repeat them in Phase 2.
- Replication connection objects, with their configured endpoints, schedules, and KCC/manual classification only where verified.
- AD DS database file and log directory, SYSVOL/NETLOGON paths, and Windows Time configuration where the optional remote queries succeeded.
- Every failed, inaccessible, unavailable, or unrun query. Distinguish empty results from failed or unrun queries; do not infer missing facts.

Do not mark this phase complete for a forest while required queries remain unrun or failed. Queries that cannot be performed without unapproved access must be explicitly identified as unavailable and resolved with the operator before completion.

## Rollback

Not applicable: this procedure runs read-only directory and system-configuration queries and does not change Active Directory or domain controller settings.

## Escalation

If a directory query is blocked by connectivity, DNS, permissions, or a failed cmdlet, record the forest/domain, query, collection time, and sanitized error, then use the organization's normal support path. For remote controller queries, request an authorized operator or approved method; do not request new privileges or enable remote services for this collection. Keep affected coverage incomplete until it is collected or explicitly accepted as unavailable by the project owner.

## Evidence to retain

- Reviewed forest-note findings with collection date, runbook revision, source, provenance, and caveats.
- A private record of failed or unavailable queries, including the forest/domain/controller, query, sanitized error, and collection time.
- Any detailed output only in an approved local/private location and only as long as needed for review. Do not commit raw output, secrets, or unredacted personal data to this public repository.

## References

- [Get-ADReplicationSite](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adreplicationsite?view=windowsserver2025-ps)
- [Get-ADReplicationSubnet](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adreplicationsubnet?view=windowsserver2025-ps)
- [Get-ADReplicationSiteLink](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adreplicationsitelink?view=windowsserver2025-ps)
- [Get-ADReplicationSiteLinkBridge](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adreplicationsitelinkbridge?view=windowsserver2025-ps)
- [Get-ADReplicationConnection](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adreplicationconnection?view=windowsserver2025-ps)
- [Get-ADDomainController](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-addomaincontroller?view=windowsserver2025-ps)
- [Get-ADComputer](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adcomputer?view=windowsserver2025-ps)
- [Get-ADObject](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adobject?view=windowsserver2025-ps)
- [Active Directory Replication Concepts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/replication/active-directory-replication-concepts)
- [Troubleshoot Event ID 1311 messages](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/troubleshoot-event-id-1311-messages)
- [Windows Time Service Tools and Settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
