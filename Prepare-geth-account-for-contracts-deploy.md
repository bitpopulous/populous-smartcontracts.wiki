**Attention! This is not required for remote geth instance only for instance that set up from scratch**

***

**Environment demands:**
- Make sure that you have synced local instance [Instructions here](https://github.com/bitpopulous/populous-smartcontracts/wiki/Setup-geth-instance)

***

So now you have set up geth instance and need to prepare your wallet for contracts deploy.

**1. run the command `geth --testnet account list`**
it's show something like this
`Account #0: {e0d535161b38457e409dc9d27598d9f7c3c509ee} keystore:///Users/apple/Library/Ethereum/testnet/keystore/UTC--2017-12-19T08-39-17.126278733Z--e0d535161b38457e409dc9d27598d9f7c3c509ee`

here we can see
- `Account #0` - account index in accounts list
- `e0d535161b38457e409dc9d27598d9f7c3c509ee` - account address, for use this address with blockchain you should add prefix `0x`. It's strangely but take it as a feature. 
- `///Users/apple/Library/Ethereum/testnet/keystore/UTC--2017-12-19T08-39-17.126278733Z--e0d535161b38457e409dc9d27598d9f7c3c509ee` - most important part, your local key file it's your login in `Ethereum` system

2. To deploy contacts to the network you need some Ether. For this we can use service like [EtherTools faucet](https://ethtools.com/ropsten/tools/faucet/). Please use Google chrome for actions listed above

3. You need to login in the system, go to ethTools login. we can use key file and password for login
 
You can get keyfile content with one of the commands
- `$ cat <path-to-your-keyfile> | pbcopy` - copy file content to buffer
- `$ cat <path-to-your-keyfile>` - output file content, you have to copy it manualy

Output should be valid  JSON with structure like this
```
{"address":"e0d535161b38457e409dc9d27598d9f7c3c509ee","crypto":{"cipher":"aes-128-ctr","ciphertext":"0f832ca28b97aa2b8f7ec1532d38a236805ec4ffd10b02c2b896b045850cb227","cipherparams":{"iv":"038f75c6b6b4dbc326bb66d9aa80f531"},"kdf":"scrypt","kdfparams":{"dklen":32,"n":262144,"p":1,"r":8,"salt":"ddeda050a5466d57fea152cbcf92dc99aae31456be2b3850c57f6514d9db8ecf"},"mac":"fa9591a546dd1516dfa62419514b3c4c9c6b576e1f297bb30c82a47d0f1f39f2"},"id":"6356b5a6-c395-4341-b78c-36b5606cda93","version":3}
```

4. After successful login go to faucet `Main navigation > Tools > faucet`

5. Here click "Choose account" button and chose your account using info from point #3

6. After account is chosen type required amount of test ether, notice that amount can't be more then `5`, so recommend to request `5`

7. wait until your request will be processed by the system and miners. I takes approx one minute  

8. After request has been processed, you can check your account balance, sync your request with you local instance will take approx 1-2 minutes, only if you have fully synced instance

9. Go to geth console, it should be launched all this time. Check your account balance with command 
`web3.fromWei(eth.getBalance("{your account address with '0x' prefix}"), "ether")`
It should output `5`

Now you are ready for deploy contracts