# Study notes

Our research notes on the material this fork takes from its parent, [namnc/crypto-notes](https://github.com/namnc/crypto-notes). They live only on the `study` branch.

- `main` follows the parent. Nothing of ours goes there.
- `notes/` and `tools/` are the parent's. Read them here, but don't edit them on this branch.
- `study-notes/` is ours. Keeping to it lets `main` merge in without conflicts.

## Adding a note

Write one file per parent note, under the same name: `study-notes/000013-pq-vrf.md` is about `notes/000013-pq-vrf`. Something that spans several notes gets a plain topic name, such as `study-notes/lattice-assumptions.md`. Start from this, and add a row to the index:

```markdown
# <title>

Source: [notes/<name>](../notes/<name>/README.md), read at commit <hash>

## What it claims
## Where we use it
## What we checked
## Open questions
## References
```

The commit matters because the parent may change a note after we have read it. This shows what has changed since:

```bash
git diff <hash> main -- notes/<name>
```

Keep the parent's claims apart from what we have checked ourselves. "Where we use it" names each of our repos the note bears on, and what it gives each one.

Our private repos may be named here, but this branch is public, so nothing else from them goes in: no quotes, figures, paths, findings or plans.

## Taking updates from the parent

Sync `main` with the parent on GitHub ("Sync fork"), then:

```bash
git fetch origin main && git switch study && git merge origin/main
```

## Index

[our-repos.md](our-repos.md) maps each of our repos to the notes that bear on it.

A *first pass* means the note was read for our repos, some numbers were rechecked and some scripts rerun, and no Lean or Rust was built. Each note's "What we checked" says exactly what was done.

| Note | Source | Read at | Status |
|---|---|---|---|
| [Threshold ML-DSA](000001-threshold-ml-dsa.md) | [000001-threshold-ml-dsa](../notes/000001-threshold-ml-dsa/README.md) | a9d52cd52 | first pass |
| [Fast ML-KEM, ML-DSA and SHA-3](000003-fast-mlkem-mldsa.md) | [000003-fast-mlkem-mldsa](../notes/000003-fast-mlkem-mldsa/README.md) | a9d52cd52 | first pass |
| [Fast FrodoKEM on x86-64 and Arm servers](000004-fast-frodokem.md) | [000004-fast-frodokem](../notes/000004-fast-frodokem/README.md) | a9d52cd52 | first pass |
| [Sylvanite, a two-message post-quantum OPRF](000005-pq-voprf.md) | [000005-pq-voprf](../notes/000005-pq-voprf/README.md) | a9d52cd52 | first pass |
| [Threshold signing and a security proof for FAEST](000006-faest.md) | [000006-faest](../notes/000006-faest/README.md) | a9d52cd52 | first pass |
| [ML-DSA with a security proof on the machine code](000007-verified-ml-dsa.md) | [000007-verified-ml-dsa](../notes/000007-verified-ml-dsa/README.md) | a9d52cd52 | first pass |
| [Threshold signatures under the verifiers of MQOM and SDitH](000008-threshold-mpc-in-the-head.md) | [000008-threshold-mpc-in-the-head](../notes/000008-threshold-mpc-in-the-head/README.md) | a9d52cd52 | first pass |
| [A framework for threshold protocols with linear openings](000010-single-framework.md) | [000010-single-framework](../notes/000010-single-framework/README.md) | a9d52cd52 | first pass |
| [Exploring post-quantum cryptography through Zcash](000012-pq-zcash.md) | [000012-pq-zcash](../notes/000012-pq-zcash/README.md) | a9d52cd52 | first pass |
| [Cryptographic standards in Lean, clause by clause](000014-standards.md) | [000014-standards](../notes/000014-standards/README.md) | a9d52cd52 | first pass |
| [Notes on public-key encryption, cryptography and complexity](000017-index-of-encryption-and-complexity-notes.md) | [000017-index-of-encryption-and-complexity-notes](../notes/000017-index-of-encryption-and-complexity-notes/README.md) | a9d52cd52 | first pass |
| [EitherKEM: key encapsulation from decoding or LWE](000024-eitherkem-decoding-or-lwe.md) | [000024-eitherkem-decoding-or-lwe](../notes/000024-eitherkem-decoding-or-lwe/README.md) | a9d52cd52 | first pass |
| [LPN implies LWE with a small modulus](000055-lpn-to-lwe.md) | [000055-lpn-to-lwe](../notes/000055-lpn-to-lwe/README.md) | a9d52cd52 | first pass |
| [Hard decoding implies high-noise LWE](000056-decoding-to-lwe.md) | [000056-decoding-to-lwe](../notes/000056-decoding-to-lwe/README.md) | a9d52cd52 | first pass |
| [MinRank implies LPN](000058-minrank-to-lpn.md) | [000058-minrank-to-lpn](../notes/000058-minrank-to-lpn/README.md) | a9d52cd52 | first pass |
| [Rounding costs one unknown](000062-lwr-from-lwe.md) | [000062-lwr-from-lwe](../notes/000062-lwr-from-lwe/README.md) | a9d52cd52 | first pass |
| [A toolkit of reductions from LPN and LWE](000063-lpn-lwe-reduction-toolkit.md) | [000063-lpn-lwe-reduction-toolkit](../notes/000063-lpn-lwe-reduction-toolkit/README.md) | a9d52cd52 | first pass |
| [Unconditional key agreement at a concrete size](000088-unconditional-key-agreement-concrete.md) | [000088-unconditional-key-agreement-concrete](../notes/000088-unconditional-key-agreement-concrete/README.md) | a9d52cd52 | first pass |
| [Which public-key designs get broken](000090-broken-pke-designs.md) | [000090-broken-pke-designs](../notes/000090-broken-pke-designs/README.md) | a9d52cd52 | first pass |
| [Would we see a break coming? Errors in the role of rounds](000091-monotone-attacks-early-warning.md) | [000091-monotone-attacks-early-warning](../notes/000091-monotone-attacks-early-warning/README.md) | a9d52cd52 | first pass |
| [Over a prime field, Shamir's scheme survives a leak from every share](000096-shamir-prime-field-leakage-resilient.md) | [000096-shamir-prime-field-leakage-resilient](../notes/000096-shamir-prime-field-leakage-resilient/README.md) | a9d52cd52 | first pass |
| [Security games against VCVio](000222-security-games-against-vcvio.md) | [000222-security-games-against-vcvio](../notes/000222-security-games-against-vcvio/README.md) | a9d52cd52 | first pass |
