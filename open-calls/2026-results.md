# Genesis Open Call: results

Results of the Genesis Open Call (canonical reference 2026-genesis), under Protocol Specification v1.0.

To be published by 2026-12-10. 

Anyone can reproduce these results from the draw method of the Open Call, the seed block and the registrations on the public test network.

## Seed block

The first block on the public test network produced after the window closed.

- Height: 234
- Hash: 15a2afef5cc96372dc795847550e13b21d1b433924c7b714a6d9484ed18a6079

## Amendment 1: signing keys for the launch

Published 2026-12-14. This amendment changes the signing public keys of the admitted participants. It changes nothing else in these results.

### What changed

Each applicant registered a signing public key on the public test net network, and the results previously listed those keys. Those are secp256k1 keys, the signature scheme of the software at the time of the Open Call.

In light of current concerns about the long-term security of today's cryptography, the Streembit network must launch with post-quantum signature support. Every signature on the chain will be a hybrid of two schemes, Ed25519 and ML-DSA-65, and both must verify. The reason is security: a signature scheme based on elliptic curves alone is expected to become breakable by quantum computers, and keys and signatures recorded on a chain remain exposed for its whole life. A chain that has not launched can adopt the stronger scheme at no cost to its users. Therefore, the Streembit Blockchain will use the Ed25519 and ML-DSA-65 hybrid cryptography scheme.

The launch software accepts only the hybrid scheme. The keys published above cannot sign on the Streembit chain and will not be registered at genesis.

### What stays

- The qualifying applicants, the admitted participants and the waiting lists are unchanged.
- The assigned validator IDs, `validator-01` to `validator-04`, are unchanged. Each stays with the applicant it was assigned to.
- The seed block and the registrations on the public test network remain the record of the Open Call.

### What each admitted participant does

Each admitted participant creates a new signing key of the scheme `ed25519+ml-dsa-65` with the published software and provides its new public key:

- Accountable Node: by a pull request to this repository from the applicant's own GitHub account.
- Validators: register their public key on the public test net network. No identity information is collected.


### Publication

The new public keys are published below, each beside the validator ID or the Accountable Node it belongs to, and are the keys recorded in the genesis policy `mainnet-1`. 


## Accountable Node

### Qualifying applicants

- Zovolt Limited
- Registered in the United Kingdom 08249041
- Public key: [Ed25519 + ML-DSA-65 Hybrid key]

### Draw order

One applicant - no draw is required.

### Admitted

Zovolt Limited
Registered in the United Kingdom 08249041

Public key:  [Ed25519 + ML-DSA-65 Hybrid key]

### Waiting list

One applicant - no waiting list.

## Validators

### Qualifying applicants

Applicant #1 Public key:  [Ed25519 + ML-DSA-65 Hybrid key]

Applicant #2 Public key:  [Ed25519 + ML-DSA-65 Hybrid key]

Applicant #3 Public key:  [Ed25519 + ML-DSA-65 Hybrid key]

Applicant #4 Public key:  [Ed25519 + ML-DSA-65 Hybrid key]


### Draw order

4 (four) applicants - no draw is required.

### Admitted

| Validator Id | Public key |
|--------------|------------|
| validator-01 | [Ed25519 + ML-DSA-65 Hybrid key]|
| validator-02 | [Ed25519 + ML-DSA-65 Hybrid key]|
| validator-03 | [Ed25519 + ML-DSA-65 Hybrid key]|
| validator-04 | [Ed25519 + ML-DSA-65 Hybrid key]|


### Waiting list

4 (four) applicants - now waiting list.
