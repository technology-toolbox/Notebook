---
created: 2026-12-04T14:38:14-07:00
modified: 2026-12-11T16:44:21-07:00
---

Use this template for operational runbooks. Replace bracketed guidance with reviewed, environment-appropriate content. Keep sections that apply; for an inapplicable section, retain it and state why it does not apply. Do not invent environment facts or procedures.

## Scope

Describe the systems and conditions covered, plus important exclusions or stop conditions.

## Trigger

Describe when to start the runbook and what initial details to record.

## Safety

Describe risks, prohibited actions, required approvals, and conditions that require stopping.

## Required access

List required tools, permissions, connectivity, and approved evidence storage.

## Decision flow

Summarize the diagnostic or operational branches. Use a table or diagram when it helps; otherwise state why a separate flow is unnecessary.

## Procedure

Break the work into numbered steps. State where to run commands and what values must be replaced before execution. Label every command block so its effects are clear:

- `# READ-ONLY` for commands that inspect system state.
- `# LOCAL-EVIDENCE` for commands that write evidence to local storage.
- `# CHANGE — approval required` for state-changing commands; identify the approval or change control required.

Combine labels when a block has more than one effect, and explain any meaningful risk before the command.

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
git log -1 --format=%h -- "Active Directory/Runbooks/Runbook template.md"
```

Record the short commit hash for documentation purposes. If Git is unavailable, use the runbook's GitHub file history to identify the same revision.

### 2. [Step]

[Purpose and instructions.]

```powershell
# READ-ONLY
[Commands]
```

## Validation

Define observable criteria for successful completion and any monitoring period or follow-up checks.

## Rollback

Describe how to reverse applicable changes. If the procedure makes no changes, explicitly state that rollback is not applicable and why.

## Escalation

List conditions that require escalation and the information to provide.

## Evidence to retain

List the reviewed evidence, timestamps, provenance, caveats, and handling requirements. Do not retain secrets or unreviewed sensitive output.

## References

Link to authoritative documentation and related runbooks.
