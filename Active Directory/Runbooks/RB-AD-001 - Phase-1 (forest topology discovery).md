---
created: 2026-12-04T11:33:42-07:00
modified: 2026-12-04T14:01:18-07:00
---

## Introduction

This runbook collects a read-only baseline for one Active Directory forest. Run it once per forest in the agreed order: `TECHTOOLBOX`, `FABRIKAM`, `EXTRANET`, then `CONTOSO`. Complete Phase 1 for all four forests before starting Phase 2.

## Requirements and handling

- Run from a Windows admin workstation with the ActiveDirectory PowerShell module (RSAT) available and network/DNS connectivity to the target forest.
- Use an account with directory read access. The commands use the current logon credentials; do not enter credentials into this runbook or save them in the repository.
- The commands below use `Get-*` cmdlets and do not modify Active Directory.
- Review output before sharing it. Technical topology details are approved for public documentation, but remove any credentials, secrets, or unredacted personal data. Do not commit raw output without review.
- If a query fails because the workstation cannot reach a domain or the current account lacks access, record the error and the query/domain that failed. Do not paste credentials into the documentation.

## 1. Select the forest and check the module

Set `$ForestRootDomain` to the DNS name for the forest being interviewed. Start with the value below for `TECHTOOLBOX`; for later runs use the matching root domain listed in the overview.

```powershell
Import-Module ActiveDirectory
Get-Module ActiveDirectory | Select-Object Name, Version

$ForestRootDomain = 'corp.technologytoolbox.com'
$Forest = Get-ADForest -Identity $ForestRootDomain -Server $ForestRootDomain
```

## 2. Forest summary

```powershell
$Forest | Select-Object Name, RootDomain, ForestMode, Domains, Sites, GlobalCatalogs, SchemaMaster, DomainNamingMaster | Format-List
```

Record the forest name/root, forest functional level, domain list, configured sites, global catalog list, and forest-wide operations masters.

## 3. Domains and domain functional levels

```powershell
$DomainSummary = foreach ($DomainName in $Forest.Domains) {
    Get-ADDomain -Identity $DomainName -Server $DomainName |
        Select-Object DNSRoot, NetBIOSName, ParentDomain, DomainMode, DistinguishedName,
            PDCEmulator, RIDMaster, InfrastructureMaster
}

$DomainSummary | Sort-Object DNSRoot | Format-Table -AutoSize
```

Record every domain, its NetBIOS name, parent (if any), domain mode, and domain operations-master role holders.

## 4. Trusts

Query each domain because trust objects are stored in the directory. A relationship may be reported from more than one queried domain; preserve the queried-domain context when reviewing results.

```powershell
$TrustSummary = foreach ($DomainName in $Forest.Domains) {
    Get-ADTrust -Filter * -Server $DomainName |
        Select-Object @{Name = 'QueriedDomain'; Expression = { $DomainName }},
            Source, Target, Direction, TrustType, ForestTransitive, IntraForest,
            IsTreeParent, IsTreeRoot, SelectiveAuthentication,
            SIDFilteringForestAware, SIDFilteringQuarantined
}

$TrustSummary | Sort-Object QueriedDomain, Target | Format-Table -AutoSize
```

Record the trust partner, direction, type, transitivity, and relevant filtering/authentication properties returned. Note whether no trust objects were returned or a query failed; do not interpret a failed query as "no trusts."

## 5. Schema version and details

The forest summary includes the schema master. Query the schema naming context from RootDSE and read its `objectVersion` attribute. This records the schema version value; it is not an inventory of individual schema extensions.

```powershell
$SchemaRootDSE = Get-ADRootDSE -Server $ForestRootDomain
$SchemaObject = Get-ADObject -Identity $SchemaRootDSE.schemaNamingContext `
    -Server $ForestRootDomain -Properties objectVersion

$SchemaObject |
    Select-Object Name, ObjectClass, DistinguishedName, objectVersion |
    Format-List
```

Record the schema master, schema naming context, and `objectVersion`. Note query failures or unavailable values rather than inferring the schema version.

## 6. Sites

```powershell
Get-ADReplicationSite -Filter * -Server $ForestRootDomain |
    Select-Object Name, Description |
    Sort-Object Name |
    Format-Table -AutoSize
```

Record the site names and any descriptions. Site subnet and site-link details are outside this phase.

## 7. Domain controllers

```powershell
$DomainControllerSummary = foreach ($DomainName in $Forest.Domains) {
    Get-ADDomainController -Filter * -Server $DomainName |
        Select-Object @{Name = 'QueriedDomain'; Expression = { $DomainName }},
            HostName, Domain, Site, IsGlobalCatalog, IsReadOnly, OperatingSystem
}

$DomainControllerSummary |
    Sort-Object QueriedDomain, HostName |
    Format-Table -AutoSize
```

Record the domain controller host name, domain, site, global catalog/read-only status, and reported operating system.

## 8. Root-domain creation-date evidence

Active Directory's `whenCreated` attribute records when an object was created. This query reads that attribute from the forest root domain object. Treat it as the best-supported available proxy for the forest's creation date, not as a dedicated forest-creation timestamp. Record the raw timestamp, its source object, the interpretation, and confidence; use another source to corroborate it if available.

```powershell
$RootDSE = Get-ADRootDSE -Server $ForestRootDomain
$RootDomainObject = Get-ADObject -Identity $RootDSE.rootDomainNamingContext `
    -Server $ForestRootDomain -Properties whenCreated

$RootDomainObject |
    Select-Object Name, ObjectClass, DistinguishedName, whenCreated |
    Format-List
```

## 9. Domain machine-account quota

The `ms-DS-MachineAccountQuota` attribute records the number of computer accounts a user may create in the domain. Query the domain object in each domain and record the returned value; this value alone does not describe all permissions for joining computers to the domain.

```powershell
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

$MachineAccountQuotaSummary | Sort-Object Domain | Format-Table -AutoSize
```

Note the value for each domain and any query failures. Do not treat an unavailable value or failed query as zero.

## Interview capture checklist

For the forest page, capture:

- Execution start timestamp, runbook version/revision, and forest/root domain identifiers.
- Forest name, functional level, domains, sites, global catalogs, and forest role holders.
- Trust relationships, retaining query context and noting incomplete/failed queries.
- Schema master, schema naming context, and schema object's `objectVersion` value.
- Domain names, NetBIOS names, parent domains, functional levels, domain role holders, and machine-account quota values.
- The root domain object's `whenCreated` value, evidence source, interpretation, confidence, and any corroborating source.
- Caveats such as inaccessible domains, empty results, or query failures. Distinguish "not found" from "not queried."

## Microsoft references

- [Get-ADForest](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adforest?view=windowsserver2025-ps)
- [Get-ADDomain](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-addomain?view=windowsserver2025-ps)
- [Get-ADTrust](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adtrust?view=windowsserver2025-ps)
- [Get-ADReplicationSite](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adreplicationsite?view=windowsserver2025-ps)
- [Get-ADRootDSE](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adrootdse?view=windowsserver2025-ps)
- [Get-ADObject](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adobject?view=windowsserver2025-ps)
- [Object-Version attribute](https://learn.microsoft.com/en-us/windows/win32/adschema/a-objectversion)
- [When-Created attribute](https://learn.microsoft.com/en-us/windows/win32/adschema/a-whencreated)
