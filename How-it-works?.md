The telegram bot is a microservice that uses Telegram’s Bot API and webhooks to listen to events on the channels it has been added to and also events from the deployed lock contract to keep track of new and renewed keys. 

![Architecture Overview](https://i.imgur.com/qAvqYCY.png)

## Configuring a lock

The bot accepts commands that can be used by the admins to configure a lock for the channels that they manage.

Once the bot has been added to a channel with “Admin” role, the admins of that channel can use the `setlock` command to configure a lock for that channel.

This command `/setlock` command accepts two params: the network ID and the lock contract address.

```
/setlock <CHAIN_ID> <LOCK_CONTRACT_ADDRESS>
/setlock 4 0x0000000000000000000000000000000000000000
```

Once the bot service receives this command (through Telegram’s webhook), it creates a record in the DB storing the channel ID, lock’s contract address and the blockchain network ID. Also, the bot starts listening to the events on the lock’s contract using a Web3 provider.

## Associating Telegram Users with Unlock Keys
Since the contract has only the wallet addresses, every user should have a means to associate their telegram account with a wallet address that has an Unlock key.

The microservice allows the users to sign and send a message to an endpoint, which will in turn verify the sign and return a unique one-time password (OTP). The user can then interact with the bot using the `/start` command to link their Telegram account with the wallet that signed the message.  

The webapp makes it easier to link by making it easier to sign the message from connected wallet and also opens the bot with the OTP typed in and ready to go with a single click of button.

## Purchasing/Renewing a Key
The microservice listens to events from the contract and sends out invites or kicks users, if necessary, based on the events happening on the contract on-chain.

* `Transfer` event
  * If this is a key creation (that is from address is 0x0):
    * Insert a new row into the DB with expiration date and the wallet address
  * If this is a key transfer:
    * Find the previous associated Telegram user and kick him from the channel
    * Update the associated wallet address in DB.
    * Send out an invite to the new user (if an associated Telegram username is already in DB). If not, wait for the new user to associate his Telegram username to the wallet before sending out an invite
* `RenewKeyPurchase` event
  * If the user had a expired key before this send out an invite to join
  * If not, just update the DB with the new expiration date

## Dealing with expirations on-chain
A cron-job running in the background periodically checks the DB for expired keys and kicks the users from the channel and revokes the invites.

