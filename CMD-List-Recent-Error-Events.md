> PS

`Get-EventLog -LogName System -Newest 15 -EntryType Error | Format-Table -wrap`

> Can edit the number but keep it to a minimum (max supported is roughtly 2.1 million)