# 000058: MinRank implies LPN

Source: [notes/000058-minrank-to-lpn](../notes/000058-minrank-to-lpn/README.md), read at commit a9d52cd52

## What it claims

The note reduces MinRank to LPN ([tex/intro.tex](../notes/000058-minrank-to-lpn/tex/intro.tex), [tex/statement.tex](../notes/000058-minrank-to-lpn/tex/statement.tex)). MinRank at the point `(x, y)` has `⌈n^x⌉` uniform `n × n` binary matrices as public vectors, and noise `LR` of rank `⌈n^y⌉`.

**Theorem 1.1.** Suppose MinRank is hard (a) at one point with `x < 1` and `x + 2y < 2`, or (b) at every point with `x + 2y > 2`. Then binary decision LPN is hard at every constant noise rate in (0, 1/2), with any polynomial number of equations. "Hard" is against polynomial-size circuits.

- Example point: `(3/4, 1/2)`, that is `n^{3/4}` unknowns and rank `√n`. The note cites estimates of at least `exp(n^{1/4})` for the known attacks there. Linearization solves MinRank when `x + y < 1`.
- The same holds for quantum circuits on both sides, and for quasi-polynomial or subexponential hardness (Corollary 8.2). It extends to LPN over `F_{2^f}` with `f ≤ poly(k)`, and to learning subspaces with noise (Corollary 8.3).
- The loss: from hardness `S` for the MinRank-derived primitives to `S^{1/4}/k^{C_0}` for LPN (Theorem 8.1). It is polynomial but with no usable constants.
- A chain with [000053](../notes/000053-pke-from-lpn-beyond-alekhnovich/README.md): LPN at rate `k^-δ` ⇒ MinRank for `x + 2y > 2` ⇒ LPN at constant rate.

**How.** Rank-`r` noise is a sum of many products of two bits. Winograd's identity `ab + cd = (a + d)(b + c) + ac + bd` merges two products into one, and the cross terms become row and column unknowns. More factors come from substituting MinRank instances for factors. Cross terms of later generations are "encrypted" with fresh noisy systems. The proof is a race: a product of `g` factors is 1 with probability `2^-g`, while the number of products left over is polynomial in `g`.

**Limits the note states.** The noise rate is constant, so the result says nothing about the rates near `1/√k` that Alekhnovich-style encryption uses. A single point suffices only with fewer than `n` unknowns, while signatures use about `(n − r)²` and the DGNR encryption scheme about `n²/2`. The CMV25 scheme's points with `x < 1` are in range, but its suggested parameters, on the line `x = 1`, are just outside. For a 1% rate the constants give 127 factors and more than 6 × 10^10 generations, so `k > 2^{2^{10^11}}`.

**Formal status.** Theorem 1.1, Theorem 8.1 and Corollaries 8.2 and 8.3 are claimed proved in Lean, with other constants, for classical and quantum circuits ([lean/README.md](../notes/000058-minrank-to-lpn/lean/README.md)). The README says Lean confirms the polynomial count of leftover products. It does *not* confirm the constants of Section 8.2 or the noise-rate formula of Section 5, which the sizes above rest on.

## Where we use it

### hardness (catalog of hardness assumptions and reductions, with attack-cost estimators and Lean games)

- Candidate edge: MinRank at a point with `x < 1`, `x + 2y < 2` (or at all points with `x + 2y > 2`) ⇒ binary decision LPN at every constant rate, with any polynomial number of samples. Classical, also quantum. Polynomial loss with no concrete constants. Lean.
- Further targets from the same edge: LPN over `F_{2^f}`, and learning subspaces with noise.
- With 000053, MinRank in this regime sits between two forms of LPN.

The regime matters for how the edge is labelled. MinRank is usually studied at the sizes of multivariate and rank-metric schemes, and the note itself says the theorem does not cover the signature regime, with about `n²` unknowns. The edge should carry the point condition explicitly, or it will be read as a statement about MinRank in general.

Next step: add the edge with the conditions `x < 1`, `x + 2y < 2`, constant rate, asymptotic only. Then cost the point `(3/4, 1/2)` with a MinRank attack estimator for a few values of `n`, to see how hard the hypothesis is at sizes one can write down. The note cites only a published table for this.

### epqai (cryptographic agility and hedged privacy for Ethereum against quantum and unforeseen cryptanalytic breaks)

This bears on the question of whether MinRank can serve as a fallback if LPN breaks. The note's answer, asymptotically: a polynomial-time attack on LPN at any constant rate would break MinRank with few unknowns. So in that regime the two are not independent hedges. The link does not reach the MinRank regime of signature schemes, or LPN at the low rates that public-key encryption uses. A hedge built on those is untouched by this note.

## What we checked

- **Winograd's identity.** We checked `ab + cd = (a + d)(b + c) + ac + bd` over F2 for all 16 inputs. Rank-2 noise `ab + cd` is 1 with probability 3/8 and the merged product with 1/4, as the README says.
- **The 127 factors.** We first computed the least `g ≥ 3` with `2^49 C₂^6 g^4 ln g ≤ π 2^g` with `π = 0.01`, which gave 128. The note's LPN parameter `π` is the probability that a label is *replaced*, so binary noise rate = `π/2` ([tex/conventions.tex](../notes/000058-minrank-to-lpn/tex/conventions.tex)). A 1% rate means `π = 0.02`. With `C₂ = 41(b + 1) = 123` (`k²` equations), that gives `g = 127`. This matches the note and the Lean `factors_for_one_percent`, which states `IsLeast … 127` with 0.02. Then `G = 2^15 · 123² · 127 ≈ 6.30 × 10^10`, and `log₂(g^G) ≈ 4.4 × 10^11 > 10^11`. This is consistent with `k > 2^{2^{10^11}}`.
- **The example point.** For `(3/4, 1/2)`: `x < 1`, `x + 2y = 7/4 < 2`, and `x + y = 5/4 > 1`, so linearization does not apply.
- **Lean.** [Statements.lean](../notes/000058-minrank-to-lpn/lean/MinRankToLPN/Statements.lean) has `MinRankImpliesLPN`, `MinRankImpliesFieldLPN`, `AnAttackOnLPNBreaksMinRank` and `MinRankLiesBetween`, as the README lists. 84 files, no `sorry`, `admit` or `axiom`. Not built.

## Open questions

- The figures (127 factors, the size of `k`) rest on constants that the Lean does not confirm. Are they right?
- The note asks whether either arrow of the chain can be reversed, for example whether MinRank for `x + 2y > 2` gives LPN at rate `k^-δ`. That would make MinRank a real fallback for encryption-grade LPN.
- Does the Lean build together with the imported 000068 and 000053 projects?

## References

- Parent: [README](../notes/000058-minrank-to-lpn/README.md), [paper](../notes/000058-minrank-to-lpn/minrank-to-lpn.pdf), [tex/statement.tex](../notes/000058-minrank-to-lpn/tex/statement.tex), [tex/limits.tex](../notes/000058-minrank-to-lpn/tex/limits.tex), [lean/README.md](../notes/000058-minrank-to-lpn/lean/README.md), [Sanity.lean](../notes/000058-minrank-to-lpn/lean/MinRankToLPN/Sanity.lean).
- Companions: [000068 encryption from plain MinRank](../notes/000068-pke-from-plain-minrank/README.md), [000053 PKE from LPN beyond Alekhnovich](../notes/000053-pke-from-lpn-beyond-alekhnovich/README.md).
