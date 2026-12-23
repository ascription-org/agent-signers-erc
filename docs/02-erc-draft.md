---
title: Agent Signers for Verifiable Attribution
description: A metadata key that associates an ERC-7913 signer with an ERC-8004 agent, so that signatures can be verifiably attributed to the agent
author: Wanseob Lim (@wanseob), Simon Seojoon Kim (@seojoonkim)
status: Draft
type: Standards Track
category: ERC
created: 2026-12-07
requires: 1271, 7913, 8004
---

<!-- This is an unnumbered, unsubmitted pre-draft, and `status: Draft` above is the intended submission status only. -->

## Abstract

This ERC defines a metadata key, `agentSigner`, that associates an [ERC-7913](https://eips.ethereum.org/EIPS/eip-7913) signer with an [ERC-8004](https://eips.ethereum.org/EIPS/eip-8004) agent. The value is the raw ERC-7913 signer. It is written with `setMetadata`, read with `getMetadata` and used with the ERC-7913 verification procedure. Authentication is thereby separate from ownership and from the agent's wallet: an agent can authenticate messages without a dedicated wallet or smart account, and its signature scheme can change without changing the agent identifier or the registry. The ERC is algorithm-neutral, defines no message format and asks for no change to an ERC-8004 registry.

## Motivation

An agent's ability to authenticate messages should not depend on its ability to hold assets or receive payments. An agent, for example enterprise automation, a hosted service or an agent operated by a person, may need to sign messages without needing a payment wallet or smart account. Three roles are distinct:

| Role | Question |
|---|---|
| Owner or controller | Who controls the agent? |
| `agentWallet` | Which wallet address is the agent's? |
| `agentSigner` | Which signer authenticates the agent's messages? |

One party can hold all three, but need not. ERC-8004 reserves `agentWallet`, describes it as the address where the agent receives payments, says an agent giving feedback SHOULD use it as the `clientAddress`, and says payments are orthogonal to the protocol. `agentSigner` holds no assets and grants no rights.

ERC-8004 says who the agent is and ERC-7913 says whether a signature is valid. This ERC says only which signer represents the agent. Without a shared answer, each application attaches keys to agents in its own way and the conventions do not interoperate.

Within ERC-8004 registries, which are all this ERC covers, the design is algorithm-agnostic (the verifier address selects the scheme; this ERC names none), crypto-agile (a new scheme is adopted by replacing the signer), actor-agnostic (nothing records whether a person, a program or a model operates the agent), registry-agnostic (any registry exposing the ERC-8004 metadata functions, subject to Backwards Compatibility), wallet-independent and infrastructure-independent (no indexer, directory or service beyond a node for the agent's chain).

## Specification

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this document are to be interpreted as described in RFC 2119 and RFC 8174 when, and only when, they appear in capitals.

### 1. The `agentSigner` record

An agent is identified as in ERC-8004, by its *agentRegistry* (namespace, chain ID and Identity Registry address) and its *agentId*. A *controller* is any account the registry lets write the agent's metadata. A *relying party* resolves the signer and verifies signatures.

The metadata key is the case-sensitive string `agentSigner`. Its value is empty or an ERC-7913 signer, stored raw:

```text
signer = verifier (20 bytes) || key (0 or more bytes)
```

- **Zero length**: no signer, whether never set or revoked.
- **20 bytes or more**: an ERC-7913 signer. A value longer than 20 bytes is the address of an ERC-7913 verifier contract followed by the key passed to it. ERC-7913, for backwards compatibility, treats a signer of exactly 20 bytes as the address of the identity itself (an externally owned account or a contract), checked with [ERC-1271](https://eips.ethereum.org/EIPS/eip-1271) if there is code at the address and with ecrecover otherwise. This ERC adds nothing to that case beyond the all-zero rule below.

A value of 1 to 19 bytes, or one whose first 20 bytes are all zero, is malformed. A writer MUST NOT store one, and a reader MUST treat one as no signer. When no signer is resolved, a relying party MUST NOT fall back to the owner, `agentWallet` or any other key. The value is not padded, ABI-wrapped, hashed or prefixed with an algorithm identifier.

ERC-8004 defines the functions, quoted as published:

```solidity
function getMetadata(uint256 agentId, string memory metadataKey) external view returns (bytes memory)
function setMetadata(uint256 agentId, string memory metadataKey, bytes memory metadataValue) external
```

A reader is never required to read events or history.

### 2. Registration, rotation and revocation

To register or rotate, a controller calls `setMetadata(agentId, "agentSigner", signer)` with a well-formed signer. This ERC relies on the new value replacing the old one (see Backwards Compatibility). The agent identifier does not change. To revoke, the controller calls `setMetadata` with a zero-length value.

ERC-8004's `register` also takes metadata entries. An `agentSigner` entry supplied there is subject to section 1 like any other value, and a reader calls `getMetadata` either way.

The registry decides who may write. This ERC grants no authority, does not reserve the key and cannot make the registry validate the value.

This ERC attaches no effect to a transfer of the agent. The value stays as the registry leaves it; see Security Considerations.

### 3. Resolution

The relying party MUST decide for itself which chain and Identity Registry it accepts. Values that arrive with a message are claims to check against that decision. It then calls `getMetadata(agentId, "agentSigner")` at a chain state it trusts and applies section 1 to the result.

A trusted state is a block the relying party considers final enough and recent enough for its purpose. That judgement is its own policy, and this ERC defines no algorithm for it.

If the call fails, no signer is resolved and verification MUST NOT succeed. A call that reverts, or that returns data that is not the ABI encoding of `bytes`, has failed.

### 4. Verification

ERC-7913 defines the verifier interface, quoted as published with its comment omitted:

```solidity
interface IERC7913SignatureVerifier {
  function verify(bytes calldata key, bytes32 hash, bytes calldata signature) external view returns (bytes4);
}
```

Its Backwards Compatibility section describes how a signer `signer`, a message hash `hash` and a signature `sign` are verified:

> - if `signer.length < 20`: verification fails;
> - split `signer` into `(verifier, key)` with `verifier` being the first 20 bytes and `key` being the rest (potentially empty)
> - if `key` is empty, then consider that `verifier` is the identity.
>   - verification is done using ERC-1271's isValidSignature if there is code at `verifier` address, or ecrecover otherwise
> - if `key` is not empty, call `IERC7913SignatureVerifier(verifier).verify(key, hash, signature)`
>   - if the return value is the expected magic value (`0x024ad318`) then verification is successful,
>   - otherwise, verification fails.

This ERC makes that procedure normative for `agentSigner`. To verify a `signature` over a 32-byte `digest`, a relying party MUST resolve the signer, fail if there is none, and obtain the result of the procedure on `(signer, digest, signature)` for the agent's chain at the state used for resolution, by executing it there or as permitted below.

An empty or malformed value, or a failed read, never yields success. For a signer longer than 20 bytes, only the success value returned by code at the verifier address is success: not a revert, a verifier address without code, absent or malformed return data, another return value, or running out of gas. The success value is return data of at least 32 bytes whose first 32 bytes are `0x024ad318` followed by 28 zero bytes. There is code at a verifier address when its code at that state is not empty. Where the quoted procedure is silent on one of these, the failure rule is this ERC's.

A success value means only as much as the contract that returned it. A relying party MUST apply its own acceptance policy to the resolved signer, and MUST NOT treat a signature as valid solely because the verifier named in the record returned the success value. A policy that accepts every verifier does not satisfy this requirement. When a signer does not meet that policy, verification fails; the relying party MUST NOT substitute another scheme, verifier or key. This ERC defines no allowlist, verifier registry or list of algorithms: which schemes and verifiers are acceptable is the relying party's policy. A relying party MAY refuse any signer. It MAY compute the result with its own implementation of a scheme instead of calling the contract, for verifiers it has established to be equivalent.

### 5. Signed data

This ERC does not define how `digest` is built. The application defines what is signed.

An authentication protocol built on this ERC SHOULD make the signed data commit to the chain, the registry address and the agent ID, and to its own purpose and audience. It is responsible for its own replay protection. This ERC provides none.

### 6. Example authentication profile (non-normative)

This example is not part of the standard and uses no RFC 2119 keywords. An application using another format conforms equally.

The digest is an [EIP-712](https://eips.ethereum.org/EIPS/eip-712) typed-data hash, built with canonical ABI encoding:

```text
EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)
name = "Agent Signers"
version = "1"
chainId = agent identity's chainId
verifyingContract = agent identity's registry

AgentMessage(uint256 agentId,bytes32 signerHash,bytes32 purpose,bytes32 audience,bytes32 nonce,uint64 deadline,bytes32 payloadHash)

DOMAIN_TYPEHASH = keccak256(UTF8("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"))
MESSAGE_TYPEHASH = keccak256(UTF8("AgentMessage(uint256 agentId,bytes32 signerHash,bytes32 purpose,bytes32 audience,bytes32 nonce,uint64 deadline,bytes32 payloadHash)"))
domainSeparator = keccak256(abi.encode(
  DOMAIN_TYPEHASH, keccak256(UTF8("Agent Signers")), keccak256(UTF8("1")), chainId, registry
))
structHash = keccak256(abi.encode(
  MESSAGE_TYPEHASH, agentId, signerHash, purpose, audience, nonce, deadline, payloadHash
))
digest = keccak256(0x1901 || domainSeparator || structHash)
signerHash = keccak256(signer)
```

`purpose` and `audience` hash identifiers the application defines. `nonce` is chosen by the application, and by the relying party for a fresh challenge. `deadline` is Unix time in seconds. `payloadHash = keccak256(payloadBytes)`.

`signerHash` ties a signature to the exact registered bytes, so a signature does not carry over to another signer that would also accept it, such as the same key behind another verifier address, and a rotation between signing and checking shows up as a mismatch. It cannot tell a signer from the same signer registered again later.

A relying party using this example would issue a fresh random nonce and a short deadline, check chain, registry, agent ID, purpose and audience against its own expectations, resolve the signer and compute `signerHash` from the resolved bytes, reject after the deadline, verify as above, and accept each nonce once.

## Rationale

A value whose first 20 bytes are all zero is malformed because a failed `ecrecover` on the EVM is understood to return the zero address, so a plain-account check against that address could pass for any signature; this is ordinary EVM behaviour, taken from neither ERC-8004 nor ERC-7913, and has not been tested here.

### Alternatives considered

ERC-8004 reserves `agentWallet`: it cannot be set with `setMetadata` or during `register`, is initially the owner's address, is changed with `setAgentWallet` and a signature proving control of the new wallet (EIP-712 for an externally owned account, ERC-1271 for a contract wallet), is cleared on transfer and can be cleared with `unsetAgentWallet`. Four ways to attach a signer were weighed against it.

- **A. A smart account as `agentWallet`.** The wallet is an ERC-1271 account that manages its keys internally. ERC-8004 is unchanged, control is proven when the wallet is set, and the link is cleared on transfer. But authentication then depends on a wallet, an agent may need its own account, and which keys and schemes the account accepts is internal to the account and cannot be read in a standard way. Not adopted; an application stays free to use it.
- **B. Extend the `agentWallet` encoding** to carry a verifier and a key. This mixes a wallet address with a signing key, breaks the `address` type of the wallet functions, and changes ERC-8004 and its implementations. Rejected.
- **C. An independent `agentSigner` metadata key.** Adopted. An agent opts in with one transaction: no registry change, no per-agent account or verifier, and a key without an address is expressed directly. A new scheme is a new verifier address, not a change to this ERC. The costs are in Security Considerations: the registry enforces no proof of possession, does not clear the signer on transfer, and can keep a signer after its writer's authority ends; verifier policy falls to the relying party.
- **D. A native, reserved `agentSigner` in ERC-8004,** on the model of `agentWallet`. The registry could require proof of control and clear the signer on transfer. It needs a change to ERC-8004 and to deployed registries, and rules for the proof. A possible future path to raise with the ERC-8004 authors, and no part of this ERC. A sketch for discussion only, not final:

```text
getAgentSigner(uint256 agentId) returns (bytes signer)
setAgentSigner(uint256 agentId, bytes signer, uint256 deadline, bytes proofOfControl)
unsetAgentSigner(uint256 agentId)
```

| Property | A | B | C | D |
|---|---|---|---|---|
| Authentication independent of a wallet | No | No | Yes | Yes |
| ERC-8004 registry unchanged | Yes | No | Yes | No |
| No per-agent account needed | Not always | Possibly | Yes | Yes |
| Registry enforces proof of control | Of the wallet | Needs new rules | No | Yes |
| Cleared on transfer | Wallet link only | Needs new rules | No | Yes |

### Why there is no registration identifier or lifecycle

A design was considered in which each registration received an identifier derived from the block hash and log index of its `MetadataSet` event, ended at every [ERC-721](https://eips.ethereum.org/EIPS/eip-721) `Transfer`, and had to be carried in every message inside a fixed EIP-712 structure. It was rejected: resolution needed the token's complete event history or a trusted index, where one read now suffices; a contract cannot read logs; an identifier tied to a block hash changes in a reorganization; its ordering rules and three-valued result invited divergent implementations; and one message format was imposed on every application.

None of it answers which signer represents the agent. What the simpler design gives up is set out in Security Considerations.

### Cryptographic agility

Agents and applications differ in security, performance and operational needs. A long-lived identity may favour a post-quantum scheme, while frequent or short-lived communication may favour small signatures and cheap verification. This ERC mandates no algorithm and no security policy. A new scheme is adopted by replacing the signer, without replacing the identity or the registry, and which schemes are acceptable is for the relying party to decide. ERC-7913 gives P256 and RSA keys as examples and names no post-quantum scheme; this ERC claims support for none.

Non-normative note: an application may have a long-lived agent signer vouch for short-lived operational or session keys. That is done at the application layer; this ERC defines no session, delegation or lifecycle protocol. A post-quantum signer that vouches for an elliptic-curve session key does not make that session key's signatures quantum-resistant.

### Relationship to other work (non-normative)

HTTP Message Signatures (RFC 9421) define how an HTTP message is signed, and carry a `keyid` parameter that identifies the key material. A profile that resolves a `keyid` to an `agentSigner` is possible separate work, and no dependency of this ERC. They do not fit in general. Each RFC 9421 algorithm defines how the signature base, a byte string, is signed, while ERC-7913's `verify` takes a `bytes32` hash. The specification referenced by the IANA HTTP Signature Algorithms registry for `ml-dsa-44`, `ml-dsa-65` and `ml-dsa-87` has the signer sign the signature base unchanged and forbids prehashing it, so such a signature cannot be checked through an ERC-7913 verifier as is. How an ERC-8004 agent identifier maps to a `keyid` is not defined either.

A proposal numbered ERC-8547 in pull request #2319 to the ERCs repository, open and not merged when read at commit `3caff256534ed5f7824e0c72cce5b6951bef2eab`, places a public key in an ERC-8004 agent's registration file, with which the agent signs daily logs of its actions. It does so for a fixed list of ML-DSA and SLH-DSA parameter sets, has signatures verified off chain, and does not use ERC-7913. It may change or be withdrawn.

## Backwards Compatibility

This ERC asks for no change to any ERC-8004 registry or ERC-7913 verifier. Agents without the key and clients unaware of it are unaffected.

`agentSigner` is an ordinary key: `agentWallet` is the only key ERC-8004 names as reserved. ERC-8004 specifies no check on the value of other keys, so this ERC cannot rely on the registry to validate it.

ERC-8004 does not specify:

- who may call `setMetadata` (it names the owner and operators for management in general);
- that `getMetadata` returns the bytes last written, whether by `setMetadata` or in the metadata entries of `register`, or that a later write replaces an earlier one;
- what `getMetadata` returns for a key never set, or for an agent that does not exist;
- whether `setMetadata` accepts a zero-length value;
- what happens to keys other than `agentWallet` on transfer.

This ERC depends on three of these: that a read returns the bytes last written; that a key never set does not read as a signer (a zero-length return and a failed call both resolve no signer); and that a zero-length value can be written. On a registry that rejects a zero-length write, revocation as defined here is not available, and a controller can only replace the signer.

One further point is open for review: whether another convention already uses the key name.

## Test Cases

No test vectors are published with this version. Submission needs reproducible vectors for each value length class, including an empty value with an owner and a wallet present, where nothing is resolved; a value whose first 20 bytes are all zero, both of exactly 20 bytes and longer, where nothing is resolved; a value supplied at registration; each verification outcome (success value, other value, revert, short return, running out of gas, and, for a signer longer than 20 bytes, a verifier address without code, both one where the call returns nothing and one where it returns the success value); a signer the relying party's policy refuses; rotation and revocation; revocation then re-registration, where an old signature verifies again; and transfer on a registry that leaves the key in place, where the signer still resolves.

The verification outcomes for a signer longer than 20 bytes have been run once in a local EVM: a single EVM implementation under Osaka rules, with contracts compiled by Solidity 0.8.31. The test sources are not published with this version, and the results are not a measurement of any network. What was observed:

- A call to `verify` at address `0x0000000000000000000000000000000000000004`, which has no code, succeeded and returned its call data. The first 32 bytes of that call data are `0x024ad318` followed by 28 zero bytes, which is the success value. A call to another address without code succeeded and returned nothing. Among the addresses from `0x01` to `0x0100`, only `0x04` returned the success value.
- A check written to section 4, which treats a verifier address without code as failure before making the call, rejected both addresses. It also rejected a verifier that returned another value, reverted, returned 4 bytes, returned nothing, returned 32 bytes that differ from the success value only in a non-zero last byte, or ran out of gas, and accepted a verifier that returned the success value.
- The library in ERC-7913's Reference Implementation section, and the library it imports as read at one release, each accepted the signer `0x0000000000000000000000000000000000000004 || key` for every key, digest and signature tried. Neither tests for code at the verifier address, so an implementation built on either does not apply section 4's rule for such an address unless it adds that test.
- For a verifier address without code that returned nothing, and for a verifier that returned fewer than 32 bytes, or 32 bytes that differ from the success value only in a non-zero last byte, the library in ERC-7913's Reference Implementation section reverted instead of returning false.

## Reference Implementation

This ERC adds no contract. An implementation is one `getMetadata` call, the checks of section 1, the relying party's acceptance decision, and the ERC-7913 procedure with the failure rules of section 4. ERC-7913's Reference Implementation section gives a Solidity library for the procedure. As run once in a local EVM (see Test Cases), neither it nor the library it imports, as read at one release, tests for code at the verifier address, so neither applies that failure rule where a call to an address without code returns the success value. Both failed in the other failing cases tried, the first by reverting in some of them. No code, deployment, signature, audit, gas measurement or adopter accompanies this pre-draft, and support for no particular scheme is claimed.

## Security Considerations

### This ERC does not revoke the signer on transfer

This ERC follows the registry as it is. ERC-8004 clears one key on transfer:

> When the agent is transferred, `agentWallet` is automatically cleared (effectively resetting it to the zero address) and must be re-verified by the new owner.

It specifies nothing that clears any other key. After a transfer, the signer the previous owner registered can therefore remain in place. Whoever holds its key can keep producing signatures that verify as the agent until the new owner replaces or revokes the signer. A nonce or deadline does not help: the key can sign new messages.

- A new owner SHOULD replace or revoke `agentSigner` on acquiring an agent.
- A relying party that cares MAY apply its own freshness or re-authentication policy.
- A currently valid signature does not show the current owner's intent.

Alternative D in Rationale would close this gap at its source, should the need for clearing on transfer be confirmed. This ERC does not require it.

### A signer outlives the authority that wrote it

ERC-8004 does not specify who may call `setMetadata`. Where a registry lets an approved operator write metadata, a signer that operator wrote stays registered after the approval is withdrawn, and the record does not show who wrote it. A controller that withdraws such authority SHOULD replace or revoke the signer. This ERC defines no history of writers.

### The record has no history

If a signer is revoked or replaced and the same bytes are registered again later, every signature it ever made verifies again, including ones made while it was not registered. An application that needs old signatures to stay dead needs its own replay protection, and a retired signer is best never registered again. This ERC defines no way to establish which signer was registered when a signature was made.

### Registration is not proof of possession

ERC-8004 specifies no check on what a writer stores under the key. A registered key shows that a controller wrote it, not that the controller or anyone holds the private key. Possession is shown only by a signature over data the relying party knows to be fresh.

### Verifier trust

The success value comes from a contract named in the record, and the controller chooses that contract. A verifier that returns it for every input, can be upgraded, or depends on changeable state makes the value meaningless, and implementing the interface says nothing about a scheme's strength. ERC-7913 says verifiers SHOULD be stateless and, in its Security Considerations, that they should not be upgradeable, but it defines no way to decide which verifiers to accept. That decision is the acceptance policy section 4 requires. In practice it covers the address on the chain in question and the code deployed there: the same address on another chain is not evidence of the same code. A signer of exactly 20 bytes whose address has code is likewise a contract the controller chose, and the same caution applies to it. Having code is not evidence of a verifier either: where [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702) is in force, an account's code can be a delegation that the holder of the account's key can point at other code, which is an upgrade in effect. As a signer of exactly 20 bytes, such an account is checked on chain with ERC-1271, not ecrecover: EIP-7702 has `EXTCODESIZE` report the 23-byte delegation, and a call runs the delegate's code. A signature by the account's own key then verifies only if that code accepts it.

### Failing closed

Verification does not succeed when no signer is registered, the value is malformed, the read fails or comes from a state the relying party does not trust, the verifier or scheme is outside the relying party's policy, or the check errors or returns anything but success. In none of these cases is another key or scheme chosen in its place. Readers can differ on return data that is not the canonical ABI encoding of `bytes`; a registry that returns the canonical encoding avoids the difference.

### Classical trust assumptions remain

The signer is only as strong as whatever can change the record: any controller (section 1), whoever can change the registry's code or storage, the chain's consensus, and the node the relying party reads from, which may be wrong or stale. Read through a node, resolution, the check for code and the call to the verifier are separate requests: naming the block by its hash keeps them on one state, and a block number does so only for a block the relying party holds final. These rest on classical cryptography today. A post-quantum signer makes the agent's message signatures post-quantum, not its identity: an attacker who can forge a controller's transaction can replace the signer.

### Not an authentication protocol

Resolution and verification alone authenticate nothing. A valid signature can be replayed to the same party or another, on another chain or registry, or for another agent sharing the key, unless the signed data and the application prevent it (section 5). It is not authorization, and it does not establish a real-world identity, a person's presence or consent, which program or model produced the message, or when it was signed.

### Operation, privacy and limits

A change in who or what operates an agent, without a transfer, changes nothing on-chain; controllers should rotate the signer when it happens. Metadata is public and stays in chain history, and one signer on several agents links them. Keys and signatures of some schemes are large (in FIPS 204, an ML-DSA-44 public key is 1312 bytes and a signature 2420 bytes) and verification can be costly, so relying parties should bound sizes and gas and treat an exceeded bound as failure. The gas given to a verifier is part of the relying party's policy for it: the same signature can verify under one allowance and fail under another, and a relying party that leaves the allowance to a node's default gets that node's answer. For a signer of exactly 20 bytes without code, ERC-7913 says only that ecrecover is used and does not define the encoding of the signature; implementations differ on its length, on the recovery value and on high `s` values, so one signature can have more than one accepted encoding, and signature bytes are not an identifier.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
