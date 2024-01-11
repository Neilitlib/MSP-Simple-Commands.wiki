### Create local user 
> CLI

* Format: `net user DesiredUsername DesiredPassword /add`
* Example: `net user John Welcome1 /add`

### Create local admin
> CLI

* Format: `net user DesiredUsername DesiredPassword /add && net localgroup administrators /add DesiredUsername`
* Example: `net user mspadmin MasterPA55 /add && net localgroup administrators /add mspadmin`
