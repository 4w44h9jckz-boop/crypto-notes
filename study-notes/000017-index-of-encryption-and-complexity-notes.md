# 000017: Notes on public-key encryption, cryptography and complexity

Source: [notes/000017-index-of-encryption-and-complexity-notes](../notes/000017-index-of-encryption-and-complexity-notes/README.md), read at commit a9d52cd52

## What it claims

- **The thesis.** The note claims that public-key encryption needs neither a trapdoor nor commuting secrets. The notes it indexes build it from problems that look as if they could only give secret-key cryptography. It also says plainly that "most of the resulting schemes are much too big to run" ([encryption.md](../notes/000017-index-of-encryption-and-complexity-notes/encryption.md)).
- **What it indexes.** Notes 000018–000221, in three parts: [encryption](../notes/000017-index-of-encryption-and-complexity-notes/encryption.md) (000018–000093), [the standard tools of cryptography](../notes/000017-index-of-encryption-and-complexity-notes/cryptography.md) (000094–000138) and [complexity](../notes/000017-index-of-encryption-and-complexity-notes/mathematics.md) (000139–000221). [INDEX.md](../notes/000017-index-of-encryption-and-complexity-notes/INDEX.md) lists them in order.
- **How a note is laid out.** Each note has a README, a paper, usually a `lean` folder, and sometimes code. A shared Lean library (Lean 4.34.1 with Mathlib) holds probability, entropy, circuits, codes and cryptography definitions. "No axioms are used besides Lean's usual three", and hardness assumptions enter as hypotheses ([lean/README.md](../notes/000017-index-of-encryption-and-complexity-notes/lean/README.md)).

## A map of 000018–000093 for our purposes

This sorting is ours, from encryption.md and the notes' READMEs. "Runs" means the note gives an implementation at a stated size.

| Group | Notes | Runs? |
|---|---|---|
| KEMs and key exchanges outside lattices | [000021](../notes/000021-shannonkem-from-random-codes/README.md) ShannonKEM: random binary codes, 1.29 MB | yes |
| | [000025](../notes/000025-kem-from-constant-noise-lpn/README.md): constant-noise LPN plus syndrome decoding, 18.2 MB | yes |
| | [000026](../notes/000026-ekex-from-code-equivalence/README.md) and [000027](../notes/000027-ekex-against-memory-attackers/README.md) eKEX: code equivalence, 321 GB | yes |
| | [000028](../notes/000028-ekem-from-code-equivalence/README.md) eKEM: code equivalence with fixed coordinates, 37 MB | yes |
| | [000091](../notes/000091-monotone-attacks-early-warning/README.md): random codes over F_65521, about 2 MB, passive only | yes |
| Either-or hedge | [000024](../notes/000024-eitherkem-decoding-or-lwe/README.md) EitherKEM: codes *or* LWE, 1.45 MB | yes |
| Theory from sparse equations | 000018, 000029–000036, 000043, 000065, 000070 (Goldreich's function, sparse LPN, planted XOR) | no |
| Theory from ciphers | 000023, 000038–000042, 000044, 000045 | no |
| Theory from code equivalence and group actions | 000019, 000046–000052, 000072 | no |
| Theory from other problems | 000053 (LPN), 000064 (planted clique), 000066 (number partitioning), 000067 (oil and vinegar), 000068 (MinRank) | no |
| Theory from worst-case or complexity assumptions | 000069, 000073–000080 | no |
| Links between codes and lattices | [000055](../notes/000055-lpn-to-lwe/README.md) (LPN ⇒ LWE), [000056](../notes/000056-decoding-to-lwe/README.md) (decoding ⇒ LWE), 000057, [000058](../notes/000058-minrank-to-lpn/README.md) (MinRank ⇒ LPN); lattice-side tools 000059, 000062, 000063, 000071 | — |
| Symmetric only: ideal hash or cipher | [000081](../notes/000081-quantum-secure-merkle-puzzles/README.md) (Merkle's n² gap holds against quantum eavesdroppers), [000082](../notes/000082-key-agreement-vs-small-memory/README.md) (memory-bounded eavesdropper), 000083, 000084; barriers [000085](../notes/000085-no-key-agreement-from-garbling/README.md), [000086](../notes/000086-impagliazzo-rudich-one-quantum-party/README.md), [000087](../notes/000087-pke-from-ro-needs-quantum-key/README.md) | theory |
| Unconditional | [000020](../notes/000020-unconditional-pke/README.md), [000088](../notes/000088-unconditional-key-agreement-concrete/README.md) (7% gap at 2^43 gates), [000089](../notes/000089-unconditional-pke-constant-depth/README.md) (constant depth) | 000088 at toy sizes only |
| Choosing an assumption | [000090](../notes/000090-broken-pke-designs/README.md), [000091](../notes/000091-monotone-attacks-early-warning/README.md), [000092](../notes/000092-alekhnovich-kem-size-lower-bound/README.md), [000093](../notes/000093-no-early-degree-falls/README.md) | — |

## Where we use it

### epqai (cryptographic agility and hedged privacy for Ethereum against quantum and unforeseen cryptanalytic breaks)

The map bears on two questions: which non-lattice assumptions can carry encryption today, and how far symmetric-only or unconditional tools can go. The few notes that matter most:

1. **[000024](000024-eitherkem-decoding-or-lwe.md) and [000021](../notes/000021-shannonkem-from-random-codes/README.md).** These are the smallest runnable KEMs here without rings or hidden codes, at 1.29 MB and 1.45 MB. 000024 adds an either-or hedge but does not hide the recipient. The rest of the "runs" column costs more: 2 MB (000091, passive only), 18.2 MB (000025), 37 MB (000028) and 321 GB (000026).
2. **[000090](000090-broken-pke-designs.md) and [000091](000091-monotone-attacks-early-warning.md).** They give evidence on which designs break, and on whether a break shows itself early. The second says that a warning does not protect recorded traffic.
3. **000087, 000081 and 000082: the limits of symmetric-only public-key cryptography.**
   - A random oracle used as a black box cannot give public-key encryption with a classical public key, even with quantum algorithms and ciphertexts (000087).
   - Key agreement from a hash gives only Merkle's quadratic gap. 000081 keeps it against quantum eavesdroppers, and 000082 gets more only against eavesdroppers with little memory.

   So symmetric primitives can protect what follows once two parties share a key, but cannot replace the public-key step by which two strangers get one.
4. **[000088](000088-unconditional-key-agreement-concrete.md), with 000020 and 000089: the limits of unconditional key agreement.** The best concrete result is a 7% gap at 2^43 gates, gone on a machine with random-access memory. "Unconditional" in practice has to mean tools that need no public-key step, such as secret sharing or one-time keys, not unconditional key exchange.
5. **000055 and 000056.** Codes and lattices are linked by reductions, at least asymptotically. That counts against treating them as fully independent bets.

Honest distance: of the 76 notes in this range, seven give something that runs (000021, 000024–000028 and 000091). The rest are existence results or barriers. They are useful for knowing what is impossible, not for building.

### hardness (catalog of hardness assumptions and reductions, with attack-cost estimators and Lean games)

The map points at assumptions and reductions outside the usual lattice, code, discrete-log and factoring families:

- **Assumptions:** sparse LPN and Goldreich's function (000018, 000035–000037), code equivalence (000046, 000047, 000072), tensor isomorphism (000048), planted clique (000064), number partitioning (000066).
- **Cross-family reductions:** 000055, 000056, 000058, and the worst-case-to-LPN step 000069.
- **LWE-side reductions with concrete losses:** 000059, 000062 and the Lean toolkit 000063.
- **Estimators:** [000093](../notes/000093-no-early-degree-falls/README.md) proves, to leading order, the regularity that estimates of algebraic attacks assume, for heavily overdetermined random systems over F₂. [000092](../notes/000092-alekhnovich-kem-size-lower-bound/README.md) explains why Alekhnovich-type schemes need about λ^(5/2) bits.
- **Lean:** the shared library could be reused for games, if the toolchains match.

Next step: pick the cross-family reductions (000055, 000056, 000058) and 000093 as the first entries to read in full.

### kem-agi-4-privacy

Only three notes in this range bear on agile KEM suites: [000024](000024-eitherkem-decoding-or-lwe.md) (a combiner that omits one ciphertext, with its own proof), [000090](000090-broken-pke-designs.md) (which suites to list) and [000091](000091-monotone-attacks-early-warning.md) (canaries against early warning). See those notes.

## What we checked

- **Links.** A short Python script over the index files found that every relative link resolves to an existing folder: 79 in encryption.md, 408 in INDEX.md, 45 in cryptography.md, 83 in mathematics.md and 9 in README.md.
- **Coverage.** encryption.md links every note from 000018 to 000093, plus 000139.
- **INDEX.md** has 204 rows, 000018 to 000221, as the README says. Folder 000222 exists in the repo but is not listed.
- **Sizes quoted in the map against the notes:**
  - ShannonKEM "1.3 MB": 1,291,939 bytes, from the constants in 000024's `checks.py`, which we ran.
  - 000025 "18 MB": 18.2 MB in its README.
  - 000028 "37 MB": 27 MB key plus 10 MB ciphertext in its README.
  - 000088's 7%: we ran its `costs.py`; see [our note on 000088](000088-unconditional-key-agreement-concrete.md).
- **Not built.** We did not build the shared Lean library.

## Open questions

- Which theory notes in this range might ever reach a runnable size? The index does not say, and the READMEs we read give sizes only for the seven that run.
- Is there a runnable KEM here from an assumption that is neither codes nor lattices? None appears in the map.
- Note 000222 (security games against VCVio) sits outside INDEX.md. It may matter to kem-agi-4-privacy's VCVio proofs; it is not covered by this note.

## References

- Parent: [README](../notes/000017-index-of-encryption-and-complexity-notes/README.md), [encryption.md](../notes/000017-index-of-encryption-and-complexity-notes/encryption.md), [INDEX.md](../notes/000017-index-of-encryption-and-complexity-notes/INDEX.md), [lean/README.md](../notes/000017-index-of-encryption-and-complexity-notes/lean/README.md).
- Our notes: [000024](000024-eitherkem-decoding-or-lwe.md), [000088](000088-unconditional-key-agreement-concrete.md), [000090](000090-broken-pke-designs.md), [000091](000091-monotone-attacks-early-warning.md).
