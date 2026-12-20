---
title: "Proving a QuickHeap correct: 232 proofs, two broken pipelines and a hash code"
date: 2026-12-21
tags: [formal verification, KeY, JML, Java, priority queues]
---

# Proving a QuickHeap correct: 232 proofs, two broken pipelines and a hash code

A priority queue is about as ordinary as a data structure gets. You `push` numbers in and `pop`
out the smallest. It is also exactly the kind of code where an off-by-one in the partitioning
loop stays hidden for years, until one unlucky input sequence shows it. So we set out to prove,
not test, that a Java QuickHeap is correct, with the [KeY](https://www.key-project.org/) theorem
prover and the Java Modeling Language (JML).

The result: two implementations, 232 proof obligations, all of them closed by KeY, with no
assumptions or hand-written rules added to its logic. On the way we learnt more about the
verification *pipeline* than we expected: twice it reported proofs that did not exist, and once a
JVM hash code decided whether a proof went through.

## What is a QuickHeap?

The QuickHeap goes back to Gonzalo Navarro and Rodrigo Paredes (ALENEX 2006, Algorithmica 2010),
and it grows out of a simple question: what if you need the elements of an array in sorted order,
but only one at a time, and you may stop early?

### Incremental quicksort

Quicksort answers "give me everything sorted". It picks a pivot, moves the smaller elements to the
left and the larger ones to the right, and recurses into both sides. If you only want the
*smallest* element, the right side is wasted work: you only need to recurse to the left, until
the leftmost part has a single element.

*Incremental quicksort* does exactly that, with one twist: it remembers the pivots. Every pivot
it places is already at its final sorted position, and everything to its left is smaller. So
the pivot positions go on a stack. When you ask for the next smallest element, the work done so
far is not lost: the top of the stack tells you where the next unsorted segment ends, and only
that segment needs partitioning.

### From sorting to a priority queue

A QuickHeap turns this into a priority queue. The keys live in one array. A stack `s` holds the
positions of the pivots placed so far, with the smallest position on top. Two indices mark the
live part of the array: `first`, the next element to return, and `last`, one past the end.

The figure below follows one `pop` on a small example:

![ClassicQuickHeap during one pop](img/classic-layout.png)

*Shaded cells are pivots, grey cells lie outside the live part, dashed cells are free capacity.*

- **(a)** Two pivots, `9` at position 8 and `5` at position 5, are on the stack. Everything left
  of a pivot is smaller, everything right of it is larger. So the minimum must be in the *bottom
  segment* `a[first..5)`, which holds `3 1 4 2` and has never been sorted.
- **(b)** `pop` partitions only that segment, around a randomly chosen pivot `3`. Now `2 1` sit
  left of it and `4` right of it, and position 3 goes on the stack.
- **(c)** Another round partitions `a[1..3)` around `1`, which lands at `first`. A pivot at
  `first` has nothing smaller to its left, so it *is* the minimum: `pop` returns `1` and moves
  `first` one step right.

Notice what did *not* happen: the elements right of position 5 were never touched. Each `pop`
pays only for the part of the array that can still hold the minimum, and the pivots it places
make later `pop`s cheaper.

`push(x)` works from the other end. A new key belongs to the segment between the two pivots that
enclose it, so it may have to travel left past some pivots. `push` writes `x` into the free slot
at the end and then walks the pivots from right to left. For each pivot larger than `x`, three
keys rotate: the first key right of the pivot moves into `x`'s slot (it still belongs to that
segment), the pivot moves one slot to the right, and `x` takes the pivot's old place. When it
meets a pivot smaller than `x`, `x` is in its segment and `push` stops. The work is proportional to
the number of pivots passed, and each pivot moves just one slot.

The analysis shows an expected amortised cost of O(log n) per operation. In practice QuickHeaps
compete well with binary heaps, because their work is mostly sequential scans over memory.

### The arena layout of SimdQuickHeap

The recent *SimdQuickHeap* by Breitling, Groot Koerkamp and Williams rearranges the same idea for
modern hardware. Instead of one array cut by pivot positions, it keeps the pivots in their own
array, sorted from largest to smallest, and the keys in *buckets*: bucket `b` holds the keys
between `pivots[b]` and `pivots[b-1]`. Bucket 0 holds the largest keys; the last bucket, the
*bottom bucket*, the smallest.

Our `QuickHeap` keeps all buckets in one flat `int` array, the *arena*:

![The flat bucket arena of QuickHeap](img/arena.png)

*Each bucket owns a region of the arena (`bucketStart`, `bucketCap`) and uses its first `lens[b]`
slots; dashed cells are free capacity. Below the arena is the ghost sequence `elems`, which
exists only for the proof and lists the keys bucket by bucket.*

- `push(x)` finds the bucket of `x` by binary search over the pivots and appends `x` to it. If
  the bucket is full, the arena is rebuilt with more room for that bucket.
- `pop` works on the bottom bucket only. It picks a random pivot `p` from it, keeps the keys
  `>= p` in place and moves the smaller ones into a new bottom bucket behind them; `p` becomes a
  new pivot. It repeats until the bottom bucket holds a single key, which is then the minimum.

![One round of pop in QuickHeap](img/split.png)

*One round of `pop`: (a) the bottom bucket is partitioned around `p = 2`; (b) the kept part
`3 4 2` becomes an ordinary bucket, the moved part `1 0` becomes the new bottom bucket, and `2`
is pushed as a pivot. The slot left over at the end is abandoned until the next rebuild.*

The SIMD version vectorises the partitioning and the binary search. We verified the scalar
version: same layout, plain loops. It has much more bookkeeping than the classic design (start,
capacity and length per bucket, rebuilds, abandoned slots), and that bookkeeping is what made it
hard to prove.

## What does "correct" mean here?

A specification only counts if it says what a user actually relies on. Ours is a *functional*
contract: the heap's contents are modelled as a ghost sequence `elems`, which exists only for
the proof, and each operation is described by what it does to that sequence:

```java
/*@ public normal_behavior
  @   requires elems.length > 0;
  @   ensures \dl_seqPerm(\old(elems), \seq_concat(\seq_singleton(\result), elems));
  @   ensures (\forall int i; 0 <= i && i < elems.length; \result <= (\bigint) elems[i]);
  @ also
  @ public exceptional_behavior
  @   requires elems.length == 0;
  @   signals_only IllegalArgumentException;
  @   signals (IllegalArgumentException e) elems == \old(elems);
  @*/
public int pop() { ... }
```

In words: on a non-empty heap, the old contents are a permutation of "the result, followed by
the new contents", and the result is no larger than anything left in the heap. On an empty heap,
`pop` throws and changes nothing. `push(x)` gets the mirror image: the new contents are a
permutation of the old ones plus `x`.

A class invariant then ties the ghost sequence to the real arrays: which slots are in use, that
the pivots are ordered, and that every element lies between its two neighbouring pivots.

Two details make this stronger than it first looks:

- **Real Java integers.** All proofs use Java's integer semantics, overflow included. That
  matters: the pseudo-random pivot choice deliberately relies on `long` wrap-around.
- **No extra trust.** There are no user-defined rules, axioms or `assume` statements. Every
  step is checked by KeY's standard rule base.

## Breaking the proof into small pieces

KeY's automation is strong on small, local goals and drowns on big ones. A direct proof of `pop`
for the arena layout produced hundreds of open goals. The way out was the same every time:
split the code until each piece has a contract KeY can close alone. In the end
`ClassicQuickHeap` had 24 proof obligations and `QuickHeap` 208, most of them small helper
methods and lemmas.

For `ClassicQuickHeap` the split is modest:

![Proof decomposition of ClassicQuickHeap](img/classic-tree.png)

For `QuickHeap` it is not. These are the call trees under `push` and `pop`, with the time each
proof takes. Solid boxes change the state, dashed boxes are lemmas or queries that don't, and
orange marks proofs of five minutes or more:

![Proof decomposition of push in QuickHeap](img/push-tree.png)

![Proof decomposition of pop in QuickHeap](img/pop-tree.png)


A few patterns did most of the work:

**Lemma part, then a small state change.** A step like "insert this key into its bucket" becomes
two methods. A lemma with an empty body states the facts about the *new* state in terms of the
*old* state. A tiny helper then performs the actual writes, and its proof only has to match those
facts. This made `bump`, the step at the heart of `push`, provable after it had resisted for
days.

**Named predicates as atoms.** The invariant is not one big formula but five named predicates:
the shape of the buckets, the ghost offsets, the coupling between ghost sequence and arena, the
pivot ranges, and the floors. When a helper promises `coupled()` and the caller needs
`coupled()`, KeY just matches the names, without unfolding a quantifier.

**Write facts in the shape the goal needs.** This was the most surprising lesson. Two formulas
that are logically equivalent can behave completely differently in KeY. A fact with a guard
(`0 <= i && i < n ==> ...`) may never be instantiated, while the same fact as a one-variable
formula without the guard is picked up at once. A lot of the work was rephrasing true statements
until the prover could use them.

**Keep loops away from global invariants.** Every loop moved into a helper with a local
contract, so the loop invariant never has to carry the whole class invariant.

## Two times the pipeline lied

Every obligation is checked by a *gate*: a script that re-proves every row of a list of
contracts from scratch, and fails unless KeY itself reports each proof as closed. Twice, early
on, that gate reported success for proofs that did not exist.

**Empty proofs.** The first version trusted KeY's command-line mode: exit status 0 plus a saved
proof file meant "proved". But that mode exits with 0 and writes a file even when the proof is
open. Every "closed" proof turned out to be a file of a few kilobytes with *zero* proof steps.
Since then, the gate asks KeY's own `Proof.closed()` and nothing else.

**Unsound helper rules.** For a while, the project's KeY load file contained a few hand-written
rules with range facts about `%` and `>>>`. Two of them were false: `x % m >= 0` does not hold
for a negative `x` in Java, and an unsigned shift by 0 can stay negative. With those rules
loaded, KeY happily "proved" the false contract
`requires -3 < x && x < 0; ensures x % 3 >= 0;`. We deleted the rules and re-proved everything
that had depended on them.

The lesson is the same in both cases. The trusted part of a verification effort is not just the
prover. It includes the scripts and the configuration around it, and the best way to keep that
part small is to let the prover decide closure and to add no rules of your own.

## A hash code in the proof search

Late in the project, something odd happened: the *same* command, with byte-identical sources,
settings and KeY jar, closed a proof in some runs and not in others. The seeded constructor
closed in about 3 out of 4 runs; `bump` in about 1 out of 4.

KeY's parallel prover was the first suspect; turning it off changed nothing. The real cause was
more mundane. Java gives every object an *identity hash code* that differs from run to run, and
some of KeY's internal maps and sets iterate in an order that depends on it. When two rules are
equally good, that order decides which one KeY applies first. Usually it doesn't matter, but in
a large proof it can push the search down a path that runs out of steps.

The fix is one JVM flag: `-XX:hashCode=2` gives every object the same identity hash, which makes
the iteration order, and with it the whole proof search, the same on every run. It costs speed,
between 1.3 and 4 times on large proofs, but every row now either closes every time or never
does. Debugging became much easier as a result: a failing proof fails the same way twice.

## The numbers

| | `ClassicQuickHeap` | `QuickHeap` | Total |
|---|---:|---:|---:|
| Proof obligations | 24 | 208 | 232 |
| Closed | 24 | 208 | 232 |
| Proof steps (rule applications) | 565,239 | 1,938,403 | 2,503,642 |
| Prover time | 0.4 h | 3.7 h | 4.1 h |
| Longest single proof | 288 s (`siftStep`) | 1,153 s (`splitWrite`) | |

![Proof size against runtime for all 232 proofs](img/stats-plot.png)

*Each point is one proof obligation: its runtime in the gate against the number of rule
applications in the saved proof. Both axes are logarithmic.*

The median proof takes a few seconds; a handful of large ones take up to 20 minutes and need a
bigger heap. The whole gate re-proves all 232 rows from scratch, so any change to the code or
the specifications that breaks a proof is caught.

## What is not proved

A proof is only as good as its contract, so to be precise about the limits:

- **Running time** is not specified. The O(log n) bound is a probabilistic, amortised statement,
  outside what KeY proves.
- **The trust base** still includes KeY itself, the JVM, and the library contract of
  `Math.floorMod`, which KeY assumes rather than proves.
- The verified `QuickHeap` implements the scalar layout of SimdQuickHeap, not its SIMD code.

## Takeaways

Full functional verification of a non-trivial, performance-oriented data structure in Java is
feasible today with an automatic prover, but not by pressing a button. Three things made the
difference for us:

1. **Decompose aggressively.** Many small obligations with precise contracts beat one big proof
   every time.
2. **Distrust your pipeline.** Let the prover itself decide what is closed, and add no rules or
   assumptions of your own.
3. **Make the search deterministic.** Otherwise you can't tell a real proof problem from bad
   luck.

The code, specifications, proof gate and a detailed paper on the case study are in the project
repository.
