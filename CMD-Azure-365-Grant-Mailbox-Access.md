### Prerequisite Steps
(https://github.com/Neilitlib/MSP-Simple-Shell-Commands/wiki/GUIDE-Azure-365-PS-Prerequisites)

### Set Specific Password
> PS

`Import-Module AzureAD; Connect-AzureAD`

`Add-MailboxPermission -Identity "Mailbox@Domain.COM" -User "User@Domain.COM" -AccessRights FullAccess -InheritanceType All -AutoMapping:$true; Disconnect-AzureAD`

> Change `Mailbox@Domain.COM` to the inbox you want your target user to access

> Change `User@Domain.COM` to the target user that needs access

 