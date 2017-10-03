# 1.AWS_Ubuntu 
  https://eu-central-1.console.aws.amazon.com/ec2/v2/home?region=eu-central-1#Instances:sort=instanceId    
  allow "ubuntu" has permission to write file in ftp folder for transfer file    
  `chown -R ubuntu /ftp`   

# 2.Install geth client    
`sudo apt-get install software-properties-common`    
`sudo add-apt-repository -y ppa:ethereum/ethereum`       
`sudo apt-get update`   
`sudo apt-get install ethereum`    
     

# 3.Private Ethereum blockchain
## Reference
http://www.jitsejan.nl/setting-up-private-ethereum-blockchain.html    
https://blockgeeks.com/two-node-setup-of-a-private-ethereum/    
https://github.com/ethereum/go-ethereum/wiki/Command-Line-Options     
## a.Geth using command
**eth  miner  personal  admin**    
1 geth version: show you the info about geth    
2 geth --help :     
3 geth account new --datadir /path/to/...   
4 geth removedb  --datadir /path/to/...    : Start by removing your previously created blockchain database    
5 web3.fromWei(eth.getBalance(eth.accounts[0]), “ether”)    
6 geth attach /path/to/endpoint/geth.ipc    
7 eth.pendingTransactions    



## b.genesis block
there is python tool (find in the master branch) to create the first block, only other node has the same genesis block with you created, the node agrees your protocol    
 `{
    "config": {
        "chainId": 15,
        "homesteadBlock": 0,
        "eip155Block": 0,
        "eip158Block": 0
    },
    "difficulty": "0x400",
    "gasLimit": "0x2100000",
    "alloc": {
        "93f932b3b87e08cdaf0877994e44feb4c93e81aa": 
         { "balance": "0x1337000000000000000000" }     
    }
}` 
     
then, create the chain by geth    
 `geth --identity "MyTestNetNode" --nodiscover --networkid 1999 --datadir /path/to/test-net-blockchain  init /path/to/CustomGenesis.json`    
    
then, you can interact with console    
`geth --identity "MyTestNetNode" --datadir /path/to/test-net-blockchain --nodiscover --networkid 1999 console`    
    
## c.P2P connection
get the peer information(better has public ip)  
`admin.peers`      
`admin.nodeInfo.enode`   
    
then add this public node to your private node, when connected, both has connection to each other    
`admin.addPeer("enode://c667fdf1f6846af74ed14070ef9ffeee33e98ff8ab0dd43f67415868974d8205e0fb7f55f6f37e9e1ebb112adfc0b88755714c7bc83a7ac47d30f8eb53118687@172.31.62.34:30303?discport=0")`    
Note: the ip is public ip, otherwise it lose function after your ip changes    
