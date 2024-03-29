# Remove McAfeee

> PS - DRAFT - NOT CURRENTLY WORKING

`
New-Item "C:\temp" -ItemType Directory; $url = "https://download.mcafee.com/molbin/iss-loc/SupportTools/MCPR/MCPR.exe"; $dest = "C:\temp\MCPR.exe"; Invoke-WebRequest -Uri $url -OutFile $dest -verbose; start-process C:\temp\MCPR.exe -verb runas  -verbose; start-sleep -Seconds 3; stop-process -Name "McClnUI" -verbose; $target_file = "McClnUI.exe"; $matching_folders = Get-ChildItem -Path "$Env:LocalAppData\Temp\*" -Recurse -File | Where-Object { $_.Name -eq $target_file }; if ($matching_folders) { Write-Host "Found $($matching_folders.Count) occurrences of $target_file in the following folders:"; foreach ($folder in $matching_folders) { Write-Host $folder.Directory.FullName } } else { Write-Host "$target_file not found in any folder within the specified directory and its subdirectories." }; Copy-Item -Path $folder.Directory.FullName -Destination "C:\temp\MCPRTemp" -Recurse; cd C:\temp\MCPRtemp; .\Mccleanup.exe -p StopServices,MFSY,PEF,MXD,CSP,Sustainability,MOCP,MFP,APPSTATS,Auth,EMproxy,FWdiver,HW,MAS,MAT,MBK,MCPR,McProxy,McSvcHost,VUL,MHN,MNA,MOBK,MPFP,MPFPCU,MPS,SHRED,MPSCU,MQC,MQCCU,MSAD,MSHR,MSK,MSKCU,MWL,NMC,RedirSvc,VS,REMEDIATION,MSC,YAP,TRUEKEY,LAM,PCB,Symlink,SafeConnect,MGS,WMIRemover,RESIDUE -v -s
`


> Credit Source @ https://stackoverflow.com/questions/73272154/mcafee-consumer-product-removal-silent-script but their script didn't work and never successfully output the folder path of the temporary files, so they could be copied to a permanent path where they can be interacted with.

***
