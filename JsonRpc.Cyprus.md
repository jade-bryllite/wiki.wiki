# Bryllite JSON-RPC for Cyprus
jade edited this page on 2019-10-20 
version: 0.4.9a

## JSON RPC API

[JSON](https://json.org) is a lightweight data-interchange format. It can represent numbers, strings, ordered sequences of values, and collections of name/value pairs.

[JSON-RPC](https://jsonrpc.org/specification) is a stateless, light-weight remote procedure call (RPC) protocol. Primarily this specification defines several data structures and the rules around their processing. It is transport agnostic in that the concepts can be used within the same process, over sockets, over HTTP, or in many various message passing environments. It uses JSON (RFC 4627) as data format.

### JSON-RPC Endpoint
Default JSON-RPC endpoints:

| Service | URL 
|------|-------
| Be4 | http://localhost:4742 
| Cyprus | http://localhost:9627
| PoA | http://localhost:9034

### Hex value encoding
At present there are two key datatypes that are passed over JSON: unformatted byte arrays and quantities. Both are passed with a hex encoding, however with different requirements to formatting:

When encoding QUANTITIES (integers, numbers): encode as hex, prefix with "0x", the most compact representation (slight exception: zero should be represented as "0x00"). 
Examples:
* 0x41 (65 in decimal)
* 0x0400 (1024 in decimal)
* WRONG: 0x (should always have at least one digit - zero is "0x00")
* WRONG: 0x400 (hex string shoud be even digit - valid is "0x0400")
* WRONG: ff (must be prefixed 0x)

### The Default block parameter
The following methods have an extra default block parameter:
* [cyprus_getBalance](#cyprus_getbalance)
* [cyprus_getTransactionCount](#cyprus_gettransactioncount)
* [cyprus_getBlockTransactionCountByNumber](#cyprus_getblocktransactioncountbynumber)
* [cyprus_getBlockByNumber](#cyprus_getblockbynumber)
* [cyprus_getTransactionByBlockNumberAndIndex](#cyprus_gettransactionbyblocknumberandindex)

When requests are made that act on the state of bryllite, the last default block parameter determines the height of the block.

The following options are possible for the defaultBlock parameter:
* `HEX string` - an integer block number
* `String "earliest"` - for the earliest/genesis block
* `String "latest"` - for the latest mined block
* `String "pending"` - for the pending state/transactions

### Curl Examples Explained
The curl options below might return a response where the node complains about the content type, this is because the --data option sets the content type to application/x-www-form-urlencoded . If your node does complain, manually set the header by placing -H "Content-Type: application/json" at the start of the call.

The examples also do not include the URL/IP & port combination which must be the last argument given to curl e.x. 127.0.0.1:9627

### JSON-RPC methods
* [web4b_getVersion](#web4b_getversion)
* [web4b_getTime](#web4b_gettime)
* [web4b_sha3](#web4b_sha3)
* [web4b_coinbase](#web4b_coinbase)
* [web4b_mining](#web4b_mining)
* [cyprus_blockNumber](#cyprus_blocknumber)
* [cyprus_getBalance](#cyprus_getbalance)
* [cyprus_getBalanceByUid](#cyprus_getbalancebyuid)
* [cyprus_getTransactionCount](#cyprus_gettransactioncount)
* [cyprus_getTransactionCountByUid](#cyprus_gettransactioncountbyuid)
* [cyprus_getBlockTransactionCountByHash](#cyprus_getblocktransactioncountbyhash)
* [cyprus_getBlockTransactionCountByNumber](#cyprus_getblocktransactioncountbynumber)
* [cyprus_sendRawTransaction](#cyprus_sendrawtransaction)
* [cyprus_getBlockByHash](#cyprus_getblockbyhash)
* [cyprus_getBlockByNumber](#cyprus_getblockbynumber)
* [cyprus_getTransactionByHash](#cyprus_gettransactionbyhash)
* [cyprus_getTransactionsByAddress](#cyprus_gettransactionsbyaddress)
* [cyprus_getTransactionsByUid](#cyprus_gettransactionsbyuid)
* [cyprus_getTransactionByBlockHashAndIndex](#cyprus_gettransactionbyblockhashandindex)
* [cyprus_getTransactionByBlockNumberAndIndex](#cyprus_gettransactionbyblocknumberandindex)
* [cyprus_getTransactionReceipt](#cyprus_gettransactionreceipt)
* [cyprus_pendingtransactions](#cyprus_pendingtransactions)

## JSON RPC API Reference
___
#### web4b_getVersion
Returns the current bridge version.

**Parameters**
none

**Returns**
`String` - The current version.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "web4b_getVersion", "params": [], "id": 67}'

// Result
{
    "id": 67,
    "jsonrpc": "2.0",
    "result": ["cyprus/v0.4.9"]
}
~~~

___
#### web4b_getTime
Returns the current bridge time. [Unix Epoch Time](https://www.epochconverter.com/clock)

**Parameters**
none

**Returns**
`QUANTITY` - Unix Epoch time in milliseconds.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "web4b_getTime", "params": [], "id": 0}'

// Result
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": [
    "0x016de85e3c8e"    // 1571561553038
  ]
}
~~~

___
#### web4b_sha3
Returns Keccak-256 (*not* the standardized SHA3-256) of the given data.

**Parameters**
1. `DATA` - the data to convert into a SHA3 hash. (should be hex string )

**Example Parameters**
~~~js
"params": [
    "0x68656c6c6f20776f726c64"
]
~~~

**Returns**
`DATA` - The SHA3 result of the given data.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "web4b_sha3", "params": ["0x68656c6c6f20776f726c64"], "id": 64}'

// Result
{
    "id":64,
    "jsonrpc": "2.0",
    "result":[
        "0x47173285a8d7341e5e972fc677286384f802f8ef42a5ec5f03bbfa254cb01fad"
    ]
}
~~~

___
#### web4b_coinbase
Returns the bridge coinbase address.

**Parameters**
none

**Returns**
`DATA` - the current coinbase address.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "web4b_coinbase", "params": [], "id": 64}'

// Result
{
  "jsonrpc": "2.0",
  "id": 64,
  "result": [
    "0x2b8c9ac4d8783e0c16c950e1a6c0b4f73eb7f294"
  ]
}
~~~

___
#### web4b_mining
Returns `true` if bridge is actively mining new blocks.

**Parameters**
none

**Returns**
`Boolean` - returns `true` of the bridge is mining, otherwise `false`.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "web4b_mining", "params": [], "id": 0}'

// Result
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": [
    true
  ]
}
~~~

___
#### cyprus_blockNumber
Returns the number of most recent block.

**Parameters**
none

**Returns**
`QUANTITY` - integer of the current block number the bridge is on.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_blockNumber", "params": [], "id": 1}'

// Result
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    "0x64"  // 100
  ]
}
~~~

___
#### cyprus_getBalance
Returns the balance of the account of given address.

**Parameters**
1. `DATA` - address to check for balance.
1. `QUANTITY|TAG` - integer block number, or the string `"latest"`, `"earliest"` or `"pending"`, see the [default block parameter](#the-default-block-parameter)

**Example Parameters**
~~~js
params:[
    "0x2b8c9ac4d8783e0c16c950e1a6c0b4f73eb7f294", "latest"
]
~~~

**Returns**
`QUANTITY` - integer of the current balance in beryl.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getBalance", "params": ["0x2b8c9ac4d8783e0c16c950e1a6c0b4f73eb7f294", "latest"], "id": 32}'

// Result
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    "0xe662cbc700"  // 989500000000 (98.95 BRC)
  ]
}
~~~

___
#### cyprus_getBalanceByUid
Returns the balance of the account of given Game.Uid.

**Parameters**
1. `String` - Game.Uid to check for balance.
1. `QUANTITY|TAG` - integer block number, or the string `"latest"`, `"earliest"` or `"pending"`, see the [default block parameter](#the-default-block-parameter)

**Example Parameters**
~~~js
params:[
    "userid@bryllite.com", "latest"
]
~~~

**Returns**
`QUANTITY` - integer of the current balance in beryl.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getBalanceByUid", "params": ["userid@bryllite.com", "latest"], "id": 32}'

// Result
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    "0xe662cbc700"  // 989500000000 (98.95 BRC)
  ]
}
~~~

___
#### cyprus_getTransactionCount
Returns the number of transactions *sent* from an address. a.k.a `nonce`

**Parameters**
1. `DATA` - address to check for balance.
1. `QUANTITY|TAG` - integer block number, or the string `"latest"`, `"earliest"` or `"pending"`, see the [default block parameter](#the-default-block-parameter)

**Example Parameters**
~~~js
params:[
    "0x2b8c9ac4d8783e0c16c950e1a6c0b4f73eb7f294", "pending"
]
~~~

**Returns**
`QUANTITY` - integer of the number of transactions send from given address.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getTransactionCount", "params": ["0x2b8c9ac4d8783e0c16c950e1a6c0b4f73eb7f294", "pending"], "id": 32}'

// Result
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    "0x05"  // 5
  ]
}
~~~

___
#### cyprus_getTransactionCountByUid
Returns the number of transactions *sent* from an Game.Uid. a.k.a `nonce`

**Parameters**
1. `String` - Game.Uid to check for balance.
1. `QUANTITY|TAG` - integer block number, or the string `"latest"`, `"earliest"` or `"pending"`, see the [default block parameter](#the-default-block-parameter)

**Example Parameters**
~~~js
params:[
    "userid@bryllite.com", "pending"
]
~~~

**Returns**
`QUANTITY` - integer of the number of transactions send from given Game.Uid.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getTransactionCountByUid", "params": ["userid@bryllite.com", "pending"], "id": 32}'

// Result
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    "0x05"  // 5
  ]
}
~~~

___
#### cyprus_getBlockTransactionCountByHash
Returns the number of transactions in a block matching the given block hash.

**Parameters**
`DATA` - hash of a block.

**Example Parameters**
~~~js
params:[
    "0x89c11a7d8e927431d453f46c0ad1cfbbd50e39aac450d907d1b8768667d01a0c"
]
~~~

**Returns**
`QUANTITY` - integer of the number of transactions in this block.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getBlockTransactionCountByHash", "params": ["0x89c11a7d8e927431d453f46c0ad1cfbbd50e39aac450d907d1b8768667d01a0c"], "id": 32}'

// Result
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    "0x01"
  ]
}
~~~

___
#### cyprus_getBlockTransactionCountByNumber
Returns the number of transactions in a block matching the given block number.

**Parameters**
`QUANTITY|TAG` - integer of a block number, or the string `"earliest"`, `"latest"` or `"pending"`, as in the [default block parameter](#the-default-block-parameter)


**Example Parameters**
~~~js
params:[
    "0x63"  // 99
]
~~~

**Returns**
`QUANTITY` - integer of the number of transactions in this block.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getBlockTransactionCountByNumber", "params": ["0x63"], "id": 32}'

// Result
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    "0x01"
  ]
}
~~~

___
#### cyprus_sendRawTransaction
Creates a signed cyprus transaction for transfer or payout.

**Parameters**
`DATA` - The signed transaction data.

**Example Parameters**
~~~js
params:[
    "0xf8818400000000840000000080845daae45094e9f5e6d433316e4abfeff8c40ac405b735129501880000000005f5e10084000000008800000000000000008080b841732f528f57e1b0aea54d9bd6a9b250770a2389eeaa202675d9f5845c005bf65d80d37c68d7f04bfd8d9aea8d45b5ee3b504c433dcfc7dd75fe0b11d56867fa3301"
]
~~~

**Returns**
`DATA` - the transaction hash, or the zero hash if the transaction is not yet available or failed.

Use [cyprus_getTransactionReceipt](#cyprus_gettransactionreceipt) to get result of transaction.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_sendRawTransaction", "params": [{see avobe}], "id": 32}'

// Result
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    "0x3fc20bc4542b0697990b0558fcda7a1d2aa10e5cacd6154b6dcf7377abd0ba64"
  ]
}
~~~

___
#### cyprus_getBlockByHash
Returns information about a block by hash.

**Parameters**
1. `DATA` - Hash of a block.
1. `NUMBER` - If `0x00(default)` it returns the transaction object(json) with tx hashes, 
if `0x01` it returns the transaction object(json) with tx object,
if `0x02` it returns the raw block data ( block rlp ).

**Example Parameters**
~~~js
params:[
    "0x3680cf9f286b4be0ee96f2bf0016816cf82c6810189a0a68218fe305c31ad4f5", "0x00"
]
~~~

**Returns**
`Object` - A block object, or `null` when no block was found:
* `hash`: `DATA` - hash of the block.
* `number`: `QUANTITY` - the block number.
* `chain`: `DATA` - network id.
* `version`: `DATA` - version.
* `timestamp`: `QUANTITY` - the unix timestamp for when the block was collated.
* `coinbase`: `DATA` - the address of the beneficiary to whom the mining rewards were given.
* `parentHash`: `DATA` - hash of the parent block.
* `transactionRoot`: `DATA` - the root of the transaction trie of the block.
* `stateRoot`: `DATA` - the root of the final state trie of the block.
* `nonce`: `DATA` - nonce.
* `data`: `DATA` - data.
* `extra`: `DATA` - the "extra data" field of this block.
* `transactions`: `Array` - Array of transaction objects, or array of txid depending on the given parameter.
* `size`: `QUANTITY` - integer the size of this block in bytes.
* `gasUsed`: `QUANTITY` - the total used gas by all transactions in this block.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getBlockByHash", "params": ["0x3680cf9f286b4be0ee96f2bf0016816cf82c6810189a0a68218fe305c31ad4f5", "0x00"], "id": 32}'

// Result if 2nd parameter is '0x00'
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    {
      "hash": "0x3680cf9f286b4be0ee96f2bf0016816cf82c6810189a0a68218fe305c31ad4f5",
      "number": "0x1e",
      "chain": "0x80",
      "version": "0x00",
      "timestamp": "0x5daef7bc",
      "coinbase": "0x2b8c9ac4d8783e0c16c950e1a6c0b4f73eb7f294",
      "parentHash": "0x870487eb27820c1d6a8be9974a161cdd6a98adf11464cdd40a36ed2627a59bcf",
      "transactionRoot": "0x67a3c612b64bee0bbf1434f9fee4dbc6af88006cf5e1ba476e645b6d72b8c93e",
      "stateRoot": "0x79ce64d8874ebfe635406dd8b44781b1e9b97d9187e2d4feb89b4d9f9c579614",
      "nonce": "0x472a68d52e0c7afb",
      "data": "",
      "extra": "",
      "transactions": [
        "0x1d5b22adbd9975c00d2ea5a5ca5b292ee059b3dff6ef009124e677bfb750e8d3"
      ],
      "size": "0x012b",
      "gasUsed": "0x00"
    }
  ]
}

// Result if 2nd parameter is '0x02'
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    "0xf90128b89cf89a8180840000000080845daef7bc88000000000000001e942b8c9ac4d8783e0c16c950e1a6c0b4f73eb7f2948088472a68d52e0c7afba0870487eb27820c1d6a8be9974a161cdd6a98adf11464cdd40a36ed2627a59bcfa067a3c612b64bee0bbf1434f9fee4dbc6af88006cf5e1ba476e645b6d72b8c93ea079ce64d8874ebfe635406dd8b44781b1e9b97d9187e2d4feb89b4d9f9c5796148080b888f886b884f8828180840000000003845daef7b99466012c3c52b40b604081f240b099ad73a8e9abcd880000000005f5e1008800000000000000008800000000000000028080b841722664af40dae172b9ed794f53ea016c72d1d8b4982f09282bbd1fd7c2e0b063137e67370cb32086b6013039d1e0f29626c5a304b3178f8c4d51526bb419280b00"
  ]
}
~~~

___
#### cyprus_getBlockByNumber
Returns information about a block by number.

**Parameters**
1. `QUANTITY|TAG` - Integer of a block number, or the string `"earliest"`, `"latest"`, or `"pending"`, as in the [default block parameter](#the-default-block-parameter)
1. `NUMBER` - If `0x00(default)` it returns the transaction object(json) with tx hashes, 
if `0x01` it returns the transaction object(json) with tx object,
if `0x02` it returns the raw block data ( block rlp ).

**Example Parameters**
~~~js
params:[
    "0x1e", // 30
    "0x00"
]
~~~

**Returns**
See [cyprus_getBlockByHash](#cyprus_getblockbyhash)

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getBlockByNumber", "params": ["0x1e", "0x01"], "id": 32}'

// Result ( 2nd parameter is '0x01' )
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    {
      "hash": "0x3680cf9f286b4be0ee96f2bf0016816cf82c6810189a0a68218fe305c31ad4f5",
      "number": "0x1e",
      "chain": "0x80",
      "version": "0x00",
      "timestamp": "0x5daef7bc",
      "coinbase": "0x2b8c9ac4d8783e0c16c950e1a6c0b4f73eb7f294",
      "parentHash": "0x870487eb27820c1d6a8be9974a161cdd6a98adf11464cdd40a36ed2627a59bcf",
      "transactionRoot": "0x67a3c612b64bee0bbf1434f9fee4dbc6af88006cf5e1ba476e645b6d72b8c93e",
      "stateRoot": "0x79ce64d8874ebfe635406dd8b44781b1e9b97d9187e2d4feb89b4d9f9c579614",
      "nonce": "0x472a68d52e0c7afb",
      "data": "",
      "extra": "",
      "transactions": [
        {
          "hash": "0x1d5b22adbd9975c00d2ea5a5ca5b292ee059b3dff6ef009124e677bfb750e8d3",
          "chain": "0x80",
          "version": "0x00",
          "timestamp": "0x5daef7b9",
          "from": "0x91de978c7bc2ead10b32965cbf8b664f650ffe1f",
          "to": "0x66012c3c52b40b604081f240b099ad73a8e9abcd",
          "value": "0x05f5e100",
          "gas": "0x00",
          "nonce": "0x02",
          "input": "",
          "extra": "",
          "v": "0x00",
          "r": "0x63b0e0c2d71fbd2b28092f98b4d8d1726c01ea534f79edb972e1da40af642672",
          "s": "0x0b2819b46b52514d8c8f17b304a3c52696f2e0d1393001b68620b30c37677e13",
          "size": "0x84"
        }
      ],
      "size": "0x012b",
      "gasUsed": "0x00"
    }
  ]
}
~~~

___
#### cyprus_getTransactionByHash
Returns the information about a transaction by transaction hash.

**Parameters**
`DATA` - Hash of a transaction

**Example Parameters**
~~~js
params:[
    "0x1d5b22adbd9975c00d2ea5a5ca5b292ee059b3dff6ef009124e677bfb750e8d3"
]
~~~

**Returns**
`Object` - A Transaction object, or `null` when no transaction was found:
* `blockHash`: `DATA` - hash of the block where this transaction was in. `null` when it is pending.
* `blockNumber`: `QUANTITY` - block number where this transaction was in. `null` when it is pending.
* `transactionIndex`: `QUANTITY` - integer of the transaction's index position in the block. `null` when it is pending.
* `hash`: `DATA` - hash of the transaction.
* `chainId`: `DATA` - network id.
* `version`: `DATA` - version.
* `timestamp`: `QUANTITY` - the unix timestamp for when the transaction was created.
* `from`: `DATA` - address of the sender.
* `to`: `DATA` - address of the receiver.
* `value`: `QUANTITY` - value transferred in beryl.
* `gas`: `QUANTITY` - gas provided by the sender.
* `nonce`: `DATA` - the number of transactions made by the sender prior to this one.
* `input`: `DATA` - the data send along with the transaction.
* `extra`: `DATA` - the "extra data" field of this transaction.
* `v`: `QUANTITY` - ECDSA recovery id.
* `r`: `QUANTITY` - ECDSA signature r.
* `s`: `QUANTITY` - ECDSA signature s.
* `size`' : `QUANTITY` - integer the size of this transaction in bytes.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getTransactionByHash", "params": ["0x1d5b22adbd9975c00d2ea5a5ca5b292ee059b3dff6ef009124e677bfb750e8d3"], "id": 32}'

// Result
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    {
      "blockNumber": "0x1e",
      "blockHash": "0x3680cf9f286b4be0ee96f2bf0016816cf82c6810189a0a68218fe305c31ad4f5",
      "TransactionIndex": "0x00",
      "hash": "0x1d5b22adbd9975c00d2ea5a5ca5b292ee059b3dff6ef009124e677bfb750e8d3",
      "chain": "0x80",
      "version": "0x00",
      "timestamp": "0x5daef7b9",
      "from": "0x91de978c7bc2ead10b32965cbf8b664f650ffe1f",
      "to": "0x66012c3c52b40b604081f240b099ad73a8e9abcd",
      "value": "0x05f5e100",
      "gas": "0x00",
      "nonce": "0x02",
      "input": "",
      "extra": "",
      "v": "0x00",
      "r": "0x63b0e0c2d71fbd2b28092f98b4d8d1726c01ea534f79edb972e1da40af642672",
      "s": "0x0b2819b46b52514d8c8f17b304a3c52696f2e0d1393001b68620b30c37677e13",
      "size": "0x84"
    }
  ]
}
~~~

___
#### cyprus_getTransactionsByAddress
Returns the transaction history of given address.

**Parameters**
1. `DATA` - address to check history.
1. `Boolean` - If `true` it returns array of tx object, or `false` it returns array of tx hashes.

**Example Parameters**
~~~js
params:[
    "0xe9f5e6d433316e4abfeff8c40ac405b735129501", true
]
~~~

**Returns**
Array of tx information associated with given address. 
For tx object, See [cyprus_getTransactionByHash](#cyprus_gettransactionbyhash)

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getTransactionByAddress", "params": ["0xe9f5e6d433316e4abfeff8c40ac405b735129501", true], "id": 32}'

// result if 2nd parameter is true
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    {
      "hash": "0x3c48c66329c426380ab945711dcdba4c52ee92ffea64171c0bf197310ad90f5b",
      "chain": "0x00",
      "version": "0x00",
      "timestamp": "0x5db2c4eb",
      "from": "0x2b8c9ac4d8783e0c16c950e1a6c0b4f73eb7f294",
      "to": "0xdb5e402f70b4f9a1b3d09ba9341ffa393823b71b",
      "value": "0x3b9aca00",
      "gas": "0x00",
      "nonce": "0x01",
      "input": "",
      "extra": "",
      "v": "0x01",
      "r": "0x10186e3715a4c93084d619237bb8b0395e4d29c94b093fd1bcba21e1332ba408",
      "s": "0x29556e35b26de22e4181f13690270243701fdb8f074cfcbc8043c713b918442d",
      "size": "0x6b"
    },
    {
      "hash": "0x9d6446ab8fffaea6feb949c97a6f87d84b6f029b049a6da12b6aee2ed7f704a0",
      "chain": "0x00",
      "version": "0x00",
      "timestamp": "0x5db2c40b",
      "from": "0x2b8c9ac4d8783e0c16c950e1a6c0b4f73eb7f294",
      "to": "0xe9f5e6d433316e4abfeff8c40ac405b735129501",
      "value": "0x3b9aca00",
      "gas": "0x00",
      "nonce": "0x00",
      "input": "",
      "extra": "",
      "v": "0x01",
      "r": "0xa092b41525f9082cd36426c28c80070356e11089fb20ebd1561e775ce2507ecc",
      "s": "0x61adca608288af6272dc8e7504f9707e06683aa5678e10516e4941bb03da0191",
      "size": "0x6b"
    }
  ]
}

// result if 2nd parameter is false
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    "0x3c48c66329c426380ab945711dcdba4c52ee92ffea64171c0bf197310ad90f5b",
    "0x9d6446ab8fffaea6feb949c97a6f87d84b6f029b049a6da12b6aee2ed7f704a0"
  ]
}
~~~

___
#### cyprus_getTransactionsByUid
Returns the transaction history of given uid.

**Parameters**
1. `String` - uid to check history.
1. `Boolean` - If `true` it returns array of tx object, or `false` it returns array of tx hashes.

**Example Parameters**
~~~js
params:[
    "userid@bryllite.com", true
]
~~~

**Returns**
Array of tx information associated with given uid. 
For tx object, See [cyprus_getTransactionByHash](#cyprus_gettransactionbyhash)

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getTransactionByUid", "params": ["userid@bryllite.com", true], "id": 32}'
~~~
Result See [cyprus_getTransactionsByAddress](#cyprus_gettransactionsbyaddress)

___
#### cyprus_getTransactionByBlockHashAndIndex
Returns the information about a transaction by block hash and transaction index position.

**Parameters**
1. `DATA` - Hash of a block.
1. `QUANTITY` - integer of the transaction index position.

**Example Parameters**
~~~js
params:[
    "0x89c11a7d8e927431d453f46c0ad1cfbbd50e39aac450d907d1b8768667d01a0c",
    "0x00" // 0
]
~~~

**Returns**
See [cyprus_getTransactionByHash](#cyprus_gettransactionbyhash)

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getTransactionByBlockHashAndIndex", "params": ["0x89c11a7d8e927431d453f46c0ad1cfbbd50e39aac450d907d1b8768667d01a0c", "0x00"], "id": 32}'
~~~
Result See [cyprus_getTransactionByHash](#cyprus_gettransactionbyhash)

___
#### cyprus_getTransactionByBlockNumberAndIndex
Returns the information about a transaction by block number and transaction index position.

**Parameters**
1. `QUANTITY|TAG` - a block number, or the string `"earliest"`, `"latest"` or `"pending"`, as in the [default block parameter](#the-default-block-parameter).
1. `QUANTITY` - the transaction index position.

**Example Parameters**
~~~js
params:[
    "0x63", // 99
    "0x00" // 0
]
~~~

**Returns**
See [cyprus_getTransactionByHash](#cyprus_gettransactionbyhash)

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getTransactionByBlockNumberAndIndex", "params": ["0x63", "0x00"], "id": 32}'
~~~
Result see [cyprus_getTransactionByHash](#cyprus_gettransactionbyhash)

___
#### cyprus_getTransactionReceipt
Returns the receipt of a transaction by transaction hash.
**Note** That the receipt is not available for pending transactions.

**Parameters**
`DATA` - Hash of a transaction

**Example Parameters**
~~~js
params:[
    "0x1d5b22adbd9975c00d2ea5a5ca5b292ee059b3dff6ef009124e677bfb750e8d3"
]
~~~

**Returns**
`Object` - A Transaction receipt object, or `null` when no transaction was found:
* `blockHash`: `DATA` - hash of the block where this transaction was in.
* `blockNumber`: `QUANTITY` - block number where this transaction was in.
* `transactionIndex`: `QUANTITY` - integer of the transaction's index position in the block.
* `hash`: `DATA` - hash of the transaction.
* `chainId`: `DATA` - network id.
* `version`: `DATA` - version.
* `timestamp`: `QUANTITY` - the unix timestamp for when the transaction was created.
* `from`: `DATA` - address of the sender.
* `to`: `DATA` - address of the receiver.
* `value`: `QUANTITY` - value transferred in beryl.
* `gas`: `QUANTITY` - gas provided by the sender.
* `nonce`: `DATA` - the number of transactions made by the sender prior to this one.
* `input`: `DATA` - the data send along with the transaction.
* `extra`: `DATA` - the "extra data" field of this transaction.
* `v`: `QUANTITY` - ECDSA recovery id.
* `r`: `QUANTITY` - ECDSA signature r.
* `s`: `QUANTITY` - ECDSA signature s.
* `size`' : `QUANTITY` - integer the size of this transaction in bytes.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_getTransactionReceipt", "params": ["0x1d5b22adbd9975c00d2ea5a5ca5b292ee059b3dff6ef009124e677bfb750e8d3"], "id": 32}'

// Result
{
  "jsonrpc": "2.0",
  "id": 32,
  "result": [
    {
      "blockNumber": "0x1e",
      "blockHash": "0x3680cf9f286b4be0ee96f2bf0016816cf82c6810189a0a68218fe305c31ad4f5",
      "transactionIndex": "0x00",
      "hash": "0x1d5b22adbd9975c00d2ea5a5ca5b292ee059b3dff6ef009124e677bfb750e8d3",
      "chain": "0x80",
      "version": "0x00",
      "timestamp": "0x5daef7b9",
      "from": "0x91de978c7bc2ead10b32965cbf8b664f650ffe1f",
      "to": "0x66012c3c52b40b604081f240b099ad73a8e9abcd",
      "value": "0x05f5e100",  // 1 BRC
      "gas": "0x00",
      "nonce": "0x02",  // 2
      "input": "",
      "extra": "",
      "v": "0x00",
      "r": "0x63b0e0c2d71fbd2b28092f98b4d8d1726c01ea534f79edb972e1da40af642672",
      "s": "0x0b2819b46b52514d8c8f17b304a3c52696f2e0d1393001b68620b30c37677e13",
      "size": "0x84"
    }
  ]
}
~~~

___
#### cyprus_pendingTransactions
Returns the pending transactions list.

**Parameters**
none

**Returns**
`Array` - a list of pending transactions.

**Example**
~~~js
// Request
curl -X POST --data '{"jsonrpc": "2.0", "method": "cyprus_pendingTransactions", "params": [], "id": 1}'

// Result
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    {
      "hash": "0x3fc20bc4542b0697990b0558fcda7a1d2aa10e5cacd6154b6dcf7377abd0ba64",
      "chain": "0x00",
      "version": "0x00",
      "from": "0x2b8c9ac4d8783e0c16c950e1a6c0b4f73eb7f294",
      "to": "0xe9f5e6d433316e4abfeff8c40ac405b735129501",
      "value": "0x05f5e100", // 1.0 BRC
      "gas": "0x00",
      "nonce": "0x04", // 4
      "input": "",
      "extra": "",
      "v": "0x00",
      "r": "0x93336145bd1d632b656c8f493069dd537604bee68cf6596727de5542c064b581",
      "s": "0x599e56a5a5cacd22b2ed26cc5552a7522f99d2d5fa76f696336faae708b03549",
      "size": "0x84"
    }
  ]
}
~~~
