Welcome to the mev-boost wiki ❤️ 

This page contains implementation resources, and the sidebar on the right links to various subpages 👉 

## Resources

Relevant repositories:

* https://github.com/ethereum/builder-spec
* https://github.com/ethereum/beacon-APIs/blob/master/apis/validator/register_validator.yaml
* https://github.com/flashbots/mev-boost
* https://github.com/protolambda/mergemock

## Implementation details

#### Validator clients
* need to implement the [`register_validator`](https://github.com/ethereum/beacon-APIs/blob/master/apis/validator/register_validator.yaml) API call to the beacon node (on startup and on change in `feeRecipient`/`gasLimit`)

#### Beacon nodes
* need to implement the APIs defined in [github.com/ethereum/builder-spec](https://github.com/ethereum/builder-spec) ([see live version](https://ethereum.github.io/builder-specs/)) to communicate with external block builders
* ask EL client and external block builders for a block
* provide the highest paying block to the proposer

#### Relays
* need to provide the APIs defined in [github.com/ethereum/builder-spec](https://github.com/ethereum/builder-spec) ([see live version](https://ethereum.github.io/builder-specs/)) to the beacon nodes
