* Useful for machine prep

> PS

`Set-ExecutionPolicy Bypass -Force -Confirm:$false; Install-PackageProvider -Name NuGet -Force -Confirm:$false; Install-Module PSWindowsUpdate -Force -Confirm:$false`

> Installs the NuGet & PSWindowsUpdate package providers without asking for user confirmation

`Import-Module PSWindowsUpdate; @("Quality Updates", "Driver Updates", "Security Updates", "Critical Updates", "Update Rollups", "Definition Updates", "Servicing Stack Updates") | % { Get-WindowsUpdate -MicrosoftUpdate -Category $_ -Install -AcceptAll -AutoReboot }`

***
This PowerShell script performs the following actions:

1. `Import-Module PSWindowsUpdate`: This command imports the `PSWindowsUpdate` module into the current PowerShell session. This module provides cmdlets to manage Windows Updates.
2. `@("Quality Updates", "Driver Updates", "Security Updates", "Critical Updates", "Update Rollups", "Definition Updates", "Servicing Stack Updates") | % { Get-WindowsUpdate -MicrosoftUpdate -Category $_ -Install -AcceptAll -AutoReboot }`: This command does the following:
   - It creates an array of strings, each string being a category of updates.
   - It pipes (`|`) this array to the `ForEach-Object` cmdlet (`%` is an alias for `ForEach-Object`). For each category in the array, it executes the `Get-WindowsUpdate` command with the following parameters:
     - `-MicrosoftUpdate`: This switch indicates that the updates are fetched from Microsoft Update, not just Windows Update.
     - `-Category $_`: This specifies the category of updates to fetch. `$_` is a placeholder for the current item in the pipeline (i.e., the current category).
     - `-Install`: This switch indicates that the fetched updates should be installed.
     - `-AcceptAll`: This switch indicates that all updates should be accepted without prompting the user.
     - `-AutoReboot`: This switch indicates that the system should automatically reboot if needed after installing the updates.

In summary, this script imports the `PSWindowsUpdate` module and then fetches and installs all updates in the specified categories from Microsoft Update. It accepts all updates without prompting the user and automatically reboots the system if needed. Please note that running scripts like this should be done with caution, as they can make significant changes to your system. Always ensure you have a backup of your important data before running such scripts. Also, running such scripts with administrative privileges could have system-wide effects.