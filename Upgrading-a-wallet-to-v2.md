Upgrading a wallet to v2
Make sure to have a backup of your wallet.dat file before carrying out these steps. 

* [Linux](https://github.com/larsen161/Lindacoin/wiki/Upgrading-a-wallet-to-v2/#linux)
* [Mac](https://github.com/larsen161/Lindacoin/wiki/Upgrading-a-wallet-to-v2/#mac)
* [Windows](https://github.com/larsen161/Lindacoin/wiki/Upgrading-a-wallet-to-v2#windows)

# Linux
1. Stop your v1 wallet
```
user@server:~$ Lindad stop
```

2. Start a screen session so you can do other things whilst Linda compiles.
```
user@server:~$ screen
```

3. In case you have the old Linda folder, you can delete it. (adjust if not in your home folder)
```
user@server:~$ rm -rf ~/Linda
```

4. Get the new Linda binary and extract it to the same place as before
```
user@server:~$ wget https://github.com/Lindacoin/Linda/releases/download/2.0.0.1/Unix.Lindad.v2.0.0.1g.tar.gz
user@server:~$ tar -xzvf Unix.Lindad.v2.0.0.1g.tar.gz -C /usr/local/bin/
```
5. Remove the old files and then get the bootstrap and install it
```
user@server:~/Linda/src$ cd ~/.Linda
user@server:~/.Linda$ rm -rf database txleveldb blk0001.dat peers.dat
user@server:~/.Linda$ wget https://transfer.sh/bqhDi/linda-v2-bootstrap-2018-05-07.tar.gz
user@server:~/.Linda$ tar xvf linda-v2-bootstrap-2018-05-05.tar.gz
```
6. Startup your new Linda wallet
```
user@server:~$ Lindad -daemon 
user@server:~$ Lindad getinfo
user@server:~$ Lindad 
user@server:~$ Lindad repairwallet
```
# Mac
1. Get the unofficial Mac client - [Google Drive Link](https://drive.google.com/open?id=1C_9CZJYJirTw5DDLND6FSul-uQjEx7lg)
2. Drag the new dmg file into your Applications folder (overwrite the existing)
3. After attempting to run the wallet you'll need to open up **System Preferences > Security & Privacy** and allow the Linda wallet to **Open Anyway**. Then run the Application again.
4. After 15 seconds or so Quit the wallet
5. Open up Terminal to remove some files
```
mac:~ user$ cd ~/Library/Application\ Support/Linda/
mac:Linda user$ rm -rf database txleveldb blk0001.dat peers.dat
```
6. Get the bootstrap file and extract. Then cleanup and remove the compressed files.
```
mac:Linda user$ curl -L https://transfer.sh/bqhDi/linda-v2-bootstrap-2018-05-07.tar.gz > bootstrap.tar.gz
mac:Linda user$ tar xvf bootstrap.tar.gz
mac:Linda user$ rm bootstrap.tar.gz
```
7. Make sure you see these in the Linda.conf file, adding them if necessary by changing **cat** to **nano**
```
mac:Linda~ user$ cat Linda.conf
```
```
seednode=seed1.linda-wallet.com
seednode=seed2.linda-wallet.com
seednode=seed3.linda-wallet.com
seednode=seed4.linda-wallet.com
seednode=seed5.linda-wallet.com
seednode=seed6.linda-wallet.com
seednode=seed7.linda-wallet.com
seednode=seed8.linda-wallet.com
seednode=seed9.linda-wallet.com
seednode=seed10.linda-wallet.com
seednode=seed11.linda-wallet.com
```
8. Open up Linda again to complete the upgrade

# Windows
1. Download the latest [Windows client](https://github.com/Lindacoin/Linda/releases)
2. Bootstrap to the new blockchain by downloading [linda-v2-bootstrap-2018-05-07.tar.gz](https://transfer.sh/bqhDi/linda-v2-bootstrap-2018-05-07.tar.gz)
4. Navigate via Windows Explorer to %AppData%\Linda
    * Delete the following folders and files
    * Quick video of bootstrapping on Windows - [YouTube](https://youtu.be/P6wnRNgn0jk)
```
database
txleveldb
blk0001.dat
peers.dat
``` 
4. Extract the files to `%AppData%\Linda`
5. Run the Linda exe and wait for the wallet to sync fully