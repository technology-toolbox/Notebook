---
created: 2015-06-05T05:26:00-06:00
modified: 2024-12-08T18:10:20-07:00
---

## # Start VMs - sync

```PowerShell
Add-AzureAccount

Get-AzureVM -ServiceName fab-adfs | Start-AzureVM

Get-AzureVM -ServiceName fab-ex | Start-AzureVM

Get-AzureVM -ServiceName fab-wap | Start-AzureVM

Get-AzureVM -ServiceName ext-foobar5 | Start-AzureVM

Get-AzureVM -ServiceName ext-foobar6 | Start-AzureVM
```

## # Stop VMs - sync

```PowerShell
Add-AzureAccount

Get-AzureVM -ServiceName fab-adfs | Stop-AzureVM -Force

Get-AzureVM -ServiceName fab-ex | Stop-AzureVM -Force

Get-AzureVM -ServiceName fab-wap | Stop-AzureVM -Force

Get-AzureVM -ServiceName ext-foobar5 | Stop-AzureVM -Force

Get-AzureVM -ServiceName ext-foobar6 | Stop-AzureVM -Force
```

## # Start VMs - async

```PowerShell
Add-AzureAccount

Start-Job -ScriptBlock { Get-AzureVM -ServiceName fab-adfs | Start-AzureVM }

Start-Job -ScriptBlock { Get-AzureVM -ServiceName fab-ex | Start-AzureVM }

Start-Job -ScriptBlock { Get-AzureVM -ServiceName fab-wap | Start-AzureVM }

Start-Job -ScriptBlock { Get-AzureVM -ServiceName ext-foobar5 | Start-AzureVM }

Start-Job -ScriptBlock { Get-AzureVM -ServiceName ext-foobar6 | Start-AzureVM }
```

## # Stop VMs - async

```PowerShell
Add-AzureAccount

Start-Job -ScriptBlock { Get-AzureVM -ServiceName fab-adfs | Stop-AzureVM -Force }

Start-Job -ScriptBlock { Get-AzureVM -ServiceName fab-ex | Stop-AzureVM -Force }

Start-Job -ScriptBlock { Get-AzureVM -ServiceName fab-wap | Stop-AzureVM -Force }

Start-Job -ScriptBlock { Get-AzureVM -ServiceName ext-foobar5 | Stop-AzureVM -Force }

Start-Job -ScriptBlock { Get-AzureVM -ServiceName ext-foobar6 | Stop-AzureVM -Force }
```
