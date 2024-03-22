# Domain User (ACTIVE DIRECTORY)
> PS
### - Create & Set Password
`New-ADUser -Name "John Doe" -GivenName John -Surname Doe -SamAccountName jdoe -UserPrincipalName jdoe@domain.com -Enabled $true -AccountPassword (ConvertTo-SecureString "AmazeB@11$" -AsPlainText -Force)`

_Now the user "jdoe" has been created with the password "AmazeB@11$"_

_They have a display name of John Doe_

_Their UserPrincipalName may be either jdoe@domain.com -or- jdoe@domain.local depending on your environment_

### - Create & Change Password
`New-ADUser -Name "John Doe" -GivenName John -Surname Doe -SamAccountName jdoe -UserPrincipalName jdoe@domain.local -Enabled $true -AccountPassword (ConvertTo-SecureString "Welcome1!" -AsPlainText -Force) -ChangePasswordAtLogon $true`

_**User MUST CHANGE PASSWORD from Welcome1! at first login (otherwise same as above)**_


### - Delete
`Remove-ADUser -Identity jdoe -Confirm:$false`

_Now the user "jdoe" is sad_ 😒 

### - Password Reset/Change
`Set-ADAccountPassword -Identity "UsersName" -NewPassword (ConvertTo-SecureString -AsPlainText "NewPasswordHere" -Force) -Reset`

_Replace "**UsersName**" and "**NewPasswordHere**" with your desired username and password_

### - Simple Locked List
`Search-ADAccount -LockedOut | Select-Object -Property SamAccountName`

*****_If you forget the string you can use `Search-ADAccount -LockedOut` but the list is much more detailed and cumbersom_
![image](https://github.com/Neilitlib/MSP-Simple-Commands/assets/156208958/e1b4b462-3c58-49db-be8f-1fb81c2e9d42)



### - Unlock/Lock
`Unlock-ADaccount -Identity UserNameHere`

`Lock-ADAccount -Identity UserNameHere`

Ex: `Unlock-ADaccount -Identity ITdomainAdmin` || `Lock-ADAccount -Identity ITdomainAdmin`

_Now the IT Domain Admin account is unlocked || now the IT Domain Admin is sad_ 😒

* Unlock tickets made easy || Employee terminations made easy


***

# Local User (WORKGROUP)
> CLI
### - Create/Delete
`net user username password /add`

`net user username /delete`

Ex: `net user ITperson SuperSecret /add` || `net user ITperson /delete`

_Now "ITperson" can have a local login with the password "SuperSecret" || now "ITperson" is sad_ 😒


### - Password Reset/Change
`net user username newpassword`

Ex: `net user ITperson PrevPassGotHacked`

_Now user "ITperson" can have a login with their new password "PrevPassGotHacked"_


### - Admin Rights
#### * Grant/Revoke (USER)
`net localgroup administrators /add username`

`net localgroup administrators /delete username`

Ex: `net localgroup administrators /add ITperson` || `/delete ITperson`

_Now user "ITperson" was granted admin rights || had admin rights revoked_

#### * Grant/Revoke (GROUP)
`net localgroup administrators "User Group Name" /add`

`net localgroup administrators "User Group Name" /delete`

Ex: `net localgroup administrators "domain users" /add` || `"domain users /delete`

_Now all "Domain Users" were granted admin rights || had admin rights revoked_

#### * Grant/Revoke (AZURE EMAIL)
`net localgroup administrators /add "AzureAD\employee@company.com"`

`net localgroup administrators /delete "AzureAD\employee@company.com"`

Ex: `net localgroup administrators /add "azuread\ITperson@MSPcompany.com"` || `/delete "azuread\ITperson@MSPcompany.com"`

_Now if the Azure-bound device is accessed by ITperson@MSPcompany.com they will have admin rights || won't have admin rights_