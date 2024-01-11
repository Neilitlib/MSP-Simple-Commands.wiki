### Prerequisite Steps
(https://github.com/Neilitlib/MSP-Simple-Commands/wiki/GUIDE-365-PowerShell-Prerequisites)

### Set Specific Password
> PS

1. `Import-Module AzureAD; Connect-AzureAD`

2. `$securePassword = ConvertTo-SecureString "TypePASSWORDhere" -AsPlainText -Force; Set-AzureADUserPassword -ObjectId 'User@Domain.COM' -Password $securePassword; Write-Output "The specified password has been set"; Disconnect-AzureAD`

> Replace `TypePASSWORDhere` with the desired password (must meet complexity requirements)

> Replace `User@Domain.COM` with the target user's address

### Set Random Password & Display On Screen
> PS

1. `Import-Module AzureAD; Connect-AzureAD`

2. `$randomPassword = (Get-Random -InputObject ([char[]]"ABCDEFGHIJKLMNOPQRSTUVWXYZ")) + ((Get-Random -InputObject ([char[]]"abcdefghijklmnopqrstuvwxyz") -Count 2) -join "") + ((Get-Random -InputObject ([char[]]"0123456789") -Count 5) -join ""); $newPassword = ConvertTo-SecureString $randomPassword -AsPlainText -Force; Set-AzureADUserPassword -ObjectId 'User@Domain.COM' -Password $newPassword; Write-Output "$randomPassword"; Disconnect-AzureAD`

> Replace `User@Domain.COM` with the target user's address

***
This PowerShell script performs the following actions:
1. **Generates a random password in the `Xyz12345` format**: The `$randomPassword` variable is assigned a string that consists of:
   - One randomly chosen uppercase letter from A to Z.
   - Two randomly chosen lowercase letters from a to z.
   - Five randomly chosen digits from 0 to 9.
   The resulting string is a random mix of one uppercase letter, two lowercase letters, and five digits.
2. **Converts the random password to a SecureString**: The `$newPassword` variable is assigned the value of `$randomPassword` converted to a `SecureString` object. This is done using the `ConvertTo-SecureString` cmdlet with `-AsPlainText` and `-Force` parameters.
3. **Sets the password for an Azure AD user**: The `Set-AzureADUserPassword` cmdlet is used to set the password of the Azure AD user with the object ID 'User@Domain.COM' to the value of `$newPassword`.
4. **Outputs the random password**: The `Write-Output` cmdlet is used to print the value of `$randomPassword` to the console. This is the plaintext version of the password that was set for the Azure AD user.
5. **Disconnects from Azure AD**: The `Disconnect-AzureAD` cmdlet is used to terminate the current session with Azure AD.