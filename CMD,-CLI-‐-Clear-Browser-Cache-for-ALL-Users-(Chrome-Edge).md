* Clears up disk space
* Doesn't sign users out of their websites

# Chrome:
powershell.exe -command "start-process powershell.exe -verb runas -argumentlist \"-executionpolicy bypass -noexit -command Remove-Item -path "'C:\Users\*\AppData\Local\Google\Chrome\User Data\Default\Cache\*'" -Recurse -Force -EA SilentlyContinue -Verbose""

# Edge:
powershell.exe -command "start-process powershell.exe -verb runas -argumentlist \"-executionpolicy bypass -noexit -command Remove-Item -path "'C:\Users\*\AppData\Local\Microsoft\Edge\User Data\Default\Cache\*'" -Recurse -Force -EA SilentlyContinue -Verbose""