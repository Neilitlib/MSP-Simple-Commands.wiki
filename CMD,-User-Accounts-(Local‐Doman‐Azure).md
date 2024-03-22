# **__LOCAL USER__**
> CLI
### Add/Create
Syntax:  `net user username password /add`

Example: `net user ITperson SuperSecret /add`

_Now "ITperson" can have a local login with the password "SuperSecret"_

### Change/Reset PW
Syn:  `net user username newpassword`

Ex: `net user ITperson PrevPassGotHacked`

_Now user "ITperson" can have a login with their new password "PrevPassGotHacked"_


### Manage Local Admin Rights
##### Grant to Specific User
S: `net localgroup administrators /add username`

E: `net localgroup administrators /add ITperson`

_Now user "ITperson" has admin rights when they login with their new password "PrevPassGotHacked"_

#### Grant to Specific Group
S: `net localgroup administrators "User Group Name" /add`

E: `net localgroup administrators "domain users" /add`

_Now all domain users have local admin rights on this PC_

## Remove Users _and/or_ Rights
S: `net user username /delete`
S: `net user localgroup 
