# 000056: Hard decoding implies high-noise LWE

Source: [notes/000056-decoding-to-lwe](../notes/000056-decoding-to-lwe/README.md), read at commit a9d52cd52

## What it claims

The note reduces decoding random binary codes to LWE ([tex/intro.tex](../notes/000056-decoding-to-lwe/tex/intro.tex), [tex/statements.tex](../notes/000056-decoding-to-lwe/tex/statements.tex)).

**Theorem 1.1.** Suppose decoding `⌈√N⌉` errors in a random binary code of length `N` and rate 1/2 is `2^{c√N}`-hard for some `c > 0`. That is, circuits of that size succeed with probability at most `2^{-c√N}`. Then decision LWE in dimension `n`, with uniform matrix and secret, Gaussian width `s`, any modulus `q ≤ 2^{poly n}` and any polynomial number of samples, is hard for polynomial-size classical circuits whenever `q/s ≤ n^{1/2−ε}` and `s ≥ n^ε`. For `q` a power of two, `s ≥ 1` is enough.

**The general form** (Theorem 6.4). The "decoding assumption" is either Polylog-Decoding (`t = ⌈log^κ N⌉` errors are `2^{t^α}`-hard) or Exp-Decoding together with All-Weights (decoding `N^δ` errors is polynomially hard for every δ). It implies:
- sparse subset sum modulo a power of two (regular syndrome decoding, mod `Q`);
- LWE as above, and LWE with a regular secret plus some error-free samples;
- LWR, rounding to a power of two `p ≤ n^{1/2−ε}` (with a condition on `q/p`), or from a power of two `q ≤ n^{1/2−ε}` with `q/p → ∞`;
- approximate shortest vectors within `N^{1/2−ε}` in random lattices, and a worst-case version (Corollary 12.2);
- a public-key scheme with very sparse secrets (Theorem 12.4).

The companion [000057](../notes/000057-one-hard-code-suffices/README.md) supplies Exp-Decoding ⇒ All-Weights, by a classical argument.

**Quantum.** The reductions call the attacker as a black box on classical inputs, so the note says they carry over to quantum attackers, with classical or quantum advice (the proposition of its quantum section). Theorem 1.1 itself is classical, because the step from 000057 is. A quantum version needs All-Weights assumed alongside Exp-Decoding, or the Polylog-Decoding route. The note says Bernstein's Grover-over-Prange attack forces `c ≤ 1/3` for a quantum Exp-Decoding.

**How.** LWYY's lift of LPN to Z_Q leaves rare errors as large as `Q/2`. Put one new unknown on every line of a grid of equations; then one large error has a second explanation as about `Q²` errors of size 1. Hiding the lines needs sparse subset sum, which is proved from decoding by garbling a small program. That step is why the hypothesis is exponential and the conclusion only polynomial.

**Regime.** The ratio stops below `√n`, where standard lattice encryption starts. The note says the proof needs `n` well beyond `2^{10^8}`, and `log n > 2^{10^12}` once the companion's step is included. In its words, the result "does not affect deployed schemes of either kind".

**Formal status.** All results are claimed proved end to end in Lean, for classical and quantum attackers, importing one fact from 000057 ([lean/README.md](../notes/000056-decoding-to-lwe/lean/README.md)). The README lists where the Lean argues differently from the printed lemmas.

## Where we use it

### hardness (catalog of hardness assumptions and reductions, with attack-cost estimators and Lean games)

This note gives several candidate edges from codes to lattices, all asymptotic and all with an exponential-to-polynomial loss:
- Search decoding, rate 1/2, `√N` errors, `2^{c√N}`-hard ⇒ decision LWE with `q/s ≤ n^{1/2−ε}`. Classical. Lean (with 000057).
- The same conclusions, also against quantum attackers, from Polylog-Decoding, or from Exp-Decoding plus All-Weights. Lean.
- Decoding ⇒ LWR, ⇒ sparse subset sum mod `Q`, and ⇒ approximate SVP in random lattices.

The hypothesis is a statement that the estimators can test. "Prange's exponent is right up to a constant factor" means that, for sublinear weight, every known decoder should have cost `2^{t(1+o(1))}` at rate 1/2. The note cites Canto Torres and Sendrier for this.

Next step: add the edges, flagged as asymptotic. Then run a decoding cost estimator at rate 1/2 with `t = √N` for growing `N`. Record how log₂(cost)/`t` behaves; the hypothesis needs it bounded below by a constant.

### epqai (cryptographic agility and hedged privacy for Ethereum against quantum and unforeseen cryptanalytic breaks)

This bears on the question of whether lattice and code assumptions should be counted as independent when hedging. The note gives the first proved link, in one direction: an efficient attack on very noisy LWE would beat Prange's exponent on random codes. But the link stops below ratio `√n`. Deployed lattice KEMs sit far above that (FrodoKEM-640: about 11,700 against 25; see below). So a break of FrodoKEM or ML-KEM would not, through this note, touch code-based KEMs, and pairing a lattice KEM with a code-based one remains a hedge as far as known reductions go. The open problem the note poses would change that: from a plausible decoding assumption, prove LWE at ratio `n^{1/4}` subexponentially hard, or `2^128`-hard below dimension `2^20`.

## What we checked

- **Figure 1.** On a 5 × 5 grid with an error of 3 at the centre, we subtracted 1 along its row, column and rising diagonal. The centre becomes exact, exactly 12 equations have error −1, and no error exceeds 1 in size. This matches the figure's caption.
- **Prange at `t = √N`, rate 1/2.** The success probability C(N−t, N/2)/C(N, N/2) is 2^-32.7, 2^-128.7 and 2^-512.7 for `N` = 2^10, 2^14 and 2^18 (`t` = 32, 128, 512). So it is close to `2^-t`, as the note uses.
- **Quantum bound.** With `S = 2^{ct}` Grover iterations, success `S² 2^{-t}` stays below `2^{-ct}` only if `3c ≤ 1`. That is the note's `c ≤ 1/3`.
- **Distance from practice.** FrodoKEM-640: `q/σ = 2^15/2.8 ≈ 11,703`, and `√640 ≈ 25.3`. The note says "more than 10^4" and 25.
- **Lean.** [Statements.lean](../notes/000056-decoding-to-lwe/lean/DecodingToLWE/Statements.lean) has `HardDecodingImpliesLWE`, `FewErrorsImplyLWE`, `MainTheorem` (over all attacker classes) and `ExpDecodingSuffices` (classical only), as the README says. 154 files, no `sorry`, `admit` or `axiom`. Not built.

## Open questions

- Does the Lean build together with the 000057 project it imports?
- Is the quantum Exp-Decoding hypothesis with `c ≤ 1/3` consistent with the best known quantum decoders?
- Can the dimension requirement come down to anything a catalog could quote as concrete?

## References

- Parent: [README](../notes/000056-decoding-to-lwe/README.md), [paper](../notes/000056-decoding-to-lwe/decoding-to-lwe.pdf), [tex/statements.tex](../notes/000056-decoding-to-lwe/tex/statements.tex), [tex/context.tex](../notes/000056-decoding-to-lwe/tex/context.tex), [tex/quantum.tex](../notes/000056-decoding-to-lwe/tex/quantum.tex), [lean/README.md](../notes/000056-decoding-to-lwe/lean/README.md).
- Companions: [000057 one hard code suffices](../notes/000057-one-hard-code-suffices/README.md), [000055 LPN to LWE](../notes/000055-lpn-to-lwe/README.md); our [000055](000055-lpn-to-lwe.md) and [000062](000062-lwr-from-lwe.md) notes.
