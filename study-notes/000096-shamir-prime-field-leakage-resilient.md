# 000096: Over a prime field, Shamir's scheme survives a leak from every share

Source: [notes/000096-shamir-prime-field-leakage-resilient](../notes/000096-shamir-prime-field-leakage-resilient/README.md), read at commit a9d52cd52

## What it claims

The note proves a conjecture of Benhamouda, Degwekar, Ishai and Rabin on *local leakage* from Shamir's scheme. Its statements are short Lean definitions ([Statements.lean](../notes/000096-shamir-prime-field-leakage-resilient/lean/ShamirLeakage/Statements.lean), on top of [Definitions/Leakage.lean](../notes/000096-shamir-prime-field-leakage-resilient/lean/ShamirLeakage/Definitions/Leakage.lean)).

- **Model.** A secret s in F_p is shared by a polynomial of degree below t, with uniform higher coefficients, at n distinct nonzero points, so p > n. The adversary fixes, for each party, any function of its share with m bits of output. She may also see θ shares in full and choose the functions after seeing them. Her advantage is the statistical distance between her views for two secrets. An adaptive version lets her pick each question after the last answer (Theorem 8.5).
- **Main theorem.** The note claims that for every constant ratio α = t/n, and for all *large enough* n, one bit from each share gives an advantage at most (2/π + o(1))^t, and below 0.64^t. This holds for every prime p > n and every choice of points. With c·log n bits from each share the bound is exp(−n^0.9). With θ corrupted parties, k = t − θ − 1 takes the place of t ([README](../notes/000096-shamir-prime-field-leakage-resilient/README.md)).
- **The catch, in the note's words.** The proof "needs a number of parties doubly exponential in n/t, and even 2^(2^450) parties are not enough, so it gives no bound for a real system". The constants are not computed. Only the original argument of Benhamouda et al., at t very close to n, gives a bound for practical numbers of parties ([related.tex](../notes/000096-shamir-prime-field-leakage-resilient/tex/related.tex)).
- **Attacks that hold at every size**, all proved in Lean ([Attacks/](../notes/000096-shamir-prime-field-leakage-resilient/lean/ShamirLeakage/Attacks)):
  - Over a field of characteristic 2, one bit from each share reveals any additive bit of the secret with certainty (`BinaryFieldsFail`).
  - Over any prime field, one bit from each share gives an advantage of at least (2/π)^t (`BaseIsSharp`).
  - log2 t + 2 bits from each share tell two secrets apart with certainty (`LogarithmIsSharp`).
  - With a small prime (p ≤ 2n) and t below about n/log n, one bit from each share is enough (`LowThresholdsFail`).
  - Some MDS codes other than Reed–Solomon fail outright (`OtherCodesFail`).
- **Repair.** Any scheme that repairs a lost symbol of a constant-rate Reed–Solomon code over a prime field, by downloading bits from the other symbols, downloads Ω(n log n) bits in the worst case. This holds even for nonlinear, interactive schemes. When p is polynomial in n, that is within a constant factor of downloading the whole codeword. Over characteristic 2, Guruswami and Wootters repair some such codes with O(n) bits ([stronger.tex](../notes/000096-shamir-prime-field-leakage-resilient/tex/stronger.tex)).
- **Open, per the note.** Whether Shamir's scheme is safe at t = n/3 with a few thousand parties. Nothing in the note bounds leakage that depends jointly on several shares, or leakage repeated across several sharings.

## Where we use it

### kem-oob-mpc

kem-oob-mpc (threshold delivery of KEM ciphertexts off chain for privacy protocols) has servers that hold shares, any t of which deliver. The note bears on one question in that area: what does a coalition learn from a small leak out of *every* server's stored share, beyond the servers it controls outright? Side channels and partial snapshots of storage are examples. The note's results sort the possible designs as follows. Which case applies is for the repo's own documents.

- **Shamir sharing over a prime field**, meaning a secret as the constant term and fresh uniform coefficients. The note gives resilience to m bits from every share with θ corrupted servers: an advantage of at most (2/π + γ)^(t−θ−1), or exp(−(t−θ−1)/4^m). This holds only beyond an astronomical n, so it certifies no parameter at the n of a real server set. What does hold at every n are the lower bounds. For example, at t = 100, one bit from each share already gives an advantage of at least (2/π)^100 ≈ 2^-65, and 9 bits from each share tell two secrets apart.
- **Any field of characteristic 2.** There is no resilience at all. One bit from each of t shares gives any F_2-linear bit of the secret.
- **Data spread by an erasure code without fresh randomness**, as in information dispersal and its variants. This is outside the theorem. The fragments are pieces of the data, and any protection comes from encryption, not from the sharing. `OtherCodesFail` also shows that being MDS is not enough.
- **Shares with public commitments or hashes that determine them.** The statistical model gives nothing against an unbounded adversary. A computational argument is needed.
- **Shares replaced when servers leave.** The theorem covers one sharing and one leak. Fresh sharings with leakage in each epoch are not covered. The repair bound adds a design tension. Cheap repair (Guruswami–Wootters, characteristic 2) and leakage resilience (prime fields) exclude each other, because a repair scheme is exactly an adversary that recovers a symbol from a few bits of each other symbol. A field where a few bits per share reveal nothing is a field where a few bits per share cannot rebuild a share.

**Next step.** Say in kem-oob-mpc's threat model whether leakage from every server is in scope. If it is, rest the claim on the encryption layer, since this theorem gives no number at realistic n. Cite the note's attacks for what a few bits per share can reveal.

### eth-blind-gas

The issuer committee shares the BLS secret x by Commonware's Feldman–Desmedt DKG. The shares are Shamir shares over the scalar field of BLS12-381, a 255-bit prime, with a quorum of n − ⌊(n−1)/3⌋ ([03-issuance.md, section 3](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/03-issuance.md#3-the-committee-behind-a-key)). Phase 5 ran committees of 4, 5 and 7 members, and the reshare measurements go up to 31. The field, the scheme and the ratio of about 2/3 all fit the theorem. It still gives eth-blind-gas nothing positive, for three reasons:

- **Size.** The committees are tiny next to the theorem's n.
- **Public keys.** The public key pk = x·g2 and each member's public share pk_i, which is used for blame, determine x and every x_i information-theoretically. Telling two secrets apart is then the wrong question. What matters is whether leakage helps compute x or forge, and the note says nothing about that.
- **Reshares.** Each reshare makes a new sharing of the same x, and old quorums can still sign. Leakage gathered across epochs is outside the note's model.

What does carry over are the lower bounds, at the quorums in the reshare table:

| Committee n | Quorum t | One bit per share: advantage at least (2/π)^t | Bits per share that separate two secrets, ⌈log2 4t⌉ |
|---|---|---|---|
| 4 | 3 | 0.26 | 4 |
| 7 | 5 | 0.10 | 5 |
| 10 | 7 | 0.042 | 5 |
| 16 | 11 | 0.0070 (2^-7.2) | 6 |
| 31 | 21 | 7.6 × 10^-5 (2^-13.7) | 7 |

These attacks distinguish two chosen secrets. They do not recover x: m bits from each of t weighted shares fix only about m − log2 t top bits of x. [08-threats.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/08-threats.md#1-adversaries) has no row for an adversary who leaks a little from every member. **Next step:** add that row, say that no positive bound is claimed at committee size, and note that under a quantum adversary pk gives x anyway.

### tsign

tsign (threshold signing and signature aggregation for Ethereum, classical and post-quantum). Threshold signing for Ethereum's classical and lattice schemes shares keys over prime fields: the scalar fields of the curves, or Z_q in ML-DSA. The note bears on how much a partial leak of every signer's share costs. It covers Shamir shares held at rest, and only asymptotically. It does not cover leakage during signing (nonces, masks, intermediate values), per-signer verification keys that determine the shares, or sharings other than Shamir's, such as additive or replicated ones. Its attacks give concrete lower bounds at any committee size, as in the table above.

## What we checked

- **The five-party example.** We ran `python3 five_parties.py` in [code/](../notes/000096-shamir-prime-field-leakage-resilient/code). It took 5.6 s with numpy 2.5.3; the pin is 2.3.5. Its output is identical to the stored five_parties.out. The probability that the XOR is 0 ranges from 0.3936 to 0.6065. The relation predicts 0.5 ± (2/π)^5 = 0.3954 to 0.6046, and the printed largest distance, 0.0111, covers the gap.
- **The base.** 2/π = 0.63662, below the 0.64 of the headline.
- **The size of n.** The README's "2^(2^450) parties are not enough" matches intro.tex ("above 2^{2^{450}} for all values of α") and limits.tex ("We have not computed the constant in the exponent, but it exceeds 450").
- **The logarithmic attack.** We read `logarithm_is_sharp` in [Attacks/Certain.lean](../notes/000096-shamir-prime-field-leakage-resilient/lean/ShamirLeakage/Attacks/Certain.lean). Each party leaks which of 2^m arcs λ_i·x_i lies in. With 4t ≤ 2^m the summed error is at most p/4, which separates the secret 0 from ⌊p/2⌋. From this statement we computed the table for eth-blind-gas: quorum n − ⌊(n−1)/3⌋, then (2/π)^t and ⌈log2 4t⌉.
- **The Lean.** A text search of the Lean sources for `sorry`, `admit`, `native_decide` and `axiom` found none. We did not build the proofs, which need the shared Lean project of note 000017 and Mathlib.

## Open questions

- Which earlier result gives usable constants at n in the hundreds? The candidates are Benhamouda et al. at t ≥ 0.907n, and the later ratios of 0.78, 0.69 and 0.668, whose constants the note does not quote. That is the only route to a positive number for our sizes.
- Is there a computational form of the result when per-party verification keys are public, as in Feldman sharing?
- How does leakage accumulate across reshares or repairs of the same secret?
- The Lean proofs have not been replayed here.

## References

- Parent: [README](../notes/000096-shamir-prime-field-leakage-resilient/README.md), [lean/README.md](../notes/000096-shamir-prime-field-leakage-resilient/lean/README.md), [Statements.lean](../notes/000096-shamir-prime-field-leakage-resilient/lean/ShamirLeakage/Statements.lean), [the paper](../notes/000096-shamir-prime-field-leakage-resilient/shamir-prime-field-leakage-resilient.pdf), [code/five_parties.out](../notes/000096-shamir-prime-field-leakage-resilient/code/five_parties.out).
- eth-blind-gas at `c75bf19`: [03-issuance.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/03-issuance.md), [08-threats.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/08-threats.md).
- Benhamouda, Degwekar, Ishai and Rabin, "On the local leakage resilience of linear secret sharing schemes", CRYPTO 2018; J. Cryptology 2021. Guruswami and Wootters, "Repairing Reed–Solomon codes", IEEE Trans. IT 63(9), 2017.
