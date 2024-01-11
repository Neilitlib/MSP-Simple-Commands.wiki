* Should be run on a Windows 10 PC to prevent accidental upgrade to Windows 11
* Less likely to be an issue in most environments unless the user has local admin rights
* CAUTION, if run on a Windows 11 PC, it will set the Target Release Version to Windows 11 22H2

> CLI
* `reg add HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /v TargetReleaseversion /t REG_DWORD /d 1`
* `reg add HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /v TargetReleaseversionInfo /t REG_SZ /d 22H2`

***
These commands are used to add entries to the Windows Registry, specifically to control the behavior of Windows Update. Here's a breakdown of each command:
1. `reg add HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /v TargetReleaseversion /t REG_DWORD /d 1`: This command adds a DWORD value named `TargetReleaseversion` to the `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate` registry key and sets its data to `1`. This tells Windows Update to target a specific version of Windows.
2. `reg add HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /v TargetReleaseversionInfo /t REG_SZ /d 22H2`: This command adds a string value named `TargetReleaseversionInfo` to the same registry key and sets its data to `22H2`. This specifies the target version of Windows to be `22H2`.

In summary, these commands configure Windows Update to target the `22H2` version of Windows 10. Please note that modifying the Windows Registry can have significant effects on your system, so it should be done with caution. Always ensure you have a backup of your important data and system state before making changes to the registry. Also, these commands need to be run with administrative privileges.