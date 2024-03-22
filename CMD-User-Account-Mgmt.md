# Domain User (ACTIVE DIRECTORY)
> PS
### - Create & Set Password
Syntax: `New-ADUser -Name "John Doe" -GivenName John -Surname Doe -SamAccountName jdoe -UserPrincipalName jdoe@domain.com -Enabled $true -AccountPassword (ConvertTo-SecureString "AmazeB@11$" -AsPlainText -Force)`

_Now the user "jdoe" has been created with the password "AmazeB@11$"_

_They have a display name of John Doe_

_Their UserPrincipalName may be either jdoe@domain.com -or- jdoe@domain.local depending on your environment_

### - Create & Change Password
Syntax: `New-ADUser -Name "John Doe" -GivenName John -Surname Doe -SamAccountName jdoe -UserPrincipalName jdoe@domain.local -Enabled $true -AccountPassword (ConvertTo-SecureString "Welcome1!" -AsPlainText -Force) -ChangePasswordAtLogon $true`

_**User MUST CHANGE PASSWORD from Welcome1! at first login (otherwise same as above)**_


### - Delete
Syntax: `Remove-ADUser -Identity jdoe -Confirm:$false`

_Now the user "jdoe" is sad_ 😒 

### - Password Reset/Change
Syntax: `Set-ADAccountPassword -Identity "UsersName" -NewPassword (ConvertTo-SecureString -AsPlainText "NewPasswordHere" -Force) -Reset`

_Replace "**UsersName**" and "**NewPasswordHere**" with your desired username and password_

### - Simple Locked List
Type: `Search-ADAccount -LockedOut | Select-Object -Property SamAccountName`

![image](https://github.com/Neilitlib/MSP-Simple-Commands/assets/156208958/e1b4b462-3c58-49db-be8f-1fb81c2e9d42)

### - Unlock/Lock
Syntax: `Unlock-ADaccount -Identity UserNameHere`

Syntax: `Lock-ADAccount -Identity UserNameHere`

Example: `Unlock-ADaccount -Identity ITdomainAdmin` || `Lock-ADAccount -Identity ITdomainAdmin`

_Now the IT Domain Admin account is unlocked || now the IT Domain Admin is sad_ 😒

* Unlock tickets made easy || Employee terminations made easy

### - Very Detailed Locked List
Type: `Search-ADAccount -LockedOut`

![image](https://github.com/Neilitlib/MSP-Simple-Commands/assets/156208958/110c445b-26d7-4c5e-8321-23f019f07b54)



***

# Local User (WORKGROUP)
> CLI
### - Create/Delete
Syntax:  `net user username password /add`

Syntax: `net user username /delete`

Example: `net user ITperson SuperSecret /add` || `net user ITperson /delete`

_Now "ITperson" can have a local login with the password "SuperSecret" || now "ITperson" is sad_ 😒


### - Password Reset/Change
Syn:  `net user username newpassword`

Ex: `net user ITperson PrevPassGotHacked`

_Now user "ITperson" can have a login with their new password "PrevPassGotHacked"_


### - Admin Rights
#### * Grant/Revoke (USER)
Syn: `net localgroup administrators /add username`

Syn: `net localgroup administrators /delete username`

Ex: `net localgroup administrators /add ITperson` || `/delete ITperson`

_Now user "ITperson" was granted admin rights || had admin rights revoked_

#### * Grant/Revoke (GROUP)
Syn: `net localgroup administrators "User Group Name" /add`

Syn: `net localgroup administrators "User Group Name" /delete`

Ex: `net localgroup administrators "domain users" /add` || `"domain users /delete`

_Now all "Domain Users" were granted admin rights || had admin rights revoked_

#### * Grant/Revoke (AZURE EMAIL)
Syn: `net localgroup administrators /add "AzureAD\employee@company.com"`

Syn: `net localgroup administrators /delete "AzureAD\employee@company.com"`

Ex: `net localgroup administrators /add "azuread\ITperson@MSPcompany.com"` || `/delete "azuread\ITperson@MSPcompany.com"`

_Now if the Azure-bound device is accessed by ITperson@MSPcompany.com they will have admin rights || won't have admin rights_