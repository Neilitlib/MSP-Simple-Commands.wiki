* Install the necessary PowerShell modules to interact with Azure Active Directory or Office 365
* Supports Multifactor Authentication logins
* Results in a list of tenants that you've logged into that you can manually remove from your PC later on
* Use Windows Sandbox to avoid a bunch of 365 accounts being listed on your PC (**_or shoot me a message if you know a string to avoid this from happening_**)

> PS
1. `Set-ExecutionPolicy RemoteSigned -Force; Install-PackageProvider -Name NuGet -RequiredVersion 2.8.5.201 -Force; Install-Module -Name AzureAD -Force`
2. `Import-Module AzureAD; Connect-AzureAD`
3. Log in to the desired Azure/365 tenant in the pop-up browser window that spawns from using the `Connect-AzureAD` command.
4. --_**ALWAYS**_-- use the `Disconnect-AzureAD` command when you're done working.

***
Step 1 performs the following actions:
1. `Set-ExecutionPolicy RemoteSigned -Force`: This command sets the execution policy of your PowerShell session to `RemoteSigned`. This means that any scripts that have been downloaded from the internet must have a digital signature from a trusted publisher before they can run. The `-Force` parameter suppresses the user prompt, meaning the command will execute without asking for user confirmation.
2. `Install-PackageProvider -Name NuGet -RequiredVersion 2.8.5.201 -Force`: This command installs the NuGet package provider with the specified version (2.8.5.201). NuGet is a free and open-source package manager for the Microsoft development platform. The `-Force` parameter here also suppresses the user prompt.
3. `Install-Module -Name AzureAD -Force`: This command installs the Azure Active Directory (AzureAD) module. This module allows for managing Azure Active Directory resources from PowerShell. Again, the `-Force` parameter suppresses the user prompt.
 trusted source.