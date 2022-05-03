Builders need the following data:

| Field       | Where it comes from | Notes |
| ----------- | ------------------- | ----- |
| `feeRecipient`| `builder_registerValidator` | |
| `timestamp`   | builder        | value for the timestamp field of the new payload |
| `prevRandao`  | builder        | from previous slot |
| `extraData`   | builder | graffiti from builder, not proposer |
| `gasLimit`    | ? | if from validator, it's hard to verify, so maybe should come from builder 🤔 |


Semi-related conversations:

* https://github.com/ethereum/beacon-APIs/pull/206
* https://discord.com/channels/595666850260713488/874767108809031740/969532892759879700 (ETH R&D `#block-construction`)