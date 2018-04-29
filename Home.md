* [Introduction](https://github.com/larsen161/Lindacoin/wiki#introduction)
* [Before you start](https://github.com/larsen161/Lindacoin/wiki#before-you-start)
* [Cool wallet setup](https://github.com/larsen161/Lindacoin/wiki#cool-wallet-setup)
* [Hot wallet setup](https://github.com/larsen161/Lindacoin/wiki#hot-wallet-setup)
* [Finalising the configuration](https://github.com/larsen161/Lindacoin/wiki#finalising-the-configuration)

# Introduction
This detailed guide is a forked version from the initial one made by [NerdyUser](https://github.com/NerdyUser) for the Linda community. **It contains security enhancements, deploys a Linda.conf file and automatic bootstraping of your instance.** If you need any help, feel free to join us on Discord: https://discord.gg/SHNjQBv

# Lindacoin Hot Cool Masternode Setup Guide

## Before you start
* A Linda masternode requires 2000000 (2 million) coins, you can buy these coins at the following exchanges: https://lindacoin.com/#exchanges.
* We refer to the Hot wallet as the Masternode that is running on the VPS. We call it hot because it’s directly accessible on port TCP 33820 for 24/7 and much vulnerable than the Cool wallet. The hot wallet has a balance of zero coins and this will stay zero forever. If you follow this guide you don't need to configure port forwarding on the VPS
* We refer to the Cool wallet (a true [cold wallet](https://en.bitcoin.it/wiki/Cold_storage) has never been online) as the Windows QT software that’s installed on your home machine, safe behind a firewall. This wallet can also be run on Mac or Linux. This Linda wallet contains the 2M coins for the Masternode and doesn’t need to be on 24/7 with a static IP address. Don’t stake the wallet with the 2M coins in, it will cause the coins to split and disable your masternode.
* All masternode payouts will come in your Cool wallet (even when it isn’t online)
* Follow all provide steps exactly & read the guide first before starting

## Cool wallet setup
* Download the Windows QT software from: https://github.com/Lindacoin/Linda/releases
* Open the download file and extract the file to your desktop PC
* Open the file & next until finished
* Click on the **Receive** tab and at the bottom **New Address**. Label the address as `MN1` and press OK.
* To fast-forward the syncing process, download the bootstrap: http://bit.ly/lindabootstrap
* Shutdown your Linda wallet
* Using Explorer, go to the following path: `%AppData%\Roaming\Linda`
* Copy the files from the ZIP file directly to this location (exclude `autoBootstrap.cmd`). Replace the files in the destination if asked
* Open your Linda wallet again and copy your **MN1** address. Send EXACTLY 2000000 LINDA to this address. IF you send these coins directly from an exchange note exchange fees!
* Your wallet now needs some time (from couple of minutes to couple of hours) to sync the remaining blocks
* You will have to wait for 15 confirmations until the next steps for the Cool Masternode setup (you can continue with Hot wallet installation in the meantime)
* When your transaction has 15 confirmations, go to Help – Debug window – Console and perform 2 commands: (all lower text!)

`masternode genkey`

`masternode outputs`

* Never give out these 2 keys to anyone. Copy these 2 files to a temporary notepad file. If the “masternode outputs” shows nothing you didn’t send yourself EXACTLY 2M Linda or it isn’t confirmed yet.

## Hot wallet setup
* Rent a VPS from Vultr. Please use this referral link: https://www.vultr.com/?ref=7394984 (If you don’t have an account, you help me by using this link.)
* Order a new server:
1. Server location: Pick one, doesn’t matter
2. Server Type: Ubuntu; 16.04 x64
3. Server Size:  (25GB SSD)
4. Skip the rest
5. Press deploy now & let it install
6. Download Putty: https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
7. Open Putty & connect to the server (check Vultr dashboard for IP & password, login: root)
8. TIP 1: You can paste copied text in putty with a right click in the Putty console
9. TIP 2: When you enter (or paste) the password nothing will happen (=it stays hidden), press enter on your keyboard to continue

* Perform the following commands after you're logged into your server:

`user@server:~# git clone https://github.com/larsen161/Lindacoin.git`

`user@server:~# sh ~/Lindacoin/1.sh`

* Your VPS will reboot when the script is executed, you will get error "server unexpectedly closed network connection", press OK & wait 2 min before reconnecting. After reconnecting & logging in perform:

`user@server:~# sh ~/Lindacoin/2.sh`

* During this process you will have to press enter on your keyboard to approve the adding of the Bitcoin PPA.

```
No longer supports precise, due to its ancient gcc and Boost versions.
 More info: https://launchpad.net/~bitcoin/+archive/ubuntu/bitcoin
Press [ENTER] to continue or ctrl-c to cancel adding it
```

* You will then have to approve the firewall changes.

`Command may disrupt existing ssh connections. Proceed with operation (y|n)? y`

* Your VPS will reboot when the script is executed, you will get error "server unexpectedly closed network connect, press OK & wait 2 min before reconnecting. After reconnecting & logging in perform:

`user@server:~# sh ~/Lindacoin/3.sh`

* When this script is completed the config file will open. Update the values as required.

```
#add your own rpcuser and rpcpassword values
rpcuser=
rpcpassword=
rpcallowip=127.0.0.1

staking=1
server=1
listen=1
daemon=1
logtimestamps=1
maxconnections=256
masternode=1

#add the value generated with masternode genkey
masternodeprivkey=
```

* When finished press **ctrl+x** on your keyboard, followed by **y** and press **Enter** to save the file.
* You may see the following without being given a prompt, just hit **Enter** to get back to your shell.
```
user@server:~# Linda server starting
```

Wait 15 seconds & perform the following command to check "Blocks: xxxxx":
```
user@server:~# Lindad getinfo
```
Wait 5 minutes & perform the following command to check if the blocks are increasing:
```
user@server:~# Lindad getinfo
```
If the blocks are still the same, try the same command in 15 minutes. If it then is still the same try another bootstrap (join our Discord for help on this)

Check the public blockchain: https://prohashing.com/explorer/Lindacoin/ to see the current block, if this block is the same as the blockid you get from 'Lindad getinfo' your masternode is synced

## Finalising the configuration
* Go back to your Windows Linda software and close the wallet
* Go to the AppData folder: “%AppData%\Roaming\Linda” and edit Linda.conf to this (copy text below):

```
# change rpcuser & rpcpassword to the values that you have set in your Linda.conf file in your VPS
rpcuser=
rpcpassword=

rpcport=33821
rpcallowip=127.0.0.1
daemon=1
staking=0
server=1
listenonion=0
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

* Make a new file “masternode.conf” (no capital letters and save it as type: All Files) with the following text:
```
MNName IpVps:33820 MasternodeGenkeyCoolWallet MasternodeOutputsCoolWallet Index
```
**Example**
```
MN1 12.34.56.78:33820 S4gEs5G4eG56g4gIomOMe4g Goi7LjMjiGd80Gdsf 1
```

Save this file and open your Linda software again

Let it sync for a couple of minutes to be sure that everything is running & synced

Go to Help – Debug Window – Console and perform `masternode start-many`

You should get: `Successfully started 1 masternodes...`

## Extra validation step

* Go to your VPS

`user@server:~# Lindad masternode start`. 

If you get `masternode started remotely` your masternode is running, congrats!

Your masternode will appear in the list under **Masternodes** but this can take some time. It will also take around 1 hour for you masternode to update it stats. You can find your masternode from your Linux machine by running the following, replacing the IP with your own:

`user@server:~# Lindad masternode list | grep 1.2.3.4`

# Some more info
_Why do you need a VPS for the masternode?_

* The masternode needs to be online 24/7 with low latency
* A static IP address is required
* You need some IT knowledge (port forwarding, firewall rules, networking...) if you run the masternode at home
* Security! Every IP can be traced, if you run a masternode at home you can become an easily target for criminals (they know you have cryptocurrency)

_What happens if my VPS gets hacked?_

Because of the Hot & Cool setup your coins are safe on your own PC, if people hack your VPS the only thing they can do is converting it for their self (but they need 2M coins for that) or shutting your VPS down... So, this isn’t a big deal...

_Do I need to backup my wallets?_

If you followed this guide you don’t have to backup your VPS wallet, but you have to backup your Cool wallet 3 times and to be sure: encrypt it!! Safe every copy on different safe places.

_What is different if my Cool wallet is on Mac?_

Not much, only the location of your backend files (appdata), for the rest it’s all the same.