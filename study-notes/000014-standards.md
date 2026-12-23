# 000014: Cryptographic standards in Lean, clause by clause

Source: [notes/000014-standards](../notes/000014-standards/README.md), read at commit a9d52cd52

## What it claims

The note claims to be a library of Lean definitions for 88 documents (31 NIST publications, 55 RFCs, SEC 1 and part of X.690). Each definition keeps the order, names and step numbers of its text, and each document has a clause table that says where the Lean departs from the words ([README](../notes/000014-standards/README.md)). The parts our repos need:

- **Packaging.** The definitions are the package `standards` in [lean/](../notes/000014-standards/lean/). It uses Lean 4.34.1 and has no dependencies, and the note says it also builds with 4.33.1. Theorems that need Mathlib are a second package, `standards-theorems`, in [theorems/](../notes/000014-standards/theorems/lakefile.toml), with Mathlib pinned at `d13f23b`. A project requires these by path and imports one module per document.
- **Conventions.** Strings of fixed length are `Vector`s, and a caller's preconditions are hypotheses. An unbounded loop is a `partial_fixpoint` into `IfEnds` (another name for `Option`), where `none` means the loop never ends. FIPS 203 and 204 take SHA-3 and SHAKE through a class, [`Functions`](../notes/000014-standards/lean/Standards/Fips202/Functions.lean), whose default instance is FIPS 202, "so that an analysis can put other functions in their place".
- **FIPS 203 (ML-KEM).** [Fips203.lean](../notes/000014-standards/lean/Standards/Fips203.lean) has Algorithms 3 to 21 and the checks of 7.2 and 7.3. By `SampleNTT_eq_some`, Algorithm 7 ends exactly when the stream has 256 candidates below q, and it then returns the first 256 of them. [theorems/Theorems/Fips203.lean](../notes/000014-standards/theorems/Theorems/Fips203.lean) proves three more things:
  - the NTT is a ring isomorphism;
  - decapsulation is correct if each coefficient of the decryption error is less than 832 in size;
  - Table 4 of Appendix B (`table4`): the chance of more than 280 iterations lies between 2^-262 and 2^-261, and the chance of more than 279 is above 2^-259.
- **Equality with other specifications.** [references/](../notes/000014-standards/references/README.md) proves the definitions equal to three outside Lean specifications: pyca's verified-garbage, Microsoft's SymCrypt and rozbb's wychelean.
  - FIPS 203 is proved equal to all three, for all three parameter sets and on inputs of the right lengths. Against SymCrypt and wychelean the proof holds only on inputs where Algorithm 7 ends, because Lean's `while` loop has no stated value elsewhere.
  - FIPS 202 is proved equal to all three. RFC 7748 is proved equal to verified-garbage and wychelean "on all strings of 32 bytes". FIPS 204 is proved equal to verified-garbage and wychelean, without pre-hashing.
  - Each outside file is pinned by commit and SHA-256 (`pins.tsv`) and built in its own Lake package, next to `standards` and `standards-theorems`.
- **SP 800-227 (use of KEMs; rank C).** [Sp800227.lean](../notes/000014-standards/lean/Standards/Sp800227.lean) defines:
  - a KEM (Definition 1);
  - the IND-CPA and IND-CCA experiments of Figures 2 and 3, with the coins as arguments;
  - composite KEMs (4.6.1, `Composite.kem`);
  - the hashed combiner of Equation 15 (`KeyCombine`) and the keys-only combiner of Equation 16.

  [theorems/Theorems/Sp800227.lean](../notes/000014-standards/theorems/Theorems/Sp800227.lean) proves `keysOnly_not_CCA`. Take the keys-only combiner, and a second component whose ciphertext carries a bit that decapsulation ignores (`KEM.padded`). Then an adversary that flips that bit and queries the decapsulation oracle wins the IND-CCA experiment, whatever the first component and the KDF.
- **Not covered.** The library has no security proofs. It is not constant time and is not maintained. It has no X-Wing draft, FrodoKEM, HQC, BIKE, Classic McEliece, NTRU or Falcon. Security strengths and decryption failure rates are left out on purpose ([DOCUMENTS.md, Scope](../notes/000014-standards/DOCUMENTS.md#scope)).

## Where we use it

### kem-agi-4-privacy

**Overlap.** [spec/kem/KemSpec/](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/README.md) holds kem-agi's own Lean specifications, written from the standards. Four of their documents are also in 000014:

| Document | kem-agi | 000014 | Outside specifications proved equal in 000014 |
|---|---|---|---|
| FIPS 202 | `KemSpec/Keccak.lean`: Keccak-f[1600] on 25 `UInt64` lanes; SHA3-256/512 and SHAKE128/256 on `ByteArray` | `Standards.Fips202`: KECCAK-p at every width on bits, the sponge, SHA-3, SHAKE, RawSHAKE, KECCAK[c] | verified-garbage, SymCrypt, wychelean |
| FIPS 203 | `KemSpec/MLKEM.lean`: Algorithms 3 to 21, `checkEncapsKey`, `checkDecapsInput` | `Standards.Fips203`: the same, plus the key-pair check | verified-garbage, SymCrypt, wychelean |
| RFC 7748 | `KemSpec/X25519.lean`: X25519 over `Nat` | `Standards.Rfc7748`: X25519, X448 | verified-garbage, wychelean |
| FIPS 180-4 | `KemSpec/SHA512.lean` (for sntrup761) | `Standards.Fips180` | verified-garbage, wychelean |

The rest of kem-agi's specifications have no counterpart in 000014. That covers [X-Wing (draft-06)](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/KemSpec/XWing.lean), FrodoKEM, HQC, BIKE, Classic McEliece, NTRU, sntrup761, Kopis and CSIDH.

**Toolchains.** kem-agi's `spec/kem` uses Lean 4.36.0 and core Lean only; its manifest lists no packages. 000014's `standards` uses Lean 4.34.1, also core only. Its `standards-theorems` and the agreement packages need Mathlib `d13f23b`. The parent reports that verified-garbage's and wychelean's files, written for Lean 4.36, build under 4.34.1: verified-garbage unchanged, wychelean with a few cuts. kem-agi's files may also build there, but we have not tried.

**Representation.** The two libraries represent the same data in different ways:

- kem-agi works on `ByteArray` and `Array Nat`, with `!` indexing. Its functions are total on inputs of any length, and Compress is an integer formula.
- 000014 works on `Vector Byte n`, `Z q` and `Rat` rounding, and states lengths in the types.
- kem-agi's `sampleNTT` is a `while` loop inside `Id.run`. Its own proofs get the loop's fixed-point equation from `Lean.Loop.forIn_eq_of_monadTail` ([GenMatrix.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/KemImpl/Correct/GenMatrix.lean)).

The loop is the same situation as SymCrypt's and wychelean's FIPS 203 agreements, so an equality would hold on inputs where Algorithm 7 ends.

**An equality proof is feasible.** It would take the form of [references/wychelean](../notes/000014-standards/references/wychelean/Agree/Fips203.lean):

1. For each parameter set: whenever `ML_KEM.KeyGen_internal d z = some (ek, dk)`, kem-agi's `keyGenInternal` returns the same bytes. Likewise for `Encaps_internal` and `Decaps_internal`. kem-agi's `checkEncapsKey` would equal `(EncapsulationKeyCheck ek).isSome`, as verified-garbage's `ekCheck` does, and likewise for `checkDecapsInput`.
2. By `SampleNTT_eq_some`, every input in kem-agi's `MLKEM.domain p nb` is one where Algorithm 7 ends. Combined with `mlkem_refines`, this would prove that kem-agi's constant-time programs compute 000014's transcription on kem-agi's own domain.
3. FIPS 202 comes first. kem-agi numbers lanes as x + 5y, the numbering of [lean/Forms/KeccakLanes.lean](../notes/000014-standards/lean/Forms/KeccakLanes.lean), which restates a round of KECCAK-p[1600] in lanes for this purpose.

For scale, the parent's agreements have these line counts:

| Agreement | verified-garbage | wychelean | SymCrypt |
|---|--:|--:|--:|
| FIPS 203 | 426, plus 86 of loop lemmas | 501, in three files | 568 |
| FIPS 202 | 270 | 504 | not counted |
| RFC 7748 | 146 | 99 | none |

The proofs use Mathlib, so they belong in a separate package; that keeps `spec/kem` core only.

**What kem-agi gains.** [REVIEW.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/REVIEW.md), item 5, leaves "that each specification says what its standard says" to a person. For FIPS 202, FIPS 203 and RFC 7748, an equality with 000014 would make that a proved comparison with an independent transcription. That transcription already agrees with two or three others. A misreading would then survive only if all of them made it.

**Vectors.** kem-agi tests ML-KEM against liboqs and ACVP (keyGen, encapDecap), and X25519 against OpenSSL through Python's `cryptography`. 000014's [FIPS 203 vectors](../notes/000014-standards/vectors/Fips203/README.md) add:

- Wycheproof;
- C2SP CCTV's `strcmp`, `modulus` and `unluckysample` sets;
- ACVP-derived cases that exercise each input check in both directions.

Its [RFC 7748 vectors](../notes/000014-standards/vectors/Rfc7748/README.md) add Wycheproof and the iterated tests. `unluckysample` aims at long runs of Algorithm 7. kem-agi's sampler now reads five blocks and handles longer runs in a rare branch, so this set could exercise that branch.

**Combiners.** kem-agi's [POST.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/POST.md) and [ERC draft](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/erc/erc-agile-kem-suites.md) rely on SP 800-227's combiner. The [spec/vcvio README](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/README.md) says the second-half route `hybrid_indcca_of_second` is "false without C2PRI", but no theorem states that. 000014's `keysOnly_not_CCA` is a checked counterexample of the same kind.

X-Wing fits SP 800-227's `Composite.Choice` only in its combiner, as a `KeyCombine` that ignores the ML-KEM ciphertext and key. It does not fit `Composite.kem`, because both halves come from one 32-byte seed and the seed is the decapsulation key.

**Next steps, cheapest first:**

1. Run kem-agi's `check-mlkem` and its X25519 check on 000014's Wycheproof and CCTV files.
2. Prove "false without C2PRI" in VCVio. Port `keysOnly_not_CCA` to X-Wing's shape, with the *first* component padded.
3. Create a package `spec/agree` that requires `standards` and `standards-theorems` by git at a9d52cd52, with `subDir`. Check that `KemSpec/{Bytes,Keccak,MLKEM,X25519}.lean` build on 4.34.1. Then prove X25519, then FIPS 202 through `Forms/KeccakLanes`, then FIPS 203.

### pgloc

The private repo pgloc works on lattice primitives verified on the EVM, and their gas. 000014 bears on one question there: how to check an EVM ML-DSA verifier against FIPS 204, including the inputs a verifier must reject.

- **Specification.** [Fips204.lean](../notes/000014-standards/lean/Standards/Fips204.lean) gives an executable ML-DSA, numbered by clause. Its verification is Algorithm 8, also available from μ as `ML_DSA.Verify_μ`. It is proved equal to two outside specifications (without pre-hashing).
- **Vectors.** The FIPS 204 vectors come from ACVP, Wycheproof, BoringSSL and CCTV. FIPS 203 can serve ML-KEM the same way.
- **Hash variants.** The hash functions are a class parameter, so a variant with other functions can be stated as an instance. The class requires each SHAKE output to be a prefix of any longer one (`extend`).
- **keccak256.** FIPS 202's KECCAK[c] (5.2) with c = 512 and d = 256 is the function Ethereum calls keccak256.
- **Gap.** Falcon (FIPS 206) is not in the library.

Next step: use 000014's FIPS 204 vector files, Wycheproof's negative cases first, as test input for verifier ports.

### hardness

Little applies. hardness is a catalog of hardness assumptions and reductions, with attack-cost estimators and Lean games. 000014 has no security games and leaves out strengths and failure rates on purpose. What it offers:

- the FIPS 203 and 204 parameter sets as checked definitions;
- the exact decryption condition from which an ML-KEM failure rate is computed (see check 4).

There is no next step unless failure rates enter hardness's scope.

## What we checked

Every check below ran in this checkout. None of them builds Lean, since no Lean toolchain is installed here.

1. **Document counts.** `lean/Standards/*.lean` holds 96 modules. Less the 8 shared modules, that is 88 documents: 55 RFCs, 31 FIPS and SP, SEC 1 and X.690, as the README says.
   - DOCUMENTS.md ranks them 34 + 38 + 13 + 3 = 88.
   - The references README names 36 documents with agreement theorems, while rank A holds 34. The other two are the SP 800-38A addendum and RFC 8645. Their proofs reach only the modes under the construction, which DOCUMENTS.md says do not count for the rank. So the counts agree.
2. **Sizes from FIPS 203 Table 2.** We computed (ek, dk, ct) for each parameter set:

   | Parameter set | ek | dk | ct |
   |---|--:|--:|--:|
   | ML-KEM-512 | 800 | 1632 | 768 |
   | ML-KEM-768 | 1184 | 2400 | 1088 |
   | ML-KEM-1024 | 1568 | 3168 | 1568 |

   kem-agi's `Params.ekLen`, `dkLen` and `ctLen` use the same formulas, 384k + 32, 768k + 96 and 32(du·k + dv). X-Wing's `sizes` (pk 1216 = 1184 + 32, ct 1120 = 1088 + 32) match.
3. **Table 4.** We computed P(Bin(2·limit, 3329/4096) < 256) exactly with Python integers. This is the same formula as 000014's `exceeds`.
   - At limit 280 the result is 2^-261.24, which lies inside (2^-262, 2^-261). At limit 279 it is 2^-258.16, above 2^-259. Both agree with `table4`.
   - The same function at kem-agi's 1,029 blocks (limit 57,624) gives 2^-275,393.57, the figure kem-agi states.
   - kem-agi's 2^-261.24 for five blocks is the value at limit 280.
4. **The 832 condition.** We brute-forced every residue mod q through Compress₁ and Decompress₁, using kem-agi's integer formulas.
   - The errors that decrypt both bit values are exactly -832 to 831.
   - Every |e| < 832 decrypts, and e = 832 does not.
   - So "less than 832 in size" is sufficient, and the bound cannot be widened symmetrically.
5. **Vector files against outside implementations.** We used Python 3.13 `hashlib` and pyca `cryptography` 50.0.1.
   - FIPS 202 samples: 490 whole-byte SHA-3 and SHAKE lines agree and none disagree. 141 lines were skipped (partial bytes, Monte Carlo).
   - FIPS 203 `KeyGen` lines for ML-KEM-768 and -1024 in the samples and `text.vec`: 4 of 4 encapsulation keys are equal. `cryptography` has no ML-KEM-512.
   - FIPS 203 KAT files, 5 records each for ML-KEM-768 and -1024: the encapsulation key derived from (d, z) matches in 5 of 5. Decapsulation of the real ciphertext and of the modified one matches in 10 of 10.
   - RFC 7748 `iterated.vec`: 1,000 iterations of X25519 and of X448 match.
   - Only 3 KECCAK[c] lines are whole bytes at a byte rate, and they agree with a small Python Keccak that we self-tested against `hashlib`'s SHA3. That says little.
6. **Pins.** We read `lean/lean-toolchain` (4.34.1; the manifest lists no packages) and `theorems/lakefile.toml` (Mathlib `d13f23b`). On kem-agi's side, `spec/kem/lean-toolchain` is 4.36.0 and its manifest lists no packages.
7. **The stored record does not match.** We ran `python3 ../../tools/check/record.py check check-full` in the note's folder. It is read-only. It reports that `results/check-full.txt` "was made from other files": the covered files now hash to `4982880e23c3279e`, but the record names `52c856d9a1146dd7`. SOUNDNESS.md says the full check was run in parts. Either way, the record is not evidence about the files as released, and we have not re-checked any of the Lean claims above.

## Open questions

- Do kem-agi's `KemSpec` files build on Lean 4.34.1? Does 000014's `standards` build on 4.36.0? Neither was tried.
- How many of kem-agi's existing lemmas about its own specification can an equality proof reuse? Two candidates are `sampleNTT_spec` and the codec lemmas.
- Do CCTV's `unluckysample` inputs reach past kem-agi's five-block fast path?
- Why does the full-check record not match the released files? We could ask upstream or run `./check.sh one Fips203` with Lean.
- X-Wing has no transcription in 000014. kem-agi is public, so its `XWing.lean` could be offered to the parent.

## References

- Parent: [README](../notes/000014-standards/README.md), [DOCUMENTS.md](../notes/000014-standards/DOCUMENTS.md), [SOUNDNESS.md](../notes/000014-standards/SOUNDNESS.md), [references/README.md](../notes/000014-standards/references/README.md), [Fips203.lean](../notes/000014-standards/lean/Standards/Fips203.lean), [Sp800227.lean](../notes/000014-standards/lean/Standards/Sp800227.lean).
- kem-agi-4-privacy: [spec/kem/README.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/README.md), [KemSpec/MLKEM.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/KemSpec/MLKEM.lean), [KemSpec/Refine.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/KemSpec/Refine.lean), [REVIEW.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/REVIEW.md).
- [FIPS 203](https://doi.org/10.6028/NIST.FIPS.203), [FIPS 204](https://doi.org/10.6028/NIST.FIPS.204), [FIPS 202](https://doi.org/10.6028/NIST.FIPS.202), [RFC 7748](https://www.rfc-editor.org/rfc/rfc7748), [SP 800-227](https://doi.org/10.6028/NIST.SP.800-227), [draft-connolly-cfrg-xwing-kem](https://datatracker.ietf.org/doc/draft-connolly-cfrg-xwing-kem/).
- Outside specifications: [pyca/verified-garbage](https://github.com/pyca/verified-garbage), [microsoft/SymCrypt](https://github.com/microsoft/SymCrypt), [rozbb/wychelean](https://github.com/rozbb/wychelean); vectors from [C2SP CCTV](https://github.com/C2SP/CCTV) and [Wycheproof](https://github.com/C2SP/wycheproof).
