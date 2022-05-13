Welcome to the mev-boost wiki ❤️ 

This page contains implementation resources, and the sidebar on the right links to various subpages 👉 

---

# Resources

Relevant repositories:

* https://github.com/ethereum/builder-specs ([live](https://ethereum.github.io/builder-specs/))
* https://github.com/ethereum/beacon-APIs/blob/master/apis/validator/register_validator.yaml ([live](https://ethereum.github.io/beacon-APIs/#/Validator/registerValidator))
* https://github.com/protolambda/mergemock
* https://github.com/flashbots/mev-boost

Diagrams:

* [Service integration diagram](https://raw.githubusercontent.com/flashbots/mev-boost/main/docs/mev-boost-integration-overview.png)
* [API sequence diagram](https://github.com/flashbots/mev-boost/blob/main/docs/block-proposal.png)

---

# For Implementers

### Validator clients
* call [`register_validator`](https://ethereum.github.io/beacon-APIs/#/Validator/registerValidator) on the beacon node (on startup and on change in `fee_recipient`/`gas_limit`)

### Beacon nodes
* implement [`register_validator`](https://ethereum.github.io/beacon-APIs/#/Validator/registerValidator), and forward to mev-boost / the builder network
* implement the APIs defined in [github.com/ethereum/builder-spec](https://github.com/ethereum/builder-spec) ([see live version](https://ethereum.github.io/builder-specs/)) to communicate with external block builders
* ask EL client and external block builders for a block
* provide the highest paying block to the proposer

### Relays
* need to provide the APIs defined in [github.com/ethereum/builder-spec](https://github.com/ethereum/builder-spec) ([see live version](https://ethereum.github.io/builder-specs/)) to the beacon nodes

---

# Implementation status

* [mergemock](https://github.com/protolambda/mergemock)
  * Relay+builder API implemented in mergemock
  * 2 outstanding PRs: https://github.com/protolambda/mergemock/pulls
  * https://github.com/flashbots/mergemock/tree/beta1 is the current branch that has the API, all the correct datatypes and the eth_getBlockBy* API
* mev-boost builder api integration is almost done, see `rest` branch / https://github.com/flashbots/mev-boost/pull/119

Missing:
* domain in the BLS signature (it currently signs without a domain). tracked in https://github.com/protolambda/mergemock/issues/29


---

# Testing

## Kiln

You can use our Kiln relay+builder at https://builder-relay-kiln.flashbots.net

```bash
curl https://builder-relay-kiln.flashbots.net/eth/v1/builder/status
```

## Using mergemock

You can test the builder API with the mergemock relay. Use this branch: https://github.com/flashbots/mergemock/tree/beta1

```bash
git clone --branch beta1 https://github.com/flashbots/mergemock.git
cd mergemock
go run . relay

# Call eth_getBlockByNumber to get current blockHash
curl --header 'Content-Type: application/json' --request POST 'http://127.0.0.1:8551' --data-raw '{
    "jsonrpc":"2.0",
    "method":"eth_getBlockByNumber",
    "params":["latest", false],
    "id":1
}'

# Next produce a new block with FCU, using the hash from 👆
curl --header 'Content-Type: application/json' --request POST 'http://127.0.0.1:8551' --data-raw '{
    "jsonrpc":"2.0",
    "method":"engine_forkchoiceUpdatedV1",
    "params":[
        {
            "headBlockHash": "PREVIOUS_BLOCKHASH",
            "safeBlockHash": "PREVIOUS_BLOCKHASH",
            "finalizedBlockHash": "PREVIOUS_BLOCKHASH"
        }, 
        {
            "timestamp": "0x1234",
            "prevRandao": "0xc2fa210081542a87f334b7b14a2da3275e4b281dd77b007bcfcb10e34c42052e",
            "suggestedFeeRecipient": "0xdfb434922631787e43725c6b926e989875125751"
        }
    ],
    "id":1
}'

# Then you can use the builder REST API at 127.0.0.1:28545
-> registerValidator
-> getHeader
-> getPayload

# getHeader
curl 127.0.0.1:28545/eth/v1/builder/header/1/PREVIOUS_BLOCKHASH/0x000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
```

