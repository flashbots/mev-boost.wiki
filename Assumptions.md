Builders need the following data:

| Field       | Where it comes from | Notes |
| ----------- | ------------------- | ----- |
| `feeRecipient`| `builder_registerValidator` | |
| `timestamp`   | builder        | value for the timestamp field of the new payload |
| `prevRandao`  | builder        | from previous slot |
| `extraData`   | builder | graffiti from builder, not proposer |
| `gasLimit`    | ? | if from validator, it's hard to verify, so maybe should come from builder 🤔 |
