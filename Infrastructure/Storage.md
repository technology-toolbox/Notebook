---
created: 2018-03-06T02:18:00-07:00
modified: 2024-12-08T18:10:20-07:00
---

```PowerShell
robocopy E:\ '\\tt-hv02c\d$\NotBackedUp\TT-HV02A\E' /E /J /XD "System Volume Information" /W:1 /R:1

robocopy E:\ '\\tt-hv02c\d$\NotBackedUp\TT-HV02B\E' /E /J /XD "System Volume Information" /W:1 /R:1
```
