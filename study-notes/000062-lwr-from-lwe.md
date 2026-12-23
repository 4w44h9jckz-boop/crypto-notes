# 000062: Rounding costs one unknown

Source: [notes/000062-lwr-from-lwe](../notes/000062-lwr-from-lwe/README.md), read at commit a9d52cd52

## What it claims

The note reduces LWE to learning with rounding (LWR). LWR is `(A, ⌊p·As/q⌋)` against `(A, ⌊p·b/q⌋)` with an optional rounding offset ([tex/theorem.tex](../notes/000062-lwr-from-lwe/tex/theorem.tex)). All reductions are classical, with one call unless stated. The note says the solver may be quantum because it only sees classical inputs.

**Main theorem** (Theorem 3.4, `Rounding`). Let `q = kp`, and let ξ be uniform on the `k` integers of a rounding interval ("interval errors"). For every offset, for decision and for search, LWE(`n`, `m`, `q`, ξ) reduces to LWR(`n + 1`, `m`, `q`, `p`) with bound `ε + ν^n`. Here ν is the fraction of non-units in Z_q (1/2 for a power of two). The number of samples `m` is the same, with no restriction on it, and the reduction takes `(2m + 1)(n + 3)` steps. Numerical case: LWE(768, 1536, 2^13, ξ) to LWR(769, 1536, 2^13, 2^10), bound `ε + 2^-768`.

**How.** Pick the rounded answers `w` first. Put `c = kw − b` and `A' = [A + c zᵀ | c]`. The new secret `(s, 1 − ⟨z, s⟩)` then makes every label round to `w`, and `A'` is uniform. The extra column acts as a dither. Bogdanov et al. avoid the extra unknown by keeping only the samples whose label is already a multiple of `k`, so they need `k` times as many LWE samples.

**Extensions** ([tex/schemes.tex](../notes/000062-lwr-from-lwe/tex/schemes.tex), [tex/narrow.tex](../notes/000062-lwr-from-lwe/tex/narrow.tex)):
- Errors, then rounding (Theorem 5.1): LWE with errors ξ∗ψ in dimension `n` reduces to rounded LWE with errors ψ in dimension `n + 1`. So for an *unstructured* matrix, both errors count. Example: 1280 labels of 14 bits in dimension 641 are as hard as LWE(640, 1280, 2^15, Bin8).
- Short secrets (Theorem 5.2): the secret may be drawn like the error, with `q` a prime power, for `2g` spare samples. Bound `(ε + ν_φ^n)/(1 − 2^-g)^2`.
- An unstructured, Saber-shaped key exchange (Theorem 5.3): bound `(ℓ + ℓ')(ε + ν^n)/(1 − 2^-g)^2`. Example `N = 977`, `(q, p, t) = (2^15, 2^12, 2^6)`, from LWE(976, 1985, q, ξ) with bound `16.01(ε + 2^-976)`. About 12 kB per party; Alice fails with probability at most 2^-78.
- Narrow errors, a few more unknowns (Proposition 6.1): from errors in [−η, η], at the price of `J + 1` more unknowns and a binomial tail. Example: LWE(1024, 4096, 2^22, Bin2) with 35 more unknowns, `ε + 2^-134`.
- Narrow errors, same dimension (Theorem 6.2): two calls, `q ≥ 2mηp`, any modulus, bound `λ_θ(ε) = (√(8θ³(ε + 2ν^{n−1})) + ν^n)/(1 − ν)`. Example: about `25√ε` with 3 extra samples. The note says this answers a question of Alperin-Sheriff and Apon.
- The way back (Proposition 4.1): search LWR(`n + 1`) reduces to search LWE(`n`) with interval errors, losing a factor `q`.

**Limits the note states.** Interval errors are not the standard assumption. At Saber's interval of 8 it knows no useful reduction from Gaussian errors. Its matrices are unstructured, so nothing applies to Saber itself.

**Formal status.** Every theorem, proposition, lemma and numerical case, with its bound and step count, is claimed proved in Lean ([lean/README.md](../notes/000062-lwr-from-lwe/lean/README.md)). The note also gives a toy implementation ([code/](../notes/000062-lwr-from-lwe/code/README.md)).

## Where we use it

### hardness (catalog of hardness assumptions and reductions, with attack-cost estimators and Lean games)

The note gives a candidate LWR node and three edges. Each is classical and holds against quantum attackers under the note's argument:
- LWE with interval errors ⇒ LWR, decision and search: one more unknown, the same number of samples, bound `ε + ν^n`. Lean.
- LWE with narrow errors ⇒ LWR: either `J + 1` more unknowns and almost no loss, or the same dimension with `√ε` and two calls, if `q ≥ 2mηp`. Lean.
- Search LWR ⇒ search LWE with interval errors, losing a factor `q`. Lean.

The companion notes give further edges into the same node, asymptotic only: LPN ⇒ LWR ([000055](000055-lpn-to-lwe.md)) and decoding ⇒ LWR ([000056](000056-decoding-to-lwe.md)).

For the estimators: LWR is usually costed as LWE with uniform errors of variance `(k² − 1)/12`. The main theorem proves LWR at `n + 1` at least as hard as that LWE instance at dimension `n`, as long as the matrix is unstructured, `p` divides `q` and the LWE errors are exactly uniform on the interval. Theorem 5.1 does the same for "LWE, then drop low bits", where schemes like Kyber count both errors by assumption. The proof covers only plain matrices.

Next step: add the LWR node with these edges. Mark the conditions (`p | q`, interval errors, unstructured matrix). Then cost the five numerical cases with the LWE estimators, using uniform errors.

### eth-blind-gas (blind gas tickets for Ethereum; notes the need for a PQ OPRF)

What the repo does now. Route R4 gets its masks from Pool, a post-quantum oblivious PRF (Davidson, Deo and Tremblay Thibault, [ePrint 2025/1816](https://eprint.iacr.org/2025/1816)). The repo lists "LWR (Pool)" among the assumptions that blindness rests on ([docs/posts/blind-gas-tickets-hash.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/posts/blind-gas-tickets-hash.md)). The driver [ext/r4/r4.cpp](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/ext/r4/r4.cpp) fixes `n = 482`, `q = 2^12`, `p = 2^8`. It computes the PRF in the clear as the top 8 bits of `⟨a, sk⟩ mod q`, with `a` from a random oracle and `sk` a bit vector. In the random oracle model, then, the PRF's outputs are samples of decision LWR(482, m, 2^12, 2^8), rounding down, with a *binary* secret. Here `m` is the number of evaluations under one key.

What the note gives. Take `k = 16` and offset 0, so ξ is uniform on [−15, 0]. For a *uniform* secret, LWR(482, m, 2^12, 2^8) is at least as hard as LWE(481, m, 2^12, ξ), with bound `ε + 2^-481`, for every `m`. The LWE errors are uniform on 16 consecutive values (standard deviation √(255/12) ≈ 4.6), up to a public shift. Without the extra column, the method of Bogdanov et al. would need 16 times as many LWE samples.

The gap. Pool's secret is binary, and nothing in these notes reaches binary-secret LWR. The note's short-secret version draws the secret like the interval error, not from {0, 1}. The binary-secret reduction in [000063](000063-lpn-lwe-reduction-toolkit.md) is for LWE, not LWR, and makes the secret about ten times longer than the source's. So the note justifies the modulus and the rounding of R4's PRF, but not its secret distribution. Pool's semi-honest security, which the repo already flags, is a separate matter.

Next step: state R4's assumption in the spec as "LWR(482, ·, 2^12, 2^8), binary secret". Record that the uniform-secret version follows from LWE in dimension 481 with 16-value uniform errors (000062, Theorem 3.4). Then cost that LWE instance, and the binary-secret LWR directly, with an estimator.

### tsign (threshold signing and signature aggregation for Ethereum, classical and post-quantum)

This bears on the question of what plain-LWE assumption a rounding-based (key-homomorphic) threshold PRF rests on. It covers pseudorandomness for uniform secrets with `p | q`, at any number of samples. It says nothing about the rounding errors that pile up when shares are combined.

## What we checked

- **The toy implementation.** We ran `python3 -I check.py` in `code/` (4.8 s). Its output is byte-identical to the committed [check.out](../notes/000062-lwr-from-lwe/code/check.out). It covers the worked example (row `(93, 83, 33)`, secret `(7, 12, 13)`), and rounding the label is wrong for 250 of 1000 pairs. It checks every secret, sample and coin at `(q, p, n) = (8, 2, 2)` and `(6, 3, 2)`, the 35 extra unknowns of Section 6.1 (2^-134.52), and Alice's failure, at most 2^-78.48.
- **Theorem 6.2 example.** `2mηp = 2·4096·2·2^8 = 2^22 = q` exactly, so the condition holds with equality. θ = 1/P(Bin2 = 0) = 8/3. The part (a) coefficient is `√(8θ³)/(1 − 1/2) = 24.6` (note: "about 25"); the part (b) coefficient is 2^35.5 (note: 2^35.5).
- **Theorem 5.1 example.** One fair bit plus (15 fair bits − 8) is exactly Bin8.
- **Theorem 5.3 example.** `2n + ℓ + 1 + 2g = 1952 + 8 + 1 + 24 = 1985` samples. Bound factor `16/(1 − 2^-12)^2 = 16.008`. Each message is 8 × 977 entries of 12 bits = 11.7 kB (note: about 12 kB).
- **Theorem 3.4 example.** Rounding 2^13 to 2^10 to the nearest has interval [−3, 4] (note: the same). For Pool we computed the interval from the note's formula: offset 0, `k = 16`, so [−15, 0].
- **Lean.** 35 files, no `sorry`, `admit` or `axiom`. The statement names in [Statements.lean](../notes/000062-lwr-from-lwe/lean/OneUnknown/Statements.lean) match the README's table. Not built (no Lean toolchain here).

## Open questions

- Is LWR with a binary secret at Pool's sizes covered by any reduction? If not, what should the estimator assume for it?
- Is there any useful reduction from Gaussian errors to interval errors at short intervals (8 for Saber, 16 for Pool)? The note says it knows none at 8.
- Theorem 6.2 runs the distinguisher twice on correlated questions. Does the quantum claim hold with quantum advice, which would need two copies?
- Does the Lean build? A full Mathlib build is needed.

## References

- Parent: [README](../notes/000062-lwr-from-lwe/README.md), [paper](../notes/000062-lwr-from-lwe/lwr-from-lwe.pdf), [tex/](../notes/000062-lwr-from-lwe/tex), [lean/README.md](../notes/000062-lwr-from-lwe/lean/README.md), [code/check.py](../notes/000062-lwr-from-lwe/code/check.py).
- Cited by the note: Bogdanov, Guo, Masny, Richelson, Rosen, [ePrint 2015/769](https://eprint.iacr.org/2015/769); Lyu, Liu, Ling, [ePrint 2024/714](https://eprint.iacr.org/2024/714); Qian, [arXiv:2611.05136](https://arxiv.org/abs/2611.05136); Saber, [ePrint 2018/230](https://eprint.iacr.org/2018/230); Alperin-Sheriff and Apon, [ePrint 2016/589](https://eprint.iacr.org/2016/589).
- eth-blind-gas: [ext/r4/r4.cpp](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/ext/r4/r4.cpp), [blind-gas-tickets-hash.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/posts/blind-gas-tickets-hash.md); Pool, [ePrint 2025/1816](https://eprint.iacr.org/2025/1816).
