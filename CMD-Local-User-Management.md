### Create local user 
> CLI
> `net user DesiredUsername DesiredPassword /add`

* EX: `net user John Welcome1 /add`

### Create local admin
> CLI

`net user _DesiredUsername_ _DesiredPassword_ /add && net localgroup administrators /add _DesiredUsername_`

* EX: `net user John Welcome1 /add && 