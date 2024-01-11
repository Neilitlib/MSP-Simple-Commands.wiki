### Create local user 
> CLI

* Format: `net user DesiredUsername DesiredPassword /add`
* Example: `net user John Welcome1 /add`

### Create local admin
> CLI

* Format: `net user DesiredUsername DesiredPassword /add && net localgroup administrators /add DesiredUsername`
* Example: `net user MspAdmin MasterPA55 /add && net localgroup administrators /add MspAdmin`

### Change an existing local user or local admin password
> CLI

* Format: `net user ExistingUsername NewPassword`
* Example: `net user John Welcome2`
* Example: `net user MspAdmin W00Tpass`