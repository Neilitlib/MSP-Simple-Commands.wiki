#### Disk, *Del Temp & Empty Recycle
_Run in backstage PS: - Cleans all users temp files, downloads, recycle bin, deletes & disables Dell Backups_

`
Get-WmiObject Win32_UserProfile | Where-Object { -not $_.Special } | ForEach-Object { $p=$_.LocalPath; Write-Host "Cleaning profile: $p"; Remove-Item "$p\AppData\Local\Temp\*" -Recurse -Force -ErrorAction SilentlyContinue -Verbose; Remove-Item "$p\Downloads\*" -Recurse -Force -ErrorAction SilentlyContinue -Verbose; Remove-Item "$p\$Recycle.Bin\*" -Recurse -Force -ErrorAction SilentlyContinue -Verbose; if (Test-Path "$p\AppData\Local\Google\Chrome\User Data\Default\Cache") { Remove-Item "$p\AppData\Local\Google\Chrome\User Data\Default\Cache\*" -Recurse -Force -ErrorAction SilentlyContinue -Verbose }; if (Test-Path "$p\AppData\Local\Microsoft\Edge\User Data\Default\Cache") { Remove-Item "$p\AppData\Local\Microsoft\Edge\User Data\Default\Cache\*" -Recurse -Force -ErrorAction SilentlyContinue -Verbose }; if (Test-Path "$p\AppData\Roaming\Mozilla\Firefox\Profiles") { Get-ChildItem "$p\AppData\Roaming\Mozilla\Firefox\Profiles" -Directory | ForEach-Object { $fc="$($_.FullName)\cache2"; if (Test-Path $fc) { Remove-Item "$fc\*" -Recurse -Force -ErrorAction SilentlyContinue -Verbose } } } }; Write-Host "Cleaning Dell backups..."; Remove-Item 'C:\ProgramData\Dell\SA\Backups\*' -Recurse -Force -ErrorAction SilentlyContinue -Verbose; Write-Host "Removing Dell SARemediation..."; Remove-Item 'C:\ProgramData\Dell\SARemediation' -Recurse -Force -ErrorAction SilentlyContinue -Verbose; Write-Host "Disabling Dell DataSafe Local Backup..."; Set-ItemProperty -Path "HKLM:\SOFTWARE\Dell DataSafe Local Backup" -Name "Enabled" -Value 0
`

#### Disk, *DISM Reset Base
_Run in backstage CMD - CAUTION: removes ability to uninstall updates because it deletes them to free up space._

`
DISM /Online /Cleanup-Image /StartComponentCleanup /ResetBase
`

#### Disk, Free Space (C: & D:)
_How much free space is left on drive C and D_

`#!ps
#timeout=90000
$disk = Get-WmiObject Win32_LogicalDisk -Filter "DeviceID='C:'" | Select-Object Size, FreeSpace
if ($disk) {
$totalGB = [math]::truncate($disk.Size / 1GB)
$freeGB = [math]::truncate($disk.FreeSpace / 1GB)
$percentFree = [math]::truncate(($disk.FreeSpace / $disk.Size) * 100)
Write-Host ("C Drive has {0}GB free / {1}GB total ({2}% free)" -f $freeGB, $totalGB, $percentFree)
}
else { Write-Host "C Drive is absent" }
$disk = Get-WmiObject Win32_LogicalDisk -Filter "DeviceID='D:'" | Select-Object Size, FreeSpace
if ($disk -and $disk.Size) {
$totalGB = [math]::truncate($disk.Size / 1GB)
$freeGB = [math]::truncate($disk.FreeSpace)
$percentFree = [math]::truncate(($disk.FreeSpace / $disk.Size) * 100)
Write-Host ("D Drive has {0}GB free / {1}GB total ({2}% free)" -f $freeGB, $totalGB, $percentFree)
}
else { Write-Host "D Drive is absent" }`

#### Fix, Clear Edge/Chrome Cache
_Kills chrome and edge, and clears browser cache only._

`
#!PS
Get-Process chrome,msedge,msedgewebview2 -ErrorAction SilentlyContinue | Stop-Process -Force -ErrorAction SilentlyContinue; $excl=@('Public','Default','Default User','All Users','WDAGUtilityAccount'); $targets=@('Cache','Code Cache','GPUCache','Network\Cache','Service Worker\CacheStorage','Service Worker\Database'); Get-CimInstance Win32_UserProfile | ? { $_.Loaded -and $_.LocalPath -match '^C:\\Users\\' -and ($_.LocalPath.Split('\')[-1] -notin $excl) } | % { $u=$_.LocalPath; @('Google\Chrome','Microsoft\Edge') | % { $ud=Join-Path $u ("AppData\Local\{0}\User Data" -f $_); if (Test-Path $ud) { Get-ChildItem $ud -Directory -ErrorAction SilentlyContinue | % { $pf=$_.FullName; $targets | % { $p=Join-Path $pf $_; if (Test-Path $p) { Remove-Item $p -Recurse -Force -ErrorAction SilentlyContinue } } } } } }
`


#### Fix, Delete HELP! Contact Info
_Because users can't type their own email or number correctly sometimes. They'll be re-prompted._

`
#!PS
Remove-Item -path "c:\users\*\Appdata\roaming\tier2tickets\*" -force –recurse
`

#### Fix, Domain Trust
_Run in BACKSTAGE, replace Domain\AdminUser, for PC on domain network, prompted for password in popup-commandlet._

`
Test-ComputerSecureChannel -Repair -Credential DOMAIN\AdminUser
`

#### Fix, Reset Network (Req Reboot)
_Manually Reboot PC at end, 5-30 second pauses between commands_

`
ipconfig /all && timeout /t 5 && ipconfig /release && timeout /t 5 && ipconfig /flushdns && timeout /t 5 && ipconfig /renew && timeout /t 5 && netsh int ip reset && timeout /t 30 && netsh winsock reset && timeout 20
`

#### Fix, Reset Print Jobs & Spooler
_Stops the spooler service, cleares queued print jobs, restarts the spooler service._

`
#!PS
Stop-Service -Name Spooler -Force
Remove-Item -Path "$env:SystemRoot\System32\spool\PRINTERS\*" -Recurse -Force
Start-Service -Name Spooler
`

#### Fix, Server Time (Servers Only)
_Set and fix server time (NOT FOR COMPUTERS, JUST SERVERS)_

`
net stop w32time
w32tm /config /manualpeerlist:"us.pool.ntp.org" /syncfromflags:manual /update
net start w32time
w32tm /config /update
w32tm /resync /rediscover
`

#### Fix, Uninstall OneLaunch & WaveBrowser
_Detects and Uninstalls OneLaunch & WaveBrowser_

`
#!PS
$ErrorActionPreference='SilentlyContinue'; $perUser=@('AppData\Local\OneLaunch','AppData\Roaming\OneLaunch','AppData\Local\Programs\OneLaunch','AppData\Roaming\Microsoft\Windows\Start Menu\Programs\OneLaunch','Desktop\OneLaunch.lnk','AppData\Local\WaveBrowser','AppData\Roaming\WaveBrowser','AppData\Local\Programs\WaveBrowser','AppData\Roaming\Microsoft\Windows\Start Menu\Programs\WaveBrowser','Desktop\WaveBrowser.lnk','Desktop\Wave Browser.lnk'); $common=@('C:\Program Files\OneLaunch','C:\Program Files (x86)\OneLaunch','C:\ProgramData\Microsoft\Windows\Start Menu\Programs\OneLaunch','C:\ProgramData\OneLaunch','C:\Program Files\WaveBrowser','C:\Program Files (x86)\WaveBrowser','C:\ProgramData\Microsoft\Windows\Start Menu\Programs\WaveBrowser','C:\ProgramData\WaveBrowser'); $proc=@('OneLaunch','WaveBrowser','Wave'); function Find-Targets { $hits=@(); Get-ChildItem 'C:\Users' -Directory | ? { $_.Name -notin 'Public','Default','Default User','All Users' } | % { $u=$_.FullName; $perUser | % { $p=Join-Path $u $_; if (Test-Path $p) { $hits+=$p } } }; $common | % { if (Test-Path $_) { $hits+=$_} }; $hits | % { "FOUND: $_" }; return $hits }; Write-Host '--- Pre-check: Looking for OneLaunch/WaveBrowser artifacts ---'; $pre=Find-Targets; if(-not $pre -or $pre.Count -eq 0){ Write-Host 'No artifacts found in pre-check.' }; Write-Host '--- Action: Killing processes and removing folders ---'; $proc | % { Get-Process $_-ErrorAction SilentlyContinue | % { Stop-Process -Id $_.Id -Force -ErrorAction SilentlyContinue } }; Get-ChildItem 'C:\Users' -Directory | ? { $_.Name -notin 'Public','Default','Default User','All Users' } | % { $u=$_.FullName; $perUser | % { $p=Join-Path $u $_; if (Test-Path $p) { Get-ChildItem $p -Recurse -Force -ErrorAction SilentlyContinue | % { try { $_.Attributes='Normal' } catch {} }; Remove-Item $p -Recurse -Force -ErrorAction SilentlyContinue } } }; $common | % { if (Test-Path $_) { Get-ChildItem $_-Recurse -Force -ErrorAction SilentlyContinue | % { try { $_.Attributes='Normal' } catch {} }; Remove-Item $_-Recurse -Force -ErrorAction SilentlyContinue } }; Write-Host '--- Post-check: Verifying cleanup ---'; $post=Find-Targets; if(-not $post -or $post.Count -eq 0){ Write-Host 'CLEAN: No OneLaunch/WaveBrowser artifacts found.' } else { Write-Host 'REMAINING artifacts:'; $post | % { "FOUND: $_" } }
`

#### Install, Download & Install EXE
_Change $url to actual URL of the download. Change $outputFile to properly named file for the software._

`
$folderPath = "C:\apps"; $url = "http://www.website.com/software.EXE"; $outputFile = "C:\apps\software.EXE"; if (!(Test-Path -Path $folderPath)) { New-Item -ItemType directory -Path $folderPath }; (New-Object System.Net.WebClient).DownloadFile($url, $outputFile); Start-Process -FilePath $outputFile -ArgumentList "/silent /install"
`

#### Install, Netbird VPN
_Installs silently, returns success/fail_

`
#!PS
if(-not(Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*','HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue|?{$_.DisplayName -like 'NetBird*'})){try{$p="$env:TEMP\netbird.msi";[Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12;(New-Object Net.WebClient).DownloadFile('https://pkgs.netbird.io/windows/msi/x64',$p);if((Get-AuthenticodeSignature $p).Status -ne 'Valid'){Write-Output 'Signature validation failed';exit 1};$r=(Start-Process msiexec.exe -ArgumentList "/i `"$p`" /qn /norestart" -Wait -PassThru).ExitCode;Remove-Item $p -Force -ErrorAction SilentlyContinue;if($r -eq 0){Write-Output 'NetBird installed successfully';exit 0}else{Write-Output "NetBird install failed with exit code $r";exit $r}}catch{Write-Output "Installation error: $_";exit 1}}else{Write-Output 'NetBird already installed';exit 0}
`

#### Install, Webview2
_Run in backstage powershell_

`
#!PS
$u="https://go.microsoft.com/fwlink/p/?LinkId=2124703";$f="$env:TEMP\WebView2Setup.exe";$r=[ordered]@{Installed=$false;Version=$null;ExitCode=$null;Source=$null;Error=$null};try{Invoke-WebRequest $u -OutFile $f;$p=Start-Process $f -ArgumentList "/silent /install" -Wait -PassThru;$r.ExitCode=$p.ExitCode;if($p.ExitCode -ne 0){throw "Installer exit code $($p.ExitCode)"}$keys=@('HKLM:\SOFTWARE\Microsoft\EdgeUpdate\Clients\*','HKLM:\SOFTWARE\WOW6432Node\Microsoft\EdgeUpdate\Clients\*','HKCU:\SOFTWARE\Microsoft\EdgeUpdate\Clients\*');foreach($k in $keys){try{$w=Get-ItemProperty $k -EA Stop|? Name -like '*WebView2*';if($w){$r.Installed=$true;$r.Version=$w.Version;$r.Source=$k;break}}catch{}}if(-not $r.Installed -and (Test-Path "$env:ProgramFiles(x86)\Microsoft\EdgeWebView")){$r.Installed=$true;$r.Version=(Get-ChildItem "$env:ProgramFiles(x86)\Microsoft\EdgeWebView" -Directory|Sort Name -Descending|Select -First 1).Name;$r.Source='FileSystem'}if(-not $r.Installed){throw "WebView2 installed but not yet registered"}}catch{$r.Error=$_.Exception.Message}[PSCustomObject]$r
`

#### Install, Windows Updates
_Search for all updates & opt updates, excluding updates that make Win10 go to Win11_

`
Set-ExecutionPolicy Bypass -Scope Process -Force; if (-not (Get-Module -ListAvailable -Name PSWindowsUpdate)) { Install-Module -Name PSWindowsUpdate -Force -AllowClobber }; Import-Module PSWindowsUpdate; $s=New-Object -ComObject Microsoft.Update.Session; $searcher=$s.CreateUpdateSearcher(); $r=$searcher.Search("IsInstalled=0 and IsHidden=0"); $u=$r.Updates|Where-Object{ $_.Title -notmatch "Feature update to Windows 11"}; if($u.Count -gt 0){try{$d=$s.CreateUpdateDownloader();$d.Updates=$u;$dr=$d.Download();if($dr -and $dr.ResultCode -eq 2){$i=$s.CreateUpdateInstaller();$i.Updates=$u;$ir=$i.Install();if($ir){for($x=0;$x -lt $u.Count;$x++){Write-Host "Update: $($u.Item($x).Title) - Result: $($ir.GetUpdateResult($x).ResultCode)"}}else{Write-Host "Install failed"}}else{Write-Host "Download failed: $($dr.ResultCode)"}}catch{Write-Host "Error: $($_.Exception.Message)"}}else{Write-Host "No updates to install."}
`

#### Process, Currently Running
_Lists all currently runnning processes_

`
#maxlength=1000000
tasklist
`

#### Process, Kill by ID/Name
_Edit & Use only ProcessID or ProcessName (EX: tskill notepad or tskill 6543)_

`
taskkill /PID 1234
`

#### Set, Awake on AC Power
_Ensures PC does not sleep while charging/plugged in_

`
POWERCFG -change -hibernate-timeout-ac 0 && POWERCFG -change -standby-timeout-ac 0 && powercfg /SETACVALUEINDEX SCHEME_CURRENT 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0
`

#### Set, Detailed BSOD
_Provides detailed Blue Screen Of Death information, useful for lab observation_

`
#!PS
if (-not (Test-Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl\DisplayParameters")) { New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisplayParameters" -Value 1 -PropertyType DWORD } else { Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisplayParameters" -Value 1 }; if (-not (Test-Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl\DisableEmoticon")) { New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisableEmoticon" -Value 1 -PropertyType DWORD } else { Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisableEmoticon" -Value 1 }; $DisplayParametersValue = Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisplayParameters"; $DisableEmoticonValue = Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisableEmoticon"; Write-Output "DisplayParameters: $($DisplayParametersValue.DisplayParameters)"; Write-Output "DisableEmoticon: $($DisableEmoticonValue.DisableEmoticon)"
`

#### Set, Hibernation off 
_Turn Off Hibernate feature and Delete Hibernation file_

`
powercfg -h off
`

#### Set, Performance Mode
_Boost PC Performance, default off for all slideshows/animations/transparency/fade effects_

`
#!PS
$apply={param($root)foreach($p in @("$root\Software\Microsoft\Windows\CurrentVersion\Explorer\Wallpapers","$root\Software\Microsoft\Windows\CurrentVersion\Lock Screen","$root\Control Panel\Desktop","$root\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize","$root\Software\Microsoft\Windows\CurrentVersion\Explorer\VisualEffects")){if(-not(Test-Path $p)){New-Item -Path $p -Force|Out-Null}};New-ItemProperty -Path "$root\Software\Microsoft\Windows\CurrentVersion\Explorer\Wallpapers" -Name BackgroundType -PropertyType DWord -Value 0 -Force|Out-Null;New-ItemProperty -Path "$root\Software\Microsoft\Windows\CurrentVersion\Lock Screen" -Name SlideshowEnabled -PropertyType DWord -Value 0 -Force|Out-Null;New-ItemProperty -Path "$root\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize" -Name EnableTransparency -PropertyType DWord -Value 0 -Force|Out-Null;New-ItemProperty -Path "$root\Software\Microsoft\Windows\CurrentVersion\Explorer\VisualEffects" -Name VisualFXSetting -PropertyType DWord -Value 2 -Force|Out-Null;New-ItemProperty -Path "$root\Control Panel\Desktop" -Name UserPreferencesMask -PropertyType Binary -Value ([byte[]](0x90,0x12,0x01,0x80,0x10,0x00,0x00,0x00)) -Force|Out-Null;New-ItemProperty -Path "$root\Control Panel\Desktop" -Name MenuShowDelay -PropertyType String -Value "0" -Force|Out-Null;New-ItemProperty -Path "$root\Control Panel\Desktop" -Name MinAnimate -PropertyType String -Value "0" -Force|Out-Null};reg delete "HKLM\SOFTWARE\Policies\Microsoft\Windows\Control Panel\Desktop" /v NoSlideshow /f >$null 2>&1;reg delete "HKLM\SOFTWARE\Policies\Microsoft\Windows\Personalization" /v NoLockScreenSlideshow /f >$null 2>&1;&$apply 'HKCU:';gci Registry::HKEY_USERS|?{$_.Name -match 'S-1-5-21' -and $_.Name -notlike '*_Classes'}|%{&$apply "Registry::$($_.Name)"};$h='C:\Users\Default\NTUSER.DAT';if(Test-Path $h){reg load HKU\DefaultUserTemp $h >$null 2>&1;&$apply 'Registry::HKEY_USERS\DefaultUserTemp';reg unload HKU\DefaultUserTemp >$null 2>&1;Write-Output '[Default User Updated]'};reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v PromptOnSecureDesktop /t REG_DWORD /d 0 /f >$null 2>&1;reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v AutoRestartShell /t REG_DWORD /d 1 /f >$null 2>&1;reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI" /v AnimationEnabled /t REG_DWORD /d 0 /f >$null 2>&1;reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\System" /v DisableAcrylicBackgroundOnLogon /t REG_DWORD /d 1 /f >$null 2>&1;$ex=Get-Process explorer -ErrorAction SilentlyContinue;if($ex){$ex|Stop-Process -Force;Start-Process explorer.exe;Write-Output '[Explorer Restarted]'};Write-Output '[All Tweaks Applied Successfully]'```
`

#### Set, RDP Disable
_Disables RDP on PC, restart the PC after running_

`
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 1 /f && netsh advfirewall firewall set rule group="remote desktop" new enable=No
`

#### Set, RDP Enable
_Enables RDP on PC, restart the PC after running_

`
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f && netsh advfirewall firewall set rule group="remote desktop" new enable=Yes
`

#### Set, Screens - Multiple
_Extends desktop to other screens, opens Display Settings, shows user message to drag screens if needed._

> #!PS
$u=(Get-CimInstance Win32_ComputerSystem).UserName; schtasks /Create /TN "DisplaySwitchTemp" /SC ONCE /ST 23:59 /TR "DisplaySwitch.exe /extend" /RU "$u" /F; schtasks /Run /TN "DisplaySwitchTemp"; schtasks /Delete /TN "DisplaySwitchTemp" /F; start ms-settings:display; msg * "⚠ Display Layout May Need Adjustment ⚠
>
>If your monitors are not arranged correctly, drag the numbered monitor boxes to match their physical positions, then click Apply."


#### Set, Screens - Primary Only
_Use only primary display, doesn't change layout, helps us avoid screen juggling during support_
>#!PS
>$SessionUser = (Get-CimInstance Win32_ComputerSystem).UserName
>
>schtasks /Create /TN "DisplaySwitchTemp" /SC ONCE /ST 23:59 /TR "DisplaySwitch.exe /internal" /RU "$SessionUser" /F
>schtasks /Run /TN "DisplaySwitchTemp"
>schtasks /Delete /TN "DisplaySwitchTemp" /F


#### Set, User Informed Reboot
_Informs user on-screen of reboot in 10 minutes WITH additional on-screen reminders at the 5, 2, 1 minute marks._

> #!PS
> shutdown /r /t 600 /c "Your computer will restart in 10 minutes. Please save your work. You may restart sooner if you prefer."
> Start-Sleep -Seconds 300
> msg * "Reminder: Your computer will restart in 5 minutes. You may restart sooner if you prefer."
> Start-Sleep -Seconds 180
> msg * "Reminder: Your computer will restart in 2 minutes. You may restart sooner if you prefer."
> Start-Sleep -Seconds 60
> msg * "Reminder: Your computer will restart in 1 minute."


#### Status, DISM/SFC Live Details
_Run In BACKSTAGE Powershell, Live view, useful for monitoring DISM and SFC progress and stalls_

`
Get-Content C:\Windows\Logs\CBS\CBS.log -tail 10 -wait
`

#### Status, Info - Hardware
_Serial,HostName,User,Win Ver,TPM Ver,Free Space,Drive Size,Drive Type,NVMe,Total RAM,Num of RAM Sticks,RAM Part Numbers_

`
#!ps
#timeout=90000
$serialNumber=(Get-WmiObject Win32_BIOS).SerialNumber;$hostname=(Get-WmiObject Win32_ComputerSystem).Name;$cpu=Get-WmiObject Win32_Processor;$cpuManufacturer=$cpu.Manufacturer;$cpuName=$cpu.Name.Trim();$coreCount=($cpu|Measure-Object NumberOfCores -Sum).Sum;$threadCount=($cpu|Measure-Object NumberOfLogicalProcessors -Sum).Sum;$cpuSpeedGHz=[math]::Round(($cpu.MaxClockSpeed/1000),2);$loggedOnUser=(Get-WmiObject Win32_ComputerSystem).UserName;$totalRAM=[math]::ceiling((Get-WmiObject Win32_ComputerSystem).TotalPhysicalMemory/1GB);$totalRAM=([math]::ceiling($totalRAM/4)*4);$disk=Get-WmiObject Win32_LogicalDisk -Filter "DeviceID='C:'"|Select-Object Size,FreeSpace;$totalDriveSpace=[math]::truncate($disk.Size/1GB);$freeDriveSpace=[math]::truncate($disk.FreeSpace/1GB);$tpm=Get-Tpm;if($tpm.TpmPresent){if($tpm.TpmReady){$tpmVersion="2.0"}else{$tpmVersion="Not Ready"}}else{$tpmVersion="No TPM"};$os=Get-WmiObject Win32_OperatingSystem;$windowsVersion=$os.Caption;$windowsVersion=$windowsVersion -replace 'Microsoft ','';$physicalDisk=Get-PhysicalDisk;$mediaType=$physicalDisk.MediaType;$isNVMe=if($physicalDisk.Model -like "*NVMe*"){"NVMe"}else{"Non-NVMe"};$memoryModules=Get-WmiObject Win32_PhysicalMemory;$numModules=$memoryModules.Count;$partNumbers=$memoryModules | ForEach-Object {$_.PartNumber.Trim()};$partNumbersString=$partNumbers -join ",";Write-Host "Serial: $serialNumber`nHost: $hostname`nCPU: $cpuManufacturer $cpuName`nCores: $coreCount`nThreads: $threadCount`nSpeed: $cpuSpeedGHz GHz`nUser: $loggedOnUser`nOS: $windowsVersion`nTPM: $tpmVersion`nFree Space: $freeDriveSpace GB`nDisk Size: $totalDriveSpace GB`nStorage: $mediaType $isNVMe`nRAM: $totalRAM GB`nMemory Sticks: $numModules`nPart Numbers: $partNumbersString"
`

#### Status, Info - Software
_Name,Version,Location_

`
#!PS
#maxlength=1000000
Get-WmiObject -Class Win32_Product | Select-Object Name, Version, InstallLocation | Sort-Object Name | Format-Table -wrap
`

#### Status, Info - Updates
_Uptime,Feature,Activation,Pending,Updates_

`
#!PS
$os=Get-CimInstance Win32_OperatingSystem;$uptime=(New-TimeSpan -Start $os.LastBootUpTime -End (Get-Date)).Days;$featureVersion=(Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion").DisplayVersion;$activation=(Get-CimInstance SoftwareLicensingProduct | Where-Object { $_.PartialProductKey -and $_.LicenseStatus -eq 1 }).LicenseStatus;if($activation -eq 1){$activationState="Activated"}else{$activationState="Not Activated"};$pendingUpdates=(New-Object -ComObject Microsoft.Update.Session).CreateUpdateSearcher().Search("IsInstalled=0 and Type='Software'").Updates;$pendingCount=$pendingUpdates.Count;$pendingList=($pendingUpdates | ForEach-Object { $_.Title }) -join ";";$lastUpdates=Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10;$formattedUpdates=($lastUpdates | ForEach-Object { "$($_.HotFixID) - $($_.Description)" }) -join ";";Write-Host "Uptime $uptime Days,Feature Version $featureVersion,Activation $activationState,Pending Updates ($pendingCount) $pendingList,Last 10 Updates: $formattedUpdates"
`

#### Status, Scheduled Tasks (Non-Microsoft)
_Displays scheduled tasks not authored by Microsoft_

`
#!PS
#maxlength=1000000
Get-ScheduledTask | Where-Object { $_.Principal.UserId -notmatch "^(SYSTEM|LOCAL SERVICE|NETWORK SERVICE)$" -and $_.Author -notmatch "Microsoft" } | Select-Object TaskName, Principal, @{Name="StartTime";Expression={(Get-ScheduledTaskInfo -TaskName $_.TaskName).NextRunTime}} | Format-Table -AutoSize
`

#### Status, TPM Info
_Displays TPM information with output_

`
#!PS
#timeout=90000
$tpm = Get-Tpm; if ($tpm.TpmPresent) { if ($tpm.TpmReady) { $version = $tpm.ManufacturerVersionFull20; if ($version -ge "2.0") { Write-Output "TPM 2.0 or higher is present and ready." } else { Write-Output "TPM is present but not version 2.0 or higher." } } else { Write-Output "TPM is present but not ready." } } else { Write-Output "No TPM found." }
`

#### Status, WaveBrowser/OneLaunch
_TAKES A WHILE - Detects *indicators* of WaveBrowser or OneLaunch software_

`
#!PS
#timeout=90000
$p='OneLaunch|One Launch|WaveBrowser|Wave Browser'; $r=@((Get-ChildItem C:\Users -Directory|?{$_.Name -notin 'Public','Default','Default User','All Users','WDAGUtilityAccount'}|%{Join-Path $_.FullName 'AppData'})+'C:\ProgramData')|?{Test-Path $_}|%{Get-ChildItem $_-Recurse -Force -ErrorAction SilentlyContinue}|?{$_.FullName -notlike 'C:\ProgramData\DattoAV\Endpoint Protection SDK\common\*' -and $_.Name -match $p}|Select @{N='Type';E={if($_.PSIsContainer){'Folder'}else{'File'}}},FullName; if($r){$r|Format-Table -AutoSize -Wrap}else{'No matches found'}
`

#### Tool - Ultimate Windows Utility
_Run in PowerShell during Remote Session - Debloat and Win Feature Managment tool_

`
iwr -useb https://christitus.com/win | iex
`

#### U-AD, *Bulk AD Pw Reset
_Multi-Step - Most commonly used for ZenMed - Changes the password for all users in a specific folder (OU)_


`
#POWERSHELL
#USE IN BACKSTAGE OR REMOTE DESKTOP
#MULTIPLE STEPS
#Each step, you copy and paste, and hit enter
#Sets a STATIC PW, does NOT PROMPT to change on login

# Step 1: Import AD module
Import-Module ActiveDirectory

# Step 2: List all Organizational Units - Names (left), OU Paths (right)
Get-ADOrganizationalUnit -Filter * | Select Name, DistinguishedName

# Step 3: Set target OU path - used zenmed as an example
$OUPath = "OU=ZenMed,OU=Users,OU=MyBusiness,DC=MUCC,DC=Local"

# Step 4: Show users in target OU - mostly for confirmation
Get-ADUser -Filter * -SearchBase $OUPath | Select SamAccountName, Name

# Step 5: Define new password
$NewPassword = ConvertTo-SecureString "nEWpASSWORD" -AsPlainText -Force

# Step 6: Reset passwords for all users in OU
Get-ADUser -Filter * -SearchBase $OUPath | ForEach-Object { Set-ADAccountPassword -Identity $_-NewPassword $NewPassword -Reset; Set-ADUser -Identity $_-ChangePasswordAtLogon $false; Write-Host "Password reset for $($_.SamAccountName)" }
`

#### U-AD, Disable
_Replace 'USERnameHERE' - disables active directory user account so nobody can login to it_

`
#!PS
$userID = "USERnameHERE"; Disable-ADAccount -Identity $userID; $user = Get-ADUser -Identity $userID -Properties Enabled; if ($user.Enabled -eq $false) { Write-Host "SUCCESS. $userID disabled." } else { Write-Host "FAILED. $userID still enabled." }
`

#### U-AD, List All
_Alphabetical list by Last name (Columns: Last | First | User)_

`
#!PS
#maxlength=1000000
Get-ADUser -Filter * -Properties GivenName, Surname, SamAccountName | Select-Object @{Name='Surname';Expression={$_.Surname}}, @{Name='GivenName';Expression={$_.GivenName}}, SamAccountName | Sort-Object Surname, GivenName
`

#### U-AD, PW Expiration True/False
_Replace USERNAME, set to $true if you want it to expire_

`
#!PS
Import-Module ActiveDirectory; Start-Sleep -Seconds 2; Set-ADUser -Identity "USERNAME" -PasswordNeverExpires $false
`

#### U-AD, Reset PW w/Perm (CAUTION)
_Replace 'USER' and 'PassWORD' - Whatever password you set will be their password, no prompt to change_

`
#!PS
$username = "USER"; $newPassword = "PassWORD"; Set-ADAccountPassword -Identity $username -NewPassword (ConvertTo-SecureString -AsPlainText $newPassword -Force) -Reset; Set-ADUser -Identity $username -ChangePasswordAtLogon $false
`

#### U-AD, Reset PW w/Temp
_Replace 'USER' and 'PassWORD' - User forced to change PW on 1st login_

`
#!PS
$username = "USER"; $newPassword = "PassWORD"; Set-ADAccountPassword -Identity $username -NewPassword (ConvertTo-SecureString -AsPlainText $newPassword -Force) -Reset; Set-ADUser -Identity $username -ChangePasswordAtLogon $true
`

#### U-AD, Unlock
_Replace 'USERnameHERE' - unlocks active directory user account_

`
#!PS
$userIdentity = "USERnameHERE"; Unlock-ADAccount -Identity $userIdentity; $user = Get-ADUser -Identity $userIdentity -Properties LockedOut; if ($user.LockedOut -eq $false) { Write-Host "SUCCESS. $userIdentity unlocked." } else { Write-Host "FAILED. $userIdentity still locked." }
`

#### U-Local, Create Admin
_Substitute BOTH mentions of 'USER' and substitute P@$$W0RD - creates local admin user_

`
net user USER POSSWARD /add && net localgroup administrators /add USER
`

#### U-Local, Disable
_Replace USER - disables local user account so nobody can login to it_

`
net user USER /active:NO
`

#### U-Local, Set PW Never Expire
_Change "USER" - commonly for local admin passwords given to CEO's_

`
#!PS
Set-LocalUser -Name "USER" -PasswordNeverExpires $true
`

#### U-Local, Unlock
_Replace USER - unlocks local user account_

`
net user USER /active:YES
`