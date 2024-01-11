### Create local user 
> CLI

* Format: `net user DesiredUsername DesiredPassword /add`
* Example: `net user John Welcome1 /add`

### Create local admin
> CLI

* Format: `net user DesiredUsername DesiredPassword /add && net localgroup administrators /add DesiredUsername`
* Example: `net user MspAdmin MasterPA55 /add && net localgroup administrators /add MspAdmin`

### Change an existing local user/admin password
> CLI

* Format: `net user ExistingUsername NewPassword`
* Example: `net user John Welcome2`
* Example: `net user MspAdmin W00Tpass`

### Disable local user/admin
> CLI

* Format: `net user ExistingUsername /active:no`
* Example: `net user John /active:no`
* Example: `net user MspAdmin /active:no`

### Add/Remove "Domain Users" as local administrators
* Add: `net localgroup administrators "domain users" /add`
* Remove: `net localgroup administrators "domain users" /delete`
