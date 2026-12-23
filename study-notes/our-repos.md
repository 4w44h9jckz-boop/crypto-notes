# Our repos and the parent notes that bear on them

This page maps each of our repos to the study notes that bear on it. The notes themselves keep the parent's claims, our checks and the open questions. None of our repos cites the parent yet, and none uses a construction from it, so every link below is one we drew from the topics.

The private repos appear by name and area only (see the rule in the [README](README.md)).

## Public repos

### eth-blind-gas

Blind gas tickets for Ethereum, signed by an issuer committee with threshold blind BLS on Commonware.

To act on:
- **Threat list.** Commonware 2026.11.0, the version the repo pins, adds a warning to `feldman_desmedt`: a share revealed in one reshare, together with later reveals, can rebuild an honest player's new share, and `Output::revealed` may not list that player. The repo reshares repeatedly, and its threat list does not mention reveals ([000001](000001-threshold-ml-dsa.md#what-we-checked)).
- **A post-quantum OPRF for R4.** Sylvanite is maliciously secure, under Module-LWE and a little-studied PRF, and closes the gaps of the semi-honest Pool OPRF and its 8-bit rows. It has no proof a contract can check, no committee mode, and it costs 1.0 to 2.0 MB per ticket ([000005](000005-pq-voprf.md)).
- **A post-quantum committee.** Threshold ML-DSA can sign the buyer's commitment on the Fischlin route, at 4 to 14 kB per signer at 3 of 4 and 5 of 7. Partial answers cannot be checked one by one as BLS partials are, so blame has to be designed in ([000001](000001-threshold-ml-dsa.md)). Potluck, a threshold FAEST signer, is the hash-only alternative, at about one MPC presignature per ticket ([000006](000006-faest.md)).
- **Pool's LWR.** With a uniform secret, the LWR at Pool's sizes follows from LWE at one dimension less. The binary secret the repo uses is not covered ([000062](000062-lwr-from-lwe.md)).

Also: [000010](000010-single-framework.md) (proof route for threshold blind BLS), [000008](000008-threshold-mpc-in-the-head.md) and [000096](000096-shamir-prime-field-leakage-resilient.md) (nothing positive, since public per-member shares fix the shares).

### kem-agi-4-privacy

KEM agility for privacy protocols: Lean specifications of ten KEM families, VCVio proofs and draft ERCs.

To act on:
- **ML-KEM against FIPS 203.** A Lean proof that the repo's ML-KEM equals the parent's clause-by-clause FIPS 203 is feasible up to the bound on SampleNTT. It would replace a reviewed claim with a proved one. The Lean versions differ: 4.34.1 in the parent, 4.36.0 here ([000014](000014-standards.md)).
- **VCVio pins.** The two pins are 387 commits apart. The IND-CCA game has the same steps at both, but its type and advantage changed, and VCVio's ANO-CCA game postdates the parent's pin. Nothing ports without work ([000222](000222-security-games-against-vcvio.md)).
- **The sender's leakage policy.** Speed is not the main gap; the leakage policy is. The parent's encapsulation may depend on the whole receiver key, so the parent's code cannot replace kem-ct for senders. A prepared-key encapsulation, the parent's `tools/ct` and the DIT finding on Apple M2 are what to take ([000003](000003-fast-mlkem-mldsa.md)). For FrodoKEM, the parent has a table-free AES and two caller rules: degenerate public keys, and authenticating stored keys ([000004](000004-fast-frodokem.md)).
- **Candidate suites.** EitherKEM has IND-CCA from either decoding or LWE but no ANO-CCA proof, so Section 2.2 of the suites draft excludes it ([000024](000024-eitherkem-decoding-or-lwe.md)). The diversified KEM of 000012 fails Section 2.2 too, but it fits the experimental range, and its batched trial decapsulation fits the scanner ([000012](000012-pq-zcash.md)).
- **Choosing and watching suites.** Special designs broke in 37 of 65 cases and generic ones in 4 of 60 ([000090](000090-broken-pke-designs.md)). Canaries detect a break; they do not warn of one ([000091](000091-monotone-attacks-early-warning.md)).

Also: [000005](000005-pq-voprf.md), [000007](000007-verified-ml-dsa.md), [000017](000017-index-of-encryption-and-complexity-notes.md), [000063](000063-lpn-lwe-reduction-toolkit.md), [000088](000088-unconditional-key-agreement-concrete.md).

## Private repos

### tsign: threshold signing and signature aggregation for Ethereum, classical and post-quantum

- [000001](000001-threshold-ml-dsa.md): the design space of threshold ML-DSA under an unchanged verifier, with costs, lower bounds and conditions for hash-based committees. This is the main source.
- [000010](000010-single-framework.md): one proof route to the single-signer game, and the quorum condition for one-time values.
- [000006](000006-faest.md) and [000008](000008-threshold-mpc-in-the-head.md): dealer-free threshold FAEST′, MQOM and SDitH.
- [000007](000007-verified-ml-dsa.md): what one signer may reveal from a rejected attempt.
- Smaller links: [000003](000003-fast-mlkem-mldsa.md), [000012](000012-pq-zcash.md), [000062](000062-lwr-from-lwe.md), [000063](000063-lpn-lwe-reduction-toolkit.md), [000096](000096-shamir-prime-field-leakage-resilient.md).

### pgloc: lattice primitives verified on the EVM, and their gas

- [000001](000001-threshold-ml-dsa.md): a threshold signature is one ordinary ML-DSA-65 signature to the verifier.
- [000003](000003-fast-mlkem-mldsa.md): which CPU results carry to an EVM verifier (permutation counts) and which don't.
- [000007](000007-verified-ml-dsa.md) and [000014](000014-standards.md): the FIPS 204 target and test material for a ported verifier, and public-key integrity.
- [000012](000012-pq-zcash.md): a rerandomized ML-DSA-87 key that the standard verifier accepts.

### pzkp: post-quantum zero-knowledge proofs for private transfers on Ethereum

- [000012](000012-pq-zcash.md): post-quantum commitments, nullifiers and ledgers, from Zcash's Tachyon. This is the main source.
- [000006](000006-faest.md) and [000008](000008-threshold-mpc-in-the-head.md): VOLE-in-the-head rules, parameters and seed-tree theorems.
- [000005](000005-pq-voprf.md): a hash-only proof of a short-norm lattice relation.

### kem-oob-mpc: threshold delivery of KEM ciphertexts off chain

- [000012](000012-pq-zcash.md): linkage bounds for any detection step, and a committee design for decapsulation.
- [000096](000096-shamir-prime-field-leakage-resilient.md): when Shamir shares survive leakage from every server, and when they don't.
- [000005](000005-pq-voprf.md) and [000024](000024-eitherkem-decoding-or-lwe.md): smaller links.

### hardness: hardness assumptions and reductions, with attack-cost estimators and Lean games

- [000063](000063-lpn-lwe-reduction-toolkit.md), [000055](000055-lpn-to-lwe.md), [000056](000056-decoding-to-lwe.md), [000058](000058-minrank-to-lpn.md) and [000062](000062-lwr-from-lwe.md): candidate reductions, with their regimes and losses.
- [000090](000090-broken-pke-designs.md): a dataset of attacks on 125 designs.
- [000222](000222-security-games-against-vcvio.md): how a game is proved equal to VCVio's experiment.
- Smaller links: [000005](000005-pq-voprf.md), [000006](000006-faest.md), [000008](000008-threshold-mpc-in-the-head.md), [000012](000012-pq-zcash.md), [000014](000014-standards.md), [000017](000017-index-of-encryption-and-complexity-notes.md), [000024](000024-eitherkem-decoding-or-lwe.md), [000088](000088-unconditional-key-agreement-concrete.md), [000091](000091-monotone-attacks-early-warning.md).

### epqai: agility and hedged privacy against quantum and unforeseen breaks

- [000024](000024-eitherkem-decoding-or-lwe.md): a KEM that stays secure if either of two assumptions holds. It hedges content only, not anonymity.
- [000090](000090-broken-pke-designs.md) and [000091](000091-monotone-attacks-early-warning.md): which designs break, and whether a break would be seen coming.
- [000088](000088-unconditional-key-agreement-concrete.md): how far unconditional key agreement goes, which is not far.
- [000017](000017-index-of-encryption-and-complexity-notes.md): a map of the parent's notes on encryption from other assumptions.
- Smaller links: [000005](000005-pq-voprf.md), [000006](000006-faest.md), [000012](000012-pq-zcash.md), [000055](000055-lpn-to-lwe.md), [000056](000056-decoding-to-lwe.md), [000058](000058-minrank-to-lpn.md), [000063](000063-lpn-lwe-reduction-toolkit.md).

## Not covered

We found no parent note that bears on our other repos: the stealth-address repos, `eth-blob-sharing`, `kohaku-rs`, the `exp-*` experiments, `pmpc` and `pfhe`. The forks of other projects are also not covered, and we did not open the private repos whose names suggest news, dashboards and other work outside cryptography.
