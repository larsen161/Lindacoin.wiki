The following guide is the setup I've used to run multiple masternodes all within the same wallet and in a single VPS server. 

**Data after 13 days (2018-04-16 to 2018-04-29) has confirmed a 95.8% annual return across 8,000,000 coins. I have seen that the majority of the rewards have been attributed to just one of the masternodes with one not receiving any yet. The overall figures work out though so this could just to be a quirk of the setup. Or, this could mean that some of the MNs are not returning correctly. This will be updated as more data comes in.**

1. Make sure Lindad is running

`user@server:~$ Lindad -daemon`

2. Create a new wallet address and call it mn00.
```
user@server:~$ Lindad getnewaddress mn00
```

3. Send exactly 2M coins (after fees) to your addresses and wait for the confirmations. Wait for 15 confirmations using this command.

`user@server:~$ Lindad gettransaction your-txnid-of-transfer | grep confirmations`

4. Get the masternode output value for the mn00 address using the following command.
```
user@server:~$ Lindad masternode outputs
{
    "string-from-mn00-here" : "1"
}
```

5. Repeat Step 2, 3 and 4 as many times as necessary. The masternode outputs is in an unknown order so doing these one by one helps match the outputs to the masternode address.
```
user@server:~$ Lindad getnewaddress mn01
user@server:~$ Lindad gettransaction your-txnid-of-transfer | grep confirmations
user@server:~$ Lindad masternode outputs
{
    "string-from-mn-here" : "1",
    "string-from-mn-here" : "1",
}
```

6. Get the masternode key and copy the output into the value for masternodeprivkey in your notes
```
user@server:~$ Lindad masternode genkey
output-will-be-here
```
7. If you don't know your public IP, get it and save for the masternodeaddr value
```
user@server:~$ curl ipinfo.io/ip
your-ip-here
```

8. Make sure port 33820 is open by using https://www.yougetsignal.com/tools/open-ports/. If its closed you need to open it through a security group rule or firewall rule generally within your hosting account settings rather than on the server directly. GCP, AWS, [Vultr](https://www.vultr.com/?ref=7394984)

9. Encrypt your wallet. Once encryption is complete, your wallet will shutdown **NB: It’s important for this next step that you use a space (not show below) ahead of this command. Your password is then not saved in the .bash_history**

`user@server:~$ Lindad encryptwallet 'your-password-here'`

10. Replace your Linda.conf file with the following and then edit with your values:
```
user@server:~$ wget --output-document ~/.Linda/Linda.conf https://raw.githubusercontent.com/larsen161/Lindacoin/master/Linda-multimn.conf
user@server:~$ vi ~/.Linda/Linda.conf
```

11. Get the default masternode.conf file and update it with your values
```
user@server:~$ wget --output-document ~/.Linda/masternode.conf https://raw.githubusercontent.com/larsen161/Lindacoin/master/masternode.conf
user@server:~$ vi ~/.Linda/masternode.conf
```

12. Start the wallet again

`user@server:~$ Lindad`

13. Unlock your wallet - **remember to use a space ahead of Lindad so that your passphrase is not saved to .bash_history**. A single quote is needed especially when you have special characters so they are escaped correctly.

`user@server:~$  Lindad walletpassphrase 'your-wallet-passphrase' 9999999999`

14. Start the masternode

`user@server:~$ Lindad masternode start-many`

15. Check that there’s no errors. It should return successfully started masternode

`user@server:~$ Lindad masternode debug`


# Example Linda.conf file
```
rpcuser=your-user-goes-here
rpcpassword=your-password-goes-here
rpcport=33821
rpcallowip=127.0.0.1

daemon=1
server=1
staking=0
listenonion=0
logtimestamps=1

maxuploadtarget=250
listen=0
maxconnections=75

port=33820
masternode=1
masternodeaddr=your-ip-goes-here:33820
masternodeprivkey=your-string-goes-here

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