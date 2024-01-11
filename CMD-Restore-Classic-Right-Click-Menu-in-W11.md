* Only applies to Windows 11 machines


### Enable W10 Style Right Click Menu in W11
> CLI

`reg.exe add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve`

> Brings back the Classic Right Click menu like W10

### Enable Default W11 Right Click Menu

> CLI

`reg.exe delete "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}" /f`

> Undoes changes from the command above and restores the default W11 Right Click Menu

***
Classic/Windows 10 Style (Left) -- Default Windows 11 Style (Right)

![image](https://github.com/Neilitlib/MSP-Simple-Commands/assets/156208958/7bf3fb16-a313-4714-a5c7-86cafa243d14)

