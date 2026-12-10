# Searching and Sorting

## Searching

| Algorithm | Needs | Best | Average | Worst |
| --- | --- | --- | --- | --- |
| Linear | Nothing | O(1) | O(n) | O(n) |
| Binary | Sorted array | O(1) | O(log n) | O(log n) |
| Interpolation | Sorted, roughly uniform values | O(1) | O(log log n) | O(n) |
| Jump | Sorted array | O(1) | O(√n) | O(√n) |
| Exponential | Sorted array | O(1) | O(log n) | O(log n) |

All use O(1) space when written iteratively.

**Linear search:** check each element in turn; return the index or −1.

**Binary search:** compare with the middle element and discard half.

```c
int binarySearch(const int a[], int n, int key) {
    int low = 0, high = n - 1;
    while (low <= high) {
        int mid = low + (high - low) / 2;
        if (a[mid] == key) return mid;
        if (a[mid] < key) low = mid + 1;
        else high = mid - 1;
    }
    return -1;
}
```

**Interpolation search:** estimate the position from the key's value, as when
opening a phone book near the right letter.

    pos = low + ((key − a[low]) × (high − low)) / (a[high] − a[low])

Loop while `low <= high` and the key lies between `a[low]` and `a[high]`. If
`a[low] == a[high]`, check that one value and stop, to avoid dividing by
zero. Multiply before dividing, and use a wider integer type for the product.
Example: in 2, 4, …, 20 with key 12, pos = 0 + (10 × 9) / 18 = 5, which is
correct on the first probe.

## Sorting summary

| Algorithm | Best | Average | Worst | Space | Stable | In place |
| --- | --- | --- | --- | --- | --- | --- |
| Bubble (with flag) | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | No | Yes |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | No |
| Quick | O(n log n) | O(n log n) | O(n²) | O(log n) | No | Yes |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Yes |
| Counting | O(n + k) | O(n + k) | O(n + k) | O(n + k) | Yes | No |
| Radix | O(d(n + k)) | O(d(n + k)) | O(d(n + k)) | O(n + k) | Yes | No |
| Bucket | O(n + k) | O(n + k) | O(n²) | O(n + k) | Yes | No |

**Stable** means equal elements keep their original order. **In place** means
O(1) extra memory beyond the recursion stack. No comparison sort can beat
Ω(n log n) in the worst case.

## Bubble sort

Compare adjacent pairs and swap those out of order. Each pass carries the
largest remaining element to the end.

```c
void bubbleSort(int a[], int n) {
    for (int i = 0; i < n - 1; i++) {
        int swapped = 0;
        for (int j = 0; j < n - i - 1; j++)
            if (a[j] > a[j + 1]) { swap(&a[j], &a[j + 1]); swapped = 1; }
        if (!swapped) break;          /* already sorted */
    }
}
```

Without the `swapped` flag the best case is O(n²).

## Selection sort

Find the minimum of the unsorted part and swap it into the next position.
Always n(n−1)/2 comparisons, but at most n − 1 swaps.

Trace for 12, 29, 25, 8, 32, 17, 40:

| Pass | Minimum | Array after the swap |
| --- | --- | --- |
| 1 | 8 | 8, 29, 25, 12, 32, 17, 40 |
| 2 | 12 | 8, 12, 25, 29, 32, 17, 40 |
| 3 | 17 | 8, 12, 17, 29, 32, 25, 40 |
| 4 | 25 | 8, 12, 17, 25, 32, 29, 40 |
| 5 | 29 | 8, 12, 17, 25, 29, 32, 40 |
| 6 | 32 | 8, 12, 17, 25, 29, 32, 40 |

For descending order, select the maximum instead (flip the comparison).

## Insertion sort

Take each element in turn as the key, shift the larger sorted elements one
place right, and drop the key into the gap.

```c
void insertionSort(int a[], int n) {
    for (int i = 1; i < n; i++) {
        int key = a[i], j = i - 1;
        while (j >= 0 && a[j] > key) { a[j + 1] = a[j]; j--; }
        a[j + 1] = key;
    }
}
```

Fast on small or nearly sorted input.

## Merge sort

Divide and conquer:

1. If the array has fewer than two elements, return.
2. Split it into a left half of ⌊n/2⌋ elements and a right half of ⌈n/2⌉.
3. Sort each half recursively.
4. Merge: repeatedly copy the smaller front element of the two halves; then
   copy what is left. Take from the left half on ties to stay stable.

Recurrence: T(n) = 2T(n/2) + O(n), so O(n log n) in every case. One merge of
n elements makes at most n − 1 comparisons; for n a power of two the whole
sort makes at most n log₂ n − n + 1.

## Quick sort

1. Choose a pivot.
2. Partition: move smaller elements to its left and larger to its right. The
   pivot is now in its final position.
3. Sort the two sides recursively.

Lomuto partition, last element as pivot:

```c
int partition(int a[], int low, int high) {
    int pivot = a[high], i = low - 1;
    for (int j = low; j < high; j++)
        if (a[j] <= pivot) swap(&a[++i], &a[j]);
    swap(&a[i + 1], &a[high]);
    return i + 1;
}
void quickSort(int a[], int low, int high) {
    if (low < high) {
        int p = partition(a, low, high);
        quickSort(a, low, p - 1);
        quickSort(a, p + 1, high);
    }
}
```

The worst case, O(n²), occurs when the pivot is always the smallest or
largest element, for example sorted input with a first or last pivot. A
middle, random, or median-of-three pivot avoids it in practice. Hoare
partition uses two indices moving inward and makes fewer swaps.

## Heap sort

Build a max-heap in O(n). Then repeatedly swap the root with the last element
of the heap, shrink the heap by one, and sift the new root down.

## Counting sort

For integers in a range of size k: count each value, turn the counts into
running totals (final positions), then place elements by scanning the input
from the end to keep stability.

## Radix sort

For non-negative integers with d digits:

1. Find the maximum to get d.
2. For each digit from least significant to most, sort by that digit with a
   stable counting sort (k = 10). Missing digits count as 0.

It only works because each pass is stable. Linear when d and k are small
relative to n. Handle negatives by sorting them separately or by offsetting.

## Which sort to use

| Situation | Choice |
| --- | --- |
| Small or nearly sorted input | Insertion sort |
| General purpose, in memory | Quick sort |
| Stability or guaranteed O(n log n) needed | Merge sort |
| Guaranteed O(n log n) with O(1) space | Heap sort |
| Linked list | Merge sort |
| Integers in a small range | Counting or radix sort |
| Writes are expensive | Selection sort |
| Real code | The language's library sort |
