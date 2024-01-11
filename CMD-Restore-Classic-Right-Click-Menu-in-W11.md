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
Classic/Windows 10 Style:

![image](https://github.com/Neilitlib/MSP-Simple-Commands/assets/156208958/0d656288-1783-44f6-8123-469489d194a8)

Default Windows 11 Style: 

![image](https://github.com/Neilitlib/MSP-Simple-Commands/assets/156208958/150eee40-c7e3-4ae7-aa9b-a317650e5587)

