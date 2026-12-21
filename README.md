# Agent Signers for Verifiable Attribution

**Unsubmitted pre-draft, based on v0.4.1 with later changes.** No ERC number has been assigned, nothing has been filed, and the text may change.

## What the draft is

The draft defines one ERC-8004 metadata key, `agentSigner`, that says which signer authenticates an agent's messages.
The value is a raw ERC-7913 signer. It is written with `setMetadata`, read with `getMetadata`, and a signature is checked
with the ERC-7913 verification procedure; no ERC-8004 registry has to change. Resolution fails closed: an empty or
malformed value, or a failed read, means there is no signer, and nothing else is used in its place. Whether a resolved
signer is acceptable for a given purpose is the relying party's own policy.

The draft keeps three roles apart: the owner or controller of the agent, the agent's wallet, and the agent's signer.
It defines no message format, no new cryptography and no new contract or registry. Its limits are stated in its
Security Considerations section and are part of the draft.

## What is here

- [`docs/02-erc-draft.md`](docs/02-erc-draft.md): the draft. It is the only specification file in this snapshot.

Companion material (related specifications, test vectors and a reference implementation) is not part of this snapshot
and follows later.

## Status

- Version: pre-draft based on v0.4.1, with later changes; unsubmitted.
- Authors: Wanseob Lim (@wanseob), Simon Seojoon Kim (@seojoonkim)
- Licence: the text of the draft is waived under CC0 1.0 Universal; see [`LICENSE.md`](LICENSE.md). Companion specifications,
  schemas, contexts, examples and test vectors will be under CC0 1.0 Universal, and code under the MIT License; none of
  them is in this snapshot.
