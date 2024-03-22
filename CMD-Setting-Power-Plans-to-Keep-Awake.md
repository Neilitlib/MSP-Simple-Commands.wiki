* Useful for keeping the computers awake on wall-power for remote support.

> CLI

`POWERCFG -change -hibernate-timeout-ac 0 && POWERCFG -change -standby-timeout-ac 0`

> Most MSPs will benefit from this 1st suggested command, it prevents hibernation and standby if plugged in/charging

***
* POWERCFG -Change -monitor-timeout-ac 60 
* POWERCFG -CHANGE -monitor-timeout-dc 15 
* POWERCFG -CHANGE -disk-timeout-ac 45 
* POWERCFG -CHANGE -disk-timeout-dc 15 
* POWERCFG -CHANGE -standby-timeout-ac 30 
* POWERCFG -CHANGE -standby-timeout-dc 10 
* POWERCFG -CHANGE -hibernate-timeout-ac 15 
* POWERCFG -CHANGE -hibernate-timeout-dc 5

***
The commands are used to adjust power settings on a Windows system.
* They set the time of inactivity (no user input) after which certain actions are taken, such as turning off the monitor or hard disk, or putting the system into standby or hibernate mode.
* The settings differ based on whether the system is running on AC power (plugged in) or DC power (battery).
* Changes may require a system restart and can be overridden by other settings or policies.