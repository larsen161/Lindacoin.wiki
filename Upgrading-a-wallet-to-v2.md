Upgrading a wallet to v2
Make sure to have a backup of your wallet.dat file before carrying out these steps. 

Stop your v1 wallet

`user@server:~$ Lindad stop`

Start a screen session so you can do other things whilst Linda compiles.

`user@server:~$ screen`

In case you have the old Linda folder, you can delete it. (adjust if not in your home folder)

`user@server:~$ rm -rf ~/Linda`

Get the new Linda source code and compile it like before. You already have the dependencies so no need to get them again. Just update them for good measure. 
```
user@server:~$ sudo apt-get update 
user@server:~$ sudo apt-get upgrade
user@server:~$ git clone https://github.com/Lindacoin/Linda
user@server:~$ cd Linda/src
user@server:~/Linda/src$ make -f makefile.unix
user@server:~/Linda/src$ sudo cp Lindad /usr/local/bin
user@server:~/Linda/src$ cd ~/.Linda
user@server:~/.Linda$ rm -rf database txleveldb blk0001.dat peers.dat
user@server:~/.Linda$ wget https://transfer.sh/meqlu/linda-v2-bootstrap-2018-04-26.tar.gz
user@server:~/.Linda$ tar xvf linda-v2-bootstrap-2018-04-26.tar.gz
user@server:~$ Lindad -daemon 
user@server:~$ Lindad getinfo
user@server:~$ Lindad 
user@server:~$ Lindad repairwallet
```