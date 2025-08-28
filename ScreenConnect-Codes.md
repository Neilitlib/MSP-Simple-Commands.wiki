### Disk, Cleanup
#### Clean C Drive Using Disk Clean
`Cleanmgr /verylowdisk /d C`

### Disk, Del Temp Files
#### DELETES: older win components, prefetch, windows & user temp files, recycle bin files, user downloads, Dell SupportAssist Backups & disables Dell SA BU Service
`#!PS
#maxlength=1000000
$attempt=0;$maxAttempts=2;do{$attempt++;Start-Process -FilePath "dism.exe" -ArgumentList "/online","/cleanup-image","/startcomponentcleanup" -Wait -NoNewWindow;if($LASTEXITCODE -eq 0){Write-Host "DISM succeeded.";break}else{Write-Host "DISM failed. Attempt $attempt of $maxAttempts."}}while($attempt -lt $maxAttempts);if($LASTEXITCODE -ne 0){Write-Host "DISM failed after $maxAttempts attempts."};Remove-Item -Path 'C:\Windows\Prefetch\*','C:\Windows\Temp\*','C:\Users\*\AppData\Local\Temp\*','C:\ProgramData\Dell\SA\Backups\*','C:\Users\*\Downloads\*' -Recurse -Force -ErrorAction Continue -Verbose;Get-WmiObject Win32_UserProfile | Where-Object { !$_.Special } | ForEach-Object { $bin=Join-Path $_.LocalPath '$Recycle.bin';if(Test-Path $bin){Get-ChildItem $bin -Force -ErrorAction SilentlyContinue | Remove-Item -Recurse -Force -ErrorAction SilentlyContinue}};Set-ItemProperty -Path "HKLM:\SOFTWARE\Dell DataSafe Local Backup" -Name "Enabled" -Value 0
`

### Disk, Disk Type
`#!PS
#maxlength=1000000
Get-PhysicalDisk | Select *`

### Disk, Free Space
`#!ps
#timeout=90000
$disk = Get-WmiObject Win32_LogicalDisk -Filter "DeviceID='C:'" | Select-Object Size, FreeSpace
$totalGB = [math]::truncate($disk.Size / 1GB)
$freeGB = [math]::truncate($disk.FreeSpace / 1GB)
Write-Host ("{0}GB free / {1}GB total" -f $freeGB, $totalGB)`

### Install, Download & Install EXE
#### Change $url to actual URL of the download. Change $outputFile to properly named file for the software.
`$folderPath = "C:\apps"; $url = "http://www.website.com/software.EXE"; $outputFile = "C:\apps\software.EXE"; if (!(Test-Path -Path $folderPath)) { New-Item -ItemType directory -Path $folderPath }; (New-Object System.Net.WebClient).DownloadFile($url, $outputFile); Start-Process -FilePath $outputFile -ArgumentList "/silent /install"
`

### Install, Windows Updates
#### Search for all updates & opt updates, excluding updates that make Win10 go to Win11
`#!PS
#maxlength=1000000
Set-ExecutionPolicy Bypass -Scope Process -Force; Install-Module -Name PSWindowsUpdate -Force -AllowClobber; Import-Module PSWindowsUpdate; $updateSession = New-Object -ComObject Microsoft.Update.Session; $updateSearcher = $updateSession.CreateUpdateSearcher(); $searchResult = $updateSearcher.Search("IsInstalled=0 or IsHidden=0"); $updatesToInstall = $searchResult.Updates | Where-Object { $_.Title -notmatch "Feature update to Windows 11" }; if ($updatesToInstall.Count -gt 0) { $updateDownloader = $updateSession.CreateUpdateDownloader(); $updateDownloader.Updates = $updatesToInstall; $downloadResult = $updateDownloader.Download(); $updateInstaller = $updateSession.CreateUpdateInstaller(); $updateInstaller.Updates = $updatesToInstall; $installationResult = $updateInstaller.Install(); $updatesToInstall | ForEach-Object { Write-Output "Update: $($_.Title) - Result: $($installationResult.GetUpdateResult($updatesToInstall.IndexOf($_)).ResultCode)" } } else { Write-Output "No updates to install." }
`

### Network - Reset & Reboot
#### Reboots at end, 5-30 second pauses between commands
`ipconfig /release && timeout /t 5 && ipconfig /flushdns && timeout /t 5 && ipconfig /renew && timeout /t 5 && netsh int ip reset && timeout /t 30 && netsh winsock reset && timeout /t 20 && shutdown /f /r /t 00`

### NOT READY FOR USE, Silent Up2Win11 w/ISO
#### Multi-Step - READ ALL
`###NO TPM ISO on SWISS TRANSFER###
https://www.swisstransfer.com/d/4cd2607f-59cb-4a7f-b3aa-8c0e3312cdf4
https://dl-flp56zwc.swisstransfer.com/api/download/4cd2607f-59cb-4a7f-b3aa-8c0e3312cdf4/41b2d505-40fc-48fa-a108-4fa8da9ce77e

###OFFICIAL ISO on SWISS TRANSFER###
https://dl-cg6b4xma.swisstransfer.com/api/download/eda2e886-21f0-46a1-a7da-03d81afc58fb/5322d38d-1bd9-475d-88db-8d4d03157464

###Open POWERSHELL, paste
if (-Not (Test-Path -Path "C:\w11")) { New-Item -Path "C:\w11" -ItemType Directory }; (New-Object System.Net.WebClient).DownloadFile("https://dl-flp56zwc.swisstransfer.com/api/download/4cd2607f-59cb-4a7f-b3aa-8c0e3312cdf4/41b2d505-40fc-48fa-a108-4fa8da9ce77e", "C:\w11\w11notpm.iso")

###Mount ISO, open COMMAND LINE, change X to mounted drive letter, paste, stays windows 10 until reboot
X:\setup.exe /Auto Upgrade /DynamicUpdate Disable /ShowOOBE None /Eula Accept /NoReboot /Quiet`

### NOT READY FOR USE, Silent Up2Win11 w/UpAsst
#### POWERSHELL for TPM2.0 Ready PCs
`###NO TPM ISO on SWISS TRANSFER###
https://www.swisstransfer.com/d/4cd2607f-59cb-4a7f-b3aa-8c0e3312cdf4
https://dl-flp56zwc.swisstransfer.com/api/download/4cd2607f-59cb-4a7f-b3aa-8c0e3312cdf4/41b2d505-40fc-48fa-a108-4fa8da9ce77e

###OFFICIAL ISO on SWISS TRANSFER###
https://dl-cg6b4xma.swisstransfer.com/api/download/eda2e886-21f0-46a1-a7da-03d81afc58fb/5322d38d-1bd9-475d-88db-8d4d03157464

###Open COMMAND LINE, paste
mkdir C:\w11a cd C:\w11a wget -UseBasicParsing https://download.microsoft.com/download/6/8/3/683178b7-baac-4b0d-95be-065a945aadee/Windows11InstallationAssistant.exe -OutFile w11a.exe .\w11a.exe /Auto Upgrade /DynamicUpdate Disable /ShowOOBE None /Eula Accept /NoReboot /Quiet`

### Process, Currently Running
`#maxlength=1000000
tasklist`

### Process, Kill by ID/Name
#### Edit & Use only ProcessID or ProcessName (EX: tskill notepad or tskill 6543)
`tskill ProcessID or ProcessName
`

### Server Time Fix
`net stop w32time
w32tm /config /manualpeerlist:us.pool.ntp.org
net start w32time
w32tm /config /update
w32tm /resync /rediscover`

### Set, Awake on AC Power
`POWERCFG -change -hibernate-timeout-ac 0 && POWERCFG -change -standby-timeout-ac 0 && powercfg /SETACVALUEINDEX SCHEME_CURRENT 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0
`

### Set, Detailed BSOD
`#!PS
if (-not (Test-Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl\DisplayParameters")) { New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisplayParameters" -Value 1 -PropertyType DWORD } else { Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisplayParameters" -Value 1 }; if (-not (Test-Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl\DisableEmoticon")) { New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisableEmoticon" -Value 1 -PropertyType DWORD } else { Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisableEmoticon" -Value 1 }; $DisplayParametersValue = Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisplayParameters"; $DisableEmoticonValue = Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisableEmoticon"; Write-Output "DisplayParameters: $($DisplayParametersValue.DisplayParameters)"; Write-Output "DisableEmoticon: $($DisableEmoticonValue.DisableEmoticon)"`

### Set, Hibernation off
`powercfg -h off`

### Set, RDP DIsable
`reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 1 /f && netsh advfirewall firewall set rule group="remote desktop" new enable=No`

### Set, RDP Enable
`reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f && netsh advfirewall firewall set rule group="remote desktop" new enable=Yes
`




