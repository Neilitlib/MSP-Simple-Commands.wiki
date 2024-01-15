* Install the necessary PowerShell modules to interact with Azure Active Directory or Office 365
* Once the modules are installed, they need to be Imported, but to not need to be re-installed every time
* Supports Multifactor Authentication logins
* Results in a list of tenants that you've logged into that you can manually remove from your PC later on
* Use Windows Sandbox to avoid a bunch of 365 accounts being listed on your PC (**_or shoot me a message if you know a string to avoid this from happening_**)

> PS
1. `Set-ExecutionPolicy RemoteSigned -Force; Install-PackageProvider -Name NuGet -RequiredVersion 2.8.5.201 -Force; Install-Module -Name AzureAD -Force`
2. `Import-Module AzureAD; Connect-AzureAD`
3. Log in to the desired Azure/365 tenant in the pop-up browser window that spawns from using the `Connect-AzureAD` command.
# * --_**ALWAYS**_-- 

use the `Disconnect-AzureAD` command when you're done working. I typically include this at the end of my strings out of habbit.

***
Step 1 performs the following actions:
1. `Set-ExecutionPolicy RemoteSigned -Force`: This command sets the execution policy of your PowerShell session to `RemoteSigned`. This means that any scripts that have been downloaded from the internet must have a digital signature from a trusted publisher before they can run. The `-Force` parameter suppresses the user prompt, meaning the command will execute without asking for user confirmation.
2. `Install-PackageProvider -Name NuGet -RequiredVersion 2.8.5.201 -Force`: This command installs the NuGet package provider with the specified version (2.8.5.201). NuGet is a free and open-source package manager for the Microsoft development platform. The `-Force` parameter here also suppresses the user prompt.
3. `Install-Module -Name AzureAD -Force`: This command installs the Azure Active Directory (AzureAD) module. This module allows for managing Azure Active Directory resources from PowerShell. Again, the `-Force` parameter suppresses the user prompt.
 trusted source.
***
Step 2 performs the following actions:
1. `Import-Module AzureAD`: This command imports the AzureAD module into your current PowerShell session, which allows you to use the cmdlets included in the AzureAD module.
2. `Connect-AzureAD`: This command initiates a connection to Azure Active Directory. When you run this command, you'll be prompted to sign in with your Azure AD account credentials.

After running these commands, you should be able to manage your Azure Active Directory resources from your PowerShell session. Please note that you need to have the AzureAD module installed on your machine to use these commands. If it's not installed, you can install it using the `Install-Module AzureAD` command. Also, these commands might require elevated permissions (Run as Administrator) to execute successfully. Always ensure you understand the implications of a command before running it, especially when it involves changing system settings or installing new software. If you're not sure, it's a good idea to ask for help or do some research. Also, always make sure the scripts you run are from a trusted source.
***
Step 4 performs the following actions:

The `Disconnect-AzureAD` command is used to disconnect from your Azure Active Directory (Azure AD) session in PowerShell. After running this command, you will no longer be connected to Azure AD, and you won't be able to manage your Azure AD resources from your current PowerShell session until you reconnect using the `Connect-AzureAD` command.