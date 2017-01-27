# Welcome to NEM Nano Snippets

Use this repository as the go-to place for NEM NanoWallet Snippets. This will be a comprehensive list of common functions to use when building a NanoWallet module.

Feel free to add or improve any.

processRecipient(transferData) 

## READ
[checkAccess()](https://gist.github.com/acastellana/478f8596e85e57ddc49e41b82deb5bca)
ownsMosaic(address, namespace, mosaic)
getTransactionMessagesWithString(address, str, start)
getLastMessagesWithString(address, str, start)
isAvaliableForMultiSig(address)

## WRITE
### Non transacting
[createBrainWallet(seed)](https://gist.github.com/acastellana/c87e57fe887b0553f85df788c1fc5837)

### MultiSig related
[sendOwnedBy(subjectFullAccount, ownerAccounts)](https://gist.github.com/acastellana/fb95066649ef459917e642420a53cf89)

### Transaction related
[send(entity, common)](https://gist.github.com/acastellana/607a47838e842417d80622568543eb74)
[sendMessage(receiver, message, common)](https://gist.github.com/acastellana/11a3390f8cb11806ad020c64f249af46)
sendMosaic(recipient, namespaceId, mosaics, amount, common, options) 
 