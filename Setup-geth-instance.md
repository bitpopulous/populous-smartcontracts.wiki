**Use a remote `geth` server instead of setting up a local instance. It takes a long time**
[Remote geth info](https://github.com/bitpopulous/populous-smartcontracts/wiki/AWS-geth-instance-creds)
***

“Deploying” the contacts means compile and send them to the Ethereum network. During testing we use the “Ropsten” test network so we’re not trading with real money. There is also a package called TestRPC which allows for local testing. This guide will focus on using Ropsten though as it’s well tested.

To connect to Ropsten you need to run GoEthereum (geth for short) locally. 

1. Install geth on your machine click [here](https://github.com/ethereum/go-ethereum/wiki/Building-Ethereum) for the installation docs.
When running `geth` commands, use the `--testnet` flag when connecting to the Ropsten test blockchain.

2. To create local Ethereum account (wallet), run the command: `$ geth --testnet account new`
Use any password, but make sure that you remember it

3. So you have installed geth and created account under `testnet`. 
Start to sync you local instance with ethereum.
For this run the command
```
$ geth --fast --cache=1048 --testnet --unlock 0 --rpc --rpcapi "eth,net,web3,personal" --rpccorsdomain="*" --wsport 8546 --ws --wsapi "eth,net,web3,personal" --wsorigins="*" console
```
This command up rpcapi for syncing and websoket connection in parallel
This will start up the node and attach to the console. Note it will ask you for the passphrase for your wallet, simply type your password for previously created wallet (notice that type password process not displyed on console) and hit `Enter`.


4. Wait for sync is finished, this can be checked by command `eth.syncing` should return `false`, if sync is in progress it output something like this
```
{
  currentBlock: 2338011, // current progress
  highestBlock: 2345015, // last block in current chain 
  knownStates: 0,
  pulledStates: 0,
  startingBlock: 2337813
}
```

5. Once `eth.syncing` return `false` setup is complete