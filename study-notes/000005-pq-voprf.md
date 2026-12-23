# 000005: Sylvanite, a two-message post-quantum OPRF

Source: [notes/000005-pq-voprf](../notes/000005-pq-voprf/README.md), read at commit a9d52cd52

## What it claims

The note presents Sylvanite, an oblivious PRF with the shape of RFC 9497: one request and one response under a published key, with no trusted setup and no state per client. It comes with a paper, a Rust library and Lean proofs about that code. We list only the claims our repos need.

- **The function.** The PRF is the power-residue symbol χ(k+x) = (k+x)^g mod p, for a 662-bit prime p = ℓg + 1 with ℓ ≈ 2^213. The output hashes the input together with the symbol ([README](../notes/000005-pq-voprf/README.md#the-basic-protocol)), and it is 56 bytes long ([SPEC.md 2.1](../notes/000005-pq-voprf/writeup/SPEC.md#21-the-prf-field-and-lengths)). The public key is a Module-LWE encryption of k, with a hash-only proof that its secrets are short.
- **Against a malicious server.** The note claims that under a key the client has validated, a session is within 2^-93 to 2^-97 of a session that carries no input. This needs no hardness assumption and holds in the ROM and the QROM (claims C8 and C12 in [SOUNDNESS.md](../notes/000005-pq-voprf/SOUNDNESS.md#the-oprf-part-i)). Requests recorded today stay private if Module-LWE or the PRF breaks later. Every client must receive the same key ([USE.md](../notes/000005-pq-voprf/writeup/USE.md#requirements-on-the-application)).
- **Against a malicious client.** Each request carries a hash-based proof that it is β·Enc(k) plus a fresh encryption, with short parts. Each answer is then one PRF evaluation at a point the client chose. A client cannot produce an output beyond those it was served (C6 in the ROM, C10 in the QROM), assuming Module-LWE and the PRF. Without the proof, 2,193,408 chosen ciphertexts extract the key in P192T ([Security against clients](../notes/000005-pq-voprf/README.md#security-against-clients)).
- **Verifiability is weaker than in RFC 9497.** The server sends no proof. In V192, V192T and B192 the client hides 39 check slots in its request. A wrong answer gets past them with probability 2^-39 per attempt (2^-42 in B192), summed over all clients. Only the client is convinced. P192T has no check slots ([Verifiability](../notes/000005-pq-voprf/README.md#verifiability)).
- **Costs.** Measured on one Zen 4 core with AVX2. Sizes are means ([Parameters and performance](../notes/000005-pq-voprf/README.md#parameters-and-performance)).

  | Suite | Request + response | Public key | Client | Server |
  |---|---|---|---|---|
  | P192T, tags, no checks | 34.3 kB | 80.1 kB | 20.6 ms | 1.99 ms |
  | V192 | 62.5 kB | 415 kB | 30.1 ms | 4.01 ms |
  | V192T | 69.4 kB | 658 kB | 37.1 ms | 5.74 ms |
  | B192, 31 outputs | 186 kB | 713 kB | 91.2 ms | 48.0 ms |

  A B192 request holds exactly 31 inputs ([USE.md](../notes/000005-pq-voprf/writeup/USE.md#batches-redemption-and-errors)). Direct evaluation with the key takes 0.12 ms in V192 ([BENCH.md](../notes/000005-pq-voprf/writeup/BENCH.md#the-oprf)).
- **Assumptions and limits.** The note says the power-residue PRF with a public prime has no reduction to a standard problem and little cryptanalysis. The best attack it knows at 2^64 queries costs 2^377 evaluations, or 2^188 Grover iterations with quantum RAM. Under unbounded queries the classical cost is 2^220. A key must be retired after 2^55 to 2^63 requests. Only two attacks are estimated at NIST category 3: making a client accept a malformed key, and forging an output under one key. The QROM bound on pseudorandomness becomes vacuous at 2^43.6 hash queries, or 2^28.9 counting the adversary's own work. The scheme "has no threshold mode, key update or private metadata" ([Assumptions and limitations](../notes/000005-pq-voprf/README.md#assumptions-and-limitations)).
- **Tokens.** A Privacy Pass token is checked with the PRF key, so only a key holder can verify one ([Applications](../notes/000005-pq-voprf/README.md#applications)).

## Where we use it

### eth-blind-gas

**Where the gap is.** Phase 7 of eth-blind-gas explores scheme `0x05` ([10-hash-ticket.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/10-hash-ticket.md)). A key is one FORS instance of k trees with t = 2^a leaves. The buyer fetches the k leaf secrets that its message selects, and the issuer must not learn which. The cheapest of four retrievals is R4. The issuer publishes every leaf secret masked once per key under a PRF. The buyer gets its k masks by oblivious PRF evaluations, which the issuer counts. R4 uses Pool (ePrint 2025/1816). [Section 5](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/10-hash-ticket.md#5-the-retrievals) names two problems:

1. "Pool is secure against a semi-honest buyer only." A buyer that deviates could learn more leaves than it paid for, so "a maliciously secure post-quantum OPRF would be needed, at a cost not measured here".
2. A Pool evaluation is one 8-bit row, and a 128-bit mask takes 16 rows that the issuer cannot tie to one input. By the repo's own argument (not measured), a buyer who guesses some bits of each leaf lowers the forgery cost from 2^128 to about 2^90 hashes at k = 32, and 2^102 to 2^105 at k = 16.

[Section 10](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/10-hash-ticket.md#10-open) lists the open item as "a maliciously secure post-quantum OPRF for R4 whose one evaluation gives a whole mask, and its cost". The post draft [blind-gas-tickets-hash.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/posts/blind-gas-tickets-hash.md) repeats it. [sources.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/sources.md) lists LegendreOPRF as an alternative it read but did not measure. Sylvanite is another OPRF from the same family of residue-symbol PRFs.

**What R4 needs, and what Sylvanite gives.** The listing conditions are those of [02-schemes.md, section 2](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/02-schemes.md#2-the-conditions-for-a-scheme-to-be-listed).

| R4 needs | Sylvanite |
|---|---|
| one evaluation gives a whole mask | Yes. One input names a tree and a leaf, and its 56-byte output covers the 18-byte mask. A purchase is k requests. This removes problem 2. |
| security against a malicious buyer | Yes, under Module-LWE and the PRF: no output beyond those served (C6, C10). The note's category-3 forgery estimate counts exactly R4's attacker, who has its own requests and tests candidate outputs, here against the public leaf hashes. R4 needs outputs to be unpredictable, not pseudorandom, so the weak QROM bound on pseudorandomness does not apply. This removes problem 1. |
| condition 1, blind against a malicious issuer | The buyer validates a hash-only key proof (18 ms in V192). The key must be the same for every buyer, which the chain can enforce if the registered key commits to Sylvanite's 57-byte key reference. |
| condition 2, statistical blindness | The request is statistical in the ROM and the QROM. [Section 7](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/10-hash-ticket.md#7-against-the-conditions-for-listing) says R2 to R4 cannot meet condition 2, but its reason is single-server PIR. R4 by table has no PIR. With Sylvanite, its blindness would rest only on SHAKE256 as a random oracle: at bounds.md's 2^-92 per session for a server making 2^80 hash calls, at most 2^-87 per purchase at k = 32 (our reading). R4 by PIR still fails condition 2. |
| a check that the answer is right | R4 already checks every leaf against its public leaf hash. A wrong answer then fails for every input alike, as section 5 argues for Pool. The check slots of V192 are a second check. |
| condition 3, answers checkable in public | No. The server sends no proof, so a contract cannot settle a purchase. A request also cannot go on chain: 62.3 kB is about 1.0M gas of calldata. |
| a committee ([section 9](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/10-hash-ticket.md#9-a-committee)) | No threshold mode. |
| counting by the issuer | The issuer counts requests, or 31 outputs for each B192 request. It must also rate-limit, because refusing a request costs a proof check. A FORS key answers at most q·k ≤ 2^17 requests, far below the 2^55 lifetime. |
| condition 4, a stated concurrency | There are two messages and the server keeps no state. The games let the adversary send requests in any order. The note makes no statement under the name of concurrency. |

**Cost against Pool, per ticket, both ways.** The Sylvanite rows are our products of the note's means and Zen 4 medians. The Pool row is eth-blind-gas's measurement on a 2.3 GHz Xeon. The machines differ.

| R4 with | k = 16 | k = 32 | Once per key | Buyer, per ticket | Issuer, per ticket |
|---|---|---|---|---|---|
| Pool (measured) | 190 kB | 379 kB | 1.68 MB of preprocessing per buyer, which covers 256 or 128 tickets | ≤ 2.5 ms | 0.28 to 1.1 ms |
| V192, k requests | 1.00 MB | 2.00 MB | 415 kB key, the same for all buyers | 0.48 s, 0.96 s | 64 ms, 128 ms |
| P192T, k requests | 548 kB | 1.10 MB | 80.1 kB key | 0.33 s, 0.66 s | 32 ms, 64 ms |
| B192, one request | – | – | 713 kB key | 105 ms with finalize | 48 ms |

B192 needs k = 31. It cannot serve k = 16, because it would hand out 31 leaves for a purchase of 16. A set with k = 31 and a = log2 q + 5 reaches 31 × 5 = 155 bits. At q = 2^8 that means a = 13, σ = 7,812 bytes and a leaf table of 4.57 MB. For comparison, `q8-k32-a12` has 7,488 bytes and 2.36 MB. One ticket would then cost 186 kB, the same as Pool at k = 16, with no preprocessing. Building the masked table needs k·t direct evaluations. At 0.12 ms each on four cores, that is about 4 s for `q8-k32-a12` and 8.4 min for `q12-k16-a20`, against Pool's 0.67 to 87 s. These are estimates, not measurements.

**Where Sylvanite falls short.**
- Condition 3 still fails. Only the buyer is convinced, so there is no refund or burn of the bond on chain.
- There is no committee version. Our reading: the server decrypts a Module-LWE ciphertext and then applies the public map χ. A committee version therefore needs threshold decryption and a distributed key generation with a key proof. Partial decryptions would need noise flooding, which costs the extra bits of modulus that the note avoided on the client's side. Section 9's dealer problem for the leaf secrets remains.
- Security against buyers rests on a PRF with little cryptanalysis. Pool rests on LWR.
- At equal k, V192 moves five times Pool's bytes per ticket and takes two orders of magnitude more CPU. B192 at k = 31 closes the gap in bytes, but not in CPU.
- It cannot replace the default `0x01` BLS tickets. Its tokens are checked with the issuer's key, as [pq-blind-signatures.md, section 9](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/notes/pq-blind-signatures.md#9-anonymous-tokens-and-oprfs) says of every PQ OPRF.

**Next step.** Add an "R4 with Sylvanite" row to section 5 of 10-hash-ticket.md. Use B192 at a k = 31 set and V192 at k = 32, drive the note's library inside `ticket-hash issue` as `ext/r4/` drives Pool, and measure bytes and time. Then restate condition 2 for R4 by table.

### kem-agi-4-privacy

Two Lean parts of the note bear on the VCVio proofs. First, [Sponge/Indiff.lean](../notes/000005-pq-voprf/lean/Sylvanite/Proof/Math/Sponge/Indiff.lean) proves, against classical adversaries, that a sponge with one block of output is indifferentiable from a random oracle over a random permutation, at a loss of N^2/2^512 (C14). kem-agi-4-privacy proves X-Wing's IND-CCA and ANO-CCA with SHA3-256 as a classical random oracle ([spec/vcvio/README.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/README.md)). SHA3-256 has SHAKE256's rate (136 bytes) and capacity (512 bits), and its 32-byte output fits in one block. Indifferentiability composes for single-stage games such as IND-CCA. The lemma could therefore move those bounds to Keccak-f as a random permutation, once it is restated for SHA3's padding and in VCVio.

Second, the classical part of Sylvanite's oracle model is proved to agree with VCVio's ([lean/README.md](../notes/000005-pq-voprf/lean/README.md)). That is the bridge such a port needs. The quantum step is argued only in the paper, so the repo's QROM gap stays. Next step: read Indiff.lean and Spec/Oracle.lean, then size the port.

### Private repos

- **kem-oob-mpc** (threshold delivery of KEM ciphertexts off chain for privacy protocols). The note bears on a question that any off-chain delivery service faces: paying or rate-limiting its servers with anonymous tokens that resist quantum forgery and stay unlinkable after a later break. Sylvanite's tokens are privately verifiable, so whoever checks them holds the key and could mint. A design with many independent servers would have the issuer check tokens, or give each server its own key. Issuing a token costs 62.5 kB, or 6.0 kB per token in a batch of 31.
- **epqai** (cryptographic agility and hedged privacy for Ethereum against quantum and unforeseen cryptanalytic breaks). Sylvanite is a worked case of privacy with no hardness assumption beside unforgeability on young assumptions, whose failure would be prospective: forged outputs, not deanonymized past sessions. It bears on which issuance primitives keep unlinkability after a retrospective break. Its privacy depends on a validated key that every client shares.
- **hardness** (catalog of hardness assumptions and reductions, with attack-cost estimators and Lean games). The note rests on a non-standard assumption: the power-residue PRF with a public prime of special form. It supplies attack scripts ([params/evidence/prf](../notes/000005-pq-voprf/params/evidence/prf)) whose output gives 2^377 at 2^64 queries, 2^220.5 classically under unbounded queries, and 2^147 with quantum RAM. Its Module-LWE instances, of rank 7 over degree 512 with q ≈ 2^48 and of rank 9 over degree 256 with q ≈ 2^31, test estimators on moduli far above ML-KEM's. The note's own estimates leave out attacks that use the size or splitting of q.
- **pzkp** (post-quantum zero-knowledge proofs for private transfers on Ethereum). The client's proof is a worked hash-only proof of a short-norm lattice relation. It uses a Ligero-style commitment, a masked sumcheck and random projections with a Lean-proved Euclidean bound, and it is 44.0 kB per V192 request.

## What we checked

- **Sizes.** We recomputed every README size from [params/check.out](../notes/000005-pq-voprf/params/check.out), as mean request plus response, and as key plus mean key proof. P192T gives 34,269 and 80,101 bytes. V192 gives 62,463 and 415,472. V192T gives 69,387 and 657,696. B192 gives 185,538 (5,985 per output) and 713,208. All match the README's rounded figures. V192's ciphertext (18,368) and proof (43,956) match 18.4 + 44.0 kB. [bench/results.json](../notes/000005-pq-voprf/bench/results.json) records one V192 key of 416,122 bytes and one request of 62,317 bytes, within a kilobyte of the means.
- **Times.** We read the V192 AVX2 medians from bench/results.json: blind 30.12 ms, blind_evaluate 4.01, validate 18.04, finalize 0.388 and evaluate 0.120. They match the README and BENCH.md. The README's 640 ms key generation is BENCH.md's median over 150 keys. Its first table shows 847 ms, a median over 9 keys. This is not a conflict.
- **The field.** We loaded params/suites.json with the standard library. p has 662 bits, p = ℓg + 1 holds, log2 ℓ = 213.0 and log2 g = 448.4.
- **PRF attack costs.** We ran `python3 -I costs.py` in params/evidence/prf. It uses the standard library only, and its output is identical to the stored costs.out. It gives 377.1 and 188.5 at 2^64 queries, 220.5 under unbounded queries, and the attack on triples below the attack on divisors for Q from 2^75 to 2^217, as the README states.
- **Verifiability.** 10^6 · 366 · 8 · 2^-39 = 2^-7.55, which matches the README's 2^-7.5. check.out lists 39 bits for V192 and V192T and 42.26 bits for B192.
- **eth-blind-gas's R4 bytes.** 16k · 740 + 64 gives 189,504 and 378,944 bytes, which match its 190 and 379 kB. Our Sylvanite rows are k × 62,463 and k × 34,269.
- **Not run.** params/check.py needs mpmath and SymPy, which are not installed. We built neither the Rust nor the Lean, whose full check takes on the order of 100 GB and a day and a half. A text search of the Lean for `sorry` and `native_decide` found none, and `admit` occurs only in identifiers such as `serve.admit`. That search is no substitute for a build.

## Open questions

- Does R4's leaf-hash check make P192T, or a batch without checks, enough? Our argument is that the server's view is statistically independent of the input, so whether it answers wrongly cannot depend on the input, and a wrong answer passes the leaf-hash check only by a hash preimage. The note's claims cover P192T's request, not this outside verdict.
- Does eth-blind-gas's condition 2 accept blindness that is statistical in the random oracle model?
- What would a threshold Sylvanite cost: threshold decryption, a distributed key with its key proof, and the larger modulus?
- Does R4's forgery map exactly onto C6/C10, with leaf-hash tests counted as tests of outputs and the counts at the 2^17 requests of one FORS key?
- A suite with a batch of k = 16 or 32 would need new parameters from the note's search.py. Is that worth more than a k = 31 FORS set?
- The 0x05 key is 42 bytes. Committing to Sylvanite's 57-byte reference changes the key format and χ.
- The Lean proofs have not been replayed here.

## References

- Parent: [README](../notes/000005-pq-voprf/README.md), [SOUNDNESS.md](../notes/000005-pq-voprf/SOUNDNESS.md), [SPEC.md](../notes/000005-pq-voprf/writeup/SPEC.md), [USE.md](../notes/000005-pq-voprf/writeup/USE.md), [BENCH.md](../notes/000005-pq-voprf/writeup/BENCH.md), [params/bounds.md](../notes/000005-pq-voprf/params/bounds.md), [params/check.out](../notes/000005-pq-voprf/params/check.out), [sylvanite.pdf](../notes/000005-pq-voprf/sylvanite.pdf).
- eth-blind-gas at `c75bf19`: [10-hash-ticket.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/10-hash-ticket.md), [02-schemes.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/02-schemes.md), [pq-blind-signatures.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/notes/pq-blind-signatures.md).
- kem-agi-4-privacy at `642ed6e`: [spec/vcvio/README.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/vcvio/README.md).
- Davidson, Deo and Tremblay Thibault, Pool, ePrint 2025/1816. T-LeOPaRd, ePrint 2026/3292. Ristenpart, Shacham and Shrimpton, "Careful with composition", EUROCRYPT 2011.
