1. Check your log file if your masternode has been running correctly
```
user@server:~$ grep 'CActiveMasternode::Dseep()' ~/.Linda/debug.log
```

2. Get a transaction and broadcast it again to the blockchain
```
user@server:~$ Lindad getrawtransaction some-transaction-id-you-have
user@server:~$ Lindad sendrawtransaction output-from-getrawtransaction
```

3. Sort the masternode list by last seen
```
user@server:~$ Lindad masternode list lastseen | sed 's/^/echo "/; s/([0-9]{10})/date -d @\1/; s/$/"/' | bash | sort -k 2`
```

4. Not technically a Lindad command but if you ever forget to add an initial space to a command with your walletpassphrase this can help remove it from history before being written to .bash_history. Use the first commend to find which entry to delete then the 2nd to delete that entry.
```
user@server:~$ history
user@server:~$ history -d 10
```

5. Change the account name of an address you have. (I've noticed this also creates a new address)
```
user@server:~$ Lindad setaccount an-address-of-yours new-accountname
```

6. List all your wallets addresses
```
user@server:~$ Lindad listreceivedbyaddress 0 true
```
7. Find if your server by IP if it's on the masternode list
```
user@server:~$ Lindad masternode list | grep ip-you-are-looking-for
```

8. Find the ranking of a masternode
```
user@server:~$ Lindad masternode list rank | grep ip-you-are-looking-for
```

9. Backup your wallet from the remote server (assumes [.ssh/config is configured](https://nerderati.com/2011/03/17/simplify-your-life-with-an-ssh-config-file/)) and place in your local home directly
```
user@server:~$ scp mymasternode:~/.Linda/wallet.dat ~/
```

Others...
```
user@server:~$ Lindad listaddressgroupings
```