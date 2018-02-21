
##### Table of Contents  
* [AccessManager.sol](#accessmanagersol)
  * [AccessManager()](#accessmanager)
  * [changeServer()](#changeserver)
  * [changeGuardian()](#changeguardian)
  * [changePopulous()](#changepopulous)
  * [isServer()](#isserver)
  * [isGuardian()](#isguardian)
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
  * [insertBlock()](#insertblock)
  * [insertSource()](#insertsource)
  * [createAddress()](#createaddress)
  * [createCurrency()](#createcurrency)
  * [withdrawPPT()](#withdrawppt)
  * [importPokens()](#importpokens)
  * [withdrawPoken()](#withdrawpoken)
  * [getCurrency()](#getcurrency)
  * [getCurrencySymbol()](#getcurrencysymbol)
  * [getDepositAddress()](#getdepositaddress)
  * [getRecord()](#getrecord)
  * [getRecordDocumentIndexes()](#getrecorddocumentindexes)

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
function AccessManager(address _server, address _guardian)
```
 
This method is a constructor, called when deploying the AccessManager.sol smart contract and sets the server and guardian addresses when the contract is deployed.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1.	address _server - The address to set as the server

2.	address _guardian - The address to set as the guardian.

**Returns**

none

**Example**


***




### **changeServer**

```js
function changeServer(address _server)
```
 
This method is called when we want to modify the server address that is set by the constructor.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1.	address _server – The new address to set as the server.

**Returns**

none

**Example**


***


### **changeGuardian**

```js
function changeGuardian(address _guardian)
```
 
This method is called when we want to modify the guardian address that is set by the constructor.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1.	address _guardian – The new address to set as the guardian.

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

Msg.sender address must be the same as _guardian address. 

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

This is a constant method called when we want to check if an address is the _server address set by the constructor when deploying the contract.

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


### **isGuardian**

```js
function isGuardian(address sender)
```


This is a constant method called when we want to check if an address is the _guardian address set by the constructor when deploying the contract.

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

This is a constant method called when we want to check if an address is the populous address set by the changePopulous function.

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
        bytes32 _tokenSymbol)
```

This method is a constructor, called when deploying the CurrencyToken.sol smart contract and sets the `name`, `decimals` and `symbol` member variables. It also set an address for the withAccessManager.sol smart contract.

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

This method is given `amount` of tokens to mint then it increase balance of the `populous` address which can be found in withAccessManager.sol. It also increase `totalSupply`.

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

Destroys a specified amount of tokens. The method uses a modifier from withAccessManager contract to only permit the Populous smart contract to use it.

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

Destroys a specified amount of tokens owned by a specific user/wallet. The method uses a modifier from withAccessManager contract to only permit the Populous smart contract to use it.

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

This method transfers an amount '_value' of tokens from msg.sender to '_to' address/wallet.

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

This method returns the token balance of the current contract instance using the ERC20 balanceOf method.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address populousTokenContract - The address of the Populous token contract which implements the transfer method.

**Returns**

1. uint balance - An unsigned integer representing the returned token balance.

**Example**

***





# **ERC20Token.sol**



### **transfer**

```js
function transfer(
  address _to,
  uint _value,
  bytes _data
)
```

Transfers tokens to a specified address from the message sender. This function must transfer tokens and invoke the function tokenFallback (address, uint256, bytes) in _to, if _to is a contract. If the tokenFallback function is not implemented in _to (receiver contract), then the transaction must fail and the transfer of tokens should not occur.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _to - The address to send the tokens to.
2. uint _value - The amount of tokens to transfer.
3. bytes _data - The payload/data that can accompany a transaction.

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

Allows token owner to approve another address owner to spend their tokens on their behalf.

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

Checks the balance of an address without changing the state of the blockchain.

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

Checks for the balance of the tokens of that which the owner had approved another address owner to spend.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _owner - The address of the token owner.
1. address  _spender - The address of the allowed spender.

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

Constructor method called when contract instance is.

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



### **insertBlock**

```js
function insertBlock(
        bytes32 _crowdsaleId, 
        bytes32 _invoiceId, 
        bytes _ipfsHash,
        bytes _awsHash,
        bytes32 _dataType
)
```

Creates a new document record for a crowdsale.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of server.

**Parameters**

1. bytes32 _crowdsaleId - The id of the crowdsale
2. bytes32 _invoiceId - The invoice id
3. bytes _ipfsHash - The 46 length hash for a crowdsale documentation stored on ipfs
4. bytes _awsHash - The aws hash of a crowdsale documentation stored on aws
5. bytes32 _dataType - The data type of the crowdsale documentation

**Returns**

none

**Example**

***






### **insertSource**

```js
function insertSource(
        bytes32 _crowdsaleId, 
        bytes _dataHash, 
        bytes32 _dataSource, 
        bytes32 _dataType
)
```

Creates a new document record for a crowdsale.

**Accessibility**

Public

**Conditions**

There should be an existing crowdsale record or block inserted using the insertBlock function.

**Parameters**

1. bytes32 _crowdsaleId - The id of the crowdsale
2. bytes _dataHash - The hash for a crowdsale documentation
3. bytes _dataSource - The data source
4. bytes32 _dataType - The data type of the crowdsale documentation

**Returns**

none

**Example**

***


### **createAddress**

```js
function createAddress(bytes32 clientId)
```

This method creates a new 'depositAddress' gotten from deploying a deposit contract linked to a client ID

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 clientId - The client id for which a deposit contract is created.

**Returns**

1. address depositContract - The address of the deployed deposit contract instance.

**Example**

***


### **createCurrency**

```js
function createCurrency(
  bytes32 _tokenName,
  uint8 _decimalUnits,
  bytes32 _tokenSymbol
)
```

Creates a new token/currency.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of guardian.

**Parameters**

1. bytes32 _tokenName - The name of the currency.
2. uint8 _decimalUnits - The number of decimals the currency has.
3. bytes32 _tokenSymbol - The currency symbol, e.g, GBP.

**Returns**

none

**Example**

***




### **withdrawPPT**

```js
function withdrawPPT(
  address pptAddress, 
  bytes32 accountId, 
  address depositContract, 
  address to, 
  uint amount
)
```

Allows a token owner to withdraw PPT from their deposit contract to a wallet.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of server.

**Parameters**

1. address pptAddress - The address of the Populous token contract 
2. bytes32 accountId - The account Id of the client
3. address depositContract - The address of the client's deposit contract 
4. address to - The wallet to send PPT to
5. uint amount - The amount to withdraw

**Returns**

none

**Example**

***





### **importPokens**

```js
function importPokens(
  bytes32 currency, 
  address from, 
  bytes32 accountId
)
```

Allows a poken owner to import the pokens. This will destroy the pokens from their wallet using the destroyFrom method.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of server.
2. The currency must exist.
3. The balance of the address from should be greater than zero.

**Parameters**

1. bytes32 currency - The currency symbol
2. address from - The address to import and destroy the pokens from.
3. bytes32 accountId - The client's Id

**Returns**

none

**Example**

***






### **withdrawPoken**

```js
function withdrawPoken(
  bytes32 accountId, 
  address to, 
  uint amount, 
  bytes32 currency
)
```

Mints and transfers an amount of pokens to the wallet - address to.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of server.
2. The currency must exist.

**Parameters**

1. bytes32 currency - The currency symbol
2. address to - The address to transfer the pokens to.
3. bytes32 accountId - The client's Id
4. uint amount - The amount of pokens to mint and transfer to address to.

**Returns**

none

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


e. string conversion_rate - The conversion rate

**Returns**

None

**Example**

***





### **getRecord**

```js
function getRecord(bytes32 _crowdsaleId, uint documentIndex)
```

Gets an inserted crowdsale record/block at a particular index. 


**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 _crowdsaleId - The crowdsale Id
2. uint documentIndex - The index of the documentation in a crowdsale block.


**Returns**

1. bytes32 invoiceId - The invoice Id for the crowdsale.
2. bytes32 dataHash - The hash of the crowdsale documentation
3. bytes32 dataSource - The source of the crowdsale documentation
4. bytes32 dataType - The data type for the crowdsale documentation


**Example**

***




### **getRecordDocumentIndexes**

```js
function getRecordDocumentIndexes(bytes32 _crowdsaleId)
```

Gets the total number of inserted crowdsale record/blocks for a particular crowdsale Id. 


**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 _crowdsaleId - The crowdsale Id


**Returns**

1. uint length - The number of crowdsale records for a crowdsale Id.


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

This function is used to mint Populous tokens and transfer these tokens to the msg.sender or method callers wallet.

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

Sets the AccessManager contract address while deploying this contract`.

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

Updates the AccessManager contract address if msg.sender is guardian.

**Accessibility**

Public

**Conditions**

1. Sender's address should be guardian

**Parameters**

1. address _accessManager - The set address of accessManager contract.

**Returns**

none

**Example**

***



