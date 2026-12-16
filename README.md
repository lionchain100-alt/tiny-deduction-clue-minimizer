# A unique solution can still have a redundant clue

This small, executable deduction lesson distinguishes two claims: exactly one arrangement fits all clues, and every clue is necessary to reach that arrangement. They are not equivalent. It enumerates six possible orders of three fictional people and finds every inclusion-minimal clue subset that identifies one order.

I maintain Riddle List. This original example was prepared with AI assistance. Ada, Bo, Cy and the entire clue set are invented; this repository contains no live puzzle answers, copied game content, or private application code. The [Murdle comparison guide](https://riddlelist.com/games-like/murdle/) is context for readers comparing deduction formats, not evidence that any listed publisher uses this algorithm.

## Work the example before running it

Start with six possible orders: ABC, ACB, BAC, BCA, CAB and CBA. Here A, B and C stand for Ada, Bo and Cy.

“Ada before Bo” keeps ABC, ACB and CAB. “Bo before Cy” keeps ABC, BAC and BCA. Their intersection is only ABC, so those two clues identify one arrangement. Delete either clue and three arrangements remain. This pair is both unique and irredundant.

Now add “Ada before Cy.” ABC still is the only answer, but the new clue is already implied by the original two. Deleting it changes nothing. A unique result is therefore insufficient evidence for the stronger claim that every clue is needed.

## What the program returns

`survivors(names)` filters all six arrangements. `irredundant(names)` first requires uniqueness, then removes each clue in turn and checks that multiple arrangements return. `minimal_subsets(names)` enumerates all subsets rather than reporting one order-dependent greedy reduction.

Minimal means inclusion-minimal here: no retained clue can be deleted. It does not automatically mean the smallest number of clues among every possible irredundant subset. The distinction matters when comparing two reduction methods.

The supplied five clues all agree with ABC. They include two positional clues, “Ada is first” and “Cy is last,” so a reader can inspect alternative ways to identify the same world. The program makes no claim about solving arbitrary natural-language clues, puzzle quality, difficulty, fairness, or the design of any commercial game.

## Run locally

Save the complete source below as `clue_minimizer.py` and run `python clue_minimizer.py` with Python 3.10 or later. It uses only the standard library, reads no files, makes no network requests and writes nothing.

The checks include an independently written six-world truth table, the transitive-clue counterexample, and all 32 subsets of the five-clue vocabulary. Passing these finite checks supports this toy model only. In a larger puzzle, a solver can still be wrong because its rule encoding omitted a condition.

## Extend with care

Add a new predicate only after writing its meaning in plain language and checking its truth table over the six worlds. A more complicated story does not justify inventing an answer or assuming a clue has only one interpretation. If two interpretations survive, make that uncertainty visible.

No license is asserted for any linked game. The example is a standalone teaching resource, independent of those publishers.

## Complete tested source

```python
"""A six-world deduction exercise, not a solver for a published daily game."""
from itertools import permutations, combinations
import unittest

PEOPLE = ('Ada', 'Bo', 'Cy')
WORLDS = tuple(permutations(PEOPLE))
CLUES = {
    'Ada before Bo': lambda w: w.index('Ada') < w.index('Bo'),
    'Bo before Cy': lambda w: w.index('Bo') < w.index('Cy'),
    'Ada before Cy': lambda w: w.index('Ada') < w.index('Cy'),
    'Ada is first': lambda w: w[0] == 'Ada',
    'Cy is last': lambda w: w[-1] == 'Cy',
}

def survivors(names):
    return tuple(w for w in WORLDS if all(CLUES[n](w) for n in names))

def irredundant(names):
    """Unique, and deleting any retained clue admits multiple worlds."""
    names = tuple(names)
    return len(survivors(names)) == 1 and all(
        len(survivors(names[:i] + names[i+1:])) > 1 for i in range(len(names)))

def minimal_subsets(names):
    """Return every inclusion-minimal unique subset, not one arbitrary greedy result."""
    names = tuple(names)
    return tuple(s for size in range(len(names)+1)
                 for s in combinations(names, size) if irredundant(s))

class Checks(unittest.TestCase):
    def test_independent_two_clue_truth_table(self):
        a, b = 'Ada before Bo', 'Bo before Cy'
        self.assertEqual(survivors(()), WORLDS)
        self.assertEqual(survivors((a,)), (('Ada','Bo','Cy'),('Ada','Cy','Bo'),('Cy','Ada','Bo')))
        self.assertEqual(survivors((b,)), (('Ada','Bo','Cy'),('Bo','Ada','Cy'),('Bo','Cy','Ada')))
        self.assertEqual(survivors((a,b)), (('Ada','Bo','Cy'),))
        self.assertTrue(irredundant((a,b)))

    def test_redundant_transitive_clue(self):
        names = ('Ada before Bo','Bo before Cy','Ada before Cy')
        self.assertEqual(len(survivors(names)), 1)
        self.assertFalse(irredundant(names))
        self.assertIn(names[:2], minimal_subsets(names))

    def test_exhaustive_subsets_against_world_set_intersection(self):
        names = tuple(CLUES)
        tables = {n: set(w for w in WORLDS if CLUES[n](w)) for n in names}
        count = 0
        for size in range(len(names)+1):
            for subset in combinations(names,size):
                expected = set(WORLDS)
                for n in subset: expected &= tables[n]
                self.assertEqual(set(survivors(subset)), expected)
                if irredundant(subset):
                    self.assertEqual(expected, {('Ada','Bo','Cy')})
                    for n in subset:
                        self.assertGreater(len(survivors(tuple(x for x in subset if x != n))),1)
                count += 1
        self.assertEqual(count,32)

if __name__ == '__main__':
    unittest.main()
```
