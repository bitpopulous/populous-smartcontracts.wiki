1. [EthTools](https://ethtools.com/ropsten/tools/faucet/) - need to login before use, max `5` ether per 24 hour
2. curl request to ttps://ropsten.faucet.b9lab.com/tap 
```
curl -X POST -H "Content-Type: application/json" -d '{"toWhom": "{wallet_address}"}' https://ropsten.faucet.b9lab.com/tap 
```
3. [Ropsten online faucet](http://faucet.ropsten.be:3001/) - sends 3 eth per call. You just need to paste your address on the website. Calling it too much could lead to you being blocked.