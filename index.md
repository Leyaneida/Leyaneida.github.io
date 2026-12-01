---
title: Leyan Eida | C++ Portfolio
---

# Hi, I'm Leyan Eida 👋

I'm an Artificial Intelligence Engineering student at **Bahçeşehir University**. This portfolio brings together eight C++ labs from **CMP2003 – Data Structures & Algorithms (2026–2027)**. Each link opens the code for that lab.

[My GitHub profile](https://github.com/Leyaneida)

## CMP2003 labs

| Lab | Topic | What I built | Code |
|:---:|---|---|:---:|
| 1 | Git Introduction | I practiced the Git workflow by committing my C++ review exercises and pushing them to GitHub. | [View](https://github.com/Leyaneida/Leyaneida.github.io/tree/main/labs/lab01-git-introduction) |
| 3 | Complexity Analysis | I compared how the running time changed as I increased the input size and connected the results to Big-O. | [View](https://github.com/Leyaneida/Leyaneida.github.io/tree/main/labs/lab03-complexity-analysis) |
| 4 | Array List | I worked on inserting, removing, and finding values in an array list. Removing an item meant shifting the values after it. | [View](https://github.com/Leyaneida/Leyaneida.github.io/tree/main/labs/lab04-array-list) |
| 5 | Linked List | I worked with nodes and pointers to insert, delete, and copy elements in a singly linked list. | [View](https://github.com/Leyaneida/Leyaneida.github.io/tree/main/labs/lab05-linked-list) |
| 6 | Array-Based Linked List & Recursion | I used array indices to connect list elements and practiced recursion by checking palindromes and printing values in reverse. | [View](https://github.com/Leyaneida/Leyaneida.github.io/tree/main/labs/lab06-array-linked-list-recursion) |
| 7 | Stacks & Queues | I practiced stack and queue operations and used a stack to check whether brackets were balanced. | [View](https://github.com/Leyaneida/Leyaneida.github.io/tree/main/labs/lab07-stacks-queues) |
| 8 | Searching & Hashing | I compared sequential, binary, and interpolation search and explored how a hash table locates a key. | [View](https://github.com/Leyaneida/Leyaneida.github.io/tree/main/labs/lab08-searching-hashing) |
| 9 | Sorting | I worked on selection and insertion sort, then practiced the merge step of merge sort and the partition step of quicksort. | [View](https://github.com/Leyaneida/Leyaneida.github.io/tree/main/labs/lab09-sorting) |

## My Big-O cheat sheet

| Operation | Time | What I learned |
|---|---|---|
| Search an unsorted array list | O(n) worst case | The matching value might be the last one I check. |
| Insert at the front of an array list | O(n) | Existing elements shift one position to the right. |
| Insert at the head of a linked list | O(1) | I only need to update the new node's link and the head pointer. |
| Push or pop a linked stack | O(1) | Both operations act on the top node. |
| Search a sorted array with binary search | O(log n) | Each comparison cuts the remaining search range roughly in half. |
| Look up a key in a chained hash table | O(1) on average, O(n) worst case | With well-distributed keys and a bounded load factor, chains stay short on average. If all keys land in one bucket, lookup can scan the whole chain. |

| Sorting algorithm | Best case | Worst case |
|---|:---:|:---:|
| Selection sort | O(n²) | O(n²) |
| Insertion sort | O(n) | O(n²) |
| Merge sort | O(n log n) | O(n log n) |
| Quicksort | O(n log n) | O(n²) |

## My favorite lab

My favorite was **Lab 8 – Searching & Hashing** because I could connect it to our FindFast student-index project. The trickiest part was understanding how a lookup still finds the right student when two IDs land in the same bucket. Working with separate chaining helped me see why the length of that chain affects search time.