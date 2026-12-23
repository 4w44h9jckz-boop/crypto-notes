# 000088: Unconditional key agreement at a concrete size

Source: [notes/000088-unconditional-key-agreement-concrete](../notes/000088-unconditional-key-agreement-concrete/README.md), read at commit a9d52cd52

## What it claims

- **The result.** The note claims a key agreement where Alice and Bob together use 2^43 two-input gates and random bits to agree on a 128-bit key. Any circuit that tells the key from random with advantage above 2^−40 needs 7% more gates. The proof uses no hardness assumption and no random oracle, and the eavesdropper keeps the whole transcript ([README](../notes/000088-unconditional-key-agreement-concrete/README.md)).
- **How.** Alice publishes a 253 GB random string. Each party reads values at secret addresses in one pass. They find common values in public and hash them into a seed, then repeat twenty times, each round masked by the previous seed. Eve seems to need twenty passes. Per bit of the string:

  | Who | Gates per bit |
  |---|---|
  | Alice and Bob together | 4.34 |
  | What the note proves Eve needs | 4.65 |
  | The best attack circuit the note knows | 33 |

- **The proof.** It cuts any small circuit into two halves across fewer wires than inputs and shows the halves must take turns. It needs a bisection bound for cubic graphs at this size, from [note 000216](../notes/000216-cubic-bisection-tree-bound/README.md).
- **Limits, in the note's words.** "Seven percent is worthless as protection." A computer with random-access memory avoids passes and reads less than a thousandth of the string. Charging one gate per bit sent would erase the 7%. The proved margin grows to 15.6% from size 2^50 and 25% from 2^87. The note expects the true gap to be several times, but a cut-based proof cannot show that.
- **The companion, [000020](../notes/000020-unconditional-pke/README.md).** It proves an unbounded but tiny gap, n·(log n)^c, for public-key encryption. It applies only at astronomically large n, is capped near (log n)^(1/400), and also falls to random-access memory.
- **Lean.** It proves the 7%, 15.6% and 25% for a close variant of the protocol (19 stages instead of 20 at 2^43), with no hypotheses. The attacks are not formalized ([lean/README.md](../notes/000088-unconditional-key-agreement-concrete/lean/README.md)).

## Where we use it

### epqai (cryptographic agility and hedged privacy for Ethereum against quantum and unforeseen cryptanalytic breaks)

The note bears on how far "unconditional" can go when the goal is privacy that survives any future cryptanalysis. It gives a firm negative at a concrete size:

- The best proved unconditional key agreement has a 7% gap.
- It needs a 253 GB public string.
- It holds only against circuits, and a machine with random-access memory breaks it cheaply.

So there is no usable unconditional replacement for the public-key step by which two strangers agree on a key, and the note offers no route to one. For an Ethereum privacy design, unconditional protection can only come from tools that need no key agreement over a public channel, such as secret sharing among parties who don't all collude, or one-time pads from a secret already shared. The first key exchange between two parties still has to rest on a computational assumption, so hedging across assumptions (see [our note on 000024](000024-eitherkem-decoding-or-lwe.md)) remains necessary. The note does not change any design. It closes off a hope, which is useful to record. Next step: none beyond citing it where the limits of unconditional tools are discussed.

### hardness (catalog of hardness assumptions and reductions, with attack-cost estimators and Lean games)

Low relevance. The note proves an average-case circuit lower bound for an explicit function at a concrete size: 4.7N gates from length 2^44 and 5N from 2^65, in Lean as `CircuitLowerBound`. It is a reference point for "what can be proved with no assumption", not an assumption to catalog.

### kem-agi-4-privacy

Not relevant: nothing here is a KEM a protocol could carry.

## What we checked

- **`python3 code/protocol/costs.py`** (standard library, 0.1 s). Its output is identical to [expected/costs.txt](../notes/000088-unconditional-key-agreement-concrete/code/protocol/expected/costs.txt):
  - public string 253 GB, other messages 13 MB;
  - the parties' size is 4.344 q (coins 1, two passes 3.184);
  - a circuit attack costs at most 33.44 q = 7.699 n gates;
  - a random-access attack reads 185 MB, 0.073% of the string, in about 2^33.7 bit operations.
- **`python3 code/protocol/check_ranges.py`** (standard library, 1.9 s). Its output is identical to [expected/check_ranges.txt](../notes/000088-unconditional-key-agreement-concrete/code/protocol/expected/check_ranges.txt) and ends in "All conditions hold." For the first range, 2^43 to 2^44, it gives a gap of 1.0700 with advantage 2^−40.003. Its last column, the gap if the transcript counted toward the size, is 0.8698, below 1. That agrees with the README's remark that charging for communication erases the 7%.
- **Our own arithmetic.** q = 2,024,995,719,168 bits is 253.1 GB. 4.344·q = 8.797·10^12, which is 2^43 to within 0.006%. 4.65 / 4.344 = 1.070. 185 MB / 253.1 GB = 0.073%. 33.44 / 4.344 = 7.7, the README's "several times".
- **Not run.** The Lean check takes about three processor hours, so we skipped it. We did not run the C programs in `collisions` and `monotone`.

## Open questions

- Does any concrete unconditional result survive a random-access machine? The note says no for this protocol, and 000020 says the same for its scheme.
- Is the true gap near the best attack (about 7.7 times), as the note guesses? A cut-based proof cannot show it.

## References

- Parent: [README](../notes/000088-unconditional-key-agreement-concrete/README.md), [paper](../notes/000088-unconditional-key-agreement-concrete/unconditional-key-agreement-concrete.pdf), [code/README.md](../notes/000088-unconditional-key-agreement-concrete/code/README.md), [code/protocol](../notes/000088-unconditional-key-agreement-concrete/code/protocol/README.md), [lean/README.md](../notes/000088-unconditional-key-agreement-concrete/lean/README.md).
- Related parent notes: [000020 unconditional PKE](../notes/000020-unconditional-pke/README.md), [000089 constant depth](../notes/000089-unconditional-pke-constant-depth/README.md), [000081 quantum-secure Merkle puzzles](../notes/000081-quantum-secure-merkle-puzzles/README.md), [000216 cubic bisections](../notes/000216-cubic-bisection-tree-bound/README.md).
