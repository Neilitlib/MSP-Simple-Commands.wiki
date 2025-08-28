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

