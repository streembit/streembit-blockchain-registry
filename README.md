# streembit-blockchain-registry

This repository belongs to [streembit-blockchain](https://github.com/streembit/streembit-blockchain), the node software of the Streembit blockchain. It holds the published files of the blockchain: the Open Call documents, the bootstrap policy of each network, the contract inputs of its bootstrap and the client settings of each network. The blockchain is governed by the Streembit Blockchain Protocol Specification, in the main repository at [`docs/specifications/streembit-sbrit-protocol-specification.md`](https://github.com/streembit/streembit-blockchain/blob/main/docs/specifications/streembit-sbrit-protocol-specification.md).

The repository is also the npm package `streembit-blockchain-registry`. The package holds the Open Call documents, the policy files, the contract input files and the client settings files. It has no code and no dependencies: installing it puts the files on a node's disk.

## Open Calls

Under the protocol an Open Call is the only route to admission: a public, dated invitation to apply for a stated number of Accountable Node or validator places. The Open Call documents are in `open-calls` and are part of the npm package.

## Policies

A policy file holds what a node needs to start a chain: the bootstrap policy (the Accountable Node, the genesis validators, the approval threshold and the approval sender) and the genesis timestamp of one network.

| Field | Content |
|---|---|
| `name` | The file's own name with its version, for example `devnet-1` |
| `network` | The network name, as in the node config |
| `chainId` | The chain id of that network |
| `genesisTimestamp` | The start time of the chain, in milliseconds |
| `policy` | The bootstrap policy: `accountableNode`, `validators`, `approvalThreshold`, `approvalSender` |

A published file is never changed. A new chain or a corrected policy is a new file with a new version in its name, in a new version of the package.

The nodes of a published network must use the registry's file: on `testnet` and `mainnet` a node loads its policy from this package only.

### Published policies

| File | Network | Chain id | Genesis timestamp | Policy hash |
|---|---|---|---|---|
| `policies/devnet-1.json` | devnet | 4 | 1795778846000 (2026-11-27 11:27:26 UTC) | `5e80ac6b5856df3621acb91a937b5907c55fc8f772fd9ed190c7a8527a1eaff8` |
| `policies/testnet-1.json` | testnet | 2 | 1795778846000 (2026-11-27 11:27:26 UTC) | `5e80ac6b5856df3621acb91a937b5907c55fc8f772fd9ed190c7a8527a1eaff8` |
| `policies/mainnet-1.json` | mainnet | 1 | 1797077532000 (2026-12-12 12:12:12 UTC) | `6446b7047a28252efbd34eb18ed8e10047b874da6869ad0df6410c4bc58112a4` |

The policy hash is the BLAKE2b-256 hash of the policy as the node encodes it. A node logs it when it writes the policy into its store; an operator compares the logged value with this table.

`devnet-1` is the policy of the development network of the `streembit-blockchain` repository, with that repository's devnet keys.

`testnet-1` is the policy of the test network. It holds the same nodes and keys as `devnet-1`, so the two policy hashes are equal; the network name and the chain id differ.

`mainnet-1` is the policy of the main network. It holds the Accountable Node and the four validators admitted by the Genesis Open Call, as published in [`open-calls/2026-results.md`](open-calls/2026-results.md).

## Contract inputs

The bootstrap of a chain publishes the governance rules and the mint rules and registers the Accountable Node's application. Their data is in `contract-inputs`, in one folder per policy with the policy's name, and is part of the npm package. The node software reads the folder of the policy its config names.

| File | Content |
|---|---|
| `governance_rules.json` | The governance rules of the protocol: the requirements and deposit targets of the Accountable Node and of a validator |
| `mint_rules.json` | The mint rules: the length of a slot, the amount scheduled per slot and the shares |
| `acnode_application.json` | The application of the policy's Accountable Node |

`testnet-1` and `mainnet-1` hold the protocol's mint schedule: 100 SBRIT scheduled per one-hour slot. `devnet-1` schedules 1,000 SBRIT per 2-minute slot, so that mints, deposits and payouts are visible in minutes on a development network.

## Client settings

A client of the blockchain, such as the CLI or a wallet, needs two public addresses: the Accountable Node, which receives signed transactions, and a read mirror, which answers every read. They are in `client-settings`, in one file per network with the network's name, and are part of the npm package. A client takes the addresses of its network and chain from the file, so its user sets none.

| Field | Content |
|---|---|
| `network` | The network the file is for: `mainnet`, `testnet` or `devnet` |
| `chains` | The addresses of each chain of the network, by chain id |
| `nodeUrl` | The public address of the Accountable Node: transaction submission and multisig requests |
| `readUrl` | The public address of a read mirror: every read of the chain |

A client settings file is not a policy file: an address can change, and a changed address is published in a new version of the package.

### Published client settings

| File | Network | Chain id | `nodeUrl` | `readUrl` |
|---|---|---|---|---|
| `client-settings/mainnet.json` | mainnet | 1 | `https://an.zovolt.com` | `https://data.sbrit.org` |
