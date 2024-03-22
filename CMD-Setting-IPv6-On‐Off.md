> PS

`powershell -command "Disable-NetAdapterBinding -Name "*" -ComponentID ms_tcpip6"`

`powershell -command "Enable-NetAdapterBinding -Name "*" -ComponentID ms_tcpip6"`


***
Here’s a breakdown:

1. `powershell -command`: This part of the command tells your system to execute the following string as a PowerShell command.
2. `Disable-NetAdapterBinding` || `Enable-NetAdapterBinding`: This is a cmdlet in PowerShell that disables || enables a binding to a network adapter.
3. `-Name "*"`: This parameter specifies the network adapter(s) to be modified. The asterisk (*) is a wildcard character that represents all network adapters.
4. `-ComponentID ms_tcpip6`: This parameter specifies the ID of the component to be disabled. The ID ms_tcpip6 corresponds to the IPv6 protocol.