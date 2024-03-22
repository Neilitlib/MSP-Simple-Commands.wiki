## Change Listening Port from Default 3389
> CLI

_Use a different port than the default - you should avoid using the default port for better security_

`reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" /v PortNumber /t REG_DWORD /d 58123 /f`

_Now you have to specify the port of 58123 when connecting_

## Enable Remote Desktop for a machine
> CLI

`reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f`

`netsh advfirewall firewall set rule group="remote desktop" new enable=Yes`

## Disable Remote Desktop for a machine
`reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 1 /f`

`netsh advfirewall firewall set rule group="remote desktop" new enable=No`