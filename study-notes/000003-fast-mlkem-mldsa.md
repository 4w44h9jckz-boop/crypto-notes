# 000003: Fast ML-KEM, ML-DSA and SHA-3

Source: [notes/000003-fast-mlkem-mldsa](../notes/000003-fast-mlkem-mldsa/README.md), read at commit a9d52cd52

## What it claims

The note presents a library for ML-KEM (FIPS 203), ML-DSA (FIPS 204) and SHA-3 on x86-64 (AVX2, AVX-512) and AArch64 (Neon), with Lean proofs over the C and the assembly together. The parts our repos need:

- **Speed.** The note claims a median speedup of about 1.5 over the fastest of 25 other libraries from encoded keys, and 2.4 (ML-KEM) and 2.3 (ML-DSA) with precomputed keys ([README](../notes/000003-fast-mlkem-mldsa/README.md#implementation-and-performance), [speed.tsv](../notes/000003-fast-mlkem-mldsa/bench/results/speed.tsv)). ML-KEM-768 encapsulation takes 2.23 µs (Zen 5) to 14.6 µs (Neoverse N1); ML-DSA-65 verification 6.44 to 58.4 µs.
- **Where the time goes.** Once the arithmetic is vectorized, Keccak is 73–84% of ML-KEM-768 key generation and 64–78% of ML-DSA-65 verification ([shares.tsv](../notes/000003-fast-mlkem-mldsa/bench/results/shares.tsv)). Most techniques therefore schedule Keccak: serial hashes share multi-state calls with sampler streams, rounds are tuned per core, and on AArch64 a scalar permutation runs interleaved with the arithmetic.
- **Arithmetic.** The ML-KEM inverse NTT is computed as a cyclic Cooley–Tukey transform with no intermediate reductions on x86-64, and Compress_d is folded into its last multiplication. In ML-DSA signing, c·s is a sum of τ shifted windows into a stored (−s, s, −s), added on bytes. An attempt stops at its first failed check, on average after 6.6 of 11 products for ML-DSA-65. Decompose loses its special case through an offset by γ₂ ([arithmetic chapter](../notes/000003-fast-mlkem-mldsa/writeup/arithmetic.md)).
- **Precomputed keys.** They hold Â, the key hash and transformed vectors: 6,976 bytes for ML-KEM-768 encapsulation, 49,984 for ML-DSA-65 signing and 40,832 for ML-DSA-65 verification. On server cores they speed up ML-KEM-768 encapsulation 2.5–3.4× and ML-DSA-65 verification 2.5–4.2×.
- **Leakage contract.** A call's trace (addresses, branches, variable-time operands) may depend on listed values ([SOUNDNESS.md](../notes/000003-fast-mlkem-mldsa/SOUNDNESS.md#permitted-leakage)). For ML-KEM: key generation on ρ; encapsulation and the preparation of ek on all of ek; decapsulation on the ciphertext, ek and H(ek). Encapsulation with a precomputed key leaks nothing. Decapsulation with a precomputed key leaks only the ciphertext. Signing leaks c̃ of each attempt and which check failed.
- **What is proved.** Results, memory safety and leakage for the eight assembly targets and portable C, against FIPS 202/203/204 as written in note 000014 and the processor models of note 000015. Trusted: the compiler, assembler, a script that rewrites loads, and the C library's `mem*` functions. Machine code compiled from the C is tested, not proved.
- **Real processors.** The library sets MXCSR on Intel and DIT on Arm; SSBD is left to the application. On Apple M2 the data-dependent prefetcher acts on the decrypted ML-KEM message even under DIT; on M4, DIT stops it ([bench/dmp](../notes/000003-fast-mlkem-mldsa/bench/dmp/README.md)).

## Where we use it

### kem-agi-4-privacy

kem-agi's `kem-ct` crate is Rust printed from Lean constant-time programs for ML-KEM-512/768/1024 and X-Wing. Its encapsulation trace is proved independent of the receiver's public key, up to a bit set with probability 2^-261.24 per matrix entry ([REVIEW.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/REVIEW.md#does-encapsulation-time-depend-on-whom-the-sender-pays)). On one 2.1 GHz Xeon, ML-KEM-768 key generation, encapsulation and decapsulation take 129, 135 and 157 µs, against 24.7, 22.3 and 23.8 µs for libcrux 0.0.12: 5.2–6.6× slower ([kem-ct-rust-2](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/bench/results/2026-12-22-kem-ct-rust-2.json)). It runs 11.5–12.3× libcrux's instructions ([kem-ct-profile-3](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/bench/results/2026-12-22-kem-ct-profile-3.json)).

What 000003 offers, and where it does not fit:

1. **Speed scale.** In 000003's runs, libcrux 0.0.11 takes 2.4–4.0× the time of 000003 for ML-KEM-768 encapsulation on ten server cores (2.0–3.4× for key generation, 2.1–3.8× for decapsulation). Chained with kem-agi's ratio, kem-ct is roughly 10–25× slower than 000003. The hosts and libcrux versions differ, so this is a scale, not a measurement.
2. **The leakage policies differ, and that matters more than speed.** 000003 lets encapsulation from an encoded key, and the preparation of ek or dk, depend on all of ek. kem-agi's own analysis shows that a ρ-dependent sampler can tell receivers apart, up to about 219 bits per matrix entry. So 000003 cannot replace kem-ct for senders as it stands. Two of its operations do fit kem-agi's policy: encapsulation with a precomputed key (no leakage) and decapsulation with a precomputed key (only the ciphertext, which an announcement makes public anyway). A receiver's scan is the second case. But the preparation itself leaks ek. The prepared layout is also private to one build, so kem-ct's constant-time `prepare` cannot produce it.
3. **Where kem-ct spends its instructions.** In ML-KEM-768 encapsulation, 74% goes to Â: the constant-time compaction of accepted candidates (45%), SHAKE128 (25%) and candidate extraction (4%). That is the price of hiding ρ, and 000003 has nothing for it, since it treats ρ as public. What carries over is the idea of precomputed keys. kem-ct prepares keys for decapsulation only. An `encaps_prepared` for senders would remove that 74% on repeat payments to one receiver. The leakage would not change, because kem-ct's sampler is already constant time in ρ.
4. **Keccak.** kem-ct's Â SHAKE128 section costs 13,962 instructions per permutation with value barriers and 8,192 without (45 permutations). 000003's scalar AArch64 round is 107 instructions, 101 of them logical, with no rotations: about 2,570 per permutation. The platforms differ and kem-ct's section includes absorb and squeeze copies. Even so, a 3–5× gap points to kem-ct's Keccak as a target. kem-ct also squeezes a fixed five blocks per entry (45 permutations) where FIPS 203 typically needs three (27). That fixed bound is part of the constant-time cost.
5. **Constant-time testing of compiled code.** 000003 checks its builds with the parent's [tools/ct](../tools/ct/README.md): a timing test with measured detection limits on 14 cores, taint tracking that also flags variable-time instructions (steptaint, armtaint), and a scan for conditional moves from memory (`cmov`). kem-agi's compiled-code check is memcheck on one input per function on one machine, which does not see variable-time instructions ([spec/kem/README.md, Gaps](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/README.md#gaps)). The tools accept Rust adapters ([ct.rs](../tools/ct/ct.rs), Rust 1.82 or later), and an input named in upper case is secret. Marking the receiver's key secret would test kem-agi's recipient-key claim on the real binary. `cmov` looks for exactly the pointer-select pattern ("Clangover") that kem-agi found with memcheck.
6. **Processor modes.** We found no DIT, MXCSR or SSBD handling in kem-agi's Rust crate (grep). Its ARM64 back end assumes the caller sets DIT. 000003's DMP probe implies that a wallet scanning on Apple M2 exposes the decrypted ML-KEM message to the prefetcher whatever the code does, and that on M4 DIT must be set.

Next step: write a tools/ct adapter for kem-ct with `Ek` secret in encapsulation, and run `run.py`, steptaint and `cmov` on the x86-64 build. Time 000003's library, kem-ct and libcrux 0.0.12 on one host. Prototype `encaps_prepared` in `spec/kem`.

### pgloc

Results that carry over to an EVM verifier, because they do not depend on the CPU:

- **Permutation counts.** Whatever a Keccak-f permutation costs in gas, the count comes from the standard. We recount 43/44/53 for ML-KEM-768 key generation, encapsulation and decapsulation, as the note's figure shows. ML-DSA-65 verification from an encoded key needs 15 permutations for tr = H(pk), 150 for ExpandA (30 entries × 5 SHAKE128 blocks), and about 9 for μ, c̃ and SampleInBall on a short message. A precomputed key removes 165 of about 174. That is the lever behind 000003's 2.5–4.2× from precomputed verification keys on CPUs.
- **The windowed challenge product, applied to c·t₁ (our extension, not in the note).** The note uses windows for c·s in signing. On the EVM, `MLOAD` reads 32 bytes at any byte offset, so a window into (−t₁, t₁, −t₁) stored as 16-bit lanes costs one load per 16 coefficients. `ADD` on 256-bit words then acts as a 16-lane add, provided no lane overflows. Storing −t₁ as 1023 − t₁ keeps every lane below τ·1023 ≤ 61,380 < 2^16 in all three sets. The offset is removed afterwards by a count that depends only on c. This needs k·τ·16 word loads and adds (4,704 for ML-DSA-65). It saves the forward transform of c, and the k transforms of t₁ when the key is not precomputed. The per-coefficient tail (reduce, scale by 2^d, subtract) is about the same in both routes.
- **Decompose without its special case.** This is an identity, checked by the note's `formulas.py`. On the EVM it removes a branch per coefficient. It does not need the reciprocal multiplication that the note uses on Neon, since `DIV` is cheap.

Results that do not carry over:

- Multi-state Keccak calls, per-core round layouts, interleaving and the searched instruction orders. The EVM has no vector width to fill, and scheduling cannot lower the permutation count.
- The speed tables and the Keccak shares. These are CPU results. On the EVM the split between hashing, transforms and decoding follows the gas schedule, and pgloc's own measurements are the reference.
- The precomputed-key layout. It stores Â as 32-bit words (1,024 bytes per entry) for CPU caches. On chain, bytes are priced differently, so the trade between storing Â and expanding it has to be redone.
- Constant time and the leakage contract. Verification is public.
- The Lean proofs. They cover the x86-64 and AArch64 code and say nothing about an EVM port. Through note 000014 they do give a Lean FIPS 204 to test against (see [000007](000007-verified-ml-dsa.md)).

Next step: price the windowed c·t₁ against the transform route in pgloc's gas harness.

### tsign

ML-DSA-65 signing takes 19.6–131 µs on the server cores, at 5.12 attempts on average (`formulas.py`): roughly 4–26 µs of local work per attempt. In a threshold design with network rounds per attempt, local arithmetic is small beside latency. The number of attempts and rounds is what matters. The note's early exit shows c̃ and the failed check of each attempt, and note 000007 proves that this kind of view is safe for one signer ([000007](000007-verified-ml-dsa.md#tsign)).

## What we checked

1. Ran [figures.py](../notes/000003-fast-mlkem-mldsa/bench/results/figures.py) (standard library, under a second). It prints medians of 1.56 (ML-KEM) and 1.51 (ML-DSA) from encoded keys, and 2.44 and 2.26 from precomputed keys. Cold-cache medians are 1.46 and 1.37 from memory, and 1.43 and 1.44 after a pause. Another library is faster in 1 + 7 = 8 of 600 cells. Keccak shares are 0.73–0.84 and 0.64–0.78. All match the README.
2. Ran [formulas.py](../notes/000003-fast-mlkem-mldsa/code/tools/formulas.py). Its assertions (compression identity, cyclic inverse NTT, window products, Decompose) pass. It prints 5.12 attempts and 6.6 of 11 products for ML-DSA-65, as the README says.
3. Ran [counts_keccak.py](../notes/000003-fast-mlkem-mldsa/code/tools/counts_keccak.py). Its counts agree with the README:
   - Rounds: the scalar AArch64 round has 107 instructions (101 logical, 0 rotations). The 8-state AVX-512 round has 90, with 60 three-input. The Zen round has 99, with 33 three-input.
   - Hashing: H(ek) and J take 9 blocks each. A matrix entry needs a fourth block once in 120.
   - Source size: 3,364 hand-written and 3,598 generated lines of C, 61,430 of assembly and 10,021 of generator.
4. Recomputed from FIPS 203 the permutation counts 43/44/53, which match the figure. The exact binomial tail gives 2^-261.24 for a matrix entry needing more than five blocks, matching the note's 2^-261 and kem-agi's 2^-261.24. The tail for more than three blocks is 2^-6.91.
5. Recomputed the precomputed-key sizes from the struct sizes in [fastpq.h](../notes/000003-fast-mlkem-mldsa/code/include/fastpq.h) and [fastpq_mldsa.h](../notes/000003-fast-mlkem-mldsa/code/include/fastpq_mldsa.h): 576·K(K+1) + 64 = 6,976; 128 + 1024KL + 832(K+L) + 1664K = 49,984; and 40,832 without the 832(K+L) term. These match.
6. For the EVM idea above, a short Python script of ours checked the windows against schoolbook negacyclic multiplication. With offset 16-bit lanes and random t₁ and c, they give c·t₁ exactly for τ = 39, 49 and 60, and packing into 256-bit words carries nothing across lanes. This is not tested on an EVM.

Not checked: the Lean proofs, the timing and taint tests, and any speed figure by running the library.

## Open questions

- Is kem-ct really 10–25× slower than 000003? Only a same-host run of the three libraries would say.
- Could 000003 take a prepared key produced elsewhere, so that a constant-time `prepare` feeds its leak-free `decaps_prepared`? Its claims tie a prepared key to the build that wrote it.
- Does the windowed c·t₁ beat the transform route in gas once lane unpacking and memory expansion are counted?
- kem-agi's Lean (v4.36.0) and the parent's (v4.34.1) differ. Bridging kem-agi's `KemSpec.MLKEM` to note 000014's FIPS 203 would let 000003's correctness theorem speak about kem-agi's specification. How much work is that?

## References

- Parent: [README](../notes/000003-fast-mlkem-mldsa/README.md), [SOUNDNESS.md](../notes/000003-fast-mlkem-mldsa/SOUNDNESS.md), [writeup/](../notes/000003-fast-mlkem-mldsa/writeup/), [bench/results/](../notes/000003-fast-mlkem-mldsa/bench/results/), [bench/dmp](../notes/000003-fast-mlkem-mldsa/bench/dmp/README.md), [tools/ct](../tools/ct/README.md)
- kem-agi-4-privacy: [spec/kem/README.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/README.md), [spec/kem/REVIEW.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/REVIEW.md), [KemImpl/MLKEM/Sample.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/KemImpl/MLKEM/Sample.lean), [spec/kem/rust/README.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/rust/README.md), [spec/a64/README.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/a64/README.md)
- FIPS 203 and FIPS 204 (NIST, August 2024)
