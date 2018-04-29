```
user@server:~$ Lindad setaccount an-address-of-yours new-nickname
user@server:~$ Lindad listreceivedbyaddress 0 true
user@server:~$ Lindad listaddressgroupings
user@server:~$ Lindad masternode list | grep ip-you-are-looking-for
user@server:~$ grep 'CActiveMasternode::Dseep() - SendDarkSendElectionEntryPing vin' ~/.Linda/debug.log
user@server:~$ Lindad getrawtransaction some-transaction-id-you-have
user@server:~$ Lindad sendrawtransaction output-from-getrawtransaction
```

Not technically a Lindad command but if you ever forget to add an initial space to a command with your walletpassphrase this can help remove it from history before being written to .bash_history. Use the first commend to find which entry to delete then the 2nd to delete that entry.
```
user@server:~$ history
user@server:~$ history -d 10
```