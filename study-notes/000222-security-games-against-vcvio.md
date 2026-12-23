# 000222: Security games against VCVio

Source: [notes/000222-security-games-against-vcvio](../notes/000222-security-games-against-vcvio/README.md), read at commit a9d52cd52

## What it claims

The parent's notes state their security theorems in models of oracle programs that they define themselves. This note claims that these models agree with one another and with [VCVio](https://github.com/Verified-zkEVM/VCVio), and that the standard games in them are VCVio's experiments. It states those standard games once, in its *layer*, over note 000005's programs ([README](../notes/000222-security-games-against-vcvio/README.md)). The parts we need:

- **Pins.** The note uses Lean 4.34.1, VCVio at `98dc108` (the comment says v4.34.0) and Mathlib `d13f23b` ([lakefile.toml](../notes/000222-security-games-against-vcvio/lakefile.toml), [lake-manifest.json](../notes/000222-security-games-against-vcvio/lake-manifest.json)). VCVio "is compiled unchanged, with Lean 4.34.1 and its Mathlib" ([REQUIREMENTS.md](../notes/000222-security-games-against-vcvio/REQUIREMENTS.md)). The build also pulls in the Lean folders of notes 000001, 000005 to 000010, 000014 and 000015 ([worlds.toml](../notes/000222-security-games-against-vcvio/worlds.toml)).
- **The KEM game.** [Games/Layer/Kem.lean](../notes/000222-security-games-against-vcvio/Games/Layer/Kem.lean) defines a KEM whose `decaps` returns `Option K`. It also defines `Kem.cca`, the two-phase game in which the adversary guesses a hidden bit. In that game the decapsulation oracle answers `none` on the challenge ciphertext. `Kem.cca_bias` says that with an empty first phase, the bias of the guess equals the distance between the real and random worlds.
- **Equality with VCVio.** [Games/VCVio/Kem.lean](../notes/000222-security-games-against-vcvio/Games/VCVio/Kem.lean) proves `cca_eq`. It covers every `KEMScheme` over `OracleComp (unifSpec + hs R)`, every stateful oracle `impl` with start state `s`, every adversary and either bit. For all of these, `X.IND_CCA_Game (stateful impl s) A {b}` equals the layer's `Kem.cca` run with `impl`'s laws. [SOUNDNESS.md](../notes/000222-security-games-against-vcvio/SOUNDNESS.md) lists this as "IND-CCA of a KEM under any stateful oracle", proved.
- **Runtimes.** `stateful impl s` is VCVio's `withStateOracle` runtime ([Games/VCVio/Layer.lean](../notes/000222-security-games-against-vcvio/Games/VCVio/Layer.lean)). `runs_rom` shows that, run against `(hs R).randomOracle` from the empty cache, it is the layer's `rom`.
- **Other games proved equal to VCVio's:**
  - PRF, real and ideal (`prfReal_eq`, `prfIdeal_eq`);
  - hard relation and collision resistance (`collision_eq`);
  - LWE, SIS and SelfTargetMSIS;
  - EUF-CMA and SUF-CMA;
  - IND-CCA and one-time IND-CPA of public-key encryption under the random oracle.
- **General lemmas.**
  - Coins do not help an adversary bounded only in queries.
  - A PRF under many keys loses a factor of the number of keys.
  - A lazily sampled oracle on a finite domain equals a function drawn at the start.
- **Limits.**
  - At the pinned release VCVio has no ideal cipher, threshold game, indifferentiability game or quantum adversary.
  - Budgets count queries, not time.
  - The note trusts VCVio's experiments ("Not shown is that VCVio's experiments are the right ones").
  - None of the notes it relates is a KEM note. Note 000001's KEM game has an empty first phase. The game of its machine part (`advKem`: many keys, many challenges) is compared only by reading.

## Where we use it

### kem-agi-4-privacy

kem-agi's [spec/vcvio](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/README.md) states each suite's IND-CCA and ANO-CCA in VCVio's `KEMScheme.IND_CCA_Game` and in the key-revealing `KEMScheme.ANO_CCA_Game`. These games run inside a model, `SecModel` ([Suite.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/Privacy/Suite.lean)), which is one of two:

- the standard model: `ProbCompRuntime.probComp`, with the scheme over `ProbComp`;
- the random oracle model: `ProbCompRuntime.rom`, with the scheme over `unifSpec + (D →ₒ R)` ([AnoROM.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/Privacy/AnoROM.lean)).

The X-Wing IND-CCA and ANO-CCA bounds and the unlinkability theorems are proved in these models.

**Pins compared.**

| | 000222 | kem-agi `spec/vcvio` |
|---|---|---|
| Lean | 4.34.1 | 4.36.0 |
| VCVio | `github.com/Verified-zkEVM/VCVio` at `98dc108` (tag v4.34.0) | `github.com/Verified-zkEVM/VCV-io` at `0ac1b41` |
| Mathlib | `d13f23b` | `fc4f59e` (v4.36.0, through VCVio) |
| Also in the manifest | PolyFun, cslib, Cli, … | the same kinds, plus QuantumFoundations |

The two URLs name one repository. `98dc108` comes 387 commits before `0ac1b41`, which lies past the v4.36.0 tag (see check 2).

**How each side states the game.** At both pins the experiment has the same steps:

1. generate a key pair;
2. run the pre-challenge phase with a decapsulation oracle;
3. draw a uniform bit;
4. encapsulate;
5. draw a uniform key;
6. run the post-challenge phase with the oracle refusing c*;
7. output `b == b'`.

000222's `Kem.cca` follows these steps one for one, and `cca_eq` proves the two games equal. VCVio changed some things between the pins:

- At v4.34.0, `IND_CCA_Game` returns a `MeasureTheory.Measure Bool` and the advantage is real.
- At kem-agi's pin it returns the program (`OracleComp spec Bool`), and the advantage is `(runtime.evalDist game).boolBias` in `ℝ≥0∞`.
- `CorrectExp` became `correctnessExperiment`.
- `KeyEncapMech/ANO.lean`, the source of kem-agi's ANO-CCA game, does not exist at v4.34.0.
- `ProbCompRuntime.rom` does not exist at v4.34.0. At `0ac1b41` it is defined as `withStateOracle hashSpec.randomOracle cache`, the same constructor that 000222's `stateful` uses.
- In collision resistance, kem-agi's code unfolds `crExperiment` where 000222 uses `crExp`.

**What it gives kem-agi:**

1. *A check on a game kem-agi trusts.* kem-agi's IND-CCA bounds mean what they should only if VCVio's `IND_CCA_Game` is the textbook game. `cca_eq` equates that game with one written independently of VCVio, under any stateful oracle, and so in content under kem-agi's random oracle runtime. The experiment's steps did not change between the pins, so we can carry the result over by reading, but not by proof. ANO-CCA gets no such check: 000222 has no anonymity game, and VCVio's is newer than 000222's pin.
2. *Reading kem-agi's theorems in the parent's model.* Ported to `0ac1b41`, `cca_eq` would turn kem-agi's random-oracle IND-CCA bound for X-Wing into a bound on the layer's `Kem.cca` with a lazily sampled oracle. Three gaps remain:
   - kem-agi's standard-model suites run over `ProbComp`, not `unifSpec + hs R`, so they need an empty hash oracle or a variant of `cca_eq`;
   - ANO-CCA has no counterpart in the layer;
   - neither do the unlinkability games.
3. *The other direction.* None of the notes 000222 relates proves a KEM bound that kem-agi could cite. So nothing in the parent's models transfers to kem-agi's suites today.
4. *A PRF gap.* kem-agi's channel unlinkability uses a PRF advantage of its own, `prfAdvantage` in [UnlinkabilityChannel.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/Privacy/UnlinkabilityChannel.lean). Its docstring says it "is VCVio's `PRFScheme.prfAdvantage`", but `spec/vcvio` never uses `PRFScheme`, so no theorem states this. 000222's `prfReal_eq` and `prfIdeal_eq` show how to prove it.
5. *Conflicts.* The definitions do not conflict. Both sides use classical random oracles and adversaries over `unifSpec`. The practical problems are these:
   - The toolchains, VCVio pins and URL spellings differ, so 000222 cannot be imported into kem-agi as it stands.
   - 000222's "no quantum adversary" limit holds for v4.34.0 only. At `0ac1b41`, VCVio has a `VCVio/Quantum` tree. We did not read it.

**Next steps.** The small one is to prove `prfAdvantage F B` equal to VCVio's `PRFScheme.prfAdvantage`, following 000222's `prfReal_eq` and `prfIdeal_eq`. The larger one is to port the KEM part of 000222 to `0ac1b41` as a check file in `spec/vcvio`, and then prove `ProbCompRuntime.rom (D →ₒ R)` equal to `stateful (D →ₒ R).randomOracle ∅`. That part is `Layer/Kem` and `VCVio/Kem` with their imports, about 1,150 lines from notes 000222, 000005 and 000006.

### hardness

The private repo hardness catalogs hardness assumptions and reductions, with attack-cost estimators and Lean games. 000222 shows how a game written outside VCVio is proved equal to VCVio's experiment: `lwe_eq`, `collision_eq` and `hardRelation_eq` are the cases. That bears on one question: can hardness's Lean games be read as VCVio's experiments, so that a VCVio proof like kem-agi's could cite them? Next step: write such an equality for a first game, in 000222's form.

## What we checked

1. **Pins.** We read `lean-toolchain`, `lakefile.toml` and `lake-manifest.json` in the note, and `lean-toolchain`, `lakefile.lean` and `lake-manifest.json` in kem-agi's `spec/vcvio`. The values are in the table above.
2. **VCVio history.** We ran `git ls-remote` on both URLs; they give the same HEAD. The tag v4.34.0 peels to `98dc108`. We then made a blobless clone of VCVio into a scratch directory.
   - `git merge-base --is-ancestor` says `98dc108` (committed 2026-09-17) is an ancestor of `0ac1b41` (2026-11-30).
   - `git rev-list --count` gives 387 commits between them.
   - `0ac1b41` is not a tag. The v4.36.0 tag (`8781bec`) is its ancestor.
3. **VCVio at the two pins.** We ran `git diff 98dc108 0ac1b41 -- VCVio/CryptoFoundations/KeyEncapMech.lean`. It shows the changes listed above, and the IND-CCA experiment's steps are unchanged. With `git ls-tree` and `git show` we found:
   - `KeyEncapMech/ANO.lean` is absent at `98dc108` and present at `0ac1b41`;
   - `ProbCompRuntime.rom` is absent from `RandomOracle/Simulation.lean` at `98dc108`, and at `0ac1b41` it is the definition quoted above;
   - no path contains "quantum" at `98dc108`, against 106 at `0ac1b41`, under `VCVio/Quantum`, tests and docs.
4. **The parent's quick check.** We ran `./check.sh quick` in the note's folder with `TMPDIR` in scratch. It printed `PASS records 3`. So the stored full-check record was made from the present files: in that record, build, basis, audit, lock, replay (7,424 modules) and the two other kernels (864 theorems) all passed. That is the parent's run. We did not run Lean.
5. **`cca_eq` by reading.** We read its statement against VCVio's `IND_CCA_postChallengeImpl` at both pins. In both, the oracle refuses the challenge with `none` and passes other queries to `decaps`, as `Kem.opener` does.
6. **Size of a port.** With `wc -l` we counted 1,146 lines: the eight files of the note's chain, plus `References/Oracle.lean` and `Sylvanite/Spec/Oracle.lean` from note 000005 and `Faest/Spec/Prob.lean` from note 000006.

## Open questions

- Is 000222's `stateful (D →ₒ R).randomOracle ∅` equal, as a structure, to `ProbCompRuntime.rom (D →ₒ R)` at `0ac1b41`? Their lift components may differ. This needs a build.
- Does VCVio's `boolBias` measure |P − 1/2| or the full distance between the two worlds? If the first, a bound read through `Kem.cca_bias` is off by a factor of 2. We did not check.
- Does the proof of `cca_eq` survive VCVio's later changes, such as `spec.passthrough` replacing `HasQuery.toQueryImpl`? This needs a build.
- If the parent moves to a newer VCVio, will 000222 gain an anonymity game? kem-agi's suites need one.
- All of kem-agi's random-oracle results use a classical oracle. Does the quantum tree at `0ac1b41` change what kem-agi could state?

## References

- Parent: [README](../notes/000222-security-games-against-vcvio/README.md), [SOUNDNESS.md](../notes/000222-security-games-against-vcvio/SOUNDNESS.md), [REQUIREMENTS.md](../notes/000222-security-games-against-vcvio/REQUIREMENTS.md), [Games/Layer/Kem.lean](../notes/000222-security-games-against-vcvio/Games/Layer/Kem.lean), [Games/VCVio/Kem.lean](../notes/000222-security-games-against-vcvio/Games/VCVio/Kem.lean), [Games/VCVio/Keyed.lean](../notes/000222-security-games-against-vcvio/Games/VCVio/Keyed.lean), [claims.txt](../notes/000222-security-games-against-vcvio/claims.txt).
- kem-agi-4-privacy: [spec/vcvio/README.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/README.md), [Privacy/Suite.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/Privacy/Suite.lean), [lakefile.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/lakefile.lean).
- VCVio: [repository](https://github.com/Verified-zkEVM/VCVio), [KeyEncapMech.lean at v4.34.0](https://github.com/Verified-zkEVM/VCVio/blob/98dc1089129086b776129c79d88c0c561b8d8d1a/VCVio/CryptoFoundations/KeyEncapMech.lean), [KeyEncapMech.lean at 0ac1b41](https://github.com/Verified-zkEVM/VCVio/blob/0ac1b41eba007fea9536ebe4818fab228f9b0869/VCVio/CryptoFoundations/KeyEncapMech.lean), [paper (ePrint 2024/1819)](https://eprint.iacr.org/2024/1819).
- P. Grubbs, V. Maram and K. G. Paterson, *Anonymous, Robust Post-Quantum Public Key Encryption*, EUROCRYPT 2022 (the shape of VCVio's ANO-CCA game).
