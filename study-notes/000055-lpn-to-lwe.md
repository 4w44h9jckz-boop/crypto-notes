# 000055: LPN implies LWE with a small modulus

Source: [notes/000055-lpn-to-lwe](../notes/000055-lpn-to-lwe/README.md), read at commit a9d52cd52

## What it claims

The note claims that decision LPN implies decision LWE with ordinary Gaussian errors, a uniform matrix and secret, and any polynomial number of samples, for small moduli ([tex/intro.tex](../notes/000055-lpn-to-lwe/tex/intro.tex)). "Hard" means hard for classical circuits of polynomial size. The reductions are non-uniform. Nothing is claimed for quantum attackers.

| | Assumption | LWE in dimension `n` is hard for |
|:-|:-|:-|
| Thm 1.1 | LPN in dimension `k`, noise rate `k^-φ`, for one φ in (0, 1) | every power of two `Q ≤ 2^{C√log n}`, every `C`, width `s ≥ 1` |
| Thm 1.2 | the same, plus a subexponentially hard one-way function (which may be LPN itself) | every power of two `Q ≤ n^c`, for a tiny `c > 0` |
| Thm 1.3 | LPN at *every* rate `k^-φ`, plus an exponentially hard one-way function on `ℓ` bits in linear space and time `2^{o(ℓ)}` | (a) powers of two `Q ≤ n^{1/2−ε}`, `s ≥ 1`; (b) any `q ≤ 2^{poly n}` with `s ≥ max(n^ε, q/n^{1/2−ε})` |

Theorems 1.1 and 1.2 also hold for learning with rounding (LWR), from a power of two `Q` in the same ranges down to `Q' ≤ Q/√(log n)` (Proposition 11.3; `RoundingFromLPNAlone`, `RoundingWithOneWayFunction` in Lean).

**How.** The starting point is the digit-by-digit lift of LPN to Z_Q of Liu, Wang, Yang and Yu, which leaves errors as large as `Q/2`. The note turns the LWE secret into the record of a computation on the LPN secret. The large coefficients then sit in the columns, while the errors see only the values of XORs, which are 0 or 1. The record has about `k^{log Q}` entries with plain products. A code built from determinants cuts this to `k^{O(1)} Q^{O(√log k)}`, which is what limits Theorem 1.1. Theorem 1.3 reuses the last steps of [000056](../notes/000056-decoding-to-lwe/README.md).

**Regime.** All three results are asymptotic. The note says its proof of Theorem 1.1 with `C = 1` takes `n` to be `k` raised to an exponent of over a million. None of them reaches the ratio of about `√n` that Regev-style encryption needs, so none bears on any parameters in use.

**Formal status.** All three theorems, the LWR versions and versions from weak one-wayness are claimed proved end to end in Lean from their hypotheses, with no published theorem assumed ([lean/README.md](../notes/000055-lpn-to-lwe/lean/README.md)). The Lean skips the search-to-decision step, has cruder polynomial factors, and imports the companion note's last steps for Theorem 1.3.

## Where we use it

### hardness (catalog of hardness assumptions and reductions, with attack-cost estimators and Lean games)

The note gives a candidate edge from a code assumption to a lattice assumption with *standard* LWE errors.

- Edge: decision LPN at one inverse-polynomial rate ⇒ decision LWE, Gaussian width ≥ 1, power-of-two `Q ≤ 2^{C√log n}`, any polynomial number of samples. Classical, non-uniform, polynomial loss with no concrete constants. Lean.
- Stronger edges under extra hypotheses (Theorems 1.2 and 1.3). These need a one-way-function node, or a "subexponential LPN" variant, as a second premise.
- Edges LPN ⇒ LWR for the same moduli. Lean.

Compared with [000063](000063-lpn-lwe-reduction-toolkit.md), row 8: that gives LPN ⇒ LWE with a concrete loss (`kε`), but to a non-standard error (small plus sparse). This note reaches standard Gaussian errors, but only asymptotically. The catalog should hold both, marked differently.

Next step: add the edges with their conditions, and flag them as asymptotic so that no estimator derives a concrete number from them. Mark the premise as decision LPN with polynomially many samples, which is how the Lean states it (`LPNHard` is `DecisionLPN`).

### epqai (cryptographic agility and hedged privacy for Ethereum against quantum and unforeseen cryptanalytic breaks)

This bears on the question of whether code-based and lattice-based assumptions can fail together. The implication goes one way only, from LPN to very noisy LWE, and only for ratios far below those in use. A break of a deployed LWE scheme says nothing about LPN through this result. See [000056](000056-decoding-to-lwe.md) for the same point with numbers.

## What we checked

- **The XOR trick.** For `j = 1` to 6 bits, by brute force, the integer polynomial `Σ_S (−2)^{|S|−1} Π_{i∈S} x_i` equals the XOR of the bits, and its top coefficient is `(−2)^{j−1}`. So a coefficient of `Q/2 = 2^{J−1}` needs `J = log Q` bits, as the note says. For `j = 2` this is the README's `a + b − 2ab`.
- **Statements against the README.** In [Statements.lean](../notes/000055-lpn-to-lwe/lean/LpnToLwe/Statements.lean), `FromLPNAlone` has the bound `2^{C√(log₂ n)}`, `WithOneWayFunction` has `∃ c > 0`, `n^c`, and `NearlySquareRoot` has `n^{1/2−ε}` plus the every-modulus form. All three match the README's table. `LPNHard` is defined as decision LPN at rate `k^-φ`, and `LWEHard` as decision LWE with a discrete Gaussian, in [Definitions.lean](../notes/000055-lpn-to-lwe/lean/LpnToLwe/Definitions.lean).
- **Distance from practice.** FrodoKEM-640 has `q/σ = 2^15/2.8 ≈ 11,700`, against `√640 ≈ 25`. It is far outside all three ranges.
- **Lean.** 104 files, no `sorry`, `admit` or `axiom`. Not built (no toolchain here).

## Open questions

- Does the Lean build, including the import from 000056?
- The note asks whether a power of `n` is possible from LPN alone. That is the edge a catalog would most like to have.
- The one-way function in Theorem 1.3 must not have linear-size circuits, as the note says. How plausible is the hypothesis?

## References

- Parent: [README](../notes/000055-lpn-to-lwe/README.md), [paper](../notes/000055-lpn-to-lwe/lpn-to-lwe.pdf), [tex/intro.tex](../notes/000055-lpn-to-lwe/tex/intro.tex), [lean/README.md](../notes/000055-lpn-to-lwe/lean/README.md).
- Companion: [000056 decoding to LWE](../notes/000056-decoding-to-lwe/README.md); our [000063](000063-lpn-lwe-reduction-toolkit.md) and [000056](000056-decoding-to-lwe.md) notes.
