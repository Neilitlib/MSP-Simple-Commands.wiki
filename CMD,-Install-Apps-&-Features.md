## Active Directory Lightweight Directory Services – Windows Feature 
### PS
`Get-WindowsOptionalFeature -Online | Where-Object {$_.FeatureName -like "*AD LDS*"}; if ($?) { Write-Host "Command succeeded" } else { Write-Host "Command failed" } `

## Active Directory Domain Services – Optional Windows Feature 
### CLI
Install: DISM /Online /Add-Capability /CapabilityName:Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0 
Check Status: DISM.exe /Online /Get-CapabilityInfo /CapabilityName:Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0 

## Adobe  
### PS  

`$folderPath = "C:\apps"; if(!(Test-Path -Path $folderPath )) { New-Item -ItemType directory -Path $folderPath }; Invoke-WebRequest -Uri ftp://ftp.adobe.com/pub/adobe/reader/win/AcrobatDC/2001320064/AcroRdrDC2001320064_en_US.exe -OutFile C:\apps\AcroRdrDC2001320064_en_US.exe; Start-Process -FilePath "C:\apps\AcroRdrDC2001320064_en_US.exe" -ArgumentList "--silent --install"  `

## Chrome 
### PS

`$folderPath = "C:\apps"; if(!(Test-Path -Path $folderPath )) { New-Item -ItemType directory -Path $folderPath }; Invoke-WebRequest -Uri http://dl.google.com/chrome/install/latest/chrome_installer.exe -OutFile C:\apps\chrome_installer.exe; Start-Process -FilePath "C:\apps\chrome_installer.exe" -ArgumentList "/silent /install" ` 

## RingCentral
### PS

`$folderPath = "C:\apps"; if(!(Test-Path -Path $folderPath )) { New-Item -ItemType directory -Path $folderPath }; Invoke-WebRequest -Uri https://app.ringcentral.com/download/RingCentral.exe -OutFile C:\apps\RingCentral.exe; Start-Process -FilePath "C:\apps\RingCentral.exe" -ArgumentList "/silent /install"  `

## Teams for Work/School  
### PS  

`$folderPath = "C:\apps"; if(!(Test-Path -Path $folderPath )) { New-Item -ItemType directory -Path $folderPath }; Get-AppxPackage MicrosoftTeams* | Remove-AppxPackage; Invoke-WebRequest -Uri https://statics.teams.cdn.office.net/production-windows/1.6.00.22378/TeamsSetup.exe -OutFile C:\apps\TeamsSetup.exe; Start-Process -FilePath "C:\apps\TeamsSetup.exe" -ArgumentList "-s" -Wait`  

Libre Office   
PS
$LibreOfficeUri = "https://downloadarchive.documentfoundation.org/libreoffice/old/7.3.7.2/win/x86_64/LibreOffice_7.3.7.2_Win_x64.msi"; $LibreOfficeInstaller = "$env:TEMP\LibreOffice.msi"; Invoke-WebRequest -Uri $LibreOfficeUri -OutFile $LibreOfficeInstaller; Start-Process -FilePath "msiexec.exe" -ArgumentList "/i $LibreOfficeInstaller /quiet" -Wait  

Write-Output "INFO: Setting Libre Office as default app for ALL CURRENT-EXISTING USERS (NOT Future-New Users), to handle old & new Word, Excel, and PowerPoint file formats"; $WordRegKey = "Registry::HKEY_CLASSES_ROOT\.doc"; $ExcelRegKey = "Registry::HKEY_CLASSES_ROOT\.xls"; $PowerPointRegKey = "Registry::HKEY_CLASSES_ROOT\.ppt"; $WordRegKeyX = "Registry::HKEY_CLASSES_ROOT\.docx"; $ExcelRegKeyX = "Registry::HKEY_CLASSES_ROOT\.xlsx"; $PowerPointRegKeyX = "Registry::HKEY_CLASSES_ROOT\.pptx"; if (!(Test-Path $WordRegKey)) { New-Item -Path $WordRegKey -Force | Out-Null }; Set-ItemProperty -Path $WordRegKey -Name "(Default)" -Value "LibreOffice.WriterDocument.1"; if (!(Test-Path $ExcelRegKey)) { New-Item -Path $ExcelRegKey -Force | Out-Null }; Set-ItemProperty -Path $ExcelRegKey -Name "(Default)" -Value "LibreOffice.CalcDocument.1"; if (!(Test-Path $PowerPointRegKey)) { New-Item -Path $PowerPointRegKey -Force | Out-Null }; Set-ItemProperty -Path $PowerPointRegKey -Name "(Default)" -Value "LibreOffice.ImpressDocument.1"; if (!(Test-Path $WordRegKeyX)) { New-Item -Path $WordRegKeyX -Force | Out-Null }; Set-ItemProperty -Path $WordRegKeyX -Name "(Default)" -Value "LibreOffice.WriterDocument.1"; if (!(Test-Path $ExcelRegKeyX)) { New-Item -Path $ExcelRegKeyX -Force | Out-Null }; Set-ItemProperty -Path $ExcelRegKeyX -Name "(Default)" -Value "LibreOffice.CalcDocument.1"; if (!(Test-Path $PowerPointRegKeyX)) { New-Item -Path $PowerPointRegKeyX -Force | Out-Null }; Set-ItemProperty -Path $PowerPointRegKeyX -Name "(Default)" -Value "LibreOffice.ImpressDocument.1"; Write-Output "INFO: Done!" 


FreeFileSync  
PS  

$folderPath = "C:\apps"; if(!(Test-Path -Path $folderPath )) { New-Item -ItemType directory -Path $folderPath }; $filePath = Join-Path -Path $folderPath -ChildPath "FreeFileSync_13.0_Windows_Setup.exe"; Invoke-WebRequest -Uri https://freefilesync.org/download/FreeFileSync_13.0_Windows_Setup.exe -OutFile $filePath; Start-Process -FilePath $filePath -ArgumentList "/install" 

FileZilla   
PS   

$folderPath = "C:\apps"; if(!(Test-Path -Path $folderPath )) { New-Item -ItemType directory -Path $folderPath }; Invoke-WebRequest -Uri https://download.filezilla-project.org/client/FileZilla_3.65.0_win64-setup.exe -OutFile C:\apps\FileZilla_3.65.0_win64-setup.exe; Start-Process -FilePath "C:\apps\FileZilla_3.65.0_win64-setup.exe" -ArgumentList "/silent /install"  

FireFox 
PS

$folderPath = "C:\apps"; if(!(Test-Path -Path $folderPath )) { New-Item -ItemType directory -Path $folderPath }; $uri = "https://download.mozilla.org/?product=firefox-latest&os=win64&lang=en-US"; $filePath = Join-Path -Path $folderPath -ChildPath "Firefox.exe"; Invoke-WebRequest -Uri $uri -OutFile $filePath; Start-Process -FilePath $filePath -ArgumentList "-ms" 

 

 

ScreenConnect - Staging 
 
#!PS 
$folderPath = "C:\apps"; if(!(Test-Path -Path $folderPath )) { New-Item -ItemType directory -Path $folderPath }; $uri = "http://support.olivebranchit.com/Bin/ConnectWiseControl.ClientSetup.msi?h=support.olivebranchit.com&p=8041&k=BgIAAACkAABSU0ExAAgAAAEAAQCVpElsrcjrbNzIaSn4Q56GtiSfbjqIfdAWGoDXBgdY%2BWT%2B6ssQycaznOYxsHC1%2FXJpG77jTZjBt5To12n9QD2FjgqdTfiBWlnhrZk%2Fgijb%2BGOdtPYLUr4TFTM%2BedNa0s6BlR%2BP0GWmSJXO%2BUdBXIlIHpOvuUa3ef9LGGShvc1Lua8grQeXzYAXSMWnY7JocTHr859%2Bkwe2h2jotVtlg6WF1AtPiN5CehfPq8Rf0yy%2BU09lhTx8dHW7jv2cNujDddYCQLGjka3tmqtiI0MNXUsKC7LdgMgVuvABLAVGc3mv6a84ndl1sbyN3tlnyTlgIsK76t9GV7E9%2BKx9bG1kr2zn&e=Access&y=Guest&t=&c=Staging&c=&c=&c=&c=&c=&c=&c="; $filePath = Join-Path -Path $folderPath -ChildPath "ConnectWiseControl.ClientSetup.msi"; Invoke-WebRequest -Uri $uri -OutFile $filePath; Start-Process -FilePath $filePath -ArgumentList "-qn" 

  

 

Visio Pro 2019 

  

#!PS  

$folderPath = "C:\apps"; if(!(Test-Path -Path $folderPath )) { New-Item -ItemType directory -Path $folderPath }; $uri = "https://officecdn.microsoft.com/db/492350f6-3a01-4f97-b9c0-c7c6ddf67d60/media/en-US/VisioPro2019Retail.img"; Invoke-WebRequest -Uri $uri -OutFile C:\apps\VisioPro2019Retail.img  

  

(then manually mount and install the *.exe)  

  

  

Zultys ZAC  

  

#!PS  

$folderPath = "C:\apps"; if(!(Test-Path -Path $folderPath )) { New-Item -ItemType directory -Path $folderPath }; Invoke-WebRequest -Uri https://mirror.zultys.biz/ZAC/ZAC_x64-8.4.23.exe -OutFile C:\apps\ZAC_x64-8.4.23.exe; Start-Process -FilePath "C:\apps\ZAC_x64-8.4.23.exe" -ArgumentList "/silent /install"  