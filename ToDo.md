### Fix:

* Fix Credential Parameter
```
[System.Management.Automation.PSCredential]
[System.Management.Automation.Credential()]
```
* Fix error while formatting bytes in Test-IsFileBinary if not enough bytes available
* Screenshot: Update-StringInFile
* Nagio_Plugins --> Windows_NRPE --> check_rds_device_cals --> Replace Get-WmiObject with Get-CimInstance

```
Get-WmiObject -Class Win32_TSLicenseKeyPack -ComputerName $ComputerName -ErrorAction Stop
```

### Add Function:

* Set/Edit trustedHosts
* Remove-InstalledSoftware
* ConvertTo-BASE64
* ConvertFrom-BASE64
* Test-TCPPort
* Get-IPv4FromDNS (DNS Entrys)
* Convert-MACAddress ?!

### Add Script:

### Add Documentation

### Ideas

* Get-LastBootTime
* Set-NetworkInterface
* New-IPv6Subnet
* Split-IPv6Subnet
* New-IPv6NetworkScan
* Find-DuplicateFiles