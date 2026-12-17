# Genesis Open Call: registration instructions

Issued 2026-11-30 under the Genesis Open Call (canonical reference 2026-genesis) and Protocol Specification v1.0.

Published at https://sbrit.org/open-calls

These instructions say how an applicant registers on the public test network, how readiness is shown, and what an admitted applicant does before genesis. They add no requirement to the Open Call.

## The test network

- Accountable Node (transaction submission): https://testnet.sbrit.org
- Read mirror: https://data.sbrit.org
- Node software: the latest release at https://github.com/streembit/streembit-blockchain
- Command line wallet: `npm install -g streembit-bc-cli`, the latest npm version, with `NODE_URL` set to the Accountable Node's address and `READ_URL` to the read mirror's
- Validator contract: its address is returned by `streembit-cli getcontract validator_v1`
- Accountable Node contract: its address is returned by `streembit-cli getcontract accountable_node_v1`
- Node config values: `network` `testnet`, `chainId` `1338`, `policyMode` `registry`, `policyFile` `testnet-1`
- The Accountable Node as a peer: `nodeId` `node1`, `publicKey` `02691814903c8c99024df7dd8e0b863393a6085aead12f5801ab7dde258b70f6f2`, `baseUrl` `https://testnet.sbrit.org`

All registrations and the draw seed of this Open Call are those of this network.

## Validator

No identity information is asked for at any step.

1. **Prepare the node.** Build the node software on the machine that will run the validator and create its key pair. The key signs your registration and your attestations.
2. **Get test SBRIT for the registration fee.** Run `streembit-cli getaddress <public key>` to get the address of your node key, then `streembit-cli faucet <address>` with that address. The test network sends a small amount of test SBRIT to that address.
3. **Register.** Send `register` to the validator contract with `streembit-cli contract-call-send`, from the address of your node key and signed with that key, with:
   - `validatorId`: a name of your choice, not yet used on the test network. It is valid on the test network only; the Foundation assigns the ID of an admitted validator.
   - `signing_pubkey`: your node's public key
   - `endpoint`: the address at which your node is reachable

   The key is given with the `--private-key` option. To keep it off the screen and out of the shell history, read it into a variable first:

   ```
   IFS= read -rs -p 'Private key: ' KEY
   printf '\n'
   streembit-cli contract-call-send --contract <validator contract address> --method register --private-key "$KEY" --data '{"validatorId":"<name>","signing_pubkey":"<public key>","endpoint":"<address>"}'
   unset KEY
   ```
4. **Operate.** After your registration the test network's Accountable Node lists your endpoint as a peer and approves the registration. Start your node with the test network's config values listed above, your registered `validatorId` as its `nodeId`, and the Accountable Node as its peer. It synchronises, and then attests transactions and takes part in the test network's minting.
5. **Readiness.** Your node must stay synchronised and reachable at its registered endpoint for at least 48 hours without interruption before the window closes. During that time the Foundation sends transactions on the test network and observes that your validator attests them. Your registration and your node's signed requests prove control of the signing key; the 48 hours prove control of the endpoint. Your node must be registered and operating by the date stated in the Open Call. The test network's Accountable Node approves every registration, so that the node can attest; register early enough for that. Your node must be running during the stress test, at the time stated in the Open Call.
6. **If admitted.** You send nothing further. The policy file of the Streembit network (`mainnet-1.json`), with the assigned ID and the key of every admitted validator, is published in the `policies` folder of https://github.com/streembit/streembit-blockchain-registry by 2026-12-11. Set the assigned ID as your node's `nodeId` and use the published policy in your node's configuration before the bootstrap, whose date is announced with it.

## Accountable Node

1. **Register.** Create the node's key pair, get test SBRIT as in step 2 of the validator section, and send `register` to the Accountable Node contract. The data is a file with the fields of `contract-inputs/mainnet-1/acnode_application.json` of https://github.com/streembit/streembit-blockchain-registry:
   - `nodeId` and `publicKeys`: your node id and the node's signing public keys
   - `disclosure`: the required disclosures, namely company name, registration number, jurisdiction, the link to the asset evidence and the assets in USD
   - `verifications`: for each verification method of the governance rules, the reference or link to your evidence

   The call is signed with your node's key, given as in step 3 of the validator section:

   ```
   IFS= read -rs -p 'Private key: ' KEY
   printf '\n'
   streembit-cli contract-call-send --contract <Accountable Node contract address> --method register --private-key "$KEY" --data <file>
   unset KEY
   ```

   No personal data is submitted. The Foundation verifies the registration and its evidence before the draw; a registration that cannot be verified does not qualify.
2. **Operate a test network.** Start your own public test network from the node software: your node as the Accountable Node with at least two validators, as described in `scripts/bootstrap/README.md` of the node software. Keep it running for at least 48 hours. Run the stress test of the Open Call on it with `scripts/loadtest/wallet-load.ts` of the node software.
3. **Report readiness.** While that network is still running, send a pull request to https://github.com/streembit/streembit-blockchain-registry that adds the file `open-calls/2026-genesis/[node id]-readiness.md`, a copy of `open-calls/2026-genesis/readiness-template.md`, with:
   - the network's public endpoint
   - the node's public key
   - the block count and the tip hash at the time of the report
   - the result of the stress test

   Keep the network running until the Foundation has checked it.
4. **Verification.** The Foundation checks the running network against the report, verifies the registration against the linked documents and makes the jurisdictional compliance checks.
5. **If admitted.** From your own GitHub account, send a pull request to https://github.com/streembit/streembit-blockchain-registry that replaces the placeholder data in `contract-inputs/mainnet-1/acnode_application.json` with your registered data, by 2026-12-11. The pull request is merged only if its data is the registration the Foundation verified. A place not taken up by that date goes to the waiting list.

## Dates

- Window: as stated in the Open Call, and in any notice of extension published through the same channels.
- Readiness must be complete before the window closes.
- Selection recorded by the date stated in the Open Call.
