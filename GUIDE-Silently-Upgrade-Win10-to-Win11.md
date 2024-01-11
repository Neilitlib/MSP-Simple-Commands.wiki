* The next time the user reboots their PC, they will have Windows 11
* Useful for Windows 10 End-Of-Life upgrades

### Deletes Potential "Block Upgrade" Registry Entries
> CLI

`reg delete HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /v TargetReleaseversionInfo /f`

`reg delete HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /v TargetReleaseversion /f`

> Entries may not be present but would have been manually pushed out as they are not part of the default Windows 10 operating system

### Silently Upgrade Windows 10 to Windows 11
> PS

1. `Install-PackageProvider -Name NuGet -Force -Confirm:$false`

> Installs the NuGet package provider without asking for user confirmation

2. `Install-Module PSWindowsUpdate -Force -Confirm:$false`

> Installs the PSWindowsUpdate module without asking for user confirmation

