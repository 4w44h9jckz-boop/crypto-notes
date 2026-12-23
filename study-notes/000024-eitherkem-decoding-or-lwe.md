# 000024: EitherKEM: key encapsulation from decoding or LWE

Source: [notes/000024-eitherkem-decoding-or-lwe](../notes/000024-eitherkem-decoding-or-lwe/README.md), read at commit a9d52cd52

## What it claims

- **The construction.** The note claims a hybrid KEM that is IND-CCA in the random oracle model if *either* of two search problems is hard: decoding a random binary code (the [ShannonKEM](../notes/000021-shannonkem-from-random-codes/README.md) component) or LWE with a uniformly random matrix (q = 8191, 3072 unknowns, secret and error entries in −3..3). Neither half has a ring or a hidden code. Both halves use the same Alekhnovich / Lindner–Peikert design and a salted Fujisaki–Okamoto transform ([tex/twice.tex](../notes/000024-eitherkem-decoding-or-lwe/tex/twice.tex)).
- **Sizes.** EitherKEM-1 has a 749,264-byte public key and a 703,147-byte ciphertext, 1.45 MB together and 12% more than ShannonKEM alone. Levels 3 and 5 take 3.14 MB and 5.95 MB ([tex/intro.tex](../notes/000024-eitherkem-decoding-or-lwe/tex/intro.tex)). Encapsulation takes about 57–60 ms with AVX-512, nearly 20 ms of it in the LWE half.
- **The combiner.** The shared key hashes the two component keys, a short prefix of the ShannonKEM ciphertext (16 bytes at levels 1 and 3, none at level 5), and a hash of the LWE ciphertext and public key. It does not hash the long ShannonKEM ciphertext. The note justifies this as X-Wing does: for FO-built components, a "second ciphertext" with the same key is hard to find even with the secret key. Its Lemma 10.2 bounds this by (Z/2 + J)·J·(2^−κ + 2^−320) ([tex/joining.tex](../notes/000024-eitherkem-decoding-or-lwe/tex/joining.tex), [tex/combiner.tex](../notes/000024-eitherkem-decoding-or-lwe/tex/combiner.tex), [tex/bytes.tex](../notes/000024-eitherkem-decoding-or-lwe/tex/bytes.tex)).
- **The theorem.** A classical attack on one ciphertext that beats AES-128 key search gives a decoder costing 2^168 *and* an LWE solver costing 2^188. Known decoders need 2^246. The core-SVP formula gives 2^778 for LWE, but the note claims no margin for LWE: that formula is extrapolated far past tested sizes and leaves out hybrid and guessing attacks. For quantum attackers the bound is 2.1·√γ and needs LWE at 2^257 (2^275 for 2^20 ciphertexts) ([tex/theorem.tex](../notes/000024-eitherkem-decoding-or-lwe/tex/theorem.tex), [tex/problems.tex](../notes/000024-eitherkem-decoding-or-lwe/tex/problems.tex)).
- **How independent the two bets are.** The note says they are less independent than the labels suggest. Both are about noisy linear equations, and dual attacks and BKW have crossed between them. A reduction from decoding to very noisy LWE ([note 000056](../notes/000056-decoding-to-lwe/README.md)) links the two, though only asymptotically.
- **What it does not buy** ([tex/limits.tex](../notes/000024-eitherkem-decoding-or-lwe/tex/limits.tex)):
  1. Both halves share one hash function and one randomness source, so a flaw in either breaks both.
  2. Because ShannonKEM's ciphertext is left out of the hash, a ShannonKEM implementation that ignores one bit breaks the hybrid however hard LWE is. The Lean `Sanity` file shows an advantage of 0.49 from one decapsulation query in that case ([lean/README.md](../notes/000024-eitherkem-decoding-or-lwe/lean/README.md)).
  3. **EitherKEM hides the key, not the recipient.** An attacker who can see whether a mixed ciphertext is accepted can tell who the original was for. The setting with implicit rejection, where acceptance can't be seen, is not studied. Keys and ciphertexts are also not uniform bytes. The note points to nesting (Günther–Rosenberg–Stebila–Veitch) as the alternative.
- **Why not FrodoKEM as the partner.** Frodo's largest set would add only 43 kB, but its bounds assume decision LWE, and the note's search-to-KEM reduction needs a prime modulus and its own secret distribution. It pays about 120 kB more to have a search problem behind both halves.
- **Lean.** The classical theorem is formalized with every cost counted. The quantum theorem is formalized for a narrower class of attackers.

## Where we use it

### epqai (cryptographic agility and hedged privacy for Ethereum against quantum and unforeseen cryptanalytic breaks)

The note bears on how to hedge data at the moment it is encrypted against a break found later. It gives:

- A worked, proved example of an "either assumption suffices" KEM. Both halves avoid rings and hidden structure, the parameters are concrete, and the bound is exact.
- A clear list of what such a hedge does *not* cover: a shared hash or RNG, an implementation bug in the omitted ciphertext, and above all **anonymity**. Hedged privacy covers who a ciphertext is for, not only what it says. EitherKEM hedges only the content, so it can't be adopted as is where recipient privacy matters.
- An argument, from the note's authors, that "codes plus lattices" is a weaker diversity claim than it sounds (shared structure of noisy linear equations, and the 000056 reduction).

Common hybrids pair a standardized lattice KEM with X25519 (X-Wing) or with HQC and FrodoKEM (Cobra, which the note cites). EitherKEM is far larger (1.45 MB per exchange) and non-standard, so it fits only where megabytes per key exchange are acceptable, which on Ethereum means off chain. Next step: decide whether an unstructured code-plus-LWE pair belongs among the hedges worth considering. If it does, write down the anonymity property it would have to meet, and test whether nesting the two halves gives it at a tolerable size.

### kem-agi-4-privacy

The repo's suites draft, [erc-agile-kem-suites.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/erc/erc-agile-kem-suites.md), sets the bar a new suite must clear in Section 2.2. EitherKEM is a direct test case for that bar.

- **IND-CCA.** Section 2.2 says a combiner that leaves out one half's ciphertext needs that half to be C2PRI. It also says a suite that reuses X-Wing's combiner with other KEMs needs its own proof. EitherKEM is exactly this case: it leaves out ShannonKEM's ciphertext and proves the second-ciphertext bound for its own pair (Lemma 10.2, Lean `second_ciphertexts`). So the IND-CCA half of the requirement has a paper proof in the ROM and a classical Lean proof.
- **ANO-CCA.** This is not met. The note makes no anonymity claim, gives an attack when acceptance is visible, and leaves the implicit-rejection setting open. Section 2.2 keeps out any KEM whose property lacks a proof, so EitherKEM stays out. That is the same position as the ERC's candidate `0x02` (ML-KEM-768 + salted FrodoKEM-640).
- **Combiner shape.** X-Wing leaves out ML-KEM's ciphertext. Candidate `0x02` hashes both ciphertexts in full (10,840 bytes). EitherKEM leaves out the 703 kB half and hashes a short digest of the other. That cost is the reason the general "hash everything" approach is avoided at this size.
- **Machine-checked proofs.** [spec/vcvio](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/README.md) already proves `hybrid_indcca_of_second`: hybrid IND-CCA from the second half's IND-CCA plus the first half's C2PRI, in the standard model ([HybridINDCCASecond.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/Privacy/HybridINDCCASecond.lean)). It also proves salted-FO FrodoKEM from decision LWE ([FrodoLWE.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/Privacy/FrodoLWE.lean)). EitherKEM's pair fits that template: ShannonKEM as the C2PRI first half, the LWE component as the second.
- **Chain cost.** The ERC's Cost section registers a 12,061-byte entry for 41,929,926 gas, about 3,476 gas per byte. At that rate, an EitherKEM-1 public key in the registry would take about 2.6 billion gas, so only the 31-byte version 3 commitment with keys kept off chain could carry it. The 703,147-byte ciphertext would cost about 28 M gas as calldata at EIP-7623's floor of 40 gas per non-zero byte, or at least six blobs. In practice it needs off-chain delivery.
- **References.** The note cites Starfighters (ePrint 2025/1397) and Alagic–Bajaj–Kocoglu (2025/1444) for extending X-Wing's argument to any two FO-built KEMs, and GRSV25 (2025/408) for nested hybrids. A grep of the repo's Markdown finds none of the three.

Next step: in Section 2.2, cite 2025/1397 and 2025/1444 where the ERC says a reused combiner needs its own proof. Then, if a lattice-free suite is wanted, record EitherKEM as hedging every lattice assumption at 1.45 MB, blocked on ANO-CCA.

### kem-oob-mpc (threshold delivery of KEM ciphertexts off chain for privacy protocols)

A 0.7 MB ciphertext is the kind of payload that can only travel off chain. It is a size stress case for threshold delivery of a ciphertext.

### hardness (catalog of hardness assumptions and reductions, with attack-cost estimators and Lean games)

The note gives two concrete instances with stated assumed and estimated costs:

- decoding at length 127,488, 64,044 parity checks and 248 errors;
- LWE with 2896 unknowns, 3112 equations, q = 8191 and entries in −3..3 with fixed weights.

It also gives concrete losses for search-to-KEM reductions: 24 bits for decoding and 35 for LWE, plus 1 bit on both sides for joining the halves and 9 more on the LWE side for staging the game. These add up as 143 + 24 + 1 = 168 and 143 + 35 + 1 + 9 = 188, the assumed costs. These are inputs for a catalog of reductions with costs. The decoding-to-LWE link (000056) is a cross-family edge, with the conditions the note stresses. Next step: run the estimators on both instances and compare with the note's 2^246 (Prange) and 2^778 (core-SVP dual), paying attention to hybrid attacks on these small fixed-weight secrets, which the note's estimate leaves out.

## What we checked

- **`python3 code/checks.py`** (standard library, 2 s). All its assertions passed. It prints 1,452,411 bytes for EitherKEM-1, with the LWE half adding 79,912 + 80,560 bytes (12.4%). It gives a noise standard deviation of 120, a failure bound of 2^−202.35 and 2^246.1 Prange tries. The proved-to-claimed ratios are all below 1, ranging from 0.36 to 0.95, for both 1 and 2^20 ciphertexts at all three levels.
- **`python3 code/estimate.py`** (7.7 s). Level 1 gives dual 778 classical and 706 quantum (block size 2666), and primal 784 and 711. Levels 3 and 5 give 1040/944 and 1332/1209. These match the italic rows of Table 3.
- **Independent recomputation** in our own Python:
  - The LWE public key is 40 + 13·16·3072/8 = 79,912 bytes. Adding it gives 749,264 + 703,147 = 1,452,411 bytes, against 1,291,939 for ShannonKEM, so 12.4% more. This matches.
  - Prange: log2 C(127488, 248) − log2 C(64044, 248) = 246.66 expected tries, so 64,044 is the number of rows and the rate is 0.498. Multiplying by ln 2, for a 1/2 chance of success, gives 246.1. This matches.
  - Noise: the weight counts (1916, 2856, 1162, 210) over 6144 entries give 68.8% non-zero, variance 1.529 and standard deviation 119.8. A quarter of the modulus is 17.1 standard deviations. This matches "69%", "120" and "17".
  - A Gaussian approximation for 256 bits gives about 2^−207, which sits under the proved bound of 2^−202.35, as it should.
- **Reference.** Bao–Pan in the note's bibliography is ePrint 2026/396, the same paper the kem-agi-4-privacy ERC cites for X-Wing's anonymity.
- **`second/check.py`** in code/implementation (37 s). This is the note's second implementation: Python for the LWE half and ShannonKEM's C program, compiled with gcc. It recomputed the test vectors and reported "185 of 185 lines agree", which is every line of vectors/kem.txt (6) and vectors/parts.txt (179).
- **Not run.** We did not run the Rust crate (it needs a pinned nightly toolchain) or the Lean build.

## Open questions

- Is EitherKEM ANO-CCA in the key-revealing sense when decapsulation rejects implicitly? The note's attack needs visible acceptance and leaves this case open. A stealth-payment scan is the setting to check.
- Would nesting the two halves (GRSV25) give anonymity, given that the LWE encoding is not uniform bytes? What would it add in size?
- How do hybrid lattice attacks fare on the LWE instance's small fixed-weight secrets? The note uses core-SVP only and claims no LWE margin.
- Does the 000056 reduction say anything at these sizes? The note says no, but gives no number.
- The Lean proofs and the Rust crate remain unchecked by us. The vectors agree with the second implementation, not yet with a Rust run.

## References

- Parent: [README](../notes/000024-eitherkem-decoding-or-lwe/README.md), [paper](../notes/000024-eitherkem-decoding-or-lwe/eitherkem-decoding-or-lwe.pdf), [code/checks.py](../notes/000024-eitherkem-decoding-or-lwe/code/checks.py), [code/estimate.py](../notes/000024-eitherkem-decoding-or-lwe/code/estimate.py), [lean/README.md](../notes/000024-eitherkem-decoding-or-lwe/lean/README.md), [tex/refs.tex](../notes/000024-eitherkem-decoding-or-lwe/tex/refs.tex).
- Related parent notes: [000021 ShannonKEM](../notes/000021-shannonkem-from-random-codes/README.md), [000056 decoding to LWE](../notes/000056-decoding-to-lwe/README.md), [000059 one LWE instance](../notes/000059-lwe-kem-from-one-instance/README.md).
- kem-agi-4-privacy: [erc-agile-kem-suites.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/erc/erc-agile-kem-suites.md) (Sections 2.1, 2.2, Cost), [spec/vcvio](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/README.md).
- Barbosa et al., X-Wing, ePrint 2024/039. Connolly et al., Starfighters, ePrint 2025/1397. Alagic, Bajaj, Kocoglu, ePrint 2025/1444. Günther, Rosenberg, Stebila, Veitch, ePrint 2025/408. Bao, Pan, ePrint 2026/396.
