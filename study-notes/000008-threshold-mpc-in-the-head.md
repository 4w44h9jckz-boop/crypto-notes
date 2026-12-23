# 000008: Threshold signatures under the verifiers of MQOM and SDitH

Source: [notes/000008-threshold-mpc-in-the-head](../notes/000008-threshold-mpc-in-the-head/README.md), read at commit a9d52cd52

## What it claims

The note runs Potluck, the threshold protocol of [note 000006](../notes/000006-faest/README.md), on MQOM 3.0 and SDitH 3.0. These are MPC-in-the-head signatures in round 3 of NIST's process for additional signatures. The note claims that verifiers, key formats and signature formats stay unchanged, because both schemes already hash the message last. Holders presign in an honest-majority MPC. A quorum of at least $t$ then signs in two rounds, each signer sending about 2 kB to each recipient. Each presignature serves one message ([README](../notes/000008-threshold-mpc-in-the-head/README.md), [paper](../notes/000008-threshold-mpc-in-the-head/paper.pdf)). The main claims:

- **Selection signatures.** The note defines a class of signers with two steps. $\mathsf{Pre}(\mathsf{sk})$ gives $(\mathsf{pub},a,x)$. $\mathsf{Fin}$ hashes the message with a value derived from $(\mathsf{pub},a)$ to get a challenge, then outputs a public function of that and of $\phi_{\mathsf{ch}}(x)$, where $\phi_{\mathsf{ch}}$ is linear over $\mathbb F_{2^{128}}$. The hidden value $a$ is 64 bytes in both schemes, with min-entropy 256 bits for MQOM and 384 for SDitH. It stays secret until a quorum agrees on the message, which blocks the birthday search that one-round signing allows. The note says Mirath and RYDE also fit.
- **The theorem** (Theorem 2). An adversary controls the coordinator and up to $t-1$ parties, fixed in advance. With ideal preprocessing and single use, forgery reduces to a game "pre" against one signer that publishes $\mathsf{pub}$ before the message, plus terms for digests, the PRF and MACs. This step idealizes no hash. Then, with the last hashes as random oracles, $\mathsf{Adv}^{\textsf{pre}}\le\mathsf{Adv}^{\textsf{euf-nma}}+\varepsilon_{\mathsf{zk}}+q_{\mathsf p}(q+q_{\mathsf p})(2^{-\kappa}+d\,2^{-\gamma})$. For $q_{\mathsf p}\le2^{64}$ the last term is below $(q+q_{\mathsf p})2^{-190}$.
- **Concrete bounds.** These are at level 1, with AES as an ideal cipher and classical calls counted. MQOM's key-only forgery comes from Theorem 5.1 of its specification. Its correlated-tree variant rests on partial-guessing one-wayness, a 2026 assumption of Feneuil and Rivain. SDitH's key-only forgery is assumed, since its specification only announces a proof. Summed for MQOM fast with correlated trees, the bound stays below 1 for $q'\le2^{124}$ cipher calls and $q\le2^{64}$ hash calls. The levels above 1 use Rijndael with 256-bit blocks, which the MPC does not cover.
- **Keys.** The MPC checks a tag shared with the key, so a corrupt holder cannot enter a shifted share. Alternatively, an owner may deal an existing key to the group once and keep signing alone, if that owner is never corrupted.
- **Single use.** The rules are a trusted log, a fixed quorum, or quorums with $2|Q|\ge m+t$. All rules need durable records that are never rolled back, and a timeout releases nothing. The note calls the third rule a case of the quorum condition in [note 000010](../notes/000010-single-framework/README.md).
- **Compact tables.** For correlated trees the coordinator stores sums per depth rather than nodes: 137 entries instead of 4,336 for MQOM fast.
- **Cost.** Measured per party, at the default trade-off, with fast sets and correlated trees:

  | | presign rounds | traffic | LAN | WAN |
  |---|--:|--:|--:|--:|
  | MQOM fast, 2-of-3 | 137 | 10.5 MB | 0.06 s | 3.5 s |
  | MQOM fast, 3-of-5 | 185 | 14.3 MB | 0.15 s | 4.9 s |
  | FAEST′ EM-128f, 2-of-3 | 200 | 13.0 MB | 0.08 s | 5.2 s |

  Online signing is about 3 ms on a LAN and 53 ms on the WAN between signers that talk directly. A coordinator doubles the message delays. An MQOM fast signature is 3,316 bytes. A presignature takes 6.3 kB at the coordinator and 453 bytes at a signer. Any single party can halt presigning without being identified.
- **Proofs and code.** The Lean proofs replace the MPC with an ideal functionality and count calls, not time. In the Rust code, the signer, verifier, two rounds and interpolation are proved equal to their Lean models; the rest is tested. The [Python schemes](../notes/000008-threshold-mpc-in-the-head/code/schemes/) match the teams' known answers.

## Where we use it

### tsign (private: threshold signing and signature aggregation for Ethereum, classical and post-quantum)

The note bears on threshold post-quantum signing in which the verifier and the signature stay exactly those of a candidate standard. It gives:

- **Two more assumption families.** MQ and syndrome decoding, beside FAEST′, which needs a changed verifier.
- **A generic theorem.** The selection-signature theorem applies to any signer of that shape, and its proof idealizes no hash in the MPC step.
- **Custody.** The owner-dealt option suits keys that already exist.
- **Measured costs.** Rounds, traffic and storage, as above.

In general terms, it inherits Potluck's limits: an honest majority among at least $2t-1$ parties, static corruption, no identifiable abort, and megabytes per presignature. It is also limited to level 1, and SDitH's unforgeability is an assumption.

Next step: put threshold MQOM and SDitH, threshold FAEST′ and the lattice options of note 000001 side by side in one table. Give for each the presign and online cost, signature size, whether the verifier is unchanged, the trust bound and the assumption family.

### eth-blind-gas (public)

The analysis in the [000006 study note](000006-faest.md#eth-blind-gas-public) carries over, with one gain. The survey's generic threshold route ([pq-blind-signatures.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/notes/pq-blind-signatures.md), section 3.5) wants a threshold signature with the standard verification equation. Threshold MQOM gives exactly that, with no change to the verifier. The costs per ticket would be:

- **MPC.** 10.5 MB and 137 rounds per party at 2-of-3. In batches of 16 on the WAN, the records give 499 ms per presignature ([mqom.md](../notes/000008-threshold-mpc-in-the-head/rust/results/mqom.md)).
- **Trust bound.** An honest majority, against the roughly two-thirds collusion bound of today's threshold BLS committee.
- **Proof.** A zero-knowledge proof of knowledge of a 3,316-byte MQOM signature inside the ticket.

The survey's section 6 already covers MPC-in-the-head blinding of hash-and-sign schemes. This note adds the threshold issuer, not blindness.

### pzkp and hardness (private)

- **pzkp** (post-quantum zero-knowledge proofs for private transfers): only the [Lean seed-tree theorems](../notes/000008-threshold-mpc-in-the-head/lean/Selection/Spec/Seeds/) bear on it. They bound how far an opening of a seed tree is from uniform, under multi-key pseudorandomness or an ideal cipher, and that is part of the zero-knowledge argument of any MPC- or VOLE-in-the-head proof with seed trees. The threshold protocol itself does not bear on pzkp.
- **hardness** (catalog of hardness assumptions and reductions): gets candidate entries. These are partial-guessing one-wayness, a 2026 assumption; key-only forgery of MQOM from MQ over $\mathbb F_{16}$, through the specification's Theorem 5.1; and key-only forgery of SDitH, which is assumed. Lemma 11 of the paper relates keys from key generation to uniform instances.

## What we checked

- **Quick check.** `./check.sh quick` passed all six stages in 73 s: text, generated tables and sums, the Python known-answer tests of MQOM and SDitH, short Python tests and stored records.
- **Cost script.** `python3 code/costs.py` reproduced [costs.out](../notes/000008-threshold-mpc-in-the-head/code/costs.out) byte for byte in 1.3 s.
- **Traffic.** The traffic column is S-boxes at 18 bits plus other products. For MQOM fast-ct, 3.77 M S-boxes come to 8.48 MB, plus 0.04 MB, giving 8.5 MB. For FAEST′, 3.38 M S-boxes come to 7.6 MB, plus 2.78 MB, giving 10.4 MB. Both match the README.
- **Table sizes.** For MQOM fast, `mqom.py` has $\tau=17$ trees of $2^8$ leaves. The compact table is $1+17\cdot8=137$ entries. The plain table is $1+17\cdot(1+2+\dots+128)=4{,}336$. Both are as claimed.
- **Last term of the bound.** For MQOM, $2^{64}(2^{-256}+2\cdot2^{-256})=3\cdot2^{-192}=2^{-190.4}$, below $2^{-190}$. For SDitH, $2^{64}\cdot2^{-384}=2^{-320}$.
- **Measured figures.** The README's presign figures match the rows of [mqom.md](../notes/000008-threshold-mpc-in-the-head/rust/results/mqom.md) with round price `low`, the default. These rows give 137 rounds, 10.5 MB, 58.3 ms and 3.55 s for 2-of-3; 185 rounds, 14.3 MB and 4.85 s for 3-of-5; and 6.31 kB stored. The other settings trade traffic for rounds: 8.78 MB with 345 rounds, or 19.7 MB with 98.
- **Not run.** The Rust build and demo, Lean, and the symbolic-model search.

## Open questions

- Threshold signing at levels 3 and 5 needs Rijndael-256 in the MPC. The note does not cover it.
- All constants count classical calls. The note gives no quantum bound for this protocol.
- Key-only forgery for SDitH and partial-guessing one-wayness for correlated MQOM trees are young assumptions. How much should a committee key rest on them?
- Does the selection-signature theorem, with its eight conditions in Section 7 of the paper, cover any scheme beyond MPC-in-the-head? Note 000010 treats LMS and XMSS separately.

## References

- Parent: [README](../notes/000008-threshold-mpc-in-the-head/README.md), [SOUNDNESS.md](../notes/000008-threshold-mpc-in-the-head/SOUNDNESS.md), [paper.pdf](../notes/000008-threshold-mpc-in-the-head/paper.pdf), [code/costs.out](../notes/000008-threshold-mpc-in-the-head/code/costs.out), [rust/README.md](../notes/000008-threshold-mpc-in-the-head/rust/README.md#single-use).
- Related notes: [000006](../notes/000006-faest/README.md), [000010](../notes/000010-single-framework/README.md), [000001](../notes/000001-threshold-ml-dsa).
- Cited by the parent: Feneuil and Rivain on partial-guessing one-wayness, [ePrint 2026/615](https://eprint.iacr.org/2026/615); Kelsey, Lang, Lucks, [ePrint 2022/241](https://eprint.iacr.org/2022/241); Threshold Raccoon, [ePrint 2024/184](https://eprint.iacr.org/2024/184); Half-Tree, [ePrint 2022/1431](https://eprint.iacr.org/2022/1431); Feneuil et al., [ePrint 2026/1125](https://eprint.iacr.org/2026/1125).
- eth-blind-gas: [pq-blind-signatures.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/notes/pq-blind-signatures.md).
