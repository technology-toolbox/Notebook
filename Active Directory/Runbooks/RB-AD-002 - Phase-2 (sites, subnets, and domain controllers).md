---
created: 2026-12-07T17:47:21-07:00
modified: 2026-12-08T09:26:45-07:00
---

## Introduction

This runbook supplements Active Directory discovery with a read-only inventory of sites, subnets, site links, replication topology configuration, and additional domain controller details for one Active Directory forest. Run it once per forest in this order: `TECHTOOLBOX`, `FABRIKAM`, `EXTRANET`, then `CONTOSO`. Complete Phase 2 for all four forests before starting Phase 3.

## Scope

Collect AD site and subnet assignments; site-link and site-link-bridge settings; configured inter-site transports; NTDS Site Settings, including the Inter-Site Topology Generator (ISTG) server and options; replication connection objects; domain controller computer-object placement and OS version; and selected local domain controller settings, including Windows Time configuration and AD DS database, log, and SYSVOL paths.

This is a configuration inventory, not a replication-health check. Do not collect replication status, partner metadata, failure data, event logs, or troubleshoot replication. This procedure does not change Active Directory or domain controller settings.

## Trigger

Run once for each forest as part of Phase 2 discovery. Record the collection date, runbook revision, forest, and any queries that are unavailable or fail.

## Safety

- **Topology and system configuration are sensitive.** Even though real infrastructure names and topology are approved for this notebook, review all results before sharing. Do not commit raw command output, secrets, credentials, or unredacted personal data.
- Use an account with directory read access. The commands use the current logon credentials. Do not enter credentials into this runbook or save them in the repository.
- Remote domain controller queries require separately approved remoting and administrative access. Do not enable WinRM, Remote Registry, firewall rules, or services to make a query work. If the required access is not already approved, skip that query, record it as unavailable, and ask an authorized operator to collect it locally or through an approved method.
- Do not run any `Set-*`, `New-*`, `Remove-*`, `repadmin`, `dcdiag`, `w32tm /resync`, or other configuration, repair, or health-diagnostic commands as part of this phase.
- Distinguish an empty result from a failed or unrun query. A failure or inaccessible host is not evidence that an object or setting does not exist.

## Required access

- A Windows workstation with the Active Directory PowerShell module (RSAT) available.
- Network and DNS connectivity to the forest being documented, plus directory read access to its configuration naming context and domains.
- For the optional remote domain controller details step: an approved PowerShell remoting path and permissions to read the specified registry values, share paths, and Windows Time configuration. Microsoft documents that `w32tm` requires local Administrators membership when run locally and Domain Admin membership for its remote `/computer` query mode. This runbook invokes `w32tm` locally within the remote session, not with `/computer`; do not obtain or use elevated membership solely for this inventory. If required access is not already approved, mark the data unavailable or have an authorized operator run the read-only commands locally on the controller.

## Decision flow

- If RSAT is unavailable, or the workstation cannot reach the target forest, stop the affected query and record the blocker. Do not interpret missing output as an empty result.
- If a query succeeds, review and record the finding with its source and any caveats.
- If a query fails because of connectivity or permissions, record the query, domain, and error without including credentials. Mark the affected coverage incomplete and follow the escalation guidance.
- After Phase 2 is complete for each forest in the agreed order, proceed to Phase 3.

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

Record the output and any errors. Account usernames may be included as-is.

### 2. Import Active Directory module and get forest information

Run this procedure using an account in the forest being documented. Run the procedure once with an account from each forest, in the order listed in the introduction. Confirm the returned forest name and root domain match the forest being documented.

```powershell
# READ-ONLY (module import affects only this PowerShell session)
Import-Module ActiveDirectory
Get-Module ActiveDirectory | Select-Object Name, Version

$Forest = Get-ADForest

Get-ADDomain -Identity $Forest.RootDomain -Server $Forest.RootDomain |
    Select-Object DNSRoot, NetBIOSName |
    Format-List
```

Ensure the forest name and root domain match the expected values. If they do not match, stop the runbook execution.

### 3. Collect sites and subnet assignments

Sites describe logical locations; subnet objects associate network prefixes with sites. Record returned values as configured, without inferring physical locations or current network reachability.

```powershell
# READ-ONLY
Write-Output "Get AD replication sites"

Get-ADReplicationSite -Filter * -Server $Forest.RootDomain `
    -Properties Location, AutomaticInterSiteTopologyGenerationEnabled,
        WindowsServer2003KCCSiteLinkBridgingEnabled |
    Select-Object Name, Description, Location, DistinguishedName,
        AutomaticInterSiteTopologyGenerationEnabled,
        WindowsServer2003KCCSiteLinkBridgingEnabled |
    Sort-Object Name |
    Format-List

Write-Output "Get AD replication subnets"

Get-ADReplicationSubnet -Filter * -Server $Forest.RootDomain `
    -Properties Location, Description |
    Select-Object Name, Site, Location, Description, DistinguishedName |
    Sort-Object Name |
    Format-List
```

Record each site's name, description, location if present, and returned site properties. Record each subnet prefix and its assigned site. If a subnet has no site assignment or a property is not returned, state that explicitly rather than inferring an assignment.

### 4. Collect inter-site transports, site links, and site-link bridges

Site links identify the configured sites, cost, interval, schedule, and transport. The inter-site transport objects and their `options` values are under the Inter-Site Transports container. For IP and SMTP transports, `options` is a bit field: bit `0x1` means ignore site-link schedules, and bit `0x2` means explicit site-link bridges are required for transitive connectivity. When bit `0x2` is absent, all site links for that transport are treated as part of a common bridge, so **Bridge all site links** is enabled. The protocol-defined initial options are `0x0` for IP and `0x1` for SMTP. Preserve the raw value and report each flag's interpretation; do not infer that the physical network is fully routed from automatic bridging.

```powershell
# READ-ONLY
$RootDSE = Get-ADRootDSE -Server $Forest.RootDomain
$ConfigurationNamingContext = $RootDSE.ConfigurationNamingContext
$SitesContainer = "CN=Sites,$ConfigurationNamingContext"
$InterSiteTransportsContainer = "CN=Inter-Site Transports,$SitesContainer"

Write-Output "Get AD inter-site transport objects"

Get-ADObject -Filter * -SearchBase $InterSiteTransportsContainer `
    -SearchScope OneLevel -Server $Forest.RootDomain -Properties options |
    Select-Object Name, ObjectClass, options, DistinguishedName |
    Sort-Object Name |
    Format-List

Write-Output "Get AD replication site links"

$SiteLinks = Get-ADReplicationSiteLink -Filter * -Server $Forest.RootDomain `
    -Properties ReplicationSchedule

$SiteLinks |
    Select-Object Name, SitesIncluded, Cost, ReplicationFrequencyInMinutes,
        InterSiteTransportProtocol, options,
        DistinguishedName |
    Sort-Object Name |
    Format-List

function Get-ADScheduleIntervals {
    param(
        [string]$ObjectType,
        [string]$Name,
        [object]$Schedule
    )

    if ($null -eq $Schedule -or $null -eq $Schedule.RawSchedule) {
        return [PSCustomObject]@{
            ObjectType   = $ObjectType
            Name         = $Name
            DayUtc       = $null
            IntervalsUtc = $null
            Note         = 'Schedule object or RawSchedule was null'
        }
    }

    $RawSchedule = $Schedule.RawSchedule

    foreach ($Day in [System.Enum]::GetValues([System.DayOfWeek])) {
        $DayIndex = [int]$Day
        $Slot = 0
        $DayIntervals = @()

        while ($Slot -lt 96) {
            $Hour = [int][Math]::Floor($Slot / 4)
            $Quarter = $Slot % 4

            if (-not $RawSchedule[$DayIndex, $Hour, $Quarter]) {
                $Slot++
                continue
            }

            $StartSlot = $Slot

            while ($Slot -lt 96) {
                $Hour = [int][Math]::Floor($Slot / 4)
                $Quarter = $Slot % 4

                if (-not $RawSchedule[$DayIndex, $Hour, $Quarter]) {
                    break
                }

                $Slot++
            }

            $StartMinute = $StartSlot * 15
            $EndMinute = $Slot * 15
            $StartTime = '{0:D2}:{1:D2}' -f [int][Math]::Floor($StartMinute / 60), ($StartMinute % 60)
            $EndTime = '{0:D2}:{1:D2}' -f [int][Math]::Floor($EndMinute / 60), ($EndMinute % 60)

            $DayIntervals += "$StartTime-$EndTime"
        }

        if ($DayIntervals.Count -eq 0) {
            [PSCustomObject]@{
                ObjectType   = $ObjectType
                Name         = $Name
                DayUtc       = $Day
                IntervalsUtc = $null
                Note         = 'No enabled intervals returned; review the schedule attribute'
            }
        }
        else {
            [PSCustomObject]@{
                ObjectType   = $ObjectType
                Name         = $Name
                DayUtc       = $Day
                IntervalsUtc = $DayIntervals -join ', '
                Note         = $null
            }
        }
    }

}

Write-Output "Get AD replication site link schedules (UTC)"

$SiteLinkSchedules = foreach ($SiteLink in $SiteLinks) {
    $SiteLinkObject = Get-ADObject -Identity $SiteLink.DistinguishedName `
        -Server $Forest.RootDomain -Properties schedule

    if ($null -eq $SiteLinkObject.schedule) {
        [PSCustomObject]@{
            ObjectType   = 'SiteLink'
            Name         = $SiteLink.Name
            DayUtc       = 'Every day'
            IntervalsUtc = '00:00-24:00'
            Note         = 'Schedule attribute absent; default availability is 24/7'
        }
    }
    else {
        Get-ADScheduleIntervals -ObjectType 'SiteLink' `
            -Name $SiteLink.Name -Schedule $SiteLink.ReplicationSchedule
    }
}

$SiteLinkSchedules | Format-List

Write-Output "Get AD replication site link bridges"

Get-ADReplicationSiteLinkBridge -Filter * -Server $Forest.RootDomain `
    -Properties * |
    Select-Object Name, SiteLinksIncluded, options, DistinguishedName |
    Sort-Object Name |
    Format-List
```

Record transport objects returned, the raw `options` value, and the verified interpretation of the `0x1` and `0x2` flags for each IP or SMTP transport. Record whether **Bridge all site links** is enabled based on bit `0x2`, not merely on whether `options` is unset or zero. Record every site's membership in each site link, cost, replication interval, schedule in UTC, transport, and each bridge's member links. If a site-link `schedule` attribute is absent, record the documented default availability of 24/7. A successful empty bridge result means no explicit bridge objects were returned; it does not mean automatic site-link bridging is disabled.

### 5. Collect NTDS Site Settings and other site-related configuration

There is one NTDS Site Settings object per site. The following query collects its ISTG and raw `options` value. The server-object query also collects any configured preferred bridgehead transport list. It does not determine current bridgehead operation.

```powershell
# READ-ONLY

Write-Output "Get AD NTDS Site Settings"

Get-ADObject `
    -LDAPFilter '(objectClass=nTDSSiteSettings)' `
    -SearchBase $SitesContainer `
    -SearchScope Subtree `
    -Server $Forest.RootDomain `
    -Properties interSiteTopologyGenerator, options |
    Select-Object Name, interSiteTopologyGenerator, options,
        DistinguishedName |
    Sort-Object DistinguishedName |
    Format-List

Write-Output "Get AD site server objects"

Get-ADObject `
    -LDAPFilter '(objectClass=server)' `
    -SearchBase $SitesContainer `
    -SearchScope Subtree `
    -Server $Forest.RootDomain `
    -Properties serverReference, bridgeheadTransportList, options |
    Select-Object Name, serverReference, bridgeheadTransportList, options,
        DistinguishedName |
    Sort-Object DistinguishedName |
    Format-List
```

For each site, record the ISTG server name parsed from the distinguished name and the raw `options` value. In a DN such as `CN=NTDS Settings,CN=<server>,CN=Servers,...`, `<server>` is the ISTG server name. If the DN is missing or the server name cannot be parsed, record it as unavailable rather than inferring it. Preserve option values as returned; decode individual bits only when verified against authoritative documentation for the relevant setting. Record whether `bridgeheadTransportList` is populated or empty; do not describe it as a live replication result.

### 6. Collect new domain controller computer-object details

Phase 1 already records each domain controller's name, domain, site, global-catalog/read-only status, OS name, and the domain operations-master role holders. Reuse those findings; do not collect or repeat them here. This step uses controller names only to locate each AD computer object, then collects the object's OU/container distinguished name and `OperatingSystemVersion`.

```powershell
# READ-ONLY
$DomainControllerTargets = foreach ($DomainName in $Forest.Domains) {
    Get-ADDomainController -Filter * -Server $DomainName |
        Select-Object Domain, HostName, ComputerObjectDN
}

Write-Output "Get AD DC computer-object details"

$DomainControllerTargets |
    ForEach-Object{
        $DC = $_

        if (-not [string]::IsNullOrWhiteSpace($DC.ComputerObjectDN)) {
            Get-ADComputer -Identity $DC.ComputerObjectDN `
                -Server $DC.Domain `
                -Properties OperatingSystem, OperatingSystemVersion |
                Select-Object OperatingSystem, OperatingSystemVersion,
                    DistinguishedName
        }
    } |
    Sort-Object DistinguishedName |
    Format-List
```

The distinguished name identifies the controller computer object and its OU/container placement. Record `OperatingSystem` and `OperatingSystemVersion` only when returned. If a query fails for a domain or controller, identify the affected scope and leave it incomplete.

### 7. Inventory configured replication connection objects

Connection objects are configuration objects that define one-way inbound routes. The `AutoGenerated` property distinguishes KCC-generated from manually configured or administratively modified connections. This is a configuration inventory only; do not query replication partner status or health.

```powershell
# READ-ONLY
Write-Output "Get AD replication connections"

$ReplicationConnections = Get-ADReplicationConnection -Filter * `
    -Server $Forest.RootDomain

$ReplicationConnections |
    Select-Object Name, AutoGenerated, EnabledConnection,
        ReplicateFromDirectoryServer, ReplicateToDirectoryServer,
        ReplicationSchedule, DistinguishedName |
    Sort-Object ReplicateToDirectoryServer, Name |
    Format-List

Write-Output "Get AD replication connection schedules (UTC)"

$ReplicationConnections |
    ForEach-Object {
        Get-ADScheduleIntervals -ObjectType 'Connection' `
            -Name $_.Name -Schedule $_.ReplicationSchedule
    } |
    Format-List
```

Record source and destination, whether each connection is reported as automatically generated, its enabled setting, schedule intervals in UTC, and distinguished name. If `AutoGenerated` is missing or null, do not classify the object as KCC-generated or manual without corroboration. If a schedule object or `RawSchedule` is null, record the field as unavailable rather than inferring a schedule. Do not interpret the configured connection as proof that replication is succeeding.

### 8. Collect domain controller details

This step reads the AD DS database and log paths from the NTDS registry key, the SYSVOL and NETLOGON share paths, and Windows Time configuration. It does not collect replication health or Windows Time status. Run it only if remote access and permissions have been granted. Otherwise, skip it and mark the fields unavailable. If remote access fails, record the domain controller and query that failed; do not enable or reconfigure remote access.

```powershell
# READ-ONLY (remote PowerShell session; requires pre-approved access)
Write-Output "Get AD domain controller details"

$DomainControllerTargets |
    ForEach-Object {
        $DC = $_.HostName

        Write-Output "Domain controller: $DC"

        Invoke-Command -ComputerName $DC -ScriptBlock {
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
    }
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
- NTDS Site Settings for each site, including the ISTG server name parsed from its distinguished name and the raw options value.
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
- [MS-ADTS: IP Transport Container](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/66db6a63-52d2-4980-b87b-7b2d598dba81)
- [MS-ADTS: SMTP Transport Container](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/32d1d6f4-be5c-4275-93bb-b93e4c7a55d2)
- [Set-ADReplicationSiteLink](https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adreplicationsitelink?view=windowsserver2025-ps)
- [ActiveDirectorySchedule.RawSchedule Property](https://learn.microsoft.com/en-us/dotnet/api/system.directoryservices.activedirectory.activedirectoryschedule.rawschedule?view=net-8.0)
- [Troubleshoot Event ID 1311 messages](https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/troubleshoot-event-id-1311-messages)
- [Windows Time Service Tools and Settings](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
