# BLOCKED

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

# FORCED & SILENT
* _**The next time the user reboots their PC, they will have Windows 11**_
* Useful for Windows 10 End-Of-Life upgrades
* CAUTION, may break some software that is not compatible with Windows 11
* In summary, this script downloads the Windows 11 Installation Assistant and starts it with specific arguments to automatically upgrade the system to Windows 11. The installation logs are saved to `C:\temp\Win11`. Please note that running scripts like this should be done with caution, as they can make significant changes to your system. Always ensure you have a backup of your important data.

### - Deletes Potential "Block Upgrade" Registry Entries
> CLI

* `reg delete HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /v TargetReleaseversionInfo /f`

* `reg delete HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate /v TargetReleaseversion /f`

> Entries may not be present but would have been manually pushed out as they are not part of the default Windows 10 operating system

### - Silently Upgrade Windows 10 to Windows 11
> PS

1. `Set-ExecutionPolicy Bypass -Force -Confirm:$false; Install-PackageProvider -Name NuGet -Force -Confirm:$false; Install-Module PSWindowsUpdate -Force -Confirm:$false`

2. `Import-Module PSWindowsUpdate; $dir = 'C:\temp\Win11'; try { if (-Not (Test-Path -Path $dir)) { New-Item -ItemType Directory -Path $dir -ErrorAction Stop } } catch { Write-Error "Failed to create directory: $_"; exit 1 }; $webClient = New-Object System.Net.WebClient; $url = 'https://go.microsoft.com/fwlink/?linkid=2171764'; $file = "$($dir)\Windows11InstallationAssistant.exe"; try { $webClient.DownloadFile($url, $file) } catch { Write-Error "Failed to download file: $_"; exit 1 }; try { Start-Process -FilePath $file -ArgumentList "/quietinstall /skipeula /autoupgrade /NoRestartUI /copylogs $dir" -ErrorAction Stop } catch { Write-Error "Failed to start process: $_"; exit 1 }`

***
This PowerShell script performs the following actions:
Sure, let's break down the script step-by-step, putting each section of code between single quotes:

1. `'Import-Module PSWindowsUpdate'`:
   - This command imports the `PSWindowsUpdate` module, which is necessary for managing Windows updates via PowerShell.

2. `'$dir = 'C:\temp\Win11''`:
   - This line sets the variable `$dir` to the path `C:\temp\Win11`, which will be used to store the downloaded file.

3. `'try { if (-Not (Test-Path -Path $dir)) { New-Item -ItemType Directory -Path $dir -ErrorAction Stop } } catch { Write-Error "Failed to create directory: $_"; exit 1 }'`:
   - **try**: Starts a block of code that will attempt to execute.
   - **if (-Not (Test-Path -Path $dir))**: Checks if the directory specified by `$dir` does not exist.
   - **New-Item -ItemType Directory -Path $dir -ErrorAction Stop**: Creates the directory if it does not exist, and stops execution if an error occurs.
   - **catch { Write-Error "Failed to create directory: $_"; exit 1 }**: If an error occurs during directory creation, it writes an error message and exits the script with code 1.

4. `'$webClient = New-Object System.Net.WebClient'`:
   - This line creates a new instance of the `System.Net.WebClient` class, which will be used to download files from the web.

5. `'$url = 'https://go.microsoft.com/fwlink/?linkid=2171764''`:
   - Sets the variable `$url` to the URL of the file to be downloaded.

6. `'$file = "$($dir)\Windows11InstallationAssistant.exe"'`:
   - Sets the variable `$file` to the path where the downloaded file will be saved, combining `$dir` and the filename.

7. `'try { $webClient.DownloadFile($url, $file) } catch { Write-Error "Failed to download file: $_"; exit 1 }'`:
   - **try**: Starts a block of code that will attempt to execute.
   - **$webClient.DownloadFile($url, $file)**: Downloads the file from the URL specified by `$url` and saves it to the path specified by `$file`.
   - **catch { Write-Error "Failed to download file: $_"; exit 1 }**: If an error occurs during the download, it writes an error message and exits the script with code 1.

8. `'try { Start-Process -FilePath $file -ArgumentList "/quietinstall /skipeula /autoupgrade /NoRestartUI /copylogs $dir" -ErrorAction Stop } catch { Write-Error "Failed to start process: $_"; exit 1 }'`:
   - **try**: Starts a block of code that will attempt to execute.
   - **Start-Process -FilePath $file -ArgumentList "/quietinstall /skipeula /autoupgrade /NoRestartUI /copylogs $dir" -ErrorAction Stop**: Starts the process to run the downloaded file with the specified arguments, and stops execution if an error occurs.
   - **catch { Write-Error "Failed to start process: $_"; exit 1 }**: If an error occurs during the process start, it writes an error message and exits the script with code 1.

This script ensures that each step is executed correctly and handles errors gracefully, providing clear error messages and exiting if something goes wrong.
