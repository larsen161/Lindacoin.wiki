**^^^^^^^^^^^**
**Currently Being migrated to the [Ultimate Linda Setup Script](https://github.com/larsen161/Lindacoin/wiki/Ultimate-Linda-Setup-Script)**
**^^^^^^^^^^^**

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