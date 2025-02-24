# Temporarily Set/Associate a Path with a Drive Letter
> CLI

`subst Z: C:\`

_Reverts changes on Reboot. Very useful for user-apps when user profiles are redirected to a server, but the user app needs to update and it points to C (which is actually Z for example)._

_The `subst` command in Windows is used to associate a path with a drive letter, creating a virtual drive. When you run the command `subst Z: C:\`, it creates a virtual drive `Z:` that points to the root directory of the `C:` drive. Essentially, `Z:` will act as a shortcut to `C:\`. If you navigate to `Z:`, you’ll see the contents of `C:\` as if you were directly accessing the `C:` drive. This can be useful for simplifying access to frequently used directories as well._

# Set Desktop Background
> PS

`Add-Type -TypeDefinition "using System; using System.Runtime.InteropServices; public class Wallpaper { [DllImport(\"user32.dll\", CharSet = CharSet.Auto)] public static extern int SystemParametersInfo(int uAction, int uParam, string lpvParam, int fuWinIni); }"@; $SPI_SETDESKWALLPAPER = 0x0014; $UpdateIniFile = 0x01; $SendChange = 0x02; $wallpaperPath = "C:\apps\background.jpg"; [Wallpaper]::SystemParametersInfo($SPI_SETDESKWALLPAPER, 0, $wallpaperPath, $UpdateIniFile -bor $SendChange)`

_Centered & Stretched image settings. Can use SMB to push files or Invoke-Webrequest to download them._

The PowerShell code is doing the following:

1. `Add-Type -TypeDefinition "...":` This command is used to add a new .NET type (a class, in this case) to the PowerShell session. This new type is defined by the string that follows.

2. `using System; using System.Runtime.InteropServices;`: These are using directives that allow the code to use classes from the `System` and `System.Runtime.InteropServices` namespaces without having to specify the full namespace path every time.

3. `public class Wallpaper {...}`: This defines a new public class named `Wallpaper`.

4. `[DllImport("user32.dll", CharSet = CharSet.Auto)]`: This is an attribute that tells .NET to import a function (`SystemParametersInfo`) from an unmanaged DLL (`user32.dll`). `CharSet.Auto` tells .NET to use the appropriate character set for the DLL.

5. `public static extern int SystemParametersInfo(int uAction, int uParam, string lpvParam, int fuWinIni);`: This is the declaration of the `SystemParametersInfo` function. This function is used to change various system parameters, one of which is the desktop wallpaper.

6. `$SPI_SETDESKWALLPAPER = 0x0014; $UpdateIniFile = 0x01; $SendChange = 0x02;`: These lines define some constants that are used as parameters for the `SystemParametersInfo` function.

7. `$wallpaperPath = "C:\apps\background.jpg";`: This line sets the path of the wallpaper image.

8. `[Wallpaper]::SystemParametersInfo($SPI_SETDESKWALLPAPER, 0, $wallpaperPath, $UpdateIniFile -bor $SendChange)`: This line calls the `SystemParametersInfo` function with the necessary parameters to change the desktop wallpaper.

The image will be centered and stretched to fit the screen by default. However, the exact behavior might depend on your system settings. If the image does not appear as expected, you might need to adjust your system settings. Please note that you need to run this script with administrative privileges.

# Set IP & DNS
### - Set Static IP
> CLI

`netsh interface ip set address "Ethernet 2" static 192.168.50.101 255.255.255.0 192.168.0.1`

_This sets the "Ethernet 2" adapter to a static ip / mask / gateway of: 192.158.50.101 / 255.255.255.0 / 192.168.0.1_

### - Set Static DNS
`netsh interface ip add dns "Ethernet 2" 192.168.50.5`

`netsh interface ip add dns "Ethernet 2" 8.8.8.8 index=2`

_This sets the "Ethernet 2" adapter to use a local IP as the Domain Name Server such as the office's main server, and google as a backup_

***

### - Set Dynamic IP via DHCP
`netsh interface ip set address "Ethernet 2" dhcp"`

### - Set Dynamic DNS via DHCP
`netsh interface ip set dns "Ethernet 2" dhcp`





# Set IPv6 On-Off
> CLI

`powershell -command "Disable-NetAdapterBinding -Name "*" -ComponentID ms_tcpip6"`

`powershell -command "Enable-NetAdapterBinding -Name "*" -ComponentID ms_tcpip6"`


***
Here’s a breakdown:

1. `powershell -command`: This part of the command tells your system to execute the following string as a PowerShell command.
2. `Disable-NetAdapterBinding` || `Enable-NetAdapterBinding`: This is a cmdlet in PowerShell that disables || enables a binding to a network adapter.
3. `-Name "*"`: This parameter specifies the network adapter(s) to be modified. The asterisk (*) is a wildcard character that represents all network adapters.
4. `-ComponentID ms_tcpip6`: This parameter specifies the ID of the component to be disabled. The ID ms_tcpip6 corresponds to the IPv6 protocol.






# Set Power Plans to Awake
> CLI
* Useful for keeping the computers awake on wall-power for remote support.

`POWERCFG -change -hibernate-timeout-ac 0 && POWERCFG -change -standby-timeout-ac 0`

_Most MSPs will benefit from this 1st suggested command, it prevents hibernation and standby if plugged in/charging_

***
* POWERCFG -Change -monitor-timeout-ac 60 
* POWERCFG -CHANGE -monitor-timeout-dc 15 
* POWERCFG -CHANGE -disk-timeout-ac 45 
* POWERCFG -CHANGE -disk-timeout-dc 15 
* POWERCFG -CHANGE -standby-timeout-ac 30 
* POWERCFG -CHANGE -standby-timeout-dc 10 
* POWERCFG -CHANGE -hibernate-timeout-ac 15 
* POWERCFG -CHANGE -hibernate-timeout-dc 5

***
The commands are used to adjust power settings on a Windows system.
* They set the time of inactivity (no user input) after which certain actions are taken, such as turning off the monitor or hard disk, or putting the system into standby or hibernate mode.
* The settings differ based on whether the system is running on AC power (plugged in) or DC power (battery).
* Changes may require a system restart and can be overridden by other settings or policies.






# Set Remote Desktop On-Off
> CLI
### - Change Listening Port from Default 3389

_Use a different port than the default - you should avoid using the default port for better security_

`reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp" /v PortNumber /t REG_DWORD /d 58123 /f`

_Now you have to specify the port of 58123 when connecting_

### - Enable Remote Desktop for a machine

`reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f`

`netsh advfirewall firewall set rule group="remote desktop" new enable=Yes`

### - Disable Remote Desktop for a machine
`reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 1 /f`

`netsh advfirewall firewall set rule group="remote desktop" new enable=No`






# Set Win10 or Win11 R-Click Menu
> CLI

* Only applies to Windows 11 machines


### - Enable W10 Style Right Click Menu in W11

`reg.exe add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve`

_Brings back the Classic Right Click menu like W10_

### - Enable Default W11 Right Click Menu


`reg.exe delete "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}" /f`

_Undoes changes from the command above and restores the default W11 Right Click Menu_

***
Classic/Windows 10 Style (Left)

Default Windows 11 Style (Right)

![image](https://github.com/Neilitlib/MSP-Simple-Commands/assets/156208958/7bf3fb16-a313-4714-a5c7-86cafa243d14)
