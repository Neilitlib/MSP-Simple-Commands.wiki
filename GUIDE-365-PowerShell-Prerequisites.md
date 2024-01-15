* Install the necessary PowerShell modules to interact with Azure Active Directory or Office 365
* Once the modules are installed, they need to be Imported, but to not need to be re-installed every time
* Supports Multifactor Authentication logins
* Results in a list of tenants that you've logged into that you can manually remove from your PC later on
* Use Windows Sandbox to avoid a bunch of 365 accounts being listed on your PC (**_or shoot me a message if you know a string to avoid this from happening_**)

> PS
1. `Set-ExecutionPolicy RemoteSigned -Force; Install-PackageProvider -Name NuGet -RequiredVersion 2.8.5.201 -Force` 
2. `Install-Module -Name AzureAD -Force`
3. `Install-Module -Name ExchangeOnlineManagement -Force`
4. `Import-Module AzureAD; Import-Module ExchangeOnlineManagement`

# * --_**ALWAYS**_-- use the `Disconnect-AzureAD` command when you're done working. I typically include this at the end of my strings out of habbit.

***
