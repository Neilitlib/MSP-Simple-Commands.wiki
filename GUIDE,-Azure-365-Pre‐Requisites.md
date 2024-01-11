* Install the necessary PowerShell modules to interact with Azure Active Directory or Office 365
* Supports Multifactor Authentication logins
* Results in a list of tenants that you've logged into that you can manually remove from your PC later on
* Use Windows Sandbox to avoid a bunch of 365 accounts being listed on your PC (**_or shoot me a message if you know a string to avoid this from happening_**)

> PS
1. `Set-ExecutionPolicy RemoteSigned -Force; Install-PackageProvider -Name NuGet -RequiredVersion 2.8.5.201 -Force; Install-Module -Name AzureAD -Force`
2. `Import-Module AzureAD; Connect-AzureAD`
3. Log in to the desired Azure/365 tenant in the pop-up browser window that spawns from using the `Connect-AzureAD` command.
4. --_**ALWAYS**_-- use the `Disconnect-AzureAD` command when you're done working.