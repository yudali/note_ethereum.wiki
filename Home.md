# 1.AWS_Ubuntu 
  https://eu-central-1.console.aws.amazon.com/ec2/v2/home?region=eu-central-1#Instances:sort=instanceId    
  allow "ubuntu" has permission to write file in ftp folder for transfer file    
  `chown -R ubuntu /ftp`   
  `pgrep geth`    
  `kill pid`     

# 2.Install geth client    
`sudo apt-get install software-properties-common`      
`sudo add-apt-repository -y ppa:ethereum/ethereum`       
`sudo apt-get update`   
`sudo apt-get install ethereum`    
    
# 3.Private Ethereum blockchain
## Reference
* http://www.jitsejan.nl/setting-up-private-ethereum-blockchain.html    
* https://blockgeeks.com/two-node-setup-of-a-private-ethereum/   
* https://blockgeeks.com/two-node-setup-of-a-private-ethereum-on-aws-with-contract-deployment-part-2/     
* https://github.com/ethereum/go-ethereum/wiki/Command-Line-Options     
     
* https://medium.com/@mvmurthy/ethereum-for-web-developers-890be23d1d0c    

## a. Geth using command
**eth  miner  personal  admin  txpool**    
* ChainPath:  C:\Users\yudali\AppData\Roaming\Ethereum    
* geth version: show you the info about geth    
* geth --help :     
* geth account new --datadir /path/to/...   
* geth removedb  --datadir /path/to/...    : Start by removing your previously created blockchain database    
* web3.fromWei(eth.getBalance(eth.accounts[0]), "ether")    
* geth attach /path/to/endpoint/geth.ipc    
* eth.pendingTransactions    
* geth account update 0x6b7a5fb28233f8de6442400a8cbb1849e63498fa    


## b. genesis block
there is python tool (find in the master branch) to create the first block, only other node has the same genesis block with you created, the node agrees your protocol    
```
{
    "config": {
        "chainId": 15,
        "homesteadBlock": 0,
        "eip155Block": 0,
        "eip158Block": 0
    },
    "nonce": "0x0000000000000042",
    "mixhash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "difficulty": "0x4000",
    "alloc": {},
    "coinbase": "0x0000000000000000000000000000000000000000",
    "timestamp": "0x00",
    "parentHash": "0x0000000000000000000000000000000000000000000000000000000000000000",
    "gasLimit": "0xffffffff",
    "alloc": {
        "0xfb82f6d873addc0032a08aaa05bb2c338ce49b45": { "balance": "20000000000000000000" },
        "0xc257beaea430afb3a09640ce7f020c906331f805": { "balance": "40000000000000000000" },
        "0xe86ee31b7d32b743907fa7438c422a1803717deb": { "balance": "40000000000000000000" }
    }    
}    
``` 
    
    
then, create the chain by geth  
```  
 geth --identity "MyTestNetNode" --nodiscover --networkid 1999 --datadir /path/to/test-net-blockchain  init /path/to/CustomGenesis.json   
```
    
then, you can interact with console    
```
geth --identity "MyTestNetNode" --datadir /path/to/test-net-blockchain --nodiscover --networkid 1999 --rpcapi eth,web3,personal --rpc  console    
```  
    
## c. P2P connection
get the peer information(better has public ip)  
`admin.peers`      
`admin.nodeInfo.enode`   
    
then add this public node to your private node, when connected, both has connection to each other   
(let the main chain longer than other chain)    
```
admin.addPeer("enode://f136e4cd5e7b087b458ffc035c815fc316fba54e476f22d629b07d5515a4c1519935a1f483aa2b7160949a63bc7d10f6805d60537b7fe1a79165fc7c01002caa@18.194.190.237:8008?discport=8008")
```
Note: the ip is public ip, otherwise it lose function after your ip changes    
    
## d. Send Ethers Between Accounts
Node 1    
`web3.fromWei(eth.getBalance(eth.coinbase), "ether")`    
`personal.unlockAccount(eth.coinbase)`    
`eth.sendTransaction({from: eth.coinbase, to: "0xfb0104d3b425495c5575829be0ba9af825540f54", value: web3.toWei(10, "ether")})`    
Node 2    
`web3.fromWei(eth.getBalance(eth.coinbase), "ether")`    

# 4. Deploying Contract
## npm
Open a NEW PowerShell prompt as Administrator (to ensure that it reloads the path)   
download https://nodejs.org/en/ install nodejs and npm for windows, Restart PC             
`npm install -g npm`    
`npm install -g --production windows-build-tools`       
`npm install -g ethereumjs-testrpc truffle`              
## Truffle
http://truffleframework.com/docs/getting_started/installation    
type " code . " using vs coding
```    
geth --networkid 19891110 --rpcapi eth,web3,net,personal  --rpccorsdomain  '*'  --rpc console
```

# 5. Solidity Learning
* https://blockgeeks.com/guides/how-to-learn-solidity/    
* http://solidity.readthedocs.io/en/develop/    


