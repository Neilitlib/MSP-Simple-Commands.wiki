Remove McAffee 

Invoke-WebRequest -Uri "https://download.mcafee.com/molbin/iss-loc/SupportTools/MCPR/MCPR.exe" -OutFile "$($env:temp)\mcpr.exe"
    $hash = Get-FileHash "$($env:temp)\mcpr.exe"
    $signerhash = Get-AuthenticodeSignature "$($env:temp)\mcpr.exe"
    if ($hash.Hash -eq "EBE35EED514B72AC550F98F9B225FEC9A2D6C6929E5DE66B37952EFF293D2A2C" -and $signerhash.Status -eq "Valid") {        
        Start-Process "$($env:Programfiles)\7-Zip\7z.exe" -ArgumentList "x $($env:temp)\mcpr.exe -aoa -o$($env:temp)\mcpr" -passthru -Wait -NoNewWindow
        Set-Location "$($env:temp)\mcpr\`$TEMP\`$_0_"
        Write-Host "Starting to remove Mcafee"
        $programArg= "-p StopServices,MFSY,PEF,MXD,CSP,Sustainability,MOCP,MFP,APPSTATS,Auth,EMproxy,FWdiver,HW,MAS,MAT,MBK,MCPR,McProxy,McSvcHost,VUL,MHN,MNA,MOBK,MPFP,MPFPCU,MPS,SHRED,MPSCU,MQC,MQCCU,MSAD,MSHR,MSK,MSKCU,MWL,NMC,RedirSvc,VS,REMEDIATION,MSC,YAP,TRUEKEY,LAM,PCB,Symlink,SafeConnect,MGS,WMIRemover,RESIDUE -v -s"
        $process = Start-Process ".\mccleanup.exe" -ArgumentList $ProgramArg -passthru -Wait -NoNewWindow