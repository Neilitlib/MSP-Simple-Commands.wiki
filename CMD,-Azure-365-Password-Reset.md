#### Pre-Requisite Steps:
> PS 
> 1. `Set-ExecutionPolicy RemoteSigned -Force; Install-PackageProvider -Name NuGet -RequiredVersion 2.8.5.201 -Force; Install-Module -Name AzureAD -Force`
> 2. `Import-Module AzureAD; Connect-AzureAD`
> 3. Login with your credentials in the pop-up browser window

#### Reset Password to Specified
> PS

`Set-AzureADUserPassword -ObjectId 'User@Domain.COM' -Password TypePASSWORDhere; Write-Output "`n$randomPassword`n"; Disconnect-AzureAD`

> Please replace 'User@Domain.COM' with the actual user's Object ID.

#### Reset Password to Random (Xxx####)
> PS
  
    $randomPassword = (Get-Random -InputObject ([char[]]"ABCDEFGHIJKLMNOPQRSTUVWXYZ")) + ((Get-Random -InputObject ([char[]]"abcdefghijklmnopqrstuvwxyz") -Count 2) -join "") + ((Get-Random -InputObject ([char[]]"0123456789") -Count 5) -join ""); $newPassword = ConvertTo-SecureString $randomPassword -AsPlainText -Force; Set-AzureADUserPassword -ObjectId 'User@Domain.COM' -Password $newPassword; Write-Output "`n$randomPassword`n"; Disconnect-AzureAD

_(The above code block could not be displayed with normal formatting due to the use of the ` character within the string, and the fact that this wiki uses the same character for formatting purposes)_
***
This script is written in PowerShell and it does the following:
1. Generates a random password:
    - The password starts with a random uppercase letter from A-Z.
    - Then, it adds two random lowercase letters from a-z.
    - Finally, it adds five random digits from 0-9.
2. Converts the generated password to a secure string.
3. Sets the password for a user in Azure Active Directory (Azure AD) with the Object ID 'User@Domain.COM'.
4. Outputs the generated password.
5. Disconnects from Azure AD.

Please replace 'User@Domain.COM' with the actual user's Object ID. Also, ensure you have the necessary permissions to change the user's password in Azure AD. Always handle passwords with care to ensure security. 

Here's the breakdown of the script:

```powershell
$randomPassword = (Get-Random -InputObject ([char[]]"ABCDEFGHIJKLMNOPQRSTUVWXYZ")) + ((Get-Random -InputObject ([char[]]"abcdefghijklmnopqrstuvwxyz") -Count 2) -join "") + ((Get-Random -InputObject ([char[]]"0123456789") -Count 5) -join "")
```
This line generates a random password. It first selects a random uppercase letter, then two lowercase letters, and finally five digits.

```powershell
$newPassword = ConvertTo-SecureString $randomPassword -AsPlainText -Force
```
This line converts the plaintext password into a secure string.

```powershell
Set-AzureADUserPassword -ObjectId 'User@Domain.COM' -Password $newPassword
```
This line sets the new password for the Azure AD user with the Object ID 'User@Domain.COM'.

```powershell
Write-Output "`n$randomPassword`n"
```
This line outputs the new password.

```powershell
Disconnect-AzureAD
```
This line disconnects from Azure AD. 

Remember to handle passwords securely and responsibly.


