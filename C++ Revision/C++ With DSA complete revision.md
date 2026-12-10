# 1. C++ Data Structures Revision markdown

## Table of Contents

- [C++ + Data Structures — Quick Complete Revision](#c--data-structures--quick-complete-revision)
  - [0. Overall Revision Sequence](#0-overall-revision-sequence)
- [PART A — C++ FUNDAMENTALS](#part-a--c-fundamentals)
  - [1. Basic C++ Program](#1-basic-c-program)
- [2. Variables and Data Types](#2-variables-and-data-types)
- [3. Constants](#3-constants)
- [4. Input and Output](#4-input-and-output)
  - [`cout`](#cout)
  - [`cin`](#cin)
  - [Multiple Values](#multiple-values)
  - [`getline()`](#getline)
  - [Failed extraction and the leftover newline](#failed-extraction-and-the-leftover-newline)
- [5. Operators](#5-operators)
  - [Arithmetic Operators](#arithmetic-operators)
  - [Relational Operators](#relational-operators)
  - [Logical Operators](#logical-operators)
  - [Increment / Decrement](#increment--decrement)
  - [Integer limits and evaluation rules](#integer-limits-and-evaluation-rules)
- [6. Type Casting](#6-type-casting)
- [7. Conditional Statements](#7-conditional-statements)
  - [`if`](#if)
  - [`if-else`](#if-else)
  - [`else-if`](#else-if)
  - [Nested `if`](#nested-if)
- [8. `switch`](#8-switch)
- [9. Loops](#9-loops)
  - [`for`](#for)
  - [`while`](#while)
  - [`do-while`](#do-while)
  - [`break`](#break)
  - [`continue`](#continue)
- [PART B — FUNCTIONS](#part-b--functions)
  - [10. Function Declaration and Definition](#10-function-declaration-and-definition)
- [11. Pass by Value](#11-pass-by-value)
- [12. Pass by Reference](#12-pass-by-reference)
- [13. Function Overloading](#13-function-overloading)
  - [A minimal function template](#a-minimal-function-template)
- [PART C — ARRAYS](#part-c--arrays)
  - [14. One-Dimensional Array](#14-one-dimensional-array)
- [15. Find Maximum](#15-find-maximum)
- [16. Reverse an Array](#16-reverse-an-array)
- [17. Two-Dimensional Array](#17-two-dimensional-array)
- [PART D — STRINGS](#part-d--strings)
  - [18. Basic String](#18-basic-string)
  - [Common String Operations](#common-string-operations)
  - [Compare](#compare)
  - [Reverse String](#reverse-string)
- [PART E — POINTERS](#part-e--pointers)
  - [19. Pointer Basics](#19-pointer-basics)
- [20. Pointer Modification](#20-pointer-modification)
- [21. Dynamic Memory](#21-dynamic-memory)
  - [Ownership and lifetime](#ownership-and-lifetime)
- [PART F — STRUCTURES](#part-f--structures)
  - [22. `struct`](#22-struct)
- [PART G — OOP](#part-g--oop)
  - [23. Class and Object](#23-class-and-object)
- [24. Constructor](#24-constructor)
- [25. Destructor](#25-destructor)
- [26. Inheritance](#26-inheritance)
- [27. Polymorphism](#27-polymorphism)
  - [Function Overriding](#function-overriding)
  - [Abstraction and safe polymorphic destruction](#abstraction-and-safe-polymorphic-destruction)
- [PART H — STL](#part-h--stl)
  - [28. `vector`](#28-vector)
  - [Empty containers and checked indexing](#empty-containers-and-checked-indexing)
- [29. `pair`](#29-pair)
- [30. `stack`](#30-stack)
- [31. `queue`](#31-queue)
- [32. `priority_queue`](#32-priority_queue)
- [33. `set`](#33-set)
- [34. `map`](#34-map)
- [PART I — TIME COMPLEXITY](#part-i--time-complexity)
  - [35. Big-O Quick Revision](#35-big-o-quick-revision)
- [PART J — RECURSION](#part-j--recursion)
  - [36. Basic Recursion](#36-basic-recursion)
- [37. Factorial](#37-factorial)
  - [Valid numeric domains and finite-width answers](#valid-numeric-domains-and-finite-width-answers)
- [38. Fibonacci](#38-fibonacci)
- [PART K — SEARCHING](#part-k--searching)
  - [39. Linear Search](#39-linear-search)
- [40. Binary Search](#40-binary-search)
- [PART L — SORTING](#part-l--sorting)
  - [41. Bubble Sort](#41-bubble-sort)
- [42. Selection Sort](#42-selection-sort)
- [43. Insertion Sort](#43-insertion-sort)
- [44. STL Sorting](#44-stl-sorting)
- [PART M — LINKED LIST](#part-m--linked-list)
  - [45. Node Structure](#45-node-structure)
- [46. Create and Traverse Linked List](#46-create-and-traverse-linked-list)
- [47. Insert at Beginning](#47-insert-at-beginning)
- [48. Insert at End](#48-insert-at-end)
- [49. Delete First Node](#49-delete-first-node)
- [50. Doubly Linked List](#50-doubly-linked-list)
- [PART N — STACK](#part-n--stack)
  - [51. Stack Using Array](#51-stack-using-array)
- [52. Stack Applications](#52-stack-applications)
- [53. Balanced Parentheses](#53-balanced-parentheses)
- [PART O — QUEUE](#part-o--queue)
  - [54. Queue Using STL](#54-queue-using-stl)
- [55. Circular Queue](#55-circular-queue)
  - [A bounded circular queue with full/empty checks](#a-bounded-circular-queue-with-fullempty-checks)
- [PART P — TREES](#part-p--trees)
  - [56. Binary Tree Node](#56-binary-tree-node)
- [57. Tree Traversals](#57-tree-traversals)
- [58. Preorder](#58-preorder)
- [59. Inorder](#59-inorder)
- [60. Postorder](#60-postorder)
- [61. Level Order](#61-level-order)
  - [Empty trees, duplicate keys, and traversal scope](#empty-trees-duplicate-keys-and-traversal-scope)
- [PART Q — BINARY SEARCH TREE](#part-q--binary-search-tree)
  - [62. BST Property](#62-bst-property)
  - [Insert in BST](#insert-in-bst)
- [63. BST Search](#63-bst-search)
- [PART R — HEAP](#part-r--heap)
  - [64. Min Heap / Max Heap](#64-min-heap--max-heap)
- [PART S — HASHING](#part-s--hashing)
  - [65. `unordered_map`](#65-unordered_map)
- [PART T — GRAPHS](#part-t--graphs)
  - [66. Graph Representation](#66-graph-representation)
- [67. BFS](#67-bfs)
- [68. DFS](#68-dfs)
- [PART U — GREEDY](#part-u--greedy)
  - [69. Greedy Approach](#69-greedy-approach)
- [PART V — DYNAMIC PROGRAMMING](#part-v--dynamic-programming)
  - [70. DP Basic Idea](#70-dp-basic-idea)
- [PART W — MUST-KNOW ALGORITHM COMPLEXITIES](#part-w--must-know-algorithm-complexities)
- [PART X — EXAM-FRIENDLY COMPLEXITY CHEAT SHEET](#part-x--exam-friendly-complexity-cheat-sheet)
- [PART Y — HIGH-VALUE C++ CODE PATTERNS](#part-y--high-value-c-code-patterns)
  - [Swap](#swap)
  - [Maximum / Minimum](#maximum--minimum)
  - [Sort](#sort)
  - [Reverse](#reverse)
  - [Find](#find)
  - [Binary Search](#binary-search)
  - [Maximum Element](#maximum-element)
  - [Minimum Element](#minimum-element)
- [FINAL RAPID REVISION MAP](#final-rapid-revision-map)
- [C++ + DSA — QUICK COMPLETE REVISION](#c--dsa--quick-complete-revision)
  - [**Only New / Weakly Covered / Practically Important Parts**](#only-new--weakly-covered--practically-important-parts)
- [1. IMPORTANT C++ STL — ADVANCED PRACTICAL REVISION](#1-important-c-stl--advanced-practical-revision)
  - [1.1 `multiset`](#11-multiset)
- [2. `deque`](#2-deque)
- [3. `lower_bound()` and `upper_bound()`](#3-lower_bound-and-upper_bound)
- [4. STL Algorithms You Should Know](#4-stl-algorithms-you-should-know)
- [5. Custom Sorting](#5-custom-sorting)
  - [Lambda Comparator](#lambda-comparator)
  - [Comparator and range prerequisites](#comparator-and-range-prerequisites)
- [6. `auto` and Structured Binding](#6-auto-and-structured-binding)
- [7. Custom `priority_queue`](#7-custom-priority_queue)
- [8. Bitwise Operators](#8-bitwise-operators)
  - [8.1 AND](#81-and)
- [9. XOR — VERY IMPORTANT](#9-xor--very-important)
  - [9.1 Find Number Appearing Once](#91-find-number-appearing-once)
- [10. Bit Manipulation Patterns](#10-bit-manipulation-patterns)
  - [Check kth Bit](#check-kth-bit)
  - [Set kth Bit](#set-kth-bit)
  - [Clear kth Bit](#clear-kth-bit)
  - [Toggle kth Bit](#toggle-kth-bit)
  - [Remove Lowest Set Bit](#remove-lowest-set-bit)
  - [Count Set Bits](#count-set-bits)
  - [Check Power of 2](#check-power-of-2)
- [11. Exception Handling — `try-catch`](#11-exception-handling--try-catch)
- [12. Trees — IMPORTANT ADVANCED REVISION](#12-trees--important-advanced-revision)
  - [12.1 Important Tree Terms](#121-important-tree-terms)
- [13. Height of Binary Tree](#13-height-of-binary-tree)
- [14. Count Nodes](#14-count-nodes)
- [15. Count Leaf Nodes](#15-count-leaf-nodes)
- [16. Sum of Tree Nodes](#16-sum-of-tree-nodes)
- [17. Diameter of Binary Tree](#17-diameter-of-binary-tree)
- [18. BST Deletion](#18-bst-deletion)
- [19. Lowest Common Ancestor — Binary Tree](#19-lowest-common-ancestor--binary-tree)
- [20. BST LCA](#20-bst-lca)
- [21. Iterative Tree Traversals](#21-iterative-tree-traversals)
  - [Iterative Inorder](#iterative-inorder)
- [22. Tree View Concepts](#22-tree-view-concepts)
- [23. Graphs — ADVANCED REVISION](#23-graphs--advanced-revision)
- [24. Weighted Graph](#24-weighted-graph)
- [25. Cycle Detection — Undirected Graph](#25-cycle-detection--undirected-graph)
- [26. Cycle Detection — Directed Graph](#26-cycle-detection--directed-graph)
- [27. Topological Sort](#27-topological-sort)
  - [Kahn's Algorithm — BFS](#kahns-algorithm--bfs)
- [28. Dijkstra's Algorithm](#28-dijkstras-algorithm)
  - [Shortest paths, infinity, and connectivity](#shortest-paths-infinity-and-connectivity)
- [29. Bellman-Ford](#29-bellman-ford)
- [30. Floyd-Warshall](#30-floyd-warshall)
- [31. Minimum Spanning Tree — MST](#31-minimum-spanning-tree--mst)
- [32. Kruskal's Algorithm](#32-kruskals-algorithm)
- [33. DSU — Disjoint Set Union](#33-dsu--disjoint-set-union)
  - [33.1 DSU Implementation](#331-dsu-implementation)
- [34. Prim's Algorithm](#34-prims-algorithm)
- [35. DP — ADVANCED REVISION](#35-dp--advanced-revision)
- [36. 1D DP Pattern](#36-1d-dp-pattern)
- [37. 0/1 Knapsack](#37-01-knapsack)
- [38. Space-Optimized Knapsack](#38-space-optimized-knapsack)
  - [Capacity direction and empty answers](#capacity-direction-and-empty-answers)
- [39. Coin Change — Minimum Coins](#39-coin-change--minimum-coins)
- [40. Longest Common Subsequence — LCS](#40-longest-common-subsequence--lcs)
- [41. Longest Increasing Subsequence — LIS](#41-longest-increasing-subsequence--lis)
- [42. Grid DP](#42-grid-dp)
- [43. DP Recognition](#43-dp-recognition)
- [44. Backtracking](#44-backtracking)
- [45. Generate All Subsets](#45-generate-all-subsets)
- [46. Generate Permutations](#46-generate-permutations)
- [47. N-Queens — Core Pattern](#47-n-queens--core-pattern)
  - [Complete recursion using the preceding safety check](#complete-recursion-using-the-preceding-safety-check)
- [48. Searching — Additional Useful STL Patterns](#48-searching--additional-useful-stl-patterns)
  - [`find`](#find-1)
  - [Binary Search](#binary-search-1)
- [49. Merge Sort](#49-merge-sort)
- [50. Quick Sort — Partition Pattern](#50-quick-sort--partition-pattern)
- [51. Linked List — Important Missing Patterns](#51-linked-list--important-missing-patterns)
  - [Reverse Linked List](#reverse-linked-list)
- [52. Find Middle of Linked List](#52-find-middle-of-linked-list)
- [53. Detect Cycle in Linked List](#53-detect-cycle-in-linked-list)
- [54. Graph Shortest Path — Unweighted Graph](#54-graph-shortest-path--unweighted-graph)
- [55. Connected Components](#55-connected-components)
- [56. Bipartite Graph](#56-bipartite-graph)
- [57. C++ References and `const` — Practical Advanced Usage](#57-c-references-and-const--practical-advanced-usage)
  - [`const` Reference Parameter](#const-reference-parameter)
- [58. `nullptr`](#58-nullptr)
- [59. `static_cast`](#59-static_cast)
- [60. Important `string` Functions Not Previously Covered](#60-important-string-functions-not-previously-covered)
- [61. `unordered_set`](#61-unordered_set)
- [62. `map` vs `unordered_map` vs `set` vs `multiset`](#62-map-vs-unordered_map-vs-set-vs-multiset)
- [63. Useful STL Container Summary](#63-useful-stl-container-summary)
- [64. Important Algorithm Selection Cheat Sheet](#64-important-algorithm-selection-cheat-sheet)
- [65. Final High-Value Complexity Revision](#65-final-high-value-complexity-revision)
- [66. Compact Mental Map](#66-compact-mental-map)
- [C++ + DSA — QUICK COMPLETE REVISION](#c--dsa--quick-complete-revision-1)
  - [**Only New / Not-Yet-Properly-Covered Topics**](#only-new--not-yet-properly-covered-topics)
- [1. STL — `list`](#1-stl--list)
  - [Declaration & Initialization](#declaration--initialization)
  - [Important Operations](#important-operations-1)
  - [Insert / Erase](#insert--erase)
  - [List-Specific Functions](#list-specific-functions)
- [2. `forward_list`](#2-forward_list)
- [3. `array`](#3-array)
- [4. `multimap`](#4-multimap)
- [5. `tuple`](#5-tuple)
- [6. STL Iterators](#6-stl-iterators)
- [7. `erase()` + Iterator Pattern](#7-erase--iterator-pattern)
- [8. Mathematics for DSA](#8-mathematics-for-dsa)
- [9. Digit Extraction](#9-digit-extraction)
- [10. Count Digits](#10-count-digits)
- [11. Sum of Digits](#11-sum-of-digits)
- [12. Reverse a Number](#12-reverse-a-number)
- [13. Palindrome Number](#13-palindrome-number)
- [14. Check Prime Number — Efficient Version](#14-check-prime-number--efficient-version)
- [15. Print All Prime Numbers up to `N`](#15-print-all-prime-numbers-up-to-n)
- [16. Sieve of Eratosthenes](#16-sieve-of-eratosthenes)
- [17. Sieve — Store Only Prime Numbers](#17-sieve--store-only-prime-numbers)
- [18. GCD — Euclid's Algorithm](#18-gcd--euclids-algorithm)
- [19. Recursive GCD](#19-recursive-gcd)
- [20. LCM](#20-lcm)
- [21. Print All Divisors](#21-print-all-divisors)
- [22. Prime Factors](#22-prime-factors)
- [23. Prime Factorisation](#23-prime-factorisation)
- [24. Smallest Prime Factor — SPF](#24-smallest-prime-factor--spf)
- [25. Armstrong Number](#25-armstrong-number)
- [26. Power / Exponentiation](#26-power--exponentiation)
  - [Simple Power](#simple-power)
- [27. Fast Exponentiation](#27-fast-exponentiation)
- [28. Modular Arithmetic](#28-modular-arithmetic)
- [29. Modular Multiplication](#29-modular-multiplication)
- [30. Modular Exponentiation](#30-modular-exponentiation)
- [31. Modular Inverse](#31-modular-inverse)
- [32. Fast Power — Recursive Version](#32-fast-power--recursive-version)
- [33. Square Root](#33-square-root)
  - [Using `sqrt()`](#using-sqrt)
- [34. Integer Square Root](#34-integer-square-root)
- [35. Perfect Square](#35-perfect-square)
- [36. Even / Odd Using Bitwise](#36-even--odd-using-bitwise)
- [37. Power of Two](#37-power-of-two)
- [38. Number of Set Bits](#38-number-of-set-bits)
- [39. Trailing Zeros in Binary](#39-trailing-zeros-in-binary)
- [40. Highest Set Bit](#40-highest-set-bit)
- [41. XOR — Missing Practical Patterns](#41-xor--missing-practical-patterns)
  - [XOR from `1` to `n`](#xor-from-1-to-n)
- [42. Missing Number Using XOR](#42-missing-number-using-xor)
- [43. Count Factors / Number of Divisors](#43-count-factors--number-of-divisors)
- [44. Sum of Divisors](#44-sum-of-divisors)
- [45. Factorial](#45-factorial)
- [46. Factorial Modulo `MOD`](#46-factorial-modulo-mod)
- [47. Trailing Zeros in Factorial](#47-trailing-zeros-in-factorial)
- [48. Combination — `nCr` Basic Formula](#48-combination--ncr-basic-formula)
- [49. Fibonacci — Iterative](#49-fibonacci--iterative)
- [50. Mathematical Coding Patterns — Quick Recall](#50-mathematical-coding-patterns--quick-recall)
  - [Digit Problems](#digit-problems)
  - [Divisor Problems](#divisor-problems)
  - [Prime Problems](#prime-problems)
  - [GCD / LCM](#gcd--lcm)
  - [Exponentiation](#exponentiation)
  - [Bit Tricks](#bit-tricks)
- [51. Useful C++ Mathematical Functions](#51-useful-c-mathematical-functions)
- [52. `abs()` and Overflow Awareness](#52-abs-and-overflow-awareness)
- [53. Ceiling Division](#53-ceiling-division)
- [54. Overflow-Safe Midpoint](#54-overflow-safe-midpoint)
- [55. `INT_MAX`, `LLONG_MAX`](#55-int_max-llong_max)
- [56. Important Missing C++ Utility — `stringstream`](#56-important-missing-c-utility--stringstream)
- [57. Fast I/O](#57-fast-io)
- [58. `list` vs `vector` — Quick Selection](#58-list-vs-vector--quick-selection)
- [59. Mathematics + DSA Tool Selection](#59-mathematics--dsa-tool-selection)
- [60. Ultra-Quick Mathematics Formula Sheet](#60-ultra-quick-mathematics-formula-sheet)
- [61. Final New-Topic Revision Map](#61-final-new-topic-revision-map)
- [Original user requests](#original-user-requests)

---

Examples are independent unless explicitly continued. Use a C++17-capable compiler for structured bindings, std::gcd/std::lcm, and init-statements; compiler-specific features are labeled. Snippets omit repeated standard headers/using declarations and main where the focus is an operation. Raw-pointer/tree snippets use the Node definition from their own part, not another part’s incompatible Node.



<a id="c--data-structures--quick-complete-revision"></a>

# C++ + Data Structures — Quick Complete Revision

<a id="0-overall-revision-sequence"></a>

## 0. Overall Revision Sequence

We’ll revise in this order:

1. **C++ Fundamentals**
2. **Input/Output & Operators**
3. **Decision Making & Loops**
4. **Functions**
5. **Arrays & Strings**
6. **Pointers & References**
7. **Structures, Classes & Objects**
8. **OOP Concepts**
9. **STL Basics**
10. **Time & Space Complexity**
11. **Recursion**
12. **Searching**
13. **Sorting**
14. **Linked Lists**
15. **Stacks**
16. **Queues**
17. **Circular Queue & Deque**
18. **Trees & Binary Trees**
19. **BST**
20. **Heap / Priority Queue**
21. **Hashing**
22. **Graphs**
23. **Graph Traversals**
24. **Greedy Algorithms**
25. **Dynamic Programming Basics**
26. **Important Exam Code Patterns**


> **▶ How to read the output blocks:** every `▶ Console output` block was produced by actually compiling and running the snippet with **g++ 6.3 (MinGW, `-std=c++14`)**. Fragments were placed inside `int main()` after `#include <bits/stdc++.h>` / `using namespace std;`; when a fragment needs earlier variables, a tree/list/graph, or keyboard input, the *Sample* line above the output states exactly what was supplied (any print statement added only to show the result is named there too). Output is shown exactly as printed — many snippets print no final newline, and `cout << a << b` prints values with no space between them.

---

<a id="part-a--c-fundamentals"></a>

# PART A — C++ FUNDAMENTALS

<a id="1-basic-c-program"></a>

## 1. Basic C++ Program

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello C++";
    return 0;
}

// Output: Hello C++
```

**▶ Console output:**
```text
Hello C++
```

### Important Parts

- `#include <iostream>` → input/output library
- `using namespace std;` → allows `cout`, `cin`, etc.
- `main()` → program execution starts here
- `return 0;` → successful termination

---

<a id="2-variables-and-data-types"></a>

# 2. Variables and Data Types

A variable stores a value in memory.

```cpp
int age = 20;
float price = 99.5f;
double pi = 3.14159;
char grade = 'A';
bool passed = true;
string name = "Kunal";

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

### Common Data Types

| Type | Example |
|---|---|
| `int` | `10` |
| `float` | `10.5f` |
| `double` | `10.567` |
| `char` | `'A'` |
| `bool` | `true` / `false` |
| `string` | `"Hello"` |

### Declaration vs Initialization

```cpp
int x;       // Declaration
x = 10;      // Assignment

int y = 20;  // Declaration + initialization

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

---

<a id="3-constants"></a>

# 3. Constants

A constant cannot normally be modified after initialization.

```cpp
const int MAX = 100;

// MAX = 200;  // Error
```

---

<a id="4-input-and-output"></a>

# 4. Input and Output

<a id="cout"></a>

## `cout`

```cpp
int x = 10;
cout << x;

// Output: 10
```

**▶ Console output:**
```text
10
```

<a id="cin"></a>

## `cin`

```cpp
int age;
cin >> age;

// Input: 20
// age = 20
```

*Sample input:* `20` (a `cout << age;` was added to show the stored value).

**▶ Console output:**
```text
20
```

<a id="multiple-values"></a>

## Multiple Values

```cpp
int a, b;
cin >> a >> b;
cout << a + b;

// Input: 10 20
// Output: 30
```

*Sample input:* `10 20`

**▶ Console output:**
```text
30
```

<a id="getline"></a>

## `getline()`

Used for a complete line including spaces.

```cpp
string name;
getline(cin, name);

cout << name;

// Input: Kunal Sharma
// Output: Kunal Sharma
```

*Sample input:* `Kunal Sharma`

**▶ Console output:**
```text
Kunal Sharma
```

If `getline()` follows `cin >>`, use:

```cpp
cin.ignore();
getline(cin, name);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample input:* `20` on the first line and `Kunal Sharma` on the second, read with `int age; string name; cin >> age;` before this snippet; `cout << age << " " << name;` added after it.

**▶ Console output:**
```text
20 Kunal Sharma
```

---



<a id="failed-extraction-and-the-leftover-newline"></a>

### Failed extraction and the leftover newline

```cpp
std::istringstream input("20\nAda Lovelace\n");
int age;
std::string name;
if (input >> age) {
    input.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
    std::getline(input, name);
    std::cout << age << ' ' << name;
}
// Output: 20 Ada Lovelace.
```

**▶ Console output:**
```text
20 Ada Lovelace
```

The earlier one-character ignore works only when exactly that unwanted character remains. Discarding through newline handles trailing spaces; getline(input >> std::ws, name) also works but removes leading whitespace and skips blank lines. If extraction fails, handle fail state; clear it and discard invalid input before retrying. Do not use an uninitialized variable after failed input.

<a id="5-operators"></a>

# 5. Operators

<a id="arithmetic-operators"></a>

## Arithmetic Operators

```cpp
int a = 10, b = 3;

cout << a + b << '\n';  // 13
cout << a - b << '\n';  // 7
cout << a * b << '\n';  // 30
cout << a / b << '\n';  // 3
cout << a % b << '\n';  // 1
```

**▶ Console output:**
```text
13
7
30
3
1
```

<a id="relational-operators"></a>

## Relational Operators

```cpp
a == b
a != b
a > b
a < b
a >= b
a <= b

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Return `true` or `false`.

<a id="logical-operators"></a>

## Logical Operators

```cpp
&&   // AND
||   // OR
!    // NOT

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Example:

```cpp
int age = 20;

cout << (age >= 18 && age <= 60);

// Output: 1
```

**▶ Console output:**
```text
1
```

<a id="increment--decrement"></a>

## Increment / Decrement

```cpp
int x = 5;

x++;
cout << x;   // 6

x--;
cout << x;   // 5
```

**▶ Console output:**
```text
65
```

### Pre vs Post

```cpp
int x = 5;

cout << ++x;  // 6
cout << x++;  // 6
cout << x;    // 7
```

**▶ Console output:**
```text
667
```

---



<a id="integer-limits-and-evaluation-rules"></a>

### Integer limits and evaluation rules

```cpp
std::cout << 5 / 2 << ' ' << 5 / 2.0 << '\n';
std::cout << -7 / 3 << ' ' << -7 % 3 << '\n';
unsigned int n = 0;
std::cout << (n - 1 == std::numeric_limits<unsigned int>::max());
// Output: 2 2.5, then -2 -1, then 1 on separate lines.
```

**▶ Console output:**
```text
2 2.5
-2 -1
1
```

Signed overflow and integer division by zero have undefined behavior; unsigned arithmetic wraps modulo its type's range. Widen before multiplication (`1LL * a * b`); assigning an already-overflowed int product to long long cannot repair it. Numeric limits vary by implementation. Avoid multiple interacting modifications in one expression; separate statements make evaluation clear. Shift counts must be nonnegative and smaller than the promoted type's bit width; prefer unsigned masks with a matching-width literal.

<a id="6-type-casting"></a>

# 6. Type Casting

```cpp
int a = 5, b = 2;

cout << (double)a / b;

// Output: 2.5
```

**▶ Console output:**
```text
2.5
```

Modern C++:

```cpp
cout << static_cast<double>(a) / b;

// Output: 2.5
```

*Sample:* `int a = 5, b = 2;` (from the previous example).

**▶ Console output:**
```text
2.5
```

---

<a id="7-conditional-statements"></a>

# 7. Conditional Statements

<a id="if"></a>

## `if`

```cpp
int age = 20;

if (age >= 18)
    cout << "Adult";

// Output: Adult
```

**▶ Console output:**
```text
Adult
```

<a id="if-else"></a>

## `if-else`

```cpp
int n = 7;

if (n % 2 == 0)
    cout << "Even";
else
    cout << "Odd";

// Output: Odd
```

**▶ Console output:**
```text
Odd
```

<a id="else-if"></a>

## `else-if`

```cpp
int marks = 75;

if (marks >= 90)
    cout << "A";
else if (marks >= 60)
    cout << "B";
else
    cout << "C";

// Output: B
```

**▶ Console output:**
```text
B
```

<a id="nested-if"></a>

## Nested `if`

```cpp
int n = 10;

if (n > 0) {
    if (n % 2 == 0)
        cout << "Positive Even";
}

// Output: Positive Even
```

**▶ Console output:**
```text
Positive Even
```

---

<a id="8-switch"></a>

# 8. `switch`

Useful when comparing one expression against fixed cases.

```cpp
int day = 2;

switch (day) {
    case 1: cout << "Monday"; break;
    case 2: cout << "Tuesday"; break;
    case 3: cout << "Wednesday"; break;
    default: cout << "Invalid";
}

// Output: Tuesday
```

**▶ Console output:**
```text
Tuesday
```

**Remember:** `break` prevents fall-through.

---

<a id="9-loops"></a>

# 9. Loops

<a id="for"></a>

## `for`

```cpp
for (int i = 1; i <= 5; i++)
    cout << i << " ";

// Output: 1 2 3 4 5
```

**▶ Console output:**
```text
1 2 3 4 5 
```

<a id="while"></a>

## `while`

```cpp
int i = 1;

while (i <= 5) {
    cout << i << " ";
    i++;
}

// Output: 1 2 3 4 5
```

**▶ Console output:**
```text
1 2 3 4 5 
```

<a id="do-while"></a>

## `do-while`

Executes at least once.

```cpp
int i = 1;

do {
    cout << i << " ";
    i++;
} while (i <= 3);

// Output: 1 2 3
```

**▶ Console output:**
```text
1 2 3 
```

<a id="break"></a>

## `break`

```cpp
for (int i = 1; i <= 5; i++) {
    if (i == 3) break;
    cout << i << " ";
}

// Output: 1 2
```

**▶ Console output:**
```text
1 2 
```

<a id="continue"></a>

## `continue`

```cpp
for (int i = 1; i <= 5; i++) {
    if (i == 3) continue;
    cout << i << " ";
}

// Output: 1 2 4 5
```

**▶ Console output:**
```text
1 2 4 5 
```

---

<a id="part-b--functions"></a>

# PART B — FUNCTIONS

<a id="10-function-declaration-and-definition"></a>

## 10. Function Declaration and Definition

```cpp
int add(int a, int b) {
    return a + b;
}

int main() {
    cout << add(10, 20);
}

// Output: 30
```

**▶ Console output:**
```text
30
```

### Function Structure

Syntax template (pseudocode; replace placeholders before compiling):

```text
returnType functionName(parameters) {
    // body
}
```

---

<a id="11-pass-by-value"></a>

# 11. Pass by Value

A copy is passed.

```cpp
void change(int x) {
    x = 100;
}

int main() {
    int a = 10;
    change(a);
    cout << a;
}

// Output: 10
```

**▶ Console output:**
```text
10
```

---

<a id="12-pass-by-reference"></a>

# 12. Pass by Reference

Original variable can be modified.

```cpp
void change(int &x) {
    x = 100;
}

int main() {
    int a = 10;
    change(a);
    cout << a;
}

// Output: 100
```

**▶ Console output:**
```text
100
```

---

<a id="13-function-overloading"></a>

# 13. Function Overloading

Same function name, different parameters.

```cpp
int add(int a, int b) {
    return a + b;
}

int add(int a, int b, int c) {
    return a + b + c;
}

cout << add(2, 3) << '\n';
cout << add(2, 3, 4);

// Output:
// 5
// 9
```

**▶ Console output:**
```text
5
9
```

---



<a id="a-minimal-function-template"></a>

### A minimal function template

```cpp
template<class T>
T larger_value(T a, T b) { return a < b ? b : a; }
// In main:
std::cout << larger_value(2, 5) << ' ' << larger_value<double>(2, 3.5);
// Output: 5 3.5. The first call deduces int; the second explicitly selects double.
```

**▶ Console output:**
```text
5 3.5
```

larger_value(2, 3.5) cannot deduce one T from int and double; explicitly select a common type or supply a suitable overload. The template's operations must be valid for T. This is compile-time generic programming, unlike virtual dispatch through a base interface. Container syntax such as vector<int> similarly instantiates a class template.

<a id="part-c--arrays"></a>

# PART C — ARRAYS

<a id="14-one-dimensional-array"></a>

## 14. One-Dimensional Array

```cpp
int arr[5] = {10, 20, 30, 40, 50};

cout << arr[0];

// Output: 10
```

**▶ Console output:**
```text
10
```

Index starts from `0`.

```cpp
for (int i = 0; i < 5; i++)
    cout << arr[i] << " ";

// Output: 10 20 30 40 50
```

*Sample:* `int arr[5] = {10, 20, 30, 40, 50};` (from the previous example).

**▶ Console output:**
```text
10 20 30 40 50 
```

---

<a id="15-find-maximum"></a>

# 15. Find Maximum

```cpp
int arr[] = {10, 25, 7, 40, 15};
int n = 5;

int mx = arr[0];

for (int i = 1; i < n; i++)
    mx = max(mx, arr[i]);

cout << mx;

// Output: 40
```

**▶ Console output:**
```text
40
```

---

<a id="16-reverse-an-array"></a>

# 16. Reverse an Array

```cpp
int arr[] = {1, 2, 3, 4, 5};
int n = 5;

for (int i = 0; i < n / 2; i++)
    swap(arr[i], arr[n - 1 - i]);

for (int x : arr)
    cout << x << " ";

// Output: 5 4 3 2 1
```

**▶ Console output:**
```text
5 4 3 2 1 
```

---

<a id="17-two-dimensional-array"></a>

# 17. Two-Dimensional Array

```cpp
int a[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};

for (int i = 0; i < 2; i++) {
    for (int j = 0; j < 3; j++)
        cout << a[i][j] << " ";
    cout << '\n';
}

// Output:
// 1 2 3
// 4 5 6
```

**▶ Console output:**
```text
1 2 3 
4 5 6 
```

---

<a id="part-d--strings"></a>

# PART D — STRINGS

<a id="18-basic-string"></a>

## 18. Basic String

```cpp
string s = "Hello";

cout << s;
cout << s.length();

// Output: Hello5 (no newline is inserted by these two statements)
```

**▶ Console output:**
```text
Hello5
```

<a id="common-string-operations"></a>

## Common String Operations

```cpp
string s = "Hello";

cout << s[0] << '\n';       // H
cout << s.length() << '\n'; // 5
cout << s.substr(1, 3);      // ell
```

**▶ Console output:**
```text
H
5
ell
```

<a id="compare"></a>

## Compare

```cpp
string a = "abc";
string b = "abc";

cout << (a == b);

// Output: 1
```

**▶ Console output:**
```text
1
```

<a id="reverse-string"></a>

## Reverse String

```cpp
string s = "hello";

reverse(s.begin(), s.end());

cout << s;

// Output: olleh
```

**▶ Console output:**
```text
olleh
```

---

<a id="part-e--pointers"></a>

# PART E — POINTERS

<a id="19-pointer-basics"></a>

## 19. Pointer Basics

A pointer stores an address.

```cpp
int x = 10;
int *p = &x;

cout << x << '\n';
cout << *p;

// Output:
// 10
// 10
```

**▶ Console output:**
```text
10
10
```

- `&x` → address of `x`
- `p` → address stored in pointer
- `*p` → value at that address

---

<a id="20-pointer-modification"></a>

# 20. Pointer Modification

```cpp
int x = 10;
int *p = &x;

*p = 50;

cout << x;

// Output: 50
```

**▶ Console output:**
```text
50
```

---

<a id="21-dynamic-memory"></a>

# 21. Dynamic Memory

```cpp
int *p = new int(10);

cout << *p;

delete p;

// Output: 10
```

**▶ Console output:**
```text
10
```

Array:

```cpp
int *arr = new int[5];

arr[0] = 10;
arr[1] = 20;

cout << arr[0] + arr[1];

delete[] arr;

// Output: 30
```

**▶ Console output:**
```text
30
```

---



<a id="ownership-and-lifetime"></a>

### Ownership and lifetime

Raw `new` examples teach pointer mechanics; each owned allocation needs exactly one matching delete/delete[]. Prefer containers or RAII for automatic cleanup. Never dereference null, freed, or one-past-end pointers. Deleting through a polymorphic base requires a virtual destructor.

```cpp
#include <iostream>
#include <memory>
int main() {
    auto value = std::make_unique<int>(7);
    std::cout << *value << '\n';
    auto owner = std::move(value);
    std::cout << (value == nullptr) << ' ' << *owner;
}
// Output: 7, then 1 7 on the next line. Ownership moved; cleanup is automatic.
```

**▶ Console output:**
```text
7
1 7
```

Do not return references/pointers to local variables or use an iterator invalidated by reallocation. `std::make_unique` needs C++14; copying a unique_ptr is a compile error, while moving transfers ownership. [Delete rules](https://eel.is/c++draft/expr.delete).

<a id="part-f--structures"></a>

# PART F — STRUCTURES

<a id="22-struct"></a>

## 22. `struct`

```cpp
struct Student {
    string name;
    int age;
};

int main() {
    Student s{"Kunal", 20};

    cout << s.name << " " << s.age;
}

// Output: Kunal 20
```

**▶ Console output:**
```text
Kunal 20
```

---

<a id="part-g--oop"></a>

# PART G — OOP

<a id="23-class-and-object"></a>

## 23. Class and Object

```cpp
class Student {
public:
    string name;
    int age;

    void display() {
        cout << name << " " << age;
    }
};

int main() {
    Student s;
    s.name = "Kunal";
    s.age = 20;

    s.display();
}

// Output: Kunal 20
```

**▶ Console output:**
```text
Kunal 20
```

### Access Specifiers

```cpp
public:
private:
protected:

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Default members of a `class` are `private`.

---

<a id="24-constructor"></a>

# 24. Constructor

Automatically called when an object is created.

```cpp
class Student {
public:
    string name;

    Student(string n) {
        name = n;
    }
};

int main() {
    Student s("Kunal");
    cout << s.name;
}

// Output: Kunal
```

**▶ Console output:**
```text
Kunal
```

---

<a id="25-destructor"></a>

# 25. Destructor

Called when an object is destroyed.

```cpp
class Test {
public:
    ~Test() {
        cout << "Destroyed";
    }
};

int main() {
    Test t;
}

// Output: Destroyed
```

**▶ Console output:**
```text
Destroyed
```

---

<a id="26-inheritance"></a>

# 26. Inheritance

A child class inherits members from a parent class.

```cpp
class Animal {
public:
    void eat() {
        cout << "Eating";
    }
};

class Dog : public Animal {};

int main() {
    Dog d;
    d.eat();
}

// Output: Eating
```

**▶ Console output:**
```text
Eating
```

---

<a id="27-polymorphism"></a>

# 27. Polymorphism

<a id="function-overriding"></a>

## Function Overriding

```cpp
class Animal {
public:
    virtual ~Animal() = default;

    virtual void sound() {
        cout << "Animal";
    }
};

class Dog : public Animal {
public:
    void sound() override {
        cout << "Bark";
    }
};

Animal *a = new Dog();
a->sound();

delete a;

// Output: Bark
```

**▶ Console output:**
```text
Bark
```

---



<a id="abstraction-and-safe-polymorphic-destruction"></a>

### Abstraction and safe polymorphic destruction

```cpp
struct Shape {
    virtual int area() const = 0;
    virtual ~Shape() = default;
};
struct Square : Shape {
    int side;
    explicit Square(int value) : side(value) {}
    int area() const override { return side * side; }
};
// In main, for a small positive side whose square fits int:
std::unique_ptr<Shape> shape = std::make_unique<Square>(5);
std::cout << shape->area();
// Output: 25. The base interface dispatches to Square and destruction is virtual.
```

**▶ Console output:**
```text
25
```

A pure virtual method makes Shape abstract: constructing Shape itself is a compile error. A concrete derived type must implement its required methods. Passing a derived object by base value would slice its derived part; use a reference/pointer for polymorphism. A constructor initializer list initializes members before the constructor body; initialization order follows member declaration order.

<a id="part-h--stl"></a>

# PART H — STL

<a id="28-vector"></a>

## 28. `vector`

Dynamic array.

```cpp
vector<int> v = {10, 20, 30};

v.push_back(40);
v.pop_back();

for (int x : v)
    cout << x << " ";

// Output: 10 20 30
```

**▶ Console output:**
```text
10 20 30 
```

Useful functions:

```cpp
v.push_back(x);
v.pop_back();
v.size();
v.empty();
v.front();
v.back();

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

---



<a id="empty-containers-and-checked-indexing"></a>

### Empty containers and checked indexing

```cpp
std::vector<int> values;
std::cout << values.empty() << '\n';
try { std::cout << values.at(0); }
catch (const std::out_of_range&) { std::cout << "out_of_range"; }
// Output: 1, then out_of_range on the next line.
```

**▶ Console output:**
```text
1
out_of_range
```

`at` checks bounds. Out-of-range operator[] is undefined behavior, not a guaranteed exception. Guard front/back/pop/top on empty sequence/adaptor containers, and never dereference end(). reserve changes capacity, not size; resize creates elements. push_back may reallocate and invalidate all vector pointers/references/iterators. Erase invalidates vector iterators at and after the erased position; use its returned iterator.

<a id="29-pair"></a>

# 29. `pair`

```cpp
pair<int, string> p = {1, "Kunal"};

cout << p.first << " " << p.second;

// Output: 1 Kunal
```

**▶ Console output:**
```text
1 Kunal
```

---

<a id="30-stack"></a>

# 30. `stack`

LIFO → Last In, First Out.

```cpp
stack<int> st;

st.push(10);
st.push(20);
st.push(30);

cout << st.top() << '\n';

st.pop();

cout << st.top();

// Output:
// 30
// 20
```

**▶ Console output:**
```text
30
20
```

Important:

```cpp
push()
pop()
top()
empty()
size()

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

---

<a id="31-queue"></a>

# 31. `queue`

FIFO → First In, First Out.

```cpp
queue<int> q;

q.push(10);
q.push(20);
q.push(30);

cout << q.front() << '\n';

q.pop();

cout << q.front();

// Output:
// 10
// 20
```

**▶ Console output:**
```text
10
20
```

---

<a id="32-priority_queue"></a>

# 32. `priority_queue`

By default, maximum element has highest priority.

```cpp
priority_queue<int> pq;

pq.push(10);
pq.push(30);
pq.push(20);

cout << pq.top();

// Output: 30
```

**▶ Console output:**
```text
30
```

Min-heap:

```cpp
priority_queue<int, vector<int>, greater<int>> pq;

pq.push(10);
pq.push(30);
pq.push(20);

cout << pq.top();

// Output: 10
```

**▶ Console output:**
```text
10
```

---

<a id="33-set"></a>

# 33. `set`

Stores unique sorted elements.

```cpp
set<int> s = {30, 10, 20, 10};

for (int x : s)
    cout << x << " ";

// Output: 10 20 30
```

**▶ Console output:**
```text
10 20 30 
```

---

<a id="34-map"></a>

# 34. `map`

Stores key-value pairs in sorted key order.

```cpp
map<string, int> marks;

marks["A"] = 90;
marks["B"] = 80;

cout << marks["A"];

// Output: 90
```

**▶ Console output:**
```text
90
```

---

<a id="part-i--time-complexity"></a>

# PART I — TIME COMPLEXITY

<a id="35-big-o-quick-revision"></a>

## 35. Big-O Quick Revision

| Complexity | Example |
|---|---|
| `O(1)` | Array access |
| `O(log n)` | Binary search |
| `O(n)` | Linear search |
| `O(n log n)` | Merge sort |
| `O(n²)` | Bubble sort |
| `O(2ⁿ)` | Some recursive problems |

### Common Rule

```cpp
for (int i = 0; i < n; i++)     // O(n)

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Nested loops:

```cpp
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++) // O(n²)

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

---

<a id="part-j--recursion"></a>

# PART J — RECURSION

<a id="36-basic-recursion"></a>

## 36. Basic Recursion

A function calls itself.

```cpp
void print(int n) {
    if (n == 0) return;

    cout << n << " ";
    print(n - 1);
}

print(5);

// Output: 5 4 3 2 1
```

**▶ Console output:**
```text
5 4 3 2 1 
```

**Always identify the base case.**

---

<a id="37-factorial"></a>

# 37. Factorial

```cpp
int fact(int n) {
    if (n <= 1) return 1;
    return n * fact(n - 1);
}

cout << fact(5);

// Output: 120
```

**▶ Console output:**
```text
120
```

---



<a id="valid-numeric-domains-and-finite-width-answers"></a>

### Valid numeric domains and finite-width answers

Factorial/Fibonacci/exponent examples assume nonnegative arguments. For common 64-bit signed long long, 20! fits but 21! does not; do not calculate it and expect a portable wrapped answer. abs of the most-negative signed value also cannot fit its signed type.

```cpp
unsigned long long factorial = 1;
for (unsigned int i = 2; i <= 20; ++i) factorial *= i;
std::cout << factorial;
// Output: 2432902008176640000; larger inputs need explicit overflow checking/big integers.
```

**▶ Console output:**
```text
2432902008176640000
```

For nonnegative a and positive b, `a / b + (a % b != 0)` computes ceiling division without overflowing a+b-1. Require positive moduli and nonnegative exponents in the handwritten modular-power functions; reducing modulo after an overflowing product is too late. `__int128` and `__builtin_*` are compiler extensions, not portable ISO C++. Negative results may need normalization with the positive modulus.

<a id="38-fibonacci"></a>

# 38. Fibonacci

```cpp
int fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}

cout << fib(6);

// Output: 8
```

**▶ Console output:**
```text
8
```

---

<a id="part-k--searching"></a>

# PART K — SEARCHING

<a id="39-linear-search"></a>

## 39. Linear Search

Works on unsorted data.

```cpp
int arr[] = {10, 20, 30, 40};
int n = 4, key = 30;

int index = -1;

for (int i = 0; i < n; i++) {
    if (arr[i] == key) {
        index = i;
        break;
    }
}

cout << index;

// Output: 2
```

**▶ Console output:**
```text
2
```

**Time:** `O(n)`

---

<a id="40-binary-search"></a>

# 40. Binary Search

Requires a **sorted array**.

```cpp
int arr[] = {10, 20, 30, 40, 50};
int n = 5, key = 40;

int l = 0, r = n - 1;
int index = -1;

while (l <= r) {
    int mid = l + (r - l) / 2;

    if (arr[mid] == key) {
        index = mid;
        break;
    }
    else if (arr[mid] < key)
        l = mid + 1;
    else
        r = mid - 1;
}

cout << index;

// Output: 3
```

**▶ Console output:**
```text
3
```

**Time:** `O(log n)`

---

<a id="part-l--sorting"></a>

# PART L — SORTING

<a id="41-bubble-sort"></a>

## 41. Bubble Sort

Repeatedly swaps adjacent elements if they are in the wrong order.

```cpp
int a[] = {5, 2, 4, 1, 3};
int n = 5;

for (int i = 0; i < n - 1; i++)
    for (int j = 0; j < n - i - 1; j++)
        if (a[j] > a[j + 1])
            swap(a[j], a[j + 1]);

for (int x : a)
    cout << x << " ";

// Output: 1 2 3 4 5
```

**▶ Console output:**
```text
1 2 3 4 5 
```

**Time:** `O(n²)`

---

<a id="42-selection-sort"></a>

# 42. Selection Sort

Find minimum and place it at the correct position.

```cpp
int a[] = {5, 2, 4, 1, 3};
int n = 5;

for (int i = 0; i < n - 1; i++) {
    int mn = i;

    for (int j = i + 1; j < n; j++)
        if (a[j] < a[mn])
            mn = j;

    swap(a[i], a[mn]);
}

for (int x : a)
    cout << x << " ";

// Output: 1 2 3 4 5
```

**▶ Console output:**
```text
1 2 3 4 5 
```

**Time:** `O(n²)`

---

<a id="43-insertion-sort"></a>

# 43. Insertion Sort

Builds the sorted portion one element at a time.

```cpp
int a[] = {5, 2, 4, 1, 3};
int n = 5;

for (int i = 1; i < n; i++) {
    int key = a[i];
    int j = i - 1;

    while (j >= 0 && a[j] > key) {
        a[j + 1] = a[j];
        j--;
    }

    a[j + 1] = key;
}

for (int x : a)
    cout << x << " ";

// Output: 1 2 3 4 5
```

**▶ Console output:**
```text
1 2 3 4 5 
```

**Time:** `O(n²)` worst case.

---

<a id="44-stl-sorting"></a>

# 44. STL Sorting

Very important practical pattern:

```cpp
vector<int> v = {5, 2, 4, 1, 3};

sort(v.begin(), v.end());

for (int x : v)
    cout << x << " ";

// Output: 1 2 3 4 5
```

**▶ Console output:**
```text
1 2 3 4 5 
```

Descending:

```cpp
sort(v.begin(), v.end(), greater<int>());

// Output: 5 4 3 2 1
```

*Sample:* `vector<int> v = {5, 2, 4, 1, 3};`, printed afterwards with `for (int x : v) cout << x << " ";`.

**▶ Console output:**
```text
5 4 3 2 1 
```

---

<a id="part-m--linked-list"></a>

# PART M — LINKED LIST

<a id="45-node-structure"></a>

## 45. Node Structure

```cpp
struct Node {
    int data;
    Node* next;

    Node(int x) {
        data = x;
        next = nullptr;
    }
};

// Result: Defines the shown type and members; construction/calls are needed for runtime effects.
```

---

<a id="46-create-and-traverse-linked-list"></a>

# 46. Create and Traverse Linked List

```cpp
Node* head = new Node(10);

head->next = new Node(20);
head->next->next = new Node(30);

Node* temp = head;

while (temp) {
    cout << temp->data << " ";
    temp = temp->next;
}

// Output: 10 20 30
```

*Sample:* the `Node` struct from section 45.

**▶ Console output:**
```text
10 20 30 
```

---

<a id="47-insert-at-beginning"></a>

# 47. Insert at Beginning

```cpp
Node* newNode = new Node(5);

newNode->next = head;
head = newNode;

// List: 5 -> 10 -> 20 -> 30

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* list `10 -> 20 -> 30` (section 46); the list is printed afterwards.

**▶ Console output:**
```text
5 10 20 30 
```

---

<a id="48-insert-at-end"></a>

# 48. Insert at End

```cpp
Node* newNode = new Node(40);

if (!head) head = newNode;
else {
    Node* temp = head;
    while (temp->next) temp = temp->next;
    temp->next = newNode;
}

// List: 10 -> 20 -> 30 -> 40

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* list `10 -> 20 -> 30`; the list is printed afterwards.

**▶ Console output:**
```text
10 20 30 40 
```

---

<a id="49-delete-first-node"></a>

# 49. Delete First Node

```cpp
if (head) {
    Node* temp = head;
    head = head->next;
    delete temp;
}

// 10 -> 20 -> 30
// becomes 20 -> 30

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* list `10 -> 20 -> 30`; the list is printed afterwards.

**▶ Console output:**
```text
20 30 
```

---

<a id="50-doubly-linked-list"></a>

# 50. Doubly Linked List

Node contains both directions.

```cpp
struct Node {
    int data;
    Node* prev;
    Node* next;

    Node(int x) {
        data = x;
        prev = next = nullptr;
    }
};

// Result: Defines the shown type and members; construction/calls are needed for runtime effects.
```

Structure:

```text
NULL <- 10 <-> 20 <-> 30 -> NULL
```

---

<a id="part-n--stack"></a>

# PART N — STACK

<a id="51-stack-using-array"></a>

## 51. Stack Using Array

```cpp
int stack[5];
int top = -1;

// Push
stack[++top] = 10;
stack[++top] = 20;

// Pop
top--;

// Top element
cout << stack[top];

// Output: 10
```

**▶ Console output:**
```text
10
```

### Operations

- `push` → insert
- `pop` → remove top
- `peek/top` → view top

---

<a id="52-stack-applications"></a>

# 52. Stack Applications

Common exam applications:

- Parentheses matching
- Function calls
- Recursion
- Undo operation
- Expression conversion
- Expression evaluation

---

<a id="53-balanced-parentheses"></a>

# 53. Balanced Parentheses

```cpp
string s = "{[()]}";
stack<char> st;

for (char c : s) {
    if (c == '(' || c == '[' || c == '{')
        st.push(c);
    else {
        if (st.empty()) return 0;

        char t = st.top();
        st.pop();

        if ((c == ')' && t != '(') ||
            (c == ']' && t != '[') ||
            (c == '}' && t != '{')) {
            return 0;
        }
    }
}

cout << (st.empty() ? "Balanced" : "Not Balanced");

// Output: Balanced
```

**▶ Console output:**
```text
Balanced
```

---

<a id="part-o--queue"></a>

# PART O — QUEUE

<a id="54-queue-using-stl"></a>

## 54. Queue Using STL

```cpp
queue<int> q;

q.push(10);
q.push(20);
q.push(30);

cout << q.front() << " ";

q.pop();

cout << q.front();

// Output: 10 20
```

**▶ Console output:**
```text
10 20
```

Operations:

```text
enqueue → push()
dequeue → pop()
front   → front()
rear    → back()
```

---

<a id="55-circular-queue"></a>

# 55. Circular Queue

Main idea:

```cpp
rear = (rear + 1) % size;
front = (front + 1) % size;

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

This allows reuse of empty spaces created after deletion.

---



<a id="a-bounded-circular-queue-with-fullempty-checks"></a>

### A bounded circular queue with full/empty checks

```cpp
class CircularQueue {
    std::vector<int> data;
    std::size_t head = 0, count = 0;
public:
    explicit CircularQueue(std::size_t capacity) : data(capacity) {
        if (capacity == 0) throw std::invalid_argument("zero capacity");
    }
    bool push(int value) {
        if (count == data.size()) return false;
        data[(head + count) % data.size()] = value;
        ++count;
        return true;
    }
    bool pop(int& value) {
        if (count == 0) return false;
        value = data[head];
        head = (head + 1) % data.size();
        --count;
        return true;
    }
};
// In main:
CircularQueue q(2);
q.push(10); q.push(20);
std::cout << q.push(30) << ' ';
int value;
q.pop(value); std::cout << value << ' ';
q.push(30); q.pop(value); std::cout << value;
// Output: 0 10 20. The rejected push does not overwrite data; space is reused.
```

**▶ Console output:**
```text
0 10 20
```

Head and count distinguish empty/full even when the head index wraps. Both operations are O(1); capacity must be positive to avoid modulo by zero. A failed pop leaves its output argument unchanged.

<a id="part-p--trees"></a>

# PART P — TREES

<a id="56-binary-tree-node"></a>

## 56. Binary Tree Node

```cpp
struct Node {
    int data;
    Node* left;
    Node* right;

    Node(int x) {
        data = x;
        left = right = nullptr;
    }
};

// Result: Defines the shown type and members; construction/calls are needed for runtime effects.
```

Create:

```cpp
Node* root = new Node(1);

root->left = new Node(2);
root->right = new Node(3);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Structure:

```text
      1
     / \
    2   3
```

---

<a id="57-tree-traversals"></a>

# 57. Tree Traversals

Three major DFS traversals:

| Traversal | Order |
|---|---|
| Preorder | Root → Left → Right |
| Inorder | Left → Root → Right |
| Postorder | Left → Right → Root |

---

<a id="58-preorder"></a>

# 58. Preorder

```cpp
void preorder(Node* root) {
    if (!root) return;

    cout << root->data << " ";
    preorder(root->left);
    preorder(root->right);
}

// For 1,2,3:
// Output: 1 2 3
```

*Sample:* tree `1` with children `2` (left) and `3` (right); `preorder(root);` called.

**▶ Console output:**
```text
1 2 3 
```

---

<a id="59-inorder"></a>

# 59. Inorder

```cpp
void inorder(Node* root) {
    if (!root) return;

    inorder(root->left);
    cout << root->data << " ";
    inorder(root->right);
}

// Output: 2 1 3
```

*Sample:* tree `1` with children `2` and `3`; `inorder(root);` called.

**▶ Console output:**
```text
2 1 3 
```

---

<a id="60-postorder"></a>

# 60. Postorder

```cpp
void postorder(Node* root) {
    if (!root) return;

    postorder(root->left);
    postorder(root->right);
    cout << root->data << " ";
}

// Output: 2 3 1
```

*Sample:* tree `1` with children `2` and `3`; `postorder(root);` called.

**▶ Console output:**
```text
2 3 1 
```

---

<a id="61-level-order"></a>

# 61. Level Order

Uses a queue.

```cpp
queue<Node*> q;
if (root) q.push(root);

while (!q.empty()) {
    Node* cur = q.front();
    q.pop();

    cout << cur->data << " ";

    if (cur->left) q.push(cur->left);
    if (cur->right) q.push(cur->right);
}

// Output: 1 2 3
```

*Sample:* tree `1` with children `2` and `3`.

**▶ Console output:**
```text
1 2 3 
```

---



<a id="empty-trees-duplicate-keys-and-traversal-scope"></a>

### Empty trees, duplicate keys, and traversal scope

```cpp
// Uses the binary-tree Node type from this part.
Node* root = nullptr;
std::queue<Node*> pending;
if (root) pending.push(root);
std::cout << pending.empty();
// Output: 1. No nullptr is enqueued or dereferenced.
```

*Sample:* the binary-tree `Node` struct from section 56.

**▶ Console output:**
```text
1
```

The BST insertion below uses a strict policy: duplicate values are ignored to match left < root < right. Other duplicate policies need matching search/delete/validation rules. Tree height here counts nodes; diameter examples must state nodes versus edges. A general-tree LCA routine assumes both targets exist; if one is absent, it may return the other. Deep recursive chains can exhaust the stack. A graph traversal from one source covers only reachable vertices; restart from unvisited vertices to cover disconnected components.

<a id="part-q--binary-search-tree"></a>

# PART Q — BINARY SEARCH TREE

<a id="62-bst-property"></a>

## 62. BST Property

```text
Left subtree < Root < Right subtree
```

<a id="insert-in-bst"></a>

## Insert in BST

```cpp
Node* insert(Node* root, int x) {
    if (!root)
        return new Node(x);

    if (x < root->data)
        root->left = insert(root->left, x);
    else if (x > root->data)
        root->right = insert(root->right, x);

    return root;
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* keys `50, 30, 70, 20, 40, 30` inserted into an empty BST (the duplicate `30` is ignored), then printed with an inorder traversal.

**▶ Console output:**
```text
20 30 40 50 70 
```

Example:

```cpp
Node* root = nullptr;

root = insert(root, 50);
root = insert(root, 30);
root = insert(root, 70);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* uses `insert` from above; `cout << root->data << " " << root->left->data << " " << root->right->data;` added.

**▶ Console output:**
```text
50 30 70
```

---

<a id="63-bst-search"></a>

# 63. BST Search

```cpp
bool search(Node* root, int key) {
    if (!root) return false;

    if (root->data == key) return true;

    if (key < root->data)
        return search(root->left, key);

    return search(root->right, key);
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* BST built from `50, 30, 70`; `cout << search(root, 30) << " " << search(root, 60);` added.

**▶ Console output:**
```text
1 0
```

Average: `O(log n)`  
Worst case: `O(n)`

---

<a id="part-r--heap"></a>

# PART R — HEAP

<a id="64-min-heap--max-heap"></a>

## 64. Min Heap / Max Heap

Using STL:

```cpp
priority_queue<int> maxHeap;

maxHeap.push(10);
maxHeap.push(30);
maxHeap.push(20);

cout << maxHeap.top();

// Output: 30
```

**▶ Console output:**
```text
30
```

```cpp
priority_queue<int, vector<int>, greater<int>> minHeap;

minHeap.push(10);
minHeap.push(30);
minHeap.push(20);

cout << minHeap.top();

// Output: 10
```

**▶ Console output:**
```text
10
```

---

<a id="part-s--hashing"></a>

# PART S — HASHING

<a id="65-unordered_map"></a>

## 65. `unordered_map`

Average lookup/insertion is approximately `O(1)`.

```cpp
unordered_map<string, int> freq;

freq["apple"]++;
freq["apple"]++;
freq["banana"]++;

cout << freq["apple"];

// Output: 2
```

**▶ Console output:**
```text
2
```

### Frequency Counting

```cpp
vector<int> a = {1, 2, 1, 3, 2, 1};
unordered_map<int, int> freq;

for (int x : a)
    freq[x]++;

for (auto [key, value] : freq)
    cout << key << ":" << value << " ";

// Output order is unspecified.
// Frequencies: 1:3, 2:2, 3:1
```

**▶ Console output:**
```text
3:1 2:2 1:3 
```

(libstdc++ (GCC) iteration order — another standard library may print the pairs in a different order. Run here as an equivalent C++14 loop, because g++ 6.3 predates C++17 structured bindings.)

---

<a id="part-t--graphs"></a>

# PART T — GRAPHS

<a id="66-graph-representation"></a>

## 66. Graph Representation

### Adjacency Matrix

```cpp
int graph[3][3] = {
    {0, 1, 1},
    {1, 0, 0},
    {1, 0, 0}
};

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

### Adjacency List

```cpp
vector<vector<int>> graph(3);

graph[0].push_back(1);
graph[0].push_back(2);
graph[1].push_back(0);
graph[2].push_back(0);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

For most practical graph algorithms, adjacency lists are preferred.

---

<a id="67-bfs"></a>

# 67. BFS

Breadth First Search uses a **queue**.

```cpp
vector<vector<int>> g = {
    {1, 2},
    {0, 3},
    {0},
    {1}
};

vector<bool> visited(4, false);
queue<int> q;

q.push(0);
visited[0] = true;

while (!q.empty()) {
    int u = q.front();
    q.pop();

    cout << u << " ";

    for (int v : g[u]) {
        if (!visited[v]) {
            visited[v] = true;
            q.push(v);
        }
    }
}

// Output: 0 1 2 3
```

**▶ Console output:**
```text
0 1 2 3 
```

**Time:** `O(V + E)`

---

<a id="68-dfs"></a>

# 68. DFS

DFS commonly uses recursion or a stack.

```cpp
void dfs(int u, vector<vector<int>>& g,
         vector<bool>& visited) {

    visited[u] = true;
    cout << u << " ";

    for (int v : g[u]) {
        if (!visited[v])
            dfs(v, g, visited);
    }
}

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* graph `g = {{1, 2}, {0, 3}, {0}, {1}}` (from BFS above), `vector<bool> visited(4, false); dfs(0, g, visited);`

**▶ Console output:**
```text
0 1 3 2 
```

Call:

```cpp
vector<bool> visited(4, false);
dfs(0, g, visited);

// Output: 0 1 3 2
```

*Sample:* the same graph `g` and the `dfs` function above.

**▶ Console output:**
```text
0 1 3 2 
```

**Time:** `O(V + E)`

---

<a id="part-u--greedy"></a>

# PART U — GREEDY

<a id="69-greedy-approach"></a>

## 69. Greedy Approach

Choose the best immediate option at every step.

Common examples:

- Activity Selection
- Fractional Knapsack
- Huffman Coding
- Job Sequencing
- Kruskal's Algorithm
- Prim's Algorithm

### Fractional Knapsack Idea

```text
value/weight ratio
↓
sort descending
↓
take highest ratio first
↓
take fraction if required
```

---

<a id="part-v--dynamic-programming"></a>

# PART V — DYNAMIC PROGRAMMING

<a id="70-dp-basic-idea"></a>

## 70. DP Basic Idea

DP solves problems by storing results of overlapping subproblems.

Two common approaches:

```text
Top-down    → Recursion + Memoization
Bottom-up   → Tabulation
```

### Fibonacci — Memoization

```cpp
int fib(int n, vector<int>& dp) {
    if (n <= 1) return n;

    if (dp[n] != -1)
        return dp[n];

    return dp[n] = fib(n - 1, dp) + fib(n - 2, dp);
}

vector<int> dp(7, -1);

cout << fib(6, dp);

// Output: 8
```

**▶ Console output:**
```text
8
```

### Fibonacci — Tabulation

```cpp
vector<int> dp(7);

dp[0] = 0;
dp[1] = 1;

for (int i = 2; i <= 6; i++)
    dp[i] = dp[i - 1] + dp[i - 2];

cout << dp[6];

// Output: 8
```

**▶ Console output:**
```text
8
```

---

<a id="part-w--must-know-algorithm-complexities"></a>

# PART W — MUST-KNOW ALGORITHM COMPLEXITIES

| Algorithm / Structure | Best / Average | Worst |
|---|---:|---:|
| Linear Search | `O(1)` best / `O(n)` average | `O(n)` |
| Binary Search | `O(1)` | `O(log n)` |
| Bubble Sort | `O(n)`* | `O(n²)` |
| Selection Sort | `O(n²)` | `O(n²)` |
| Insertion Sort | `O(n)` | `O(n²)` |
| Merge Sort | `O(n log n)` | `O(n log n)` |
| Quick Sort | `O(n log n)` | `O(n²)` |
| Hash Table Search | `O(1)` avg. | `O(n)` |
| BST Search | `O(log n)` avg. | `O(n)` |
| BFS | `O(V+E)` | `O(V+E)` |
| DFS | `O(V+E)` | `O(V+E)` |

\*with the optimized early-stop version.

---

<a id="part-x--exam-friendly-complexity-cheat-sheet"></a>

# PART X — EXAM-FRIENDLY COMPLEXITY CHEAT SHEET

### Array

```text
Access       O(1)
Search       O(n)
Insert       O(n)
Delete       O(n)
```

### Linked List

```text
Access       O(n)
Search       O(n)
Insert front O(1)
Delete front O(1)
```

### Stack

```text
Push         O(1)
Pop          O(1)
Top          O(1)
```

### Queue

```text
Enqueue      O(1)
Dequeue      O(1)
Front        O(1)
```

### BST

```text
Search       O(log n) average
Insert       O(log n) average
Delete       O(log n) average

Worst case: O(n)
```

### Heap

```text
Insert       O(log n)
Delete       O(log n)
Top          O(1)
```

---

<a id="part-y--high-value-c-code-patterns"></a>

# PART Y — HIGH-VALUE C++ CODE PATTERNS

<a id="swap"></a>

## Swap

```cpp
swap(a, b);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

<a id="maximum--minimum"></a>

## Maximum / Minimum

```cpp
max(a, b);
min(a, b);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

<a id="sort"></a>

## Sort

```cpp
sort(v.begin(), v.end());
sort(v.begin(), v.end(), greater<int>());

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

<a id="reverse"></a>

## Reverse

```cpp
reverse(v.begin(), v.end());

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

<a id="find"></a>

## Find

```cpp
find(v.begin(), v.end(), x);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

<a id="binary-search"></a>

## Binary Search

```cpp
binary_search(v.begin(), v.end(), x);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

<a id="maximum-element"></a>

## Maximum Element

```cpp
*max_element(v.begin(), v.end());

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

<a id="minimum-element"></a>

## Minimum Element

```cpp
*min_element(v.begin(), v.end());

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

---

<a id="final-rapid-revision-map"></a>

# FINAL RAPID REVISION MAP

```text
C++
│
├── Fundamentals
│   ├── Variables
│   ├── Data Types
│   ├── Input/Output
│   ├── Operators
│   ├── Conditions
│   └── Loops
│
├── Functions
│   ├── Parameters
│   ├── Return
│   ├── Overloading
│   └── References
│
├── Memory
│   ├── Pointers
│   ├── References
│   └── Dynamic Memory
│
├── OOP
│   ├── Class/Object
│   ├── Constructor
│   ├── Destructor
│   ├── Encapsulation
│   ├── Inheritance
│   ├── Polymorphism
│   └── Abstraction
│
├── STL
│   ├── vector
│   ├── string
│   ├── pair
│   ├── stack
│   ├── queue
│   ├── priority_queue
│   ├── set
│   ├── map
│   └── unordered_map
│
└── Data Structures & Algorithms
    ├── Complexity
    ├── Recursion
    ├── Searching
    ├── Sorting
    ├── Linked List
    ├── Stack
    ├── Queue
    ├── Tree
    ├── BST
    ├── Heap
    ├── Hashing
    ├── Graph
    ├── Greedy
    └── Dynamic Programming
```

### ⭐ Most Important for Semester Exams

If time is limited, prioritize these code patterns:

1. **Loops + functions**
2. **Arrays**
3. **Strings**
4. **Pointers**
5. **Classes + constructors**
6. **Recursion**
7. **Linear & binary search**
8. **Bubble / selection / insertion / merge / quick sort**
9. **Linked-list insertion/deletion**
10. **Stack operations + parentheses**
11. **Queue + circular queue**
12. **Tree traversals**
13. **BST insertion/search/deletion**
14. **Heap / priority queue**
15. **Hashing**
16. **BFS + DFS**
17. **Basic greedy algorithms**
18. **DP / memoization / tabulation**
19. **Time & space complexity**





<a id="c--dsa--quick-complete-revision"></a>

# C++ + DSA — QUICK COMPLETE REVISION

<a id="only-new--weakly-covered--practically-important-parts"></a>

## **Only New / Weakly Covered / Practically Important Parts**


### Already sufficiently covered earlier

- C++ Fundamentals (repeated)
- Basic Input/Output (repeated)
- Operators — basic arithmetic/logical/relational (repeated)
- Conditions & Loops (repeated)
- Basic Functions & Overloading (repeated)
- Basic Arrays (repeated)
- Basic Strings (repeated)
- Basic Pointers / Dynamic Memory (repeated)
- Basic `struct`, Class/Object, Constructor/Destructor (repeated)
- Basic Inheritance/Polymorphism (repeated)
- Basic `vector` (repeated)
- `pair` (repeated)
- Basic `stack` (repeated)
- Basic `queue` (repeated)
- Basic `set` / `map` / `unordered_map` (repeated)
- Basic Recursion (repeated)
- Linear Search / Binary Search (repeated)
- Bubble / Selection / Insertion Sort (repeated)
- Basic Linked List (repeated)
- Basic Binary Tree + DFS Traversals (repeated)
- Basic BST Search/Insertion (repeated)
- Basic Heap / `priority_queue` (repeated)
- Basic Hashing (repeated)
- Basic Graph Representation (repeated)
- Basic BFS / DFS (repeated)
- Basic DP Fibonacci (repeated)

---

<a id="1-important-c-stl--advanced-practical-revision"></a>

# 1. IMPORTANT C++ STL — ADVANCED PRACTICAL REVISION

<a id="11-multiset"></a>

## 1.1 `multiset`

Like `set`, but **duplicate values are allowed** and elements remain sorted.

```cpp
multiset<int> ms;

ms.insert(10);
ms.insert(20);
ms.insert(10);

for (int x : ms)
    cout << x << " ";

// Output: 10 10 20
```

**▶ Console output:**
```text
10 10 20 
```

### Important Operations

```cpp
ms.insert(x);
ms.erase(x);          // removes ALL occurrences of x
if (auto it = ms.find(x); it != ms.end()) ms.erase(it); // removes ONE if present
ms.count(x);
ms.find(x);
ms.lower_bound(x);
ms.upper_bound(x);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

### Delete Only One Duplicate

```cpp
multiset<int> ms = {10, 10, 20};

auto it = ms.find(10);
if (it != ms.end())
    ms.erase(it);

for (int x : ms)
    cout << x << " ";

// Output: 10 20
```

**▶ Console output:**
```text
10 20 
```

**Complexity:** insert/search/delete → `O(log n)`

---

<a id="2-deque"></a>

# 2. `deque`

**Double-ended queue** — insertion/deletion possible from both ends.

```cpp
deque<int> dq;

dq.push_back(20);
dq.push_front(10);

dq.push_back(30);

cout << dq.front() << " " << dq.back();

// Output: 10 30
```

**▶ Console output:**
```text
10 30
```

### Important Functions

```cpp
push_front(x)
push_back(x)

pop_front()
pop_back()

front()
back()

size()
empty()

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Random access is also possible:

```cpp
cout << dq[1];

// Output: 20
```

*Sample:* `dq` from the previous example (`10 20 30`).

**▶ Console output:**
```text
20
```

**Complexity:**

```text
push_front    O(1)
push_back     O(1)
pop_front     O(1)
pop_back      O(1)
random access O(1)
```

---

<a id="3-lower_bound-and-upper_bound"></a>

# 3. `lower_bound()` and `upper_bound()`

Extremely important for sorted containers/arrays.

```cpp
vector<int> v = {10, 20, 20, 30, 40};

auto l = lower_bound(v.begin(), v.end(), 20);
auto r = upper_bound(v.begin(), v.end(), 20);

cout << l - v.begin() << " " << r - v.begin();

// Output: 1 3
```

**▶ Console output:**
```text
1 3
```

### Meaning

```text
lower_bound(x) → first position >= x
upper_bound(x) → first position > x
```

Therefore:

```cpp
int frequency = upper_bound(v.begin(), v.end(), x)
              - lower_bound(v.begin(), v.end(), x);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* `vector<int> v = {10, 20, 20, 30, 40}; int x = 20;`, then `cout << frequency;` added.

**▶ Console output:**
```text
2
```

**Time:** `O(log n)`

---

<a id="4-stl-algorithms-you-should-know"></a>

# 4. STL Algorithms You Should Know

```cpp
sort(v.begin(), v.end());

reverse(v.begin(), v.end());

*max_element(v.begin(), v.end());

*min_element(v.begin(), v.end());

accumulate(v.begin(), v.end(), 0);

count(v.begin(), v.end(), x);

find(v.begin(), v.end(), x);

binary_search(v.begin(), v.end(), x);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

`accumulate()` requires:

```cpp
#include <numeric>

// Result: Makes the declared library APIs available; no runtime output.
```

Example:

```cpp
vector<int> v = {1, 2, 3, 4};

cout << accumulate(v.begin(), v.end(), 0);

// Output: 10
```

**▶ Console output:**
```text
10
```

---

<a id="5-custom-sorting"></a>

# 5. Custom Sorting

<a id="lambda-comparator"></a>

## Lambda Comparator

```cpp
vector<pair<int,int>> v = {{1,5}, {2,3}, {4,1}};

sort(v.begin(), v.end(),
     [](auto &a, auto &b) {
         return a.second < b.second;
     });

for (auto [x, y] : v)
    cout << x << ":" << y << " ";

// Output: 4:1 2:3 1:5
```

**▶ Console output:**
```text
4:1 2:3 1:5 
```

(Run here as an equivalent C++14 loop, because g++ 6.3 predates C++17 structured bindings; a C++17 compiler prints the same.)

### Sort by First Ascending, Second Descending

```cpp
sort(v.begin(), v.end(), [](auto &a, auto &b) {
    if (a.first != b.first)
        return a.first < b.first;

    return a.second > b.second;
});

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `v = {{2, 1}, {1, 5}, {2, 3}, {1, 2}}`, printed afterwards as `first:second`.

**▶ Console output:**
```text
1:5 1:2 2:3 2:1 
```

---



<a id="comparator-and-range-prerequisites"></a>

### Comparator and range prerequisites

```cpp
std::vector<int> values{2, 2, 4};
auto where = std::lower_bound(values.begin(), values.end(), 5);
std::cout << (where == values.end()) << '\n';
std::cout << std::accumulate(values.begin(), values.end(), 0LL);
// Output: 1, then 8. The 0LL accumulator makes the sum use long long.
```

**▶ Console output:**
```text
1
8
```

Bounds/search algorithms need a range partitioned consistently with their comparator; sorted input satisfies this. A sort comparator must be a strict weak ordering: use a < b, not a <= b. std::sort is not stable. For set/map, prefer member lower_bound: the generic algorithm may use linear iterator increments. Multiset erase(key) costs O(log n + count(key)); erasing a known iterator is amortized constant, while obtaining that iterator may cost O(log n).

<a id="6-auto-and-structured-binding"></a>

# 6. `auto` and Structured Binding

Very useful with STL.

```cpp
pair<int,string> p = {1, "C++"};

auto [id, name] = p;

cout << id << " " << name;

// Output: 1 C++
```

**▶ Console output:**
```text
1 C++
```

(Run here as an equivalent C++14 loop, because g++ 6.3 predates C++17 structured bindings; a C++17 compiler prints the same.)

Instead of:

```cpp
for (auto it = mp.begin(); it != mp.end(); ++it)
    cout << it->first << " " << it->second;

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `map<string, int> mp = {{"A", 90}, {"B", 80}};` — the snippet prints no separator between entries.

**▶ Console output:**
```text
A 90B 80
```

you can write:

```cpp
for (auto [key, value] : mp)
    cout << key << " " << value;

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* the same `mp`. (Run here as an equivalent C++14 loop, because g++ 6.3 predates C++17 structured bindings; a C++17 compiler prints the same.)

**▶ Console output:**
```text
A 90B 80
```

---

<a id="7-custom-priority_queue"></a>

# 7. Custom `priority_queue`

### Min-heap

```cpp
priority_queue<int, vector<int>, greater<int>> pq;

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

### Custom Pair Priority

```cpp
priority_queue<pair<int,int>,
               vector<pair<int,int>>,
               greater<pair<int,int>>> pq;

pq.push({2, 100});
pq.push({1, 200});

cout << pq.top().first;

// Output: 1
```

**▶ Console output:**
```text
1
```

Useful for Dijkstra and other greedy algorithms.

---

<a id="8-bitwise-operators"></a>

# 8. Bitwise Operators

Bitwise operations work directly on binary bits.

| Operator | Meaning |
|---|---|
| `&` | AND |
| `\|` | OR |
| `^` | XOR |
| `~` | NOT |
| `<<` | Left shift |
| `>>` | Right shift |

---

<a id="81-and"></a>

## 8.1 AND

```cpp
int a = 5;  // 101
int b = 3;  // 011

cout << (a & b);

// Output: 1
```

**▶ Console output:**
```text
1
```

Useful for checking bits.

### Check if Number is Odd

```cpp
if (n & 1)
    cout << "Odd";
else
    cout << "Even";

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `int n = 7;`

**▶ Console output:**
```text
Odd
```

---

<a id="9-xor--very-important"></a>

# 9. XOR — VERY IMPORTANT

Properties:

```text
x ^ 0 = x
x ^ x = 0
x ^ y ^ x = y
```

### Swap Using XOR

Possible, but `swap()` is cleaner in normal C++.

```cpp
a ^= b;
b ^= a;
a ^= b;

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* `int a = 5, b = 3;`, then `cout << a << " " << b;` added.

**▶ Console output:**
```text
3 5
```

---

<a id="91-find-number-appearing-once"></a>

## 9.1 Find Number Appearing Once

Every other number appears twice.

```cpp
vector<int> a = {4, 1, 2, 1, 2};

int ans = 0;

for (int x : a)
    ans ^= x;

cout << ans;

// Output: 4
```

**▶ Console output:**
```text
4
```

Because duplicate values cancel:

```text
4 ^ 1 ^ 2 ^ 1 ^ 2 = 4
```

**Time:** `O(n)`  
**Space:** `O(1)`

---

<a id="10-bit-manipulation-patterns"></a>

# 10. Bit Manipulation Patterns

<a id="check-kth-bit"></a>

## Check kth Bit

```cpp
if (n & (1 << k))
    cout << "Set";
else
    cout << "Not Set";

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `int n = 5, k = 2;` (5 = `101`, bit 2 is set).

**▶ Console output:**
```text
Set
```

---

<a id="set-kth-bit"></a>

## Set kth Bit

```cpp
n = n | (1 << k);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* `int n = 5, k = 1;` (`101` → `111`), then `cout << n;`

**▶ Console output:**
```text
7
```

---

<a id="clear-kth-bit"></a>

## Clear kth Bit

```cpp
n = n & ~(1 << k);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* `int n = 7, k = 1;` (`111` → `101`), then `cout << n;`

**▶ Console output:**
```text
5
```

---

<a id="toggle-kth-bit"></a>

## Toggle kth Bit

```cpp
n = n ^ (1 << k);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* `int n = 5, k = 1;` (`101` → `111`), then `cout << n;`

**▶ Console output:**
```text
7
```

---

<a id="remove-lowest-set-bit"></a>

## Remove Lowest Set Bit

```cpp
n = n & (n - 1);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* `int n = 12;` (`1100` → `1000`), then `cout << n;`

**▶ Console output:**
```text
8
```

Example:

```cpp
int n = 12; // 1100

n = n & (n - 1);

cout << n;

// Output: 8
```

**▶ Console output:**
```text
8
```

---

<a id="count-set-bits"></a>

## Count Set Bits

```cpp
int n = 13;

cout << __builtin_popcount(n);

// Output: 3
```

**▶ Console output:**
```text
3
```

For `long long`:

```cpp
__builtin_popcountll(n);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

---

<a id="check-power-of-2"></a>

## Check Power of 2

```cpp
bool isPowerOfTwo(int n) {
    return n > 0 && (n & (n - 1)) == 0;
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `cout << isPowerOfTwo(16) << " " << isPowerOfTwo(18);`

**▶ Console output:**
```text
1 0
```

---

<a id="11-exception-handling--try-catch"></a>

# 11. Exception Handling — `try-catch`

Used to handle runtime exceptions without abruptly terminating normal program flow.

```cpp
try {
    throw runtime_error("Error occurred");
}
catch (const exception& e) {
    cout << e.what();
}

// Output: Error occurred
```

**▶ Console output:**
```text
Error occurred
```

### Multiple Catch Blocks

```cpp
try {
    throw 10;
}
catch (int x) {
    cout << x;
}

// Output: 10
```

**▶ Console output:**
```text
10
```

### `throw`

```cpp
if (b == 0)
    throw runtime_error("Division by zero");

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* `int b = 0;` and no surrounding `try`/`catch`.

**▶ Console output** (stderr; the program is terminated):
```text
terminate called after throwing an instance of 'std::runtime_error'
  what():  Division by zero
```
(Inside the `try` block shown next, `catch (const exception& e)` would receive it instead.)

### Basic Structure

```cpp
try {
    // risky code
}
catch (const exception& e) {
    // handling
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

Useful standard exceptions:

```text
runtime_error
invalid_argument
out_of_range
logic_error
```

---

<a id="12-trees--important-advanced-revision"></a>

# 12. Trees — IMPORTANT ADVANCED REVISION

<a id="121-important-tree-terms"></a>

## 12.1 Important Tree Terms

```text
Root       → top node
Leaf       → node with no children
Height     → longest downward path
Depth      → distance from root
Subtree    → tree rooted at a node
Degree     → number of children
```

---

<a id="13-height-of-binary-tree"></a>

# 13. Height of Binary Tree

```cpp
int height(Node* root) {
    if (!root) return 0;

    return 1 + max(height(root->left),
                   height(root->right));
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* the tree drawn below (1 → 2, 3; 2 → 4); `cout << height(root);`

**▶ Console output:**
```text
3
```

For:

```text
      1
     / \
    2   3
   /
  4
```

```text
Height = 3
```

**Time:** `O(n)`  
**Space:** `O(h)` recursion stack.

---

<a id="14-count-nodes"></a>

# 14. Count Nodes

```cpp
int countNodes(Node* root) {
    if (!root) return 0;

    return 1
         + countNodes(root->left)
         + countNodes(root->right);
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* tree 1 → 2, 3; 2 → 4; `cout << countNodes(root);`

**▶ Console output:**
```text
4
```

---

<a id="15-count-leaf-nodes"></a>

# 15. Count Leaf Nodes

```cpp
int countLeaves(Node* root) {
    if (!root) return 0;

    if (!root->left && !root->right)
        return 1;

    return countLeaves(root->left)
         + countLeaves(root->right);
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* tree 1 → 2, 3; 2 → 4; `cout << countLeaves(root);`

**▶ Console output:**
```text
2
```

---

<a id="16-sum-of-tree-nodes"></a>

# 16. Sum of Tree Nodes

```cpp
int sum(Node* root) {
    if (!root) return 0;

    return root->data
         + sum(root->left)
         + sum(root->right);
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* tree 1 → 2, 3; 2 → 4; `cout << sum(root);`

**▶ Console output:**
```text
10
```

---

<a id="17-diameter-of-binary-tree"></a>

# 17. Diameter of Binary Tree

Diameter = longest path between any two nodes.

### Simple Version

```cpp
int diameter(Node* root) {
    if (!root) return 0;

    int left = height(root->left);
    int right = height(root->right);

    int throughRoot = left + right + 1;

    return max({throughRoot,
                diameter(root->left),
                diameter(root->right)});
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* tree 1 → 2, 3; 2 → 4 and `height` from section 13; `cout << diameter(root);` (counted in nodes: 4 → 2 → 1 → 3).

**▶ Console output:**
```text
4
```

This simple version can become `O(n²)`.

### Optimized Version

```cpp
int diameter(Node* root, int &ans) {
    if (!root) return 0;

    int l = diameter(root->left, ans);
    int r = diameter(root->right, ans);

    ans = max(ans, l + r + 1);

    return 1 + max(l, r);
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* the same tree; `int ans = 0; diameter(root, ans); cout << ans;`

**▶ Console output:**
```text
4
```

**Time:** `O(n)`  
**Space:** `O(h)`

---

<a id="18-bst-deletion"></a>

# 18. BST Deletion

Three cases:

```text
1. Leaf
2. One child
3. Two children
```

Standard implementation:

```cpp
Node* deleteNode(Node* root, int key) {
    if (!root) return nullptr;

    if (key < root->data)
        root->left = deleteNode(root->left, key);

    else if (key > root->data)
        root->right = deleteNode(root->right, key);

    else {
        if (!root->left) {
            Node* temp = root->right;
            delete root;
            return temp;
        }

        if (!root->right) {
            Node* temp = root->left;
            delete root;
            return temp;
        }

        Node* temp = root->right;

        while (temp->left)
            temp = temp->left;

        root->data = temp->data;
        root->right =
            deleteNode(root->right, temp->data);
    }

    return root;
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* BST from `50, 30, 70, 20, 40, 60, 80`; `deleteNode(root, 50)`, then inorder print and the new root.

**▶ Console output:**
```text
20 30 40 60 70 80 | root = 60
```

For two children → replace with **inorder successor**.

Average: `O(log n)`  
Worst: `O(n)`

---

<a id="19-lowest-common-ancestor--binary-tree"></a>

# 19. Lowest Common Ancestor — Binary Tree

For a general binary tree:

```cpp
Node* LCA(Node* root, int a, int b) {
    if (!root || root->data == a || root->data == b)
        return root;

    Node* left = LCA(root->left, a, b);
    Node* right = LCA(root->right, a, b);

    if (left && right)
        return root;

    return left ? left : right;
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* tree 1 → 2, 3; 2 → 4, 5; `cout << LCA(root, 4, 5)->data << " " << LCA(root, 4, 3)->data;`

**▶ Console output:**
```text
2 1
```

---

<a id="20-bst-lca"></a>

# 20. BST LCA

BST makes it simpler:

```cpp
Node* LCA(Node* root, int a, int b) {
    if (!root) return nullptr;
    if (root->data > a && root->data > b)
        return LCA(root->left, a, b);

    if (root->data < a && root->data < b)
        return LCA(root->right, a, b);

    return root;
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* BST from `50, 30, 70, 20, 40`; `cout << LCA(root, 20, 40)->data << " " << LCA(root, 20, 70)->data;`

**▶ Console output:**
```text
30 50
```

---

<a id="21-iterative-tree-traversals"></a>

# 21. Iterative Tree Traversals

<a id="iterative-inorder"></a>

## Iterative Inorder

```cpp
stack<Node*> st;
Node* cur = root;

while (cur || !st.empty()) {

    while (cur) {
        st.push(cur);
        cur = cur->left;
    }

    cur = st.top();
    st.pop();

    cout << cur->data << " ";

    cur = cur->right;
}

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* tree `1` with children `2` and `3`.

**▶ Console output:**
```text
2 1 3 
```

---

<a id="22-tree-view-concepts"></a>

# 22. Tree View Concepts

Important traversal-based concepts:

```text
Level Order
Left View
Right View
Top View
Bottom View
```

### Right View — basic pattern

```cpp
queue<Node*> q;
if (root) q.push(root);

while (!q.empty()) {
    int n = q.size();

    for (int i = 0; i < n; i++) {
        Node* cur = q.front();
        q.pop();

        if (i == n - 1)
            cout << cur->data << " ";

        if (cur->left) q.push(cur->left);
        if (cur->right) q.push(cur->right);
    }
}

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* tree 1 → 2, 3; 2 → 4.

**▶ Console output:**
```text
1 3 4 
```

---

<a id="23-graphs--advanced-revision"></a>

# 23. Graphs — ADVANCED REVISION

A graph consists of:

```text
Vertices (V) + Edges (E)
```

Types:

```text
Directed / Undirected
Weighted / Unweighted
Connected / Disconnected
Cyclic / Acyclic
```

---

<a id="24-weighted-graph"></a>

# 24. Weighted Graph

```cpp
vector<vector<pair<int,int>>> g(n);

g[u].push_back({v, weight});
g[v].push_back({u, weight}); // undirected

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Access:

```cpp
for (auto [v, wt] : g[u]) {
    cout << v << " " << wt;
}

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `g[0]` holds the edge `{1, 5}` (to vertex 1, weight 5), `u = 0`. (Run here as an equivalent C++14 loop, because g++ 6.3 predates C++17 structured bindings; a C++17 compiler prints the same.)

**▶ Console output:**
```text
1 5
```

---

<a id="25-cycle-detection--undirected-graph"></a>

# 25. Cycle Detection — Undirected Graph

Use DFS + parent.

```cpp
bool dfs(int u, int parent,
         vector<vector<int>>& g,
         vector<bool>& vis) {

    vis[u] = true;

    for (int v : g[u]) {
        if (!vis[v]) {
            if (dfs(v, u, g, vis))
                return true;
        }
        else if (v != parent) {
            return true;
        }
    }

    return false;
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* triangle `0-1-2` (has a cycle) and tree `0-1, 0-2`; `cout << dfs(0, -1, cyc, v1) << " " << dfs(0, -1, tree, v2);`

**▶ Console output:**
```text
1 0
```

---

<a id="26-cycle-detection--directed-graph"></a>

# 26. Cycle Detection — Directed Graph

Use recursion stack/state.

```cpp
bool dfs(int u, vector<vector<int>>& g,
         vector<int>& state) {

    state[u] = 1; // currently visiting

    for (int v : g[u]) {
        if (state[v] == 1)
            return true;

        if (state[v] == 0 &&
            dfs(v, g, state))
            return true;
    }

    state[u] = 2; // completed
    return false;
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `0 → 1 → 2 → 0` (cycle) and DAG `0 → 1, 0 → 2, 1 → 2`; `cout << dfs(0, cyc, s1) << " " << dfs(0, dag, s2);`

**▶ Console output:**
```text
1 0
```

```text
0 → unvisited
1 → visiting
2 → completed
```

---

<a id="27-topological-sort"></a>

# 27. Topological Sort

Only for a **DAG — Directed Acyclic Graph**.

<a id="kahns-algorithm--bfs"></a>

## Kahn's Algorithm — BFS

```cpp
vector<int> indegree(n);

for (int u = 0; u < n; u++)
    for (int v : g[u])
        indegree[v]++;

queue<int> q;

for (int i = 0; i < n; i++)
    if (indegree[i] == 0)
        q.push(i);

vector<int> topo;

while (!q.empty()) {
    int u = q.front();
    q.pop();

    topo.push_back(u);

    for (int v : g[u]) {
        if (--indegree[v] == 0)
            q.push(v);
    }
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `n = 4`, `g = {{1, 2}, {3}, {3}, {}}`; `topo` printed afterwards.

**▶ Console output:**
```text
0 1 2 3 
```

**Time:** `O(V + E)`  
**Space:** `O(V)`

If:

```cpp
topo.size() != n

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

→ graph contains a cycle.

---

<a id="28-dijkstras-algorithm"></a>

# 28. Dijkstra's Algorithm

Finds shortest paths from one source in a graph with **non-negative edge weights**.

### Core Code

```cpp
vector<int> dist(n, INT_MAX);

priority_queue<
    pair<int,int>,
    vector<pair<int,int>>,
    greater<pair<int,int>>
> pq;

dist[src] = 0;
pq.push({0, src});

while (!pq.empty()) {
    auto [d, u] = pq.top();
    pq.pop();

    if (d != dist[u])
        continue;

    for (auto [v, wt] : g[u]) {

        if (d + wt < dist[v]) {
            dist[v] = d + wt;
            pq.push({dist[v], v});
        }
    }
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `n = 4`, `src = 0`, directed edges `0→1 (4)`, `0→2 (1)`, `2→1 (2)`, `1→3 (1)`, `2→3 (5)`; `dist` printed afterwards. (Run here as an equivalent C++14 loop, because g++ 6.3 predates C++17 structured bindings; a C++17 compiler prints the same.)

**▶ Console output:**
```text
0 3 1 4 
```

**Time:** `O((V + E) log V)` with priority queue.

### Remember

> **Dijkstra + negative edges = not valid.**

---



<a id="shortest-paths-infinity-and-connectivity"></a>

### Shortest paths, infinity, and connectivity

Use nonnegative edge weights for Dijkstra, and a distance type wide enough for path sums. Integer infinity is a sentinel: do not add to it. Bellman–Ford's extra relaxation detects only negative cycles reachable from the initialized source; Floyd–Warshall can detect negative cycles through a negative diagonal.

```cpp
const long long INF = std::numeric_limits<long long>::max() / 4;
long long toMiddle = INF, fromMiddle = 3, direct = 10;
if (toMiddle != INF && fromMiddle != INF)
    direct = std::min(direct, toMiddle + fromMiddle);
std::cout << direct;
// Output: 10. An unreachable intermediate route must not create a shorter path.
```

**▶ Console output:**
```text
10
```

Here finite distances must stay below INF. Prim from vertex 0 covers only its component; Kruskal may produce a forest on a disconnected graph. For n>0, verify that n-1 edges were accepted before calling the result an MST. Cycle-with-parent examples assume a simple undirected graph; parallel edges need edge IDs. Heap implementations retaining duplicate candidates can use O(E) auxiliary heap space.

<a id="29-bellman-ford"></a>

# 29. Bellman-Ford

Handles **negative edge weights** and can detect negative cycles.

Basic relaxation:

```cpp
for (int i = 1; i <= n - 1; i++) {

    for (auto [u, v, wt] : edges) {

        if (dist[u] != INT_MAX &&
            dist[u] + wt < dist[v]) {

            dist[v] = dist[u] + wt;
        }
    }
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `n = 4`, edges `(0,1,4) (0,2,1) (2,1,2) (1,3,1)`, `dist = {0, INT_MAX, INT_MAX, INT_MAX}`; `dist` printed afterwards. (Run here as an equivalent C++14 loop, because g++ 6.3 predates C++17 structured bindings; a C++17 compiler prints the same.)

**▶ Console output:**
```text
0 3 1 4 
```

One additional relaxation after `V-1` rounds:

```cpp
bool hasNegativeCycle = false;
for (auto [u, v, wt] : edges) {
    if (dist[u] != INT_MAX && dist[u] + wt < dist[v])
        hasNegativeCycle = true;
}
// Result: true iff another relaxation is possible from a reachable vertex.
// Use a wide distance type with representable sums, as explained below.
```

*Sample:* edges `(0,1,1) (1,2,-1) (2,1,-1)` — the loop `1 → 2 → 1` has total weight −2 — after the n−1 Bellman-Ford rounds; `cout << boolalpha << hasNegativeCycle;` added. (Run here as an equivalent C++14 loop, because g++ 6.3 predates C++17 structured bindings; a C++17 compiler prints the same.)

**▶ Console output:**
```text
true
```

**Time:** `O(VE)`

---

<a id="30-floyd-warshall"></a>

# 30. Floyd-Warshall

All-pairs shortest path.

```cpp
for (int k = 0; k < n; k++) {
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (dist[i][k] != INF && dist[k][j] != INF)
                dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j]);
        }
    }
}

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* `n = 3`, `dist = {{0, 4, 11}, {6, 0, 2}, {3, INF, 0}}`; the matrix is printed afterwards.

**▶ Console output:**
```text
0 4 6 
5 0 2 
3 7 0 
```

**Time:** `O(V³)`  
**Space:** `O(V²)`

---

<a id="31-minimum-spanning-tree--mst"></a>

# 31. Minimum Spanning Tree — MST

For a connected, weighted, undirected graph.

Important algorithms:

```text
Kruskal
Prim
```

---

<a id="32-kruskals-algorithm"></a>

# 32. Kruskal's Algorithm

Main idea:

```text
Sort edges by weight
        ↓
Take smallest edge
        ↓
If it doesn't create cycle → take it
        ↓
Use DSU to detect cycle
```

```cpp
sort(edges.begin(), edges.end(),
     [](auto &a, auto &b) {
         return a.w < b.w;
     });

DSU dsu(n);

int mst = 0;

for (auto [u, v, w] : edges) {
    if (dsu.find(u) != dsu.find(v)) {
        dsu.unite(u, v);
        mst += w;
    }
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `n = 4`, edges `(0,1,4) (0,2,3) (1,2,1) (1,3,2) (2,3,4)`, the `DSU` class from section 33.1, and `struct Edge { int u, v, w; }`; `cout << mst;` added. (Run here as an equivalent C++14 loop, because g++ 6.3 predates C++17 structured bindings; a C++17 compiler prints the same.)

**▶ Console output:**
```text
6
```

**Time:** `O(E log E)`

---

<a id="33-dsu--disjoint-set-union"></a>

# 33. DSU — Disjoint Set Union

Used to maintain multiple connected components efficiently.

Important operations:

```text
find(x)  → find representative
union    → merge two sets
```

---

<a id="331-dsu-implementation"></a>

## 33.1 DSU Implementation

```cpp
class DSU {
    vector<int> parent, size;

public:
    DSU(int n) {
        parent.resize(n);
        size.assign(n, 1);

        iota(parent.begin(), parent.end(), 0);
    }

    int find(int x) {
        if (parent[x] == x)
            return x;

        return parent[x] = find(parent[x]);
    }

    void unite(int a, int b) {
        a = find(a);
        b = find(b);

        if (a == b) return;

        if (size[a] < size[b])
            swap(a, b);

        parent[b] = a;
        size[a] += size[b];
    }
};

// Result: Defines the shown type and members; construction/calls are needed for runtime effects.
```

*Sample:* `DSU d(5); d.unite(0, 1); d.unite(1, 2); cout << (d.find(0) == d.find(2)) << " " << (d.find(0) == d.find(3));`

**▶ Console output:**
```text
1 0
```

### Why `parent[x] = find(parent[x])`?

This is **path compression**.

Together with union by size/rank, DSU operations are almost constant time:

```text
Amortized: O(α(n))
```

---

<a id="34-prims-algorithm"></a>

# 34. Prim's Algorithm

Another MST algorithm.

Core idea:

```text
Start from any vertex
→ choose minimum-weight edge connecting tree to outside
→ repeat
```

Typical implementation uses a min-heap:

```cpp
priority_queue<
    pair<int,int>,
    vector<pair<int,int>>,
    greater<pair<int,int>>
> pq;

vector<bool> used(n, false);

pq.push({0, 0});

int mst = 0;

while (!pq.empty()) {
    auto [wt, u] = pq.top();
    pq.pop();

    if (used[u])
        continue;

    used[u] = true;
    mst += wt;

    for (auto [v, w] : g[u]) {
        if (!used[v])
            pq.push({w, v});
    }
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* the same 4-vertex graph as Kruskal, stored undirected as `g[u] = {v, w}`; `cout << mst;` added. (Run here as an equivalent C++14 loop, because g++ 6.3 predates C++17 structured bindings; a C++17 compiler prints the same.)

**▶ Console output:**
```text
6
```

**Time:** `O(E log V)`

---

<a id="35-dp--advanced-revision"></a>

# 35. DP — ADVANCED REVISION

Dynamic Programming = **store answers to repeated subproblems**.

Two approaches:

```text
Memoization → top-down
Tabulation  → bottom-up
```

---

<a id="36-1d-dp-pattern"></a>

# 36. 1D DP Pattern

Typical structure:

Syntax template (pseudocode; replace placeholders before compiling):

```text
vector<int> dp(n + 1);

dp[0] = base;

for (int i = 1; i <= n; i++) {
    dp[i] = /* previous states */;
}
```

Think in three steps:

```text
State
↓
Transition
↓
Base Case
```

---

<a id="37-01-knapsack"></a>

# 37. 0/1 Knapsack

Each item can be selected **at most once**.

```cpp
int knapsack(vector<int>& wt,
             vector<int>& val,
             int W) {

    int n = wt.size();

    vector<vector<int>> dp(
        n + 1,
        vector<int>(W + 1)
    );

    for (int i = 1; i <= n; i++) {
        for (int w = 0; w <= W; w++) {

            dp[i][w] = dp[i - 1][w];

            if (wt[i - 1] <= w) {
                dp[i][w] = max(
                    dp[i][w],
                    val[i - 1] +
                    dp[i - 1][w - wt[i - 1]]
                );
            }
        }
    }

    return dp[n][W];
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `wt = {1, 3, 4, 5}`, `val = {1, 4, 5, 7}`, `cout << knapsack(wt, val, 7);` (best: weights 3 + 4 → value 9).

**▶ Console output:**
```text
9
```

**Time:** `O(nW)`  
**Space:** `O(nW)`

---

<a id="38-space-optimized-knapsack"></a>

# 38. Space-Optimized Knapsack

Important trick: iterate weight **backwards**.

```cpp
vector<int> dp(W + 1);

for (int i = 0; i < n; i++) {

    for (int w = W; w >= wt[i]; w--) {

        dp[w] = max(
            dp[w],
            val[i] + dp[w - wt[i]]
        );
    }
}

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* the same items, `n = 4`, `W = 7`; `cout << dp[W];`

**▶ Console output:**
```text
9
```

**Space:** `O(W)`

---



<a id="capacity-direction-and-empty-answers"></a>

### Capacity direction and empty answers

```cpp
std::vector<int> dp(5, 0);
for (int capacity = 4; capacity >= 2; --capacity)
    dp[capacity] = std::max(dp[capacity], dp[capacity - 2] + 3);
std::cout << dp[4];
// Output: 3 for one weight-2/value-3 item. Forward iteration would incorrectly reuse
// that item and give 6; forward capacity iteration belongs to unbounded selection.
```

**▶ Console output:**
```text
3
```

Require nonnegative capacity, equal-sized weight/value inputs, and positive weights/coin denominations for these standard patterns. Empty inputs give zero value or an unreachable target according to the recurrence; an amount of zero needs zero coins. Guard max_element on an empty LIS table, and require positive dimensions before writing grid[0][0]. Subset generation that copies/prints every subset costs O(n·2^n), including output; permutations with materialized output cost O(n·n!).

<a id="39-coin-change--minimum-coins"></a>

# 39. Coin Change — Minimum Coins

```cpp
vector<int> dp(amount + 1, INT_MAX);

dp[0] = 0;

for (int i = 1; i <= amount; i++) {

    for (int coin : coins) {

        if (coin <= i &&
            dp[i - coin] != INT_MAX) {

            dp[i] = min(
                dp[i],
                dp[i - coin] + 1
            );
        }
    }
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `coins = {1, 2, 5}`, `amount = 11`; `cout << dp[amount];` (5 + 5 + 1).

**▶ Console output:**
```text
3
```

Result:

```cpp
if (dp[amount] == INT_MAX)
    cout << -1;
else
    cout << dp[amount];

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `coins = {2}`, `amount = 3` (impossible), `dp` filled as above.

**▶ Console output:**
```text
-1
```

---

<a id="40-longest-common-subsequence--lcs"></a>

# 40. Longest Common Subsequence — LCS

For two strings.

```cpp
vector<vector<int>> dp(
    n + 1,
    vector<int>(m + 1)
);

for (int i = 1; i <= n; i++) {
    for (int j = 1; j <= m; j++) {

        if (a[i - 1] == b[j - 1])
            dp[i][j] =
                1 + dp[i - 1][j - 1];

        else
            dp[i][j] =
                max(dp[i - 1][j],
                    dp[i][j - 1]);
    }
}

cout << dp[n][m];

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `a = "abcde"`, `b = "ace"`, `n = 5`, `m = 3`.

**▶ Console output:**
```text
3
```

**Time:** `O(nm)`  
**Space:** `O(nm)`

---

<a id="41-longest-increasing-subsequence--lis"></a>

# 41. Longest Increasing Subsequence — LIS

Simple `O(n²)` version:

```cpp
vector<int> dp(n, 1);

for (int i = 0; i < n; i++) {

    for (int j = 0; j < i; j++) {

        if (a[j] < a[i])
            dp[i] = max(dp[i],
                         dp[j] + 1);
    }
}

cout << (dp.empty() ? 0 : *max_element(dp.begin(), dp.end()));

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `a = {10, 9, 2, 5, 3, 7, 101, 18}`, `n = 8` (e.g. 2, 3, 7, 18).

**▶ Console output:**
```text
4
```

**Time:** `O(n²)`

---

<a id="42-grid-dp"></a>

# 42. Grid DP

Typical pattern:

```cpp
vector<vector<int>> dp(n, vector<int>(m));

if (n > 0 && m > 0) dp[0][0] = 1;

for (int i = 0; i < n; i++) {
    for (int j = 0; j < m; j++) {

        if (i == 0 && j == 0)
            continue;

        int fromTop = (i > 0) ? dp[i - 1][j] : 0;
        int fromLeft = (j > 0) ? dp[i][j - 1] : 0;

        dp[i][j] = fromTop + fromLeft;
    }
}

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* `n = 3`, `m = 3`; `cout << dp[n - 1][m - 1];`

**▶ Console output:**
```text
6
```

---

<a id="43-dp-recognition"></a>

# 43. DP Recognition

Look for:

```text
1. Overlapping subproblems
2. Optimal substructure
```

Common DP patterns:

```text
Fibonacci
Climbing Stairs
0/1 Knapsack
Unbounded Knapsack
Coin Change
LCS
LIS
Matrix/Grid DP
House Robber
Partition DP
```

---

<a id="44-backtracking"></a>

# 44. Backtracking

Backtracking = **choose → explore → undo**.

General pattern:

Syntax template (pseudocode; replace placeholders before compiling):

```text
void solve(...) {

    if (base_condition) {
        // store answer
        return;
    }

    for (...) {

        // choose
        ...

        solve(...);

        // undo
        ...
    }
}
```

---

<a id="45-generate-all-subsets"></a>

# 45. Generate All Subsets

```cpp
void subsets(int i,
             vector<int>& a,
             vector<int>& cur) {

    if (i == a.size()) {
        for (int x : cur)
            cout << x << " ";
        cout << '\n';
        return;
    }

    // Don't take
    subsets(i + 1, a, cur);

    // Take
    cur.push_back(a[i]);
    subsets(i + 1, a, cur);
    cur.pop_back();
}

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `vector<int> a = {1, 2}, cur; subsets(0, a, cur);` — the first line is empty (the empty subset).

**▶ Console output:**
```text

2 
1 
1 2 
```

For `n` elements:

```text
Number of subsets = 2ⁿ
```

**Time:** `O(2ⁿ)` excluding output costs.

---

<a id="46-generate-permutations"></a>

# 46. Generate Permutations

```cpp
void permute(int idx, vector<int>& a) {

    if (idx == a.size()) {
        for (int x : a)
            cout << x << " ";
        cout << '\n';
        return;
    }

    for (int i = idx; i < a.size(); i++) {

        swap(a[idx], a[i]);

        permute(idx + 1, a);

        swap(a[idx], a[i]); // backtrack
    }
}

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `vector<int> a = {1, 2, 3}; permute(0, a);`

**▶ Console output:**
```text
1 2 3 
1 3 2 
2 1 3 
2 3 1 
3 2 1 
3 1 2 
```

Number of permutations:

```text
n!
```

---

<a id="47-n-queens--core-pattern"></a>

# 47. N-Queens — Core Pattern

Place one queen per row.

```cpp
bool safe(vector<string>& board,
          int row, int col, int n) {

    for (int i = 0; i < row; i++)
        if (board[i][col] == 'Q')
            return false;

    for (int i = row - 1, j = col - 1;
         i >= 0 && j >= 0; i--, j--)
        if (board[i][j] == 'Q')
            return false;

    for (int i = row - 1, j = col + 1;
         i >= 0 && j < n; i--, j++)
        if (board[i][j] == 'Q')
            return false;

    return true;
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* 4×4 board with a queen at row 0, column 1; `cout << safe(board, 1, 3, 4) << " " << safe(board, 1, 2, 4);`

**▶ Console output:**
```text
1 0
```

Core recursion:

```cpp
for (int col = 0; col < n; col++) {

    if (safe(board, row, col, n)) {

        board[row][col] = 'Q';

        solve(row + 1);

        board[row][col] = '.';
    }
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

The key exam pattern is:

```text
Place
→ Recurse
→ Undo
```

---



<a id="complete-recursion-using-the-preceding-safety-check"></a>

### Complete recursion using the preceding safety check

```cpp
// Uses safe(board,row,col,n) from this section; call with an empty n-by-n board.
int countQueens(std::vector<std::string>& board, int row) {
    int n = static_cast<int>(board.size());
    if (row == n) return 1;
    int count = 0;
    for (int col = 0; col < n; ++col) {
        if (safe(board, row, col, n)) {
            board[row][col] = 'Q';
            count += countQueens(board, row + 1);
            board[row][col] = '.';
        }
    }
    return count;
}
// In main:
std::vector<std::string> board(4, std::string(4, '.'));
std::cout << countQueens(board, 0);
// Output: 2. The board is restored after counting both solutions.
```

*Sample:* `safe` from the previous block.

**▶ Console output:**
```text
2
```

This counts arrangements without storing them. n=2 or 3 has zero solutions; this base case counts the empty n=0 board as one empty arrangement. Require a square board and row=0 on the first call; large counts can exceed int. The earlier ellipsis-based sketch is a template, not a standalone program.

<a id="48-searching--additional-useful-stl-patterns"></a>

# 48. Searching — Additional Useful STL Patterns

<a id="find-1"></a>

## `find`

```cpp
auto it = find(v.begin(), v.end(), 20);

if (it != v.end())
    cout << "Found";

// Output: Found
```

*Sample:* `vector<int> v = {10, 20, 30};`

**▶ Console output:**
```text
Found
```

<a id="binary-search-1"></a>

## Binary Search

```cpp
sort(v.begin(), v.end());

if (binary_search(v.begin(), v.end(), 20))
    cout << "Found";

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `vector<int> v = {30, 10, 20};`

**▶ Console output:**
```text
Found
```

---

<a id="49-merge-sort"></a>

# 49. Merge Sort

Important divide-and-conquer sorting algorithm.

```text
Divide
↓
Sort left
↓
Sort right
↓
Merge
```

Core implementation:

```cpp
void mergeSort(vector<int>& a, int l, int r) {
    if (l >= r) return;

    int mid = l + (r - l) / 2;

    mergeSort(a, l, mid);
    mergeSort(a, mid + 1, r);

    inplace_merge(a.begin() + l,
                  a.begin() + mid + 1,
                  a.begin() + r + 1);
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `vector<int> a = {5, 2, 4, 1, 3}; mergeSort(a, 0, 4);`, then printed.

**▶ Console output:**
```text
1 2 3 4 5 
```

**Time:** `O(n log n)`  
**Space:** typically `O(n)` for standard merge implementation.

---

<a id="50-quick-sort--partition-pattern"></a>

# 50. Quick Sort — Partition Pattern

```cpp
int partition(vector<int>& a, int l, int r) {

    int pivot = a[r];
    int i = l;

    for (int j = l; j < r; j++) {

        if (a[j] < pivot)
            swap(a[i++], a[j]);
    }

    swap(a[i], a[r]);

    return i;
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `a = {7, 2, 9, 4, 5}`; `int p = partition(a, 0, 4);` prints `p`, then the array.

**▶ Console output:**
```text
2 | 2 4 5 7 9 
```

Then:

```cpp
void quickSort(vector<int>& a, int l, int r) {

    if (l >= r) return;

    int p = partition(a, l, r);

    quickSort(a, l, p - 1);
    quickSort(a, p + 1, r);
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `a = {7, 2, 9, 4, 5}`, `partition` from above; `quickSort(a, 0, 4);`, then printed.

**▶ Console output:**
```text
2 4 5 7 9 
```

Average: `O(n log n)`  
Worst: `O(n²)`

---

<a id="51-linked-list--important-missing-patterns"></a>

# 51. Linked List — Important Missing Patterns

<a id="reverse-linked-list"></a>

## Reverse Linked List

Very important.

```cpp
Node* reverse(Node* head) {

    Node* prev = nullptr;
    Node* cur = head;

    while (cur) {

        Node* next = cur->next;

        cur->next = prev;

        prev = cur;
        cur = next;
    }

    return prev;
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* list `1 -> 2 -> 3`; `head = reverse(head);`, then printed.

**▶ Console output:**
```text
3 2 1 
```

**Time:** `O(n)`  
**Space:** `O(1)`

---

<a id="52-find-middle-of-linked-list"></a>

# 52. Find Middle of Linked List

Slow/fast pointer.

```cpp
Node* slow = head;
Node* fast = head;

while (fast && fast->next) {
    slow = slow->next;
    fast = fast->next->next;
}

if (slow) cout << slow->data; // empty list prints nothing

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* list `1 -> 2 -> 3 -> 4 -> 5`.

**▶ Console output:**
```text
3
```

`slow` reaches the middle.

**Time:** `O(n)`  
**Space:** `O(1)`

---

<a id="53-detect-cycle-in-linked-list"></a>

# 53. Detect Cycle in Linked List

Floyd's algorithm:

```cpp
Node* slow = head;
Node* fast = head;

bool cycle = false;

while (fast && fast->next) {

    slow = slow->next;
    fast = fast->next->next;

    if (slow == fast) {
        cycle = true;
        break;
    }
}

cout << (cycle ? "Cycle" : "No Cycle");

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* list `1 -> 2 -> 3 -> 4` whose last node points back to `2`.

**▶ Console output:**
```text
Cycle
```

**Time:** `O(n)`  
**Space:** `O(1)`

---

<a id="54-graph-shortest-path--unweighted-graph"></a>

# 54. Graph Shortest Path — Unweighted Graph

For an unweighted graph, **BFS gives shortest distance**.

```cpp
vector<int> dist(n, -1);
queue<int> q;

dist[src] = 0;
q.push(src);

while (!q.empty()) {

    int u = q.front();
    q.pop();

    for (int v : g[u]) {

        if (dist[v] == -1) {

            dist[v] = dist[u] + 1;
            q.push(v);
        }
    }
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `n = 4`, `src = 0`, `g = {{1, 2}, {0, 3}, {0}, {1}}`; `dist` printed afterwards.

**▶ Console output:**
```text
0 1 1 2 
```

**Time:** `O(V + E)`

---

<a id="55-connected-components"></a>

# 55. Connected Components

Run DFS/BFS from every unvisited node.

```cpp
int components = 0;

for (int i = 0; i < n; i++) {

    if (!visited[i]) {

        components++;

        dfs(i);
    }
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `n = 5`, edges `0-1`, `2-3`, isolated `4`, with a global `visited` and `dfs(u)`; `cout << components;` added.

**▶ Console output:**
```text
3
```

**Time:** `O(V + E)`

---

<a id="56-bipartite-graph"></a>

# 56. Bipartite Graph

A graph is bipartite if vertices can be divided into two sets such that no edge connects vertices within the same set.

Use 2-coloring:

```cpp
vector<int> color(n, -1);

bool bipartite = true;

for (int s = 0; s < n; s++) {

    if (color[s] != -1)
        continue;

    queue<int> q;
    q.push(s);
    color[s] = 0;

    while (!q.empty()) {

        int u = q.front();
        q.pop();

        for (int v : g[u]) {

            if (color[v] == -1) {
                color[v] = color[u] ^ 1;
                q.push(v);
            }
            else if (color[v] == color[u]) {
                bipartite = false;
            }
        }
    }
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* 4-cycle `0-1-2-3-0` (even cycle); `cout << bipartite;` added.

**▶ Console output:**
```text
1
```

Notice the useful XOR:

```cpp
color[v] = color[u] ^ 1;

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

---

<a id="57-c-references-and-const--practical-advanced-usage"></a>

# 57. C++ References and `const` — Practical Advanced Usage

<a id="const-reference-parameter"></a>

## `const` Reference Parameter

Avoid copying large objects:

```cpp
void print(const vector<int>& v) {
    for (int x : v)
        cout << x << " ";
}

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `print({1, 2, 3});`

**▶ Console output:**
```text
1 2 3 
```

- `const` → function cannot modify `v`
- `&` → avoids copying

---

<a id="58-nullptr"></a>

# 58. `nullptr`

Use:

```cpp
Node* p = nullptr;

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

instead of old:

```cpp
Node* p = NULL;

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

`nullptr` is the modern C++ null-pointer value.

---

<a id="59-static_cast"></a>

# 59. `static_cast`

Prefer explicit casting:

```cpp
int a = 5, b = 2;

double result =
    static_cast<double>(a) / b;

cout << result;

// Output: 2.5
```

**▶ Console output:**
```text
2.5
```

---

<a id="60-important-string-functions-not-previously-covered"></a>

# 60. Important `string` Functions Not Previously Covered

```cpp
string s = "hello world";

cout << s.find("world");
// Output: 6
```

**▶ Console output:**
```text
6
```

Replace:

```cpp
s.replace(0, 5, "hi");

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* `string s = "hello world";`, then `cout << s;`

**▶ Console output:**
```text
hi world
```

Substring:

```cpp
cout << s.substr(0, 5);

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `string s = "hello world";`

**▶ Console output:**
```text
hello
```

Convert string ↔ number:

```cpp
int x = stoi("123");
string s = to_string(456);

cout << x << " " << s;

// Output: 123 456
```

**▶ Console output:**
```text
123 456
```

---

<a id="61-unordered_set"></a>

# 61. `unordered_set`

Like `set`, but generally hash-based and **not sorted**.

```cpp
unordered_set<int> s;

s.insert(10);
s.insert(20);
s.insert(10);

cout << s.count(10);

// Output: 1
```

**▶ Console output:**
```text
1
```

Average:

```text
insert/search/delete → O(1)
```

Worst case:

```text
O(n)
```

---

<a id="62-map-vs-unordered_map-vs-set-vs-multiset"></a>

# 62. `map` vs `unordered_map` vs `set` vs `multiset`

| Container | Duplicate? | Sorted? | Typical Search |
|---|---|---|---|
| `set` | No | Yes | `O(log n)` |
| `multiset` | Yes | Yes | `O(log n)` |
| `unordered_set` | No | No | `O(1)` avg |
| `map` | Unique keys | Yes | `O(log n)` |
| `unordered_map` | Unique keys | No | `O(1)` avg |

---

<a id="63-useful-stl-container-summary"></a>

# 63. Useful STL Container Summary

```text
vector
→ dynamic array

deque
→ insertion/deletion at both ends

stack
→ LIFO

queue
→ FIFO

priority_queue
→ highest/lowest priority first

set
→ unique + sorted

multiset
→ duplicates + sorted

unordered_set
→ unique + hashing

map
→ sorted key-value pairs

unordered_map
→ hash-based key-value pairs
```

---

<a id="64-important-algorithm-selection-cheat-sheet"></a>

# 64. Important Algorithm Selection Cheat Sheet

```text
Sorted array
→ Binary Search

Unweighted shortest path
→ BFS

Weighted graph, non-negative weights
→ Dijkstra

Negative edge weights
→ Bellman-Ford

All-pairs shortest path
→ Floyd-Warshall

MST
→ Kruskal / Prim

Kruskal cycle detection
→ DSU

DAG ordering
→ Topological Sort

Connected components
→ DFS / BFS / DSU

Repeated subproblems
→ DP

Explore all possibilities
→ Backtracking

Unique paired cancellations
→ XOR

Frequency counting
→ unordered_map

Sorted unique data
→ set

Sorted data with duplicates
→ multiset

Double-ended operations
→ deque

Fast min/max extraction
→ priority_queue
```

---

<a id="65-final-high-value-complexity-revision"></a>

# 65. Final High-Value Complexity Revision

| Topic | Time | Space |
|---|---:|---:|
| `vector` access | `O(1)` | `O(n)` |
| `set` operations | `O(log n)` | `O(n)` |
| `multiset` operations | `O(log n)` | `O(n)` |
| `unordered_map` average | `O(1)` | `O(n)` |
| Binary Search | `O(log n)` | `O(1)` |
| Merge Sort | `O(n log n)` | `O(n)` |
| Quick Sort average | `O(n log n)` | `O(log n)` avg |
| Reverse Linked List | `O(n)` | `O(1)` |
| Tree traversal | `O(n)` | `O(h)` |
| Tree height | `O(n)` | `O(h)` |
| BST average search | `O(log n)` | `O(h)` |
| Heap insertion | `O(log n)` | `O(n)` |
| Heap top | `O(1)` | `O(n)` |
| BFS | `O(V+E)` | `O(V)` |
| DFS | `O(V+E)` | `O(V)` |
| Topological Sort | `O(V+E)` | `O(V)` |
| Dijkstra | `O((V+E)log V)` | `O(V)` |
| Bellman-Ford | `O(VE)` | `O(V)` |
| Floyd-Warshall | `O(V³)` | `O(V²)` |
| Kruskal | `O(E log E)` | `O(V)` |
| Prim | `O(E log V)` | `O(V)` |
| DSU | `O(α(n))` amortized | `O(n)` |
| 0/1 Knapsack | `O(nW)` | `O(nW)` |
| LCS | `O(nm)` | `O(nm)` |
| LIS simple DP | `O(n²)` | `O(n)` |
| Subsets | `O(2ⁿ)` | `O(n)` recursion |
| Permutations | `O(n!)` | `O(n)` recursion |

---

<a id="66-compact-mental-map"></a>

# 66. Compact Mental Map

```text
C++ ADVANCED
│
├── STL
│   ├── multiset
│   ├── deque
│   ├── unordered_set
│   ├── lower_bound / upper_bound
│   ├── custom comparator
│   ├── lambda
│   ├── auto
│   └── STL algorithms
│
├── BIT MANIPULATION
│   ├── &
│   ├── |
│   ├── ^
│   ├── ~
│   ├── << / >>
│   ├── set/clear/toggle bit
│   ├── popcount
│   └── XOR tricks
│
├── EXCEPTIONS
│   ├── try
│   ├── throw
│   └── catch
│
├── TREES
│   ├── Height
│   ├── Diameter
│   ├── LCA
│   ├── Views
│   ├── Iterative traversal
│   └── BST deletion
│
├── GRAPHS
│   ├── Weighted graph
│   ├── Cycle detection
│   ├── Bipartite
│   ├── Topological Sort
│   ├── Dijkstra
│   ├── Bellman-Ford
│   ├── Floyd-Warshall
│   ├── MST
│   ├── Prim
│   └── Kruskal
│
├── DSU
│   ├── find
│   ├── union
│   ├── path compression
│   └── union by size/rank
│
├── DP
│   ├── 1D DP
│   ├── Knapsack
│   ├── Coin Change
│   ├── LCS
│   ├── LIS
│   └── Grid DP
│
├── BACKTRACKING
│   ├── Subsets
│   ├── Permutations
│   └── N-Queens
│
└── LINKED LIST
    ├── Reverse
    ├── Middle
    └── Cycle Detection
```





<a id="c--dsa--quick-complete-revision-1"></a>

# C++ + DSA — QUICK COMPLETE REVISION

<a id="only-new--not-yet-properly-covered-topics"></a>

## **Only New / Not-Yet-Properly-Covered Topics**

> Focus: **new STL + Mathematics for DSA + practical C++ implementations**, with only minimal reference to previously covered material.

---

<a id="1-stl--list"></a>

# 1. STL — `list`

`list` is a **doubly linked list** provided by STL.

Unlike `vector`, insertion/deletion at a known position is efficient, but random indexing like `v[i]` is not supported.

<a id="declaration--initialization"></a>

## Declaration & Initialization

```cpp
#include <list>

list<int> l = {10, 20, 30};

for (int x : l)
    cout << x << " ";

// Output: 10 20 30
```

**▶ Console output:**
```text
10 20 30 
```

<a id="important-operations-1"></a>

## Important Operations

```cpp
l.push_back(40);
l.push_front(5);

l.pop_back();
l.pop_front();

l.front();
l.back();

l.size();
l.empty();

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

<a id="insert--erase"></a>

## Insert / Erase

```cpp
list<int> l = {10, 20, 30};

auto it = l.begin();
advance(it, 1);       // points to 20

l.insert(it, 15);

for (int x : l)
    cout << x << " ";

// Output: 10 15 20 30
```

**▶ Console output:**
```text
10 15 20 30 
```

Erase:

```cpp
auto it = l.begin();
advance(it, 1);

l.erase(it);

for (int x : l)
    cout << x << " ";

// Output: 10 20 30 when continuing the preceding insert example.
// If l is reset to {10,20,30} before erasing, the result is 10 30.
```

*Sample:* continuing the insert example: `l = {10, 15, 20, 30}`.

**▶ Console output:**
```text
10 20 30 
```

<a id="list-specific-functions"></a>

## List-Specific Functions

```cpp
l.reverse();
l.sort();
l.remove(20);
l.unique();

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

*Sample:* `list<int> l = {30, 10, 20, 20, 40};`, printed afterwards.

**▶ Console output:**
```text
10 30 40 
```

Example:

```cpp
list<int> l = {3, 1, 2, 2, 1};

l.sort();
l.unique();

for (int x : l)
    cout << x << " ";

// Output: 1 2 3
```

**▶ Console output:**
```text
1 2 3 
```

### Complexity

```text
push_front / push_back → O(1)
erase at iterator      → O(1)
insert at iterator     → O(1)
search                 → O(n)
random access          → Not supported
sort                   → O(n log n)
```

---

<a id="2-forward_list"></a>

# 2. `forward_list`

A **singly linked list** STL container.

```cpp
#include <forward_list>

forward_list<int> fl = {10, 20, 30};

fl.push_front(5);

for (int x : fl)
    cout << x << " ";

// Output: 5 10 20 30
```

**▶ Console output:**
```text
5 10 20 30 
```

Important functions:

```cpp
push_front()
pop_front()
insert_after()
erase_after()
remove()
sort()
reverse()

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Example:

```cpp
forward_list<int> fl = {10, 20, 30};

auto it = fl.begin();

fl.insert_after(it, 15);

for (int x : fl)
    cout << x << " ";

// Output: 10 15 20 30
```

**▶ Console output:**
```text
10 15 20 30 
```

### Difference

```text
list         → doubly linked
forward_list → singly linked
```

`forward_list` uses less memory but supports only forward traversal.

---

<a id="3-array"></a>

# 3. `array`

Fixed-size STL array.

```cpp
#include <array>

array<int, 5> a = {10, 20, 30, 40, 50};

cout << a[2];

// Output: 30
```

**▶ Console output:**
```text
30
```

Useful:

```cpp
a.size();
a.front();
a.back();
a.fill(0);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Both raw arrays (using std::begin/std::end or pointer ranges) and std::array work with STL algorithms; std::array additionally provides container member functions.

```cpp
array<int, 4> a = {4, 2, 1, 3};

sort(a.begin(), a.end());

for (int x : a)
    cout << x << " ";

// Output: 1 2 3 4
```

**▶ Console output:**
```text
1 2 3 4 
```

---

<a id="4-multimap"></a>

# 4. `multimap`

Like `map`, but **multiple entries can have the same key**.

```cpp
multimap<string, int> mp;

mp.insert({"A", 90});
mp.insert({"A", 80});
mp.insert({"B", 70});

for (auto [key, value] : mp)
    cout << key << ":" << value << " ";

// Output: A:90 A:80 B:70
```

**▶ Console output:**
```text
A:90 A:80 B:70 
```

(Run here as an equivalent C++14 loop, because g++ 6.3 predates C++17 structured bindings; a C++17 compiler prints the same.)

Useful:

```cpp
mp.find(key);
mp.count(key);
mp.lower_bound(key);
mp.upper_bound(key);
mp.equal_range(key);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

### Complexity

```text
insert/search/erase → O(log n)
```

---

<a id="5-tuple"></a>

# 5. `tuple`

Stores multiple values of potentially different types.

```cpp
tuple<int, string, double> t = {
    1, "C++", 95.5
};

cout << get<0>(t) << " "
     << get<1>(t) << " "
     << get<2>(t);

// Output: 1 C++ 95.5
```

**▶ Console output:**
```text
1 C++ 95.5
```

Structured binding:

```cpp
auto [id, name, marks] = t;

cout << name;

// Output: C++
```

**▶ Console output:**
```text
C++
```

(Run here as an equivalent C++14 loop, because g++ 6.3 predates C++17 structured bindings; a C++17 compiler prints the same.)

---

<a id="6-stl-iterators"></a>

# 6. STL Iterators

Iterator behaves somewhat like a pointer and is used to traverse containers.

```cpp
vector<int> v = {10, 20, 30};

for (auto it = v.begin(); it != v.end(); ++it)
    cout << *it << " ";

// Output: 10 20 30
```

**▶ Console output:**
```text
10 20 30 
```

Important:

```text
begin() → first element
end()   → position after last element
```

Reverse iterators:

```cpp
for (auto it = v.rbegin(); it != v.rend(); ++it)
    cout << *it << " ";

// Output: 30 20 10
```

*Sample:* `vector<int> v = {10, 20, 30};`

**▶ Console output:**
```text
30 20 10 
```

---

<a id="7-erase--iterator-pattern"></a>

# 7. `erase()` + Iterator Pattern

Very useful when modifying containers while iterating.

```cpp
vector<int> v = {10, 20, 30, 40};

for (auto it = v.begin(); it != v.end(); ) {
    if (*it == 20)
        it = v.erase(it);
    else
        ++it;
}

for (int x : v)
    cout << x << " ";

// Output: 10 30 40
```

**▶ Console output:**
```text
10 30 40 
```

---

<a id="8-mathematics-for-dsa"></a>

# 8. Mathematics for DSA

Mathematics in DSA mainly means converting **number properties and mathematical formulas into efficient code**.

---

<a id="9-digit-extraction"></a>

# 9. Digit Extraction

The two most important operations:

```cpp
digit = n % 10;
n = n / 10;

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Example:

```cpp
int n = 1234;

while (n > 0) {
    int digit = n % 10;
    cout << digit << " ";
    n /= 10;
}

// Output: 4 3 2 1
```

**▶ Console output:**
```text
4 3 2 1 
```

This pattern is the basis of many number problems.

---

<a id="10-count-digits"></a>

# 10. Count Digits

```cpp
int n = 12345;
int count = 0;

while (n > 0) {
    count++;
    n /= 10;
}

cout << count;

// Output: 5
```

**▶ Console output:**
```text
5
```

For `n = 0`, handle separately if required.

---

<a id="11-sum-of-digits"></a>

# 11. Sum of Digits

```cpp
int n = 12345;
int sum = 0;

while (n > 0) {
    sum += n % 10;
    n /= 10;
}

cout << sum;

// Output: 15
```

**▶ Console output:**
```text
15
```

**Time:** `O(log₁₀ n)`

---

<a id="12-reverse-a-number"></a>

# 12. Reverse a Number

```cpp
int n = 12345;
int rev = 0;

while (n > 0) {
    rev = rev * 10 + n % 10;
    n /= 10;
}

cout << rev;

// Output: 54321
```

**▶ Console output:**
```text
54321
```

### Core formula

```text
rev = rev × 10 + digit
```

---

<a id="13-palindrome-number"></a>

# 13. Palindrome Number

A number is palindrome if it equals its reverse.

```cpp
int n = 1221;
int original = n;
int rev = 0;

while (n > 0) {
    rev = rev * 10 + n % 10;
    n /= 10;
}

cout << (original == rev ? "Palindrome" : "Not Palindrome");

// Output: Palindrome
```

**▶ Console output:**
```text
Palindrome
```

**Time:** `O(log n)`  
**Space:** `O(1)`

---

<a id="14-check-prime-number--efficient-version"></a>

# 14. Check Prime Number — Efficient Version

A number `n` is prime if it has no divisor from `2` through `√n`.

```cpp
bool isPrime(int n) {
    if (n < 2)
        return false;

    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0)
            return false;
    }

    return true;
}

cout << isPrime(29);

// Output: 1
```

**▶ Console output:**
```text
1
```

### Important

Do **not** unnecessarily check until `n - 1`.

```text
Time: O(√n)
Space: O(1)
```

For very large `n`, `i * i` can overflow; use:

```cpp
for (long long i = 2; i <= n / i; i++)

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

---

<a id="15-print-all-prime-numbers-up-to-n"></a>

# 15. Print All Prime Numbers up to `N`

Simple approach:

```cpp
for (int n = 2; n <= 20; n++) {
    if (isPrime(n))
        cout << n << " ";
}

// Output: 2 3 5 7 11 13 17 19
```

*Sample:* `isPrime` from section 14.

**▶ Console output:**
```text
2 3 5 7 11 13 17 19 
```

This costs approximately `O(n√n)`.

For generating many primes efficiently, use the **Sieve**.

---

<a id="16-sieve-of-eratosthenes"></a>

# 16. Sieve of Eratosthenes

Used to find **all primes from 2 to N efficiently**.

### Core Logic

```text
Assume all numbers are prime
↓
Start from 2
↓
Mark multiples as composite
↓
Continue up to √N
```

```cpp
int n = 30;

vector<bool> prime(n + 1, true);

prime[0] = prime[1] = false;

for (int p = 2; p * p <= n; p++) {

    if (prime[p]) {

        for (int j = p * p; j <= n; j += p)
            prime[j] = false;
    }
}

for (int i = 2; i <= n; i++)
    if (prime[i])
        cout << i << " ";

// Output: 2 3 5 7 11 13 17 19 23 29
```

**▶ Console output:**
```text
2 3 5 7 11 13 17 19 23 29 
```

### Why start at `p*p`?

Smaller multiples have already been marked by smaller prime factors.

**Time:** `O(n log log n)`  
**Space:** `O(n)`

---

<a id="17-sieve--store-only-prime-numbers"></a>

# 17. Sieve — Store Only Prime Numbers

```cpp
vector<bool> prime(n + 1, true);

prime[0] = prime[1] = false;

for (int p = 2; p <= n / p; p++) {
    if (prime[p]) {
        for (int j = p * p; j <= n; j += p)
            prime[j] = false;
    }
}

vector<int> primes;

for (int i = 2; i <= n; i++)
    if (prime[i])
        primes.push_back(i);

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `int n = 30;`; `primes` printed afterwards.

**▶ Console output:**
```text
2 3 5 7 11 13 17 19 23 29 
```

Useful when many prime queries are required.

---

<a id="18-gcd--euclids-algorithm"></a>

# 18. GCD — Euclid's Algorithm

Key identity:

```text
gcd(a, b) = gcd(b, a % b)
```

Stop when `b == 0`.

```cpp
int gcd(int a, int b) {
    while (b != 0) {
        int r = a % b;
        a = b;
        b = r;
    }

    return a;
}

cout << gcd(48, 18);

// Output: 6
```

**▶ Console output:**
```text
6
```

C++ STL also provides:

```cpp
#include <numeric>

cout << std::gcd(48, 18);

// Output: 6
```

**▶ Console output** (needs a C++17 compiler, e.g. GCC 7+ with `-std=c++17`):
```text
6
```

**Time:** `O(log(min(a,b)))`

---

<a id="19-recursive-gcd"></a>

# 19. Recursive GCD

```cpp
int gcd(int a, int b) {
    if (b == 0)
        return a;

    return gcd(b, a % b);
}

cout << gcd(48, 18);

// Output: 6
```

**▶ Console output:**
```text
6
```

---

<a id="20-lcm"></a>

# 20. LCM

Formula:

```text
LCM(a,b) = |a × b| / GCD(a,b)
```

Prefer dividing first to reduce overflow risk:

```cpp
long long lcm(long long a, long long b) {
    if (a == 0 || b == 0) return 0;
    // This teaching version requires nonnegative inputs and a representable product.
    return (a / gcd(a, b)) * b;
}

cout << lcm(12, 18);

// Output: 36
```

*Sample:* `gcd` from section 18.

**▶ Console output:**
```text
36
```

STL:

```cpp
cout << std::lcm(12, 18);

// Output: 36
```

**▶ Console output** (C++17):
```text
36
```

**Time:** `O(log n)`

---

<a id="21-print-all-divisors"></a>

# 21. Print All Divisors

Naive:

```cpp
for (int i = 1; i <= n; i++)
    if (n % i == 0)
        cout << i << " ";

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `int n = 12;`

**▶ Console output:**
```text
1 2 3 4 6 12 
```

Efficient approach: divisors occur in pairs.

```cpp
int n = 36;

for (int i = 1; i <= n / i; i++) {

    if (n % i == 0) {

        cout << i << " ";

        if (i != n / i)
            cout << n / i << " ";
    }
}

// Output order: 1 36 2 18 3 12 4 9 6
```

**▶ Console output:**
```text
1 36 2 18 3 12 4 9 6 
```

**Time:** `O(√n)`  
**Space:** `O(1)`

If sorted output is required:

```cpp
vector<int> divisors;

for (int i = 1; i <= n / i; i++) {
    if (n % i == 0) {
        divisors.push_back(i);

        if (i != n / i)
            divisors.push_back(n / i);
    }
}

sort(divisors.begin(), divisors.end());

for (int x : divisors)
    cout << x << " ";

// Output: 1 2 3 4 6 9 12 18 36
```

*Sample:* `int n = 36;`

**▶ Console output:**
```text
1 2 3 4 6 9 12 18 36 
```

---

<a id="22-prime-factors"></a>

# 22. Prime Factors

Print each prime factor, including repetitions.

```cpp
int n = 84;

for (int p = 2; p <= n / p; p++) {

    while (n % p == 0) {
        cout << p << " ";
        n /= p;
    }
}

if (n > 1)
    cout << n;

// Output: 2 2 3 7
```

**▶ Console output:**
```text
2 2 3 7
```

**Time:** `O(√n)` worst case  
**Space:** `O(1)`

---

<a id="23-prime-factorisation"></a>

# 23. Prime Factorisation

Represent using powers.

For:

```text
84 = 2² × 3¹ × 7¹
```

Code:

```cpp
int n = 84;

for (int p = 2; p <= n / p; p++) {

    if (n % p == 0) {

        int count = 0;

        while (n % p == 0) {
            n /= p;
            count++;
        }

        cout << p << "^" << count << " ";
    }
}

if (n > 1)
    cout << n << "^1";

// Output: 2^2 3^1 7^1
```

**▶ Console output:**
```text
2^2 3^1 7^1
```

---

<a id="24-smallest-prime-factor--spf"></a>

# 24. Smallest Prime Factor — SPF

`spf[x]` stores the **smallest prime factor of x**.

Very useful when many numbers need factorisation.

```cpp
int n = 100; // Covers the later factorization of 84.

vector<int> spf(n + 1);

iota(spf.begin(), spf.end(), 0);

for (int p = 2; p <= n / p; p++) {

    if (spf[p] == p) {

        for (int j = p * p; j <= n; j += p) {

            if (spf[j] == j)
                spf[j] = p;
        }
    }
}

for (int x = 2; x <= n; x++)
    cout << x << ":" << spf[x] << " ";

// Output (prefix only; the loop also prints the remaining entries through n):
// 2:2 3:3 4:2 5:5 6:2 7:7 8:2 9:3 10:2 ...
```

**▶ Console output:**
```text
2:2 3:3 4:2 5:5 6:2 7:7 8:2 9:3 10:2 11:11 12:2 13:13 14:2 15:3 16:2 17:17 18:2 19:19 20:2 21:3 22:2 23:23 24:2 25:5 26:2 27:3 28:2 29:29 30:2 31:31 32:2 33:3 34:2 35:5 36:2 37:37 38:2 39:3 40:2 41:41 42:2 43:43 44:2 45:3 46:2 47:47 48:2 49:7 50:2 51:3 52:2 53:53 54:2 55:5 56:2 57:3 58:2 59:59 60:2 61:61 62:2 63:3 64:2 65:5 66:2 67:67 68:2 69:3 70:2 71:71 72:2 73:73 74:2 75:3 76:2 77:7 78:2 79:79 80:2 81:3 82:2 83:83 84:2 85:5 86:2 87:3 88:2 89:89 90:2 91:7 92:2 93:3 94:2 95:5 96:2 97:97 98:2 99:3 100:2 
```

### Factorisation Using SPF

```cpp
int x = 84;
// Rebuild the same SPF table with n >= 84 before this example.

while (x > 1) {
    cout << spf[x] << " ";
    x /= spf[x];
}

// Output: 2 2 3 7
```

*Sample:* the SPF table from the previous block (`n = 100`).

**▶ Console output:**
```text
2 2 3 7 
```

Preprocessing:

```text
Time: O(n log log n) approximately
Space: O(n)
```

---

<a id="25-armstrong-number"></a>

# 25. Armstrong Number

For a 3-digit number:

```text
153 = 1³ + 5³ + 3³
```

General approach: count digits, then sum each digit raised to that count.

```cpp
int n = 153;
int original = n;

int digits = to_string(n).length();
int sum = 0;

while (n > 0) {
    int digit = n % 10;

    sum += static_cast<int>(
        pow(digit, digits)
    );

    n /= 10;
}

cout << (sum == original ? "Armstrong" : "Not Armstrong");

// Output: Armstrong
```

**▶ Console output:**
```text
Armstrong
```

(1³ + 5³ + 3³ = 1 + 125 + 27 = 153. Caution: some old 32-bit MinGW g++ builds, such as 6.3, return a value a hair below 125 from `pow(5, 3)`; `static_cast<int>` truncates it to 124, the sum becomes 152, and the program prints `Not Armstrong`. The integer `power()` function below avoids that floating-point risk.)

For coding problems, an integer-power helper avoids floating-point `pow()` issues:

```cpp
int power(int a, int b) {
    int result = 1;

    while (b--)
        result *= a;

    return result;
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `cout << power(2, 10);`

**▶ Console output:**
```text
1024
```

Then:

```cpp
sum += power(digit, digits);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

---

<a id="26-power--exponentiation"></a>

# 26. Power / Exponentiation

<a id="simple-power"></a>

## Simple Power

Calculate `a^b`:

```cpp
long long power(long long a, int b) {
    long long result = 1;

    while (b--)
        result *= a;

    return result;
}

cout << power(2, 5);

// Output: 32
```

**▶ Console output:**
```text
32
```

**Time:** `O(b)`

---

<a id="27-fast-exponentiation"></a>

# 27. Fast Exponentiation

Instead of multiplying `a` `b` times, repeatedly square the base.

```cpp
long long power(long long a, long long b) {
    long long result = 1;

    while (b > 0) {

        if (b & 1)
            result *= a;

        a *= a;
        b >>= 1;
    }

    return result;
}

cout << power(2, 10);

// Output: 1024
```

**▶ Console output:**
```text
1024
```

Core pattern:

```text
if exponent is odd → multiply result
square base
divide exponent by 2
```

**Time:** `O(log b)`  
**Space:** `O(1)`

---

<a id="28-modular-arithmetic"></a>

# 28. Modular Arithmetic

When a problem asks for:

```text
answer % MOD
```

keep values modulo `MOD` during calculations.

Basic rules:

```text
(a + b) % MOD = ((a % MOD) + (b % MOD)) % MOD

(a × b) % MOD = ((a % MOD) × (b % MOD)) % MOD
```

Example:

```cpp
const long long MOD = 1000000007;

long long a = 1000000006;
long long b = 5;

cout << (a + b) % MOD;

// Output: 4
```

**▶ Console output:**
```text
4
```

---

<a id="29-modular-multiplication"></a>

# 29. Modular Multiplication

For normal values:

```cpp
long long result = (a * b) % MOD;

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

But if `a*b` can overflow `long long`, use `__int128`:

```cpp
long long modMultiply(long long a,
                      long long b,
                      long long mod) {

    return static_cast<long long>(
        (__int128)a * b % mod
    );
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `cout << modMultiply(123456789, 987654321, 1000000007);` — `__int128` needs a 64-bit GCC/Clang target (the 32-bit MinGW g++ used for this file rejects it), so this value was checked with Python's exact integers.

**▶ Console output:**
```text
259106859
```

Useful when values are close to `long long` limits.

---

<a id="30-modular-exponentiation"></a>

# 30. Modular Exponentiation

Extremely important DSA pattern.

```cpp
long long modPow(long long a,
                 long long b,
                 long long mod) {

    if (mod <= 0 || b < 0) throw invalid_argument("invalid modular-power domain");
    long long result = 1 % mod;

    a %= mod;
    if (a < 0) a += mod;

    while (b > 0) {

        if (b & 1)
            result = result * a % mod;

        a = a * a % mod;
        b >>= 1;
    }

    return result;
}

cout << modPow(2, 10, 1000);

// Output: 24
```

**▶ Console output:**
```text
24
```

**Time:** `O(log b)`  
**Space:** `O(1)`

---

<a id="31-modular-inverse"></a>

# 31. Modular Inverse

For prime `MOD` and `a` not divisible by `MOD`:

```text
a⁻¹ ≡ a^(MOD-2) mod MOD
```

So:

```cpp
long long modInverse(long long a, long long MOD) {
    return modPow(a, MOD - 2, MOD);
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `modPow` from section 30; `cout << modInverse(3, 1000000007);` (3 × 333333336 ≡ 1).

**▶ Console output:**
```text
333333336
```

Example:

```cpp
const long long MOD = 1000000007;

cout << modInverse(2, MOD);

// Output: 500000004
```

*Sample:* `modPow` and `modInverse` from above.

**▶ Console output:**
```text
500000004
```

This relies on **Fermat's Little Theorem**.

---

<a id="32-fast-power--recursive-version"></a>

# 32. Fast Power — Recursive Version

```cpp
long long power(long long a, long long b) {

    if (b == 0)
        return 1;

    long long half = power(a, b / 2);

    if (b % 2 == 0)
        return half * half;

    return a * half * half;
}

cout << power(2, 5);

// Output: 32
```

**▶ Console output:**
```text
32
```

**Time:** `O(log b)`  
**Space:** `O(log b)` recursion stack.

---

<a id="33-square-root"></a>

# 33. Square Root

<a id="using-sqrt"></a>

## Using `sqrt()`

```cpp
int n = 49;

cout << sqrt(n);

// Output: 7
```

**▶ Console output:**
```text
7
```

Include:

```cpp
#include <cmath>

// Result: Makes the declared library APIs available; no runtime output.
```

But floating-point results may need care for exact integer problems.

---

<a id="34-integer-square-root"></a>

# 34. Integer Square Root

Find:

```text
floor(√n)
```

using binary search.

```cpp
long long integerSqrt(long long n) {
    if (n < 0) throw invalid_argument("negative square-root input");
    if (n < 2) return n;

    long long l = 1, r = n;
    long long ans = 0;

    while (l <= r) {

        long long mid = l + (r - l) / 2;

        if (mid <= n / mid) {
            ans = mid;
            l = mid + 1;
        }
        else {
            r = mid - 1;
        }
    }

    return ans;
}

cout << integerSqrt(50);

// Output: 7
```

**▶ Console output:**
```text
7
```

**Time:** `O(log n)`  
**Space:** `O(1)`

Notice:

```cpp
mid <= n / mid

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

instead of:

```cpp
mid * mid <= n

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

to avoid overflow.

---

<a id="35-perfect-square"></a>

# 35. Perfect Square

```cpp
long long root = integerSqrt(n);

if (root * root == n)
    cout << "Perfect Square";
else
    cout << "Not Perfect Square";

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `long long n = 49;` and `integerSqrt` from section 34.

**▶ Console output:**
```text
Perfect Square
```

For extremely large values, compare using division or wider integer types to avoid overflow.

---

<a id="36-even--odd-using-bitwise"></a>

# 36. Even / Odd Using Bitwise

Already covered bitwise operators, but this is an important mathematical coding pattern:

```cpp
int n = 17;

if (n & 1)
    cout << "Odd";
else
    cout << "Even";

// Output: Odd
```

**▶ Console output:**
```text
Odd
```

---

<a id="37-power-of-two"></a>

# 37. Power of Two

```cpp
bool isPowerOfTwo(long long n) {
    return n > 0 && (n & (n - 1)) == 0;
}

cout << isPowerOfTwo(16);

// Output: 1
```

**▶ Console output:**
```text
1
```

Reason:

```text
Power of 2 → exactly one set bit
```

---

<a id="38-number-of-set-bits"></a>

# 38. Number of Set Bits

```cpp
int n = 13; // 1101

cout << __builtin_popcount(n);

// Output: 3
```

**▶ Console output:**
```text
3
```

For `long long`:

```cpp
__builtin_popcountll(n);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Manual Kernighan pattern:

```cpp
int count = 0;

while (n) {
    n &= (n - 1);
    count++;
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

*Sample:* `int n = 13;` (`1101`), then `cout << count;`

**▶ Console output:**
```text
3
```

Each iteration removes one set bit.

**Time:** `O(number of set bits)`

---

<a id="39-trailing-zeros-in-binary"></a>

# 39. Trailing Zeros in Binary

For a positive integer:

```cpp
int n = 40; // 101000

cout << __builtin_ctz(n);

// Output: 3
```

**▶ Console output:**
```text
3
```

For `long long`:

```cpp
__builtin_ctzll(n);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

**Do not call `__builtin_ctz(0)`** because zero has no set bit.

---

<a id="40-highest-set-bit"></a>

# 40. Highest Set Bit

```cpp
int n = 20; // 10100

int pos = 31 - __builtin_clz(n);

cout << pos;

// Output: 4
```

**▶ Console output:**
```text
4
```

Here positions start from `0`.

For `long long`:

```cpp
int pos = 63 - __builtin_clzll(n);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Again, `n` must be non-zero.

---

<a id="41-xor--missing-practical-patterns"></a>

# 41. XOR — Missing Practical Patterns

<a id="xor-from-1-to-n"></a>

## XOR from `1` to `n`

Pattern depends on `n % 4`:

```text
n % 4 = 0 → n
n % 4 = 1 → 1
n % 4 = 2 → n + 1
n % 4 = 3 → 0
```

```cpp
int xorN(int n) {

    switch (n % 4) {
        case 0: return n;
        case 1: return 1;
        case 2: return n + 1;
        default: return 0;
    }
}

cout << xorN(5);

// Output: 1
```

**▶ Console output:**
```text
1
```

Because:

```text
1 ^ 2 ^ 3 ^ 4 ^ 5 = 1
```

**Time:** `O(1)`

---

<a id="42-missing-number-using-xor"></a>

# 42. Missing Number Using XOR

Array contains numbers from `0` to `n`, with one missing.

```cpp
vector<int> a = {3, 0, 1};

int n = a.size();
int ans = n;

for (int i = 0; i < n; i++)
    ans ^= i ^ a[i];

cout << ans;

// Output: 2
```

**▶ Console output:**
```text
2
```

**Time:** `O(n)`  
**Space:** `O(1)`

---

<a id="43-count-factors--number-of-divisors"></a>

# 43. Count Factors / Number of Divisors

If:

```text
n = p₁^a × p₂^b × ...
```

then:

```text
Number of divisors = (a+1)(b+1)...
```

For:

```text
12 = 2² × 3¹
```

```text
divisors = (2+1)(1+1) = 6
```

After factorisation:

```cpp
int countDivisors(int n) {

    int ans = 1;

    for (int p = 2; p <= n / p; p++) {

        if (n % p == 0) {

            int exponent = 0;

            while (n % p == 0) {
                n /= p;
                exponent++;
            }

            ans *= exponent + 1;
        }
    }

    if (n > 1)
        ans *= 2;

    return ans;
}

cout << countDivisors(12);

// Output: 6
```

**▶ Console output:**
```text
6
```

**Time:** `O(√n)`

---

<a id="44-sum-of-divisors"></a>

# 44. Sum of Divisors

For:

```text
n = p^a
```

sum contribution is:

```text
1 + p + p² + ... + pᵃ
```

For:

```text
12 = 2² × 3
```

```text
sum = (1+2+4)(1+3)
    = 7 × 4
    = 28
```

Practical `O(√n)` version:

```cpp
int n = 12;
int sum = 0;

for (int i = 1; i <= n / i; i++) {

    if (n % i == 0) {

        sum += i;

        if (i != n / i)
            sum += n / i;
    }
}

cout << sum;

// Output: 28
```

**▶ Console output:**
```text
28
```

---

<a id="45-factorial"></a>

# 45. Factorial

```cpp
long long fact(int n) {

    long long ans = 1;

    for (int i = 2; i <= n; i++)
        ans *= i;

    return ans;
}

cout << fact(5);

// Output: 120
```

**▶ Console output:**
```text
120
```

**Time:** `O(n)`  
**Space:** `O(1)`

For large `n`, normal integer types overflow quickly.

---

<a id="46-factorial-modulo-mod"></a>

# 46. Factorial Modulo `MOD`

```cpp
const long long MOD = 1000000007;

long long fact = 1;

for (int i = 1; i <= n; i++)
    fact = fact * i % MOD;

cout << fact;

// Result: Prints the shown expression or traversal for the section's input data; prior declarations are required.
```

*Sample:* `int n = 10;`

**▶ Console output:**
```text
3628800
```

The `% MOD` is applied at every multiplication to keep values manageable.

---

<a id="47-trailing-zeros-in-factorial"></a>

# 47. Trailing Zeros in Factorial

Number of trailing zeros in `n!` equals the number of factors of `5`.

```cpp
int trailingZeros(int n) {

    int count = 0;

    while (n > 0) {
        n /= 5;
        count += n;
    }

    return count;
}

cout << trailingZeros(100);

// Output: 24
```

**▶ Console output:**
```text
24
```

Why repeated division?

```text
25 contributes two factors of 5
125 contributes three, etc.
```

**Time:** `O(log₅ n)`.

---

<a id="48-combination--ncr-basic-formula"></a>

# 48. Combination — `nCr` Basic Formula

```text
nCr = n! / (r!(n-r)!)
```

For small values:

```cpp
long long nCr(int n, int r) {
    if (n < 0 || r < 0 || r > n) return 0;

    if (r > n - r)
        r = n - r;

    long long ans = 1;

    for (int i = 1; i <= r; i++) {
        ans = ans * (n - i + 1) / i;
    }

    return ans;
}

cout << nCr(5, 2);

// Output: 10
```

**▶ Console output:**
```text
10
```

For large `n` with modulo, use factorial + modular inverse rather than direct division.

---

<a id="49-fibonacci--iterative"></a>

# 49. Fibonacci — Iterative

Basic recursion was already covered; the iterative coding pattern is useful.

```cpp
long long a = 0, b = 1;

for (int i = 0; i < 7; i++) {
    cout << a << " ";

    long long c = a + b;
    a = b;
    b = c;
}

// Output: 0 1 1 2 3 5 8
```

**▶ Console output:**
```text
0 1 1 2 3 5 8 
```

**Time:** `O(n)`  
**Space:** `O(1)`

---

<a id="50-mathematical-coding-patterns--quick-recall"></a>

# 50. Mathematical Coding Patterns — Quick Recall

<a id="digit-problems"></a>

## Digit Problems

```text
digit = n % 10
n /= 10
```

Used for:

```text
sum of digits
count digits
reverse number
palindrome
Armstrong
digit frequency
```

---

<a id="divisor-problems"></a>

## Divisor Problems

```text
for i = 1 to √n
if n % i == 0
```

Used for:

```text
checking factors
printing divisors
counting divisors
sum of divisors
```

---

<a id="prime-problems"></a>

## Prime Problems

```text
check divisors only up to √n
```

For many numbers:

```text
Sieve
```

For repeated factorisation:

```text
SPF
```

---

<a id="gcd--lcm"></a>

## GCD / LCM

```text
GCD → Euclid
LCM → (a/GCD) × b
```

---

<a id="exponentiation"></a>

## Exponentiation

```text
normal power      → O(n)
fast exponentiation → O(log n)
modular power     → fast exponentiation + %
```

---

<a id="bit-tricks"></a>

## Bit Tricks

```text
Odd?               → n & 1
Power of 2?        → n & (n-1)
Remove set bit     → n &= n-1
Count set bits     → popcount
Toggle bit         → n ^ (1<<k)
Set bit            → n | (1<<k)
Clear bit          → n & ~(1<<k)
```

---

<a id="51-useful-c-mathematical-functions"></a>

# 51. Useful C++ Mathematical Functions

```cpp
abs(x);             // absolute value
sqrt(x);            // square root
pow(a, b);          // power
floor(x);           // floor
ceil(x);            // ceiling
round(x);           // nearest integer

gcd(a, b);          // GCD
lcm(a, b);          // LCM

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

For GCD/LCM:

```cpp
#include <numeric>

// Result: Makes the declared library APIs available; no runtime output.
```

For mathematical functions:

```cpp
#include <cmath>

// Result: Makes the declared library APIs available; no runtime output.
```

---

<a id="52-abs-and-overflow-awareness"></a>

# 52. `abs()` and Overflow Awareness

```cpp
int x = -25;

cout << abs(x);

// Output: 25
```

**▶ Console output:**
```text
25
```

For `long long`:

```cpp
long long x = -10000000000LL;

cout << llabs(x);

// Output: 10000000000
```

**▶ Console output:**
```text
10000000000
```

---

<a id="53-ceiling-division"></a>

# 53. Ceiling Division

A very useful DSA pattern for positive integers:

```cpp
int a = 10, b = 3;

int result = (a + b - 1) / b;

cout << result;

// Output: 4
```

**▶ Console output:**
```text
4
```

Mathematically:

```text
ceil(a/b) = (a+b-1)/b
```

for positive integers.

---

<a id="54-overflow-safe-midpoint"></a>

# 54. Overflow-Safe Midpoint

For binary search:

```cpp
int mid = l + (r - l) / 2;

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

instead of:

```cpp
int mid = (l + r) / 2;

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

For very large integer calculations, also watch expressions such as:

```cpp
a * b
mid * mid

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

and use appropriate wider types or division-based comparisons.

---

<a id="55-int_max-llong_max"></a>

# 55. `INT_MAX`, `LLONG_MAX`

Useful for initialization in algorithms:

```cpp
int mn = INT_MAX;
long long big = LLONG_MAX;

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Example:

```cpp
int mn = INT_MAX;

for (int x : v)
    mn = min(mn, x);

cout << mn;

// Output: minimum element
```

*Sample:* `vector<int> v = {40, 15, 72, 8, 31};`

**▶ Console output:**
```text
8
```

---

<a id="56-important-missing-c-utility--stringstream"></a>

# 56. Important Missing C++ Utility — `stringstream`

Useful for converting/splitting text.

```cpp
stringstream ss("10 20 30");

int x;

while (ss >> x)
    cout << x << " ";

// Output: 10 20 30
```

**▶ Console output:**
```text
10 20 30 
```

Include:

```cpp
#include <sstream>

// Result: Makes the declared library APIs available; no runtime output.
```

---

<a id="57-fast-io"></a>

# 57. Fast I/O

Useful when input size is large. <bits/stdc++.h> is a GCC-specific convenience header; portable programs include the standard headers they use. With synchronization disabled, avoid mixing C stdio and C++ stream I/O.

```cpp
ios::sync_with_stdio(false);
cin.tie(nullptr);

// Result: Applies the shown declarations/operations to the section's data; no console output is requested.
```

Typical program beginning:

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {

    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    // code
}

// Result: Defines the shown operation; its return value/state changes occur when called with the section's valid inputs.
```

---

<a id="58-list-vs-vector--quick-selection"></a>

# 58. `list` vs `vector` — Quick Selection

```text
vector
→ fast random access
→ dynamic contiguous array
→ usually default choice

list
→ doubly linked list
→ efficient insertion/deletion with iterator
→ no random access

forward_list
→ singly linked list
→ lower memory than list
→ forward traversal only

deque
→ efficient operations at both ends
→ random access supported
```

---

<a id="59-mathematics--dsa-tool-selection"></a>

# 59. Mathematics + DSA Tool Selection

```text
One number prime check
        ↓
Trial division up to √n

All primes ≤ N
        ↓
Sieve of Eratosthenes

Repeated factorisation of many numbers
        ↓
SPF

GCD
        ↓
Euclid / std::gcd

LCM
        ↓
(a / gcd(a,b)) × b

Print divisors
        ↓
Loop to √n

Power
        ↓
Fast exponentiation

Power under MOD
        ↓
Modular exponentiation

Huge multiplication under MOD
        ↓
__int128 if necessary

Integer √n
        ↓
Binary search

Frequency
        ↓
unordered_map

Sorted unique values
        ↓
set

Sorted duplicates
        ↓
multiset

Same key multiple times
        ↓
multimap

Insert/delete around both ends
        ↓
deque

Linked-list style STL operations
        ↓
list / forward_list
```

---

<a id="60-ultra-quick-mathematics-formula-sheet"></a>

# 60. Ultra-Quick Mathematics Formula Sheet

```text
Digit:
digit = n % 10
n /= 10

Reverse:
rev = rev * 10 + digit

Prime:
check i <= √n

GCD:
gcd(a,b) = gcd(b,a%b)

LCM:
LCM = (a/GCD) × b

Divisors:
check i <= √n
pair = i and n/i

Number of divisors:
n = p₁^a × p₂^b ...
count = (a+1)(b+1)...

Power:
a^b

Fast Power:
square base + halve exponent

Modulo:
(a+b)%M
(a×b)%M

Power of 2:
n > 0 && (n & (n-1)) == 0

Odd:
n & 1

Remove lowest set bit:
n & (n-1)

Trailing zeros in n!:
n/5 + n/25 + n/125 + ...

Ceiling division:
(a+b-1)/b    [positive integers]
```

---

<a id="61-final-new-topic-revision-map"></a>

# 61. Final New-Topic Revision Map

```text
NEW C++ / STL
│
├── list
│   ├── push/pop
│   ├── insert
│   ├── erase
│   ├── sort
│   ├── reverse
│   ├── remove
│   └── unique
│
├── forward_list
├── array
├── multimap
├── tuple
├── iterators
├── iterator erase pattern
├── stringstream
└── fast I/O
│
└── MATHEMATICS FOR DSA
    │
    ├── Digit Extraction
    ├── Digit Count
    ├── Digit Sum
    ├── Number Reverse
    ├── Palindrome
    ├── Prime Check
    ├── Sieve
    ├── GCD
    ├── LCM
    ├── Divisors
    ├── Prime Factors
    ├── Prime Factorisation
    ├── SPF
    ├── Armstrong
    ├── Power
    ├── Fast Exponentiation
    ├── Modular Arithmetic
    ├── Modular Multiplication
    ├── Modular Power
    ├── Modular Inverse
    ├── Square Root
    ├── Integer Square Root
    ├── Perfect Square
    ├── Set Bits
    ├── XOR 1..N
    ├── Missing Number
    ├── Number of Divisors
    ├── Sum of Divisors
    ├── Factorial
    ├── Trailing Zeros
    ├── nCr
    ├── Fibonacci Iteration
    ├── Ceiling Division
    └── Overflow-safe calculations
```



<a id="original-user-requests"></a>

# Original user requests

## User

Original custom instructions no longer available

Help me with a QUICK, COMPLETE, and SYSTEMATIC REVISION of C++ with Data Structures in SIMPLE and CLEAR language, following a PROPER LOGICAL SEQUENCE from fundamentals to practically useful concepts.

## 1. Revision Style & Depth

- This must be PURE REVISION, NOT a detailed teaching session.
- Keep the revision QUICK but COMPLETE.
- Do NOT provide in-depth theory, conceptual discussions, or unnecessarily lengthy explanations.
- Use CONCISE explanations and EFFICIENT PRACTICAL CODE EXAMPLES instead of lengthy prose.
- Light theory is allowed when necessary, preferably in just 1–2 lines.
- The primary focus must remain on QUICK CODE-FOCUSED REVISION.
- The goal is to make the revision complete enough to cover important concepts while still being fast to read and revise.

## 2. Code-Focused Revision

Give strong priority to practical code revision rather than theoretical descriptions.

For programming concepts, focus on things such as:

- Declaration
- Initialization
- Syntax
- Data types
- Variables
- Constants
- Input
- Output
- Expressions
- Operations
- Operators
- Control flow
- Functions
- Classes/objects
- Data structures
- Algorithms
- Relevant C++ syntax and commonly used constructs
- Other practically important code patterns required for the topic

Basically, focus on WHAT TO WRITE IN CODE, HOW TO WRITE IT, and WHAT IT PRODUCES.

Whenever possible, explain a concept using a short, efficient practical code example instead of explaining it through lengthy theory.

## 3. Practical Code Examples + Expected Output

For practical code examples:

- Keep examples SHORT, EFFICIENT, and EASY TO REVISE.
- Show the actual C++ syntax clearly.
- Show the EXPECTED OUTPUT directly through comments INSIDE THE CODE itself.
- Use comments efficiently so that I can quickly understand both:
  1. the syntax/code being used, and
  2. the resulting output.

Example format:

```cpp
int a = 10;
int b = 20;
cout << a + b;

// Output: 30


```


## User

Help me with a **QUICK, COMPLETE, and SYSTEMATIC REVISION of C++ with DSA**, but **ONLY cover topics that have NOT already been properly covered earlier in this chat, or topics that were covered only briefly / at a basic level**.

### 1. Scope — ONLY New or Insufficiently Covered Topics

First, consider everything about C++ and DSA that has already been explained earlier in this chat.

- **Do NOT repeat topics that have already been properly covered.**
- If a topic was covered earlier but only at a **basic level**, cover the **missing/advanced/practically useful parts only**.
- If a topic was mentioned but not sufficiently revised, cover the parts that are still missing.
- If a topic was already fully covered, **do not explain it again**; simply write:

`Topic Name (repeated)`

- **Prioritize NEW and INSUFFICIENTLY COVERED topics.**
- Do not waste revision space repeating concepts, definitions, syntax, or examples that have already been covered.
- However, **do not omit important concepts merely to make the revision shorter**.

For this revision, give particular attention to topics that were previously **not covered or were covered only at a basic level**, such as:

- Trees and important tree concepts/operations
- Dynamic Programming (DP)
- Graphs and important graph algorithms
- `multiset`
- `deque`
- `try-catch`
- Error/exception handling
- Bitwise operators
- XOR and other practically important bitwise operations
- STL and important STL containers/functions
- DSU / Disjoint Set Union / Union-Find
- Backtracking
- And other important C++/DSA topics that remain uncovered or insufficiently covered

These are examples of priority areas, **not a limitation on the scope**. Include other important missing or weakly covered C++/DSA concepts as necessary.

---

### 2. Revision Style — PURE REVISION

This must be **PURE REVISION**, NOT a detailed teaching session.

- Keep the revision **QUICK but COMPLETE**.
- Do **NOT** provide in-depth theory or lengthy conceptual discussions.
- Use **concise explanations** and **efficient practical code examples** instead of unnecessarily lengthy prose.
- Light theory is allowed when necessary, preferably in **1–2 lines**.
- The primary focus must remain on **QUICK, CODE-FOCUSED REVISION**.
- The goal is to make the revision **complete enough to cover important concepts while still being fast to read and revise**.

Do not sacrifice important concepts just to make the response shorter.

---

### 3. Code-Focused Revision

Give strong priority to **practical code revision**.

For every programming concept, focus mainly on:

- Declaration
- Initialization
- Syntax
- Data types
- Variables
- Input
- Output
- Expressions
- Operations
- Operators
- Control flow
- Functions
- Classes/objects where relevant
- Data structures
- Algorithms
- Relevant C++ syntax
- Commonly used constructs
- Important practical code patterns
- Standard library/STL syntax where relevant

Basically, focus on:

**WHAT TO WRITE → HOW TO WRITE IT → WHAT IT PRODUCES**

Whenever possible, explain a concept through a **short, efficient practical code example** rather than lengthy prose.

---

### 4. Practical Code Examples + Expected Output

Whenever a code example is useful:

- Keep it **SHORT, EFFICIENT, and EASY TO REVISE**.
- Show the actual C++ syntax clearly.
- Prefer standard, clean, commonly used C++ syntax.
- Show the **EXPECTED OUTPUT directly through comments INSIDE the code itself**.
- Use comments efficiently so that I can quickly understand both:
  1. the syntax/code being used, and
  2. the resulting output.

Use this style:

```cpp
int a = 10;
int b = 20;

cout << a + b;

// Output: 30

```

For examples involving input, show the expected input/output when useful:

```cpp
int n;
cin >> n;

cout << n * n;

// Input: 5
// Output: 25

```

For algorithms and data structures, prefer **short standard implementations** that are easy to memorize and reproduce in an exam.

---

### 5. Cover Basic Theory Only When Starting a NEW Big Topic

When starting a **new major topic**, briefly include the basic theory required to understand the code.

For example:

- What a tree is
- What a graph is
- What DP means
- What DSU is
- What backtracking is

But keep this theory **LIGHT and concise**, preferably just enough to establish the concept before moving immediately into syntax, operations, implementation, and code.

For **smaller subtopics**, do not repeatedly provide theoretical introductions.

The focus should remain on **practical code revision**.

---

### 6. Good / Standard Coding Practices

When a good or standard practice is relevant:

- **Integrate it directly into the relevant topic/code/example.**
- Do NOT create a separate section such as “Best Practices” or “Good Practices.”
- Keep the revision notes **concise, direct, and straightforward**.

For example, if `const`, references, `nullptr`, `static_cast`, efficient parameter passing, or another standard practice is appropriate, simply use it naturally in the relevant code and briefly mention it if necessary.

---

### 7. Include Only the Minimum Necessary Outside the Core Concept

When something outside the current concept is required to understand or implement it:

- Include **ONLY the minimum necessary information**.
- Do not go into a separate detailed explanation of that supporting concept.
- If that supporting concept has already been covered, mark it as:

`Topic Name (repeated)`

This prevents unnecessary expansion and keeps the revision fast.

---

### 8. DSA Coverage

For DSA topics, revise both the **core concept and the important practical implementation patterns**, but keep everything concise.

Depending on what has already been covered, include relevant areas such as:

- Arrays
- Strings
- Linked Lists
- Stack
- Queue
- Circular Queue
- Deque
- Priority Queue
- Trees
- Binary Trees
- BST
- Heap
- Graphs
- BFS
- DFS
- Hashing
- `set`
- `multiset`
- `map`
- `unordered_map`
- STL containers and algorithms
- Recursion
- Backtracking
- Searching
- Sorting
- Greedy algorithms
- Dynamic Programming
- DSU / Union-Find
- Bit manipulation
- XOR-based techniques
- Other important C++/DSA concepts that remain uncovered or insufficiently covered

**Do not blindly explain all of these again.** Only cover the portions that are new, missing, weakly covered, or previously covered only at a basic level.

---

### 9. Complexity

For algorithms/data structures where complexity is relevant, include the important **time and space complexity** concisely.

Example:

```text
Binary Search
Time: O(log n)
Space: O(1)

```

Do not provide lengthy complexity theory unless it is necessary for understanding the topic.

---

### 10. What NOT to Include

For this revision, **DO NOT include**:

- Interview questions
- Interview preparation
- Practice questions
- Questions designed to test my revision
- Quizzes
- “Try this yourself” sections
- In-depth explanations specifically for semester-exam preparation
- Long theoretical discussions
- Unnecessarily lengthy prose
- Separate “Most Important Topics for Semester Exams” sections
- Revision through questions

I want **revision notes, not question-based revision**.

---

### 11. Organization and Sequence

Follow a **PROPER LOGICAL SEQUENCE**, moving from prerequisites to more advanced/practically useful concepts.

Within each major topic:

1. Give a very brief introduction/theory if it is a NEW major topic.
2. Cover the essential syntax/structure.
3. Cover important operations.
4. Show concise practical code.
5. Show expected output inside the code comments.
6. Include important implementation patterns.
7. Include time/space complexity where relevant.
8. Move to the next subtopic without unnecessary repetition.

Use clear **topics and subtopics** so that the revision is easy to scan.

---

### 12. Final Requirement — Complete but Quick

The most important balance is:

> **COMPLETE COVERAGE + QUICK REVISION + CODE FOCUS**

Do not make the revision unnecessarily long through explanations, but also **do not leave out important concepts merely because they require additional lines**.

If a concept is important, include it concisely.

If a concept is already properly covered, do not repeat it.

If it was only partially/basicly covered, revise **only what is missing or insufficient**.

If it is new, give a **brief theoretical introduction followed by code-focused revision**.

Always prioritize **new information and missing practical knowledge** over repetition.

The final revision should feel like **compact, comprehensive C++ + DSA revision notes that I can quickly read, understand, memorize, and use for coding**, rather than a detailed lecture.



## User

Help me with a **QUICK, COMPLETE, and SYSTEMATIC REVISION of C++ with DSA**, but **ONLY COVER topics that have NOT already been properly covered earlier in this chat**.

In particular, prioritize **STL topics that have not yet been covered**, such as `list`, and **Mathematics for DSA + how to implement mathematical logic/problems in C++ code**, including topics such as:

- Prime Numbers Logic
- Sieve of Eratosthenes
- GCD using Euclid's Algorithm
- LCM
- Armstrong Number Logic
- Modular Arithmetic
- Fast Exponentiation
- Power Exponentiation
- Print All Divisors of a Number
- Check Whether a Number is Prime or Not
- Print All Prime Factors of a Number
- Smallest Prime Factor (SPF)
- Prime Factorisation
- Find Square Root of a Number
- And other important Mathematics-for-DSA concepts and coding patterns that have not already been covered

These are examples of the areas I want prioritized, **not a restriction on the scope**. If there are other important C++/DSA topics that have not been covered earlier in this chat, include them as well.

---

## 1. ONLY COVER NEW / NOT-YET-COVERED TOPICS

Before revising anything, consider everything that has already been explained earlier in **this chat**.

- **Do NOT re-explain topics that have already been properly covered.**
- If something has already been properly explained earlier, simply write:

`Topic Name (repeated)`

- Do not repeat its theory, syntax, code examples, explanations, or other revision material.
- Avoid unnecessary repetition of information that has already been covered.
- Prioritize **new and previously uncovered topics**.
- If a topic has only been mentioned but not actually explained/revised properly, treat it as **not sufficiently covered** and revise it.
- If a topic was covered only very briefly or at a basic level, cover the **important missing parts only**, rather than unnecessarily repeating everything from the beginning.
- **Do NOT create a separate section listing topics that were already sufficiently covered earlier.**
- Do not create an “Already sufficiently covered earlier” section or any equivalent section.
- Simply handle repeated topics inline by writing:

`Topic Name (repeated)`

Do not omit an important new concept merely because the overall revision needs to remain quick.

---

## 2. PURE REVISION — NOT DETAILED TEACHING

This must be **PURE REVISION**, NOT an in-depth teaching session.

- Keep the revision **QUICK but COMPLETE**.
- Do **NOT** provide in-depth theory or lengthy conceptual explanations.
- Use **concise explanations** and **efficient practical code examples** instead of unnecessarily lengthy prose.
- Light theory is completely fine when necessary, preferably in **1–2 lines**.
- Keep the focus strongly on **practical coding and quick revision**.
- The goal is to make the revision **complete enough to cover important concepts while still being fast to read and revise**.

Do not make the revision artificially short by removing important concepts.

---

## 3. STRONG CODE-FOCUSED REVISION

Give strong priority to **WHAT TO WRITE IN CODE and HOW TO WRITE IT**.

For each relevant concept, focus on things such as:

- Declaration
- Initialization
- Syntax
- Data types
- Variables
- Constants
- Input
- Output
- Expressions
- Operations
- Operators
- Control flow
- Functions
- Classes/objects where relevant
- STL syntax
- Data structures
- Algorithms
- Mathematical logic
- Mathematical formulas required for implementation
- Common coding patterns
- Standard C++ constructs
- Practical implementation techniques

Basically, focus on:

**WHAT TO WRITE → HOW TO WRITE IT → WHAT IT DOES → WHAT OUTPUT IT PRODUCES**

The revision should primarily help me remember **how to implement things in C++**, rather than give lengthy descriptions of what they mean.

---

## 4. MATHEMATICS FOR DSA — FOCUS ON CODING LOGIC

For Mathematics-for-DSA topics, focus especially on **how to convert the mathematical idea into C++ code**.

For example, cover practical coding patterns for:

- Checking whether a number is prime
- Generating prime numbers
- Sieve of Eratosthenes
- Finding GCD
- Finding LCM
- Euclid's Algorithm
- Armstrong number checking
- Modular arithmetic
- Modular multiplication where relevant
- Modular exponentiation / fast exponentiation
- Ordinary power/exponentiation
- Printing all divisors
- Finding divisors efficiently
- Finding prime factors
- Prime factorisation
- Smallest Prime Factor (SPF)
- Finding square root
- Integer square root where relevant
- Number properties commonly used in DSA
- Other important mathematical coding techniques useful in DSA

Do not turn these into lengthy mathematics lessons.

Instead, give the **minimum necessary mathematical idea/formula**, followed quickly by the **C++ implementation and important coding pattern**.

---

## 5. PRACTICAL CODE EXAMPLES + EXPECTED OUTPUT

Whenever a code example is provided:

- Keep it **SHORT, EFFICIENT, and EASY TO REVISE**.
- Show the actual C++ syntax clearly.
- Prefer clean, standard, commonly used C++ syntax.
- Show the **EXPECTED OUTPUT directly through comments INSIDE the code itself**.
- Use comments efficiently so I can quickly understand:
  1. what syntax/code is being used, and
  2. what result/output it produces.

Use a format such as:

```cpp
int a = 10;
int b = 20;

cout << a + b;

// Output: 30

```

For input-based examples:

```cpp
int n;
cin >> n;

cout << n * n;

// Input: 5
// Output: 25

```

For algorithms, use small examples wherever possible so that the implementation remains easy to understand and revise.

---

## 6. CODE EXAMPLES SHOULD BE EFFICIENT AND STANDARD

Prefer **standard and practically useful implementations** rather than unnecessarily verbose code.

When there are multiple ways to implement something:

- Prefer the commonly used C++ approach.
- Prefer efficient implementations where the difference is meaningful.
- Prefer code that is easy to reproduce in an exam or coding environment.
- Avoid unnecessary abstraction, helper functions, or extra code unless they make the implementation clearer or are actually required.
- Use good/standard C++ practices naturally in the code.

However, **do not sacrifice an important concept or implementation detail merely to make the code shorter**.

---

## 7. GOOD / STANDARD PRACTICES — INTEGRATE THEM DIRECTLY

When a good or standard coding practice is relevant:

- **Directly integrate it into the relevant explanation or code.**
- Do NOT create a separate section for “Good Practices”, “Best Practices”, or similar.
- Keep the revision notes concise and straightforward.

For example, if a standard practice involves:

- `const`
- `nullptr`
- references
- `static_cast`
- efficient parameter passing
- appropriate STL usage
- avoiding unnecessary copies
- safer/clearer syntax

then simply use or mention it naturally where relevant.

The goal is to keep the notes **straightforward rather than fragmented into many separate sections**.

---

## 8. MINIMUM NECESSARY SUPPORTING KNOWLEDGE

When something outside the current concept is required to understand or implement it:

- Include **ONLY the minimum necessary information**.
- Do not start a detailed explanation of the supporting concept.
- If the supporting concept was already properly covered earlier, do not re-explain it; simply write:

`Topic Name (repeated)`

Then continue with the new concept.

For example, if a new DSA algorithm requires a `vector`, explain only the minimum `vector` syntax needed if it has not already been covered. Do not restart the complete `vector` topic unnecessarily.

---

## 9. LIGHT THEORY ONLY AT THE START OF A NEW BIG TOPIC

When starting a **NEW MAJOR TOPIC**, briefly introduce the basic theory required to understand it.

For example, when beginning a new major area such as:

- Mathematics for DSA
- Trees
- Graphs
- Dynamic Programming
- STL
- Backtracking
- DSU

give a **very short introduction** before moving into practical revision.

Keep this introduction light — generally **one or two lines or a few concise points**.

For **smaller subtopics**, do not repeatedly provide theoretical introductions.

The focus must remain on **code-focused revision**.

---

## 10. STL REVISION

Include important STL concepts that have **not already been covered**.

For each new STL container/function, focus on practical usage such as:

- Declaration
- Initialization
- Insertion
- Deletion
- Access
- Traversal
- Searching
- Sorting where relevant
- Important member functions
- Common syntax
- Important differences where necessary
- Small practical examples
- Expected output
- Relevant complexity

Prioritize useful STL components such as:

- `vector`
- `array`
- `list`
- `forward_list`
- `deque`
- `stack`
- `queue`
- `priority_queue`
- `set`
- `multiset`
- `unordered_set`
- `map`
- `multimap`
- `unordered_map`
- `pair`
- `tuple` where relevant
- STL algorithms
- Iterators
- Comparators
- `sort()`
- `reverse()`
- `find()`
- `binary_search()`
- `lower_bound()`
- `upper_bound()`
- `min_element()`
- `max_element()`
- Other important STL functionality

**But do NOT repeat STL topics that have already been properly covered earlier.**

Only revise their missing or insufficiently covered parts.

---

## 11. DSA TOPICS

For DSA, cover important topics that have **not already been properly covered**, including their practical implementation patterns.

Potential areas include:

- Arrays
- Strings
- Linked Lists
- Stack
- Queue
- Circular Queue
- Deque
- Trees
- Binary Trees
- BST
- Heap
- Priority Queue
- Hashing
- Graphs
- BFS
- DFS
- Searching
- Sorting
- Recursion
- Backtracking
- Greedy Algorithms
- Dynamic Programming
- DSU / Disjoint Set Union / Union-Find
- Bit Manipulation
- XOR techniques
- STL-based DSA techniques
- Mathematics for DSA
- Other important DSA concepts

Again, this is **not a request to repeat everything**.

Only cover what is **new, missing, insufficiently covered, or previously covered only at a basic level**.

---

## 12. COMPLEXITY — KEEP IT CONCISE

For algorithms and data structures where complexity matters, include:

- Time Complexity
- Space Complexity

Keep it short.

Example:

```text
Binary Search
Time: O(log n)
Space: O(1)

```

For mathematical algorithms, include complexity when useful.

For example:

```text
Trial Division Prime Check
Time: O(√n)
Space: O(1)

```

Do not provide lengthy explanations of complexity unless required.

---

## 13. DO NOT INCLUDE THESE FOR NOW

For this revision, **DO NOT include**:

- Interview questions
- Interview preparation
- Practice questions
- Questions to test my revision
- Quizzes
- “Try this yourself” questions
- Practice problems
- In-depth explanations specifically for semester exams
- Separate exam-oriented theory sections
- “Most Important Topics for Semester Exams” sections
- Revision through questions
- Long theoretical discussions
- Unnecessarily lengthy prose
- Separate “Good/Standard Practices” sections
- Separate “Already sufficiently covered earlier” sections

I want **quick revision notes, not question-based revision**.

---

## 14. PROPER LOGICAL SEQUENCE

Follow a **PROPER LOGICAL SEQUENCE**, moving from prerequisites to more practically useful concepts.

Organize the revision naturally from:

**C++ foundations → required language features → STL → DSA → mathematical/coding techniques → more advanced DSA concepts**

However, use the previous conversation as the deciding factor for what actually needs to be covered.

Within each NEW major topic, generally follow this pattern:

1. Very brief introduction/theory
2. Basic syntax/structure
3. Declaration/initialization
4. Important operations
5. Practical code
6. Expected output inside code comments
7. Important coding patterns
8. Complexity where relevant
9. Move to the next subtopic

Do not unnecessarily repeat prerequisite concepts that were already covered.

---

## 15. BALANCE — COMPLETE BUT QUICK

Maintain this exact balance throughout the revision:

> **COMPLETE COVERAGE + QUICK REVISION + STRONG CODE FOCUS + MINIMUM REPETITION**

Do not make the revision unnecessarily long through explanations.

But also **DO NOT OMIT IMPORTANT CONCEPTS merely to make the revision shorter**.

If a concept is important, include it concisely.

If it is new, revise it.

If it was insufficiently covered, revise the missing parts.

If it was already properly covered, write:

`Topic Name (repeated)`

and move on.

Do not create a separate list or section of repeated/already-covered topics.

The final result should feel like **compact but complete C++ + DSA revision notes focused heavily on practical coding**, allowing me to quickly remember:

**WHAT to write → HOW to write it → HOW it works → WHAT output it produces → WHAT its complexity is**

while avoiding unnecessary repetition and lengthy theoretical explanations.

