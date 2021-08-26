**Step 1**: Open Telegram app on your PC/Mac/Mobile and add the `@UnlockMainnetBot` Telegram bot to your channel

**Step 2**: Click on the group name at the top and then on _Edit_ and then click on the _Administrators_ option in that screen

![](https://raw.githubusercontent.com/hashwiz-net/telegram-unlock-bot/master/wiki/admin-menu-option.png)

**Step 3**: Find and click on the bot you added in Step 1 to promote it to have Admin permissions.

![](https://raw.githubusercontent.com/hashwiz-net/telegram-unlock-bot/master/wiki/add-admin-modal.png)

**Step 4**: Once the bot is added and given Admin permissions, you can configure it. Use the command `/setlock` to configure a lock for that channel.

`/setlock` command accepts two params: the network ID and the lock contract address.

You can find your Lock contract's address from Unlock Protocol's dashboard. Once you have your lock contract address you can send a message to the channel in the following format to have the bot use that lock contract.

```
/setlock <CHAIN_ID> <LOCK_CONTRACT_ADDRESS>
```

An example command: 
```
/setlock 4 0x0000000000000000000000000000000000000000
```

Once you send the command message, the bot will respond to the command confirming that the lock has been configured for that channel.

You'll be given a unique link to the channel that you can send to your users, using which they can purchase/renew Unlock Keys for the channel.

Any new user, joining that channel, will be required to have an Unlock Key and have their [wallets linked to their Telegram account](Linking-your-account-and-ETH-wallet).


