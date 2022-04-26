1. Define the architecture of the communication between consensus client, execution client, and mev-boost.
   :heavy_check_mark: mev-boost will be a sidecar. The consensus client opts-in to use mev-boost. If it fails for any reason, the consensus client falls back to direct communication to the execution client.
1. Write a basic specification that is conservative, centralized, and trusted.
   :heavy_check_mark: [Specification v0.2](https://github.com/flashbots/mev-boost/blob/main/docs/specification.md)
1. Implement the v0.2 specification in mev-boost, merge-mock, and the consensus clients. [Expected deadline, first week of may]
1. Implement the Flashbots builder. [Expeccted deadline, first wee of may]
1. Test the v0.2 specification with kiln, hive, kurtosis. [Expected deadline, second week of may]
1. Tag this version as Merge-Ready (tm).
1. Add a second independent builder.
1. Explore the options for full decentralization of the builders.
1. Explore the options for full decentralization of the orderflow.
1. [...]
1. Magic.
1. In protocol PBS.