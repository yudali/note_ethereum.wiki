# 1.AWS_Ubuntu 
  https://us-east-2.console.aws.amazon.com/ec2/v2/home?region=us-east-2#

# 2.Private Ethereum blockchain
## a.Geth using command
1 geth version: show you the info about geth    
2 geth --help :     


## b.genesis block
there is python tool (find in the master branch) to create the first block, only other node has the same genesis block with you created, the node agrees your protocol    
> `{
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
}`>      
then, create the chain by geth    
> `geth --identity "MyTestNetNode" --nodiscover --networkid 1999 --datadir /path/to/test-net-blockchain  init /path/to/CustomGenesis.json`>