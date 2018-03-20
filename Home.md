Vision posts at <a href="https://medium.com/failsafe">Medium blog</a>

## 1. Sending to standalone account

Let's start from basic usage. This is on chain database stored on every node:

| Account | On-Chain Balance |
| --- | ---|
| Alice | 10 |
| Bob   | 0 |

In order to transfer 5 to Bob Alice must create a `rebalance` transaction. Rebalance is used in a batch fashion, it has 3 arguments: disputes, inputs, outputs.

We're going to omit first two and focus on outputs. Output is an array with format of `[amount, giveTo, withPartner, invoice]`.

In order to send to standalone balance Alice signs an on chain transaction:

`[id, sig, methodId, nonce, args]`

`id` refers to primary key in accounts database. It takes less space (2-4 bytes) than providing entire 32 bytes pubkey/address.

`sig` is the `ed25517` signature of everything that comes next, the payload.

`methodId` - each onchain tx must have a method that says how the message is interpreted. There's only a handful of them now, so it's normally 1 byte. 

`nonce` - each valid tx increases nonce by one to prevent replay attacks.

`args` - here is the array of `[disputes,inputs,outputs]` which in our case would be `[[],[],[5,BobId,0,0]]`.

As you can see the giveTo is equal Bob's id but withPartner is empty. That's because we haven't touched the payment channels yet.

So the blockchain finds `u=User.findById(BobID)`, increases `u.balance += amount` and deducts from the `signer.balance -= amount`.

Fairly simple. That's how all blockchains function right now: a user broadcasts public transaction, everyone takes it from user's balance and deposits to target, on every single ledger.

That leads to a lot of unnecessary overhead. So in this system we are going to avoid transfers to standalone balances most of the time, because they are too inefficient but provide highest security.

## 2. Sending to a channel


