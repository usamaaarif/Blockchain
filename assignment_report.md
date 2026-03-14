# Assignment 3: Ethereum and smart contract

**Report by Agent**

## Step 1: Install go-ethereum (geth)
Downloaded and installed **geth v1.7.3**.

```
Geth
Version: 1.7.3-stable
```

## Step 2: Check command line and management APIs
Ran the private network with RPC options:
```bash
.\geth-zip\geth-windows-amd64-1.7.3-4bb3c89d\geth.exe --networkid 8070 --mine --minerthreads 1 --datadir "." --nodiscover --rpc --rpcport "8545" --port "30303" --rpccorsdomain "*" --nat "any" --rpcapi eth,web3,personal,net --unlock 0 --password ./password.sec console
```

## Step 3: Building Private Network
Created `genesis.json`:
```json
{
  "config": {
    "chainId": 8070,
    "homesteadBlock": 1,
    "eip150Block": 2,
    "eip155Block": 3,
    "eip158Block": 3,
    "byzantiumBlock": 4,
    "ethash": {}
  },
  "nonce": "0x0",
  "timestamp": "0x5a552288",
  "extraData": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "gasLimit": "0x47b760",
  "difficulty": "0x100000",
  "mixHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
  "coinbase": "0x0000000000000000000000000000000000000000",
  "alloc": {
    "0x0000000000000000000000000000000000000000": { "balance": "0x1" },
    "0x0000000000000000000000000000000000000001": { "balance": "0x1" }
  },
  "number": "0x0",
  "gasUsed": "0x0",
  "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000"
}
```

## Step 4: Generate addresses / Mine Ether / Check balance
Generated 3 accounts:
```javascript
> eth.accounts
["0xde46bcada3e8ed59add270000000000000000000", "0x8e3b4dc131096d95e1fd32b5042ab6a9dcbad962", "0x8b838958adea3ced33dc34d2e47fc8fdfb526fc3"]
```

Mining started and Ether accumulated on etherbase (account 0).

## Step 5: Unlock the account / Send the transaction
Unlocked account 0:
```javascript
> personal.unlockAccount(eth.accounts[0], "password", 15000)
true
```

Sent 20 Ether from account 0 to account 1:
```javascript
> eth.sendTransaction({from:eth.accounts[0], to:eth.accounts[1], value: web3.toWei(20, "ether")})
"0x0952b66e344e73b2c9df43d2c88d8b6da4e1cc518e38d4f40075f0a0eeafa604"
```

## Step 6: Search for blocks
Checked the block containing the transaction:
```javascript
> eth.getTransaction("0x0952b66e344e73b2c9df43d2c88d8b6da4e1cc518e38d4f40075f0a0eeafa604")
{
  blockHash: "0x5e692c0f86e5b48e01b996cadc001622fb5e363b421...",
  blockNumber: 17,
  from: "0xde46bcada3e8ed59add270000000000000000000",
  gas: 90000,
  gasPrice: 18000000000,
  hash: "0x0952b66e344e73b2c9df43d2c88d8b6da4e1cc518e38d4f40075f0a0eeafa604",
  input: "0x",
  nonce: 0,
  to: "0x8e3b4dc131096d95e1fd32b5042ab6a9dcbad962",
  transactionIndex: 0,
  value: 20000000000000000000
}
```

## Step 7: Check Your private network Info
Printed the `enode` information of the network:
```javascript
> admin.nodeInfo.enode
"enode://e624898304af8426d2e44a1@[::]:30303?discport=0"
```
