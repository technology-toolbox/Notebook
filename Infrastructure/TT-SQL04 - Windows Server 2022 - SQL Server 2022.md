# TT-SQL04 - Windows Server 2022 / SQL Server 2022

Monday, November 9, 2026\
9:33 AM

```Text
12345678901234567890123456789012345678901234567890123456789012345678901234567890
```

## Deploy SQL Server 2022

### Deploy and configure server infrastructure

---

**TT-ADMIN05** - Run as administrator

```PowerShell
cls
```

#### # Create virtual machine

```PowerShell
$vmHost = "TT-HV06E"
$vmName = "TT-SQL04"
$vmPath = "E:\NotBackedUp\VMs\$vmName"
$vhdPath = "$vmPath\Virtual Hard Disks\$vmName.vhdx"

New-VM `
    -ComputerName $vmHost `
    -Name $vmName `
    -Generation 2 `
    -Path $vmPath `
    -NewVHDPath $vhdPath `
    -NewVHDSizeBytes 40GB `
    -MemoryStartupBytes 8GB `
    -SwitchName "Embedded Team Switch"

Set-VM `
    -ComputerName $vmHost `
    -Name $vmName `
    -ProcessorCount 4

Set-VMNetworkAdapterVlan `
    -ComputerName $vmHost `
    -VMName $vmName `
    -Access `
    -VlanId 30

Start-VM -ComputerName $vmHost -Name $vmName
```

---

#### Install custom Windows Server 2022 image

- On the **Task Sequence** step, select **Windows Server 2022** and click **Next**.
- On the **Computer Details** step:
  - In the **Computer name** box, type **TT-SQL04**.
  - Click **Next**.
- On the **Applications** step, do not select any applications, and click **Next**.

---

**TT-ADMIN05** - Run as administrator

```PowerShell
cls
```

#### # Move computer to different OU

```PowerShell
$vmName = "TT-SQL04"

$targetPath = "OU=SQL Servers,OU=Servers" `
    + ",OU=Resources,OU=Information Technology" `
    + ",DC=corp,DC=technologytoolbox,DC=com"

Get-ADComputer $vmName | Move-ADObject -TargetPath $targetPath
```

#### # Set first boot device to hard drive

```PowerShell
$vmHost = "TT-HV06E"

$vmHardDiskDrive = Get-VMHardDiskDrive `
    -ComputerName $vmHost `
    -VMName $vmName |
    where { $_.ControllerType -eq "SCSI" `
        -and $_.ControllerNumber -eq 0 `
        -and $_.ControllerLocation -eq 0 }

Set-VMFirmware `
    -ComputerName $vmHost `
    -VMName $vmName `
    -FirstBootDevice $vmHardDiskDrive
```

#### # Configure Windows Update

##### # Add machine to security group for Windows Update schedule

```PowerShell
Add-ADGroupMember -Identity "Windows Update - Slot 2" -Members ($vmName + '$')
```

---

### # Rename local Administrator account and set password

```PowerShell
Set-ExecutionPolicy Bypass -Scope Process -Force

$password = C:\NotBackedUp\Public\Toolbox\PowerShell\Get-SecureString.ps1
```

> **Note**
>
> When prompted, type the password for the local Administrator account.

```PowerShell
$plainPassword = [Runtime.InteropServices.Marshal]::PtrToStringAuto(
    [Runtime.InteropServices.Marshal]::SecureStringToBSTR($password))

$adminUser = [ADSI] 'WinNT://./icebrg,User'
$adminUser.SetPassword($plainPassword)

logoff
```

### Login as .\\icebrg

### # Copy Toolbox content

```PowerShell
net use \\TT-FS01\IPC$ /USER:TECHTOOLBOX\jjameson
```

> **Note**
>
> When prompted, type the password to connect to the file share.

```PowerShell
$source = "\\TT-FS01\Public\Toolbox"
$destination = "C:\NotBackedUp\Public\Toolbox"

robocopy $source $destination /E /XD "Microsoft SDKs" git-for-windows
```

### # Enable performance counters for Server Manager

```PowerShell
$taskName = "\Microsoft\Windows\PLA\Server Manager Performance Monitor"

Enable-ScheduledTask -TaskName $taskName

logman start "Server Manager Performance Monitor"
```

### Configure networking

---

**TT-ADMIN05** - Run as administrator

```PowerShell
cls
```

#### # Move VM to Production VM network and configure static IP address

```PowerShell
$vmName = "TT-SQL04"
$networkAdapter = Get-SCVirtualNetworkAdapter -VM $vmName
$vmNetwork = Get-SCVMNetwork -Name "Production VM Network"
$macAddressPool = Get-SCMACAddressPool -Name "Default MAC address pool"
$ipPool = Get-SCStaticIPAddressPool -Name "Production-15 Address Pool"

Stop-SCVirtualMachine $vmName

Set-SCVirtualNetworkAdapter `
    -VirtualNetworkAdapter $networkAdapter `
    -VMNetwork $vmNetwork

$macAddress = Grant-SCMACAddress `
    -MACAddressPool $macAddressPool `
    -Description $vmName `
    -VirtualNetworkAdapter $networkAdapter

Set-SCVirtualNetworkAdapter `
    -VirtualNetworkAdapter $networkAdapter `
    -MACAddressType Static `
    -MACAddress $macAddress

$ipAddress = Grant-SCIPAddress `
    -GrantToObjectType VirtualNetworkAdapter `
    -GrantToObjectID $networkAdapter.ID `
    -StaticIPAddressPool $ipPool `
    -Description $vmName

Set-SCVirtualNetworkAdapter `
    -VirtualNetworkAdapter $networkAdapter `
    -IPv4AddressType Static `
    -IPv4Addresses $IPAddress.Address

Start-SCVirtualMachine $vmName
```

---

```PowerShell
$interfaceAlias = "Production"
```

#### # Rename network connections

```PowerShell
Get-NetAdapter -Physical | select InterfaceDescription

Get-NetAdapter -InterfaceDescription "Microsoft Hyper-V Network Adapter" |
    Rename-NetAdapter -NewName $interfaceAlias
```

#### # Enable jumbo frames

```PowerShell
Get-NetAdapterAdvancedProperty -DisplayName "Jumbo*"

Set-NetAdapterAdvancedProperty -Name $interfaceAlias `
    -DisplayName "Jumbo Packet" -RegistryValue 9014

Start-Sleep -Seconds 5

ping TT-FS01 -f -l 8900
```

### Configure storage

| Disk | Drive Letter | Volume Size | VHD Type | Allocation Unit Size | Volume Label |
| --- | --- | --- | --- | --- | --- |
| 0 | C: | 40 GB | Dynamic | 4K | OSDisk |
| 1 | D: | 40 GB | Fixed | 64K | Data01 |
| 2 | L: | 10 GB | Fixed | 64K | Log01 |
| 3 | T: | 2 GB | Fixed | 64K | Temp01 |
| 4 | Z: | 200 GB | Dynamic | 4K | Backup01 |

---

**TT-ADMIN05** - Run as administrator

```PowerShell
cls
```

#### # Configure storage for SQL Server

```PowerShell
$vmHost = "TT-HV06E"
$vmName = "TT-SQL04"
$vmPath = "E:\NotBackedUp\VMs\$vmName"
```

##### # Add "Data01" VHD

```PowerShell
$vhdPath = $vmPath + "\Virtual Hard Disks\$vmName" + "_Data01.vhdx"

New-VHD -ComputerName $vmHost -Path $vhdPath -Fixed -SizeBytes 40GB
Add-VMHardDiskDrive `
  -ComputerName $vmHost `
  -VMName $vmName `
  -Path $vhdPath `
  -ControllerType SCSI
```

##### # Add "Log01" VHD

```PowerShell
$vhdPath = $vmPath + "\Virtual Hard Disks\$vmName" + "_Log01.vhdx"

New-VHD -ComputerName $vmHost -Path $vhdPath -Fixed -SizeBytes 10GB
Add-VMHardDiskDrive `
  -ComputerName $vmHost `
  -VMName $vmName `
  -Path $vhdPath `
  -ControllerType SCSI
```

##### # Add "Temp01" VHD

```PowerShell
$vhdPath = $vmPath + "\Virtual Hard Disks\$vmName" + "_Temp01.vhdx"

New-VHD -ComputerName $vmHost -Path $vhdPath -Fixed -SizeBytes 2GB
Add-VMHardDiskDrive `
  -ComputerName $vmHost `
  -VMName $vmName `
  -Path $vhdPath `
  -ControllerType SCSI
```

##### # Add "Backup01" VHD

```PowerShell
$vhdPath = $vmPath + "\Virtual Hard Disks\$vmName" + "_Backup01.vhdx"

New-VHD -ComputerName $vmHost -Path $vhdPath -Dynamic -SizeBytes 200GB
Add-VMHardDiskDrive `
  -ComputerName $vmHost `
  -VMName $vmName `
  -Path $vhdPath `
  -ControllerType SCSI
```

---

##### # Format Data01 drive

```PowerShell
Get-Disk 1 |
  Initialize-Disk -PartitionStyle GPT -PassThru |
  New-Partition -DriveLetter D -UseMaximumSize |
  Format-Volume `
    -AllocationUnitSize 64KB `
    -FileSystem NTFS `
    -NewFileSystemLabel "Data01" `
    -Confirm:$false
```

##### # Format Log01 drive

```PowerShell
Get-Disk 2 |
  Initialize-Disk -PartitionStyle GPT -PassThru |
  New-Partition -DriveLetter L -UseMaximumSize |
  Format-Volume `
    -AllocationUnitSize 64KB `
    -FileSystem NTFS `
    -NewFileSystemLabel "Log01" `
    -Confirm:$false
```

##### # Format Temp01 drive

```PowerShell
Get-Disk 3 |
  Initialize-Disk -PartitionStyle GPT -PassThru |
  New-Partition -DriveLetter T -UseMaximumSize |
  Format-Volume `
    -AllocationUnitSize 64KB `
    -FileSystem NTFS `
    -NewFileSystemLabel "Temp01" `
    -Confirm:$false
```

##### # Format Backup01 drive

```PowerShell
Get-Disk 4 |
  Initialize-Disk -PartitionStyle GPT -PassThru |
  New-Partition -DriveLetter Z -UseMaximumSize |
  Format-Volume `
    -FileSystem NTFS `
    -NewFileSystemLabel "Backup01" `
    -Confirm:$false
```

```PowerShell
cls
```

### # Install and configure SQL Server 2022

#### # Prepare server for SQL Server installation

##### # Add setup account to local Administrators group

```PowerShell
$domain = "TECHTOOLBOX"
$username = "setup-sql"

([ADSI]"WinNT://./Administrators,group").Add(
    "WinNT://$domain/$username,user")
```

---

**TT-ADMIN05** - Run as administrator

```PowerShell
cls
```

##### # Enable setup account for SQL Server

```PowerShell
Enable-ADAccount -Identity setup-sql
```

---

> **Important**
>
> Sign out and then sign in using the setup account for SQL Server.

##### # Create folder for TempDB data files

```PowerShell
New-Item `
    -Path "T:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Data" `
    -ItemType Directory
```

#### # Install SQL Server 2022

```PowerShell
$imagePath = ("\\TT-FS01\Products\Microsoft\SQL Server 2022" `
    + "\enu_sql_server_2022_developer_edition_x64_dvd_7cacf733.iso")

$imageDriveLetter = (Mount-DiskImage -ImagePath $ImagePath -PassThru |
    Get-Volume).DriveLetter

& ($imageDriveLetter + ":\\setup.exe")
```

On the **Azure Extension for SQL Server** step, clear the **Azure Extension for SQL Server** checkbox.

On the **Feature Selection** step, select the following checkbox:

- **Database Engine Services**

On the **Server Configuration** step:

- For the **SQL Server Agent** service, change the **Startup Type** to **Automatic**.
- For the **SQL Server Browser** service, leave the **Startup Type** as **Disabled**.
- Select the **Grant Perform Volume Maintenance Tasks privilege to SQL Server Database Engine Service**.

On the **Database Engine Configuration** step:

- On the **Server Configuration** tab, in the **Specify SQL Server administrators** section, click **Add...** and then add the domain group for SQL Server administrators.
- On the **Data Directories** tab:
  - In the **Data root directory** box, type **D:\\Microsoft SQL Server\\**.
  - In the **User database log directory** box, change the drive letter to **L:** (the value should be **L:\\Microsoft SQL Server\\MSSQL16.MSSQLSERVER\\MSSQL\\Data**).
  - In the **Backup directory** box, change the drive letter to **Z:** (the value should be **Z:\\Microsoft SQL Server\\MSSQL16.MSSQLSERVER\\MSSQL\\Backup**).
- On the **TempDB** tab:
  - Remove the default data directory (**D:\\Microsoft SQL Server\\MSSQL16.MSSQLSERVER\\MSSQL\\Data**).
  - Add the data directory on the **Temp01** volume (**T:\\Microsoft SQL Server\\MSSQL16.MSSQLSERVER\\MSSQL\\Data**).
  - Ensure the **Log directory** is set to **T:\\Microsoft SQL Server\\MSSQL16.MSSQLSERVER\\MSSQL\\Data**.

> **Important**
>
> Wait for the installation to complete.

```PowerShell
cls
```

#### # Install cumulative update for SQL Server

```PowerShell
& "\\TT-FS01\Products\Microsoft\SQL Server 2022\Patches\CU27\SQLServer2022-KB5104824-x64.exe"
```

```PowerShell
cls
```

#### # Install SQL Server Management Studio

```PowerShell
& "\\TT-FS01\Products\Microsoft\SQL Server Management Studio\22\vs_SSMS.exe"
```

> **Important**
>
> Wait for the installation to complete.

#### Enable TCP/IP network protocol for SQL Server

1. Open **SQL Server 2022 Configuration Manager**.
1. In the **SQL Server Configuration Manager** navigation pane, expand **SQL Server Network Configuration** and click **Protocols for MSSQLSERVER**. Note that TCP/IP is disabled by default.
1. Click **TCP/IP**.
1. On the **Actions** menu, click **Enable**. A warning is displayed stating the change will not take effect until the service is restarted. Click **OK**.
1. In the **SQL Server Configuration Manager** navigation pane, click **SQL Server Services**.
1. In the list of services, click **SQL Server (MSSQLSERVER)**.
1. On the **Actions** menu, click **Restart**.

```PowerShell
cls
```

#### # Configure firewall rules for SQL Server

```PowerShell
New-NetFirewallRule `
    -Name "SQL Server Database Engine" `
    -DisplayName "SQL Server Database Engine" `
    -Group "Technology Toolbox (Custom)" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 1433 `
    -Action Allow
```

```PowerShell
cls
```

#### # Configure permissions for Software Usage Metrics feature

```PowerShell
icacls C:\Windows\System32\LogFiles\Sum\Api.chk `
    /grant "NT Service\MSSQLSERVER:(M)"

icacls C:\Windows\System32\LogFiles\Sum\Api.log `
    /grant "NT Service\MSSQLSERVER:(M)"

icacls C:\Windows\System32\LogFiles\Sum\SystemIdentity.mdb `
    /grant "NT Service\MSSQLSERVER:(M)"
```

> Reference:
>
> **Error 1032 messages in the Application log in Windows Server 2012**\
> From <[https://support.microsoft.com/en-us/help/2811566/error-1032-messages-in-the-application-log-in-windows-server-2012](https://support.microsoft.com/en-us/help/2811566/error-1032-messages-in-the-application-log-in-windows-server-2012)>

#### Configure settings for SQL Server Agent job history log

> Reference:
>
> **SQL SERVER - Dude, Where is the SQL Agent Job History? - Notes from the Field #017**\
> From <[https://blog.sqlauthority.com/2014/02/27/sql-server-dude-where-is-the-sql-agent-job-history-notes-from-the-field-017/](https://blog.sqlauthority.com/2014/02/27/sql-server-dude-where-is-the-sql-agent-job-history-notes-from-the-field-017/)>

---

**SQL Server Management Studio** - Database Engine

##### -- Do not limit size of SQL Server Agent job history log

```SQL
USE [msdb]
GO
EXEC msdb.dbo.sp_set_sqlagent_properties @jobhistory_max_rows=-1,
    @jobhistory_max_rows_per_job=-1
GO
```

---

#### Configure SQL Server maintenance

> Reference:
>
> **SQL Server Backup, Integrity Check, and Index and Statistics Maintenance**\
> From <[https://ola.hallengren.com/](https://ola.hallengren.com/)>

---

**TT-ADMIN05** - Run as administrator

```PowerShell
cls
```

##### # Download SQL Server maintenance solution files

```PowerShell
New-Item -ItemType Directory -Path C:\NotBackedUp\GitHub
New-Item -ItemType Directory -Path C:\NotBackedUp\GitHub\technology-toolbox

Push-Location C:\NotBackedUp\GitHub\technology-toolbox

git clone https://github.com/technology-toolbox/sql-server-maintenance-solution.git

Pop-Location
```

---

---

**SQL Server Management Studio** - Database Engine

##### -- Create SqlMaintenance database

```SQL
CREATE DATABASE SqlMaintenance
GO
```

---

##### Create maintenance table, stored procedures, and jobs

Execute script in SQL Server Management Studio: **MaintenanceSolution.sql**

##### Configure schedules for SqlMaintenance jobs

Execute script in SQL Server Management Studio: **JobSchedules.sql**

#### Configure Max Degree of Parallelism for SharePoint

> Reference:
>
> Set max degree of parallelism (MAXDOP) to 1 for instances of SQL Server that host SharePoint databases to make sure that a single SQL Server process serves each request.
>
> From <[https://docs.microsoft.com/en-us/sharepoint/administration/best-practices-for-sql-server-in-a-sharepoint-server-farm](https://docs.microsoft.com/en-us/sharepoint/administration/best-practices-for-sql-server-in-a-sharepoint-server-farm)>

---

**SQL Server Management Studio** - Database Engine

##### -- Set Max Degree of Parallelism to 1

```SQL
EXEC sys.sp_configure N'show advanced options', N'1'  RECONFIGURE WITH OVERRIDE
GO
EXEC sys.sp_configure N'max degree of parallelism', N'1'
GO
RECONFIGURE WITH OVERRIDE
GO
EXEC sys.sp_configure N'show advanced options', N'0'  RECONFIGURE WITH OVERRIDE
GO
```

---

```PowerShell
cls
```

##### # Restart SQL Server

```PowerShell
Stop-Service SQLSERVERAGENT

Restart-Service MSSQLSERVER

Start-Service SQLSERVERAGENT
```

## Migrate SQL Server 2019 databases

---

**TT-FS01** - Run as administrator

```PowerShell
cls
```

### # Create share and configure permissions for SQL backups

```PowerShell
mkdir 'F:\Shares\Backups\TT-SQL03'

icacls 'F:\Shares\Backups\TT-SQL03' /grant 'TECHTOOLBOX\TT-SQL03$:(OI)(CI)(M)'

icacls 'F:\Shares\Backups\TT-SQL03' /grant 'TECHTOOLBOX\setup-sql:(OI)(CI)(R)'
```

---

---

**SQL Server Management Studio** - Database Engine - **TT-SQL03**

### -- Strip database containment (i.e. SQL authentication) in SQL Server 2019 environment

```SQL
USE [Caelum]
GO

DROP USER [Caelum_website]
GO

USE master;
GO

ALTER DATABASE Caelum
SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
GO

ALTER DATABASE Caelum
SET CONTAINMENT = NONE;
GO

ALTER DATABASE Caelum
SET MULTI_USER;
GO
```

### -- Backup databases in SQL Server 2019 environment

```SQL
DECLARE @backupPath NVARCHAR(255) = N'\\TT-FS01\Backups\TT-SQL03'

DECLARE @backupFilePath NVARCHAR(255)

-- Backup database AdventureWorks2012

SET @backupFilePath = @backupPath + N'\AdventureWorks2012.bak'

BACKUP DATABASE [AdventureWorks2012]
TO DISK = @backupFilePath
WITH COPY_ONLY, NOFORMAT, INIT
    , NAME = N'AdventureWorks2012-Full Database Backup'
    , SKIP, NOREWIND, NOUNLOAD, COMPRESSION, STATS = 10

-- Backup database AdventureWorksLT2012

SET @backupFilePath = @backupPath + N'\AdventureWorksLT2012.bak'

BACKUP DATABASE [AdventureWorksLT2012]
TO DISK = @backupFilePath
WITH COPY_ONLY, NOFORMAT, INIT
    , NAME = N'AdventureWorksLT2012-Full Database Backup'
    , SKIP, NOREWIND, NOUNLOAD, COMPRESSION, STATS = 10

-- Backup databases for Caelum

SET @backupFilePath = @backupPath + N'\Caelum.bak'

BACKUP DATABASE [Caelum]
TO DISK = @backupFilePath
WITH COPY_ONLY, NOFORMAT, INIT
    , NAME = N'Caelum-Full Database Backup'
    , SKIP, NOREWIND, NOUNLOAD, COMPRESSION, STATS = 10

SET @backupFilePath = @backupPath + N'\Caelum_Warehouse.bak'

BACKUP DATABASE [Caelum_Warehouse]
TO DISK = @backupFilePath
WITH COPY_ONLY, NOFORMAT, INIT
    , NAME = N'Caelum_Warehouse-Full Database Backup'
    , SKIP, NOREWIND, NOUNLOAD, COMPRESSION, STATS = 10

-- Backup database LoadTest2010

SET @backupFilePath = @backupPath + N'\LoadTest2010.bak'

BACKUP DATABASE [LoadTest2010]
TO DISK = @backupFilePath
WITH COPY_ONLY, NOFORMAT, INIT
    , NAME = N'LoadTest2010-Full Database Backup'
    , SKIP, NOREWIND, NOUNLOAD, COMPRESSION, STATS = 10

-- Backup database Tfs_IntegrationPlatform

SET @backupFilePath = @backupPath + N'\Tfs_IntegrationPlatform.bak'

BACKUP DATABASE [Tfs_IntegrationPlatform]
TO DISK = @backupFilePath
WITH COPY_ONLY, NOFORMAT, INIT
    , NAME = N'Tfs_IntegrationPlatform-Full Database Backup'
    , SKIP, NOREWIND, NOUNLOAD, COMPRESSION, STATS = 10
```

---

---

**SQL Server Management Studio** - Database Engine - **TT-SQL04**

### -- Create logins in SQL Server 2022 environment

```SQL
USE [master]
GO

CREATE LOGIN [TECHTOOLBOX\Development Admins]
FROM WINDOWS
WITH DEFAULT_DATABASE=[tempdb]
GO

CREATE LOGIN [TECHTOOLBOX\TT-WEB02-DEV$]
FROM WINDOWS
WITH DEFAULT_DATABASE=[tempdb]
GO

CREATE LOGIN [TECHTOOLBOX\TT-WEB03-DEV$]
FROM WINDOWS
WITH DEFAULT_DATABASE=[tempdb]
GO
```

---

---

**TT-SQL04** - Run as administrator

```PowerShell
cls
```

### # Copy database backups to SQL Server 2022 environment

```PowerShell
robocopy `
    '\\TT-FS01\Backups\TT-SQL03' `
    'Z:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup\Full'
```

---

**SQL Server Management Studio** - Database Engine - **TT-SQL04**

### -- Restore databases in SQL Server 2022 environment

```SQL
RESTORE DATABASE [AdventureWorks2012]
    FROM DISK = N'Z:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup\Full\AdventureWorks2012.bak'
    WITH FILE = 1
    , MOVE N'AdventureWorks2012_Data' TO N'D:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\DATA\AdventureWorks2012.mdf'
    , MOVE N'AdventureWorks2012_Log' TO N'L:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Data\AdventureWorks2012_log.LDF'
    , NOUNLOAD, STATS = 5

RESTORE DATABASE [AdventureWorksLT2012]
    FROM DISK = N'Z:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup\Full\AdventureWorksLT2012.bak'
    WITH FILE = 1
    , MOVE N'AdventureWorksLT2008_Data' TO N'D:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\DATA\AdventureWorksLT2012.mdf'
    , MOVE N'AdventureWorksLT2008_Log' TO N'L:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Data\AdventureWorksLT2012_log.LDF'
    , NOUNLOAD, STATS = 5

RESTORE DATABASE [Caelum]
    FROM DISK = N'Z:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup\Full\Caelum.bak'
    WITH FILE = 1
    , MOVE N'Caelum_Data' TO N'D:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\DATA\Caelum.mdf'
    , MOVE N'Caelum_Log' TO N'L:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Data\Caelum_log.LDF'
    , NOUNLOAD, STATS = 5

RESTORE DATABASE [Caelum_Warehouse]
    FROM DISK = N'Z:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup\Full\Caelum_Warehouse.bak'
    WITH FILE = 1
    , MOVE N'Caelum_Warehouse' TO N'D:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\DATA\Caelum_Warehouse.mdf'
    , MOVE N'Caelum_Warehouse_log' TO N'L:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Data\Caelum_Warehouse_log.LDF'
    , NOUNLOAD, STATS = 5

RESTORE DATABASE [LoadTest2010]
    FROM DISK = N'Z:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup\Full\LoadTest2010.bak'
    WITH FILE = 1
    , MOVE N'LoadTest2010' TO N'D:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\DATA\LoadTest2010.mdf'
    , MOVE N'LoadTest2010_log' TO N'L:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Data\LoadTest2010_log.LDF'
    , NOUNLOAD, STATS = 5

RESTORE DATABASE [Tfs_IntegrationPlatform]
    FROM DISK = N'Z:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Backup\Full\Tfs_IntegrationPlatform.bak'
    WITH FILE = 1
    , MOVE N'Tfs_IntegrationPlatform' TO N'D:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\DATA\Tfs_IntegrationPlatform.mdf'
    , MOVE N'Tfs_IntegrationPlatform_log' TO N'L:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Data\Tfs_IntegrationPlatform_log.LDF'
    , NOUNLOAD, STATS = 5
```

---

---

```PowerShell
cls
```

## # Configure monitoring

### # Install Operations Manager agent

```PowerShell
$installerPath = "\\TT-FS01\Products\Microsoft\System Center 2019\SCOM\Agent\AMD64" `
    + "\MOMAgent.msi"

$installerArguments = "MANAGEMENT_GROUP=HQ" `
    + " MANAGEMENT_SERVER_DNS=TT-SCOM01C" `
    + " ACTIONS_USE_COMPUTER_ACCOUNT=1"

Start-Process `
    -FilePath msiexec.exe `
    -ArgumentList "/i `"$installerPath`" $installerArguments" `
    -Wait
```

### Approve manual agent install in Operations Manager

## Configure Data Collection

Create login on **TT-SQL01** to upload collection data.

---

**SQL Server Management Studio** - TT-SQL01

```SQL
USE [master]
GO

CREATE LOGIN [TECHTOOLBOX\TT-SQL04$]
FROM WINDOWS
GO

USE [MDW]
GO

CREATE USER [TECHTOOLBOX\TT-SQL04$]
FOR LOGIN [TECHTOOLBOX\TT-SQL04$]
WITH DEFAULT_SCHEMA=[dbo]
GO

ALTER ROLE [mdw_writer] ADD MEMBER [TECHTOOLBOX\TT-SQL04$]
GO
```

---

### Configure default data collection

![(screenshot)](https://assets.techtoolbox.us/screenshots/73/AB84B545B64597CCA0B0BE522A537849AB0AF873.png)

## Configure database backups

### Configure database backups using local storage

---

**SQL Server Management Studio** - TT-SQL04

```SQL
EXEC msdb.dbo.sp_add_jobschedule
    @job_name = N'DatabaseBackup - SYSTEM_DATABASES - FULL',
    @name = N'DatabaseBackup - SYSTEM_DATABASES - FULL',
    @enabled = 1,
    @freq_type = 8, -- Weekly
    @freq_interval = 1, -- Sunday
    @freq_subday_type = 1, -- At the specified time
    @freq_subday_interval = 0,
    @freq_relative_interval = 0,
    @freq_recurrence_factor = 1, -- Number of weeks between executions
    @active_start_date = 20170101,
    @active_end_date = 99991231,
    @active_start_time = 4500, -- 12:45 AM
    @active_end_time = 235959

GO

EXEC msdb.dbo.sp_add_jobschedule
    @job_name = N'DatabaseBackup - USER_DATABASES - FULL',
    @name = N'DatabaseBackup - USER_DATABASES - FULL',
    @enabled = 1,
    @freq_type = 8, -- Weekly
    @freq_interval = 1, -- Sunday
    @freq_subday_type = 1, -- At the specified time
    @freq_subday_interval = 0,
    @freq_relative_interval = 0,
    @freq_recurrence_factor = 1, -- Number of weeks between executions
    @active_start_date = 20170101,
    @active_end_date = 99991231,
    @active_start_time = 5000, -- 12:50 AM
    @active_end_time = 235959

GO

EXEC msdb.dbo.sp_add_jobschedule
    @job_name = N'DatabaseBackup - USER_DATABASES - DIFF',
    @name = N'DatabaseBackup - USER_DATABASES - DIFF',
    @enabled = 1,
    @freq_type = 4, -- Daily
    @freq_interval = 1, -- Once
    @freq_subday_type = 1, -- At the specified time
    @freq_subday_interval = 0,
    @freq_relative_interval = 0,
    @freq_recurrence_factor = 0,
    @active_start_date = 20170101,
    @active_end_date = 99991231,
    @active_start_time = 1500, -- 12:15 AM
    @active_end_time = 235959

GO

EXEC msdb.dbo.sp_add_jobschedule
    @job_name = N'DatabaseBackup - USER_DATABASES - LOG',
    @name = N'DatabaseBackup - USER_DATABASES - LOG',
    @enabled = 1,
    @freq_type = 4, -- Daily
    @freq_interval = 1, -- Every day
    @freq_subday_type = 4, -- Every "n" minutes
    @freq_subday_interval = 20,
    @freq_relative_interval = 0,
    @freq_recurrence_factor = 0,
    @active_start_date = 20170101,
    @active_end_date = 99991231,
    @active_start_time = 0, -- 12:00 AM
    @active_end_time = 235959

GO
```

---

**TT-ADMIN05** - Run as administrator

```PowerShell
cls
```

## # Disable setup account for SQL Server

```PowerShell
Disable-ADAccount -Identity setup-sql
```

```PowerShell
cls
```

## # Make virtual machine highly available

### # Migrate VM to shared storage

```PowerShell
$vmName = "TT-SQL04"

$vm = Get-SCVirtualMachine -Name $vmName
$vmHost = $vm.VMHost

Move-SCVirtualMachine `
    -VM $vm `
    -VMHost $vmHost `
    -HighlyAvailable $true `
    -Path "C:\ClusterStorage\iscsi02-Silver-03" `
    -UseDiffDiskOptimization
```

### # Allow migration to host with different processor version

```PowerShell
Stop-SCVirtualMachine -VM $vmName

Set-SCVirtualMachine -VM $vmName -CPULimitForMigration $true

Start-SCVirtualMachine -VM $vmName
```

---

**TODO:**

### # Install DPM agent

```PowerShell
$installerPath = "\\TT-FS01\Products\Microsoft\System Center 2019" `
    + "\DPM\Agents\DPMAgentInstaller_x64.exe"

$installerArguments = "TT-DPM06.corp.technologytoolbox.com"

Start-Process `
    -FilePath $installerPath `
    -ArgumentList "$installerArguments" `
    -Wait
```

### Add "Local System" account to SQL Server sysadmin role

---

**SQL Server Management Studio** - Database Engine - **TT-SQL04**

```SQL
ALTER SERVER ROLE [sysadmin] ADD MEMBER [NT AUTHORITY\SYSTEM]
GO
```

---

> Reference:
>
> **Protection agent jobs may fail for SQL Server 2012 databases**\
> Pasted from <[http://technet.microsoft.com/en-us/library/dn281948.aspx](http://technet.microsoft.com/en-us/library/dn281948.aspx)>

### # Configure antivirus on DPM protected server

#### # Disable real-time monitoring by Windows Defender for DPM server

```PowerShell
[array] $excludeProcesses = Get-MpPreference | select -ExpandProperty ExclusionProcess

$excludeProcesses +=
   "$env:ProgramFiles\Microsoft Data Protection Manager\DPM\bin\DPMRA.exe"

Set-MpPreference -ExclusionProcess $excludeProcesses
```

#### # Configure antivirus software to delete infected files

```PowerShell
Set-MpPreference -LowThreatDefaultAction Remove
Set-MpPreference -ModerateThreatDefaultAction Remove
Set-MpPreference -HighThreatDefaultAction Remove
Set-MpPreference -SevereThreatDefaultAction Remove
```

> Reference:
>
> **Run antivirus software on the DPM server**\
> From <[https://docs.microsoft.com/en-us/system-center/dpm/run-antivirus-server?view=sc-dpm-2019](https://docs.microsoft.com/en-us/system-center/dpm/run-antivirus-server?view=sc-dpm-2019)>

## Restore databases from DPM backups

## Move DPM folder for SQL Server backups to different volume

```PowerShell
Push-Location "L:\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\Data"

robocopy /COPYALL /E /MOVE DPM_SQL_PROTECT Z:\DPM_SQL_PROTECT

New-Item -ItemType SymbolicLink -Name DPM_SQL_PROTECT -Target Z:\DPM_SQL_PROTECT

Pop-Location
```

```PowerShell
cls
```

## # Enter a product key and activate Windows

```PowerShell
slmgr /ipk {product key}
```

**Note:** When notified the product key was set successfully, click **OK**.

```Console
slmgr /ato
```
