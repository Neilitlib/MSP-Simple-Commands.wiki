### Prerequisite Steps
(https://github.com/Neilitlib/MSP-Simple-Commands/wiki/GUIDE-365-PowerShell-Prerequisites)

### Mailbox Access & SendAs Permissions
> PS

1. `Import-Module ExchangeOnlineManagement; Connect-ExchangeOnline`

2. `Add-MailboxPermission -Identity "Mailbox@Domain.COM" -User "User@Domain.COM" -AccessRights FullAccess -InheritanceType All -AutoMapping:$true; Add-RecipientPermission "Mailbox@Domain.COM" -Trustee "User@Domain.COM" -AccessRights SendAs -Confirm:$false; Disconnect-AzureAD`

> Change _**both**_ instances of `Mailbox@Domain.COM` to the inbox you want your target user to access & send as

> Change _**both**_ instances of `User@Domain.COM` to the target user that needs access & send as capability

 ***
These commands together grant full access to a mailbox and allow the user to send messages as the mailbox:
1. `Add-MailboxPermission -Identity "Mailbox@Domain.COM" -User "User@Domain.COM" -AccessRights FullAccess -InheritanceType All -AutoMapping:$true`¹²³⁴: This command grants "User@Domain.COM" full access to "Mailbox@Domain.COM". The `-AutoMapping:$true` parameter automatically maps the mailbox to the user's Outlook profiles.

2. `Add-RecipientPermission "Mailbox@Domain.COM" -Trustee "User@Domain.COM" -AccessRights SendAs -Confirm:$false`⁸[^10^]: This command grants "User@Domain.COM" the SendAs permission for "Mailbox@Domain.COM" without asking for confirmation. The SendAs permission allows a user to send messages as if they came directly from the mailbox⁸.

3. `Disconnect-AzureAD`⁵⁶⁷: This command disconnects the current session from an Azure Active Directory tenant⁵⁶⁷.

Please replace `"Mailbox@Domain.COM"` and `"User@Domain.COM"` with the actual email addresses. Remember to handle all permissions and access controls with care to maintain the security and integrity of your systems.