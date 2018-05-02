1. Login to your server
```
user@server:~$ ssh user@server
```

2. Clone the install scripts and run the first one
```
user@server:~$ git clone https://github.com/larsen161/Lindacoin.git
user@server:~# sh ~/Lindacoin/1.sh
```

3. Get your wallets address so you can send 2,000,000 LINDA to it
```
user@server:~$ Lindad listreceivedbyaddress 0 true
```

4. Encrypt your wallet
**NB: It’s important for this next step that you use a space ahead of this command. Your password is then not saved in the .bash_history**
```
user@server:~$  Lindad encryptwallet 'your-password-here'
```

5. Start your masternode
```
user@server:~$ Lindad masternode start 'your-wallet-passphrase'
```

6. Check that it’s running as expected
```
user@server:~$ Lindad masternode debug
```