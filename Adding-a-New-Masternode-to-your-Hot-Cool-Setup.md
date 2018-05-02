1. Create a new address on your cool wallet. In this example we are adding **mn01**
2. Send the 2,000,000 LINDA to the wallet and wait for 15 confirmations
3. From the Debug console run
```
masternode outputs
```
4. Open your masternode.conf file to update the new output value.
* Windows: %AppData%\Linda 
* Mac: /Users/<username>/Library/Applicataion\ Data/Linda
* Linux: ~/.Linda
```
mn00 result-from-masternode-genkey result-from-masternode-outputs <1,0>
mn01 result-from-masternode-genkey result-from-masternode-outputs <1,0>
```
5. From your Debug Console run the following
```
masternode start-alias mn01 'your-wallet-passphrase'
```
**NB: You do NOT want to run masternode start-many because your masternodes will then loose their place in the ranking.**