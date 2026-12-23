# 000010: A framework for threshold protocols with linear openings

Source: [notes/000010-single-framework](../notes/000010-single-framework/README.md), read at commit a9d52cd52

## What it claims

The note splits a threshold protocol into three parts. A *source* holds the shared secrets (key and presignatures). An *online program* computes from public values the next linear map to open. An *MPC layer* opens those maps. Each step of the security argument is proved once, in Lean, at the interfaces between the parts ([README](../notes/000010-single-framework/README.md), [paper](../notes/000010-single-framework/paper.pdf)). The parts that our repos need:

- **Realization.** The note claims that the parties' protocol, over ideal openings and a random oracle, realizes with zero error one machine that runs the program ([RunMain.lean](../notes/000010-single-framework/lean/Frm/RunMain.lean)). The echo on one-time slots, the check of the approval and the run-once rule are each needed: drop one and some program has error at least $1-1/|\mathbb K|$. A session takes $d+1$ rounds on a one-time slot and $d$ on a reusable one.
- **Down to one signer.** If a simulator can produce all opened values from the public key, the public part of the presignature, the input and the scheme's output, the ideal execution reduces to a game of the single-party scheme, with error $n\varepsilon$ ([StdKeyAt.lean](../notes/000010-single-framework/lean/Frm/StdKeyAt.lean)). With no public part the target is EUF-CMA. With a public part it is a weaker "game with presignatures". The table of instances gives BLS (key only, one opening $xH(m)$, $\varepsilon=0$), Schnorr, ECDSA ($\varepsilon=t/(p-1)$, with $t=4$ for P-256 and secp256k1), LWE decryption with flooding, UOV and MAYO, and LMS and XMSS. LMS and XMSS form the *selection* class: a hidden randomizer is opened first, and its hash with the message selects table entries. That case is proved for one tree with a dealer. It ends in a game where every leaf signs once, in an order the adversary picks, which the note does not bound ([SOUNDNESS.md, instances](../notes/000010-single-framework/SOUNDNESS.md#instances)).
- **Who counts as having signed.** On a reusable slot an input is accepted once *one* honest member of an allowed set approves it. On a one-time slot, *every* honest member of some allowed set has to approve it. Approvals add up across sessions unless inputs carry a session identifier. The note places these games at TS-UF-0 (reusable), TS-UF-1 and TS-UF-4 (one-time) of Bellare, Tessaro and Zhu, and says its games are weaker than theirs: $f$ parties may be corrupt rather than $T-1$.
- **Late signer sets and resets.** Suppose a one-time value has at most $n_h$ holders, of which $f$ are corrupt and $e$ can have their session state rolled back. The note claims that any $T$ holders may then use it if $2T-n_h>f+e$, with no bulletin board or log. The bound is sharp. For any numbers that violate it, the worst placement opens a slot on two inputs ([LateExact.lean](../notes/000010-single-framework/lean/Frm/LateExact.lean)), and for Schnorr this gives a forgery ([LateForge.lean](../notes/000010-single-framework/lean/Frm/LateForge.lean)). At $f=T-1$ the condition forces $n_h=T$ and $e=0$.
- **ROS and early commitments.** If $R$ is public before the message, ROS breaks Schnorr ([SigRos.lean](../notes/000010-single-framework/lean/Frm/SigRos.lean)). A stored seed opened after the message restores a reduction, losing $q(q_H+q+1)/p$ ([SigSeed.lean](../notes/000010-single-framework/lean/Frm/SigSeed.lean)). FROST-like protocols with local nonces reduce to one interactive machine only when a dealer shares the key (Theorem 13).
- **Extensions.** Resharing opens the key under a mask, and the old parties keep their shares. With derived keys $x+\tau$, the BLS and Fiat–Shamir game is won at once unless the hash input includes the derived key or the tweak. If it includes the derived key, the game reduces to EUF-CMA on pairs of tweak and message. For BLS this is argued, not proved ([KeyRelGame.lean](../notes/000010-single-framework/lean/Frm/KeyRelGame.lean)).
- **Adaptive corruption.** The realization theorem survives adaptive corruption, but the MPC layer is the obstacle. Shamir openings in the field are adaptively secure only if no public image of a single share exists. For openings in a group, such as $kP$, a simulator would have to compute discrete logarithms ([AdWallAllInst.lean](../notes/000010-single-framework/lean/Frm/AdWallAllInst.lean)).
- **Limits.** Shares, masks, pads and tags are ideal or come from a trusted dealer. The note analyses no protocol for generating keys or presignatures. It says nothing about output delivery, identifiable abort, or strong or one-more unforgeability. A scheme that uses the same hash in preprocessing and online (LMS, XMSS, FAEST) must separate the two domains (assumption A3 in [SOUNDNESS.md](../notes/000010-single-framework/SOUNDNESS.md)).

## Where we use it

### tsign (private: threshold signing and signature aggregation for Ethereum, classical and post-quantum)

The note bears on three questions in this area:

- **A single proof route.** It gives one route for proving a threshold signer secure against a game of the single-party scheme. The route is the same for classical schemes (BLS, Schnorr, ECDSA) and for hash-based selection schemes. In each case the work left is a simulator for the opened values.
- **Quorum sizes for one-time values.** It answers how large a quorum must be so that a one-time value (nonce, presignature, one-time key) serves one message when an untrusted coordinator picks the signers late and some honest parties can be rolled back. The answer is a sharp inequality with a Lean proof that it cannot be relaxed.
- **Choice of game.** It shows how the rule for counting signers ("at approval", the weakest of the three in [note 000001](../notes/000001-threshold-ml-dsa)) and the number of corruptions place a protocol in the Bellare–Tessaro–Zhu levels.

In general terms, the note covers the online phase only. Any dealer-free design still needs its own argument for key generation and presignatures. Selection schemes with several trees are also outside the proved case. The note's network is asynchronous, with an untrusted coordinator, and its resets roll back session state but not approvals. A design built on another model has to map onto these definitions before it can use the theorems.

Next step: write tsign's online phases as source, program and layer. Then test each against the conditions of the decidable test ([ArrDef.lean](../notes/000010-single-framework/lean/Frm/ArrDef.lean)) and Proposition 16 of the paper, and list each premise that does not hold.

### eth-blind-gas (public)

[eth-blind-gas](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/README.md) issues tickets with threshold blind BLS. A Commonware Feldman–Desmedt DKG makes the key, with a quorum of $n-\lfloor(n-1)/3\rfloor$. Each issuer answers $S_i=x_i\cdot B$ for the blinded requests recorded on chain. Each partial answer is checked with a pairing against that issuer's public share, and committees reshare ([03-issuance.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/03-issuance.md)). The framework applies as follows:

- **What fits.** BLS is the note's evaluation class: a key-only, reusable slot with one opening and $\varepsilon=0$. It needs no echo and one round, and needs no bound on holders even with late signer sets. The issuers' answer $x\cdot B$ is exactly that opening. Given a dealt key and a layer that realizes the opening resource, the committee therefore behaves like one machine that answers $x\cdot B$ on accepted inputs.
- **Over-issuance, in the note's terms.** This is our reading, not the note's. Issuance section 1 measured $n/t$ times the paid tickets when issuers counted only their own answers. With answers limited to recorded requests, each answered once, the count was exact. This matches the note's rule that a reusable slot accepts an input on one honest approval, and that approvals add up unless the input carries a session identifier. The purchase record on chain acts as that identifier, and it gives every issuer the same view of what is approved.
- **What does not fit.** The note proves only three layers: Shamir openings with ideal tags and consistency checks, MAC openings and sums. Partials checked by pairing against public shares are not one of them, so that layer needs its own argument. The DKG is outside the note's scope. Blind signatures need one-more unforgeability, which the note explicitly does not give. The published shares $\mathrm{pk}_i=x_i g_2$ are public images of single shares, so the adaptive results do not apply. The opening is also in a group, where the note shows the discrete-log obstacle. In total, the note supports a static-corruption, dealt-key statement and no more.
- **Resharing.** The note's resharing also leaves old parties with working shares. This agrees with the measurement in issuance section 3.3 that an old quorum still signs. The note offers no forward security here.
- **Derived keys.** One sharing could serve several key windows as $x+\tau$. The note's condition is that the hash input names the derived key. The ticket message already does this, since $m$ contains $\chi$, which hashes $\mathrm{keccak256}(\mathrm{pk})$ ([01-ticket.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/01-ticket.md)). The note's result is EUF-CMA on pairs and is argued for BLS. It is not one-more unforgeability.
- **Blind Schnorr (entry `0x02`).** The note's ROS result concerns threshold Schnorr, not blind Schnorr. It does not replace that entry's one-session-at-a-time rule.

Next step: in [08-threats.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/08-threats.md), state the committee's security claim as "static corruption, dealt key, one blind-BLS signer on recorded requests". List one-more unforgeability, the DKG and adaptive corruption as open.

### Other repos

The note's LWE-decryption and ElGamal rows concern threshold decryption. They do not bear on kem-oob-mpc, which spreads masked ciphertexts over servers, or on kem-agi-4-privacy. The note has no direct bearing on pzkp, pgloc, hardness or epqai.

## What we checked

- `./check.sh quick` in the note folder (Python only) passed all six stages in 3 s: text, figures, Lean names cited in the text, recursion, generated table and stored records. Lean is not installed here, so no proof was replayed.
- **Counts.** `lean/claims.txt` lists 383 names under `Claims` and 617 under `Evidence`, as the README says. The `.lean` files other than `Claims.lean` and `Evidence.lean` come to 96,979 lines (README: "about 97,000").
- **The quorum condition.** We wrote a brute-force script (scratch, not in the repo). It takes $n_h\le8$, all $T$, $f<T$ and $e$, puts the corrupt and resettable parties together, and asks whether two $T$-sets can meet only inside them. This happens exactly when $2T-n_h\le f+e$: 660 cases, no mismatch. At $f=T-1$ the condition held only for $n_h=T$, $e=0$. For 2-of-3 the smallest safe quorum is 3, which matches the `overlap` rule in note 000006. This checks the counting, not the protocol.
- **ECDSA $t=4$.** For secp256k1 and P-256 we checked $n<p<2n$. So $r=x\bmod n$ can come from $x$ and $x+n$, and each $x$ from $\pm k$: at most four nonces per $r$, as claimed. The second $x$ exists only when $x<p-n$, a fraction $2^{-127.7}$ (secp256k1) and $2^{-129.9}$ (P-256) of values.

## Open questions

- The full Lean build (`./check.sh full`, 20 to 45 minutes on 12 cores) was not run. The theorems rest on the stored records in [results/](../notes/000010-single-framework/results/).
- Can the realization statement plus an exact count of recorded requests give one-more unforgeability for threshold blind BLS? The note leaves this case out.
- Adaptive security for committees that publish verification shares, as BLS committees do for blame.
- A bound for the selection game with leaves in adversarial order and several trees. The note points to [note 000011](../notes/000011-bitcoin-upgrade/appendices/g-many-keys.md) for one family.

## References

- Parent: [README](../notes/000010-single-framework/README.md), [SOUNDNESS.md](../notes/000010-single-framework/SOUNDNESS.md), [paper.pdf](../notes/000010-single-framework/paper.pdf), [lean/claims.txt](../notes/000010-single-framework/lean/claims.txt).
- Cited by the parent: Bellare, Tessaro, Zhu, [ePrint 2022/833](https://eprint.iacr.org/2022/833); Kelsey, Lang, Lucks, [ePrint 2022/241](https://eprint.iacr.org/2022/241); Groth, Shoup, [ePrint 2021/1330](https://eprint.iacr.org/2021/1330) and [2022/506](https://eprint.iacr.org/2022/506); ROS, [ePrint 2020/945](https://eprint.iacr.org/2020/945); PRAWNS, [ePrint 2026/2142](https://eprint.iacr.org/2026/2142).
- eth-blind-gas: [03-issuance.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/03-issuance.md), [01-ticket.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/01-ticket.md), [02-schemes.md](https://github.com/4w44h9jckz-boop/eth-blind-gas/blob/claude/amazing-turing-v0iugy/docs/spec/02-schemes.md).
