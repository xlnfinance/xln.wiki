State channel is a very effective way for few parties to run a state machine shared between them.

They commit a specific state between them to a blockchain to start a channel, then do different actions off-chain sending specific proofs directly to each other. If any party cheats or becomes unresponsive, the other party can submit latest state to blockchain and get a fair result (agreed amount of money)

You can even run chess in a <a href="https://funfair.io/approach-turing-complete-state-channels-part-1/">state channel</a>, but the most common use case would be to take payments between two parties off chain.

These two parties we are talking about are user-hub relationships (in hub-hub relationships the hub with higher id is referred as a user).

Let's define State as JSON object:

```
[
methodMap('delta'), 
counterparty, // user specific - pubkey of other party in channel

nonce, // increase version of this state

[ // assets array
  [asset, // numerical ID of asset you transact in. 0 for FSD
  base_delta, // signed integer, offchain delta applied to onchain insurance
  [ //hashlocks (0 or more) in format: 
    //transition of delta (signed int), 32b hash to be unlocked with secret, and expiration timestamp
    [delta, hashlock, ext],
    [delta2, hashlock2, ext2],
  ]],

  [asset2, // another asset ID eg FSB
  base_delta2, 
  [ //hashlocks2...]],
]
```

