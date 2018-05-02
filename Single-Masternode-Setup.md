1. Login to your server
```
user@server:~$ ssh user@server
```

2. Create your swapfile so you have some extra memory space
```
user@server:~$ sudo fallocate -l 3G /swapfile
user@server:~$ sudo chmod 600 /swapfile
user@server:~$ sudo mkswap /swapfile
user@server:~$ sudo swapon /swapfile
user@server:~$ echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

3. Download the Linda binary and install it
```
user@server:~$ wget https://github.com/Lindacoin/Linda/releases/download/2.0.0.1/Unix.Lindad.v2.0.0.1g.tar.gz
user@server:~$ tar -xzvf Unix.Lindad.v2.0.0.1g.tar.gz -C /usr/local/bin/
```

4. Start the daemon briefly then stop after 30 seconds
```
user@server:~$ Lindad -daemon
user@server:~$ Lindad stop
```

5. Get a bootstrap file and extract it
```
user@server:~$ wget https://transfer.sh/sPC2X/linda-v2-bootstrap-2018-05-01.tar.gz 
user@server:~$ tar xvf linda-v2-bootstrap-2018-05-01.tar.gz -C ~/.Linda
```

13. Get your wallets address so you can send 2,000,000 LINDA to it
```
user@server:~$ Lindad listreceivedbyaddress 0 true
```

14. Make a key required for the masternode setup. Save this output for your Linda.conf file later in the steps
```
user@server:~$ Lindad masternode genkey
random-string-of-gibberish-is-output-here
```

15. Encrypt your wallet
NB: It’s important for this next step that you use a space ahead of this command. Your password is then not saved in the .bash_history
```
user@server:~$  Lindad encryptwallet 'your-password-here'
```

15. Get your public IP if you don’t know it
```
user@server:~$ curl ipinfo.io/ip
```

16. Edit your Linda.conf file to accommodate a masternode. It should look like this
```
user@server:~$ vi ~/.Linda/Linda.conf

rpcuser=your-rpc-user-here
rpcpassword=your-rpc-password-here
rpcport=33821
rpcallowip=127.0.0.1
daemon=1
server=1
staking=0
listenonion=0
logtimestamps=1

port=33820
masternode=1
masternodeprivkey=your-private-key-here
masternodeaddr=your-public-ip-here:33820

addnode=seed1.linda-wallet.com
addnode=seed2.linda-wallet.com
addnode=seed3.linda-wallet.com
addnode=seed4.linda-wallet.com
addnode=seed5.linda-wallet.com
addnode=seed6.linda-wallet.com
addnode=seed7.linda-wallet.com
addnode=seed8.linda-wallet.com
addnode=seed9.linda-wallet.com
addnode=seed10.linda-wallet.com
addnode=seed11.linda-wallet.com
```

18. Start your masternode
```
user@server:~$ Lindad masternode start 'your-wallet-passphrase'
```
19. Check that it’s running as expected
```
user@server:~$ Lindad masternode debug
```