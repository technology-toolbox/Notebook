---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-11T16:44:21-07:00
---

## Introduction

This runbook collects a read-only baseline for one Active Directory forest during Phase 1 discovery. Run it once per forest in the following order: `TECHTOOLBOX`, `FABRIKAM`, `EXTRANET`, then `CONTOSO`. Complete Phase 1 for all four forests before starting Phase 2.

## Scope

Collect forest and domain roles and modes, trusts, sites, domain controllers, AD-registered certificate authorities, and root-domain creation-date evidence. This phase does not collect site subnet or site link details, and it does not change Active Directory.

## Documentation conventions

The cmdlets return enum values that are useful for collection but may be unclear in documentation. Use the human-friendly equivalent in documentation rather than copying raw enum names. This table includes known mappings and common trust directions; it is not exhaustive:

| Property | Enum name | Documentation value |
| --- | --- | --- |
| Forest functional level | `Windows2008R2Forest` | Windows Server 2008 R2 |
| Domain functional level | `Windows2016Domain` | Windows Server 2016 |
| Trust type | `Uplevel` | Windows domain running Active Directory |
| Trust direction | `Inbound` | Incoming |
| Trust direction | `Outbound` | Outgoing |
| Trust direction | `Bidirectional` | Bidirectional |

For any collected value not listed here, verify its human-friendly equivalent using the Microsoft references below; do not guess. Add verified mappings here so documentation generated later uses the same terminology. Preserve the collected value in reviewed session evidence when useful, but use the human-friendly equivalent in documentation.

## Trigger

Run once for each forest as part of the Phase 1 discovery. Complete this phase for all four forests before beginning Phase 2.

## Safety

- Use an account with directory read access. The commands use the current logon credentials. Do not enter credentials into this runbook or save them in the repository.
- The directory queries use `Get-*` cmdlets and do not modify Active Directory.
- Review output before sharing it. Technical topology details are approved for public documentation, but remove any credentials, secrets, and unredacted personal data. Do not commit raw output without review.
- Distinguish an empty result from a failed query. A failed query is not evidence that something does not exist.

## Required access

- A Windows workstation with the Active Directory PowerShell module (RSAT) available.
- Network and DNS connectivity to the forest being documented.
- An account with directory read access.
- Access to the Notebook repository's commit history through Git or GitHub to identify the runbook revision used.

## Decision flow

- If RSAT is unavailable, or the workstation cannot reach the target forest, stop the affected query and record the blocker. Do not interpret missing output as an empty result.
- If a query succeeds, review and record the finding with its source and any caveats.
- If a query fails because of connectivity or permissions, record the query, domain, and error without including credentials. Mark the affected coverage incomplete and follow the escalation guidance.
- After Phase 1 is complete for each forest in the agreed order, proceed to Phase 2.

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
git log -1 --format=%h -- "Active Directory/Runbooks/RB-AD-001 - *.md"
```

Record the short commit hash for documentation purposes. If Git is unavailable, use the runbook's GitHub file history to identify the same revision.

### 2. Import Active Directory module and get forest information

Run this procedure using an account in the forest being documented. Run the procedure once with an account from each forest, in the order listed in the introduction. Confirm the returned forest name and root domain match the forest being documented.

```powershell
# READ-ONLY (module import affects only this PowerShell session)
Import-Module ActiveDirectory
Get-Module ActiveDirectory | Select-Object Name, Version

$Forest = Get-ADForest

$Forest |
    Select-Object Name, RootDomain, ForestMode, Domains, Sites,
        GlobalCatalogs, SchemaMaster, DomainNamingMaster |
    Format-List
```

Record the forest name/root, forest functional level using the human-friendly equivalent in the documentation conventions, domain list, configured sites, global catalog list, and forest-wide operations masters.

### 3. List domains and domain functional levels

```powershell
# READ-ONLY
$DomainSummary = foreach ($DomainName in $Forest.Domains) {
    Get-ADDomain -Identity $DomainName -Server $DomainName |
        Select-Object DNSRoot, NetBIOSName, ParentDomain, DomainMode,
            DistinguishedName, PDCEmulator, RIDMaster, InfrastructureMaster
}

$DomainSummary | Sort-Object DNSRoot | Format-List
```

Record every domain, its NetBIOS name, parent (if any), domain functional level using the human-friendly equivalent in the documentation conventions, and domain operations-master role holders.

### 4. List trust relationships

Query each domain because trust objects are stored in the directory. A relationship may be reported from more than one queried domain; preserve the queried-domain context when reviewing results.

```powershell
# READ-ONLY
$TrustSummary = foreach ($DomainName in $Forest.Domains) {
    Get-ADTrust -Filter * -Server $DomainName |
        Select-Object @{Name = 'QueriedDomain'; Expression = { $DomainName }},
            Source, Target, Direction, TrustType, ForestTransitive, IntraForest,
            IsTreeParent, IsTreeRoot, SelectiveAuthentication,
            SIDFilteringForestAware, SIDFilteringQuarantined
}

$TrustSummary | Sort-Object QueriedDomain, Target | Format-List
```

Record the trust partner, direction and type using the human-friendly equivalents in the documentation conventions, plus transitivity and relevant filtering/authentication properties returned. Note whether no trust objects were returned or a query failed; do not interpret a failed query as "no trusts."

### 5. List schema version and details

The forest summary includes the schema master. Query the schema naming context from RootDSE and read its `objectVersion` attribute. This records the schema version value; it is not an inventory of individual schema extensions.

```powershell
$SchemaRootDSE = Get-ADRootDSE -Server $Forest.RootDomain
$SchemaObject = Get-ADObject -Identity $SchemaRootDSE.schemaNamingContext `
    -Server $Forest.RootDomain -Properties objectVersion

$SchemaObject |
    Select-Object Name, ObjectClass, DistinguishedName, objectVersion |
    Format-List
```

Record the schema master, schema naming context, and `objectVersion`. Note query failures or unavailable values rather than inferring the schema version.

### 6. List site information

```powershell
# READ-ONLY
Get-ADReplicationSite -Filter * -Server $Forest.RootDomain |
    Select-Object Name, Description |
    Sort-Object Name |
    Format-List
```

Record the site names and any descriptions. Site subnet and site link details are outside this phase.

### 7. List domain controller information

```powershell
# READ-ONLY
$DomainControllerSummary = foreach ($DomainName in $Forest.Domains) {
    Get-ADDomainController -Filter * -Server $DomainName |
        Select-Object @{Name = 'QueriedDomain'; Expression = { $DomainName }},
            Name, Domain, Site, IsGlobalCatalog, IsReadOnly, OperatingSystem
}

$DomainControllerSummary |
    Sort-Object QueriedDomain, Name |
    Format-List
```

Record each domain controller by its local server name (`Name` property), along with the domain, site, global catalog/read-only status, and reported operating system.

### 8. Inventory AD-registered certificate authorities

The `pKIEnrollmentService` objects in the forest configuration naming context identify enrollment services registered in Active Directory. This query is a directory-registration inventory: it may include stale records, does not discover standalone or unpublished certificate authorities, and does not confirm that a listed service is currently running. Record the results as AD-registered entries and corroborate completeness and current status with the certificate-services owner.

```powershell
# READ-ONLY
$ConfigurationRootDSE = Get-ADRootDSE -Server $Forest.RootDomain
$CertificateAuthoritySummary = Get-ADObject `
    -LDAPFilter '(objectClass=pKIEnrollmentService)' `
    -SearchBase $ConfigurationRootDSE.configurationNamingContext `
    -SearchScope Subtree `
    -Server $Forest.RootDomain `
    -Properties dNSHostName |
    Select-Object Name, dNSHostName, DistinguishedName

$CertificateAuthoritySummary |
    Sort-Object Name |
    Format-List
```

Record each returned CA name, registered host name, and distinguished name. If the query succeeds but returns no objects, record that no AD-registered enrollment-service objects were returned; do not conclude that no certificate authorities exist. Record query failures separately and do not treat them as empty results.

### 9. Get forest creation-date evidence

Active Directory's `whenCreated` attribute records when an object was created. This query reads that attribute from the forest root domain object. Treat it as the best-supported available proxy for the forest's creation date, not as a dedicated forest-creation timestamp. Record the raw timestamp, its source object, the interpretation, and confidence; use another source to corroborate it if available.

```powershell
# READ-ONLY
$RootDSE = Get-ADRootDSE -Server $Forest.RootDomain
$RootDomainObject = Get-ADObject -Identity $RootDSE.rootDomainNamingContext `
    -Server $Forest.RootDomain -Properties whenCreated

$RootDomainObject |
    Select-Object Name, ObjectClass, DistinguishedName, whenCreated |
    Format-List
```

### 10. Get domain machine-account quota

The `ms-DS-MachineAccountQuota` attribute records the number of computer accounts a user may create in the domain. Query the domain object in each domain and record the returned value; this value alone does not describe all permissions for joining computers to the domain.

```powershell
# READ-ONLY
$MachineAccountQuotaSummary = foreach ($DomainName in $Forest.Domains) {
    $Domain = Get-ADDomain -Identity $DomainName -Server $DomainName
    $DomainObject = Get-ADObject -Identity $Domain.DistinguishedName `
        -Server $DomainName -Properties 'ms-DS-MachineAccountQuota'

    [PSCustomObject]@{
        Domain = $DomainName
        DistinguishedName = $DomainObject.DistinguishedName
        MachineAccountQuota = $DomainObject.'ms-DS-MachineAccountQuota'
    }
}

$MachineAccountQuotaSummary | Sort-Object Domain | Format-List
```

Note the value for each domain and any query failures. Do not treat an unavailable value or failed query as zero.

## Validation

Phase 1 discovery for a forest is complete when its reviewed forest note records the following and no required query remains failed or unrun:

- Execution start timestamp, runbook revision (short Git commit hash for the version used), and forest/root domain identifiers.
- Forest name, functional level, domains, sites, global catalogs, and forest role holders.
- Domain names, NetBIOS names, parent domains, functional levels, and domain role holders.
- Forest and domain functional levels use human-friendly equivalents from the documentation conventions, not raw enum names.
- Trust relationships use the human-friendly type and direction equivalents, retain query context, and note incomplete/failed queries.
- Domain controllers are recorded by local server name, domain, site, global catalog/read-only status, and reported operating system.
- Schema master, schema naming context, and schema object's `objectVersion` value.
- AD-registered certificate authority names, registered host names, and distinguished names, with the inventory limitations recorded.
- Domain names, NetBIOS names, parent domains, functional levels, domain role holders, and machine-account quota values.
- The root domain object's `whenCreated` value, evidence source, interpretation, confidence, and any corroborating source.
- Every failed or unrun query. Distinguish empty results from failed or unrun queries. Do not infer missing facts.

Do not begin Phase 2 until Phase 1 is complete for all four forests in the agreed order.

## Rollback

Not applicable: this procedure runs read-only directory queries and does not change Active Directory.

## Escalation

If a query is blocked by connectivity, permissions, or other errors, record the forest/domain, query, sanitized error, and timestamp, then use the organization's normal support path. Keep the affected discovery incomplete until the blocker is resolved. Document any unresolved limitation.

## Evidence to retain

- Reviewed forest findings with collection date, runbook revision (short Git commit hash for the version used), source, and caveats.
- Query failures or incomplete coverage, including the forest/domain, query, sanitized error, and timestamp.
- Do not commit raw output, secrets, or unredacted personal data to this public repository.

## References

- [Active Directory Domain Services functional levels](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-functional-levels)
- [Get-ADForest](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adforest?view=windowsserver2025-ps)
- [Get-ADDomain](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-addomain?view=windowsserver2025-ps)
- [Get-ADDomainController](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-addomaincontroller?view=windowsserver2025-ps)
- [Get-ADTrust](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adtrust?view=windowsserver2025-ps)
- [Get-ADReplicationSite](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adreplicationsite?view=windowsserver2025-ps)
- [Get-ADRootDSE](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adrootdse?view=windowsserver2025-ps)
- [Get-ADObject](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adobject?view=windowsserver2025-ps)
- [PKI-Enrollment-Service class](https://learn.microsoft.com/en-us/windows/win32/adschema/c-pkienrollmentservice)
- [Object-Version attribute](https://learn.microsoft.com/en-us/windows/win32/adschema/a-objectversion)
- [When-Created attribute](https://learn.microsoft.com/en-us/windows/win32/adschema/a-whencreated)
