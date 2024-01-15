### Prerequisite Steps
(https://github.com/Neilitlib/MSP-Simple-Commands/wiki/GUIDE-365-PowerShell-Prerequisites)

### Mailbox Access & SendAs Permissions
> PS

1. `Install-Module ExchangeOnlineManagement; Import-Module ExchangeOnlineManagement; Connect-ExchangeOnline`

2. `Add-MailboxPermission -Identity "Mailbox@Domain.COM" -User "User@Domain.COM" -AccessRights FullAccess -InheritanceType All -AutoMapping:$true; Add-ADPermission "Mailbox@Domain.COM" -Trustee "User@Domain.COM" -AccessRights SendAs; Disconnect-AzureAD

> Change _**both**_ instances of `Mailbox@Domain.COM` to the inbox you want your target user to access

> Change _**both**_ instances of `User@Domain.COM` to the target user that needs access

 ***
These commands together grant full access to a mailbox and allow the user to send messages as the mailbox:
1. `Add-MailboxPermission -Identity "Mailbox@Domain.COM" -User "User@Domain.COM" -AccessRights FullAccess -InheritanceType All -AutoMapping:$true`: This is a PowerShell command used in Microsoft Exchange Server or Exchange Online. It grants "Full Access" permissions to the user (`User@Domain.COM`) on the mailbox (`Mailbox@Domain.COM`). The `-AutoMapping:$true` parameter allows the mailbox to be automatically mapped in the user's Outlook.
2. `Add-RecipientPermission "Mailbox@Domain.COM" -Trustee "User@Domain.COM" -AccessRights SendAs`: This command allows "User@Domain.COM" to send messages as if they came directly from "Mailbox@Domain.COM". There's no indication that the message was sent by another user.