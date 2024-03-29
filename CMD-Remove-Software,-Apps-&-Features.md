# Remove McAfeee

> PS

`
New-Item "C:\temp" -ItemType Directory
$url = "https://download.mcafee.com/molbin/iss-loc/SupportTools/MCPR/MCPR.exe"
$dest = "C:\temp\MCPR.exe" 
Invoke-WebRequest -Uri $url -OutFile $dest -verbose
start-process C:\temp\MCPR.exe -verb runas  -verbose
start-sleep -Seconds 3
stop-process -Name "McClnUI" -verbose
$target_file = "McClnUI.exe"; $matching_folders = Get-ChildItem -Path "$Env:LocalAppData\Temp\*" -Recurse -File | Where-Object { $_.Name -eq $target_file }; if ($matching_folders) { Write-Host "Found $($matching_folders.Count) occurrences of $target_file in the following folders:"; foreach ($folder in $matching_folders) { Write-Host $folder.Directory.FullName } } else { Write-Host "$target_file not found in any folder within the specified directory and its subdirectories." }
Copy-Item -Path $folder.Directory.FullName -Destination "C:\temp\MCPRTemp" -Recurse
cd C:\temp\MCPRtemp
start-process $folder.Directory.Fullname\Mccleanup.exe -p StopServices,MFSY,PEF,MXD,CSP,Sustainability,MOCP,MFP,APPSTATS,Auth,EMproxy,FWdiver,HW,MAS,MAT,MBK,MCPR,McProxy,McSvcHost,VUL,MHN,MNA,MOBK,MPFP,MPFPCU,MPS,SHRED,MPSCU,MQC,MQCCU,MSAD,MSHR,MSK,MSKCU,MWL,NMC,RedirSvc,VS,REMEDIATION,MSC,YAP,TRUEKEY,LAM,PCB,Symlink,SafeConnect,MGS,WMIRemover,RESIDUE -v -s
`

This script is a PowerShell script that is designed to download and run the McAfee Consumer Product Removal (MCPR) tool, which is used to clean up any files left behind after uninstalling a McAfee product. Here's a detailed breakdown of what each line does:

1. `New-Item "C:\temp" -ItemType Directory`: This line creates a new directory at the location "C:\temp". If the directory already exists, it will not be overwritten.

2. `$url = "https://download.mcafee.com/molbin/iss-loc/SupportTools/MCPR/MCPR.exe"`: This line sets the variable `$url` to the download link for the MCPR tool.

3. `$dest = "C:\temp\MCPR.exe"`: This line sets the variable `$dest` to the desired location and filename for the downloaded file.

4. `Invoke-WebRequest -Uri $url -OutFile $dest -verbose`: This line downloads the file from the `$url` and saves it to the location specified in `$dest`.

5. `start-process C:\temp\MCPR.exe -verb runas  -verbose`: This line starts the MCPR tool with administrator privileges (`-verb runas`).

6. `start-sleep -Seconds 3`: This line pauses the script for 3 seconds. This is likely to give the MCPR tool time to start up.

7. `stop-process -Name "McClnUI" -verbose`: This line stops the process named "McClnUI", which is the user interface process for the MCPR tool.

8. The next few lines search for a file named "McClnUI.exe" in the Temp directory and its subdirectories, and if found, prints the directories where the file is located.

9. `Copy-Item -Path $folder.Directory.FullName -Destination "C:\temp\MCPRTemp" -Recurse`: This line copies the directory containing "McClnUI.exe" to a new directory "C:\temp\MCPRTemp".

10. `cd C:\temp\MCPRtemp`: This line changes the current directory to "C:\temp\MCPRtemp".

11. `.\Mccleanup.exe -p StopServices,MFSY,PEF,MXD,CSP,Sustainability,MOCP,MFP,APPSTATS,Auth,EMproxy,FWdiver,HW,MAS,MAT,MBK,MCPR,McProxy,McSvcHost,VUL,MHN,MNA,MOBK,MPFP,MPFPCU,MPS,SHRED,MPSCU,MQC,MQCCU,MSAD,MSHR,MSK,MSKCU,MWL,NMC,RedirSvc,VS,REMEDIATION,MSC,YAP,TRUEKEY,LAM,PCB,Symlink,SafeConnect,MGS,WMIRemover,RESIDUE -v -s`: This line runs the "Mccleanup.exe" executable with a long list of parameters, which likely correspond to different components of McAfee products to be cleaned up.

> Credit Source @ https://stackoverflow.com/questions/73272154/mcafee-consumer-product-removal-silent-script but their script didn't work and never successfully output the folder path of the temporary files, so they could be copied to a permanent path where they can be interacted with.

***
