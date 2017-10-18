# Getting Started
The purpose of eztz.js is to allow developers to easily integrate the Tezos blockchain within web and node-based apps. Inspired by ethereum's web3 library, eztz contains a very broad range of Tezos related functions. eztz can communicate with an Tezos node that exposes the RPC API, and provides the ability to generate keys, sign/verify messages, interact with contracts and more.

Checkout our ReadMe for Installation and Usage instructions.

## API Reference
The eztz library is split into 4 main parts:
* eztz.crypto - responsible for key generation, message signing and verification
* eztz.node - responsible for communication and connection with Tezos nodes
* eztz.rpc - a direct representation of the Tezos node JSON RPC API
* eztz.contract - responsible for interacting with and deploying contracts
There are also 2 additional helper parts:
* eztz.utility - a number of utility functions
* eztz.prefix - various Tezos specific prefixes to be used with key base58check encode/decode

### eztz.crypto
The crypto object provides key generation, message signing and verification functionality.

#### eztz.crypto.generateKeys(mnemonic, passphrase)
Returns an object with generated keys and associated data in a deterministic way
```javascript
{
    mnemonic : mnemonic, // The mneomic used
    passphrase : passphrase, // The passphrase used
    sk : sk, // The secret/private key hash (sk - starts with edsk)
    pk : pk, // The public key hash (pk - starts with edpk)
    pkh : pkh, // The public key hash (pkh or id - starts with tz1)
}
```
#### eztz.crypto.generateKeysNoSeed()
Returns an object with generated keys and associated data in a non-dertministic way
```javascript
{
    sk : sk, // The secret/private key hash (sk - starts with edsk)
    pk : pk, // The public key hash (pk - starts with edpk)
    pkh : pkh, // The public key hash (pkh or id - starts with tz1)
}
```
#### eztz.crypto.generateKeysSalted(mnemonic, passphrase)
Returns an object with generated keys and associated data in a deterministic way using a random salt
```javascript
{
    mnemonic : mnemonic, // The mneomic used
    passphrase : passphrase, // The passphrase used
    salt : salt, // The random generated salt
    sk : sk, // The secret/private key hash (sk - starts with edsk)
    pk : pk, // The public key hash (pk - starts with edpk)
    pkh : pkh, // The public key hash (pkh or id - starts with tz1)
}
```
#### eztz.crypto.generateKeysFromSeedMulti(mnemonic, passphrase, n)
Returns an object with generated keys and associated data in a deterministic way, where n can be used to produce multiple addresses with a single mnemonic/passphrase pair.
```javascript
{
    mnemonic : mnemonic, // The mneomic used
    passphrase : passphrase, // The passphrase used
    n : n, // The index used
    sk : sk, // The secret/private key hash (sk - starts with edsk)
    pk : pk, // The public key hash (pk - starts with edpk)
    pkh : pkh, // The public key hash (pkh or id - starts with tz1)
}
```
#### eztz.crypto.sign(bytes, sk)
Returns an object of the signed bytes to use with the Tezos network.
```javascript
{
    bytes: bytes, // original bytes
    sig: sig, // signature of signed bytes, ArrayBuffer
    edsig: edsig, // b58cencoded edsig for signature
    sbytes: sbytes, // hex encoded string containing the original bytes followed by the signature
}
```
#### eztz.crypto.verify(bytes, signature, pk)
Returns true if signature is a verified signature of bytes using the sk of pk. False otherwise.

#### eztz.generateMnemonic()
Returns a mnemonic to be used for the key generator (string)

### eztz.node
The node object is required for communicating with a Tezos Node (or Node Network).

#### eztz.node.setProvider(provider)
#### eztz.node.resetProvider()
#### eztz.node.query(endpoint, data)

### eztz.rpc
The rpc object is designed to implement the Tezos RPC API directly - this is currently in development, but we will be working toward completing this ASAP.

#### eztz.rpc.getHead()
Returns a eztz.node.query Promise containing the current head object returned from the connected node.
```javascript
eztz.rpc.getHead().then(function(res){
  console.log(res); // Head object
}).catch(function(e){});
```
#### eztz.rpc.sendOperation(operation, keys, fee)
Returns a eztz.node.query Promise containing the operation hash object returned from the connected node.
```javascript
var operation = {
  "kind": "transaction",
  "amount": 100, // This is in centiles, i.e. 100 = 1.00 tez
  "destination": "tz1NhhF1S6qhhEepykUyFmpvd6wBuTAbmToD"
};
eztz.rpc.sendOperation(operation, keys, 0).then(function(res){
  console.log(res); // Operation result
}).catch(function(e){});
```
#### eztz.rpc.getBalance(address)
Returns a eztz.node.query Promise containing the balance of address
```javascript
eztz.rpc.getBalance("tz1...").then(function(res){
  console.log(res); // Balance
}).catch(function(e){});
```

### eztz.contract
__Under Development__