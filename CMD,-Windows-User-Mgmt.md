> PS
## Unlock Domain Admin/User (ACTIVE DIRECTORY)
Syntax: `Unlock-ADaccount -Identity UserNameOfAdminOrUser

Example: Unlock-ADaccount -Identity ITdomainAdmin

_Now the IT Domain Admin account is unlocked and you can **GET BACK TO WORK!**_

***

> CLI
## Create/Delete
Syntax:  `net user username password /add`

Example: `net user ITperson SuperSecret /add`

_Now "ITperson" can have a local login with the password "SuperSecret"_

Syn: `net user username /delete`

Ex: `net user ITperson /delete`

_Now "ITperson" is sad_ 😒

## Password Change/Reset
Syn:  `net user username newpassword`

Ex: `net user ITperson PrevPassGotHacked`

_Now user "ITperson" can have a login with their new password "PrevPassGotHacked"_


## Local Admin Rights
#### Grant/Revoke (USER)
Syn: `net localgroup administrators /add username`

Syn: `net localgroup administrators /delete username`

Ex: `net localgroup administrators /add ITperson` | `/delete ITperson`

_Now user "ITperson" was granted admin rights --- had admin rights revoked_

#### Grant/Revoke (GROUP)
Syn: `net localgroup administrators "User Group Name" /add`

Syn: `net localgroup administrators "User Group Name" /delete`

Ex: `net localgroup administrators "domain users" /add` | `"domain users /delete`

_Now all "Domain Users" were granted admin rights --- had admin rights revoked_

#### Grant/Revoke (AZURE EMAIL)
Syn: `net localgroup administrators /add "AzureAD\employee@company.com"`

Ex: `net localgroup administrators /add "azuread\ITperson@MSPcompany.com"`

_Now if the Azure-bound device is accessed by ITperson@MSPcompany.com then that user will have admin rights_