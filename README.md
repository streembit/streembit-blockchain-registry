# streembit-blockchain-registry

This repository belongs to [streembit-blockchain](https://github.com/streembit/streembit-blockchain), the node software of the Streembit blockchain. It holds the published files of the blockchain: the Open Call documents and the bootstrap policy of each network. The blockchain is governed by the Streembit Blockchain Protocol Specification, in the main repository at [`docs/specifications/streembit-sbrit-protocol-specification.md`](https://github.com/streembit/streembit-blockchain/blob/main/docs/specifications/streembit-sbrit-protocol-specification.md).

The repository is also the npm package `streembit-blockchain-registry`. The package holds the Open Call documents and the policy files. It has no code and no dependencies: installing it puts the files on a node's disk.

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
| `policies/devnet-1.json` | devnet | 1337 | 1795778846000 (2026-11-27 11:27:26 UTC) | `065bd463615b164615e20bac91faff67afe343d984dad18ac5bb9db64ad67ec5` |
| `policies/testnet-1.json` | testnet | 1338 | 1795778846000 (2026-11-27 11:27:26 UTC) | `065bd463615b164615e20bac91faff67afe343d984dad18ac5bb9db64ad67ec5` |
| `policies/devnet-2.json` | devnet | 1337 | 1795778846000 (2026-11-27 11:27:26 UTC) | `b3183167a794eeeea9975e799c98651a29871e67b7c9fce01ed79164417d4d2c` |
| `policies/testnet-2.json` | testnet | 1338 | 1795778846000 (2026-11-27 11:27:26 UTC) | `b3183167a794eeeea9975e799c98651a29871e67b7c9fce01ed79164417d4d2c` |
| `policies/mainnet-1.json` | mainnet | 202612 | 1797077532000 (2026-12-12 12:12:12 UTC) | `94f0ce73a7496abff991fe11519c887d00ecaa4ae796790a865b3212851a20f4` |
| `policies/devnet-3.json` | devnet | 4 | 1795778846000 (2026-11-27 11:27:26 UTC) | `5e80ac6b5856df3621acb91a937b5907c55fc8f772fd9ed190c7a8527a1eaff8` |

The policy hash is the BLAKE2b-256 hash of the policy as the node encodes it. A node logs it when it writes the policy into its store; an operator compares the logged value with this table.

`devnet-2` is the policy of the development network of the `streembit-blockchain` repository, with that repository's devnet keys. It exists so that loading a policy from this package can be tested on a local network.

`testnet-2` is the policy of the public test network of the genesis Open Call. Its policy is the same as that of `devnet-2`, so the two policy hashes are equal; the network name and the chain id differ.

`devnet-2` and `testnet-2` write each public key as a public key string: the one string of a key, which carries its signature scheme and a checksum. They hold the same nodes and keys as `devnet-1` and `testnet-1`, which write each key as hex and are read only by a node from before the signature schemes; a current node uses the `-2` files.

`devnet-3` is the policy of the development network of the `streembit-blockchain` repository for a node that signs with the scheme `ed25519+ml-dsa-65`: it holds that repository's devnet keys of that scheme and the devnet chain id 4, one of the chain ids `streembit-bc-types` defines for each network. A current node uses it; the earlier files hold `secp256k1` keys and the earlier chain ids, which a current node refuses.

`mainnet-1` is the policy of the main network. It holds the Accountable Node and the four validators admitted by the Genesis Open Call, as published in [`open-calls/2026-results.md`](open-calls/2026-results.md).
