```
user@server:~$ Lindad setaccount an-address-of-yours new-nickname
user@server:~$ Lindad listreceivedbyaddress 0 true
user@server:~$ Lindad listaddressgroupings
user@server:~$ Lindad masternode list | grep ip-you-are-looking-for
user@server:~$ grep 'CActiveMasternode::Dseep() - SendDarkSendElectionEntryPing vin' ~/.Linda/debug.log
user@server:~$ Lindad getrawtransaction some-transaction-id-you-have
user@server:~$ Lindad sendrawtransaction output-from-getrawtransaction
```