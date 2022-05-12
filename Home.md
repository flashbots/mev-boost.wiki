Welcome to the mev-boost wiki ❤️ 

This page contains implementation resources, and the sidebar on the right links to various subpages 👉 

---

## Resources

Relevant repositories:

* https://github.com/ethereum/builder-specs ([live](https://ethereum.github.io/builder-specs/))
* https://github.com/ethereum/beacon-APIs/blob/master/apis/validator/register_validator.yaml ([live](https://ethereum.github.io/beacon-APIs/#/Validator/registerValidator))
* https://github.com/protolambda/mergemock
* https://github.com/flashbots/mev-boost

---

## For Implementers

### Validator clients
* call [`register_validator`](https://ethereum.github.io/beacon-APIs/#/Validator/registerValidator) on the beacon node (on startup and on change in `feeRecipient`/`gasLimit`)

### Beacon nodes
* implement [`register_validator`](https://ethereum.github.io/beacon-APIs/#/Validator/registerValidator), and forward to mev-boost / the builder network
* implement the APIs defined in [github.com/ethereum/builder-spec](https://github.com/ethereum/builder-spec) ([see live version](https://ethereum.github.io/builder-specs/)) to communicate with external block builders
* ask EL client and external block builders for a block
* provide the highest paying block to the proposer

### Relays
* need to provide the APIs defined in [github.com/ethereum/builder-spec](https://github.com/ethereum/builder-spec) ([see live version](https://ethereum.github.io/builder-specs/)) to the beacon nodes

---

![mev-boost service integration overview](https://raw.githubusercontent.com/flashbots/mev-boost/main/docs/mev-boost-integration-overview.png)
