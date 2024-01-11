#### Pre-Requisite Steps:
> PS 
> 1. `Set-ExecutionPolicy RemoteSigned -Force; Install-PackageProvider -Name NuGet -RequiredVersion 2.8.5.201 -Force; Install-Module -Name AzureAD -Force`
> 2. `Import-Module AzureAD; Connect-AzureAD`
> 3. Login with your credentials in the pop-up browser window

#### Reset Password to Random (Xxx#####)
> PS

    $randomPassword = (Get-Random -InputObject ([char[]]"ABCDEFGHIJKLMNOPQRSTUVWXYZ")) + ((Get-Random -InputObject ([char[]]"abcdefghijklmnopqrstuvwxyz") -Count 2) -join "") + ((Get-Random -InputObject ([char[]]"0123456789") -Count 5) -join ""); $newPassword = ConvertTo-SecureString $randomPassword -AsPlainText -Force; Set-AzureADUserPassword -ObjectId 'User@Domain.COM' -Password $newPassword; Write-Output "`n$randomPassword`n"; Disconnect-AzureAD