**Practical 1 — Short Simple Cheat Sheet**

---

# Practical 1A — RSA Secure Messaging

### Why this

To securely send messages using public-key encryption.

### Requirements

* Python
* cryptography library

```
pip install cryptography
```

### Workflow

1. Generate public & private keys
2. Encrypt using public key
3. Decrypt using private key

### Important Code

```python
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes

def generate_keys():
    private_key = rsa.generate_private_key(
        public_exponent=65537,
        key_size=2048
    )
    return private_key, private_key.public_key()

def encrypt_message(public_key, message):
    return public_key.encrypt(
        message.encode(),
        padding.OAEP(
            mgf=padding.MGF1(algorithm=hashes.SHA256()),
            algorithm=hashes.SHA256(),
            label=None
        )
    )

def decrypt_message(private_key, encrypted):
    return private_key.decrypt(
        encrypted,
        padding.OAEP(
            mgf=padding.MGF1(algorithm=hashes.SHA256()),
            algorithm=hashes.SHA256(),
            label=None
        )
    ).decode()
```

---

# Practical 1B — Multiple Transactions

### Why this

To store multiple secure messages like blockchain transactions.

### Workflow

1. Take sender, receiver, message
2. Encrypt message
3. Store in list
4. Display transactions

### Important Code

```python
transactions = []

txn = {
    "id": 1,
    "sender": sender,
    "receiver": receiver,
    "message": encrypted_msg
}

transactions.append(txn)
```

---

# Practical 1C — Transaction Class

### Why this

To simulate money transfer between users.

### Workflow

1. Create Transaction class
2. Check balance
3. Transfer amount
4. Store transaction

### Important Code

```python
class Transaction:
    def __init__(self, sender, receiver, amount):
        self.sender = sender
        self.receiver = receiver
        self.amount = amount

    def transfer(self, accounts):
        if accounts[self.sender] < self.amount:
            return False

        accounts[self.sender] -= self.amount
        accounts[self.receiver] += self.amount
        return True
```

---

# Practical 1D — Blockchain Add Block

### Why this

To create blockchain and link blocks using hash.

### Workflow

1. Create Block class
2. Create Blockchain class
3. Add block
4. Display blockchain

### Important Code

```python
import hashlib

class Block:
    def __init__(self, index, transactions, previous_hash):
        self.index = index
        self.transactions = transactions
        self.previous_hash = previous_hash
        self.hash = self.calculate_hash()

    def calculate_hash(self):
        return hashlib.sha256(
            str(self.index).encode()
        ).hexdigest()
```

```python
class Blockchain:
    def __init__(self):
        self.chain = []

    def add_block(self, transactions):
        previous_hash = self.chain[-1].hash if self.chain else "0"
        block = Block(len(self.chain), transactions, previous_hash)
        self.chain.append(block)
```

---

### Viva One-Line Answers

* RSA used for secure encryption
* Public key encrypts message
* Private key decrypts message
* Transaction stores sender, receiver, amount
* Blockchain links blocks using hash
* SHA256 used for hashing

# Practical 2 — Short Simple Cheat Sheet

---

# Practical 2A — Blockchain Mining

### Why this

To demonstrate mining process using nonce and difficulty.

### Requirements

* Python
* hashlib
* time

---

### Workflow

1. Create Block class
2. Add nonce
3. Calculate hash
4. Repeat until hash meets difficulty
5. Add block to chain

---

### Important Code

```python
import hashlib
import time

class Block:
    def __init__(self,index,data,previous_hash):
        self.index=index
        self.timestamp=time.time()
        self.data=data
        self.previous_hash=previous_hash
        self.nonce=0
        self.hash=self.calculate_hash()

    def calculate_hash(self):
        block_string=f'{self.index}{self.timestamp}{self.data}{self.previous_hash}{self.nonce}'
        return hashlib.sha256(block_string.encode()).hexdigest()

    def mine_block(self,difficulty):
        while self.hash[:difficulty]!="0"*difficulty:
            self.nonce+=1
            self.hash=self.calculate_hash()
```

---

# Practical 2B — Bitcoin Core API

### Why this

To interact with Bitcoin blockchain node using API.

### Requirements

* Bitcoin Core installed
* Python
* Local node running

---

### Workflow

1. Install Bitcoin Core
2. Configure bitcoin.conf
3. Start node
4. Call RPC API
5. Fetch blockchain info

---

### Important Configuration

```
testnet=1
server=1
rpcuser=student
rpcpassword=student123
rpcport=18332
```

### Verify Node

```
bitcoin-cli -testnet getblockchaininfo
```

---

# Practical 2C — Run Local Blockchain Node

### Why this

To demonstrate running blockchain locally.

### Workflow

1. Install Bitcoin Core
2. Create config file
3. Start daemon
4. Check node status

### Command

```
bitcoind -testnet
```

Check

```
bitcoin-cli -testnet getblockchaininfo
```

---

# Practical 2D — Mining using Geth (Ethereum)

### Why this

To demonstrate Ethereum private network mining.

### Requirements

* Geth installed
* genesis.json file

---

### Workflow

1. Install geth
2. Create private network
3. Initialize genesis block
4. Start mining

---

### genesis.json

```json
{
 "config": {
   "chainId": 1234,
   "homesteadBlock": 0
 },
 "difficulty": "1",
 "gasLimit": "8000000",
 "alloc": {}
}
```

---

### Initialize Network

```
geth init genesis.json
```

### Start Mining

```
geth --mine --miner.threads=1
```

---

### Viva One-Line Answers

* Mining finds valid hash
* Nonce changes hash value
* Difficulty defines mining level
* Bitcoin Core runs local node
* RPC used for communication
* Geth used for Ethereum mining


# Practical 2 — Short Simple Cheat Sheet

---

# Practical 2A — Blockchain Mining

### Why this

To demonstrate mining process using nonce and difficulty.

### Requirements

* Python
* hashlib
* time

---

### Workflow

1. Create Block class
2. Add nonce
3. Calculate hash
4. Repeat until hash meets difficulty
5. Add block to chain

---

### Important Code

```python
import hashlib
import time

class Block:
    def __init__(self,index,data,previous_hash):
        self.index=index
        self.timestamp=time.time()
        self.data=data
        self.previous_hash=previous_hash
        self.nonce=0
        self.hash=self.calculate_hash()

    def calculate_hash(self):
        block_string=f'{self.index}{self.timestamp}{self.data}{self.previous_hash}{self.nonce}'
        return hashlib.sha256(block_string.encode()).hexdigest()

    def mine_block(self,difficulty):
        while self.hash[:difficulty]!="0"*difficulty:
            self.nonce+=1
            self.hash=self.calculate_hash()
```

---

# Practical 2B — Bitcoin Core API

### Why this

To interact with Bitcoin blockchain node using API.

### Requirements

* Bitcoin Core installed
* Python
* Local node running

---

### Workflow

1. Install Bitcoin Core
2. Configure bitcoin.conf
3. Start node
4. Call RPC API
5. Fetch blockchain info

---

### Important Configuration

```
testnet=1
server=1
rpcuser=student
rpcpassword=student123
rpcport=18332
```

### Verify Node

```
bitcoin-cli -testnet getblockchaininfo
```

---

# Practical 2C — Run Local Blockchain Node

### Why this

To demonstrate running blockchain locally.

### Workflow

1. Install Bitcoin Core
2. Create config file
3. Start daemon
4. Check node status

### Command

```
bitcoind -testnet
```

Check

```
bitcoin-cli -testnet getblockchaininfo
```

---

# Practical 2D — Mining using Geth (Ethereum)

### Why this

To demonstrate Ethereum private network mining.

### Requirements

* Geth installed
* genesis.json file

---

### Workflow

1. Install geth
2. Create private network
3. Initialize genesis block
4. Start mining

---

### genesis.json

```json
{
 "config": {
   "chainId": 1234,
   "homesteadBlock": 0
 },
 "difficulty": "1",
 "gasLimit": "8000000",
 "alloc": {}
}
```

---

### Initialize Network

```
geth init genesis.json
```

### Start Mining

```
geth --mine --miner.threads=1
```

---

### Viva One-Line Answers

* Mining finds valid hash
* Nonce changes hash value
* Difficulty defines mining level
* Bitcoin Core runs local node
* RPC used for communication
* Geth used for Ethereum mining
# Practical 4 — Short Simple Cheat Sheet (with installation)

---

# Practical 4A — Hyperledger Iroha

### Why this

To demonstrate permissioned blockchain using Hyperledger Iroha.

---

### Requirements

* Docker Desktop
* Git

---

### Installation Commands

Check installation

```
docker --version
git --version
```

Pull Iroha image

```
docker pull hyperledger/iroha:1.2.0
```

Run container

```
docker run -it --name iroha hyperledger/iroha:1.2.0 bash
```

Check installation inside container

```
irohad --help
```

Run node

```
irohad
```

Open new CMD and check container

```
docker ps -a
```

Restart container

```
docker start -ai iroha
```

Open CLI

```
iroha-cli
```

Login

```
admin@test
```

---

### Demo Commands

```
create_account alice test
create_asset coin test 2
add_asset_quantity coin#test 1000
transfer_asset admin@test alice@test coin#test "payment" 100
```

---

# Practical 4B — NFT Interaction

### Why this

To demonstrate NFT smart contract interaction.

---

### Requirements

* MetaMask
* Remix IDE
* Solidity compiler

---

### Simple NFT Contract

```solidity
pragma solidity ^0.8.0;

contract SimpleNFT {

    string public name = "MyNFT";
    string public symbol = "MNFT";

    mapping(uint => address) public ownerOf;

    function mint(uint tokenId) public {
        ownerOf[tokenId] = msg.sender;
    }

    function transfer(address to, uint tokenId) public {
        require(ownerOf[tokenId] == msg.sender);
        ownerOf[tokenId] = to;
    }
}
```

---

### Workflow

1. Open Remix IDE
2. Compile contract
3. Deploy contract
4. Call mint()
5. Transfer NFT

---

### Viva One-Line Answers

* Hyperledger Iroha → permissioned blockchain
* Docker used to run Iroha
* irohad starts node
* NFT → non-fungible token
* mint → create NFT
* transfer → send NFT
