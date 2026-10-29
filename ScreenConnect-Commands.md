#### Disk, *Del Temp & Empty Recycle
##### Run in backstage PS: - Cleans all users temp files, downloads, recycle bin, deletes & disables Dell Backups
`
Get-WmiObject Win32_UserProfile | Where-Object { -not $_.Special } | ForEach-Object { $p=$_.LocalPath; Write-Host "Cleaning profile: $p"; Remove-Item "$p\AppData\Local\Temp\*" -Recurse -Force -ErrorAction SilentlyContinue -Verbose; Remove-Item "$p\Downloads\*" -Recurse -Force -ErrorAction SilentlyContinue -Verbose; Remove-Item "$p\$Recycle.Bin\*" -Recurse -Force -ErrorAction SilentlyContinue -Verbose; if (Test-Path "$p\AppData\Local\Google\Chrome\User Data\Default\Cache") { Remove-Item "$p\AppData\Local\Google\Chrome\User Data\Default\Cache\*" -Recurse -Force -ErrorAction SilentlyContinue -Verbose }; if (Test-Path "$p\AppData\Local\Microsoft\Edge\User Data\Default\Cache") { Remove-Item "$p\AppData\Local\Microsoft\Edge\User Data\Default\Cache\*" -Recurse -Force -ErrorAction SilentlyContinue -Verbose }; if (Test-Path "$p\AppData\Roaming\Mozilla\Firefox\Profiles") { Get-ChildItem "$p\AppData\Roaming\Mozilla\Firefox\Profiles" -Directory | ForEach-Object { $fc="$($_.FullName)\cache2"; if (Test-Path $fc) { Remove-Item "$fc\*" -Recurse -Force -ErrorAction SilentlyContinue -Verbose } } } }; Write-Host "Cleaning Dell backups..."; Remove-Item 'C:\ProgramData\Dell\SA\Backups\*' -Recurse -Force -ErrorAction SilentlyContinue -Verbose; Write-Host "Removing Dell SARemediation..."; Remove-Item 'C:\ProgramData\Dell\SARemediation' -Recurse -Force -ErrorAction SilentlyContinue -Verbose; Write-Host "Disabling Dell DataSafe Local Backup..."; Set-ItemProperty -Path "HKLM:\SOFTWARE\Dell DataSafe Local Backup" -Name "Enabled" -Value 0
`

#### Disk, *DISM Reset Base
##### Run in backstage CMD - CAUTION: removes ability to uninstall updates because it deletes them to free up space.
`
DISM /Online /Cleanup-Image /StartComponentCleanup /ResetBase
`

#### Disk, Free Space (C: & D:)
##### How much free space is left on drive C and D
`
#!ps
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
else { Write-Host "D Drive is absent" }
`

#### Fix, Clear Edge/Chrome Cache
##### Kills chrome and edge, and clears browser cache only.
`
#!PS
Get-Process chrome,msedge,msedgewebview2 -ErrorAction SilentlyContinue | Stop-Process -Force -ErrorAction SilentlyContinue; $excl=@('Public','Default','Default User','All Users','WDAGUtilityAccount'); $targets=@('Cache','Code Cache','GPUCache','Network\Cache','Service Worker\CacheStorage','Service Worker\Database'); Get-CimInstance Win32_UserProfile | ? { $_.Loaded -and $_.LocalPath -match '^C:\\Users\\' -and ($_.LocalPath.Split('\')[-1] -notin $excl) } | % { $u=$_.LocalPath; @('Google\Chrome','Microsoft\Edge') | % { $ud=Join-Path $u ("AppData\Local\{0}\User Data" -f $_); if (Test-Path $ud) { Get-ChildItem $ud -Directory -ErrorAction SilentlyContinue | % { $pf=$_.FullName; $targets | % { $p=Join-Path $pf $_; if (Test-Path $p) { Remove-Item $p -Recurse -Force -ErrorAction SilentlyContinue } } } } } }
`

#### Fix, Delete HELP! Contact Info
##### Because users can't type their own email or number correctly sometimes. They'll be re-prompted.
`
#!PS
Remove-Item -path "c:\users\*\Appdata\roaming\tier2tickets\*" -force –recurse
`

#### Fix, Domain Trust
##### Run in BACKSTAGE, replace Domain\AdminUser, for PC on domain network, prompted for password in popup-commandlet.
`
Test-ComputerSecureChannel -Repair -Credential DOMAIN\AdminUser
`

#### Fix, Reset Network (Req Reboot)
##### Manually Reboot PC at end, 5-30 second pauses between commands
`
ipconfig /all && timeout /t 5 && ipconfig /release && timeout /t 5 && ipconfig /flushdns && timeout /t 5 && ipconfig /renew && timeout /t 5 && netsh int ip reset && timeout /t 30 && netsh winsock reset && timeout 20
`

#### Fix, Reset Print Jobs & Spooler
##### Stops the spooler service, cleares queued print jobs, restarts the spooler service.
`
#!PS
Stop-Service -Name Spooler -Force
Remove-Item -Path "$env:SystemRoot\System32\spool\PRINTERS\*" -Recurse -Force
Start-Service -Name Spooler
`

#### Fix, Server Time (Servers Only)
##### Set and fix server time (NOT FOR COMPUTERS, JUST SERVERS)
`
net stop w32time
w32tm /config /manualpeerlist:"us.pool.ntp.org" /syncfromflags:manual /update
net start w32time
w32tm /config /update
w32tm /resync /rediscover
`

#### Fix, Uninstall OneLaunch & WaveBrowser
##### Detects and Uninstalls OneLaunch & WaveBrowser
`
#!PS
$ErrorActionPreference='SilentlyContinue'; $perUser=@('AppData\Local\OneLaunch','AppData\Roaming\OneLaunch','AppData\Local\Programs\OneLaunch','AppData\Roaming\Microsoft\Windows\Start Menu\Programs\OneLaunch','Desktop\OneLaunch.lnk','AppData\Local\WaveBrowser','AppData\Roaming\WaveBrowser','AppData\Local\Programs\WaveBrowser','AppData\Roaming\Microsoft\Windows\Start Menu\Programs\WaveBrowser','Desktop\WaveBrowser.lnk','Desktop\Wave Browser.lnk'); $common=@('C:\Program Files\OneLaunch','C:\Program Files (x86)\OneLaunch','C:\ProgramData\Microsoft\Windows\Start Menu\Programs\OneLaunch','C:\ProgramData\OneLaunch','C:\Program Files\WaveBrowser','C:\Program Files (x86)\WaveBrowser','C:\ProgramData\Microsoft\Windows\Start Menu\Programs\WaveBrowser','C:\ProgramData\WaveBrowser'); $proc=@('OneLaunch','WaveBrowser','Wave'); function Find-Targets { $hits=@(); Get-ChildItem 'C:\Users' -Directory | ? { $_.Name -notin 'Public','Default','Default User','All Users' } | % { $u=$_.FullName; $perUser | % { $p=Join-Path $u $_; if (Test-Path $p) { $hits+=$p } } }; $common | % { if (Test-Path $_) { $hits+=$_ } }; $hits | % { "FOUND: $_" }; return $hits }; Write-Host '--- Pre-check: Looking for OneLaunch/WaveBrowser artifacts ---'; $pre=Find-Targets; if(-not $pre -or $pre.Count -eq 0){ Write-Host 'No artifacts found in pre-check.' }; Write-Host '--- Action: Killing processes and removing folders ---'; $proc | % { Get-Process $_ -ErrorAction SilentlyContinue | % { Stop-Process -Id $_.Id -Force -ErrorAction SilentlyContinue } }; Get-ChildItem 'C:\Users' -Directory | ? { $_.Name -notin 'Public','Default','Default User','All Users' } | % { $u=$_.FullName; $perUser | % { $p=Join-Path $u $_; if (Test-Path $p) { Get-ChildItem $p -Recurse -Force -ErrorAction SilentlyContinue | % { try { $_.Attributes='Normal' } catch {} }; Remove-Item $p -Recurse -Force -ErrorAction SilentlyContinue } } }; $common | % { if (Test-Path $_) { Get-ChildItem $_ -Recurse -Force -ErrorAction SilentlyContinue | % { try { $_.Attributes='Normal' } catch {} }; Remove-Item $_ -Recurse -Force -ErrorAction SilentlyContinue } }; Write-Host '--- Post-check: Verifying cleanup ---'; $post=Find-Targets; if(-not $post -or $post.Count -eq 0){ Write-Host 'CLEAN: No OneLaunch/WaveBrowser artifacts found.' } else { Write-Host 'REMAINING artifacts:'; $post | % { "FOUND: $_" } }
`

#### Install, Download & Install EXE
##### Change $url to actual URL of the download. Change $outputFile to properly named file for the software.
`
$folderPath = "C:\apps"; $url = "http://www.website.com/software.EXE"; $outputFile = "C:\apps\software.EXE"; if (!(Test-Path -Path $folderPath)) { New-Item -ItemType directory -Path $folderPath }; (New-Object System.Net.WebClient).DownloadFile($url, $outputFile); Start-Process -FilePath $outputFile -ArgumentList "/silent /install"
`

#### Install, Netbird VPN
##### Installs silently, returns success/fail
`
#!PS
if(-not(Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*','HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*' -ErrorAction SilentlyContinue|?{$_.DisplayName -like 'NetBird*'})){try{$p="$env:TEMP\netbird.msi";[Net.ServicePointManager]::SecurityProtocol=[Net.SecurityProtocolType]::Tls12;(New-Object Net.WebClient).DownloadFile('https://pkgs.netbird.io/windows/msi/x64',$p);if((Get-AuthenticodeSignature $p).Status -ne 'Valid'){Write-Output 'Signature validation failed';exit 1};$r=(Start-Process msiexec.exe -ArgumentList "/i `"$p`" /qn /norestart" -Wait -PassThru).ExitCode;Remove-Item $p -Force -ErrorAction SilentlyContinue;if($r -eq 0){Write-Output 'NetBird installed successfully';exit 0}else{Write-Output "NetBird install failed with exit code $r";exit $r}}catch{Write-Output "Installation error: $_";exit 1}}else{Write-Output 'NetBird already installed';exit 0}
`

#### Install, Webview2
##### Run in backstage powershell
`
#!PS
$u="https://go.microsoft.com/fwlink/p/?LinkId=2124703";$f="$env:TEMP\WebView2Setup.exe";$r=[ordered]@{Installed=$false;Version=$null;ExitCode=$null;Source=$null;Error=$null};try{Invoke-WebRequest $u -OutFile $f;$p=Start-Process $f -ArgumentList "/silent /install" -Wait -PassThru;$r.ExitCode=$p.ExitCode;if($p.ExitCode -ne 0){throw "Installer exit code $($p.ExitCode)"}$keys=@('HKLM:\SOFTWARE\Microsoft\EdgeUpdate\Clients\*','HKLM:\SOFTWARE\WOW6432Node\Microsoft\EdgeUpdate\Clients\*','HKCU:\SOFTWARE\Microsoft\EdgeUpdate\Clients\*');foreach($k in $keys){try{$w=Get-ItemProperty $k -EA Stop|? Name -like '*WebView2*';if($w){$r.Installed=$true;$r.Version=$w.Version;$r.Source=$k;break}}catch{}}if(-not $r.Installed -and (Test-Path "$env:ProgramFiles(x86)\Microsoft\EdgeWebView")){$r.Installed=$true;$r.Version=(Get-ChildItem "$env:ProgramFiles(x86)\Microsoft\EdgeWebView" -Directory|Sort Name -Descending|Select -First 1).Name;$r.Source='FileSystem'}if(-not $r.Installed){throw "WebView2 installed but not yet registered"}}catch{$r.Error=$_.Exception.Message}[PSCustomObject]$r
`

#### Install, Windows Updates
##### Search for all updates & opt updates, excluding updates that make Win10 go to Win11
`
Set-ExecutionPolicy Bypass -Scope Process -Force; if (-not (Get-Module -ListAvailable -Name PSWindowsUpdate)) { Install-Module -Name PSWindowsUpdate -Force -AllowClobber }; Import-Module PSWindowsUpdate; $s=New-Object -ComObject Microsoft.Update.Session; $searcher=$s.CreateUpdateSearcher(); $r=$searcher.Search("IsInstalled=0 and IsHidden=0"); $u=$r.Updates|Where-Object{ $_.Title -notmatch "Feature update to Windows 11"}; if($u.Count -gt 0){try{$d=$s.CreateUpdateDownloader();$d.Updates=$u;$dr=$d.Download();if($dr -and $dr.ResultCode -eq 2){$i=$s.CreateUpdateInstaller();$i.Updates=$u;$ir=$i.Install();if($ir){for($x=0;$x -lt $u.Count;$x++){Write-Host "Update: $($u.Item($x).Title) - Result: $($ir.GetUpdateResult($x).ResultCode)"}}else{Write-Host "Install failed"}}else{Write-Host "Download failed: $($dr.ResultCode)"}}catch{Write-Host "Error: $($_.Exception.Message)"}}else{Write-Host "No updates to install."}
`

#### Process, Currently Running
##### Lists all currently runnning processes
`
#maxlength=1000000
tasklist
`

#### Process, Kill by ID/Name
##### Edit & Use only ProcessID or ProcessName (EX: tskill notepad or tskill 6543)
`
taskkill /PID 1234
`

#### Set, Awake on AC Power
##### Ensures PC does not sleep while charging/plugged in
`
POWERCFG -change -hibernate-timeout-ac 0 && POWERCFG -change -standby-timeout-ac 0 && powercfg /SETACVALUEINDEX SCHEME_CURRENT 2a737441-1930-4402-8d77-b2bebba308a3 48e6b7a6-50f5-4782-a5d4-53bb8f07e226 0
`

#### Set, Detailed BSOD
##### Provides detailed Blue Screen Of Death information, useful for lab observation
`
#!PS
if (-not (Test-Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl\DisplayParameters")) { New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisplayParameters" -Value 1 -PropertyType DWORD } else { Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisplayParameters" -Value 1 }; if (-not (Test-Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl\DisableEmoticon")) { New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisableEmoticon" -Value 1 -PropertyType DWORD } else { Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisableEmoticon" -Value 1 }; $DisplayParametersValue = Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisplayParameters"; $DisableEmoticonValue = Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\CrashControl" -Name "DisableEmoticon"; Write-Output "DisplayParameters: $($DisplayParametersValue.DisplayParameters)"; Write-Output "DisableEmoticon: $($DisableEmoticonValue.DisableEmoticon)"
`

#### Set, Hibernation off 
##### Turn Off Hibernate feature and Delete Hibernation file
`
powercfg -h off
`

#### Set, Performance Mode
##### Boost PC Performance, default off for all slideshows/animations/transparency/fade effects
`
#!PS
$apply={param($root)foreach($p in @("$root\Software\Microsoft\Windows\CurrentVersion\Explorer\Wallpapers","$root\Software\Microsoft\Windows\CurrentVersion\Lock Screen","$root\Control Panel\Desktop","$root\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize","$root\Software\Microsoft\Windows\CurrentVersion\Explorer\VisualEffects")){if(-not(Test-Path $p)){New-Item -Path $p -Force|Out-Null}};New-ItemProperty -Path "$root\Software\Microsoft\Windows\CurrentVersion\Explorer\Wallpapers" -Name BackgroundType -PropertyType DWord -Value 0 -Force|Out-Null;New-ItemProperty -Path "$root\Software\Microsoft\Windows\CurrentVersion\Lock Screen" -Name SlideshowEnabled -PropertyType DWord -Value 0 -Force|Out-Null;New-ItemProperty -Path "$root\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize" -Name EnableTransparency -PropertyType DWord -Value 0 -Force|Out-Null;New-ItemProperty -Path "$root\Software\Microsoft\Windows\CurrentVersion\Explorer\VisualEffects" -Name VisualFXSetting -PropertyType DWord -Value 2 -Force|Out-Null;New-ItemProperty -Path "$root\Control Panel\Desktop" -Name UserPreferencesMask -PropertyType Binary -Value ([byte[]](0x90,0x12,0x01,0x80,0x10,0x00,0x00,0x00)) -Force|Out-Null;New-ItemProperty -Path "$root\Control Panel\Desktop" -Name MenuShowDelay -PropertyType String -Value "0" -Force|Out-Null;New-ItemProperty -Path "$root\Control Panel\Desktop" -Name MinAnimate -PropertyType String -Value "0" -Force|Out-Null};reg delete "HKLM\SOFTWARE\Policies\Microsoft\Windows\Control Panel\Desktop" /v NoSlideshow /f >$null 2>&1;reg delete "HKLM\SOFTWARE\Policies\Microsoft\Windows\Personalization" /v NoLockScreenSlideshow /f >$null 2>&1;&$apply 'HKCU:';gci Registry::HKEY_USERS|?{$_.Name -match 'S-1-5-21' -and $_.Name -notlike '*_Classes'}|%{&$apply "Registry::$($_.Name)"};$h='C:\Users\Default\NTUSER.DAT';if(Test-Path $h){reg load HKU\DefaultUserTemp $h >$null 2>&1;&$apply 'Registry::HKEY_USERS\DefaultUserTemp';reg unload HKU\DefaultUserTemp >$null 2>&1;Write-Output '[Default User Updated]'};reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v PromptOnSecureDesktop /t REG_DWORD /d 0 /f >$null 2>&1;reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v AutoRestartShell /t REG_DWORD /d 1 /f >$null 2>&1;reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI" /v AnimationEnabled /t REG_DWORD /d 0 /f >$null 2>&1;reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows\System" /v DisableAcrylicBackgroundOnLogon /t REG_DWORD /d 1 /f >$null 2>&1;$ex=Get-Process explorer -ErrorAction SilentlyContinue;if($ex){$ex|Stop-Process -Force;Start-Process explorer.exe;Write-Output '[Explorer Restarted]'};Write-Output '[All Tweaks Applied Successfully]'```
`

#### Set, RDP Disable
##### Disables RDP on PC, restart the PC after running
`
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 1 /f && netsh advfirewall firewall set rule group="remote desktop" new enable=No
`

#### Set, RDP Enable
##### Enables RDP on PC, restart the PC after running
`
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f && netsh advfirewall firewall set rule group="remote desktop" new enable=Yes
`

#### Set, Screens - Multiple
##### Extends desktop to other screens, opens Display Settings, shows user message to drag screens if needed.
`
#!PS
$u=(Get-CimInstance Win32_ComputerSystem).UserName; schtasks /Create /TN "DisplaySwitchTemp" /SC ONCE /ST 23:59 /TR "DisplaySwitch.exe /extend" /RU "$u" /F; schtasks /Run /TN "DisplaySwitchTemp"; schtasks /Delete /TN "DisplaySwitchTemp" /F; start ms-settings:display; msg * "⚠ Display Layout May Need Adjustment ⚠

If your monitors are not arranged correctly, drag the numbered monitor boxes to match their physical positions, then click Apply."
`

#### Set, Screens - Primary Only
##### Use only primary display, doesn't change layout, helps us avoid screen juggling during support
`
#!PS
$SessionUser = (Get-CimInstance Win32_ComputerSystem).UserName

schtasks /Create /TN "DisplaySwitchTemp" /SC ONCE /ST 23:59 /TR "DisplaySwitch.exe /internal" /RU "$SessionUser" /F
schtasks /Run /TN "DisplaySwitchTemp"
schtasks /Delete /TN "DisplaySwitchTemp" /F
`

#### Set, User Informed Reboot
##### Informs user on-screen of reboot in 10 minutes WITH additional on-screen reminders at the 5, 2, 1 minute marks.
`
#!PS
shutdown /r /t 600 /c "Your computer will restart in 10 minutes. Please save your work. You may restart sooner if you prefer."

Start-Sleep -Seconds 300
msg * "Reminder: Your computer will restart in 5 minutes. You may restart sooner if you prefer."

Start-Sleep -Seconds 180
msg * "Reminder: Your computer will restart in 2 minutes. You may restart sooner if you prefer."

Start-Sleep -Seconds 60
msg * "Reminder: Your computer will restart in 1 minute."
`

#### Status, DISM/SFC Live Details
##### Run In BACKSTAGE Powershell, Live view, useful for monitoring DISM and SFC progress and stalls
`
Get-Content C:\Windows\Logs\CBS\CBS.log -tail 10 -wait
`

#### Status, Info - Hardware
##### Serial,HostName,User,Win Ver,TPM Ver,Free Space,Drive Size,Drive Type,NVMe,Total RAM,Num of RAM Sticks,RAM Part Numbers
`
#!ps
#timeout=90000
$serialNumber=(Get-WmiObject Win32_BIOS).SerialNumber;$hostname=(Get-WmiObject Win32_ComputerSystem).Name;$cpu=Get-WmiObject Win32_Processor;$cpuManufacturer=$cpu.Manufacturer;$cpuName=$cpu.Name.Trim();$coreCount=($cpu|Measure-Object NumberOfCores -Sum).Sum;$threadCount=($cpu|Measure-Object NumberOfLogicalProcessors -Sum).Sum;$cpuSpeedGHz=[math]::Round(($cpu.MaxClockSpeed/1000),2);$loggedOnUser=(Get-WmiObject Win32_ComputerSystem).UserName;$totalRAM=[math]::ceiling((Get-WmiObject Win32_ComputerSystem).TotalPhysicalMemory/1GB);$totalRAM=([math]::ceiling($totalRAM/4)*4);$disk=Get-WmiObject Win32_LogicalDisk -Filter "DeviceID='C:'"|Select-Object Size,FreeSpace;$totalDriveSpace=[math]::truncate($disk.Size/1GB);$freeDriveSpace=[math]::truncate($disk.FreeSpace/1GB);$tpm=Get-Tpm;if($tpm.TpmPresent){if($tpm.TpmReady){$tpmVersion="2.0"}else{$tpmVersion="Not Ready"}}else{$tpmVersion="No TPM"};$os=Get-WmiObject Win32_OperatingSystem;$windowsVersion=$os.Caption;$windowsVersion=$windowsVersion -replace 'Microsoft ','';$physicalDisk=Get-PhysicalDisk;$mediaType=$physicalDisk.MediaType;$isNVMe=if($physicalDisk.Model -like "*NVMe*"){"NVMe"}else{"Non-NVMe"};$memoryModules=Get-WmiObject Win32_PhysicalMemory;$numModules=$memoryModules.Count;$partNumbers=$memoryModules | ForEach-Object {$_.PartNumber.Trim()};$partNumbersString=$partNumbers -join ",";Write-Host "Serial: $serialNumber`nHost: $hostname`nCPU: $cpuManufacturer $cpuName`nCores: $coreCount`nThreads: $threadCount`nSpeed: $cpuSpeedGHz GHz`nUser: $loggedOnUser`nOS: $windowsVersion`nTPM: $tpmVersion`nFree Space: $freeDriveSpace GB`nDisk Size: $totalDriveSpace GB`nStorage: $mediaType $isNVMe`nRAM: $totalRAM GB`nMemory Sticks: $numModules`nPart Numbers: $partNumbersString"
`

#### Status, Info - Software
##### Name,Version,Location
`
#!PS
#maxlength=1000000
Get-WmiObject -Class Win32_Product | Select-Object Name, Version, InstallLocation | Sort-Object Name | Format-Table -wrap
`

#### Status, Info - Updates
##### Uptime,Feature,Activation,Pending,Updates
`
#!PS
$os=Get-CimInstance Win32_OperatingSystem;$uptime=(New-TimeSpan -Start $os.LastBootUpTime -End (Get-Date)).Days;$featureVersion=(Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion").DisplayVersion;$activation=(Get-CimInstance SoftwareLicensingProduct | Where-Object { $_.PartialProductKey -and $_.LicenseStatus -eq 1 }).LicenseStatus;if($activation -eq 1){$activationState="Activated"}else{$activationState="Not Activated"};$pendingUpdates=(New-Object -ComObject Microsoft.Update.Session).CreateUpdateSearcher().Search("IsInstalled=0 and Type='Software'").Updates;$pendingCount=$pendingUpdates.Count;$pendingList=($pendingUpdates | ForEach-Object { $_.Title }) -join ";";$lastUpdates=Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10;$formattedUpdates=($lastUpdates | ForEach-Object { "$($_.HotFixID) - $($_.Description)" }) -join ";";Write-Host "Uptime $uptime Days,Feature Version $featureVersion,Activation $activationState,Pending Updates ($pendingCount) $pendingList,Last 10 Updates: $formattedUpdates"
`

#### Status, Scheduled Tasks (Non-Microsoft)
##### Displays scheduled tasks not authored by Microsoft
`
#!PS
#maxlength=1000000
Get-ScheduledTask | Where-Object { $_.Principal.UserId -notmatch "^(SYSTEM|LOCAL SERVICE|NETWORK SERVICE)$" -and $_.Author -notmatch "Microsoft" } | Select-Object TaskName, Principal, @{Name="StartTime";Expression={(Get-ScheduledTaskInfo -TaskName $_.TaskName).NextRunTime}} | Format-Table -AutoSize
`

#### Status, TPM Info
##### Displays TPM information with output
`
#!PS
#timeout=90000
$tpm = Get-Tpm; if ($tpm.TpmPresent) { if ($tpm.TpmReady) { $version = $tpm.ManufacturerVersionFull20; if ($version -ge "2.0") { Write-Output "TPM 2.0 or higher is present and ready." } else { Write-Output "TPM is present but not version 2.0 or higher." } } else { Write-Output "TPM is present but not ready." } } else { Write-Output "No TPM found." }
`

#### Status, W11 Hardware Compatibility
`
#!PS
#timeout=90000

# Check the current operating system
$osVersion = (Get-CimInstance -ClassName Win32_OperatingSystem).Caption

if ($osVersion -like "*Windows 11*") {
    Write-Host "Already Running Windows 11"
    Exit 0
}

$Models = @"
AMD,AMD,3015e
AMD,AMD,3020e
AMD,Athlon™,3000G
AMD,Athlon™,300GE
AMD,Athlon™,300U
AMD,Athlon™,320GE
AMD,Athlon™,7120e
AMD,Athlon™,7120U
AMD,Athlon™,7220e
AMD,Athlon™,7220U
AMD,Athlon™,Gold 3150C
AMD,Athlon™,Gold 3150G
AMD,Athlon™,Gold 3150GE
AMD,Athlon™,Gold 3150U
AMD,Athlon™,Silver 3050C
AMD,Athlon™,Silver 3050e
AMD,Athlon™,Silver 3050GE
AMD,Athlon™,Silver 3050U
AMD,Athlon™,Gold PRO 3125GE
AMD,Athlon™,Gold PRO 3150G
AMD,Athlon™,Gold PRO 3150GE
AMD,Athlon™,Gold PRO 4150GE
AMD,Athlon™,PRO 300GE
AMD,Athlon™,PRO 300U
AMD,Athlon™,PRO 3045B
AMD,EPYC™,7252
AMD,EPYC™,7262
AMD,EPYC™,7272
AMD,EPYC™,7282
AMD,EPYC™,7302
AMD,EPYC™,7313
AMD,EPYC™,7343
AMD,EPYC™,7352
AMD,EPYC™,7402
AMD,EPYC™,7413
AMD,EPYC™,7443
AMD,EPYC™,7452
AMD,EPYC™,7453
AMD,EPYC™,7502
AMD,EPYC™,7513
AMD,EPYC™,7532
AMD,EPYC™,7542
AMD,EPYC™,7543
AMD,EPYC™,7552
AMD,EPYC™,7642
AMD,EPYC™,7643
AMD,EPYC™,7662
AMD,EPYC™,7663
AMD,EPYC™,7702
AMD,EPYC™,7713
AMD,EPYC™,7742
AMD,EPYC™,7763
AMD,EPYC™,7232P
AMD,EPYC™,72F3
AMD,EPYC™,7302P
AMD,EPYC™,7313P
AMD,EPYC™,73F3
AMD,EPYC™,7402P
AMD,EPYC™,7443P
AMD,EPYC™,74F3
AMD,EPYC™,7502P
AMD,EPYC™,7543P
AMD,EPYC™,75F3
AMD,EPYC™,7702P
AMD,EPYC™,7713P
AMD,EPYC™,7F32
AMD,EPYC™,7F52
AMD,EPYC™,7F72
AMD,EPYC™,7H12
AMD,Ryzen Embedded R2000 Series,R2312
AMD,Ryzen Embedded R2000 Series,R2314
AMD,Ryzen Embedded R2000 Series,R2514
AMD,Ryzen Embedded R2000 Series,R2544
AMD,Ryzen™,Z1
AMD,Ryzen™,Z1 Extreme
AMD,Ryzen™ 3,3100
AMD,Ryzen™ 3,4100
AMD,Ryzen™ 3,2300X
AMD,Ryzen™ 3,3200G with Radeon™ Vega 8 Graphics
AMD,Ryzen™ 3,3200GE
AMD,Ryzen™ 3,3200U
AMD,Ryzen™ 3,3250C
AMD,Ryzen™ 3,3250U
AMD,Ryzen™ 3,3300U
AMD,Ryzen™ 3,3350U
AMD,Ryzen™ 3,4300G
AMD,Ryzen™ 3,4300GE
AMD,Ryzen™ 3,4300U
AMD,Ryzen™ 3,5125C
AMD,Ryzen™ 3,5300G (OEM Only)
AMD,Ryzen™ 3,5300GE
AMD,Ryzen™ 3,5300GE (OEM Only)
AMD,Ryzen™ 3,5300U
AMD,Ryzen™ 3,5400U
AMD,Ryzen™ 3,5425C
AMD,Ryzen™ 3,5425U
AMD,Ryzen™ 3,7320e
AMD,Ryzen™ 3,7320U
AMD,Ryzen™ 3,7330U
AMD,Ryzen™ 3,7335U
AMD,Ryzen™ 3,7440U
AMD,Ryzen™ 3,5380U
AMD,Ryzen™ 3 PRO,3200G
AMD,Ryzen™ 3 PRO,3200GE
AMD,Ryzen™ 3 PRO,3300U
AMD,Ryzen™ 3 PRO,4350G
AMD,Ryzen™ 3 PRO,4350GE
AMD,Ryzen™ 3 PRO,4450U
AMD,Ryzen™ 3 PRO,5350G
AMD,Ryzen™ 3 PRO,5350GE
AMD,Ryzen™ 3 PRO,5450U
AMD,Ryzen™ 3 PRO,5475U
AMD,Ryzen™ 3 PRO,7330U
AMD,Ryzen™ 3 PRO,4355G
AMD,Ryzen™ 3 PRO,4355GE
AMD,Ryzen™ 5,2600
AMD,Ryzen™ 5,3600
AMD,Ryzen™ 5,4500
AMD,Ryzen™ 5,5500
AMD,Ryzen™ 5,5600
AMD,Ryzen™ 5,7600
AMD,Ryzen™ 5,2500X
AMD,Ryzen™ 5,2600E
AMD,Ryzen™ 5,2600X
AMD,Ryzen™ 5,3350G
AMD,Ryzen™ 5,3350GE
AMD,Ryzen™ 5,3400G with Radeon™ RX Vega 11 Graphics
AMD,Ryzen™ 5,3400GE
AMD,Ryzen™ 5,3450U
AMD,Ryzen™ 5,3500 Processor
AMD,Ryzen™ 5,3500C
AMD,Ryzen™ 5,3500U
AMD,Ryzen™ 5,3500X
AMD,Ryzen™ 5,3550H
AMD,Ryzen™ 5,3580U Microsoft Surface® Edition
AMD,Ryzen™ 5,3600X
AMD,Ryzen™ 5,3600XT
AMD,Ryzen™ 5,4500U
AMD,Ryzen™ 5,4600G
AMD,Ryzen™ 5,4600GE
AMD,Ryzen™ 5,4600H
AMD,Ryzen™ 5,4600HS
AMD,Ryzen™ 5,4600U
AMD,Ryzen™ 5,5300G
AMD,Ryzen™ 5,5300GE
AMD,Ryzen™ 5,5425U
AMD,Ryzen™ 5,5500U
AMD,Ryzen™ 5,5560U
AMD,Ryzen™ 5,5600G
AMD,Ryzen™ 5,5600GE
AMD,Ryzen™ 5,5600H
AMD,Ryzen™ 5,5600HS
AMD,Ryzen™ 5,5600U
AMD,Ryzen™ 5,5600X
AMD,Ryzen™ 5,5625C
AMD,Ryzen™ 5,5625U
AMD,Ryzen™ 5,6600H
AMD,Ryzen™ 5,6600HS
AMD,Ryzen™ 5,6600U
AMD,Ryzen™ 5,7520U
AMD,Ryzen™ 5,7530U
AMD,Ryzen™ 5,7535HS
AMD,Ryzen™ 5,7535U
AMD,Ryzen™ 5,7540U
AMD,Ryzen™ 5,7600X
AMD,Ryzen™ 5,7640HS
AMD,Ryzen™ 5,7640S
AMD,Ryzen™ 5,7640U
AMD,Ryzen™ 5,7645HX
AMD,Ryzen™ 5,7640H
AMD,Ryzen™ 5 PRO,2600
AMD,Ryzen™ 5 PRO,3600
AMD,Ryzen™ 5 PRO,5645
AMD,Ryzen™ 5 PRO,3350G
AMD,Ryzen™ 5 PRO,3350GE
AMD,Ryzen™ 5 PRO,3400G
AMD,Ryzen™ 5 PRO,3400GE
AMD,Ryzen™ 5 PRO,3500U
AMD,Ryzen™ 5 PRO,4650G
AMD,Ryzen™ 5 PRO,4650GE
AMD,Ryzen™ 5 PRO,4650U
AMD,Ryzen™ 5 PRO,5475U
AMD,Ryzen™ 5 PRO,5650G
AMD,Ryzen™ 5 PRO,5650GE
AMD,Ryzen™ 5 PRO,5650HS
AMD,Ryzen™ 5 PRO,5650HX
AMD,Ryzen™ 5 PRO,5650U
AMD,Ryzen™ 5 PRO,5675U
AMD,Ryzen™ 5 PRO,5750G
AMD,Ryzen™ 5 PRO,5750GE
AMD,Ryzen™ 5 PRO,6650H
AMD,Ryzen™ 5 PRO,6650HS
AMD,Ryzen™ 5 PRO,6650U
AMD,Ryzen™ 5 PRO,7530U
AMD,Ryzen™ 5 PRO,7540U
AMD,Ryzen™ 5 PRO,7640U
AMD,Ryzen™ 5 PRO,4655G
AMD,Ryzen™ 5 PRO,4655GE
AMD,Ryzen™ 7,2700
AMD,Ryzen™ 7,5800
AMD,Ryzen™ 7,5800
AMD,Ryzen™ 7,7700
AMD,Ryzen™ 7,2700E Processor
AMD,Ryzen™ 7,2700X
AMD,Ryzen™ 7,3700C
AMD,Ryzen™ 7,3700U
AMD,Ryzen™ 7,3700X
AMD,Ryzen™ 7,3750H
AMD,Ryzen™ 7,3780U Microsoft Surface® Edition
AMD,Ryzen™ 7,3800X
AMD,Ryzen™ 7,3800XT
AMD,Ryzen™ 7,4700G
AMD,Ryzen™ 7,4700GE
AMD,Ryzen™ 7,4700U
AMD,Ryzen™ 7,4800H
AMD,Ryzen™ 7,4800HS
AMD,Ryzen™ 7,4800U
AMD,Ryzen™ 7,5700G
AMD,Ryzen™ 7,5700GE
AMD,Ryzen™ 7,5700U
AMD,Ryzen™ 7,5700X
AMD,Ryzen™ 7,5800H
AMD,Ryzen™ 7,5800HS
AMD,Ryzen™ 7,5800U
AMD,Ryzen™ 7,5800X
AMD,Ryzen™ 7,5800X3D
AMD,Ryzen™ 7,5825C
AMD,Ryzen™ 7,5825U
AMD,Ryzen™ 7,6800H
AMD,Ryzen™ 7,6800HS
AMD,Ryzen™ 7,6800U
AMD,Ryzen™ 7,6810U
AMD,Ryzen™ 7,7700X
AMD,Ryzen™ 7,7730U
AMD,Ryzen™ 7,7735HS
AMD,Ryzen™ 7,7735U
AMD,Ryzen™ 7,7736U
AMD,Ryzen™ 7,7745HX
AMD,Ryzen™ 7,7800X3D
AMD,Ryzen™ 7,7840H
AMD,Ryzen™ 7,7840HS
AMD,Ryzen™ 7,7840S
AMD,Ryzen™ 7,7840U
AMD,Ryzen™ 7 PRO,2700
AMD,Ryzen™ 7 PRO,3700
AMD,Ryzen™ 7 PRO,5845
AMD,Ryzen™ 7 PRO,2700X
AMD,Ryzen™ 7 PRO,3700U
AMD,Ryzen™ 7 PRO,4750G
AMD,Ryzen™ 7 PRO,4750GE
AMD,Ryzen™ 7 PRO,4750U
AMD,Ryzen™ 7 PRO,5850HS
AMD,Ryzen™ 7 PRO,5850HX
AMD,Ryzen™ 7 PRO,5850U
AMD,Ryzen™ 7 PRO,5875U
AMD,Ryzen™ 7 PRO,6850H
AMD,Ryzen™ 7 PRO,6850HS
AMD,Ryzen™ 7 PRO,6850U
AMD,Ryzen™ 7 PRO,6860Z
AMD,Ryzen™ 7 PRO,7730U
AMD,Ryzen™ 7 PRO,7840U
AMD,Ryzen™ 9,5900
AMD,Ryzen™ 9,7900
AMD,Ryzen™ 9,3900 Processor
AMD,Ryzen™ 9,3900X
AMD,Ryzen™ 9,3900XT
AMD,Ryzen™ 9,3950X
AMD,Ryzen™ 9,4900H
AMD,Ryzen™ 9,4900HS
AMD,Ryzen™ 9,5900HS
AMD,Ryzen™ 9,5900HX
AMD,Ryzen™ 9,5900X
AMD,Ryzen™ 9,5950X
AMD,Ryzen™ 9,5980HS
AMD,Ryzen™ 9,5980HX
AMD,Ryzen™ 9,6900HS
AMD,Ryzen™ 9,6900HX
AMD,Ryzen™ 9,6980HS
AMD,Ryzen™ 9,6980HX
AMD,Ryzen™ 9,7845HX
AMD,Ryzen™ 9,7900X
AMD,Ryzen™ 9,7900X3D
AMD,Ryzen™ 9,7940H
AMD,Ryzen™ 9,7940HS
AMD,Ryzen™ 9,7945HX
AMD,Ryzen™ 9,7950X
AMD,Ryzen™ 9,7950X3D
AMD,Ryzen™ 9 PRO,3900
AMD,Ryzen™ 9 PRO,5945
AMD,Ryzen™ 9 PRO,6950H
AMD,Ryzen™ 9 PRO,6950HS
AMD,Ryzen™ Embedded,V2516
AMD,Ryzen™ Embedded,V2546
AMD,Ryzen™ Embedded,V2718
AMD,Ryzen™ Embedded,V2748
AMD,Ryzen™ Threadripper™ PRO,3945WX
AMD,Ryzen™ Threadripper™ PRO,3955WX
AMD,Ryzen™ Threadripper™ PRO,3975WX
AMD,Ryzen™ Threadripper™ PRO,3995WX
AMD,Ryzen™ Threadripper™ PRO,5945WX
AMD,Ryzen™ Threadripper™ PRO,5955WX
AMD,Ryzen™ Threadripper™ PRO,5965WX
AMD,Ryzen™ Threadripper™ PRO,5975WX
AMD,Ryzen™ Threadripper™ PRO,5995WX
Intel®,Atom®,x6200FE
Intel®,Atom®,x6211E
Intel®,Atom®,x6212RE
Intel®,Atom®,x6413E
Intel®,Atom®,x6414RE
Intel®,Atom®,x6425E
Intel®,Atom®,x6425RE
Intel®,Atom®,x6427FE
Intel®,Celeron®,6305
Intel®,Celeron®,7300
Intel®,Celeron®,7305
Intel®,Celeron®,3867U
Intel®,Celeron®,4205U
Intel®,Celeron®,4305U
Intel®,Celeron®,4305UE
Intel®,Celeron®,5205U
Intel®,Celeron®,5305U
Intel®,Celeron®,6305E
Intel®,Celeron®,6600HE
Intel®,Celeron®,7305E
Intel®,Celeron®,7305L
Intel®,Celeron®,G4900
Intel®,Celeron®,G4900T
Intel®,Celeron®,G4920
Intel®,Celeron®,G4930
Intel®,Celeron®,G4930E
Intel®,Celeron®,G4930T
Intel®,Celeron®,G4932E
Intel®,Celeron®,G4950
Intel®,Celeron®,G5900
Intel®,Celeron®,G5900E
Intel®,Celeron®,G5900T
Intel®,Celeron®,G5900TE
Intel®,Celeron®,G5905
Intel®,Celeron®,G5905T
Intel®,Celeron®,G5920
Intel®,Celeron®,G5925
Intel®,Celeron®,G6900
Intel®,Celeron®,G6900E
Intel®,Celeron®,G6900T
Intel®,Celeron®,G6900TE
Intel®,Celeron®,J4005[2]
Intel®,Celeron®,J4025
Intel®,Celeron®,J4105[2]
Intel®,Celeron®,J4115[2]
Intel®,Celeron®,J4125
Intel®,Celeron®,J6412
Intel®,Celeron®,J6413
Intel®,Celeron®,N4000[2]
Intel®,Celeron®,N4020
Intel®,Celeron®,N4100[2]
Intel®,Celeron®,N4120
Intel®,Celeron®,N4500
Intel®,Celeron®,N4505
Intel®,Celeron®,N5100
Intel®,Celeron®,N5105
Intel®,Celeron®,N6210
Intel®,Celeron®,N6211
Intel®,Core™,3-100U
Intel®,Core™,3-100U with IPU
Intel®,Core™,5-120U
Intel®,Core™,7-150U
Intel®,Core™,i3-1000G1
Intel®,Core™,i3-1000G4
Intel®,Core™,i3-1005G1
Intel®,Core™,i3-10100
Intel®,Core™,i3-10100E
Intel®,Core™,i3-10100F
Intel®,Core™,i3-10100T
Intel®,Core™,i3-10100TE
Intel®,Core™,i3-10100Y
Intel®,Core™,i3-10105
Intel®,Core™,i3-10105F
Intel®,Core™,i3-10105T
Intel®,Core™,i3-10110U
Intel®,Core™,i3-10110Y
Intel®,Core™,i3-10300
Intel®,Core™,i3-10300T
Intel®,Core™,i3-10305
Intel®,Core™,i3-10305T
Intel®,Core™,i3-10320
Intel®,Core™,i3-10325
Intel®,Core™,i3-11100HE
Intel®,Core™,i3-1110G4
Intel®,Core™,i3-1115G4
Intel®,Core™,i3-1115G4E
Intel®,Core™,i3-1115GRE
Intel®,Core™,i3-1120G4
Intel®,Core™,i3-1125G4
Intel®,Core™,i3-12100
Intel®,Core™,i3-12100E
Intel®,Core™,i3-12100F
Intel®,Core™,i3-12100T
Intel®,Core™,i3-12100TE
Intel®,Core™,i3-1210U
Intel®,Core™,i3-1215U
Intel®,Core™,i3-1215UE
Intel®,Core™,i3-1215UL
Intel®,Core™,i3-1220P
Intel®,Core™,i3-1220PE
Intel®,Core™,i3-12300
Intel®,Core™,i3-12300HE
Intel®,Core™,i3-12300HL
Intel®,Core™,i3-12300T
Intel®,Core™,i3-1305U
Intel®,Core™,i3-13100
Intel®,Core™,i3-13100E
Intel®,Core™,i3-13100F
Intel®,Core™,i3-13100T
Intel®,Core™,i3-13100TE
Intel®,Core™,i3-1315U
Intel®,Core™,i3-1315UE
Intel®,Core™,i3-1320PE
Intel®,Core™,i3-13300HE
Intel®,Core™,i3-14100
Intel®,Core™,i3-14100F
Intel®,Core™,i3-14100T
Intel®,Core™,i3-8100
Intel®,Core™,i3-8100B
Intel®,Core™,i3-8100H
Intel®,Core™,i3-8100T
Intel®,Core™,i3-8109U
Intel®,Core™,i3-8130U
Intel®,Core™,i3-8140U
Intel®,Core™,i3-8145U
Intel®,Core™,i3-8145UE
Intel®,Core™,i3-8300
Intel®,Core™,i3-8300T
Intel®,Core™,i3-8350K
Intel®,Core™,i3-9100
Intel®,Core™,i3-9100E
Intel®,Core™,i3-9100F
Intel®,Core™,i3-9100HL
Intel®,Core™,i3-9100T
Intel®,Core™,i3-9100TE
Intel®,Core™,i3-9300
Intel®,Core™,i3-9300T
Intel®,Core™,i3-9320
Intel®,Core™,i3-9350K
Intel®,Core™,i3-9350KF
Intel®,Core™,i3-N300
Intel®,Core™,i3-N305
Intel®,Core™,i5-10200H
Intel®,Core™,i5-10210U
Intel®,Core™,i5-10210Y
Intel®,Core™,i5-10300H
Intel®,Core™,i5-1030G4
Intel®,Core™,i5-1030G7
Intel®,Core™,i5-10310U
Intel®,Core™,i5-10310Y
Intel®,Core™,i5-1035G1
Intel®,Core™,i5-1035G4
Intel®,Core™,i5-1035G7
Intel®,Core™,i5-1038NG7
Intel®,Core™,i5-10400
Intel®,Core™,i5-10400F
Intel®,Core™,i5-10400H
Intel®,Core™,i5-10400T
Intel®,Core™,i5-10500
Intel®,Core™,i5-10500E
Intel®,Core™,i5-10500H
Intel®,Core™,i5-10500T
Intel®,Core™,i5-10500TE
Intel®,Core™,i5-10505
Intel®,Core™,i5-10600
Intel®,Core™,i5-10600K
Intel®,Core™,i5-10600KF
Intel®,Core™,i5-10600T
Intel®,Core™,i5-11260H
Intel®,Core™,i5-11300H
Intel®,Core™,i5-1130G7
Intel®,Core™,i5-11320H
Intel®,Core™,i5-1135G7
Intel®,Core™,i5-11400
Intel®,Core™,i5-11400F
Intel®,Core™,i5-11400H
Intel®,Core™,i5-11400T
Intel®,Core™,i5-1140G7
Intel®,Core™,i5-1145G7
Intel®,Core™,i5-1145G7E
Intel®,Core™,i5-1145GRE
Intel®,Core™,i5-11500
Intel®,Core™,i5-11500H
Intel®,Core™,i5-11500HE
Intel®,Core™,i5-11500T
Intel®,Core™,i5-1155G7
Intel®,Core™,i5-11600
Intel®,Core™,i5-11600K
Intel®,Core™,i5-11600KF
Intel®,Core™,i5-11600T
Intel®,Core™,i5-1230U
Intel®,Core™,i5-1235U
Intel®,Core™,i5-1235UL
Intel®,Core™,i5-12400
Intel®,Core™,i5-12400F
Intel®,Core™,i5-12400T
Intel®,Core™,i5-1240P
Intel®,Core™,i5-1240U
Intel®,Core™,i5-12450H
Intel®,Core™,i5-12450HX
Intel®,Core™,i5-1245U
Intel®,Core™,i5-1245UE
Intel®,Core™,i5-1245UL
Intel®,Core™,i5-12500
Intel®,Core™,i5-12500E
Intel®,Core™,i5-12500H
Intel®,Core™,i5-12500HL
Intel®,Core™,i5-12500T
Intel®,Core™,i5-12500TE
Intel®,Core™,i5-1250P
Intel®,Core™,i5-1250PE
Intel®,Core™,i5-12600
Intel®,Core™,i5-12600H
Intel®,Core™,i5-12600HE
Intel®,Core™,i5-12600HL
Intel®,Core™,i5-12600HX
Intel®,Core™,i5-12600K
Intel®,Core™,i5-12600KF
Intel®,Core™,i5-12600T
Intel®,Core™,i5-1334U
Intel®,Core™,i5-1335U
Intel®,Core™,i5-1335UE
Intel®,Core™,i5-13400
Intel®,Core™,i5-13400E
Intel®,Core™,i5-13400F
Intel®,Core™,i5-13400T
Intel®,Core™,i5-1340P
Intel®,Core™,i5-1340PE
Intel®,Core™,i5-13420H
Intel®,Core™,i5-13450HX
Intel®,Core™,i5-1345U
Intel®,Core™,i5-1345UE
Intel®,Core™,i5-13490F
Intel®,Core™,i5-13500
Intel®,Core™,i5-13500E
Intel®,Core™,i5-13500H
Intel®,Core™,i5-13500HX
Intel®,Core™,i5-13500T
Intel®,Core™,i5-13500TE
Intel®,Core™,i5-13505H
Intel®,Core™,i5-1350P
Intel®,Core™,i5-1350PE
Intel®,Core™,i5-13600
Intel®,Core™,i5-13600H
Intel®,Core™,i5-13600HE
Intel®,Core™,i5-13600HX
Intel®,Core™,i5-13600K
Intel®,Core™,i5-13600KF
Intel®,Core™,i5-13600T
Intel®,Core™,i5-14400
Intel®,Core™,i5-14400F
Intel®,Core™,i5-14400T
Intel®,Core™,i5-14500
Intel®,Core™,i5-14500T
Intel®,Core™,i5-14600
Intel®,Core™,i5-14600K
Intel®,Core™,i5-14600KF
Intel®,Core™,i5-14600T
Intel®,Core™,i5-8200Y
Intel®,Core™,i5-8210Y
Intel®,Core™,i5-8250U
Intel®,Core™,i5-8257U
Intel®,Core™,i5-8259U
Intel®,Core™,i5-8260U
Intel®,Core™,i5-8265U
Intel®,Core™,i5-8269U
Intel®,Core™,i5-8279U
Intel®,Core™,i5-8300H
Intel®,Core™,i5-8305G
Intel®,Core™,i5-8310Y
Intel®,Core™,i5-8350U
Intel®,Core™,i5-8365U
Intel®,Core™,i5-8365UE
Intel®,Core™,i5-8400
Intel®,Core™,i5-8400B
Intel®,Core™,i5-8400H
Intel®,Core™,i5-8400T
Intel®,Core™,i5-8500
Intel®,Core™,i5-8500B
Intel®,Core™,i5-8500T
Intel®,Core™,i5-8600
Intel®,Core™,i5-8600K
Intel®,Core™,i5-8600T
Intel®,Core™,i5-9300H
Intel®,Core™,i5-9300HF
Intel®,Core™,i5-9400
Intel®,Core™,i5-9400F
Intel®,Core™,i5-9400H
Intel®,Core™,i5-9400T
Intel®,Core™,i5-9500
Intel®,Core™,i5-9500E
Intel®,Core™,i5-9500F
Intel®,Core™,i5-9500T
Intel®,Core™,i5-9500TE
Intel®,Core™,i5-9600
Intel®,Core™,i5-9600K
Intel®,Core™,i5-9600KF
Intel®,Core™,i5-9600T
Intel®,Core™,i7-10510U
Intel®,Core™,i7-10510Y
Intel®,Core™,i7-1060G7
Intel®,Core™,i7-10610U
Intel®,Core™,i7-1065G7
Intel®,Core™,i7-1068G7
Intel®,Core™,i7-1068NG7
Intel®,Core™,i7-10700
Intel®,Core™,i7-10700E
Intel®,Core™,i7-10700F
Intel®,Core™,i7-10700K
Intel®,Core™,i7-10700KF
Intel®,Core™,i7-10700T
Intel®,Core™,i7-10700TE
Intel®,Core™,i7-10710U
Intel®,Core™,i7-10750H
Intel®,Core™,i7-10810U
Intel®,Core™,i7-10850H
Intel®,Core™,i7-10870H
Intel®,Core™,i7-10875H
Intel®,Core™,i7-11370H
Intel®,Core™,i7-11375H
Intel®,Core™,i7-11390H
Intel®,Core™,i7-11600H
Intel®,Core™,i7-1160G7
Intel®,Core™,i7-1165G7
Intel®,Core™,i7-11700
Intel®,Core™,i7-11700F
Intel®,Core™,i7-11700K
Intel®,Core™,i7-11700KF
Intel®,Core™,i7-11700T
Intel®,Core™,i7-11800H
Intel®,Core™,i7-1180G7
Intel®,Core™,i7-11850H
Intel®,Core™,i7-11850HE
Intel®,Core™,i7-1185G7
Intel®,Core™,i7-1185G7E
Intel®,Core™,i7-1185GRE
Intel®,Core™,i7-1195G7
Intel®,Core™,i7-1250U
Intel®,Core™,i7-1255U
Intel®,Core™,i7-1255UL
Intel®,Core™,i7-1260P
Intel®,Core™,i7-1260U
Intel®,Core™,i7-12650H
Intel®,Core™,i7-12650HX
Intel®,Core™,i7-1265U
Intel®,Core™,i7-1265UE
Intel®,Core™,i7-1265UL
Intel®,Core™,i7-12700
Intel®,Core™,i7-12700E
Intel®,Core™,i7-12700F
Intel®,Core™,i7-12700H
Intel®,Core™,i7-12700HL
Intel®,Core™,i7-12700K
Intel®,Core™,i7-12700KF
Intel®,Core™,i7-12700T
Intel®,Core™,i7-12700TE
Intel®,Core™,i7-1270P
Intel®,Core™,i7-1270PE
Intel®,Core™,i7-12800H
Intel®,Core™,i7-12800HE
Intel®,Core™,i7-12800HL
Intel®,Core™,i7-12800HX
Intel®,Core™,i7-1280P
Intel®,Core™,i7-12850HX
Intel®,Core™,i7-1355U
Intel®,Core™,i7-1360P
Intel®,Core™,i7-13620H
Intel®,Core™,i7-13650HX
Intel®,Core™,i7-1365U
Intel®,Core™,i7-1365UE
Intel®,Core™,i7-13700
Intel®,Core™,i7-13700E
Intel®,Core™,i7-13700F
Intel®,Core™,i7-13700H
Intel®,Core™,i7-13700HX
Intel®,Core™,i7-13700K
Intel®,Core™,i7-13700KF
Intel®,Core™,i7-13700T
Intel®,Core™,i7-13700TE
Intel®,Core™,i7-13705H
Intel®,Core™,i7-1370P
Intel®,Core™,i7-1370PE
Intel®,Core™,i7-13790F
Intel®,Core™,i7-13800H
Intel®,Core™,i7-13800HE
Intel®,Core™,i7-13850HX
Intel®,Core™,i7-14700
Intel®,Core™,i7-14700F
Intel®,Core™,i7-14700K
Intel®,Core™,i7-14700KF
Intel®,Core™,i7-14700T
Intel®,Core™,i7-7800X
Intel®,Core™,i7-7820HQ[1]
Intel®,Core™,i7-7820X
Intel®,Core™,i7-8086K
Intel®,Core™,i7-8500Y
Intel®,Core™,i7-8550U
Intel®,Core™,i7-8557U
Intel®,Core™,i7-8559U
Intel®,Core™,i7-8565U
Intel®,Core™,i7-8569U
Intel®,Core™,i7-8650U
Intel®,Core™,i7-8665U
Intel®,Core™,i7-8665UE
Intel®,Core™,i7-8700
Intel®,Core™,i7-8700B
Intel®,Core™,i7-8700K
Intel®,Core™,i7-8700T
Intel®,Core™,i7-8705G
Intel®,Core™,i7-8706G
Intel®,Core™,i7-8709G
Intel®,Core™,i7-8750H
Intel®,Core™,i7-8809G
Intel®,Core™,i7-8850H
Intel®,Core™,i7-9700
Intel®,Core™,i7-9700E
Intel®,Core™,i7-9700F
Intel®,Core™,i7-9700K
Intel®,Core™,i7-9700KF
Intel®,Core™,i7-9700T
Intel®,Core™,i7-9700TE
Intel®,Core™,i7-9750H
Intel®,Core™,i7-9750HF
Intel®,Core™,i7-9800X
Intel®,Core™,i7-9850H
Intel®,Core™,i7-9850HE
Intel®,Core™,i7-9850HL
Intel®,Core™,i9-10850K
Intel®,Core™,i9-10885H
Intel®,Core™,i9-10900
Intel®,Core™,i9-10900E
Intel®,Core™,i9-10900F
Intel®,Core™,i9-10900K
Intel®,Core™,i9-10900KF
Intel®,Core™,i9-10900T
Intel®,Core™,i9-10900TE
Intel®,Core™,i9-10900X
Intel®,Core™,i9-10920X
Intel®,Core™,i9-10940X
Intel®,Core™,i9-10980HK
Intel®,Core™,i9-10980XE
Intel®,Core™,i9-11900
Intel®,Core™,i9-11900F
Intel®,Core™,i9-11900H
Intel®,Core™,i9-11900K
Intel®,Core™,i9-11900KF
Intel®,Core™,i9-11900T
Intel®,Core™,i9-11950H
Intel®,Core™,i9-11980HK
Intel®,Core™,i9-12900
Intel®,Core™,i9-12900E
Intel®,Core™,i9-12900F
Intel®,Core™,i9-12900H
Intel®,Core™,i9-12900HK
Intel®,Core™,i9-12900HX
Intel®,Core™,i9-12900K
Intel®,Core™,i9-12900KF
Intel®,Core™,i9-12900KS
Intel®,Core™,i9-12900T
Intel®,Core™,i9-12900TE
Intel®,Core™,i9-12950HX
Intel®,Core™,i9-13900
Intel®,Core™,i9-13900E
Intel®,Core™,i9-13900F
Intel®,Core™,i9-13900H
Intel®,Core™,i9-13900HK
Intel®,Core™,i9-13900HX
Intel®,Core™,i9-13900K
Intel®,Core™,i9-13900KF
Intel®,Core™,i9-13900KS
Intel®,Core™,i9-13900T
Intel®,Core™,i9-13900TE
Intel®,Core™,i9-13905H
Intel®,Core™,i9-13950HX
Intel®,Core™,i9-13980HX
Intel®,Core™,i9-14900
Intel®,Core™,i9-14900F
Intel®,Core™,i9-14900K
Intel®,Core™,i9-14900KF
Intel®,Core™,i9-14900T
Intel®,Core™,i9-7900X
Intel®,Core™,i9-7920X
Intel®,Core™,i9-7940X
Intel®,Core™,i9-7960X
Intel®,Core™,i9-7980XE
Intel®,Core™,i9-8950HK
Intel®,Core™,i9-9820X
Intel®,Core™,i9-9880H
Intel®,Core™,i9-9900
Intel®,Core™,i9-9900K
Intel®,Core™,i9-9900KF
Intel®,Core™,i9-9900KS
Intel®,Core™,i9-9900T
Intel®,Core™,i9-9900X
Intel®,Core™,i9-9920X
Intel®,Core™,i9-9940X
Intel®,Core™,i9-9960X
Intel®,Core™,i9-9980HK
Intel®,Core™,i9-9980XE
Intel®,Core™,m3-8100Y
Intel®,Core™,Ultra 5-125H
Intel®,Core™,Ultra 5-125U
Intel®,Core™,Ultra 5-134U
Intel®,Core™,Ultra 5-135H 
Intel®,Core™,Ultra 5-135U
Intel®,Core™,Ultra 7-155H
Intel®,Core™,Ultra 7-155U
Intel®,Core™,Ultra 7-164U
Intel®,Core™,Ultra 7-165H
Intel®,Core™,Ultra 7-165U
Intel®,Core™,Ultra 7 165U
Intel®,Core™,Ultra 9-185H
Intel®,Pentium®,Gold 4417U
Intel®,Pentium®,Gold 4425Y
Intel®,Pentium®,Gold 5405U
Intel®,Pentium®,Gold 6405U
Intel®,Pentium®,Gold 6500Y
Intel®,Pentium®,Gold 6805
Intel®,Pentium®,Gold 7505
Intel®,Pentium®,Gold 8500
Intel®,Pentium®,Gold 8505
Intel®,Pentium®,Gold G5400
Intel®,Pentium®,Gold G5400T
Intel®,Pentium®,Gold G5420
Intel®,Pentium®,Gold G5420T
Intel®,Pentium®,Gold G5500
Intel®,Pentium®,Gold G5500T
Intel®,Pentium®,Gold G5600
Intel®,Pentium®,Gold G5600E
Intel®,Pentium®,Gold G5600T
Intel®,Pentium®,Gold G5620
Intel®,Pentium®,Gold G6400
Intel®,Pentium®,Gold G6400E
Intel®,Pentium®,Gold G6400T
Intel®,Pentium®,Gold G6400TE
Intel®,Pentium®,Gold G6405
Intel®,Pentium®,Gold G6405T
Intel®,Pentium®,Gold G6500
Intel®,Pentium®,Gold G6500T
Intel®,Pentium®,Gold G6505
Intel®,Pentium®,Gold G6505T
Intel®,Pentium®,Gold G6600
Intel®,Pentium®,Gold G6605
Intel®,Pentium®,Gold G7400
Intel®,Pentium®,Gold G7400E
Intel®,Pentium®,Gold G7400T
Intel®,Pentium®,Gold G7400TE
Intel®,Pentium®,J6426
Intel®,Pentium®,N6415
Intel®,Pentium®,Silver J5005[2]
Intel®,Pentium®,Silver J5040
Intel®,Pentium®,Silver N5000[2]
Intel®,Pentium®,Silver N5030
Intel®,Pentium®,Silver N6000
Intel®,Pentium®,Silver N6005
Intel®,Processor,N100
Intel®,Processor,N200
Intel®,Processor,N50
Intel®,Processor,N95
Intel®,Processor,N97
Intel®,Processor,U300
Intel®,Processor,U300E
Intel®,Xeon®,Bronze 3104
Intel®,Xeon®,Bronze 3106
Intel®,Xeon®,Bronze 3204
Intel®,Xeon®,Bronze 3206R
Intel®,Xeon®,D-1702
Intel®,Xeon®,D-1712TR
Intel®,Xeon®,D-1713NT
Intel®,Xeon®,D-1713NTE
Intel®,Xeon®,D-1714
Intel®,Xeon®,D-1715TER
Intel®,Xeon®,D-1718T
Intel®,Xeon®,D-1722NE
Intel®,Xeon®,D-1726
Intel®,Xeon®,D-1732TE
Intel®,Xeon®,D-1733NT
Intel®,Xeon®,D-1735TR
Intel®,Xeon®,D-1736
Intel®,Xeon®,D-1736NT
Intel®,Xeon®,D-1739
Intel®,Xeon®,D-1746TER
Intel®,Xeon®,D-1747NTE
Intel®,Xeon®,D-1748TE
Intel®,Xeon®,D-1749NT
Intel®,Xeon®,D-2712T
Intel®,Xeon®,D-2733NT
Intel®,Xeon®,D-2738
Intel®,Xeon®,D-2752NTE
Intel®,Xeon®,D-2752TER
Intel®,Xeon®,D-2753NT
Intel®,Xeon®,D-2766NT
Intel®,Xeon®,D-2775TE
Intel®,Xeon®,D-2776NT
Intel®,Xeon®,D-2779
Intel®,Xeon®,D-2786NTE
Intel®,Xeon®,D-2795NT
Intel®,Xeon®,D-2796NT
Intel®,Xeon®,D-2796TE
Intel®,Xeon®,D-2798NT
Intel®,Xeon®,D-2799
Intel®,Xeon®,E-2104G
Intel®,Xeon®,E-2124
Intel®,Xeon®,E-2124G
Intel®,Xeon®,E-2126G
Intel®,Xeon®,E-2134
Intel®,Xeon®,E-2136
Intel®,Xeon®,E-2144G
Intel®,Xeon®,E-2146G
Intel®,Xeon®,E-2174G
Intel®,Xeon®,E-2176G
Intel®,Xeon®,E-2176M
Intel®,Xeon®,E-2186G
Intel®,Xeon®,E-2186M
Intel®,Xeon®,E-2224
Intel®,Xeon®,E-2224G
Intel®,Xeon®,E-2226G
Intel®,Xeon®,E-2226GE
Intel®,Xeon®,E-2234
Intel®,Xeon®,E-2236
Intel®,Xeon®,E-2244G
Intel®,Xeon®,E-2246G
Intel®,Xeon®,E-2254ME
Intel®,Xeon®,E-2254ML
Intel®,Xeon®,E-2274G
Intel®,Xeon®,E-2276G
Intel®,Xeon®,E-2276M
Intel®,Xeon®,E-2276ME
Intel®,Xeon®,E-2276ML
Intel®,Xeon®,E-2278G
Intel®,Xeon®,E-2278GE
Intel®,Xeon®,E-2278GEL
Intel®,Xeon®,E-2286G
Intel®,Xeon®,E-2286M
Intel®,Xeon®,E-2288G
Intel®,Xeon®,Gold 5115
Intel®,Xeon®,Gold 5118
Intel®,Xeon®,Gold 5119T
Intel®,Xeon®,Gold 5120
Intel®,Xeon®,Gold 5120T
Intel®,Xeon®,Gold 5122
Intel®,Xeon®,Gold 5215
Intel®,Xeon®,Gold 5215L
Intel®,Xeon®,Gold 5215M
Intel®,Xeon®,Gold 5217
Intel®,Xeon®,Gold 5218
Intel®,Xeon®,Gold 5218B
Intel®,Xeon®,Gold 5218N
Intel®,Xeon®,Gold 5218R
Intel®,Xeon®,Gold 5218T
Intel®,Xeon®,Gold 5220
Intel®,Xeon®,Gold 5220R
Intel®,Xeon®,Gold 5220S
Intel®,Xeon®,Gold 5220T
Intel®,Xeon®,Gold 5222
Intel®,Xeon®,Gold 5315Y
Intel®,Xeon®,Gold 5317
Intel®,Xeon®,Gold 5318N
Intel®,Xeon®,Gold 5318S
Intel®,Xeon®,Gold 5318Y
Intel®,Xeon®,Gold 5320
Intel®,Xeon®,Gold 5320T
Intel®,Xeon®,Gold 5415+
Intel®,Xeon®,Gold 5416S
Intel®,Xeon®,Gold 5418Y
Intel®,Xeon®,Gold 5420+
Intel®,Xeon®,Gold 6126
Intel®,Xeon®,Gold 6126F
Intel®,Xeon®,Gold 6126T
Intel®,Xeon®,Gold 6128
Intel®,Xeon®,Gold 6130
Intel®,Xeon®,Gold 6130F
Intel®,Xeon®,Gold 6130T
Intel®,Xeon®,Gold 6132
Intel®,Xeon®,Gold 6134
Intel®,Xeon®,Gold 6136
Intel®,Xeon®,Gold 6138
Intel®,Xeon®,Gold 6138F
Intel®,Xeon®,Gold 6138P
Intel®,Xeon®,Gold 6138T
Intel®,Xeon®,Gold 6140
Intel®,Xeon®,Gold 6142
Intel®,Xeon®,Gold 6142F
Intel®,Xeon®,Gold 6144
Intel®,Xeon®,Gold 6146
Intel®,Xeon®,Gold 6148
Intel®,Xeon®,Gold 6148F
Intel®,Xeon®,Gold 6150
Intel®,Xeon®,Gold 6152
Intel®,Xeon®,Gold 6154
Intel®,Xeon®,Gold 6208U
Intel®,Xeon®,Gold 6209U
Intel®,Xeon®,Gold 6210U
Intel®,Xeon®,Gold 6212U
Intel®,Xeon®,Gold 6222V
Intel®,Xeon®,Gold 6226
Intel®,Xeon®,Gold 6226R
Intel®,Xeon®,Gold 6230
Intel®,Xeon®,Gold 6230N
Intel®,Xeon®,Gold 6230R
Intel®,Xeon®,Gold 6230T
Intel®,Xeon®,Gold 6234
Intel®,Xeon®,Gold 6238
Intel®,Xeon®,Gold 6238L
Intel®,Xeon®,Gold 6238M
Intel®,Xeon®,Gold 6238R
Intel®,Xeon®,Gold 6238T
Intel®,Xeon®,Gold 6240
Intel®,Xeon®,Gold 6240L
Intel®,Xeon®,Gold 6240M
Intel®,Xeon®,Gold 6240R
Intel®,Xeon®,Gold 6240Y
Intel®,Xeon®,Gold 6242
Intel®,Xeon®,Gold 6242R
Intel®,Xeon®,Gold 6244
Intel®,Xeon®,Gold 6246
Intel®,Xeon®,Gold 6246R
Intel®,Xeon®,Gold 6248
Intel®,Xeon®,Gold 6248R
Intel®,Xeon®,Gold 6250
Intel®,Xeon®,Gold 6250L
Intel®,Xeon®,Gold 6252
Intel®,Xeon®,Gold 6252N
Intel®,Xeon®,Gold 6254
Intel®,Xeon®,Gold 6256
Intel®,Xeon®,Gold 6258R
Intel®,Xeon®,Gold 6262V
Intel®,Xeon®,Gold 6312U
Intel®,Xeon®,Gold 6314U
Intel®,Xeon®,Gold 6326
Intel®,Xeon®,Gold 6330
Intel®,Xeon®,Gold 6330N
Intel®,Xeon®,Gold 6334
Intel®,Xeon®,Gold 6336Y
Intel®,Xeon®,Gold 6338
Intel®,Xeon®,Gold 6338N
Intel®,Xeon®,Gold 6338T
Intel®,Xeon®,Gold 6342
Intel®,Xeon®,Gold 6346
Intel®,Xeon®,Gold 6348
Intel®,Xeon®,Gold 6354
Intel®,Xeon®,Gold 6416H
Intel®,Xeon®,Gold 6418H
Intel®,Xeon®,Gold 6430
Intel®,Xeon®,Gold 6438Y+
Intel®,Xeon®,Gold 6442Y
Intel®,Xeon®,Platinum 8153
Intel®,Xeon®,Platinum 8156
Intel®,Xeon®,Platinum 8158
Intel®,Xeon®,Platinum 8160
Intel®,Xeon®,Platinum 8160F
Intel®,Xeon®,Platinum 8160T
Intel®,Xeon®,Platinum 8164
Intel®,Xeon®,Platinum 8168
Intel®,Xeon®,Platinum 8170
Intel®,Xeon®,Platinum 8171M
Intel®,Xeon®,Platinum 8176
Intel®,Xeon®,Platinum 8176F
Intel®,Xeon®,Platinum 8180
Intel®,Xeon®,Platinum 8253
Intel®,Xeon®,Platinum 8256
Intel®,Xeon®,Platinum 8260
Intel®,Xeon®,Platinum 8260L
Intel®,Xeon®,Platinum 8260M
Intel®,Xeon®,Platinum 8260Y
Intel®,Xeon®,Platinum 8268
Intel®,Xeon®,Platinum 8270
Intel®,Xeon®,Platinum 8272CL
Intel®,Xeon®,Platinum 8276
Intel®,Xeon®,Platinum 8276L
Intel®,Xeon®,Platinum 8276M
Intel®,Xeon®,Platinum 8280
Intel®,Xeon®,Platinum 8280L
Intel®,Xeon®,Platinum 8280M
Intel®,Xeon®,Platinum 8351N
Intel®,Xeon®,Platinum 8352M
Intel®,Xeon®,Platinum 8352S
Intel®,Xeon®,Platinum 8352V
Intel®,Xeon®,Platinum 8352Y
Intel®,Xeon®,Platinum 8358
Intel®,Xeon®,Platinum 8358P
Intel®,Xeon®,Platinum 8360Y
Intel®,Xeon®,Platinum 8362
Intel®,Xeon®,Platinum 8368
Intel®,Xeon®,Platinum 8368Q
Intel®,Xeon®,Platinum 8380
Intel®,Xeon®,Platinum 8452Y
Intel®,Xeon®,Platinum 8460Y+
Intel®,Xeon®,Platinum 8468
Intel®,Xeon®,Platinum 8470
Intel®,Xeon®,Platinum 8480+
Intel®,Xeon®,Platinum 8490H
Intel®,Xeon®,Platinum 9221
Intel®,Xeon®,Platinum 9222
Intel®,Xeon®,Platinum 9242
Intel®,Xeon®,Platinum 9282
Intel®,Xeon®,Silver 4108
Intel®,Xeon®,Silver 4109T
Intel®,Xeon®,Silver 4110
Intel®,Xeon®,Silver 4112
Intel®,Xeon®,Silver 4114
Intel®,Xeon®,Silver 4114T
Intel®,Xeon®,Silver 4116
Intel®,Xeon®,Silver 4116T
Intel®,Xeon®,Silver 4208
Intel®,Xeon®,Silver 4209T
Intel®,Xeon®,Silver 4210
Intel®,Xeon®,Silver 4210R
Intel®,Xeon®,Silver 4210T
Intel®,Xeon®,Silver 4214
Intel®,Xeon®,Silver 4214R
Intel®,Xeon®,Silver 4214Y
Intel®,Xeon®,Silver 4215
Intel®,Xeon®,Silver 4215R
Intel®,Xeon®,Silver 4216
Intel®,Xeon®,Silver 4309Y
Intel®,Xeon®,Silver 4310
Intel®,Xeon®,Silver 4310T
Intel®,Xeon®,Silver 4314
Intel®,Xeon®,Silver 4316
Intel®,Xeon®,Silver 4410T
Intel®,Xeon®,Silver 4410Y
Intel®,Xeon®,Silver 4416+
Intel®,Xeon®,W-10855M
Intel®,Xeon®,W-10885M
Intel®,Xeon®,W-11055M
Intel®,Xeon®,W-11155MLE
Intel®,Xeon®,W-11155MRE
Intel®,Xeon®,W-11555MLE
Intel®,Xeon®,W-11555MRE
Intel®,Xeon®,W-11855M
Intel®,Xeon®,W-11865MLE
Intel®,Xeon®,W-11865MRE
Intel®,Xeon®,W-11955M
Intel®,Xeon®,W-1250
Intel®,Xeon®,W-1250E
Intel®,Xeon®,W-1250P
Intel®,Xeon®,W-1250TE
Intel®,Xeon®,W-1270
Intel®,Xeon®,W-1270E
Intel®,Xeon®,W-1270P
Intel®,Xeon®,W-1270TE
Intel®,Xeon®,W-1290
Intel®,Xeon®,W-1290E
Intel®,Xeon®,W-1290P
Intel®,Xeon®,W-1290T
Intel®,Xeon®,W-1290TE
Intel®,Xeon®,W-1350
Intel®,Xeon®,W-1350P
Intel®,Xeon®,W-1370
Intel®,Xeon®,W-1370P
Intel®,Xeon®,W-1390
Intel®,Xeon®,W-1390P
Intel®,Xeon®,W-1390T
Intel®,Xeon®,W-2102
Intel®,Xeon®,W-2104
Intel®,Xeon®,W-2123
Intel®,Xeon®,W-2125
Intel®,Xeon®,W-2133
Intel®,Xeon®,W-2135
Intel®,Xeon®,W-2145
Intel®,Xeon®,W-2155
Intel®,Xeon®,W-2175
Intel®,Xeon®,W-2195
Intel®,Xeon®,W-2223
Intel®,Xeon®,W-2225
Intel®,Xeon®,W-2235
Intel®,Xeon®,W-2245
Intel®,Xeon®,W-2255
Intel®,Xeon®,W-2265
Intel®,Xeon®,W-2275
Intel®,Xeon®,W-2295
Intel®,Xeon®,W-3175X
Intel®,Xeon®,W-3223
Intel®,Xeon®,W-3225
Intel®,Xeon®,W-3235
Intel®,Xeon®,W3-2423
Intel®,Xeon®,W3-2425
Intel®,Xeon®,W3-2435
Intel®,Xeon®,W-3245
Intel®,Xeon®,W-3245M
Intel®,Xeon®,W-3265
Intel®,Xeon®,W-3265M
Intel®,Xeon®,W-3275
Intel®,Xeon®,W-3275M
Intel®,Xeon®,W-3323
Intel®,Xeon®,W-3335
Intel®,Xeon®,W-3345
Intel®,Xeon®,W-3365
Intel®,Xeon®,W-3375
Intel®,Xeon®,W5-2445
Intel®,Xeon®,W5-2455X
Intel®,Xeon®,W5-2465X
Intel®,Xeon®,W5-3423
Intel®,Xeon®,W5-3425
Intel®,Xeon®,W5-3433
Intel®,Xeon®,W5-3435X
Intel®,Xeon®,W7-2475X
Intel®,Xeon®,W7-2495X
Intel®,Xeon®,W7-3445
Intel®,Xeon®,W7-3455
Intel®,Xeon®,W7-3465X
Intel®,Xeon®,W9-3475X
Intel®,Xeon®,W9-3495X
Qualcomm®,Snapdragon™,Snapdragon 850[1]
Qualcomm®,Snapdragon™,Snapdragon 7c
Qualcomm®,Snapdragon™,Snapdragon 7c Gen 2
Qualcomm®,Snapdragon™,Snapdragon 7c+ Gen 3
Qualcomm®,Snapdragon™,Snapdragon 8c
Qualcomm®,Snapdragon™,Snapdragon 8cx
Qualcomm®,Snapdragon™,Snapdragon 8cx Gen 2
Qualcomm®,Snapdragon™,Snapdragon 8cx Gen 3
Qualcomm®,Qualcomm®,QCM6490
Qualcomm®,Qualcomm®,QCS6490
Qualcomm®,Qualcomm®,QCM5430
Qualcomm®,Qualcomm®,QCS5430
Qualcomm®,Snapdragon™,Microsoft SQ1
Qualcomm®,Snapdragon™,Microsoft SQ2
Qualcomm®,Snapdragon™,Microsoft SQ3
"@ | ConvertFrom-Csv -Header Manufacturer, Series, Model


# Retrieve the processor name
$Proc = (Get-CimInstance -ClassName Win32_Processor).name

# Retrieve TPM information
$tpm = Get-Tpm

# Check if TPM is present, ready, and version 2.0 or higher
$ostpm = $tpm.tpmpresent -and $tpm.TpmReady -and ($tpm.ManufacturerVersionFull20 -ge "2.0")

# Check if the processor is in the list of supported models
$osprocessor = $Models | Where-Object { $Proc -like "*$($_.Model)*" }

# Check if the operating system is 64-bit
$os64bit = [Environment]::Is64BitOperatingSystem

# Determine if the processor is supported
$processorCheck = if ($osprocessor) { "Supported" } else { "Unsupported" }

# Debugging information
Write-Host "TPM Present: $($tpm.tpmpresent)"
Write-Host "TPM Ready: $($tpm.TpmReady)"
Write-Host "TPM Version: $($tpm.ManufacturerVersionFull20)"
Write-Host "Processor: $Proc"
Write-Host "Processor Check: $processorCheck"
Write-Host "64-bit OS: $os64bit"


# Output the results
if ($ostpm -and ($processorCheck -eq "Supported") -and $os64bit) {
    Write-Host " "
    Write-Host " * * * SUPPORTED Hardware is present for Windows 11 * * * "
} else {
    Write-Host "$(if(-not $ostpm){"- TPM Fail -"}) $(if($processorCheck -eq "Unsupported"){"- CPU Fail -"}) $(if(-not $os64bit){"- 64 Bit OS Fail- "})"
    Write-Host " "
    Write-Host " * * * INCOMPATIBLE Hardware with Windows 11 * * * "
    Exit 1001
}
`

#### Status, WaveBrowser/OneLaunch
##### TAKES A WHILE - Detects *indicators* of WaveBrowser or OneLaunch software
`
#!PS
#timeout=90000
$p='OneLaunch|One Launch|WaveBrowser|Wave Browser'; $r=@((Get-ChildItem C:\Users -Directory|?{$_.Name -notin 'Public','Default','Default User','All Users','WDAGUtilityAccount'}|%{Join-Path $_.FullName 'AppData'})+'C:\ProgramData')|?{Test-Path $_}|%{Get-ChildItem $_ -Recurse -Force -ErrorAction SilentlyContinue}|?{$_.FullName -notlike 'C:\ProgramData\DattoAV\Endpoint Protection SDK\common\*' -and $_.Name -match $p}|Select @{N='Type';E={if($_.PSIsContainer){'Folder'}else{'File'}}},FullName; if($r){$r|Format-Table -AutoSize -Wrap}else{'No matches found'}
`

#### Tool - Ultimate Windows Utility
##### Run in PowerShell during Remote Session - Debloat and Win Feature Managment tool
`
iwr -useb https://christitus.com/win | iex
`

#### U-AD, *Bulk AD Pw Reset
##### Multi-Step - Most commonly used for ZenMed - Changes the password for all users in a specific folder (OU)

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
Get-ADUser -Filter * -SearchBase $OUPath | ForEach-Object { Set-ADAccountPassword -Identity $_ -NewPassword $NewPassword -Reset; Set-ADUser -Identity $_ -ChangePasswordAtLogon $false; Write-Host "Password reset for $($_.SamAccountName)" }
`

#### U-AD, Disable
##### Replace 'USERnameHERE' - disables active directory user account so nobody can login to it
`
#!PS
$userID = "USERnameHERE"; Disable-ADAccount -Identity $userID; $user = Get-ADUser -Identity $userID -Properties Enabled; if ($user.Enabled -eq $false) { Write-Host "SUCCESS. $userID disabled." } else { Write-Host "FAILED. $userID still enabled." }
`

#### U-AD, List All
##### Alphabetical list by Last name (Columns: Last | First | User)
`
#!PS
#maxlength=1000000
Get-ADUser -Filter * -Properties GivenName, Surname, SamAccountName | Select-Object @{Name='Surname';Expression={$_.Surname}}, @{Name='GivenName';Expression={$_.GivenName}}, SamAccountName | Sort-Object Surname, GivenName
`

#### U-AD, PW Expiration True/False
##### Replace USERNAME, set to $true if you want it to expire
`
#!PS
Import-Module ActiveDirectory; Start-Sleep -Seconds 2; Set-ADUser -Identity "USERNAME" -PasswordNeverExpires $false
`

#### U-AD, Reset PW w/Perm (CAUTION)
##### Replace 'USER' and 'PassWORD' - Whatever password you set will be their password, no prompt to change
`
#!PS
$username = "USER"; $newPassword = "PassWORD"; Set-ADAccountPassword -Identity $username -NewPassword (ConvertTo-SecureString -AsPlainText $newPassword -Force) -Reset; Set-ADUser -Identity $username -ChangePasswordAtLogon $false
`

#### U-AD, Reset PW w/Temp
##### Replace 'USER' and 'PassWORD' - User forced to change PW on 1st login
`
#!PS
$username = "USER"; $newPassword = "PassWORD"; Set-ADAccountPassword -Identity $username -NewPassword (ConvertTo-SecureString -AsPlainText $newPassword -Force) -Reset; Set-ADUser -Identity $username -ChangePasswordAtLogon $true
`

#### U-AD, Unlock
##### Replace 'USERnameHERE' - unlocks active directory user account
`
#!PS
$userIdentity = "USERnameHERE"; Unlock-ADAccount -Identity $userIdentity; $user = Get-ADUser -Identity $userIdentity -Properties LockedOut; if ($user.LockedOut -eq $false) { Write-Host "SUCCESS. $userIdentity unlocked." } else { Write-Host "FAILED. $userIdentity still locked." }
`

#### U-Local, Create Admin
##### Substitute BOTH mentions of 'USER' and substitute P@$$W0RD - creates local admin user
`
net user USER POSSWARD /add && net localgroup administrators /add USER
`

#### U-Local, Disable
##### Replace USER - disables local user account so nobody can login to it
`
net user USER /active:NO
`

#### U-Local, Set PW Never Expire
##### Change "USER" - commonly for local admin passwords given to CEO's
`
#!PS
Set-LocalUser -Name "USER" -PasswordNeverExpires $true
`

#### U-Local, Unlock
##### Replace USER - unlocks local user account
`
net user USER /active:YES
`