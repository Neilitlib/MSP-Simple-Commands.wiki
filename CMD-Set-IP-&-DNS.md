### Set Static IP
`netsh interface ip set address "Ethernet 2" static 192.168.50.101 255.255.255.0 192.168.0.1`

_This sets the "Ethernet 2" adapter to a static ip / mask / gateway of: 192.158.50.101 / 255.255.255.0 / 192.168.0.1_

### Set Static DNS
`netsh interface ip add dns "Ethernet 2" 192.168.50.5`

`netsh interface ip add dns "Ethernet 2" 8.8.8.8 index=2`

_This sets the "Ethernet 2" adapter to use a local IP as the Domain Name Server such as the office's main server, and google as a backup_

***

### Set Dynamic IP via DHCP
`netsh interface ip set address "Ethernet 2" dhcp"`

### Set Dynamic DNS via DHCP
`netsh interface ip set dns "Ethernet 2" dhcp`