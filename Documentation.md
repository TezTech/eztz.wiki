# Getting Started
The purpose of eztz.js is to allow developers to easily integrate the Tezos blockchain within web and node-based apps. Inspired by ethereum's web3 library, eztz contains a very broad range of Tezos related functions. eztz can communicate with an Tezos node that exposes the RPC API, and provides the ability to generate keys, sign/verify messages, interact with contracts and more.

Checkout our ReadMe for Installation and Usage instructions.

## API Reference
The eztz library is split into 4 main parts:
* eztz.crypto - responsible for key generation, message signing and verification
* eztz.node - responsible for communication and connection with Tezos nodes
* eztz.rpc - a direct representation of the Tezos node JSON RPC API
* eztz.contract - responsible for interacting with and deploying contracts

#### eztz.generateMnemonic()
Returns a mnemonic to be used for the key generator (string)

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

#### eztz.crypto.verify(bytes, signature, pk)

### eztz.node
The node object is required for communicating with a Tezos Node (or Node Network).

#### eztz.node.setProvider(provider)

#### eztz.node.resetProvider()

#### eztz.node.query(endpoint, data)

### eztz.rpc
The rpc object is designed to implement the Tezos RPC API directly - this is currently in development, but we will be working toward completing this ASAP.

#### eztz.rpc.getHead()

#### eztz.rpc.sendOperation(operation, keys, fee)

#### eztz.rpc.getBalance(address)

### eztz.contract
__Under Development__

