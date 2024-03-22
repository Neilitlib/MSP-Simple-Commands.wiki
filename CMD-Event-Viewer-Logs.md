> PS

`Get-EventLog -LogName System -Newest 50 -EntryType Error | Format-Table -wrap`

_Can edit the number but keep it to a minimum like 200 to 400 (max "supported" is roughly 2.1 million)_

***
Example Output:
![image](https://github.com/Neilitlib/MSP-Simple-Commands/assets/156208958/a2a4d36c-c631-4d66-abdb-3963f5633c21)
