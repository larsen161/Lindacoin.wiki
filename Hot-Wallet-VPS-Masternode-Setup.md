1. Login to your server and become root
```
user@server:~$ ssh user@server
```

2. Clone the install scripts and run the first one
```
user@server:~$ git clone https://github.com/larsen161/Lindacoin.git
user@server:~# sudo sh ~/Lindacoin/1.sh
```

3. After logging back in run the 2nd script
```
user@server:~# sudo sh ~/Lindacoin/2.sh
```

4. Get your wallets address so you can send 2,000,000 LINDA to it
```
user@server:~$ Lindad listreceivedbyaddress 0 true
```

5. Encrypt your wallet
**NB: It’s important for this next step that you use a space ahead of this command. Your password is then not saved in the .bash_history**
```
user@server:~$  Lindad encryptwallet 'your-password-here'
```

6. Start Lindad again and then your masternode (yes, that's a space ahead of the 2nd command)
```
user@server:~$ Lindad
user@server:~$  Lindad masternode start 'your-wallet-passphrase'
```

7. Check that it’s running as expected
```
user@server:~$ Lindad masternode debug
```