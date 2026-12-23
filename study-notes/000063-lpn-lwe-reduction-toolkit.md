# 000063: A toolkit of reductions from LPN and LWE

Source: [notes/000063-lpn-lwe-reduction-toolkit](../notes/000063-lpn-lwe-reduction-toolkit/README.md), read at commit a9d52cd52

## What it claims

The note claims fifteen reductions from the *plain* problems to variants that schemes actually use, each with an explicit bound on the attacker's advantage and on the reduction's running time. The plain problem `Plain_R(n, m, χ)` has a uniform matrix, a uniform secret and errors from χ; LWE, LPN over a field and decoding at fixed weight are its named cases ([tex/model.tex](../notes/000063-lpn-lwe-reduction-toolkit/tex/model.tex)). A reduction is a set of straight-line oracle programs that call the attacker once (twice in one theorem). The note says the attacker may be quantum, because it only ever sees classical inputs. Nine rows are versions of published results; six are new.

The price list ([tex/intro.tex](../notes/000063-lpn-lwe-reduction-toolkit/tex/intro.tex), Table 1, with the numerical case that follows each theorem). The target has `n` unknowns; the source is described relative to it. Dagger = published result.

| Target (the change) | Source assumed | Bound | Numerical case in the paper |
|:-|:-|:-|:-|
| Secret drawn like the error† | `n + g` more samples | `ε/π_ρ(n,g)` | LWE(640, 1298, 2^15, Bin16) to 648 samples, `1.001ε` |
| `ℓ` secrets, one matrix† | same size | `ℓε` | LPN(2048, 4096, 1/16), 256 secrets, `256ε` |
| Parity-check form† (both ways) | same size | `1.001ε + ρ^-n` | Dec_F2(640, 1280, 132) |
| `k` exact equations on the secret leak† | `k` unknowns fewer | `ε` | LWE dim 640 to dim 704 with 64 equations |
| `k` linear equations on the error leak, over a field† | same size | `(#F)^k ε` | Dec_F2(16384, 32768, 160), 16 parities, `2^16 ε` |
| Binary secret† | far fewer unknowns, errors `√n` times narrower | `2nε` + hash term | 640 unknowns to a 6272-bit secret, errors 80 times wider, `2^14 ε` |
| Ternary secret of weight `h`, odd `q` | `min(n, 2h)` unknowns, errors in {0,1} | `ε` | LWE(1024, 2048, 12289) to weight 512, `1.001ε` |
| Small error plus sparse high bits | LWE with interval errors, **or** binary LPN | `ε` or `kε` | `q = 2^16`, `n = 2^15`, `k = 12`, `τ = 1/256` |
| Errors conditioned on an event of probability `1/K` | 2 unknowns fewer, two calls | `√(2Kε)` | `2√(ε + 2^-1022)` at `K = 2` |
| Simpler error sampler | `J` unknowns fewer | `L^m ε` + tail | σ = 3.2 cut at ±13: 18 unknowns, `1.14ε`; Bin21: 106 unknowns, `2.48ε` |
| Gadget trapdoor in `ℓ` columns† | `m - r` unknowns, errors like the trapdoor | `ℓε` | `ℓ = 24576`: `24601ε` |
| Same, half the key from a public string | same | `ℓε` | trapdoor part 8.67 MB to 4.34 MB, `5894ε` |
| Rows the key holder multiplies fast† | `L` decoding problems | `3.5 Σ (p_{i+1}-p_i) ε_i` | `n = 2^15`, 8 rounds |
| Matrix entries below `q^{1/ℓ}`† | `ℓ` times fewer unknowns | `ε` | dim 640 to a 0/1 matrix with 9600 columns |
| Two symmetric blocks | 4 unknowns fewer mod a 16-bit prime | `ε` | `n = 1024`, source 1020, `2^71` steps |

The parts our repos need, in the note's words:

- **Subtracting the tails** ([tex/idea.tex](../notes/000063-lpn-lwe-reduction-toolkit/tex/idea.tex), Theorem 6.5 in [tex/errors.tex](../notes/000063-lpn-lwe-reduction-toolkit/tex/errors.tex)). The note claims that a scheme may sample a simpler error `ψ'` than the assumed `ψ` if `ψ'` is a signed combination of shifts of `ψ` plus a remainder of mass `β`, with `Σ|μ| + β ≤ L`. The bound is `L^m (ε + 2Jν^{n-J+1}) + (L + β(θ-1))^m / θ^{J+1}`, paid for with `J` invented unknowns. The note says this works for distinguishing, allows a much larger change than Rényi-divergence arguments (which suit search), and loses no square root.
- **Chaining** ([tex/intro.tex](../notes/000063-lpn-lwe-reduction-toolkit/tex/intro.tex)). Rows chain when the target of one is the source of the next. The worked chain: LWE mod 2^16, 1024 unknowns, 2048 samples, σ = 3.2; cut errors (1042 unknowns, `1.14ε`); secret like the error (996 samples, `1.15ε`); eight secrets (`9.2ε`). Total `9.2ε + 2^-124` in `2^38` steps. The note warns that the leak rows assume a uniform secret and say nothing about short ones.
- **Either LWE or LPN** (Theorem 6.1). One error distribution `ψ'` (a small uniform part plus sparse bits above it) is hard if LWE with interval errors is hard (bound `ε`) or if binary LPN is hard (bound `kε`). The note says the scheme must tolerate both kinds of error.
- **What it does not do** ([tex/idea.tex](../notes/000063-lpn-lwe-reduction-toolkit/tex/idea.tex), [tex/limit.tex](../notes/000063-lpn-lwe-reduction-toolkit/tex/limit.tex)). None of the fifteen produces a ring, module or quasi-cyclic matrix. Theorem 9.1 bounds one natural kind of reduction to a small family of codes (sparse linear maps of the labels, one call). The note says this limits a proof technique and does not show ring problems easier.
- **Formal status** ([lean/README.md](../notes/000063-lpn-lwe-reduction-toolkit/lean/README.md)). Every theorem, lemma and numerical case is claimed proved in Lean 4.34.1 with Mathlib, with only the three standard axioms, including step counts that the paper only lists. Not formal: sizes in bytes, attack costs, the `2dδ` term for inexact samplers, and what Theorem 9.1 means for reductions. Programs are non-uniform (free tables), and the model is tested against circuits and a word RAM.

## Where we use it

### hardness (catalog of hardness assumptions and reductions, with attack-cost estimators and Lean games)

This is the main consumer. Each row is a candidate edge from a plain problem to a variant. All are classical reductions, valid against quantum attackers under the note's argument, with concrete bounds and Lean proofs in the parent.

Row 1, the normal form, is the most standard of these, and the toolkit's version is broader than the usual one (any local ring, a choice among `n + g` rows, a step count). Row 8 is a concrete edge from LPN to LWE.

What it gives:
- Fourteen candidate edges, each with a parameter regime and a loss that can be written down exactly. Each has a numerical case whose *source* the estimators can cost, so the catalog can say "the target inherits the source's cost minus the loss".
- A rule for composing edges, with the incompatibilities spelled out.
- A barrier (Theorem 9.1) on reductions from plain to structured codes, useful context for ring and module assumptions.

Next steps:
1. Add rows 8 (LPN or LWE to one problem), 10 (cheaper sampler) and 4 (exact leakage) first. They are the ones schemes need most often.
2. Cost the eight sources of row 13 with a decoding cost estimator. The note sizes them only by Prange (2^156 to 2^161 guesses, which we reproduced below); better decoders will give lower numbers.
3. Before importing Lean: the parent pins Lean 4.34.1 and its own `shared` library, and its distributions are a type `Law` with an equivalence to Mathlib's `PMF` (`Law.equivPMF`). Citing the parent's theorem names as external results is cheaper than porting.

### kem-agi-4-privacy (KEM agility for privacy protocols; Lean specs of ten KEMs, VCVio proofs)

What the repo does now. [spec/vcvio/Privacy/FrodoLWE.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/Privacy/FrodoLWE.lean) proves salted FrodoKEM's IND-CCA and ANO-CCA in the classical random oracle model from two decision-LWE terms: LWE₁ with `n` samples and `nbar` secrets, and LWE₂ with `n + nbar` samples and `mbar` secrets. In both, "the secrets and errors are drawn from `χ`", the specification's table sampler. The file states that LWE's hardness is not proved. So the repo's assumption is decision LWE in normal form, with eight secrets per matrix and the table errors. That is three changes away from plain LWE.

What the toolkit gives. Exactly those three steps: a cheaper sampler (row 10), a secret drawn like the error (row 1) and eight secrets (row 2, factor 8). The note's own chain has this shape. Its normal-form numerical case, LWE(640, 1298, 2^15) to 648 samples, is FrodoKEM-640's LWE₂ shape (`n = 640`, `n + nbar = 648`, `q = 2^15`), only with Bin16 errors.

Our computation (not in the note). We applied row 10 to FrodoKEM's tables ([spec/kem/KemSpec/Frodo.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/KemSpec/Frodo.lean), `T640`, `T976`, `T1344`), with `μ(0) = 1` and the rounded continuous Gaussian of the FrodoKEM specification's σ as `ψ`. The tables' own standard deviations (2.815, 2.318, 1.429) equal `√(σ² + 1/12)` to three decimals, which is the rounded Gaussian's, so this is the right σ. Then `L - 1 = β` is twice the statistical distance. We took `m = 2n + 18` samples, the plain instance behind one secret column of LWE₂ in normal form (`n + g + n + nbar`, `g = 10`).

| | σ | distance to rounded Gaussian | `L^m` | `J` for a 2^-128 tail |
|:-|:-:|:-:|:-:|:-:|
| FrodoKEM-640 | 2.8 | 4.4e-5 | 1.12 | 20 |
| FrodoKEM-976 | 2.3 | 3.9e-5 | 1.17 | 22 |
| FrodoKEM-1344 | 1.4 | 2.9e-5 | 1.17 | 22 |

So, if the arithmetic holds, each LWE term for FrodoKEM-640 follows from plain LWE in dimension 620 with rounded-Gaussian errors, with bound about `8 × 1.001 × 1.12 ε ≈ 9ε` plus about `2^-125`. Against the *discrete* Gaussian of the same σ the tables are much further away (distance 2.6e-3 to 1.0e-2), and `μ(0) = 1` then loses 10 to 81 bits. The comparison has to be with the rounded Gaussian, which the distances suggest is what the tables approximate.

Next step: add a lemma that bounds LWE₁ and LWE₂ by the plain problem, taking the toolkit's three theorems as hypotheses (the libraries differ). Then discharge the sampler condition for the three tables with exact rationals; our scratch script used floats. The toolkit gives nothing for ML-KEM or X-Wing, since none of its reductions yields a module matrix.

### epqai (cryptographic agility and hedged privacy for Ethereum against quantum and unforeseen cryptanalytic breaks)

Row 8 bears on epqai's question of hedging one ciphertext across a lattice and a code assumption. It gives a single noisy-equation instance that is pseudorandom if *either* LWE or LPN is hard. There is no second KEM and no combiner. Its limits are clear in the note: no encryption scheme is given; the sparse part makes some errors nearly as large as `q`, so decryption must survive them; and the numerical case needs `n = 2^15`. Next step: check whether any LWE-style encryption with a very sparse secret can decrypt `ψ'` errors at a useful size. The barrier of Section 9 bears on whether plain and structured lattices should be hedged as separate risks: none of these reductions carries plain-LWE evidence to ring or module schemes.

### tsign (threshold signing and signature aggregation for Ethereum, classical and post-quantum)

Weak relevance. Rows 11 and 12 bear on lattice threshold designs that use a gadget trapdoor: the half key halves the trapdoor-dependent public key. But the note says neither theorem covers randomized preimage sampling, which a signature needs. The leakage rows cover exact linear hints. Threshold lattice signatures usually leak noisy hints, which the note only cites (Kim–Lee–Seo–Song, Zhang–Esgin–Steinfeld).

## What we checked

All scripts ran with Python 3.13 standard library in a scratch directory; none is committed.

- **Row 10, numerical case.** The weight `(20/21)^{x²}` on [−46, 46] has σ = 3.2012. Mass beyond ±13 is 1 in 43,589 (note: "about one in 44,000"). The chance that one of 2048 draws lands there is 4.590% (note: 4.6%; the Lean statement's window 0.046 ± 0.0005 holds). The mass outside [−46, 46] is 2^-157.5 (note: below 2^-157). With `μ(0) = 1 + 2^-15`: `β = 3.05e-5`, `L^2048 = 1.133 ≤ 1.14`. Optimizing θ, the least `J` with a tail term ≤ 2^-128 is 18 (2^-129.3; `J = 17` gives 2^-121.1). For Bin21 with the note's `μ(0) = 0.816947`, `μ(±1) = 0.086686`: `β = 0.0101` (note: 0.01), `L^2048 = 2.474 ≤ 2.48`, and the least `J` is 106 (`J = 105` gives 2^-127.9). All hold.
- **Sizes.** FrodoKEM-976 public key 16 + 16·976·8/8 = 15,632 B; ML-KEM-768 1,184 B (note: 16 kB versus about 1 kB). Half key: 736 × 5888 entries of 2 bytes = 8.667 MB, upper triangle 4.339 MB. Symmetric blocks: systematic form 1,056,720 entries against 1,057,792. Normal form: `1/π_2(640, 10) = 1.00098`. Binary secret: σ 2.83 to 224 (ratio 79.2), `log2(2n/π) = 13.6`, leftover-hash term 2^-149, `g = 10`, Micciancio's requirement 640 × 15 = 9600 bits. Theorem 9.1: at source dimension 674 the bound is 2^-16384, at 673 it is 2^0. Row 8: 1 − (255/256)^12 = 4.59% of labels have a sparse part (note: 4.6%).
- **Row 13.** `T = 27,824,128`; key entries 2^25.8 (≤ 2^26); a product costs 3704.5·n steps (≤ 3720·n); coefficients `448·2^i`. Prange guesses for the eight sources, C(p+n, p)/C(p+n−t, p): 2^156.4 to 2^160.9 (note: 2^156 to 2^161).
- **Counts.** Table 1 has 15 rows and 9 daggers. `lean/project.json` lists a theorem for each of the 15. The 98 Lean files contain no `sorry`, `admit` or `axiom`.
- **FrodoKEM tables.** The computation in the kem-agi-4-privacy section above. It is ours, uses only `μ(0)`, and is not checked in Lean.

Not checked: we did not build the Lean (no toolchain here, and it needs Mathlib).

## Open questions

- Does the Lean build, and does `#print axioms` agree with the README? A full build is needed.
- The note says the attacker may be quantum because it is run on classical inputs. Row 9 runs it twice and uses that the two runs are independent given the instance. With quantum advice that needs two copies of the advice. Is this covered?
- For FrodoKEM: would shifts `μ(±1)` lower `J` further? Should estimators model the source as a rounded Gaussian or as a discrete one? The answer moves the loss from 0.2 bits to tens of bits.
- Row 8: is there any encryption scheme that decrypts `ψ'` errors?
- Row 6 makes the secret ten times longer than the source's. The note says it would most like to see this price come down.
- How should a catalog record a barrier like Theorem 9.1, which rules out one proof shape and not a reduction?

## References

- Parent: [README](../notes/000063-lpn-lwe-reduction-toolkit/README.md), [paper](../notes/000063-lpn-lwe-reduction-toolkit/lpn-lwe-reduction-toolkit.pdf), [tex/](../notes/000063-lpn-lwe-reduction-toolkit/tex), [lean/README.md](../notes/000063-lpn-lwe-reduction-toolkit/lean/README.md), [Lean statements](../notes/000063-lpn-lwe-reduction-toolkit/lean/Toolkit/Statements).
- Related parent notes: [000062 LWR from LWE](../notes/000062-lwr-from-lwe/README.md), [000055 LPN to LWE](../notes/000055-lpn-to-lwe/README.md).
- kem-agi-4-privacy: [FrodoLWE.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/Privacy/FrodoLWE.lean), [Frodo.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/KemSpec/Frodo.lean).
- Cited by the note: Temme, Bravyi, Gambetta, probabilistic error cancellation, [arXiv:1612.02058](https://arxiv.org/abs/1612.02058); Geier and Vasudevan, [arXiv:2612.04023](https://arxiv.org/abs/2612.04023).
