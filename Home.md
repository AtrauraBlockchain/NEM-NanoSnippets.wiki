# Welcome to NEM Nano Snippets

This repository contains several snippets that are common while developing apps for NEM's Nanowallet.

Feel free to add or improve any.

## READ   
Check if user has proper access   
[checkAccess()](https://gist.github.com/acastellana/478f8596e85e57ddc49e41b82deb5bca)   

Check if address owns a mosaic   
[ownsMosaic(address, namespace, mosaic)](https://gist.github.com/acastellana/0742d2221c2ab0f25d78e2f49891e881)  

Get all transactions from an address that have a message that contains a string   
[getTransactionMessagesWithString(address, str, start)](https://gist.github.com/acastellana/320c2e0fa722d9526e98f021d2e5a3b2)

Get last message from an addresses transactions that contains a string   
[getLastMessagesWithString(address, str, start)](https://gist.github.com/acastellana/5b203c74ae895778c7bf268521818814)  

Check if an account can be owned (MultiSig of any combination N-M, N<=M, M<32)   
[isAvaliableForMultiSig(address)](https://gist.github.com/acastellana/cb1526dfbbd0b088e8a55d102e4142be)

## WRITE
### Non transacting
Create a HD account from a seed string. 
[createBrainWallet(seed)](https://gist.github.com/acastellana/c87e57fe887b0553f85df788c1fc5837)
This is very useful to create Pointer Accounts and Indexes that receive transaction messages to store information on the blockchain.   

### MultiSig related
Send a transaction that adds every account in ownerAccounts as a cosignatory of subjectAccount   
[sendOwnedBy(subjectFullAccount, ownerAccounts)](https://gist.github.com/acastellana/fb95066649ef459917e642420a53cf89)

### Transaction related
Send a minimal transaction that contains a message to a receiver (for now, max. 160 chars)   
[sendMessage(receiver, message, common)](https://gist.github.com/acastellana/11a3390f8cb11806ad020c64f249af46)  

Send a transaction that contains a mosaic. Extra XEM and/or a message can be added as well on the same transaction.   
[sendMosaic(recipient, namespaceId, mosaics, amount, common, options)](https://gist.github.com/acastellana/17844d86d0f71b0ae18cc48029b66b0f)  

Basic send function that is used by all the above. This function broadcasts entity to the network from the account in common. This is not a standalone function.   
[send(entity, common)](https://gist.github.com/acastellana/607a47838e842417d80622568543eb74)  

This function verifies the account contained on the transferData object and fills it with it's missing pieces. This is not a standalone function but used by some of the above.   
[processTxData(transferData)](https://gist.github.com/acastellana/995326e3a41b5f690db50a17153af312)  


 