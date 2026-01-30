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
* Open POWERSHELL, paste
`if (-Not (Test-Path -Path "C:\w11")) { New-Item -Path "C:\w11" -ItemType Directory }; (New-Object System.Net.WebClient).DownloadFile("https://URL-OF-THE-ISO.ISO", "C:\w11\w11notpm.iso")`

* mount ISO, open COMMAND LINE, change X to mounted drive letter, paste, stays windows 10 until reboot
`X:\setup.exe /Auto Upgrade /DynamicUpdate Disable /ShowOOBE None /Eula Accept /NoReboot /Quiet`

### NOT READY FOR USE, Silent Up2Win11 w/UpAsst
#### POWERSHELL for TPM2.0 Ready PCs
* Open COMMAND LINE, paste
`mkdir C:\w11a cd C:\w11a wget -UseBasicParsing https://download.microsoft.com/download/6/8/3/683178b7-baac-4b0d-95be-065a945aadee/Windows11InstallationAssistant.exe -OutFile w11a.exe .\w11a.exe /Auto Upgrade /DynamicUpdate Disable /ShowOOBE None /Eula Accept /NoReboot /Quiet`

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

### Status, DISM/SFC Live Details
#### ***Run In BACKSTAGE*** Live view, useful for monitoring DISM and SFC progress and stalls
`Get-Content C:\Windows\Logs\CBS\CBS.log -tail 10 -wait`

### Status, Machine Info
#### Serial,HostName,User,Win Ver,TPM Ver,Free Space,Drive Size,Drive Type,NVMe,Total RAM,Num of RAM Sticks,RAM Part Numbers
`#!ps
#timeout=90000
$serialNumber=(Get-WmiObject Win32_BIOS).SerialNumber;$hostname=(Get-WmiObject Win32_ComputerSystem).Name;$loggedOnUser=(Get-WmiObject Win32_ComputerSystem).UserName;$totalRAM=[math]::ceiling((Get-WmiObject Win32_ComputerSystem).TotalPhysicalMemory/1GB);$totalRAM=([math]::ceiling($totalRAM/4)*4);$disk=Get-WmiObject Win32_LogicalDisk -Filter "DeviceID='C:'"|Select-Object Size,FreeSpace;$totalDriveSpace=[math]::truncate($disk.Size/1GB);$freeDriveSpace=[math]::truncate($disk.FreeSpace/1GB);$tpm=Get-Tpm;if($tpm.TpmPresent){if($tpm.TpmReady){$tpmVersion="2.0"}else{$tpmVersion="Not Ready"}}else{$tpmVersion="No TPM"};$os=Get-WmiObject Win32_OperatingSystem;$windowsVersion=$os.Caption;$windowsVersion=$windowsVersion -replace 'Microsoft ','';$physicalDisk=Get-PhysicalDisk;$mediaType=$physicalDisk.MediaType;$isNVMe=if($physicalDisk.Model -like "*NVMe*"){"NVMe"}else{"Non-NVMe"};$memoryModules=Get-WmiObject Win32_PhysicalMemory;$numModules=$memoryModules.Count;$partNumbers=$memoryModules | ForEach-Object {$_.PartNumber.Trim()};$partNumbersString=$partNumbers -join ",";Write-Host "$serialNumber,$hostname,$loggedOnUser,$windowsVersion,TPM $tpmVersion,$freeDriveSpace GB Free,$totalDriveSpace GB,$mediaType,$isNVMe,RAM $totalRAM GB,$numModules Sticks,$partNumbersString"`

### Status, Scheduled Tasks
`#!PS
#maxlength=1000000
Get-ScheduledTask | Where-Object { $_.Principal.UserId -notmatch "^(SYSTEM|LOCAL SERVICE|NETWORK SERVICE)$" -and $_.Author -notmatch "Microsoft" } | Select-Object TaskName, Principal, @{Name="StartTime";Expression={(Get-ScheduledTaskInfo -TaskName $_.TaskName).NextRunTime}} | Format-Table -AutoSize
`

### Status, Software Installed
`#!PS
#maxlength=1000000
Get-WmiObject -Class Win32_Product | Select-Object Name, Version, InstallLocation | Sort-Object Name | Format-Table -wrap`

### Status, TPM Info
`#!PS
#timeout=90000
$tpm = Get-Tpm; if ($tpm.TpmPresent) { if ($tpm.TpmReady) { $version = $tpm.ManufacturerVersionFull20; if ($version -ge "2.0") { Write-Output "TPM 2.0 or higher is present and ready." } else { Write-Output "TPM is present but not version 2.0 or higher." } } else { Write-Output "TPM is present but not ready." } } else { Write-Output "No TPM found." }`


### Tool - Ultimate Windows Utility
`iwr -useb https://christitus.com/win | iex`

### U-AD, Disable
#### Replace 'USERnameHERE' - disables active directory user account so nobody can login to it
`#!PS
$userID = "USERnameHERE"; Disable-ADAccount -Identity $userID; $user = Get-ADUser -Identity $userID -Properties Enabled; if ($user.Enabled -eq $false) { Write-Host "SUCCESS. $userID disabled." } else { Write-Host "FAILED. $userID still enabled." }`

### U-AD, List All
#### Alphabetical list by Last name (Columns: Last | First | User)
`#!PS
#maxlength=1000000
Get-ADUser -Filter * -Properties GivenName, Surname, SamAccountName | Select-Object @{Name='Surname';Expression={$_.Surname}}, @{Name='GivenName';Expression={$_.GivenName}}, SamAccountName | Sort-Object Surname, GivenName`

### U-AD, List Locked
`#!PS
Search-ADAccount -LockedOut | Select-Object -Property SamAccountName`

### U-AD, PW Expiration True/False
#### Set to $true if you want it to expire
`#!PS
Import-Module ActiveDirectory; Start-Sleep -Seconds 2; Set-ADUser -Identity "USERNAME" -PasswordNeverExpires $false
`
### U-AD, Reset w/Temp PW
#### Replace 'USER' and 'PassWORD' - User forced to change PW on 1st login
`#!PS
$username = "USER"; $newPassword = "PassWORD"; Set-ADAccountPassword -Identity $username -NewPassword (ConvertTo-SecureString -AsPlainText $newPassword -Force) -Reset; Set-ADUser -Identity $username -ChangePasswordAtLogon $true
`

### U-AD, Unlock
#### Replace 'USERnameHERE' - unlocks active directory user account
`#!PS
$userIdentity = "USERnameHERE"; Unlock-ADAccount -Identity $userIdentity; $user = Get-ADUser -Identity $userIdentity -Properties LockedOut; if ($user.LockedOut -eq $false) { Write-Host "SUCCESS. $userIdentity unlocked." } else { Write-Host "FAILED. $userIdentity still locked." }
`

### U-Local, Create Admin
#### Substitute x2 USER and substitute P@$$W0RD - creates local admin user
`net user USER POSSWARD /add && net localgroup administrators /add USER`

### U-Local, Create UAC Admin
#### PW Never Expires, Can't logon to machines, Replace POSSWARD and change username if desired.
`#!PS
$ErrorActionPreference='Stop'; $user="USERnameHERE"; $pass="pASSword"; try { net user "$user" $pass /add; if($LASTEXITCODE){throw "net user failed with code $LASTEXITCODE"}; Write-Host "User created" } catch { Write-Host "User creation failed: $_"; exit 1 }; try { net localgroup administrators "$user" /add; if($LASTEXITCODE){throw "net localgroup failed with code $LASTEXITCODE"}; Write-Host "Added to Administrators" } catch { Write-Host "Group add failed: $_"; exit 1 }; try { Set-LocalUser -Name $user -PasswordNeverExpires $true; Write-Host "Password set to never expire" } catch { Write-Host "Password policy failed: $_"; exit 1 }; try { $sid=(New-Object System.Security.Principal.NTAccount($user)).Translate([System.Security.Principal.SecurityIdentifier]).Value; $cfg='C:\secpol.cfg'; secedit /export /cfg $cfg; if($LASTEXITCODE){throw "secedit export failed with code $LASTEXITCODE"}; $t=Get-Content $cfg -Raw; function MergeRight($text,$key,[string[]]$add,[string[]]$remove){ $m=[regex]::Match($text,"(?m)^\s*$key\s*=\s*(.*)$"); if($m.Success){ $vals=($m.Groups[1].Value -split ',') | ForEach-Object { $_.Trim() } | Where-Object { $_ -ne '' }; if($remove){ $vals = $vals | Where-Object { $remove -notcontains $_ } }; if($add){ foreach($a in $add){ if($vals -notcontains $a){ $vals += $a } } }; $newline="$key = " + (($vals | Where-Object { $_ -ne '' }) -join ', '); $text=[regex]::Replace($text,"(?m)^\s*$key\s*=.*$",$newline) } else { if($add -and $add.Count -gt 0){ $text += "`r`n$key = " + (($add | Where-Object { $_ -ne '' }) -join ', ') + "`r`n" } }; return $text }; $star="*"+$sid; $t = MergeRight $t 'SeInteractiveLogonRight' @() @($star); $t = MergeRight $t 'SeDenyInteractiveLogonRight' @($star) @(); $t = MergeRight $t 'SeDenyRemoteInteractiveLogonRight' @($star) @(); $t = MergeRight $t 'SeDenyNetworkLogonRight' @($star) @(); Set-Content -Path $cfg -Value $t -Encoding Unicode; secedit /configure /db C:\Windows\Security\Local.sdb /cfg $cfg /areas USER_RIGHTS; if($LASTEXITCODE){throw "secedit configure failed with code $LASTEXITCODE"}; Write-Host "Policy updated" } catch { Write-Host "Policy update failed: $_"; exit 1 }`

### U-Local, Disable
#### Replace USER - disables local user account so nobody can login to it
`net user USER /active:NO`

### U-Local, Set PW Never Expire
#### Change "USER" - commonly for local admin passwords given to CEO's
`#!PS
Set-LocalUser -Name "USER" -PasswordNeverExpires $true
`

### U-Local, Unlock
#### Replace USER - unlocks local user account
`net user USER /active:YES`

