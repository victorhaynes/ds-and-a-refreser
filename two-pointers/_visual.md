# Two Pointers — Visual Patterns

Two pointers is best understood by the relationship between the pointers, not by one implementation template.

## 1. Same iterable, same direction

Both pointers move forward through one sequence, usually at different speeds or with different jobs.

```text
items:  a   b   c   d   e   f
            slow
                    fast ->
```

Common roles:

- Read/write pointers: keep valid items on the left while scanning with the other pointer.
- Slow/fast pointers: detect cycles or compare different movement speeds.
- A left boundary and a scan pointer: maintain a processed prefix.

Recognition cues:

- One pass through a single iterable.
- The already-processed prefix should be compacted, filtered, or summarized.
- The pointers never need to move backward.

## 2. Different iterables, one pointer per iterable

Each pointer advances through its own sequence.

```text
first:   a   c   e   g   i
         ^
second:  b   d   f   h   j
         ^
```

Typical movement:

```text
if first[i] is smaller:  advance i
otherwise:               advance j
```

Recognition cues:

- Two sorted sequences must be compared or merged.
- Progress in one iterable can eliminate future candidates from that iterable.
- The answer depends on the relative order of two streams.

## 3. Opposing pointers, same iterable

One pointer starts at the left and the other at the right. They move toward each other.

```text
items:  a   b   c   d   e   f   g
        L ->                 <- R
```

Typical movement:

```python
while left < right:
    inspect(items[left], items[right])
    move one or both pointers inward
```

Recognition cues:

- The sequence is sorted or can be sorted without losing the needed information.
- The answer depends on a pair of values or the ends of a range.
- Moving one pointer can eliminate a group of impossible pairs.

## One-line decision rule

```text
same iterable, forward scan  -> same-direction pointers
two sequences                -> one pointer per iterable
same iterable, compare ends  -> opposing pointers
```

All three forms rely on the same proof idea: pointer movement permanently eliminates work that cannot produce a better or valid answer.
