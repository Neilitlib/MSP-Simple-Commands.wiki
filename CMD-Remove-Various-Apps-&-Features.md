### Remove McAfeee

| PS

`New-Item "C:\temp" -ItemType Directory
$url = "https://download.mcafee.com/molbin/iss-loc/SupportTools/MCPR/MCPR.exe"
$dest = "C:\temp\MCPR.exe" 
Invoke-WebRequest -Uri $url -OutFile $dest -verbose
start-process C:\temp\MCPR.exe -verb runas  -verbose
start-sleep -Seconds 3
stop-process -Name "McClnUI" -verbose
$tempfolder = Get-ChildItem $Env:LocalAppData\Temp\*.tmp -Recurse -Directory | 
    Where-Object {$_ | Get-Childitem -Recurse *mccleanup.exe} |
        Select-Object -First 1
Copy-Item -Path $tempfolder.fullname -Destination "C:\temp\MCPRTemp" -Recurse
cd C:\temp\MCPRtemp
.\Mccleanup.exe -p StopServices,MFSY,PEF,MXD,CSP,Sustainability,MOCP,MFP,APPSTATS,Auth,EMproxy,FWdiver,HW,MAS,MAT,MBK,MCPR,McProxy,McSvcHost,VUL,MHN,MNA,MOBK,MPFP,MPFPCU,MPS,SHRED,MPSCU,MQC,MQCCU,MSAD,MSHR,MSK,MSKCU,MWL,NMC,RedirSvc,VS,REMEDIATION,MSC,YAP,TRUEKEY,LAM,PCB,Symlink,SafeConnect,MGS,WMIRemover,RESIDUE -v -s`


`New-Item "C:\temp" -ItemType Directory
$url = "https://download.mcafee.com/molbin/iss-loc/SupportTools/MCPR/MCPR.exe"
$dest = "C:\temp\MCPR.exe" 
Invoke-WebRequest -Uri $url -OutFile $dest -verbose
start-process C:\temp\MCPR.exe -verb runas  -verbose
start-sleep -Seconds 3
stop-process -Name "McClnUI" -verbose
cd $Env:LocalAppData\Temp

$Now = Get-Date
Get-ChildItem $Env:LocalAppData\Temp\* | Where-Object { $_.LastWriteTime -gt $Now.AddSeconds(-10) } | Rename-Item -NewName "MCPRtemp" -verbose -ErrorAction SilentlyContinue


$tempfolder = Get-ChildItem $Env:LocalAppData\Temp\*.tmp -Recurse -Directory | 
    Where-Object {$_ | Get-Childitem -Recurse *mccleanup.exe} |
        Select-Object -First 1



Get-ChildItem $Env:LocalAppData\Temp\*.tmp -Recurse -Directory | Where-Object {$_ | Get-Childitem -Recurse *McCInUI.exe} | Select-Object -First 1 | ForEach-Object { Write-Host "McCInUI.exe found in folder: $($_.FullName)" } { Write-Host "McCInUI.exe not found in any subfolder of %localappdata%\Temp." }

#THIS ONE WORKS KINDA
$target_file = "McCInUI.exe"; $temp_folders = Get-ChildItem $Env:LocalAppData\Temp\*.tmp -Recurse -Directory | Where-Object { $_ | Get-Childitem -Recurse $target_file }; if ($temp_folders) { Write-Host "$target_file found in folder: $($temp_folders[0].FullName)" } else { Write-Host "$target_file not found in any subfolder of %localappdata%\Temp." }



Copy-Item -Path "$Env:LocalAppData\Temp\MCPRtemp*" -Destination "C:\temp" -Recurse
cd C:\temp\MCPRtemp
.\Mccleanup.exe -p StopServices,MFSY,PEF,MXD,CSP,Sustainability,MOCP,MFP,APPSTATS,Auth,EMproxy,FWdiver,HW,MAS,MAT,MBK,MCPR,McProxy,McSvcHost,VUL,MHN,MNA,MOBK,MPFP,MPFPCU,MPS,SHRED,MPSCU,MQC,MQCCU,MSAD,MSHR,MSK,MSKCU,MWL,NMC,RedirSvc,VS,REMEDIATION,MSC,YAP,TRUEKEY,LAM,PCB,Symlink,SafeConnect,MGS,WMIRemover,RESIDUE -v -s`