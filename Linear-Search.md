# Linear Search

## Overview

**Linear Search** is one of the simplest search algorithms. It checks each element in a list sequentially until it finds the target value or reaches the end.

* Works on **unsorted** and **sorted** arrays.
* Easy to implement, but not efficient for large datasets.

***

## How It Works

1. Start at the first element.
2. Compare it with the target.
3. If it's a match, return the index.
4. Otherwise, move to the next element.
5. Repeat until found or the end of the list is reached.

```javascript
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) return i;
  }
  return -1;
}
```

## Time Complexity

| Case    | Time  |
|---------|-------|
| Best    | O(1)  |
| Average | O(n)  |
| Worst   | O(n)  |

* Best Case: First element is the target
* Worst Case: Target is not present or last element

## Space Complexity

O(1) — Constant space (no extra data structures used)

## When to Use

* Small datasets
* Unsorted data
* Not efficient for large or sorted datasets

## Visualization

See the interactive demo for a visual walkthrough of the algorithm.

# Related Algorithms

* Binary Search
* Jump Search
* Interpolation Search
