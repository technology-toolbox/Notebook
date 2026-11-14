# TT-WAC01 - Windows Server 2022 / Office Online Server

Friday, November 13, 2026\
1:20 PM

```Text
12345678901234567890123456789012345678901234567890123456789012345678901234567890
```

## Deploy and configure server infrastructure

### Install Windows Server 2022

---

**TT-ADMIN05** - Run as administrator

```PowerShell
cls
```

#### # Create virtual machine

```PowerShell
$vmHost = "TT-HV06E"
$vmName = "TT-WAC01"
$vmPath = "E:\NotBackedUp\VMs\$vmName"
$vhdPath = "$vmPath\Virtual Hard Disks\$vmName.vhdx"

New-VM `
    -ComputerName $vmHost `
    -Name $vmName `
    -Generation 2 `
    -Path $vmPath `
    -NewVHDPath $vhdPath `
    -NewVHDSizeBytes 45GB `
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
  - In the **Computer name** box, type **TT-WAC01**.
  - Click **Next**.
- On the **Applications** step, do not select any applications, and click **Next**.

---

**TT-ADMIN05** - Run as administrator

```PowerShell
cls
```

#### # Move computer to different OU

```PowerShell
$vmName = "TT-WAC01"

$targetPath = "OU=SharePoint Servers,OU=Servers" `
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
Add-ADGroupMember -Identity "Windows Update - Slot 0" -Members ($vmName + '$')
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
$vmName = "TT-WAC01"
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
| 0 | C: | 45 GB | Dynamic | 4K | OSDisk |
| 1 | D: | 15 GB | Dynamic | 4K | Data01 |
| 2 | L: | 15 GB | Dynamic | 4K | Log01 |

---

**TT-ADMIN05** - Run as administrator

```PowerShell
cls
```

#### # Configure storage for Office Online Server

```PowerShell
$vmHost = "TT-HV06E"
$vmName = "TT-WAC01"
$vmPath = "E:\NotBackedUp\VMs\$vmName"
```

##### # Add "Data01" VHD

```PowerShell
$vhdPath = $vmPath + "\Virtual Hard Disks\$vmName" + "_Data01.vhdx"

New-VHD -ComputerName $vmHost -Path $vhdPath -SizeBytes 15GB
Add-VMHardDiskDrive `
  -ComputerName $vmHost `
  -VMName $vmName `
  -Path $vhdPath `
  -ControllerType SCSI
```

##### # Add "Log01" VHD

```PowerShell
$vhdPath = $vmPath + "\Virtual Hard Disks\$vmName" + "_Log01.vhdx"

New-VHD -ComputerName $vmHost -Path $vhdPath -SizeBytes 15GB
Add-VMHardDiskDrive `
  -ComputerName $vmHost `
  -VMName $vmName `
  -Path $vhdPath `
  -ControllerType SCSI
```

---

```PowerShell
cls
```

##### # Format Data01 drive

```PowerShell
Get-Disk 1 |
  Initialize-Disk -PartitionStyle GPT -PassThru |
  New-Partition -DriveLetter D -UseMaximumSize |
  Format-Volume `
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
    -FileSystem NTFS `
    -NewFileSystemLabel "Log01" `
    -Confirm:$false
```

## Baseline virtual machine

---

**TT-ADMIN05** - Run as administrator

```PowerShell
cls
```

### # Checkpoint VM

```PowerShell
$vmHost = "TT-HV06E"
$vmName = "TT-WAC01"
$checkpointName = "Baseline"

Stop-VM -ComputerName $vmHost -Name $vmName

Checkpoint-VM `
    -ComputerName $vmHost `
    -Name $vmName `
    -SnapshotName $checkpointName
```

---

### Back up virtual machine

## Install Office Online Server

> References:
>
> [Deploy Office Online Server](https://learn.microsoft.com/en-us/officeonlineserver/deploy-office-online-server)
>
> [Deploy a single-server Office Online Server farm that uses HTTPS](https://learn.microsoft.com/en-us/officeonlineserver/deploy-office-online-server#deploy-a-single-server-office-online-server-farm-that-uses-https)

### Prepare servers to run Office Online Server

#### # Add setup account to local Administrators group

```PowerShell
$domain = "TECHTOOLBOX"
$username = "setup-sharepoint"

([ADSI]"WinNT://./Administrators,group").Add(
    "WinNT://$domain/$username,user")
```

> **Important**
>
> Sign out and then sign in using the setup account for SharePoint.

#### # Install prerequisites for Office Online Server

##### # Install required roles and services

```PowerShell
Add-WindowsFeature Web-Server,Web-Mgmt-Tools,Web-Mgmt-Console,Web-WebServer, `
    Web-Common-Http,Web-Default-Doc,Web-Static-Content,Web-Performance, `
    Web-Stat-Compression,Web-Dyn-Compression,Web-Security,Web-Filtering, `
    Web-Windows-Auth,Web-App-Dev,Web-Net-Ext45,Web-Asp-Net45,Web-ISAPI-Ext, `
    Web-ISAPI-Filter,Web-Includes,NET-Framework-Features, `
    NET-Framework-45-Features,NET-Framework-Core,NET-Framework-45-Core, `
    NET-HTTP-Activation,NET-Non-HTTP-Activ,NET-WCF-HTTP-Activation45, `
    Windows-Identity-Foundation,Server-Media-Foundation
```

```PowerShell
cls
```

##### # Install required software

###### # Install .NET Framework 4.5.2

```PowerShell
& ("\\TT-FS01\Products\Microsoft\.NET Framework 4.5" `
    + "\.NET Framework 4.5.2\NDP452-KB2901907-x86-x64-AllOS-ENU.exe")
```

```PowerShell
cls
```

###### # Install Visual C++ Redistributable Packages for Visual Studio 2013

```PowerShell
& ("\\TT-FS01\Products\Microsoft\Office Online Server" `
      + "\PrerequisiteInstallerFiles\vcredist_x64-MSVCRT12.exe")
```

```PowerShell
cls
```

###### # Install Visual C++ Redistributable for Visual Studio 2015

```PowerShell
& ("\\TT-FS01\Products\Microsoft\Office Online Server" `
      + "\PrerequisiteInstallerFiles\vc_redist.x64-MSVCRT14.exe")
```

```PowerShell
cls
```

###### # Install Microsoft.IdentityModel.Extension.dll

```PowerShell
& ("\\TT-FS01\Products\Microsoft\Office Online Server" `
      + "\PrerequisiteInstallerFiles\MicrosoftIdentityExtensions-64.msi")
```

```PowerShell
cls
```

#### # Install Office Online Server

```PowerShell
$imagePath = ("\\TT-FS01\Products\Microsoft\Office Online Server" `
    + "\en_office_online_server_last_updated_november_2016_x64_dvd_9560463.iso")

$imageDriveLetter = (Mount-DiskImage -ImagePath $ImagePath -PassThru |
    Get-Volume).DriveLetter

& ("$imageDriveLetter" + ":\setup.exe")
```

> **Important**
>
> Restart PowerShell in order to load the new cmdlets (e.g. `New-OfficeWebAppsFarm`).

### Snapshot VM before configuring Office Online Server

---

**TT-ADMIN05** - Run as administrator

#### # Checkpoint VM

```PowerShell
$snapshotName = 'Before Office Online Server configuration'
$vmHost = 'TT-HV06E'
$vmName = 'TT-WAC01'

Stop-VM -ComputerName $vmHost -VMName $vmName

Checkpoint-VM `
    -ComputerName $vmHost `
    -Name $vmName `
    -SnapshotName $snapshotName

Start-VM -ComputerName $vmHost -VMName $vmName
```

---

```PowerShell
cls
```

### # Deploy Office Online Server farm

#### # Create SSL certificate

##### # Create certificate request

```PowerShell
& "C:\NotBackedUp\Public\Toolbox\PowerShell\New-CertificateRequest.ps1" `
    -Subject ("CN=wac.technologytoolbox.com,OU=Informaton Technology," `
        + "O=Technology Toolbox,L=Parker,S=CO,C=US") `
    -SANs wac.technologytoolbox.com
```

##### # Submit certificate request to Certification Authority

```PowerShell
[Uri] $adcsUrl = [Uri] "https://cipher01.corp.technologytoolbox.com"

Start-Process $adcsUrl.AbsoluteUri
```

> **Note**
>
> Copy the certificate request to the clipboard.

**To submit the certificate request to an enterprise CA:**

1. Start Internet Explorer, and browse to the Active Directory Certificate Services site ([https://cipher01.corp.technologytoolbox.com/](https://cipher01.corp.technologytoolbox.com/)).
2. On the **Welcome** page, click **Request a certificate**.
3. On the **Advanced Certificate Request** page, click **Submit a certificate request by using a base-64-encoded CMC or PKCS #10 file, or submit a renewal request by using a base-64-encoded PKCS #7 file.**
4. On the **Submit a Certificate Request or Renewal Request** page, in the **Saved Request** text box, paste the contents of the certificate request generated in the previous procedure.
5. In the **Certificate Template** section, select the certificate template (**Technology Toolbox Web Server**), and then click **Submit**. When prompted to allow the digital certificate operation to be performed, click **Yes**.
6. On the **Certificate Issued** page, click **Download certificate** and save the certificate.

```PowerShell
cls
```

##### # Import certificate into certificate store and then delete file

```PowerShell
$certFile = "C:\Users\setup-sharepoint\Downloads\certnew.cer"
CertReq.exe -Accept $certFile
Remove-Item $certFile
```

```PowerShell
cls
```

##### # Set friendly name for SSL certificate

```PowerShell
$cert = Get-ChildItem cert:\LocalMachine\My |
    where { $_.Subject -like "CN=wac.technologytoolbox.com,*" }

$cert.FriendlyName = "OfficeWebApps Certificate"
```

```PowerShell
cls
```

#### # Create Office Online Server farm

```PowerShell
New-OfficeWebAppsFarm `
    -CacheLocation "D:\Microsoft\OfficeWebApps\Working\d" `
    -CacheSizeInGB 5 `
    -CertificateName "OfficeWebApps Certificate" `
    -ExternalUrl "https://wac.technologytoolbox.com" `
    -EditingEnabled `
    -LogLocation "L:\Microsoft\OfficeWebApps\Data\Logs\ULS" `
    -RenderingLocalCacheLocation "D:\Microsoft\OfficeWebApps\Working\waccache"
```

> **Important**
>
> When prompted to continue with setting EditingEnabled to TRUE, click **Yes**.

#### Create DNS record for Office Online Server

---

**TT-ADMIN05** - Run as administrator

##### # Create DNS record - "wac.technologytoolbox.com"

```PowerShell
Add-DnsServerResourceRecordCName `
    -ComputerName TT-DC12 `
    -ZoneName technologytoolbox.com `
    -Name wac `
    -HostNameAlias TT-WAC01.corp.technologytoolbox.com
```

---

```PowerShell
cls
```

#### # Verify Office Online Server farm was created successfully

```PowerShell
Start-Process "https://wac.technologytoolbox.com/hosting/discovery"
```

```PowerShell
cls
```

#### # Prevent unwanted hosts from connecting to Office Online Server

```PowerShell
# HACK: We _should_ be able to specify the FQDNs of the SharePoint sites when
# restricting the hosts for Office Online Server. However, the URLs that are
# currently passed from SharePoint 2019 to Office Online Server are for the
# "Default" zone (e.g. "http://my" instead of
# "https://my.technologytoolbox.com"). To workaround this issue, specify the
# unqualified hostnames.

#New-OfficeWebAppsHost -Domain my.technologytoolbox.com
#New-OfficeWebAppsHost -Domain team.technologytoolbox.com
#New-OfficeWebAppsHost -Domain ttweb.technologytoolbox.com

New-OfficeWebAppsHost -Domain my
New-OfficeWebAppsHost -Domain team
New-OfficeWebAppsHost -Domain ttweb
```

### Configure hosts to use Office Online Server

---

**TT-SP02** - SharePoint 2019 Management Shell

#### # Create binding between SharePoint 2019 and Office Online Server

```PowerShell
Add-PSSnapin Microsoft.SharePoint.PowerShell

New-SPWOPIBinding -ServerName wac.technologytoolbox.com
```

```PowerShell
cls
```

#### # View WOPI zone of SharePoint 2019

```PowerShell
Get-SPWOPIZone
```

#### # Change WOPI zone

```PowerShell
Set-SPWOPIZone -zone "external-https"
```

#### # Enable Excel SOAP API

```PowerShell
$Farm = Get-SPFarm
$Farm.Properties.Add("WopiLegacySoapSupport",
    "https://wac.technologytoolbox.com/x/_vti_bin/ExcelServiceInternal.asmx")

$Farm.Update()
```

---

---

**TT-ADMIN05** - Run as administrator

```PowerShell
cls
```

## # Delete VM checkpoint - "Baseline"

```PowerShell
$vmHost = 'TT-HV06E'
$vmName = 'TT-WAC01'

Remove-VMSnapshot `
    -ComputerName $vmHost `
    -VMName $vmName `
    -Name 'Baseline' `
    -IncludeAllChildSnapshots

# Wait a few seconds for merge to start...
Start-Sleep -Seconds 5

while (Get-VM -ComputerName $vmHost -VMName $vmName |
    Where Status -eq "Merging disks") {
    Write-Host "." -NoNewline
    Start-Sleep -Seconds 5
}

Write-Host
Write-Host "VM checkpoint deleted"
```

---

```PowerShell
cls
```

## # Install SCOM agent

### # Install SCOM agent without Application Performance Monitoring (APM)

```PowerShell
$installerPath = "\\TT-FS01\Products\Microsoft\System Center 2019\SCOM" `
    + "\Agent\AMD64\MOMAgent.msi"

$installerArguments = "MANAGEMENT_GROUP=HQ" `
    + " MANAGEMENT_SERVER_DNS=TT-SCOM01C" `
    + " ACTIONS_USE_COMPUTER_ACCOUNT=1" `
    + " NOAPM=1"

Start-Process `
    -FilePath msiexec.exe `
    -ArgumentList "/i `"$installerPath`" $installerArguments" `
    -Wait
```

### Approve manual agent install in Operations Manager

---

**TT-ADMIN05** - Run as domain administrator

```PowerShell
cls
```

## # Disable setup account for SharePoint

```PowerShell
Disable-ADAccount -Identity setup-sharepoint
```

---

**TODO:**

## # Replace expired SSL certificate

### # Create SSL certificate

#### # Create certificate request

```PowerShell
& "C:\NotBackedUp\Public\Toolbox\PowerShell\New-CertificateRequest.ps1" `
    -Subject ("CN=wac.technologytoolbox.com,OU=Informaton Technology," `
        + "O=Technology Toolbox,L=Parker,S=CO,C=US") `
    -SANs wac.technologytoolbox.com
```

#### # Submit certificate request to Certification Authority

```PowerShell
[Uri] $adcsUrl = [Uri] "https://cipher01.corp.technologytoolbox.com"

Start-Process $adcsUrl.AbsoluteUri
```

> **Note**
>
> Copy the certificate request to the clipboard.

**To submit the certificate request to an enterprise CA:**

1. Start Internet Explorer, and browse to the Active Directory Certificate Services site ([https://cipher01.corp.technologytoolbox.com/](https://cipher01.corp.technologytoolbox.com/)).
2. On the **Welcome** page, click **Request a certificate**.
3. On the **Advanced Certificate Request** page, click **Submit a certificate request by using a base-64-encoded CMC or PKCS #10 file, or submit a renewal request by using a base-64-encoded PKCS #7 file.**
4. On the **Submit a Certificate Request or Renewal Request** page, in the **Saved Request** text box, paste the contents of the certificate request generated in the previous procedure.
5. In the **Certificate Template** section, select the certificate template (**Technology Toolbox Web Server**), and then click **Submit**. When prompted to allow the digital certificate operation to be performed, click **Yes**.
6. On the **Certificate Issued** page, click **Download certificate** and save the certificate.

```PowerShell
cls
```

### # Import certificate into certificate store and then delete file

```PowerShell
$certFile = "C:\Users\setup-sharepoint\Downloads\certnew.cer"
CertReq.exe -Accept $certFile
Remove-Item $certFile
```

```PowerShell
cls
```

### # Set friendly name for SSL certificate

```PowerShell
$cert = Get-ChildItem cert:\LocalMachine\My |
    where { $_.Subject -like "CN=wac.technologytoolbox.com,*" }

$cert.FriendlyName = "OfficeWebApps Certificate"
```

```PowerShell
cls
```

### # Restart server

```PowerShell
Restart-Computer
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
