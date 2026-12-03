---
created: 2017-09-24T07:52:00-06:00
modified: 2024-12-08T18:10:20-07:00
---

```PowerShell
Enable-SharePointCmdlets

$webApp = Get-SPWebApplication $env:SECURITAS_CLIENT_PORTAL_URL
$webApp.Properties.Remove("portalsuperuseraccount")
$webApp.Properties.Remove("portalsuperreaderaccount")
$webApp.Update()

iisreset
```
