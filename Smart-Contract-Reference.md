
##### Table of Contents  
* [AccessManager.sol](#accessmanagersol)
  * [AccessManager()](#accessmanager)
  * [changeServer()](#changeserver)
  * [changeGuardian()](#changeguardian)
  * [changePopulous()](#changepopulous)
  * [isServer()](#isserver)
  * [isGuardian()](#isguardian)
  * [isPopulous()](#ispopulous)

* [CrowdSale.sol](#crowdsalesol)
  * [CrowdSale()](#crowdsale)
  * [checkNoBids()](#checknobids)
  * [closeCrowdsale()](#closecrowdsale)
  * [checkDeadline()](#checkdeadline)
  * [setBidderHasReceivedTokensBack()](#setbidderhasreceivedtokensback)
  * [setPaidAmount()](#setpaidamount)
  * [createGroup()](#creategroup)
  * [bid()](#bid)
  * [initialBid()](#initialbid)
  * [borrowerChooseWinner()](#borrowerchoosewinner)
  * [waitingForPayment()](#waitingforpayment)
  * [_waitingForPayment()](#_waitingforpayment)
  * [setSentToBeneficiary()](#senttobeneficiary)
  * [setSentToLosingGroups()](#setsenttolosinggroups)
  * [setSentToWinnerGroup()](#setsenttowinnergroup)
  * [getStatus()](#getstatus)
  * [getGroupsCount()](#getgroupscount)
  * [getGroup()](#getgroup)
  * [getGroupBidder()](#getgroupbidder)
  * [getPaidAmount()](#getpaidamount)
  * [getWinnerGroupIndex()](#getwinnergroupindex)
  * [findBidder()](#findbidder)
  * [findBidder()](#findbidder)
  * [getAmountForBeneficiary()](#getamountforbeneficiary)
  * [getDeadlineReached()](#getdeadlinereached)
  * [getClosedNoBids()](#getclosednobids)

* [CrowdsaleManager.sol](#crowdsalemanagersol)
  * [CrowdsaleManager()](#crowdsalemanager)
  * [createCrowdsale()](#createcrowdsale)

* [CurrencyToken.sol](#currencytokensol)
  * [CurrencyToken()](#currencytoken)
  * [mintTokens()](#minttokens)
  * [destroyTokens()](#destroytokens)

* [DepositContract.sol](#depositcontractsol)
  * [depositContract()](#depositcontract)
  * [transfer()](#transfer)
  * [balanceOf()](#balanceof)

* [DepositContractsManager.sol](#depositcontractsmanagersol)
  * [DepositContractsManager()](#depositcontractsmanager)
  * [create()](#create)
  * [deposit()](#deposit)
  * [releaseDeposit()](#releasedeposit)
  * [getDepositAddress()](#getdepositaddress)
  * [getActiveDepositList()](#getactivedepositlist)
  * [getActiveDeposit()](#getactivedeposit)

* [ERC23Token.sol](#erc23tokensol)
  * [Contract ContractReceiver](#contract-contractreceiver)
    * [tokenFallback()](#tokenfallback)

  * [Contract ERC23Token](#contract-erc23token)
    * [transfer()](#transfer)
    * [transfer() (with no data)](#transferwithnodata)
    * [transferToAddress()](#transfertoaddress)
    * [transferToContract()](#transfertocontract)
    * [isContract()](#iscontract)
    * [transferFrom()](#transferfrom)
    * [approve()](#approve)
    * [balanceOf()](#balanceof)
    * [allowance()](#allowance)

* [Populous.sol](#populoussol)
  * [Populous()](#populous)
  * [setCM()](#setcm)
  * [setDCM()](#setdcm)
  * [createCurrency()](#createcurrency)
  * [tokenFallback()](#tokenfallback)
  * [withdraw()](#withdraw)
  * [mintTokens()](#minttokens-1)
  * [_mintTokens()](#_minttokens-1)
  * [destroyTokens()](#destroytokens)
  * [_destroyTokens()](#_destroytokens)
  * [transfer()](#transfer)
  * [_transfer()](#_transfer)
  * [getLedgerEntry()](#getledgerentry)
  * [getCurrency()](#getcurrency)
  * [getCurrencySymbol()](#getcurrencysymbol)
  * [createCrowdsale()](#createcrowdsale)
  * [closeCrowdsale()](#closecrowdsale)
  * [bid()](#bid)
  * [initialBid()](#initialbid)
  * [fundBeneficiary()](#fundbeneficiary)
  * [refundLosingGroups()](#refundlosinggroups)
  * [refundLosingGroupBidder()](#refundlosinggroupbidder)
  * [invoicePaymentReceived()](#invoicepaymentreceived)
  * [fundWinnerGroup()](#fundwinnergroup)
  * [fundWinnerGroupBidder()](#fundwinnergroupbidder)
  * [createDepositContract()](#createdepositcontract)
  * [deposit()](#deposit)
  * [releaseDeposit()](#releasedeposit)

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



# **Crowdsale.sol**


### **Crowdsale**

```js
function Crowdsale(
	            address _accessManager,
	            bytes32 _currencySymbol,
	            bytes32 _borrowerId,
	            bytes32 _invoiceId,
	            string _invoiceNumber,
	            uint _invoiceAmount,
	            uint _fundingGoal,
	            uint _platformTaxPercent,
	            string _signedDocumentIPFSHash)
```


This method is called when we want to deploy the crowdsale smart contract for an invoice crowdsale.

**Accessibility**

Public

**Conditions**

The AccessManager.sol smart contract is already deployed.

**Parameters**
1.	address _accessManager – The address of an access manager contract instance.
2.	bytes32 _currencySymbol - The currency symbol, e.g., GBP.
3.	bytes32 _borrowerId - The unique borrower ID.
4.	bytes32 _invoiceId - The unique invoice ID.
5.	string _invoiceNumber - The unique invoice number.
6.	uint _invoiceAmount – An integer for the invoice amount.
7.	uint _fundingGoal - An integer for the funding goal of the borrower.
8.	uint _platformTaxPercent - An integer for the percentage charged by the platform
9.	string _signedDocumentIPFSHash - The hash of related invoice documentation saved on IPFS.

**Returns**

none

**Example**

***



### **checkNoBids**

```js
function checkNoBids()
```

This method is called when we want to check if crowdsale deadline has reached and if there were any bids. If deadline reached change state to closed with reason being deadline reached and no bids.

**Accessibility**

Public

**Conditions**

none

**Parameters**

none

**Returns**

Boolean – true/false if deadline reached and no bids

**Example**

***



### **getClosedNoBids**

```js
function getClosedNoBids()
```

This method is called when we want to check the boolean value set after calling `function checkNoBids()`.

**Accessibility**

Public

**Conditions**

Crowdsale deadline reached with no bids.

**Parameters**

none

**Returns**

Boolean – true/false

**Example**

***



### **closeCrowdsale**

```js
function closeCrowdsale()
```

This method closes an open crowdsale.

**Accessibility**

Public

**Conditions**

msg.sender should be same with address of Populous

**Parameters**

none

**Returns**

Boolean – true/false indicating if crowdsale is closed.

**Example**

***




### **checkDeadline**

```js
function checkDeadline()
```

This method is called when we want to check if a crowdsale has reached its deadline. Default deadline is 24 hours from contract deplyment.

**Accessibility**

Public

**Conditions**

none

**Parameters**

none

**Returns**

Boolean – true/false

**Example**

***


### **getDeadlineReached**

```js
function getDeadlineReached()
```

This method is called when we want to check the boolean value set after calling `function checkDeadline()`.

**Accessibility**

Public

**Conditions**

Crowdsale deadline reached.

**Parameters**

none

**Returns**

Boolean – true/false

**Example**

***

### **setBidderHasReceivedTokensBack**

```js
function setBidderHasReceivedTokensBack(uint groupIndex, uint bidderIndex)
```

This method is called when we want to set the 'hasReceivedTokensBack' for a bidder denoting they have received token refund and is restricted to populous.

**Accessibility**

Public

**Conditions**

The msg.sender address must be = populous address set in AccessManager.sol smart contract.

**Parameters**
1.	uint groupIndex - The group id in a set of groups.
2.	uint bidderIndex - The bidder id in a set of bidders within a group.

**Returns**

none

**Example**

***


### **setPaidAmount**

```js
function setPaidAmount(uint _paidAmount)
```

This method is called when we want to set the paidAmount and restricted to populous.

**Accessibility**

Public

**Conditions**

The msg.sender address must be = populous address set in AccessManager.sol smart contract.

**Parameters**

1.	uint _paidAmount - The amount paid.

**Returns**

none

**Example**

***



### **createGroup**

```js
function createGroup(string _name, uint _goal)
```

This method is called when we want to create a new bidding group for bidders to bid to fund an invoice and assigns the group an index in the collection of groups.

**Accessibility**

Private

**Conditions**

The crowdsale deadline must have not reached.

The group goal must be greater than or equal to the funding goal of the crowdsale.

The group goal must be less than or equal to the invoice amount.

**Parameters**
1.	sring _name - The group name.
2.	uint _goal - The fund raising goal of the created bidding group.

**Returns**
1.	uint8 err – 0 or 1 implying absence of presence of an error.
2.	uint groupIndex - The returned group index/location in a collection of other groups.

**Example**


***


### **bid**

```js
function bid(uint groupIndex, bytes32 bidderId, string name, uint value)
```

This method is called when a bidder wants to place a bid as part of an investor group in an ongoing crowdsale.

**Accessibility**

Public

**Conditions**

The msg.sender address must be = populous address set in AccessManager.sol smart contract.

The value parameter or bid amount must not be = 0.

The group goal must not be = 0.

The crowdsale deadline must have not reached.

**Parameters**
1.	uint groupIndex - The index/location of a group in a set of groups.
2.	bytes32 bidderId – The bidder id
3.	string name – The bidder name.
4.	uint value - The bid value.

**Returns**

1.	uint8 err – 0 or 1 implying absence of presence of an error.
2.	uint finalValue - The sum of all bidder's bids value form group.
3.	uint groupGoal – The group goal
4.	Boolean goalReached – true/false for group goal reached or not reached after bid.

**Example**


***



### **initialBid**

```js
function initialBid (string groupName, uint goal, bytes32 bidderId, string name, uint value)
```

This method is called when a first time bidder wants to place a bid. A new group is created using the private createGroup() function if they do not belong to a group. This ensures investor groups are created only for the purpose of placing bids. This function creates a group if the bidder is not found in an existing group and calls the bid() function.

**Accessibility**

Public

**Conditions**

See findBidder() function

See createGroup() function

See bid() function

**Parameters**
1.	string groupName - The name of the new investor group to be created.
2.	uint goal - The group funding goal.
3.	bytes32 bidderId – The bidder id
4.	string name – The bidder name.
5.	uint value - The bid value.

**Returns**
1.	uint8 err – 0 or 1 implying absence of presence of an error.
2.	uint finalValue - The sum of all bidder's bids value form group.
3.	uint groupGoal – The group goal
4.	Boolean goalReached – true/false for group goal reached or not reached after bid.

**Example**

***


### **borrowerChooseWinner**

```js
function borrowerChooseWinner(uint groupIndex)
```

This method is called to allow a borrower to choose a bid winner group and checks amount raised from that group is > 0.

**Accessibility**

Public

**Conditions**

The crowdsale deadline must have not reached.

The msg.sender address must be = _server address set in AccessManager.sol smart contract.

**Parameters**

1.	uint _groupIndex - The selected index/location of the group in the groups array.

**Returns**

none

**Example**

***



### **waitingForPayment**

```js
function waitingForPayment()
```

This method calls the _waitingForPayment method.

**Accessibility**

Public

**Conditions**

The msg.sender address must be = _server address set in AccessManager.sol smart contract.

**Parameters**

none

**Returns**

none

**Example**


***




### **_waitingForPayment**

```js
function _waitingForPayment()
```

This method is called to set the status of a crowdsale to a state of '_waitingForPayment'.

**Accessibility**

Private

**Conditions**

CrowdSale status must be closed.

**Parameters**

none

**Returns**

none

**Example**

***



### **setSentToBeneficiary**

```js
function setSentToBeneficiary()
```

This method is called to set the 'sentToBeneficiary' boolean variable to true.

**Accessibility**

Public
 
**Conditions**

The msg.sender address must be = populous address set in AccessManager.sol smart contract.
There must be at least one bidding group in the crowdsale.

**Parameters**

none

**Returns**

none

**Example**

***


### **setSentToLosingGroups**

```js
function setSentToLosingGroups()
```

This method is called to set the 'setSentToLosingGroups' boolean variable to true.

**Accessibility**

Private

**Conditions**

none

**Parameters**

none

**Returns**

none

**Example**

***


### **setSentToWinnerGroup**


```js
function setSentToWinnerGroup()
```

This method is called to set the 'sentToWinnerGroup' boolean variable to true. Sets the status of the crowdsale to completed. Sets the boolean 'hasReceivedTokensBack' variable of the winning group to true.

**Accessibility**

Private

**Conditions**


none

**Parameters**

none

Returns

none
**Example**

***


### **getStatus**

```js
function getStatus()
```

This method is called to get the current crowdsale status.

**Accessibility**

Public

**Conditions**

none

**Parameters**
none

**Returns**

1.	uint8 status – The crowdsale status. 

**Example**

***

### **getWinnerGroupIndex**

```js
function getWinnerGroupIndex()
```

This method is called on a crowdsale smart contract to get its crowdsale winner group index.

**Accessibility**

Public

**Conditions**

none

**Parameters**

none

**Returns**

1.	uint winnerGroupIndex – The index of the crowdsale winner group. 

**Example**

***


### **getPaidAmount**

```js
function getPaidAmount()
```

This method is called to get the paid amount for crowdsale invoice.

**Accessibility**

Public

**Conditions**

none

**Parameters**

none

**Returns**

1.	uint paidAmount – The total invoice paid amount. 

**Example**

***

### **getGroupsCount**

```js
function getGroupsCount()
```

This method is called to get the number of groups in the groups array.

**Accessibility**

Public

**Conditions**

none

**Parameters**

none

**Returns**

1.	uint count – The total number of created groups in the crowdsale. 

**Example**

***



### **bidderHasTokensBack**

```js
function bidderHasTokensBack(
  bytes32 bidderId
)
```

This method checks if a bidder in any bidding group has received their tokens back.

**Accessibility**

Public

**Conditions**

none

**Parameters**

bytes32 bidderId - The bidder ID

**Returns**

1. bool - The boolean true/false indicating token received or not.

**Example**

***




### **getGroup**

```js
function getGroup(uint groupIndex)
```

This method is called to get the details of a group located by its index/location in the group array. 

**Accessibility**

Public

**Conditions**

none

**Parameters**

1.	uint groupIndex – The group index in the groups array.

**Returns**
1.	string name – The group name
2.	uint goal – The groups’ funding goal.
3.	uint biddersCount – The number of bidders in the group.
4.	uint amountRaised – The total amount raised by bidders bids in the group.
5.	Boolean hasReceivedTokensBack - A boolean value to indicate whether the group has received a refund of their tokens.

**Example**


***

### **getGroupBidder**


```js
function getGroupBidder(uint groupIndex, uint bidderIndex)
```

This method is called to get the details of a bidder located by the bidderIndex in a group. 

**Accessibility**

Public

**Conditions**

none

**Parameters**

1.	uint groupIndex – The group index in the groups array.
2.	uint bidderIndex – The bidder location/index in group bidders array.

**Returns**

1.	bytes32 bidderId – The bidder id.
2.	string name – The bidder name.
3.	uint bidAmount – The amount placed in bid by bidder.
4.	Boolean hasReceivedTokensBack - A boolean value to indicate whether the loosing group has received a refund of their tokens.

**Example**

***




### **findBidder**

```js
function findBidder(bytes32 bidderId)
```

This method is called to find a bidder in a list of bidders with bidder id.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1.	bytes32 bidderId – The bidderId

**Returns**

1.	uint8 err - 0 or 1 implying absence or presence of error.
2.	uint bidderIndex - The location of the bidder in bidders array.
3.	uint groupIndex - The location of the bidders group in the groups array.

**Example**

***


### **findBidder**

```js
function findBidder(uint groupIndex, bytes32 bidderId)
```

This method is called to find a bidder in a list of bidders with bidder id and and group index as method arguments.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1.	bytes32 bidderId – The bidderId
2.	uint groupIndex - The location of a group in the groups array.

**Returns**

1.	uint8 err - 0 or 1 implying absence or presence of error. 
2.	uint bidderIndex - The location of the bidder in bidders array.

**Example**

***



### **getAmountForBeneficiary**

```js
function getAmountForBeneficiary()
```

This method gets beneficiary's token amount after bidding is closed.

**Accessibility**

Public

**Conditions**

The crowdsale status = closed

sentToBeneficiary = false

**Parameters**

none

**Returns**

1.	uint8 err - 0 or 1 implying absence or presence of error.
2. uint amount - The total bid amount.

**Example**

***



# **CrowdsaleManager.sol**



### **CrowdsaleManager**

```js
function CrowdsaleManager(address _accessManager)
```

This method is a constructor, called when deploying the CrowdsaleManager.sol smart contract. It sets the withAccessManager contract address when this contract is deployed.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1.	address _accessManager - links withAccessManager smart contract with an address.

**Returns**

none

**Example**

***



### **createCrowdsale**

```js
function createCrowdsale(
            bytes32 _currencySymbol,
            bytes32 _borrowerId,
            bytes32 _invoiceId,
            string _invoiceNumber,
            uint _invoiceAmount,
            uint _fundingGoal,
            uint _platformTaxPercent,
            string _signedDocumentIPFSHash)
```

This method Creates a new crowdsale for an invoice.

**Accessibility**

Public

**Conditions**

msg.sender address must be equal to the populous address located on the AccessManager.sol smart contract. 

**Parameters**

1.	bytes32 _currencySymbol - The currency symbol.
2.	bytes32 _borrowerId - The borrower ID.
3.	bytes32 _invoiceId - The invoice ID.
4.	string _invoiceNumber - The invoice number.
5.	uint _invoiceAmount - The invoice amount.
6.	uint _fundingGoal - The funding goal.
7.	uint _platformTaxPercent - The tax percentage
8.	string _signedDocumentIPFSHash - The hash of a document stored in IPFS.

**Returns**

1.	address crowdsaleAddr - The crowdsale address derived from deploying a crowdsale.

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

This method only permit populous to use it.

**Parameters**

1. uint amount - The amount of tokens to create.

**Returns**

none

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
 function transfer(address tokenContract, address _to, uint256 _value)
```

This method transfers an amount '_value' of tokens from msg.sender to '_to' address/wallet.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address tokenContract - The address of the ERC20 token contract which implements the transfer method.
2. uint256 _value - The amount of tokens to transfer.

**Returns**

1. Boolean success - boolean true or false indicating whether the transfer was successful or not.

**Example**

***


### **balanceOf**

```js
 function balanceOf(address tokenContract)
```

This method returns the token balance of the current contract instance using the ERC20 balanceOf method.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address tokenContract - The address of the token contract which implements the transfer method.

**Returns**

1. uint balance - An unsigned integer representing the returned token balance.

**Example**

***





# **DepositContractsManager.sol**



### **DepositContractsManager**

```js
function DepositContractsManager(address _accessManager)
```

This method is a constructor, called when deploying the DepositContractsManager.sol smart contract.

**Accessibility**

Public

**Conditions**

The function uses a modifier which checks the _accessManager address.

**Parameters**

1. address _accessManager - The access Manager address.

**Returns**

none

**Example**

***





### **create**

```js
function create(bytes32 clientId)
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



### **deposit**

```js
function deposit(
  bytes32 clientId,
  address tokenContract,
  bytes32 receiveCurrency,
  uint depositAmount,
  uint receiveAmount
)
```

This function deposits an amount of tokens linked to a client ID.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 clientId - The client id for which a deposit contract is created.
2. address tokenContract - The current token contract
3. bytes32 receiveCurrency - The currency symbol.
4. uint depositAmount - The deposit amount.
5. uint receiveAmount - The receive amount.

**Returns**

1. bool - Boolean value indicating whether or not a deposit transaction has been made with success.
2. uint - The number of updated desposits

**Example**

***



### **releaseDeposit**

```js
function releaseDeposit(
  bytes32 clientId,
  address tokenContract,
  bytes32 receiveCurrency,
  address receiver,
  uint depositIndex
)
```

Releases a deposit to an address/wallet.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 clientId - The client id for which a deposit contract is created.
2. address tokenContract - The current token contract
3. bytes32 receiveCurrency - The currency symbol.
4. address receiver - The address/wallet of the receiver.
5. uint depositIndex - The index/location of a specific deposit in the declared deposit list above.

**Returns**

1. bool - Boolean value indicating whether or not a deposit transaction has been made with success.
2. uint - The token amount deposited.
3. uint - The token amount received.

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




### **getActiveDepositList**

```js
function getActiveDepositList(
  bytes32 clientId,
  address tokenContract,
  bytes32 receiveCurrency
)
```

Gets the length of deposits linked to a given client ID, token contract and currency.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 clientId - The client id for which a deposit contract is created.
2. address tokenContract - The token contract
3. bytes32 receiveCurrency - The currency symbol

**Returns**

1. uint - The length of a deposit list linked to the client ID, token contract and currency.
2. uint - The token amount deposited.
3. uint - The token amount received.

**Example**

***




### **getActiveDeposit**

```js
function getActiveDeposit(
  bytes32 clientId,
  address tokenContract,
  bytes32 receiveCurrency,
  uint depositIndex
)
```

Gets the details of a deposit.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 clientId - The client id for which a deposit contract is created.
2. address tokenContract - The token contract.
3. bytes32 receiveCurrency - The currency symbol.
4. uint depositIndex - The ID of a particular deposit in a deposit list.

**Returns**

1. uint - Deposited amount.
2. uint - Received amount.
3. bool - Boolean value to indicate if deposit is released or not.

**Example**

***




# **ERC23Token.sol**



## **Contract ContractReceiver**


### **tokenFallback**

```js
function tokenFallback(
  address from,
  uint amount,
  bytes data
)
```

A function to handle token transfers that is called from token contract when token holder is sending tokens.
The function works like fallback function for Ether transactions and returns nothing.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address from - Token sender.
2. uint amount - The amount of incoming tokens.
3. bytes data - The attached data similar to data in Ether transactions.

**Returns**

nothing

**Example**

***




## **Contract ERC23Token**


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




### **transfer (with no data)**

```js
function transfer(
  address _to,
  uint _value
)
```

Transfers tokens to a specified address from the message sender with no data. This function must transfer tokens and invoke the function tokenFallback (address, uint256, bytes) in _to, if _to is a contract. If the tokenFallback function is not implemented in _to (receiver contract), then the transaction must fail and the transfer of tokens should not occur.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _to - The address to send the tokens to.
2. uint _value - The amount of tokens to transfer.

**Returns**

1. bool - A boolean value True/False to indicate a successful transfer

**Example**

***




### **transferToAddress**

```js
function transferToAddress(
  address _to,
  uint _value
)
```

The transferToAddress function is called when transaction target is an address.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _to - The address to send the tokens to.
2. uint _value - The amount of tokens to transfer.

**Returns**

1. bool - A boolean value True/False to indicate a successful transfer

**Example**

***



### **transferToContract**

```js
function transferToContract(
  address _to,
  uint _value,
  bytes _data
)
```

The transferToContract function is called when transaction target is a contract.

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



### **isContract**

```js
function isContract(
  address _addr
)
```

Assembles the given address bytecode. If bytecode exists then the _addr is a contract.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address _addr - The specified address to check.

**Returns**

1. bool - A boolean value True/False to indicate whether _addr is a conract or not. 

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




### **setCM**

```js
function setCM(
  address _crowdsaleManager
)
```

Sets the crowdsale manager address.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of server

**Parameters**

1. address _crowdsaleManager - The address of crowdsale manager to set

**Returns**

none

**Example**

***




### **setDCM**

```js
function setDCM(
  address _depositContractsManager
)
```

Sets the deposit contracts manager address.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of server

**Parameters**

1. address _depositContractsManager - The address of deposit contract manager to set

**Returns**

none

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



### **tokenFallback**

```js
function tokenFallback(
  address from,
  uint amount,
  bytes data
)
```

 Deposit function called by our external ERC23 tokens upon transfer to the contract.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address from - Address of the sender.
2. uint amount - The amount of deposit.
3. bytes data - The data transfered.

**Returns**

none

**Example**

***



### **withdraw**

```js
function withdraw(
  address clientExternal,
  bytes32 clientId,
  bytes32 currency,
  uint amount
)
```

Allows a token owner to withdraw from their wallet to another address.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of guardian.

**Parameters**

1. address clientExternal - The address to transfer withdrawn amount to.
2. bytes32 clientId - The client ID.
3. bytes32 currency - The currency symbol, e.g., GBP.
4. uint amount - The amount to withdraw.

**Returns**

none

**Example**

***




### **mintTokens**

```js
function mintTokens(
  bytes32 currency,
  uint amount
)
```

Mints/Generates a specified amount of tokens. The method calls '_mintTokens' and uses a modifier from withAccessManager contract to only permit populous to use it.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of guardian.

**Parameters**

1. bytes32 currency - The related currency to mint.
2. uint amount - The amount of tokens to create.

**Returns**

1. bool - A boolean value to indicate(True/False) whether the transaction is successful or not.

**Example**

***




### **_mintTokens**

```js
function _mintTokens(
  bytes32 currency,
  uint amount
)
```

Mints/Generates a specified amount of tokens. The method is called by 'mintTokens' and uses SafeMath to carry out safe additions.

**Accessibility**

Private

**Conditions**

none

**Parameters**

1. bytes32 currency - The related currency to mint.
2. uint amount - The amount of tokens to create.

**Returns**

1. bool - A boolean value to indicate(True/False) whether the transaction is successful or not.

**Example**

***




### **destroyTokens**

```js
function destroyTokens(
  bytes32 currency,
  uint amount
)
```

 Destroys a specified amount of tokens. The method uses a modifier from withAccessManager contract to only permit token guardian to use it.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of guardian.


**Parameters**

1. bytes32 currency - The related currency to destroy.
2. uint amount - The amount of tokens to destroy.

**Returns**

1. bool - A boolean value to indicate(True/False) whether the transaction is successful or not.

**Example**

***




### **_destroyTokens**

```js
function _destroyTokens(
  bytes32 currency,
  uint amount
)
```

 Destroys a specified amount of tokens. The method uses a modifier from withAccessManager contract to only permit token guardian to use it. The method uses SafeMath to carry out safe token deductions/subtraction.

**Accessibility**

Private

**Conditions**

none

**Parameters**

1. bytes32 currency - The related currency to destroy.
2. uint amount - The amount of tokens to destroy.

**Returns**

1. bool - A boolean value to indicate(True/False) whether the transaction is successful or not.

**Example**

***



### **transfer**

```js
function transfer(
  bytes32 currency,
  bytes32 from,
  bytes32 to,
  uint amount
)
```

Calls the _transfer method to make a transfer on the internal ledger.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of server.

**Parameters**

1. bytes32 currency - The currency for transfer.
2. bytes32 from - The client to debit.
3. bytes32 to - The client to credit
4. uint amount - The amount to transfer.

**Returns**

none

**Example**

***



### **_transfer**

```js
function _transfer(
  bytes32 currency,
  bytes32 from,
  bytes32 to,
  uint amount
)
```

Transfers an amount of a specific currency from 'from' to 'to' on the ledger.

**Accessibility**

Private

**Conditions**

none

**Parameters**

1. bytes32 currency - The currency for transfer.
2. bytes32 from - The client to debit.
3. bytes32 to - The client to credit
4. uint amount - The amount to transfer.

**Returns**

none

**Example**

***



### **getLedgerEntry**

```js
function getLedgerEntry(
  bytes32 currency,
  bytes32 accountId
)
```

Gets a ledger entry. The balance of a particular currency for a specified accountId.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. bytes32 currency - The currency for transaction.
2. bytes32 accountId - The entry id.

**Returns**

1. uint - The currency amount linked to the accountId on the internal currency ledger.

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



### **createCrowdsale**

```js
function createCrowdsale(
  bytes32 _currencySymbol,
  bytes32 _borrowerId,
  bytes32 _invoiceId,
  string _invoiceNumber,
  uint _invoiceAmount,
  uint _fundingGoal,
  uint _platformTaxPercent,
  string _signedDocumentIPFSHash
)
```

Creates a new Crowdsale contract instance for an invoice crowdsale restricted to server.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of server
2. invoice Id and Number should not have been used in a previous crowdsale.

**Parameters**

1. bytes32 _currencySymbol - The currency symbol, e.g., GBP.
2. bytes32 _borrowerId - The unique borrower ID.
3. bytes32 _invoiceId - The unique invoice ID.
4. string _invoiceNumber - The unique invoice number.
5. uint _invoiceAmount - The invoice amount.
6. uint _fundingGoal - The funding goal of the borrower.
7. uint _platformTaxPercent - The percentage charged by the platform.
8. string_signedDocumentIPFSHash - The hash of related invoice documentation saved on IPFS.

**Returns**

none

**Example**

***



### **closeCrowdsale**

```js
function closeCrowdsale(
  address crowdsaleAddr
)
```

Close a crowdsale.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of server

**Parameters**

1. address crowdsaleAddr - The address of crowdsale to close

**Returns**

1. bool - A boolean value to indicate(True/False) whether the transaction is successful or not.

**Example**

***



### **bid**

```js
function bid(
  address crowdsaleAddr,
  uint groupIndex,
  bytes32 bidderId,
  string name,
  uint value
)
```

Allows a bidder to place a bid in an invoice crowdsale.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of server.
2. Crowdsale must still be in an Open state and dead line not reached or passed.

**Parameters**

1. address crowdsaleAddr - The address of the crowdsale contract.
2. uint groupIndex - The index/location of a group in a set of groups.
3. bytes32 bidderId - The bidder id/location in a set of bidders.
4. string name - The bidder name.
5. uint value - The bid value.
 

**Returns**

1. bool - A boolean value to indicate(True/False) whether the method call succeeded or not.

**Example**

***



### **initialBid**

```js
function initialBid(
  address crowdsaleAddr,
  string groupName,
  uint goal,
  bytes32 bidderId,
  string name,
  uint value
)
```

Allows a first time bidder to create a new group if they do not belong to a group and place an initial bid. This function creates a group and calls the bid() function.

**Accessibility**

Public

**Conditions**

1. msg.sender should be the same with the address of server.
2. Crowdsale must still be in an Open state and dead line not reached or passed.

**Parameters**

1. address crowdsaleAddr - The address of the crowdsale contract.
2. string groupName - The name of the new investor group to be created.
3. uint goal - The group funding goal.
4. bytes32 bidderId - The bidder id/location in a set of bidders.
5. string name - The bidder name.
6. uint value - The bid value.
 
**Returns**

1. bool - A boolean value to indicate(True/False) whether the method call succeeded or not.

**Example**

***



### **fundBeneficiary**

```js
function fundBeneficiary(
  address crowdsaleAddr
)
```

Funds an invoice crowdsale address with tokens.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address crowdsaleAddr - The invoice crowdsale address to fund.

**Returns**

none

**Example**

***



### **refundLosingGroups**

```js
function refundLosingGroups(
  address crowdsaleAddr
)
```

Transfers refund to loosing groups after crowdsale has closed. This function has to be split, because it might exceed the gas limit, if the groups and bidders are too many.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address crowdsaleAddr - The invoice crowdsale address to fund.

**Returns**

none

**Example**

***



### **refundLosingGroupBidder**

```js
function refundLosingGroupBidder(
  address crowdsaleAddr,
  uint groupIndex,
  uint bidderIndex
)
```

Transfers refund to a bidder after crowdsale has closed.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address crowdsaleAddr - The invoice crowdsale address to fund.
2. uint groupIndex - Group id used to find group among collection of groups.
3. uint bidderIndex - Bidder id used to find bidder among collection of bidders in a group.

**Returns**

none

**Example**

***



### **invoicePaymentReceived**

```js
function invoicePaymentReceived(
  address crowdsaleAddr,
  uint paidAmount
)
```

Transfers payment to invoice crowdsale contract waiting for payment.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of server

**Parameters**

1. address crowdsaleAddr - The invoice crowdsale address to fund.
2. uint paidAmount - The amount to be paid.

**Returns**

none

**Example**

***



### **fundWinnerGroup**

```js
function fundWinnerGroup(
  address crowdsaleAddr
)
```

Transfers funds/payment to bidders in winner group based on contributions/total bid.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address crowdsaleAddr - The invoice crowdsale address to fund.

**Returns**

none

**Example**

***



### **fundWinnerGroupBidder**

```js
function fundWinnerGroupBidder(
  address crowdsaleAddr,
  uint bidderIndex
)
```

Transfers funds/payment to a bidder in winner group.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. address crowdsaleAddr - The invoice crowdsale address to fund.
2. uint bidderIndex - The ID used to find the bidder among collection of bidders in the winner group  with winnerGroupIndex.

**Returns**

none

**Example**

***



### **createDepositContract**

```js
function createDepositContract(
  bytes32 clientId
)
```

Creates a new deposit contract linked to a client ID. This function triggers an event when deposit contract is created

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of server.

**Parameters**

1. bytes32 clientId - A client id linked to the deposit contract

**Returns**

none

**Example**

***



### **deposit**

```js
function deposit(
  bytes32 clientId,
  address tokenContract,
  bytes32 receiveCurrency,
  uint depositAmount,
  uint receiveAmount
)
```

Deposits an amount of tokens linked to a client ID. The client receives the receiveAmount in the receiveCurrency and  the amount is sent from populous and linked to clientId on the ledger in the specified currency. When the actor deposits funds into the platform, an equivalent amount of tokens is deposited into his account.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of server.

**Parameters**

1. bytes32 clientId - A client id linked to the deposit contract
2. address tokenContract - The token contract.
3. bytes32 receiveCurrency - The currency symbol.
4. uint depositAmount - The deposit amount.
5. uint receiveAmount - The receive amount.

**Returns**

1. bool - A boolean value indicating whether or not a deposit transaction has been made with success.

**Example**

***



### **releaseDeposit**

```js
function releaseDeposit(
  bytes32 clientId, 
  address tokenContract,
  bytes32 releaseCurrency,
  address receiver,
  uint depositIndex
)
```

Releases a deposit to an address/wallet.

**Accessibility**

Public

**Conditions**

msg.sender should be the same with the address of server.

**Parameters**

1. bytes32 clientId - A client id linked to the deposit contract
2. address tokenContract - The token contract.
3. bytes32 receiveCurrency - The currency symbol.
4. address receiver - The address/wallet of the receiver.
5. uint depositIndex - A boolean value indicating whether or not a deposit has been updated with success.

**Returns**

1. bool - A boolean value indicating whether or not a deposit transaction has been made with success.

**Example**

***




# **PopulousToken.sol**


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

This function is used to mint tokens.

**Accessibility**

Public

**Conditions**

none

**Parameters**

1. uint amount - The number of tokens to mint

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



