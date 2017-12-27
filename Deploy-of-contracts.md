**Attention! This is not required for remote geth instance only for instance that set up from scratch**

***

**Environment demands:**
- Make sure that you have synced local instance [Instructions here](https://github.com/bitpopulous/populous-smartcontracts/wiki/Setup-geth-instance)
- Make sure that you have prepared account [Prepare geth account](https://github.com/bitpopulous/populous-smartcontracts/wiki/Prepare-geth-account-for-contracts-deploy)

***
“Deploying” the contacts means compile and send them to the Ethereum network. During testing we use the “Ropsten” test network so we’re not trading with real money. There is also a package called TestRPC which allows for local testing. This guide will focus on using Ropsten though as it’s well tested.

### Step by step instructions

1. Install Truffle globally with `npm install -g truffle`
2. Clone the repo and cd to repo dir
3. Edit `truffle.js` to setup your node's configuration (it's not required for local instance, only if plan to deploy on remote server)
4. `truffle compile` - this command compile all `.sol` contracts from `contracts` directory to `build/contracts` directory, as output you get `.json` representation for each `.sol` contract. **Notice: on this stage `networks` object is empty and can't be used by eth packages**
5. `truffle deploy --network ropsten` - will deploy compiled contracts to the system and fill in `networks` object in `json` file with deploy info

For default truffle config and ropsten network, networks entry should looks like this
```
 "3": {
      "events": {},
      "links": {},
      "address": "0xc0cdc8d81dd1ff9c650a00fa93f165ab0a7c9053" // address should be another
    }
```
