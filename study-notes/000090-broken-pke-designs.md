# 000090: Which public-key designs get broken

Source: [notes/000090-broken-pke-designs](../notes/000090-broken-pke-designs/README.md), read at commit a9d52cd52

## What it claims

- **The split.** The note sorts designs by the instance they show an attacker:
  - *generic*: an ordinary instance of a general problem, such as solving equations, decoding or LWE. Ring-LWE and its relatives count as generic.
  - *special*: a disguised easy instance (Rainbow, McEliece), extra information about the secret (SIKE), or a problem invented for the scheme.

  A design is *broken* if an attack runs in polynomial time or is practical on one of its parameter sets. It is *weakened* if it lost 30 bits or has a quasi-polynomial attack. Only classical attacks are counted ([README](../notes/000090-broken-pke-designs/README.md), [tex/method.tex](../notes/000090-broken-pke-designs/tex/method.tex)).
- **The headline.** Across the 125 first-round submissions to NIST 2017, KpqC 2022 and NIST 2023, 37 of 65 special designs (57%) were broken, against 4 of 60 generic ones (7%). Among 478 ePrint proposals from 2005–2025, the figures are 70 of 292 (24%) against 12 of 186 (6%).
- **Hindsight.** Two language models did the grading, and they often knew each design's fate. If every design where a model saw a trapdoor or a hint is called special, the competition rates become 45% and 10%. In 2026, close to a blind test, the seven designs that fell to new attacks were all special. The note calls this inconclusive.
- **Generic does not mean safe** ([tex/failures.tex](../notes/000090-broken-pke-designs/tex/failures.tex)). A third of generic submissions (20 of 60) were broken, weakened or had a protocol flaw. The 14 generic designs that were broken (across both samples) failed in two ways:
  - the problem was easy: six Diffie–Hellman analogues in braid groups, matrices or Drinfeld modules;
  - the parameters were wrong: eight others, such as Lepton, LESS v1 and QC-MDPC with key-revealing decryption failures.

  Protocol flaws are counted apart from breaks. They hit 10 generic and 6 special submissions, for example MQDSS with too few rounds.
- **Limits** ([tex/limits.tex](../notes/000090-broken-pke-designs/tex/limits.tex)):
  - Generic designs are not independent trials. More than half of the generic submissions use lattices, so one problem giving way takes all its schemes with it.
  - Counting Shor's algorithm, proposals are broken at 32% (special) and 24% (generic).
  - On rings the data are silent: generic designs with a ring or extension field broke 10 of 154 times, against 6 of 92 without. No grade-1 design (uniform noisy instances) of 28 was broken, where about two would be expected.
  - Random instances stop being hard in some ranges, for example bounded noise with many samples.
- **Advice** ([tex/advice.tex](../notes/000090-broken-pke-designs/tex/advice.tex)). Use ordinary instances of a well-studied problem, in the range where it has been studied. Treat an added disguise or hint as a new problem unless a reduction ties it to the old one. Leave a margin, and prove the whole scheme at its actual parameters, decryption failures included.

## Where we use it

### epqai (cryptographic agility and hedged privacy for Ethereum against quantum and unforeseen cryptanalytic breaks)

The note bears on which assumptions to hedge with when the threat is an unforeseen classical break. It gives:

- **A base rate.** Instances with a trapdoor or a hint and no reduction fell about half the time in the competitions. Generic ones fell rarely.
- **A test anyone can apply.** Is the instance ordinary, or does it carry a disguise or a hint? Is there a reduction from an older problem? The note's [feature table](../notes/000090-broken-pke-designs/tex/table-features.tex) gives break rates with and without nine such features. The sharpest is the reduction: in the competitions, 39 of 87 designs without one broke, against 2 of 38 with one.
- **A warning about diversity.** Generic designs share a few problems, mostly lattices. A hedge needs assumptions from different families, not just two generic ones.
- **A warning about the remaining risk.** A third of generic submissions (20 of 60) were still broken, weakened or had a protocol flaw, so hedging the assumption is not enough without margins and proofs at real parameters.

The limits matter for a quantum-plus-unforeseen threat model. Quantum attacks are excluded from the count. Counting Shor, the gap shrinks to 32% against 24%. The data also can't show whether the pattern still holds for the newest attacks; the 2026 window is the nearest thing to that. These are population base rates from model-graded data, not the chance that any given standardized scheme breaks. Next step: grade each assumption the project considers with the note's criteria and features. Then check that each hedge pairs different families, not just generic problems.

### kem-agi-4-privacy

The data cover most families that [spec/kem](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/README.md) specifies in Lean. From [code/designs.csv](../notes/000090-broken-pke-designs/code/designs.csv):

| Family | Grade (1–3 generic, 4–5 special) | Outcome |
|---|---|---|
| FrodoKEM | 1 | none |
| CRYSTALS-Kyber, HQC, NTRU Prime, NTRU-HRSS | 2 | none |
| NTRUEncrypt | 2 | weakened (2019) |
| BIKE | 3 | none |
| CSIDH (ePrint 2018/383) | 3 | none |
| Classic McEliece | 4 | weakened (2026, ePrint 2026/1630) |

Kopis, Xiphos and X-Wing are not in the data. So both of the ERC's suites rest on a grade-2 problem (Kyber). The held candidate `0x02` adds a grade-1 problem (FrodoKEM). CSIDH shows as unbroken only because quantum attacks are not counted: the grade is not a quantum-risk measure.

The ERC's "Choosing suites to list" guidance says to pick suites whose security rests on different hard problems ([erc-agile-kem-suites.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/erc/erc-agile-kem-suites.md)). The note adds a second criterion with data behind it: prefer ordinary instances of studied problems over disguised ones. Section 2.2 already demands proofs for each suite. The note's finding that a third of generic submissions were broken, weakened or had a protocol flaw supports asking for those proofs at the specified parameters. Next step: add one sentence citing this split to "Choosing suites to list". Optionally, add a generic/special claim to the KEM descriptor, kept outside its id as other claims are.

### hardness (catalog of hardness assumptions and reductions, with attack-cost estimators and Lean games)

The note gives a dataset to join to a catalog of assumptions. [designs.csv](../notes/000090-broken-pke-designs/code/designs.csv) has 603 rows: design, grade, outcome, attack type and year, an ePrint source, any protocol flaw, and (for proposals) one of 29 families. It also names attacks, with sources, that a catalog or estimator could be checked against: rank-metric attacks on RQC and Ouroboros-R (2026/082), McEliece key recovery (2026/1630), UOV (2026/298), Rainbow (2022/214), SIKE (2022/975). Next step: map each catalog assumption to the CSV's families and list the designs on it with their outcomes, so the catalog carries an attack history beside its estimates.

## What we checked

- **`python3 code/counts.py`** (standard library). Its output is identical to the stored [code/counts.txt](../notes/000090-broken-pke-designs/code/counts.txt) (`diff` empty).
- **Our own recount from designs.csv:**
  - Submissions: 65 special, of which 37 broken (56.9%) and 15 weakened; 60 generic, of which 4 broken (6.7%) and 8 weakened.
  - Proposals: 292 special, 70 broken (24.0%); 186 generic, 12 broken (6.5%).

  This matches the README.
- **The four broken generic submissions** are Lepton, Ouroboros-R, RQC and GCKSign. That is the same list as tex/failures.tex.
- **The README's other figures against counts.txt:** 45% = 37/83 and 10% = 4/42 (hindsight overruled); "a third (20 of 60)"; "more than half … use lattices" = 33 of 60; and 7 of 229 special proposals broken in 2026 against 0 of 174 generic. All match.
- **Not checked.** We did not check the models' grades or the outcomes against the ePrint sources, which means reading about 600 papers. We did not run the Lean recount or `figures.py` (which needs matplotlib).

## Open questions

- How much of the gap is hindsight? The near-blind 2026 window has only seven breaks.
- Does the gap hold for KEMs alone? The CSV has no column separating KEMs from signatures, so a KEM-only rate needs manual tagging.
- Ring versus no ring is unresolved by these data. A hedge that avoids rings is a precaution, not something the data show.
- Quantum attacks would need a separate count for a threat model that includes them.

## References

- Parent: [README](../notes/000090-broken-pke-designs/README.md), [paper](../notes/000090-broken-pke-designs/broken-pke-designs.pdf), [code/README.md](../notes/000090-broken-pke-designs/code/README.md), [code/designs.csv](../notes/000090-broken-pke-designs/code/designs.csv), [code/counts.txt](../notes/000090-broken-pke-designs/code/counts.txt).
- Related parent notes: [000021 ShannonKEM](../notes/000021-shannonkem-from-random-codes/README.md), which follows the note's advice for random codes; [000091 early warning](../notes/000091-monotone-attacks-early-warning/README.md).
- kem-agi-4-privacy: [erc-agile-kem-suites.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/erc/erc-agile-kem-suites.md), [spec/kem/README.md](https://github.com/4w44h9jckz-boop/kem-agi-4-privacy/blob/claude/ethereum-crops-architecture-d2zzrs/spec/kem/README.md).
- Saarinen and Ding on the new Chinese competition: [ePrint 2026/3132](https://eprint.iacr.org/2026/3132), cited by the note and not read by us.
