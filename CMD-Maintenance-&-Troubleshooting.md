Get-WmiObject -Class Win32_Product | Select-Object Name, Version, InstallLocation | Format-Table -AutoSize

Get-AppxPackage | Format-Table -AutoSize