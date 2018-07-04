
##### Table of Contents  
* [AccessManager.sol](#accessmanagersol)
  * [AccessManager()](#accessmanager)
  * [changeServer()](#changeserver)
  * [changePopulous()](#changepopulous)
  * [isServer()](#isserver)
  * [isPopulous()](#ispopulous)

* [CurrencyToken.sol](#currencytokensol)
  * [CurrencyToken()](#currencytoken)
  * [mintTokens()](#minttokens)
  * [destroyTokens()](#destroytokens)
  * [destroyTokensFrom()](#destroytokensfrom)

* [DepositContract.sol](#depositcontractsol)
  * [depositContract()](#depositcontract)
  * [transfer()](#transfer)
  * [balanceOf()](#balanceof)

* [ERC20Token.sol](#erc20tokensol)
    * [transfer()](#transfer)
    * [transferFrom()](#transferfrom)
    * [approve()](#approve)
    * [balanceOf()](#balanceof)
    * [allowance()](#allowance)

* [Populous.sol](#populoussol)
  * [Populous()](#populous)
  * [createAddress()](#createaddress)
  * [upgradeDepositAddress()](#upgradedepositaddress)
  * [upgradeCurrency()](#upgradecurrency)
  * [createCurrency()](#createcurrency)
  * [addProvider()](#addprovider)
  * [addInvoice()](#addinvoice)
  * [withdrawPoken()](#withdrawpoken)
  * [withdrawERC20()](#withdrawerc20)

* [DataManager.sol](#datamanagersol)
  * [DataManager()](#datamanager)
  * [setDepositAddress()](#setdepositaddress)
  * [setCurrency()](#setcurrency)
  * [setBlockchainActionData()](#setblockchainactiondata)
  * [upgradeDepositAddress()](#upgradedepositaddress)
  * [setInvoice()](#setinvoice)
  * [setProvider()](#setprovider)
  * [getDepositAddress()](#getdepositaddress)
  * [getClientIdWithDepositAddress()](#getclientidwithdepositaddress)
  * [getCurrency()](#getcurrency)
  * [getCurrencySymbol()](#getcurrencysymbol)
  * [getCurrencyDetails()](#getcurrencydetails)
  * [getBlockchainActionIdData()](#getblockchainactioniddata)
  * [getActionStatus()](#getactionstatus)
  * [getInvoice()](#getinvoice)
  * [getProviderByCountryCodeCompanyNumber()](#getproviderbycountrycodecompanynumber)
  * [getProviderByUserId()](#getproviderbyuserid)
  * [getVersion()](#getblockchainactioniddata)


* [PopulousToken.sol](#populoustokensol)
  * [PopulousToken()](#populoustoken)
  * [faucet()](#faucet)

* [SafeMath.sol](#safemathsol)
  * [safeMul()](#safemul)
  * [safeSub()](#safesub)
  * [safeAdd()](#safeadd)

* [Utils.sol](#utilssol)
  * [equal()](#equal)

* [withAccessManager.sol](#withaccessmanagersol)
  * [withAccessManager()](#withaccessmanager)
  * [updateAccessManager()](#updateaccessmanager)




# **AccessManager.sol**


### **AccessManager**

```js
function AccessManager(address _server)
```
 
This method is a constructor, called when deploying the `AccessManager.sol` smart contract and sets the `server` address when the contract is deployed.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _server - The address to set as the server


**Returns**

none

**Example**


***




### **changeServer**

```js
function changeServer(address _server)
```
 
This method is called when we want to modify the `server` address that is set by the constructor.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _server – The new address to set as the server.

**Returns**

none

**Example**


***



### **changePopulous**

```js
function changePopulous(address _populous) 
```

This method is called when we want to modify the populous contract address.

**Accessibility**

Public

**Conditions**

Msg.sender address must be the same as server address in AccessManager.sol. 

**Parameters**

1.	address _populous – The address to set as populous.

**Returns**

none

**Example**

***




### **isServer**

```js
function isServer(address sender) 
```

This is a constant method called when we want to check if an address is the `_server` address set by the constructor when deploying the contract.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1.	address sender – The address to check.

**Returns**

Boolean – true/false

**Example**


***



### **isPopulous**

```js
function isPopulous(address sender)
```

This is a constant method called when we want to check if an address is the populous address set by the `changePopulous()` function.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1.	address sender – The address to check.

**Returns**

Boolean – true/false

**Example**


***





# **CurrencyToken.sol**



### **CurrencyToken**

```js
function CurrencyToken (
  address _accessManager,
  bytes32 _tokenName,
  uint8 _decimalUnits,
  bytes32 _tokenSymbol
)
```

This method is a constructor, called when deploying the `CurrencyToken.sol` smart contract and sets the `name`, `decimals` and `symbol` member variables. It also set an address for the `withAccessManager.sol` smart contract.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _accessManager - The accessManager contract address.
2. bytes32 _tokenName - The name for this token.
3. uint8 _decimalUnits - The decimal units/places the token can have.
4. bytes32 _tokenSymbol - The token's symbol, e.g., GBP.

**Returns**

none

**Example**

***



### **mintTokens**

```js
function mintTokens(uint amount)
```

This method is given `amount` of tokens to mint then it increase balance of the `populous` address which can be found in `withAccessManager.sol`. It also increases `totalSupply` of the token.

**Accessibility**

Public

**Conditions**

This method only permits only the Populous.sol smart contract to use it.

**Parameters**

1. uint amount - The amount of tokens to create.

**Returns**

none

**Example**

***





### **destroyTokens**

```js
function destroyTokens(uint amount)
```

Destroys a specified amount of tokens. The method uses a modifier from `withAccessManager.sol` smart contract to only permit the `Populous.sol smart contract to use it.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of the Populous.sol smart contract.


**Parameters**

1. uint amount - The amount of tokens to destroy.

**Returns**

1. bool - A boolean value to indicate(True/False) whether the transaction is successful or not.

**Example**

***



### **destroyTokensFrom**

```js
function destroyTokensFrom(uint amount, address from)
```

Destroys a specified amount of tokens owned by a specific user/wallet. The method uses a modifier from `withAccessManager.sol` smart contract to only permit the `Populous.sol` smart contract to use it.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of the Populous.sol smart contract.
2. The balance of the address from should not be less than the amount of tokens to be destroyed.

**Parameters**

1. uint amount - The amount of tokens to destroy.
2. address from - The owner of the tokens to be destroyed

**Returns**

1. bool - A boolean value to indicate(True/False) whether the transaction is successful or not.

**Example**

***



# **DepositContract.sol**


### **DepositContract**

```js
function DepositContract(bytes32 _clientId)
```

This method is a constructor, called when deploying the DepositContract.sol smart contract and sets the `clientId` and `manager` variable to msg.sender.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 _clientId - The client id for which a deposit contract is created.

**Returns**

none

**Example**

***





### **transfer**

```js
 function transfer(address populousTokenContract, address _to, uint256 _value)
```

This method transfers an amount or '_value' of Populous tokens from the deposit contract instance to a '_to' address/wallet.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address populousTokenContract - The address of the ERC20 token contract for PPT which implements the transfer method.
2. uint256 _value - The amount of tokens to transfer.

**Returns**

1. Boolean success - boolean true or false indicating whether the transfer was successful or not.

**Example**

***


### **balanceOf**

```js
 function balanceOf(address populousTokenContract)
```

This method returns the Populous token balance of the current deposit contract instance using the ERC20 `balanceOf()` method.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address populousTokenContract - The address of the Populous token contract.

**Returns**

1. uint balance - An unsigned integer representing the returned token balance.

**Example**

***





# **ERC20Token.sol**



### **transfer**

```js
function transfer(
  address _to,
  uint256 _value
)
```

Transfers tokens to a specified address from the message sender. 


**Accessibility**

Public

**Conditions**

Balance of the msg.sender must be equal or greater than `_value` the amount to transfer.


**Parameters**

1. address _to - The address to send the tokens to.
2. uint _value - The amount of tokens to transfer.

**Returns**

1. bool - A boolean value True/False to indicate a successful transfer

**Example**

***



### **transferFrom**

```js
function transferFrom(
  address _from,
  address _to,
  uint256 _value
)
```

Transfers tokens to an address on behalf of the owner of the tokens.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _from - The address to debit.
2. address _to - The address to credit.
3. uint256 _value - The amount to send.

**Returns**

1. bool - A boolean value True/False to indicate whether the transaction was successful or not.

**Example**

***



### **approve**

```js
function approve(
  address _spender,
  uint256 _value
)
```

Allows token owner to approve another address `_spender` to spend an amount `_value` of their tokens on their behalf.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _spender - The allowed address.
2. uint256 _value -  The allowed amount.

**Returns**

1. bool - A boolean value True/False to indicate whether the transaction was successful or not.

**Example**

***



### **balanceOf**

```js
function balanceOf(
  address _owner
)
```

Checks and returns the balance of an address `_owner` without changing the state of the blockchain.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _owner - The address to check.

**Returns**

1. uint256 - An unsigned integer representing the token balance of the address.

**Example**

***



### **allowance**

```js
function allowance(
  address _owner,
  address _spender
)
```

Checks for the balance of the tokens which a token `_owner` has approved another blockchain wallet owner `_spender` to spend.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _owner - The address of the token owner.
2. address  _spender - The address of the allowed spender.

**Returns**

1. uint256 - An unsigned integer representing the remaining approved tokens.

**Example**

***



# **Populous.sol**



### **Populous**

```js
function Populous(
  address _accessManager
)
```

Constructor method called when contract is deployed and contract instance is created on the blockchain.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _accessManager - The address of access manager

**Returns**

none

**Example**

***


### **createAddress**

```js
function createAddress(address _dataManager, bytes32 _blockchainActionId, bytes32 clientId)
```

This method creates a new `deposit smart contract address` for a client. The address is derived after deploying a deposit contract linked to a client Id.


**Accessibility**

Public

**Conditions**

_dataManager must be a valid address.

none

**Parameters**

1. address _dataManager - The address of the `DataManager.sol` smart contract.
2. bytes32 _blockchainActionId - The blockchain action Id.
3. bytes32 clientId - The client id for which a deposit contract is created. 

**Returns**

1. address depositContract - The address of the deployed deposit contract instance.

**Example**

***


### **createCurrency**

```js
function createCurrency(
  address _dataManager,
  bytes32 _blockchainActionId,
  bytes32 _tokenName,
  uint8 _decimalUnits,
  bytes32 _tokenSymbol
)
```

Creates a new token/currency.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server`.
2. _dataManager must be a valid address.

**Parameters**

1. address _dataManager - The address of the `DataManager.sol` smart contract.
2. bytes32 _blockchainActionId - The blockchain action Id.
3. bytes32 _tokenName - The name of the currency. 
4. uint8 _decimalUnits - The number of decimals the currency has.
5. bytes32 _tokenSymbol - The currency symbol, e.g, GBP.

**Returns**

none

**Example**

***


### **addInvoice**

```js
function addInvoice(
  address _dataManager, 
  bytes32 _blockchainActionId, 
  bytes32 _providerUserId, 
  bytes2 _invoiceCountryCode, 
  bytes32 _invoiceCompanyNumber, 
  bytes32 _invoiceCompanyName, 
  bytes32 _invoiceNumber
)
```

Add a new crowdsale invoice from an invoice provider to the platform  

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server`.
2. _dataManager must be a valid address.


**Parameters**

1. address _dataManager - The address of the `DataManager.sol` smart contract.
2. bytes32 _blockchainActionId - The blockchain action Id.
3. bytes32 _providerUserId - The user id of the provider.
4. bytes32 _invoiceCompanyNumber - The providers company number.
5. bytes32 _invoiceCompanyName - The providers company name.
6. bytes2 _invoiceCountryCode - The providers country code.
7. bytes32 _invoiceNumber - The invoice identification number.


**Returns**

none

**Example**

***


### **addProvider**

```js
function addProvider(
  address _dataManager, 
  bytes32 _blockchainActionId, 
  bytes32 _userId,
  bytes32 _companyNumber, 
  bytes32 _companyName, 
  bytes2 _countryCode
)
```

Adds an invoice provider to `DataManager.sol`.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server`.
2. _dataManager must be a valid address.


**Parameters**

1. address _dataManager - The address of the `DataManager.sol` smart contract.
2. bytes32 _blockchainActionId - The blockchain action Id.
3. bytes32 _userId - The user id of the provider.
4. bytes32 _companyNumber - The providers company number.
5. bytes32 _companyName - The providers company name.
6. bytes2 _countryCode - The providers country code.

**Returns**

none

**Example**

***



### **upgradeCurrency**

```js
function upgradeCurrency(
  address _dataManager,
  bytes32 _blockchainActionId, 
  address _currencyAddress, 
  bytes32 _tokenSymbol
)
```

Updates `DataManager.sol` with a previously created token/currency.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server`.
2. currency at _currencyAddress should have name and symbol.
3. symbol at _currencyAddress should match the _tokenSymbol parameter.
4. _dataManager must be a valid address.

**Parameters**

1. address _dataManager - The address of the `DataManager.sol` smart contract.
2. bytes32 _blockchainActionId - The blockchain action Id.
3. bytes32 _currencyAddress - The address of the currency token smart contract.
4. bytes32 _tokenSymbol - The currency symbol, e.g, GBP.

**Returns**

none

**Example**

***


### **upgradeDepositAddress**

```js
function upgradeDepositAddress(
  address _dataManager,
  bytes32 _blockchainActionId, 
  bytes32 _clientId, 
  address _depositContract
)
```

Updates `DataManager.sol` with a previously created client's populous token deposit smart contract.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server`.
2. _dataManager must be a valid address.


**Parameters**

1. address _dataManager - The address of the `DataManager.sol` smart contract.
2. bytes32 _blockchainActionId - The blockchain action Id.
3. bytes32 _clientId - The client Id to upgrade.
4. bytes32 _depositContract - The address of the client's deposit smart contract.

**Returns**

none

**Example**

***


### **withdrawERC20**

```js
function withdrawERC20(
  address _dataManager,
  bytes32 _blockchainActionId,
  address pptAddress, 
  bytes32 accountId, 
  address depositContract, 
  address to, 
  uint amount
)
```

Allows a Populous token owner to withdraw PPT from their deposit contract to a wallet.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server`.
2. _dataManager must be a valid address.

**Parameters**

1. address _dataManager - The address of the `DataManager.sol` smart contract.
2. bytes32 _blockchainActionId - The blockchain action Id.
3. address pptAddress - The address of the Populous token smart contract. 
4. bytes32 accountId - The account Id of the client.
5. address depositContract - The address of the client's deposit smart contract.
6. address to - The wallet to send PPT to.
7. uint amount - The amount to withdraw.

**Returns**

none

**Example**

***


### **withdrawPoken**

```js
function withdrawPoken(
  address _dataManager, 
  bytes32 _blockchainActionId, 
  bytes32 currency, 
  uint amount,
  address from, 
  address to, 
  bytes32 accountId, 
  uint inCollateral,
  address pptAddress, 
  uint pptFee, 
  address adminExternalWallet, 
  bool toBank
)
```

Mints and transfers an amount of pokens to the wallet - address `to` OR destroys an amount of tokens from the wallet - address `from` when a client wants to withdraw their pokens to bank.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server`.
2. The currency must exist.
3. The balance of the address from should be greater than zero.
4. _dataManager must be a valid address.

**Parameters**

1. address _dataManager - The address of the `DataManager.sol` smart contract.
2. bytes32 _blockchainActionId - The blockchain action Id.
3. uint amount - The amount of pokens to withdraw.
4. bytes32 currency - The currency symbol.
5. address to - The address to transfer the pokens to.
6. address from - The address to import and destroy the pokens from.
7. bytes32 accountId - The client's Id.
8. uint inCollateral - The amount of ppt tokens owned by the client and held in collateral.
9. address pptAddress - The address of the populous token smart contract.
10. uint pptFee - The amount of populous tokens the client will be charged for the withdrawal transaction.
11. address adminExternalWallet - The wallet of the platform admin which will take the ppt fee.
12. bool toBank - boolean true or false value to indicate withdrawal to bank or not.

**Returns**

none

**Example**

***



# **DataManager.sol**



### **DataManager**

```js
function DataManager(
  address _accessManager,
  uint256 _version
)
```

Constructor method called when contract is deployed and contract instance is created on the blockchain.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _accessManager - The address of access manager.
2. uint256 _version - The version number of the `DataManager.sol` smart contract.

**Returns**

none

**Example**

***



### **setDepositAddress**

```js
function setDepositAddress(
  bytes32 _blockchainActionId, 
  address _depositAddress, 
  bytes32 _clientId
) 

```

Attaches a deposit smart contract address to a client id.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server` or `populous.sol` smart contract.
2. The _blockchainActionId must not be used.

**Parameters**

1. bytes32 _blockchainActionId - The blockchain action Id.
2. address _depositAddress - The client's deposit smart contract address.
3. bytes32 _clientId - The client/account Id.


**Returns**

none

**Example**

***


### **setBlockchainActionData**

```js
function setBlockchainActionData(
  bytes32 _blockchainActionId, 
  bytes32 currency, 
  uint amount, 
  bytes32 accountId, 
  address to,
  uint pptFee
) 

```

Attaches a set of blockchain action data to a blockchain action id.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server` or `populous.sol` smart contract.
2. The _blockchainActionId must not be used.

**Parameters**

1. bytes32 _blockchainActionId - The blockchain action Id
2. bytes32 currency - The token symbol
3. uint amount - The token amount
4. bytes32 accountId - The client/account Id
5. address to - A wallet or contract address on the Ethereum blockchain network
6. uint pptFee - The amount of populous tokens charged as fees for the blockchain transaction

**Returns**

none

**Example**

***



### **setCurrency**

```js
function setCurrency(
  bytes32 _blockchainActionId, 
  bytes32 _currencyAddress, 
  bytes32 _currencySymbol
) 

```

Attaches a currency smart contract address to the currency symbol at the smart contract address.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server` or `populous.sol` smart contract.
2. The _blockchainActionId must not be used.
3. The currency symbol and address should not have been already set in `DataManager.sol`.

**Parameters**

1. bytes32 _blockchainActionId - The blockchain action Id
2. bytes32 _currencyAddress - The smart contract address of the currency/token on the blockchain
3. bytes32 _currencySymbol - The currency/token symbol

**Returns**

none

**Example**

***



### **upgradeDepositAddress**

```js
function upgradeDepositAddress(
  bytes32 _blockchainActionId, 
  bytes32 _clientId,
  address _depositContract, 
) 

```

Attaches a deposit smart contract address to a client Id.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server` or `populous.sol` smart contract.
2. The _blockchainActionId must not be used.

**Parameters**

1. bytes32 _blockchainActionId - The blockchain action Id.
2. bytes32 _clientId - The client/account Id.
3. address _depositContract - The client's deposit smart contract address.

**Returns**

none

**Example**

***



### **setInvoice**

```js
function setInvoice(
  bytes32 _blockchainActionId, 
  bytes32 _providerUserId, 
  bytes2 _invoiceCountryCode, 
  bytes32 _invoiceCompanyNumber, 
  bytes32 _invoiceCompanyName, 
  bytes32 _invoiceNumber 
) 

```

Adds an invoice from an invoice provider.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server` or `populous.sol` smart contract.
2. The _blockchainActionId must not be used.
3. There must be no invoice with the same country code, company number and invoice number linked to the same provider user Id and company name.

**Parameters**

1. bytes32 _blockchainActionId - The blockchain action Id.
2. bytes32 _providerUserId - The providers user id.
3. bytes2 _invoiceCountryCode - The country code of the provider.
4. bytes32 _invoiceCompanyNumber - The providers company number.
5. bytes32 _invoiceCompanyName - The providers company name.
6. bytes32 _invoiceNumber - The invoice number.

**Returns**

none

**Example**

***


### **setProvider**

```js
function setProvider(
  bytes32 _blockchainActionId, 
  bytes32 _userId, 
  bytes32 _companyNumber, 
  bytes32 _companyName, 
  bytes2 _countryCode
) 

```

Adds a new invoice provider.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of `server` or `populous.sol` smart contract.
2. The _blockchainActionId must not be used.
3. There must not be an existing provider with the same user Id.

**Parameters**

1. bytes32 _blockchainActionId - The blockchain action Id.
2. bytes32 _userId - The providers user id.
3. bytes32 _companyNumber - The providers company number.
4. bytes32 _companyName - The providers company name.
5. bytes32 _countryCode - The country code of the provider.

**Returns**

none

**Example**

***


### **getBlockchainActionIdData**

```js
function getBlockchainActionIdData(bytes32 _blockchainActionId) 

```

Returns the data attached to a blockchain action id.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 _blockchainActionId - The blockchain action Id

**Returns**

1. bytes32 currency - The currency symbol for a token.
2. uint amount - The token amount.
3. bytes32 accountId - The client's Id.
4. address to - A wallet or contract address on the Ethereum blockchain network.
5. uint pptFee - The amount of populous token charged for the transaction.

**Example**

***


### **getActionStatus**

```js
function getActionStatus(bytes32 _blockchainActionId) 

```

Returns the boolean action status of a blockchain action id, indicating whether it has been used or not.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 _blockchainActionId - The blockchain action id

**Returns**

1. bool - The action status

**Example**

***



### **getCurrency**

```js
function getCurrency(
  bytes32 currency
)
```

Gets a currency address for a created currency.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 currency - The currency for transaction.

**Returns**

1. address - The currency address.

**Example**

***



### **getCurrencySymbol**

```js
function getCurrencySymbol(
  address currency
)
```

Gets the currency symbol of a currency.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address currency - The address of currency.

**Returns**

1. bytes32 - The currency symbol, e.g., GBP.

**Example**

***


### **getCurrencyDetails**

```js
function getCurrencyDetails(
  address _currencyAddress
)
```

Gets the currency name, symbol and number of decimals of a created and deployed Ethereum currency/token.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address currency - The address of the currency smart contract.

**Returns**

1. bytes32 symbol - The currency symbol, e.g., GBP.
2. bytes32 name - The currency name.
3. uint8 _decimals - The number of decimal places for the token.

**Example**

***


### **getDepositAddress**

```js
function getDepositAddress(bytes32 clientId)
```

Gets the deposit address linked to a given client ID.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 clientId - The client id for which a deposit contract is created.

**Returns**

1. address - The deposit address.

**Example**

***



### **getClientIdWithDepositAddress**

```js
function getClientIdWithDepositAddress(address _depositContract)
```

Gets the client Id with the deposit smart contract address linked to a client Id.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _depositContract - The deposit smart contract linked to a client id.

**Returns**

1. clientId - The client Id for which a deposit smart contract address has been created.

**Example**

***



### **getInvoice**

```js
function getInvoice(
  bytes2 _invoiceCountryCode, 
  bytes32 _invoiceCompanyNumber, 
  bytes32 _invoiceNumber
)
```

Gets the provider Id and the company name with the invoice details.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes2 _invoiceCountryCode - The country code of the invoice provider.
2. bytes32 _invoiceCompanyNumber - The company number.
3. bytes32 _invoiceNumber - The invoice number.

**Returns**

1. bytes32 providerUserId - The invoice provider user Id.
2. bytes32 invoiceCompanyName - The invoice company name.

**Example**

***


### **getProviderByCountryCodeCompanyNumber**

```js
function getProviderByCountryCodeCompanyNumber(
  bytes2 _providerCountryCode, 
  bytes32 _providerCompanyNumber, 
)
```

Gets the invoice provider using the country code and company number.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes2 _providerCountryCode - The country code of the invoice provider.
2. bytes32 _providerCompanyNumber - The company number.

**Returns**

1. bytes32 providerId - The invoice provider user Id.
2. bytes32 companyName - The invoice company name.

**Example**

***



### **getProviderByUserId**

```js
function getProviderByUserId(
  bytes32 _providerUserId 
)
```

Gets the invoice provider using the provider user Id.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 _providerUserId - The provider user Id.

**Returns**

1. bytes32 providerId - The invoice provider user Id.
2. bytes32 companyName - The invoice company name.
3. bytes32 countryNumber - The invoice provider country number.

**Example**

***


### **getVersion**

```js
function getVersion()
```

Gets the version number of the `DataManager.sol` smart contract.

**Accessibility**

Public

**Conditions**

none

**Parameters**

none

**Returns**

1. uint256 _version - The version number of the `DataManager.sol` smart contract.

**Example**

***




# **PopulousToken.sol**


### **PopulousToken**

```js
function PopulousToken ()
```

The constructor method called when this contract instance is deployed.

**Accessibility**

Public

**Conditions**

none

**Parameters**

none

**Returns**

none

**Example**

***



### **faucet**

```js
function faucet(
  uint amount
)
```

This function is used to mint Populous tokens and transfer these tokens to the msg.sender or blockchain address of method caller.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. uint amount - The amount of tokens to mint

**Returns**

none

**Example**

***



# **SafeMath.sol**


### **safeMul**

```js
function safeMul(
  uint a,
  uint b
)
```

Safely multiplies two unsigned/non-negative integers. This function ensures that one of both numbers can be derived from dividing the product by the other.

**Accessibility**

Internal

**Conditions**

none

**Parameters**

1. uint a - The first number.
2. uint b - The second number.

**Returns**

1. uint - The expected result.

**Example**

***



### **safeSub**

```js
function safeSub(
  uint a,
  uint b
)
```

Safely subtracts one number from another. This function ensures that the number to subtract is lower.

**Accessibility**

Internal

**Conditions**

none

**Parameters**

1. uint a - The first number.
2. uint b - The second number.

**Returns**

1. uint - The expected result.

**Example**

***



### **safeAdd**

```js
function safeAdd(
  uint a,
  uint b
)
```

Safely adds two unsigned/non-negative integers. This function ensures that the sum of both numbers is greater or equal to one of both.

**Accessibility**

Internal

**Conditions**

none

**Parameters**

1. uint a - The first number.
2. uint b - The second number.

**Returns**

1. uint - The expected result.

**Example**

***



# **Utils.sol**


### **equal**

```js
function equal(
  bytes32 a,
  bytes32 b
)
```

Determines whether two strings are equal.

**Accessibility**

Internal

**Conditions**

none

**Parameters**

1. bytes32 a - The first string.
2. bytes32 b - The second string.

**Returns**

1. bool - A boolean value True/False to indicate the presence or absence of equality.

**Example**

***




# **withAccessManager.sol**


### **withAccessManager**

```js
function withAccessManager(
  address _accessManager
)
```

Sets the `AccessManager` contract address while deploying this contract`.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _accessManager - The set address of accessManager contract.

**Returns**

none

**Example**

***




### **updateAccessManager**

```js
function updateAccessManager(
  address _accessManager
)
```

Updates the AccessManager contract address if msg.sender is `server`.

**Accessibility**

Public

**Conditions**

1. msg.sender address should be server address

**Parameters**

1. address _accessManager - The set address of accessManager contract.

**Returns**

none

**Example**

***



