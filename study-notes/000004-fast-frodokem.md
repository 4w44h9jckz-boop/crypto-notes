# 000004: Fast FrodoKEM on x86-64 and Arm servers

Source: [notes/000004-fast-frodokem](../notes/000004-fast-frodokem/README.md), read at commit a9d52cd52

## What it claims

The note presents `fastfrodo`, a Rust crate built around 40 assembly routines. It covers all twelve parameter sets of draft-longa-cfrg-frodokem-03 (AES and SHAKE, salted and ephemeral). Its outputs match known answers from Botan (taken from the FrodoKEM team's code) and liboqs 0.15 ([vectors](../notes/000004-fast-frodokem/code/tests/vectors/README.md)). The parts our repos need:

- **Four techniques for S′·A** ([README](../notes/000004-fast-frodokem/README.md#fused-expansion-and-multiplication), [chapter 1](../notes/000004-fast-frodokem/writeup/1-ideas.md)):
  - AES expansion of A is fused with the product, so A is never stored.
  - The first two AES rounds are shared through tables F(i) and G(j), using the identity R(i, j) = R(i, 0) ⊕ R(0, j) ⊕ R(0, 0), which is proved in [Aes.lean](../notes/000004-fast-frodokem/lean/Proof/Frodo/Aes.lean). This leaves eight rounds per block. The tables "are indexed by loop counters, and depend on nothing but the public seed".
  - Winograd's inner product moves multiplications to idle adders on AMD.
  - The three serial SHAKE chains overlap with each other and with the product.
- **Numbers.**
  - FrodoKEM-976-AES encapsulation from the encoded key takes 108 µs on a Zen 5 core, against 445 µs for liboqs 0.15.
  - A decapsulation on Zen 5 falls from 119 to 70 µs with the three techniques beyond the fused loop.
  - Across eleven processors, liboqs 0.15 is 1.5–4.6× slower in the AES sets and 1.1–3.1× in the SHAKE sets.
  - Where cores have AES instructions, a SHAKE encapsulation at n = 976 takes 3–5× as long as an AES one. On Cascade Lake, which lacks VAES, it takes about 2×.
- **Verification.** Each routine has four Lean theorems on its machine code: its result; that it writes only its outputs; that its addresses and jumps do not depend on data; and its stack use. The Rust is proved in Lean (via Aeneas) and in Verus, assuming the routines' contracts.
- **Declassified values** ([chapter 5](../notes/000004-fast-frodokem/writeup/5-constant-time.md#declassified-values)). Three values derived from secrets reach branches or addresses:
  - seedA, which "in the AES parameter sets, indexes a table in the key schedule";
  - whether the random source failed;
  - whether a private key loads.
- **Instruction timing.** `VPDPWSSD` is not on Intel's list of data-independent instructions, and from Ice Lake on that list holds only under DOITM, which the OS sets. A variant without `VPDPWSSD` needs 6–32% more cycles.
- **Rules for callers** ([Using the code](../notes/000004-fast-frodokem/README.md#using-the-code)):
  - Stored private keys must be authenticated. By flipping bits and watching whether the key still loads, an attacker recovers each entry of Sᵀ in about 3–5 loads.
  - A public key is checked for its length alone. Under a degenerate key anyone can compute the shared secret, so the KDF should also bind the identities, the public key and the transcript.
  - eFrodoKEM keys must not see 256 or more ciphertexts.

## Where we use it

### kem-agi-4-privacy

kem-agi specifies FrodoKEM-640/976/1344 with AES and SHAKE, salted and ephemeral, from draft revision 04, and writes constant-time programs for them ([spec/kem/README.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/README.md)). `frodo_refines` proves that the SHAKE programs compute the specification on every input. The AES programs are tested on vectors.

The receiver's key is the sticking point. FrodoKEM-SHAKE encapsulation is proved independent of it. FrodoKEM-640-AES encapsulation and decapsulation are not, because kem-agi's AES reads its S-box and four T-tables at indices that depend on seedA. The [REVIEW](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/REVIEW.md#does-encapsulation-time-depend-on-whom-the-sender-pays) concludes that "FrodoKEM-AES needs an AES without tables".

kem-agi's Railgun experiment runs salted FrodoKEM-640-AES from liboqs 0.16.0 as suite `0xf2` ([railgun/README.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/railgun/README.md)). kem-agi does not time its own FrodoKEM programs. On its Xeon, liboqs 0.16 takes 421, 787 and 1,509 µs for FrodoKEM-640/976/1344-AES encapsulation ([bench-kems](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/bench/results/2026-11-26-bench-kems.json)).

What 000004 gives kem-agi:

1. **Not a drop-in answer to the recipient-key problem.** 000004 also lets seedA reach addresses: [schedule.rs](../notes/000004-fast-frodokem/code/src/frodo/schedule.rs) opens with "The seed is public, so the S-box is a table". The rest of the AES path does not do this. Per-block AES runs on AES instructions, the F and G tables are read at counter-indexed addresses, and the routines' theorems exclude data-dependent addresses. So swapping the key schedule for a table-free one would remove the dependence on seedA from addresses and branches, on cores with AES instructions. That is 40 S-box evaluations once per operation, so the cost is negligible. One caveat remains: on Ice Lake, plain loads fetch seedA, and reload timing is not covered (chapter 5).
2. **A table-free AES with a proof.** [aes/portable.rs](../notes/000004-fast-frodokem/code/src/aes/portable.rs) computes the S-box as inversion in GF(2^8) by a fixed chain of 11 products under masks. Verus proves its key expansion and cipher equal to FIPS 197. In the crate it is used only by tests and proofs. Per block it is far too slow: 51,200, 119,072 and 225,792 blocks at n = 640, 976 and 1344, each with 160 S-boxes. kem-agi's language has no AES instruction, so a bitsliced AES is the realistic route for its blocks. This file is the template for a table-free key schedule and a reference for the proof.
3. **The two-round identity carries over.** It is a property of AES on FrodoKEM's inputs, not of any CPU. A software AES saves 2 of 10 rounds per block with it. The F and G tables are indexed by public counters; their contents depend on seedA but their addresses do not. So the identity fits a constant-time program even with seedA secret.
4. **CPU-specific parts, which do not carry to kem-agi's programs:**
   - the fused register loop;
   - Winograd's product, which pays only on Zen 4 and 5 and slows Intel by 29–40%;
   - overlapping the Keccak chains, and keeping SHAKE states in registers.

   The finding that SHAKE takes 3–5× as long as AES also assumes AES instructions. WebAssembly, one of kem-agi's targets, has none, so there the ratio is unknown.
5. **Rules kem-agi's drafts could state.** A sender cannot tell a degenerate receiver key from a good one, since only the length is checked, and the note key derived under such a key is readable by anyone. Stored private keys need integrity, or Sᵀ leaks through the range check at load. We found neither point in kem-agi's ERC drafts, `spec/kem` or wallet docs (grep for "degenerate", "stored key", "authenticat").
6. **Revision.** 000004 implements draft 03; kem-agi writes from revision 04 (December 2026). Both pass vectors from liboqs (0.15 and 0.16) and 000004 also those of the FrodoKEM team. We have not compared the two revisions.

Next step:
- Build `fastfrodo` on kem-agi's x86-64 machine (it has AES-NI and AVX-512) and time it beside liboqs 0.16 and kem-agi's printed C for FrodoKEM-640.
- In kem-agi's language, replace the AES tables with a table-free key schedule and a bitsliced round function that uses the two-round identity, then rerun `check-recipient`.

### Other repos

pgloc and tsign do not use FrodoKEM, and the note has nothing for them.

## What we checked

1. **Two-round identity.** We wrote AES-128 in Python; it reproduces the FIPS 197 Appendix C.1 vector. On FrodoKEM inputs i‖j‖0, with i and j as 16-bit little-endian, we tried 20 random keys × 20 random (i, j). R(i, j) = R(i, 0) ⊕ R(0, j) ⊕ R(0, 0) holds after two rounds and fails after three, as the note says.
2. **Counts for n = 976.**
   - The product has 8·976·976 = 7,620,608 multiply-adds, and A takes 976²/8 = 119,072 AES blocks (the note: 7.6 million and 119,072).
   - Zen 5 port bound: 29,768 registers of 512 bits, at (10 AES + 8 multiply-add instructions)/2 ports, gives 267,912 cycles, or 59.5 µs at 4.5 GHz. With 8 AES rounds it gives 238,144 cycles, or 52.9 µs. The note says 268,000 cycles and 60 µs, then 53 µs.
   - Hashing: S′, E′ and E″ take 31,360 bytes of SHAKE256 and the salted ciphertext is 15,792 bytes, 47,152 in all (the note: 47 KB). At 136 bytes per block the three chains are 115, 116 and 117 blocks (the note: about 116).
3. **Headline times.** In [bench/RESULTS.md](../notes/000004-fast-frodokem/bench/RESULTS.md) for Zen 5 at 976-AES: 90 µs encapsulation and 70 µs decapsulation with keys loaded; 108 µs encapsulation from the encoded key; 445 µs for liboqs 0.15. SHAKE over AES encapsulation at 976 with keys loaded is 334/90 = 3.7 on Zen 5 and 1,171/597 = 2.0 on Cascade Lake. All agree with the README, which states the ratio from encoded keys.
4. **Source.** Read `schedule.rs` and `aes/portable.rs`. They confirm the table key schedule and the table-free, test-only AES.

Not checked: the Lean, Verus and Kani proofs, the timing tests, and any run of the crate.

## Open questions

- Do draft 03 and revision 04 differ in anything that changes outputs? Running `fastfrodo` and kem-agi's programs on the same inputs would settle it.
- What does a bitsliced AES cost in kem-agi's language, with and without the two-round identity? Does it beat the SHAKE sets there?
- Could kem-agi's ARM64 back end emit AESE/AESMC for FrodoKEM-AES instead? That needs an AES operation in the language, and the instructions must be on its DIT list.
- Is 000004's choice to treat seedA as public right for a stealth-payment sender? The answer depends on the protocol, as kem-agi's REVIEW says.

## References

- Parent: [README](../notes/000004-fast-frodokem/README.md), [SOUNDNESS.md](../notes/000004-fast-frodokem/SOUNDNESS.md), [chapter 5](../notes/000004-fast-frodokem/writeup/5-constant-time.md), [bench/RESULTS.md](../notes/000004-fast-frodokem/bench/RESULTS.md), [tools/reload](../notes/000004-fast-frodokem/tools/reload/README.md)
- kem-agi-4-privacy: [spec/kem/README.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/README.md), [spec/kem/REVIEW.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/REVIEW.md), [KemImpl/Frodo/AES.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/KemImpl/Frodo/AES.lean), [KemImpl/RecipientKey.lean](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/KemImpl/RecipientKey.lean)
- FIPS 197; draft-longa-cfrg-frodokem
