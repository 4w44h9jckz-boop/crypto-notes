# 000091: Would we see a break coming? Errors in the role of rounds

Source: [notes/000091-monotone-attacks-early-warning](../notes/000091-monotone-attacks-early-warning/README.md), read at commit a9d52cd52

## What it claims

- **The class of attacks.** The note defines a *monotone* decoding iteration by two behaviors:
  - its luck lies in the errors, so its chance of success hardly depends on the code or its own coins;
  - removing an error never hurts.

  Prange's algorithm is monotone. The note proves that a monotone attack strong on 384 errors must be strong on fewer errors. Split the errors into six batches of 64. The chance on all 384 is at most the sixth power of the chance on one batch, so a 2^−138 success rate forces 2^−23 on 64 errors, where Prange gets 2^−64 ([README](../notes/000091-monotone-attacks-early-warning/README.md), [tex/scaling.tex](../notes/000091-monotone-attacks-early-warning/tex/scaling.tex)).
- **The test.** A splitting test of 2^60 steps grows solved instances from 45 to 101 errors. It warns with probability at least 0.97 about every monotone attack with Prange-sized iterations (2^40.5 steps) whose total cost is at most 2^178. It warns falsely with probability at most 2^−20 about anything "within the baseline", that is, solving v errors with probability at most T/2^v. Public challenge puzzles ("canaries", after Drake) reach only 2^139 on the same budget ([tex/alarm.tex](../notes/000091-monotone-attacks-early-warning/tex/alarm.tex)).
- **The key exchange.** An Alekhnovich-style exchange over F_65521 (k = 32,768, 384 errors, 15 syndromes each). It sends about 2 MB per attempt, takes about 3.5 s, and fails less than 14% of the time, in which case the parties retry. It is passive only: one-time keys over an authenticated channel. It has 128-bit classical security in the ROM if decoding costs at least 2^162, so the alarm at 2^178 sounds 16 bits before the assumption fails. Known decoders cost about 2^384 ([tex/worth.tex](../notes/000091-monotone-attacks-early-warning/tex/worth.tex), [code/exchange/SPEC.md](../notes/000091-monotone-attacks-early-warning/code/exchange/SPEC.md)).
- **What the warning is worth** (in the note's own words, it "may come late"):
  - There is no promise between 2^384 and 2^178, and progress need not pause at the alarm.
  - The discoverer must run the test or share the program.
  - "Previously recorded traffic gets no protection from a warning."
  - The margin costs five to six times the communication.
  - The test covers only monotone attacks with cheap, independent iterations. It does not cover representation-based decoders (BJMM, Elbro–Santini), dual, algebraic or quantum attacks.
  - It proves no early warning for ShannonKEM.
- **Lean.** The theorems on the tests and the key exchange are proved in Lean, including the numerical bounds.

## Where we use it

### epqai (cryptographic agility and hedged privacy for Ethereum against quantum and unforeseen cryptanalytic breaks)

The note bears directly on the threat of sudden cryptanalytic progress: could a break of a post-quantum assumption arrive with no visible precursor? It gives:

- **A rare proved positive.** For one class of attacks on one problem, a dangerous attack must show itself on small instances first, and a feasible test catches it.
- **A sober negative.** The class leaves out most modern decoders and all dual, algebraic and quantum attacks. The note offers no analogue for lattices, including the structured lattices that current deployments rest on.
- **The key sentence for retrospective privacy.** A warning does not protect ciphertexts recorded before it. Early warning helps decide what to use *next*, as agility does. It does nothing for data already harvested. So the note supports hedging at encryption time and cannot replace it.

Distance: the concrete scheme is a 2 MB passive key exchange with single-use keys. It is not a KEM for published, reusable keys, and no one would deploy it for payments. Next step: for each assumption under consideration, record whether a reduced-size version exists where progress would show first, and whether anything proves that it must. For most assumptions the answer today is "no proof", which argues for weighting assumption diversity over monitoring.

### kem-agi-4-privacy

The suites draft ([erc-agile-kem-suites.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/erc/erc-agile-kem-suites.md), Section 8 and Security Considerations "Canaries") defines canaries:

- N posters each publish a public key, a ciphertext to it and `keccak256(ss_kem)`;
- a canary is claimed when someone reveals `ss_kem`;
- a wallet denies a suite once all N canaries for it are claimed.

The ERC itself notes that an attacker who can break a suite may stay quiet. This is the note's "challenge test" at full size, and the note's analysis says what it can and cannot do:

- A full-size canary detects a break that is already practical, if the attacker chooses to claim. It is not an early warning. The note shows that even reduced-size challenges are too weak against its imagined 2^178 attack on a 2^60 budget.
- An early signal needs reduced-size instances *and* a scaling theorem tying them to the full problem. The note has such a theorem only for monotone decoders on random codes. Both current suites rest on ML-KEM. A reduced-dimension ML-KEM canary would carry no such guarantee, and the X25519 half of X-Wing has none either.

Next step: add one sentence to the ERC's "Canaries" consideration saying that canaries date a break but do not warn of it, citing this note. Don't add reduced-size lattice canaries without a scaling argument.

### hardness (catalog of hardness assumptions and reductions, with attack-cost estimators and Lean games)

The note gives two things:

- [code/numbers/attacks.py](../notes/000091-monotone-attacks-early-warning/code/numbers/attacks.py) evaluates published cost formulas for Prange, Stern, projective Stern (Carrier–Hatey–Tillich) and MitM-LA (Elbro–Santini) on a large-field code, with and without free Gaussian elimination. That makes a test case for decoding estimators outside the binary field.
- The "baseline" (success at most T/2^v) is a calibration for what estimators should predict at small error counts.

The scaling inequality is also a reduction of an unusual kind, from a full-size attack to a small-instance attack within a class, which a catalog of reductions could record with its restriction. Next step: compare estimator outputs at k = 32,768, q = 65521 and 384 errors with [attacks.out](../notes/000091-monotone-attacks-early-warning/code/numbers/attacks.out).

## What we checked

- **`python3 code/numbers/attacks.py`** (standard library, 0.7 s). Its output is identical to the stored attacks.out:

  | Decoder | Cost, charged | Cost, free elimination |
  |---|---|---|
  | Prange | 2^424.0 | 2^383.6 |
  | Stern | 2^412.8 | 2^400.0 |
  | Projective Stern | 2^402.0 | 2^385.6 |
  | MitM-LA | 2^401.3 | 2^384.1 |

  This matches the paper's 2^424, 2^402, 2^401, 2^386 and 2^384.
- **The README's arithmetic, in our own Python:**
  - (2^−138)^(1/6) = 2^−23. The per-error survival rate is 2^(−138/384) = 0.7795 ("0.78").
  - 474,000 × 0.7795^45 = 6.4 solved starting instances ("about seven"). 7 × 6 × 0.7795^4 = 15.5 ("fifteen").
  - One success at 101 errors from scratch costs 2^40.5 / 0.7795^101 = 2^76.8 ("2^77").
  - 2^60 / 2^40.5 = 741,455 runs ("about 740,000"), and 2^138 × 2^40 = 2^178.
- **Sizes from SPEC.md:**
  - The public key is 2·15·32768 + 32 = 983,072 bytes and the ciphertext is 2·15·32768 + 2·225 + 64 = 983,554 bytes, as SPEC.md's table states. Together they are 1,966,626 bytes ("about 2 MB").
  - The chance that two sets of 384 errors in 65,536 positions miss each other is (1 − 384/65536)^384 = 0.105 ("one in ten"), so 23.6 of the 225 pairs agree ("about 24").
  - The secret, 16 coefficients mod 757, holds 153.0 bits ("153 bits").
- **Not run.** [levels.py](../notes/000091-monotone-attacks-early-warning/code/numbers/levels.py) needs mpmath, which is not installed, so the detection levels (2^178, at least 0.97, at most 2^−20) are taken from the stored levels.out, not recomputed. We did not run the Rust exchange, the simulation or the Lean proofs.

## Open questions

- Is there a relaxed notion of monotone that covers representation-based decoders? The note leaves this open, and its stated open problem is a test for dual attacks.
- Is there any analogue for LWE, with fewer equations or less noise playing the role of rounds? The note does not discuss lattices.
- Who runs the test? It depends on the attacker publishing a program, the same weakness the ERC notes for canaries.
- We have not recomputed the detection levels themselves (they need mpmath).

## References

- Parent: [README](../notes/000091-monotone-attacks-early-warning/README.md), [paper](../notes/000091-monotone-attacks-early-warning/monotone-attacks-early-warning.pdf), [code/numbers](../notes/000091-monotone-attacks-early-warning/code/numbers/README.md), [code/exchange/SPEC.md](../notes/000091-monotone-attacks-early-warning/code/exchange/SPEC.md), [lean/README.md](../notes/000091-monotone-attacks-early-warning/lean/README.md).
- Related parent notes: [000021 ShannonKEM](../notes/000021-shannonkem-from-random-codes/README.md), [000090 broken designs](../notes/000090-broken-pke-designs/README.md).
- kem-agi-4-privacy: [erc-agile-kem-suites.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/erc/erc-agile-kem-suites.md) (Section 8; Security Considerations, "Canaries").
