* The next time the user reboots their PC, they will have Windows 11
* Useful for Windows 10 End-Of-Life upgrades
* CAUTION, may break some software that is not compatible with Windows 11

### Deletes Potential "Block Upgrade" Registry Entries
> CLI

* `reg delete HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /v TargetReleaseversionInfo /f`

* `reg delete HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /v TargetReleaseversion /f`

> Entries may not be present but would have been manually pushed out as they are not part of the default Windows 10 operating system

### Silently Upgrade Windows 10 to Windows 11
> PS

1. `Set-ExecutionPolicy Bypass; Install-PackageProvider -Name NuGet -Force -Confirm:$false`

> Installs the NuGet package provider without asking for user confirmation

2. `Install-Module PSWindowsUpdate -Force -Confirm:$false`

> Installs the PSWindowsUpdate module without asking for user confirmation

3. `Import-Module PSWindowsUpdate; $dir = 'C:\temp\Win11'; New-Item -ItemType Directory -Path $dir; $webClient = New-Object System.Net.WebClient; $url = 'https://go.microsoft.com/fwlink/?linkid=2171764'; $file = "$($dir)\Windows11InstallationAssistant.exe"; $webClient.DownloadFile($url,$file); Start-Process -FilePath $file -ArgumentList "/quietinstall /skipeula /auto upgrade /NoRestartUI /copylogs $dir"`

***
This PowerShell script performs the following actions:
1. `Import-Module PSWindowsUpdate`: This command imports the `PSWindowsUpdate` module into the current PowerShell session. This module provides cmdlets to manage Windows Updates.
2. `$dir = 'C:\temp\Win11'; New-Item -ItemType Directory -Path $dir`: These commands create a new directory at the path `C:\temp\Win11`.
3. `$webClient = New-Object System.Net.WebClient`: This command creates a new instance of the `WebClient` class, which provides common methods for sending data to and receiving data from a resource identified by a URI.
4. `$url = 'https://go.microsoft.com/fwlink/?linkid=2171764'`: This command sets the `$url` variable to the URL of the Windows 11 Installation Assistant.
5. `$file = "$($dir)\Windows11InstallationAssistant.exe"`: This command sets the `$file` variable to the path where the Windows 11 Installation Assistant will be downloaded.
6. `$webClient.DownloadFile($url,$file)`: This command downloads the file from the URL stored in `$url` and saves it to the location stored in `$file`.
7. `Start-Process -FilePath $file -ArgumentList "/quietinstall /skipeula /auto upgrade /NoRestartUI /copylogs $dir"`: This command starts the Windows 11 Installation Assistant with several arguments that control its behavior:
   - `/quietinstall`: Runs the installer in the background.
   - `/skipeula`: Skips the End User License Agreement (EULA).
   - `/auto upgrade`: Automatically upgrades the system to Windows 11.
   - `/NoRestartUI`: Does not display the restart dialog.
   - `/copylogs $dir`: Copies the installation logs to the directory specified in `$dir`.

In summary, this script downloads the Windows 11 Installation Assistant and starts it with specific arguments to automatically upgrade the system to Windows 11. The installation logs are saved to `C:\temp\Win11`. Please note that running scripts like this should be done with caution, as they can make significant changes to your system. Always ensure you have a backup of your important data.