* Clears up disk space by deleting the browser cache for all users on a PC
* Doesn't sign users out of their websites

# Chrome:
## CLI
`powershell.exe -command "start-process powershell.exe -verb runas -argumentlist \"-executionpolicy bypass -noexit -command Remove-Item -path "'C:\Users\*\AppData\Local\Google\Chrome\User Data\Default\Cache\*'" -Recurse -Force -EA SilentlyContinue -Verbose""`

# Edge:
## CLI
`powershell.exe -command "start-process powershell.exe -verb runas -argumentlist \"-executionpolicy bypass -noexit -command Remove-Item -path "'C:\Users\*\AppData\Local\Microsoft\Edge\User Data\Default\Cache\*'" -Recurse -Force -EA SilentlyContinue -Verbose""`

***
This CLI command does the following _(it only specifies Chrome in this description but wherever you see chrome mentioned, you can safely substitute  what is being described to also apply to Edge)_.
1. It starts a new instance of PowerShell with elevated privileges (administrator rights). This is done by the `start-process powershell.exe -verb runas` part of the command.
2. It sets the execution policy to `bypass`, which means scripts will be allowed to run, and it won't exit the PowerShell after the command is run (`-noexit`).
3. It executes the `Remove-Item` cmdlet with the `-path` parameter set to `'C:\Users\*\AppData\Local\Google\Chrome\User Data\Default\Cache\*'`. This path points to the cache folder of the Google Chrome browser for all users (`*` is a wildcard that matches any string). 
4. The `-Recurse` parameter is used to remove items in all child containers of the specified path.
5. The `-Force` parameter is used to force the removal of items, even if they are read-only.
6. The `-EA SilentlyContinue` part is short for `-ErrorAction SilentlyContinue`, which means any errors that occur during the execution of the command will be silently ignored.
7. The `-Verbose` parameter is used to display detailed information about the operation performed by the cmdlet.

* In summary, this command is used to clear the cache of the Google Chrome browser for all users on the computer, and it requires administrator rights to execute. Please be aware that this will delete all cached data for all websites, which may result in longer load times for previously visited websites. Also, please use this command responsibly, as it can affect other users on the computer. Always make sure you have the necessary permissions and understand the implications of a command before running it.