Upgrading a wallet to v2
Make sure to have a backup of your wallet.dat file before carrying out these steps. 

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
user@server:~/.Linda$ wget https://transfer.sh/meqlu/linda-v2-bootstrap-2018-05-01.tar.gz
user@server:~/.Linda$ tar xvf linda-v2-bootstrap-2018-05-01.tar.gz
```
6. Startup your new Linda wallet
```
user@server:~$ Lindad -daemon 
user@server:~$ Lindad getinfo
user@server:~$ Lindad 
user@server:~$ Lindad repairwallet
```