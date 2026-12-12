# Sliding Window — Visual Patterns

Sliding window is a family of techniques for processing a contiguous range while avoiding a full recalculation for every possible range.

The shared model is:

```text
items:  0   1   2   3   4   5   6
            [ left .... right ]
```

The window owns the items from `left` through `right`, inclusive. Each item should usually enter once and leave once, giving `O(n)` time.

## 1. Fixed-size window

The window width is always `k`.

```text
start:  [ 0   1   2 ]  3   4   5
next:     0  [ 1   2   3 ]  4   5
next:     0   1  [ 2   3   4 ]  5
```

Movement is synchronized: add the new right item and remove the item that falls off the left.

```python
window += items[right]
window -= items[right - k]
```

Recognition cues:

- “Subarray or substring of length `k`.”
- “Every consecutive block of `k` items.”
- Maximum, minimum, sum, average, or count over a fixed-length range.

## 2. Variable-size window — longest valid range

The right pointer expands the window. The left pointer moves only when the window violates a constraint.

```text
expand:       [ left ........ right -> ]
invalid:      [ left ........ right    ]
shrink:          [ left -> ... right    ]
record length after the window is valid again
```

Generic shape:

```python
left = 0

for right in range(len(items)):
    add(items[right])

    while window_is_invalid():
        remove(items[left])
        left += 1

    best = max(best, right - left + 1)
```

Recognition cues:

- “Longest contiguous range that satisfies...”
- “At most `k`...”
- “No more than `k` distinct values.”
- “Without repeating...”

## 3. Variable-size window — shortest valid range

The right pointer expands until the window becomes valid. Then the left pointer removes items aggressively while validity remains true.

```text
expand:       [ left ........ right ]  valid
shrink:          [ left -> ..... right ]  still valid
shrink:             [ left -> .. right ]  no longer valid
record the smallest valid window seen
```

Generic shape:

```python
left = 0

for right in range(len(items)):
    add(items[right])

    while window_is_valid():
        best = min(best, right - left + 1)
        remove(items[left])
        left += 1
```

Recognition cues:

- “Shortest or minimum-length contiguous range that satisfies...”
- “Find the smallest window containing...”
- “At least a target amount,” when the window condition is monotonic.

## 4. Frequency and constraint windows

The window mechanics stay the same; the state tracks counts rather than only a sum.

```text
window state:
counts = { value: frequency inside [left, right] }

add right   -> counts[right] += 1
remove left -> counts[left] -= 1
```

Common constraint state includes:

- Number of distinct values.
- Frequency of each character.
- Number of replacements or mismatches.
- Required counts that have been satisfied.

The important question is not “what is the window?” but “what small state is sufficient to decide whether the current window is valid?”

## 5. Monotonic deque window — optional advanced variant

For some fixed-size windows, especially when repeatedly asking for the maximum or minimum, a deque keeps candidates in useful order.

```text
window moves right ->

deque front = best current candidate
deque back  = weaker candidates that can be discarded
```

This is still a moving window, but the supporting data structure is a monotonic deque instead of a scalar or frequency map.

## Decision guide

```text
Is the range contiguous?
├─ No  -> Sliding window may not be the right pattern.
└─ Yes
   ├─ Is the length fixed at k?
   │  └─ Fixed-size window.
   └─ Is there a validity constraint?
      ├─ Need the longest valid range -> expand, shrink while invalid.
      ├─ Need the shortest valid range -> expand, shrink while valid.
      └─ Need counts or distinct values -> add frequency/constraint state.
```

## Complexity

When `left` and `right` only move forward, each item is added and removed at most once:

- Time: `O(n)`.
- Space: `O(1)` for a few scalar values, or `O(k)` / `O(alphabet)` for frequency state.
- A monotonic deque also gives `O(n)` time because each item enters and leaves the deque at most once.

The pattern is not automatically valid for every sum problem. Variable-size sum windows usually require a monotonic condition, such as positive numbers; negative numbers can break the expand/shrink reasoning.
