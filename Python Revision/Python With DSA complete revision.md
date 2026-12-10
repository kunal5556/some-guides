# 1. Python Data Structures markdown

## Table of Contents

- [Python with Data Structures — QUICK, COMPLETE & SYSTEMATIC REVISION](#python-with-data-structures--quick-complete--systematic-revision)
- [PART A — PYTHON FUNDAMENTALS](#part-a--python-fundamentals)
  - [1. Python Program Structure](#1-python-program-structure)
- [2. Variables and Constants](#2-variables-and-constants)
  - [Variable](#variable)
  - [Constants](#constants)
- [3. Python Data Types](#3-python-data-types)
  - [Basic types](#basic-types)
  - [Collection types](#collection-types)
- [4. Type Conversion / Casting](#4-type-conversion--casting)
- [5. Input and Output](#5-input-and-output)
  - [`input()`](#input)
  - [`print()`](#print)
- [6. Operators](#6-operators)
  - [Arithmetic](#arithmetic)
  - [Comparison](#comparison)
  - [Logical](#logical)
  - [Assignment](#assignment)
  - [Membership](#membership)
  - [Identity](#identity)
  - [Empty values, floor division, and missing entries](#empty-values-floor-division-and-missing-entries)
- [7. Operator Precedence](#7-operator-precedence)
- [PART B — CONTROL FLOW](#part-b--control-flow)
- [8. Conditional Statements](#8-conditional-statements)
  - [`if`](#if)
  - [`if-else`](#if-else)
  - [`if-elif-else`](#if-elif-else)
  - [Nested condition](#nested-condition)
  - [Conditional expression](#conditional-expression)
- [9. Loops](#9-loops)
  - [`for`](#for)
  - [`range()`](#range)
  - [Loop through a collection](#loop-through-a-collection)
  - [`while`](#while)
- [10. `break`, `continue`, `pass`](#10-break-continue-pass)
  - [`break`](#break)
  - [`continue`](#continue)
  - [`pass`](#pass)
- [11. Loop `else`](#11-loop-else)
- [PART C — STRINGS](#part-c--strings)
- [12. Strings](#12-strings)
- [13. String Indexing and Slicing](#13-string-indexing-and-slicing)
- [14. Common String Methods](#14-common-string-methods)
- [15. String Checks](#15-string-checks)
- [16. String Formatting](#16-string-formatting)
  - [f-strings — preferred](#f-strings--preferred)
- [PART D — LIST](#part-d--list)
- [17. Lists](#17-lists)
- [18. List Access and Slicing](#18-list-access-and-slicing)
- [19. Adding Elements](#19-adding-elements)
  - [`append()`](#append)
  - [`extend()`](#extend)
  - [`insert()`](#insert)
- [20. Removing Elements](#20-removing-elements)
- [21. Searching and Counting](#21-searching-and-counting)
- [22. Sorting Lists](#22-sorting-lists)
  - [`sort()`](#sort)
  - [`sorted()`](#sorted)
- [23. List Operations](#23-list-operations)
- [24. List Traversal](#24-list-traversal)
- [25. List Comprehension](#25-list-comprehension)
- [26. Nested Lists / 2D Lists](#26-nested-lists--2d-lists)
- [PART E — TUPLE](#part-e--tuple)
- [27. Tuples](#27-tuples)
- [28. Tuple Unpacking](#28-tuple-unpacking)
- [29. Tuple Methods](#29-tuple-methods)
- [PART F — SET](#part-f--set)
- [30. Sets](#30-sets)
- [31. Set Operations](#31-set-operations)
- [32. Set Modification](#32-set-modification)
- [33. Set Membership](#33-set-membership)
- [PART G — DICTIONARY](#part-g--dictionary)
- [34. Dictionaries](#34-dictionaries)
- [35. Accessing Dictionary Values](#35-accessing-dictionary-values)
- [36. Add and Update](#36-add-and-update)
- [37. Remove Dictionary Items](#37-remove-dictionary-items)
- [38. Dictionary Traversal](#38-dictionary-traversal)
- [39. Dictionary Methods](#39-dictionary-methods)
- [40. Dictionary Comprehension](#40-dictionary-comprehension)
- [41. Frequency Counting](#41-frequency-counting)
- [PART H — BUILT-IN FUNCTIONS](#part-h--built-in-functions)
- [42. Common Built-ins](#42-common-built-ins)
- [43. `enumerate()`](#43-enumerate)
- [44. `zip()`](#44-zip)
- [45. `map()`](#45-map)
- [46. `filter()`](#46-filter)
- [47. `any()` and `all()`](#47-any-and-all)
- [PART I — FUNCTIONS](#part-i--functions)
- [48. Functions](#48-functions)
- [49. Parameters and Arguments](#49-parameters-and-arguments)
  - [Mutable defaults and shared references](#mutable-defaults-and-shared-references)
- [50. Keyword Arguments](#50-keyword-arguments)
- [51. Variable-Length Arguments](#51-variable-length-arguments)
  - [`*args`](#args)
  - [`**kwargs`](#kwargs)
- [52. Return Values](#52-return-values)
- [53. Scope](#53-scope)
- [54. Lambda Functions](#54-lambda-functions)
- [55. Recursion](#55-recursion)
- [PART J — MODULES](#part-j--modules)
- [56. Importing Modules](#56-importing-modules)
- [57. Useful `math` Functions](#57-useful-math-functions)
- [58. Useful `random`](#58-useful-random)
- [PART K — EXCEPTION HANDLING](#part-k--exception-handling)
- [59. `try-except`](#59-try-except)
- [60. `else` and `finally`](#60-else-and-finally)
- [61. Raising Exceptions](#61-raising-exceptions)
- [PART L — FILE HANDLING](#part-l--file-handling)
- [62. Reading a File](#62-reading-a-file)
- [63. Writing a File](#63-writing-a-file)
- [64. Reading Lines](#64-reading-lines)
- [PART M — OBJECT-ORIENTED PYTHON](#part-m--object-oriented-python)
- [65. Class and Object](#65-class-and-object)
- [66. `self` and `__init__`](#66-self-and-__init__)
- [67. Class Variable](#67-class-variable)
- [68. Inheritance](#68-inheritance)
- [69. Method Overriding](#69-method-overriding)
- [70. Encapsulation Convention](#70-encapsulation-convention)
- [PART N — PYTHON DATA STRUCTURE TOOLKIT](#part-n--python-data-structure-toolkit)
- [71. `Counter`](#71-counter)
- [72. `defaultdict`](#72-defaultdict)
- [73. `deque`](#73-deque)
- [74. Stack Using List](#74-stack-using-list)
- [75. Queue Using `deque`](#75-queue-using-deque)
- [PART O — LINKED LIST](#part-o--linked-list)
- [76. Singly Linked List](#76-singly-linked-list)
- [77. Creating a Linked List](#77-creating-a-linked-list)
- [78. Traversing Linked List](#78-traversing-linked-list)
- [79. Insert at Beginning](#79-insert-at-beginning)
- [80. Insert at End](#80-insert-at-end)
- [81. Search in Linked List](#81-search-in-linked-list)
- [82. Delete a Node](#82-delete-a-node)
- [83. Doubly Linked List](#83-doubly-linked-list)
- [84. Circular Linked List](#84-circular-linked-list)
- [PART P — STACK](#part-p--stack)
- [85. Stack Concepts](#85-stack-concepts)
- [86. Balanced Parentheses](#86-balanced-parentheses)
- [PART Q — QUEUE](#part-q--queue)
- [87. Queue](#87-queue)
- [88. Priority Queue](#88-priority-queue)
- [89. Max-Heap Pattern](#89-max-heap-pattern)
  - [Python version and heap tie handling](#python-version-and-heap-tie-handling)
- [PART R — HASH TABLE / HASHING](#part-r--hash-table--hashing)
- [90. Hashing](#90-hashing)
- [91. Two-Sum Pattern](#91-two-sum-pattern)
- [PART S — TREES](#part-s--trees)
- [92. Tree Basics](#92-tree-basics)
- [93. Binary Tree Node](#93-binary-tree-node)
- [94. Tree Traversals](#94-tree-traversals)
- [95. Inorder Traversal](#95-inorder-traversal)
- [96. Preorder Traversal](#96-preorder-traversal)
- [97. Postorder Traversal](#97-postorder-traversal)
- [98. Level-Order Traversal](#98-level-order-traversal)
- [PART T — BINARY SEARCH TREE](#part-t--binary-search-tree)
- [99. BST](#99-bst)
- [100. BST Insertion](#100-bst-insertion)
- [PART U — GRAPH](#part-u--graph)
- [101. Graph Basics](#101-graph-basics)
- [102. Adjacency List](#102-adjacency-list)
- [103. BFS](#103-bfs)
- [104. DFS](#104-dfs)
- [PART V — SEARCHING](#part-v--searching)
- [105. Linear Search](#105-linear-search)
- [106. Binary Search](#106-binary-search)
- [107. Python `bisect`](#107-python-bisect)
- [PART W — SORTING](#part-w--sorting)
- [108. Bubble Sort](#108-bubble-sort)
- [109. Selection Sort](#109-selection-sort)
- [110. Insertion Sort](#110-insertion-sort)
- [111. Python Built-in Sorting](#111-python-built-in-sorting)
- [PART X — IMPORTANT ALGORITHMIC PATTERNS](#part-x--important-algorithmic-patterns)
- [112. Two Pointers](#112-two-pointers)
- [113. Sliding Window](#113-sliding-window)
- [114. Prefix Sum](#114-prefix-sum)
- [115. Matrix Traversal](#115-matrix-traversal)
- [116. Transpose of Matrix](#116-transpose-of-matrix)
- [PART Y — HEAP / PRIORITY DATA STRUCTURE](#part-y--heap--priority-data-structure)
- [117. Heap Operations](#117-heap-operations)
- [118. K Largest Elements](#118-k-largest-elements)
- [PART Z — ADVANCED PYTHON DATA STRUCTURES](#part-z--advanced-python-data-structures)
- [119. `namedtuple`](#119-namedtuple)
- [120. `OrderedDict`](#120-ordereddict)
- [121. `defaultdict` for Graphs](#121-defaultdict-for-graphs)
- [PART AA — ITERATORS AND GENERATORS](#part-aa--iterators-and-generators)
- [122. Iterators](#122-iterators)
- [123. Generators](#123-generators)
- [124. Generator Expression](#124-generator-expression)
- [PART AB — DECORATORS](#part-ab--decorators)
- [125. Basic Decorator](#125-basic-decorator)
- [PART AC — ENUM AND DATACLASS](#part-ac--enum-and-dataclass)
- [126. Enum](#126-enum)
- [127. Dataclass](#127-dataclass)
- [PART AD — TYPE HINTS](#part-ad--type-hints)
- [128. Basic Type Hints](#128-basic-type-hints)
- [PART AE — IMPORTANT PYTHON CODING PATTERNS](#part-ae--important-python-coding-patterns)
- [129. Reverse a List/String](#129-reverse-a-liststring)
- [130. Remove Duplicates](#130-remove-duplicates)
- [131. Find Maximum/Minimum](#131-find-maximumminimum)
- [132. Count Frequencies](#132-count-frequencies)
- [133. Find Duplicate Elements](#133-find-duplicate-elements)
- [134. Check Palindrome](#134-check-palindrome)
- [135. Factorial](#135-factorial)
- [136. Fibonacci](#136-fibonacci)
- [137. Prime Check](#137-prime-check)
- [138. GCD and LCM](#138-gcd-and-lcm)
- [139. Character / Word Processing](#139-character--word-processing)
- [140. Sorting Dictionary by Value](#140-sorting-dictionary-by-value)
- [PART AF — ALGORITHM COMPLEXITY](#part-af--algorithm-complexity)
- [141. Big-O Quick Revision](#141-big-o-quick-revision)
- [142. Common Python Operation Complexity](#142-common-python-operation-complexity)
- [PART AG — DATA STRUCTURE COMPLEXITY QUICK SHEET](#part-ag--data-structure-complexity-quick-sheet)
- [PART AH — DATA STRUCTURE SELECTION](#part-ah--data-structure-selection)
- [143. Which Structure to Use?](#143-which-structure-to-use)
- [PART AI — COMPLETE PYTHON COLLECTION COMPARISON](#part-ai--complete-python-collection-comparison)
- [PART AJ — PRACTICAL INPUT PATTERNS](#part-aj--practical-input-patterns)
  - [144. One Integer](#144-one-integer)
  - [Multiple Integers](#multiple-integers)
  - [Integer List](#integer-list)
  - [String List](#string-list)
  - [Multiple Test Cases](#multiple-test-cases)
- [PART AK — PRACTICAL FILE / DATA PROCESSING](#part-ak--practical-file--data-processing)
- [145. CSV with Standard Library](#145-csv-with-standard-library)
- [PART AL — JSON](#part-al--json)
- [146. JSON Handling](#146-json-handling)
- [PART AM — MODULE STRUCTURE](#part-am--module-structure)
- [147. `__name__ == "__main__"`](#147-__name__--__main__)
- [PART AN — IMPORTANT BUILT-IN METHODS MASTER LIST](#part-an--important-built-in-methods-master-list)
  - [String](#string)
  - [List](#list)
  - [Set](#set)
  - [Dictionary](#dictionary)
- [PART AO — HIGH-VALUE `collections` MODULE](#part-ao--high-value-collections-module)
- [PART AP — HIGH-VALUE `heapq`](#part-ap--high-value-heapq)
- [PART AQ — HIGH-VALUE ALGORITHMIC TOOLKIT](#part-aq--high-value-algorithmic-toolkit)
- [FINAL RAPID-REVISION CHEAT SHEET](#final-rapid-revision-cheat-sheet)
  - [Python syntax](#python-syntax)
  - [Core collections](#core-collections)
  - [Most-used operations](#most-used-operations)
  - [Stack](#stack)
  - [Queue](#queue)
  - [Frequency](#frequency)
  - [Grouping](#grouping)
  - [Heap](#heap)
  - [Binary search](#binary-search)
  - [BFS](#bfs)
  - [DFS](#dfs)
  - [Linked List](#linked-list)
  - [Tree](#tree)
- [One-Page Mental Map](#one-page-mental-map)
- [Python + DSA — PART 2: NEW / UNDER-COVERED TOPICS](#python--dsa--part-2-new--under-covered-topics)
- [1. Previously Covered Topics](#1-previously-covered-topics)
- [PART A — BIT MANIPULATION](#part-a--bit-manipulation)
- [2. Bitwise Operators](#2-bitwise-operators)
- [3. XOR — Important Properties](#3-xor--important-properties)
- [4. Check Odd/Even Using Bits](#4-check-oddeven-using-bits)
- [5. Check / Set / Clear / Toggle a Bit](#5-check--set--clear--toggle-a-bit)
  - [Check bit](#check-bit)
  - [Set bit](#set-bit)
  - [Clear bit](#clear-bit)
  - [Toggle bit](#toggle-bit)
- [6. Power of Two](#6-power-of-two)
- [7. Remove Lowest Set Bit](#7-remove-lowest-set-bit)
- [8. Count Set Bits](#8-count-set-bits)
  - [Simple approach](#simple-approach)
  - [Efficient `n & (n-1)` approach](#efficient-n--n-1-approach)
- [9. Useful Integer Bit Methods](#9-useful-integer-bit-methods)
- [PART B — ADVANCED RECURSION](#part-b--advanced-recursion)
- [10. Recursion Patterns](#10-recursion-patterns)
- [11. Recursion with Return Value](#11-recursion-with-return-value)
- [PART C — BACKTRACKING](#part-c--backtracking)
- [12. Backtracking](#12-backtracking)
- [13. Generate All Subsets](#13-generate-all-subsets)
- [14. Generate Permutations](#14-generate-permutations)
- [15. Combination Pattern](#15-combination-pattern)
- [PART D — DYNAMIC PROGRAMMING](#part-d--dynamic-programming)
- [16. Dynamic Programming](#16-dynamic-programming)
- [17. Memoization](#17-memoization)
- [18. Manual Memoization](#18-manual-memoization)
- [19. Bottom-Up DP](#19-bottom-up-dp)
- [20. Space-Optimized DP](#20-space-optimized-dp)
- [21. Climbing Stairs](#21-climbing-stairs)
- [22. 0/1 Knapsack](#22-01-knapsack)
- [23. Coin Change](#23-coin-change)
- [24. Longest Common Subsequence](#24-longest-common-subsequence)
- [25. Longest Increasing Subsequence](#25-longest-increasing-subsequence)
- [PART E — GREEDY ALGORITHMS](#part-e--greedy-algorithms)
- [26. Greedy Technique](#26-greedy-technique)
- [27. Activity / Interval Selection](#27-activity--interval-selection)
- [PART F — ADVANCED TREES](#part-f--advanced-trees)
- [28. Binary Tree Height](#28-binary-tree-height)
- [29. Count Nodes](#29-count-nodes)
- [30. Sum of Nodes](#30-sum-of-nodes)
- [31. Search in Binary Tree](#31-search-in-binary-tree)
- [32. Lowest Common Ancestor in Binary Tree](#32-lowest-common-ancestor-in-binary-tree)
  - [Tree conventions and recursion boundaries](#tree-conventions-and-recursion-boundaries)
- [33. Diameter of Binary Tree](#33-diameter-of-binary-tree)
- [34. Balanced Binary Tree](#34-balanced-binary-tree)
- [35. BST Validation](#35-bst-validation)
- [36. BST Minimum / Maximum](#36-bst-minimum--maximum)
- [PART G — TRIE](#part-g--trie)
- [37. Trie](#37-trie)
- [38. Trie Implementation](#38-trie-implementation)
- [PART H — DISJOINT SET UNION](#part-h--disjoint-set-union)
- [39. DSU / Union-Find](#39-dsu--union-find)
- [40. DSU Implementation](#40-dsu-implementation)
- [41. DSU for Cycle Detection](#41-dsu-for-cycle-detection)
- [PART I — ADVANCED GRAPH ALGORITHMS](#part-i--advanced-graph-algorithms)
- [42. Connected Components](#42-connected-components)
- [43. Cycle Detection — Undirected Graph](#43-cycle-detection--undirected-graph)
- [44. Topological Sort](#44-topological-sort)
- [45. Kahn's Algorithm](#45-kahns-algorithm)
- [46. Dijkstra's Algorithm](#46-dijkstras-algorithm)
  - [Graph domains and result conventions](#graph-domains-and-result-conventions)
- [47. Bellman-Ford](#47-bellman-ford)
- [48. Floyd-Warshall](#48-floyd-warshall)
- [PART J — MINIMUM SPANNING TREE](#part-j--minimum-spanning-tree)
- [49. MST](#49-mst)
- [50. Kruskal's Algorithm](#50-kruskals-algorithm)
- [51. Prim's Algorithm](#51-prims-algorithm)
- [PART K — ADVANCED GRAPH REPRESENTATIONS](#part-k--advanced-graph-representations)
- [52. Adjacency Matrix](#52-adjacency-matrix)
- [53. Grid as a Graph](#53-grid-as-a-graph)
- [54. Number of Islands](#54-number-of-islands)
- [PART L — ADVANCED STACK PATTERNS](#part-l--advanced-stack-patterns)
- [55. Monotonic Stack](#55-monotonic-stack)
- [56. Next Greater Element](#56-next-greater-element)
- [57. Largest Rectangle in Histogram](#57-largest-rectangle-in-histogram)
- [PART M — ADVANCED QUEUE / DEQUE PATTERNS](#part-m--advanced-queue--deque-patterns)
- [58. Monotonic Deque](#58-monotonic-deque)
  - [Window sizes and algorithm preconditions](#window-sizes-and-algorithm-preconditions)
- [PART N — RANGE / INTERVAL PROBLEMS](#part-n--range--interval-problems)
- [59. Merge Intervals](#59-merge-intervals)
- [60. Interval Overlap](#60-interval-overlap)
- [PART O — PREFIX / HASHING ADVANCED PATTERNS](#part-o--prefix--hashing-advanced-patterns)
- [61. Prefix Sum + Hash Map](#61-prefix-sum--hash-map)
- [62. Longest Subarray with Sum K](#62-longest-subarray-with-sum-k)
- [PART P — ADVANCED BINARY SEARCH](#part-p--advanced-binary-search)
- [63. Binary Search on Answer](#63-binary-search-on-answer)
- [64. Lower Bound](#64-lower-bound)
- [65. Upper Bound](#65-upper-bound)
- [PART Q — PYTHON `itertools`](#part-q--python-itertools)
- [66. `itertools`](#66-itertools)
- [67. `product()`](#67-product)
- [68. `permutations()`](#68-permutations)
- [69. `combinations()`](#69-combinations)
- [70. `accumulate()`](#70-accumulate)
- [71. `groupby()`](#71-groupby)
- [PART R — `functools`](#part-r--functools)
- [72. `lru_cache`](#72-lru_cache)
- [73. `cache`](#73-cache)
- [74. `reduce()`](#74-reduce)
- [PART S — EXCEPTION HANDLING: MISSING DETAILS](#part-s--exception-handling-missing-details)
- [75. Multiple Exceptions](#75-multiple-exceptions)
- [76. Custom Exception](#76-custom-exception)
- [PART T — ADVANCED PYTHON COLLECTION TECHNIQUES](#part-t--advanced-python-collection-techniques)
- [77. Dictionary with `setdefault`](#77-dictionary-with-setdefault)
- [78. Sorting with Multiple Keys](#78-sorting-with-multiple-keys)
- [79. `operator.itemgetter`](#79-operatoritemgetter)
- [PART U — PYTHON EQUIVALENTS OF COMMON STL STRUCTURES](#part-u--python-equivalents-of-common-stl-structures)
- [80. C++ STL → Python Mapping](#80-c-stl--python-mapping)
- [81. Python Equivalent of `pair`](#81-python-equivalent-of-pair)
- [82. Python Equivalent of `vector<vector<int>>`](#82-python-equivalent-of-vectorvectorint)
- [83. Python Equivalent of `multiset`](#83-python-equivalent-of-multiset)
- [PART V — IMPORTANT MISSING DSA PATTERNS](#part-v--important-missing-dsa-patterns)
- [84. Fast Input](#84-fast-input)
- [85. Matrix Rotation — 90° Clockwise](#85-matrix-rotation--90-clockwise)
- [86. Difference Array](#86-difference-array)
- [87. GCD of a List](#87-gcd-of-a-list)
- [88. Sieve of Eratosthenes](#88-sieve-of-eratosthenes)
- [PART W — ADVANCED TREE STRUCTURES](#part-w--advanced-tree-structures)
- [89. AVL Tree — Concept](#89-avl-tree--concept)
  - [One concrete rotation](#one-concrete-rotation)
- [90. Segment Tree — Concept](#90-segment-tree--concept)
- [PART X — FENWICK TREE / BIT](#part-x--fenwick-tree--bit)
- [91. Fenwick Tree](#91-fenwick-tree)
  - [One-based indices and half-open ranges](#one-based-indices-and-half-open-ranges)
- [PART Y — SHORTEST PATH PATTERN SELECTION](#part-y--shortest-path-pattern-selection)
- [92. Which Shortest-Path Algorithm?](#92-which-shortest-path-algorithm)
- [PART Z — GRAPH ALGORITHM SELECTION](#part-z--graph-algorithm-selection)
- [93. Graph Problem → Technique](#93-graph-problem--technique)
- [PART AA — DP PATTERN SELECTION](#part-aa--dp-pattern-selection)
- [94. DP Thinking Shortcut](#94-dp-thinking-shortcut)
- [95. Common DP Categories](#95-common-dp-categories)
- [PART AB — BITMASK DP](#part-ab--bitmask-dp)
- [96. Bitmask for Subsets](#96-bitmask-for-subsets)
- [PART AC — COMMON COMPLEXITY MASTER SHEET](#part-ac--common-complexity-master-sheet)
- [97. Algorithms](#97-algorithms)
- [98. DSA Pattern Master Map](#98-dsa-pattern-master-map)
- [FINAL PYTHON + DSA RAPID MEMORY SHEET](#final-python--dsa-rapid-memory-sheet)
  - [Python → DSA toolkit](#python--dsa-toolkit)
  - [Bit tricks](#bit-tricks)
  - [Core DSA choices](#core-dsa-choices)
  - [Algorithm choices](#algorithm-choices)
- [Python + DSA — Quick Revision: New / Insufficiently Covered Material](#python--dsa--quick-revision-new--insufficiently-covered-material)
  - [1. Python Fundamentals / Core Collections](#1-python-fundamentals--core-collections)
- [2. Python Standard Library — DSA-Focused](#2-python-standard-library--dsa-focused)
  - [`Counter`](#counter)
  - [`defaultdict`](#defaultdict)
  - [`deque`](#deque)
  - [`heapq` — Priority Queue](#heapq--priority-queue)
  - [`bisect`](#bisect)
  - [`itertools`](#itertools)
  - [`functools`](#functools)
- [3. Maths / Number Theory for DSA](#3-maths--number-theory-for-dsa)
  - [Prime Number — Efficient Check](#prime-number--efficient-check)
  - [Sieve of Eratosthenes](#sieve-of-eratosthenes)
  - [GCD — Euclid's Algorithm](#gcd--euclids-algorithm)
  - [LCM](#lcm)
  - [Print All Divisors](#print-all-divisors)
  - [Prime Factorisation](#prime-factorisation)
  - [Prime Factors — Unique Only](#prime-factors--unique-only)
  - [Smallest Prime Factor — SPF](#smallest-prime-factor--spf)
  - [Armstrong Number](#armstrong-number)
  - [Modular Arithmetic](#modular-arithmetic)
  - [Fast / Binary Exponentiation](#fast--binary-exponentiation)
  - [Integer Square Root](#integer-square-root)
  - [Useful Maths Utilities](#useful-maths-utilities)
- [4. Bitwise Operators & Bit Manipulation](#4-bitwise-operators--bit-manipulation)
  - [Check Odd / Even](#check-odd--even)
  - [Check the k-th Bit](#check-the-k-th-bit)
  - [Set the k-th Bit](#set-the-k-th-bit)
  - [Clear the k-th Bit](#clear-the-k-th-bit)
  - [Toggle the k-th Bit](#toggle-the-k-th-bit)
  - [Check Power of 2](#check-power-of-2)
  - [Remove Lowest Set Bit](#remove-lowest-set-bit)
  - [Count Set Bits](#count-set-bits)
  - [XOR Properties](#xor-properties)
  - [Find Two Unique Numbers](#find-two-unique-numbers)
- [5. Common DSA Patterns](#5-common-dsa-patterns)
  - [Prefix Sum](#prefix-sum)
  - [Difference Array](#difference-array)
  - [Two Pointers](#two-pointers)
  - [Sliding Window](#sliding-window)
  - [Monotonic Stack](#monotonic-stack)
  - [Monotonic Deque — Sliding Window Maximum](#monotonic-deque--sliding-window-maximum)
- [6. Trees](#6-trees)
  - [Binary Tree](#binary-tree)
  - [Tree Traversals](#tree-traversals)
  - [Height of Binary Tree](#height-of-binary-tree)
  - [Diameter of Binary Tree](#diameter-of-binary-tree)
  - [Lowest Common Ancestor — Binary Tree](#lowest-common-ancestor--binary-tree)
- [7. Binary Search Tree — Advanced Operations](#7-binary-search-tree--advanced-operations)
  - [Insert](#insert-1)
  - [Validate BST](#validate-bst)
- [8. Trie](#8-trie)
- [9. Graphs](#9-graphs)
  - [Graph Representation — Adjacency List](#graph-representation--adjacency-list)
  - [BFS](#bfs-1)
  - [DFS — Iterative](#dfs--iterative)
  - [Connected Components](#connected-components)
  - [Cycle Detection — Undirected Graph](#cycle-detection--undirected-graph)
  - [Cycle Detection — Directed Graph](#cycle-detection--directed-graph)
- [10. Bipartite Graph](#10-bipartite-graph)
- [11. Topological Sort](#11-topological-sort)
  - [Kahn's Algorithm](#kahns-algorithm)
- [12. Shortest Paths](#12-shortest-paths)
  - [BFS Shortest Path — Unweighted Graph](#bfs-shortest-path--unweighted-graph)
  - [Dijkstra's Algorithm](#dijkstras-algorithm)
  - [Bellman-Ford](#bellman-ford)
  - [Floyd-Warshall](#floyd-warshall)
- [13. DSU / Union-Find](#13-dsu--union-find)
- [14. Minimum Spanning Tree](#14-minimum-spanning-tree)
  - [Kruskal's Algorithm](#kruskals-algorithm)
  - [Prim's Algorithm](#prims-algorithm)
- [15. Dynamic Programming](#15-dynamic-programming)
  - [Memoization](#memoization)
  - [Tabulation](#tabulation)
  - [Space Optimization](#space-optimization)
  - [0/1 Knapsack](#01-knapsack)
  - [Unbounded Knapsack / Coin Change](#unbounded-knapsack--coin-change)
  - [Longest Common Subsequence — LCS](#longest-common-subsequence--lcs)
  - [Longest Increasing Subsequence — O(n log n)](#longest-increasing-subsequence--on-log-n)
  - [House Robber DP](#house-robber-dp)
  - [DP State Checklist](#dp-state-checklist)
- [16. Backtracking](#16-backtracking)
  - [Generate Subsets](#generate-subsets)
  - [Generate Permutations](#generate-permutations)
- [17. Greedy Algorithms](#17-greedy-algorithms)
  - [Activity / Interval Selection](#activity--interval-selection)
  - [Merge Intervals](#merge-intervals)
- [18. Fenwick Tree / Binary Indexed Tree](#18-fenwick-tree--binary-indexed-tree)
- [19. Segment Tree](#19-segment-tree)
- [20. Python ↔ C++ STL Quick Mapping](#20-python--c-stl-quick-mapping)
- [21. High-Value Python DSA Syntax](#21-high-value-python-dsa-syntax)
- [22. Final Quick Mental Map](#22-final-quick-mental-map)
- [Original user requests](#original-user-requests)

---

Examples are independent unless an earlier fixture/import is referenced. The baseline is Python 3.10+; explicitly labeled Python 3.14 features need that newer version. Node.data and TreeNode.val belong to different examples, not interchangeable classes. Output set order is illustrative; filesystem/input examples require the named data.


<a id="python-with-data-structures--quick-complete--systematic-revision"></a>

# Python with Data Structures — QUICK, COMPLETE & SYSTEMATIC REVISION

This is a **code-focused revision**, so theory is intentionally kept short. The sequence moves from Python fundamentals → core programming → built-in collections → functions/modules → OOP → exception/file handling → algorithmic patterns → Data Structures → searching/sorting → complexity.

> **▶ How to read the output blocks:** every `▶ Console output` block was produced by actually running the snippet with **Python 3.14** (`python main.py`); snippets that only evaluate expressions are shown as an interactive-interpreter session (`▶ Python REPL`: lines starting with `>>>`/`...` are what you type, the other lines are what Python prints, including any keyboard input you type). When a fragment needs earlier variables, a tree/graph, a file, or keyboard input, the *Sample* line above the output states exactly what was supplied, and anything added only to display a result is named there too. Error examples show the traceback Python writes to the terminal (file paths shortened to `main.py`).

---

<a id="part-a--python-fundamentals"></a>

# PART A — PYTHON FUNDAMENTALS

<a id="1-python-program-structure"></a>

## 1. Python Program Structure

Python uses **indentation** to define blocks.

```python
# Single-line comment

x = 10

if x > 5:
    print("Greater")

# Output: Greater
```

**▶ Console output:**
```text
Greater
```

### Important points

- No `{}` required for blocks.
- Indentation is normally **4 spaces**.
- Python is dynamically typed.
- Statements usually do not require `;`.

---

<a id="2-variables-and-constants"></a>

# 2. Variables and Constants

<a id="variable"></a>

## Variable

```python
name = "Kunal"
age = 20
marks = 85.5

print(name, age, marks)

# Output: Kunal 20 85.5
```

**▶ Console output:**
```text
Kunal 20 85.5
```

A variable is created simply by assigning a value.

### Multiple assignment

```python
a, b, c = 10, 20, 30
print(a, b, c)

# Output: 10 20 30
```

**▶ Console output:**
```text
10 20 30
```

### Same value

```python
x = y = z = 100

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

*Sample:* `x, y, z` entered afterwards to display the values.

**▶ Python REPL:**
```text
>>> x = y = z = 100
>>> x, y, z
(100, 100, 100)
```

### Swapping

```python
a, b = 10, 20
a, b = b, a

print(a, b)

# Output: 20 10
```

**▶ Console output:**
```text
20 10
```

<a id="constants"></a>

## Constants

Python has no strict constant keyword.

Convention:

```python
PI = 3.14159
MAX_SIZE = 100

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

Uppercase names indicate values intended to remain constant.

---

<a id="3-python-data-types"></a>

# 3. Python Data Types

<a id="basic-types"></a>

## Basic types

| Type | Example |
|---|---|
| `int` | `10` |
| `float` | `10.5` |
| `complex` | `2 + 3j` |
| `bool` | `True` |
| `str` | `"Python"` |
| `NoneType` | `None` |

```python
x = 10
y = 3.14
z = 2 + 3j
flag = True
name = "Python"
value = None

print(type(x))
print(type(y))
print(type(z))
print(type(flag))
print(type(name))
print(type(value))

# Output:
# <class 'int'>
# <class 'float'>
# <class 'complex'>
# <class 'bool'>
# <class 'str'>
# <class 'NoneType'>
```

**▶ Console output:**
```text
<class 'int'>
<class 'float'>
<class 'complex'>
<class 'bool'>
<class 'str'>
<class 'NoneType'>
```

<a id="collection-types"></a>

## Collection types

- `list`
- `tuple`
- `set`
- `dict`

These are especially important for Data Structures.

---

<a id="4-type-conversion--casting"></a>

# 4. Type Conversion / Casting

```python
x = "100"

a = int(x)
b = float(x)
c = str(a)

print(a, b, c)

# Output: 100 100.0 100
```

**▶ Console output:**
```text
100 100.0 100
```

### Common conversions

```python
int(3.9)       # 3
float(10)      # 10.0
str(100)       # "100"
list("abc")    # ['a', 'b', 'c']
tuple([1, 2])  # (1, 2)
set([1, 1, 2]) # {1, 2}

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

**▶ Python REPL:**
```text
>>> int(3.9)       # 3
3
>>> float(10)      # 10.0
10.0
>>> str(100)       # "100"
'100'
>>> list("abc")    # ['a', 'b', 'c']
['a', 'b', 'c']
>>> tuple([1, 2])  # (1, 2)
(1, 2)
>>> set([1, 1, 2]) # {1, 2}
{1, 2}
```

### Boolean conversion

```python
print(bool(0))
print(bool(10))
print(bool(""))
print(bool("Python"))

# Output:
# False
# True
# False
# True
```

**▶ Console output:**
```text
False
True
False
True
```

---

<a id="5-input-and-output"></a>

# 5. Input and Output

<a id="input"></a>

## `input()`

`input()` always returns a **string**.

```python
name = input("Name: ")
age = int(input("Age: "))

print("Name:", name)
print("Age:", age)

# Result: Reads the specified input; conversion/unpacking requires valid values of the expected shape.
```

*Sample input:* `Kunal`, then `20` (typed at the prompts; the terminal shows what was typed).

**▶ Console output:**
```text
Name: Kunal
Age: 20
Name: Kunal
Age: 20
```

For multiple integers:

```python
a, b = map(int, input().split())
print(a + b)

# Input:
# 10 20
# Output: 30
```

*Sample input:* `10 20`

**▶ Console output:**
```text
10 20
30
```

For a list:

```python
nums = list(map(int, input().split()))
print(nums)

# Input:
# 10 20 30 40
# Output: [10, 20, 30, 40]
```

*Sample input:* `10 20 30 40`

**▶ Console output:**
```text
10 20 30 40
[10, 20, 30, 40]
```

<a id="print"></a>

## `print()`

```python
print("Hello")
print(10, 20, 30)
print("A", "B", sep="-")
print("Hello", end=" ")

# Output:
# Hello
# 10 20 30
# A-B
# Hello
```

**▶ Console output:**
```text
Hello
10 20 30
A-B
Hello 
```

---

<a id="6-operators"></a>

# 6. Operators

<a id="arithmetic"></a>

## Arithmetic

```python
a, b = 10, 3

print(a + b)   # 13
print(a - b)   # 7
print(a * b)   # 30
print(a / b)   # 3.3333333333333335
print(a // b)  # 3
print(a % b)   # 1
print(a ** b)  # 1000
```

**▶ Console output:**
```text
13
7
30
3.3333333333333335
3
1
1000
```

### Important

- `/` → true division
- `//` → floor division
- `%` → remainder
- `**` → exponentiation

---

<a id="comparison"></a>

## Comparison

```python
a, b = 10, 20

print(a == b)  # False
print(a != b)  # True
print(a > b)   # False
print(a < b)   # True
print(a >= b)  # False
print(a <= b)  # True
```

**▶ Console output:**
```text
False
True
False
True
False
True
```

---

<a id="logical"></a>

## Logical

```python
age = 20

print(age >= 18 and age <= 60)
print(age < 18 or age > 60)
print(not(age >= 18))

# Output:
# True
# False
# False
```

**▶ Console output:**
```text
True
False
False
```

---

<a id="assignment"></a>

## Assignment

```python
x = 10

x += 5
x -= 2
x *= 3
x //= 2
x %= 4

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

*Sample:* `x` entered afterwards to display the final value (10 → 15 → 13 → 39 → 19 → 3).

**▶ Python REPL:**
```text
>>> x = 10
>>> x += 5
>>> x -= 2
>>> x *= 3
>>> x //= 2
>>> x %= 4
>>> x
3
```

Also:

```python
x **= 2

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `x = 3` (the value `x` ends with in the previous example); `x` entered afterwards.

**▶ Python REPL:**
```text
>>> x **= 2
>>> x
9
```

---

<a id="membership"></a>

## Membership

```python
nums = [10, 20, 30]

print(20 in nums)
print(50 not in nums)

# Output:
# True
# True
```

**▶ Console output:**
```text
True
True
```

Used heavily with strings, lists, sets and dictionaries.

---

<a id="identity"></a>

## Identity

```python
a = [1, 2]
b = a

print(a is b)
print(a is not b)

# Output:
# True
# False
```

**▶ Console output:**
```text
True
False
```

- `==` → values equal?
- `is` → same object?

---



<a id="empty-values-floor-division-and-missing-entries"></a>

### Empty values, floor division, and missing entries

```python
print(-7 // 3, -7 % 3)
# Output: -3 2; Python floors division, unlike C++ integer truncation toward zero.
print(all([]), any([]), sum([]))
# Output: True False 0.
print(min([], default=None))
# Output: None; min([]) without a default raises ValueError.
try:
    [][0]
except IndexError:
    print("IndexError")
# Output: IndexError. An empty slice, such as [][0:1], returns [] instead.
```

**▶ Console output:**
```text
-3 2
True False 0
None
IndexError
```

Zero, False, empty containers, and None are all falsy but can mean different things; use is None when only absence should trigger a default. dict[key] raises KeyError if absent, while get returns its default without inserting. int("") raises ValueError. zip stops at the shortest iterable; use strict=True (Python 3.10+) when lengths must match. Sets have unspecified display/iteration order; dictionary insertion order is preserved.

<a id="7-operator-precedence"></a>

# 7. Operator Precedence

General order:

```text
()
**
+x, -x
*, /, //, %
+, -
comparisons
not
and
or
```

Use parentheses when clarity matters:

```python
result = (a + b) * c

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `a, b, c = 2, 3, 4`; `result` entered afterwards.

**▶ Python REPL:**
```text
>>> result = (a + b) * c
>>> result
20
```

---

<a id="part-b--control-flow"></a>

# PART B — CONTROL FLOW

<a id="8-conditional-statements"></a>

# 8. Conditional Statements

<a id="if"></a>

## `if`

```python
age = 20

if age >= 18:
    print("Adult")

# Output: Adult
```

**▶ Console output:**
```text
Adult
```

<a id="if-else"></a>

## `if-else`

```python
n = 7

if n % 2 == 0:
    print("Even")
else:
    print("Odd")

# Output: Odd
```

**▶ Console output:**
```text
Odd
```

<a id="if-elif-else"></a>

## `if-elif-else`

```python
marks = 82

if marks >= 90:
    grade = "A+"
elif marks >= 75:
    grade = "A"
elif marks >= 60:
    grade = "B"
else:
    grade = "C"

print(grade)

# Output: A
```

**▶ Console output:**
```text
A
```

<a id="nested-condition"></a>

## Nested condition

```python
n = 10

if n > 0:
    if n % 2 == 0:
        print("Positive Even")

# Output: Positive Even
```

**▶ Console output:**
```text
Positive Even
```

<a id="conditional-expression"></a>

## Conditional expression

```python
n = 10
result = "Even" if n % 2 == 0 else "Odd"

print(result)

# Output: Even
```

**▶ Console output:**
```text
Even
```

---

<a id="9-loops"></a>

# 9. Loops

<a id="for"></a>

## `for`

```python
for i in range(5):
    print(i, end=" ")

# Output: 0 1 2 3 4
```

**▶ Console output:**
```text
0 1 2 3 4 
```

<a id="range"></a>

## `range()`

```python
range(stop)
range(start, stop)
range(start, stop, step)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

```python
print(list(range(1, 6)))
print(list(range(10, 0, -2)))

# Output:
# [1, 2, 3, 4, 5]
# [10, 8, 6, 4, 2]
```

**▶ Console output:**
```text
[1, 2, 3, 4, 5]
[10, 8, 6, 4, 2]
```

`stop` is excluded.

---

<a id="loop-through-a-collection"></a>

## Loop through a collection

```python
nums = [10, 20, 30]

for x in nums:
    print(x, end=" ")

# Output: 10 20 30
```

**▶ Console output:**
```text
10 20 30 
```

---

<a id="while"></a>

## `while`

```python
i = 1

while i <= 5:
    print(i, end=" ")
    i += 1

# Output: 1 2 3 4 5
```

**▶ Console output:**
```text
1 2 3 4 5 
```

---

<a id="10-break-continue-pass"></a>

# 10. `break`, `continue`, `pass`

<a id="break"></a>

## `break`

Terminates the loop.

```python
for i in range(1, 10):
    if i == 5:
        break
    print(i, end=" ")

# Output: 1 2 3 4
```

**▶ Console output:**
```text
1 2 3 4 
```

<a id="continue"></a>

## `continue`

Skips current iteration.

```python
for i in range(1, 6):
    if i == 3:
        continue
    print(i, end=" ")

# Output: 1 2 4 5
```

**▶ Console output:**
```text
1 2 4 5 
```

<a id="pass"></a>

## `pass`

Placeholder that does nothing.

```python
if True:
    pass

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

---

<a id="11-loop-else"></a>

# 11. Loop `else`

Python supports `else` with loops.

```python
for i in range(3):
    print(i)
else:
    print("Completed")

# Output:
# 0
# 1
# 2
# Completed
```

**▶ Console output:**
```text
0
1
2
Completed
```

With `break`, loop `else` does not execute.

Useful for searching:

```python
nums = [2, 4, 6, 8]

for x in nums:
    if x == 5:
        print("Found")
        break
else:
    print("Not Found")

# Output: Not Found
```

**▶ Console output:**
```text
Not Found
```

---

<a id="part-c--strings"></a>

# PART C — STRINGS

<a id="12-strings"></a>

# 12. Strings

Strings are immutable sequences of characters.

```python
s = "Python"

print(s[0])
print(s[-1])
print(len(s))

# Output:
# P
# n
# 6
```

**▶ Console output:**
```text
P
n
6
```

---

<a id="13-string-indexing-and-slicing"></a>

# 13. String Indexing and Slicing

```python
s = "Python"

print(s[0:3])   # Pyt
print(s[2:])    # thon
print(s[:4])    # Pyth
print(s[::2])   # Pto
print(s[::-1])  # nohtyP

# Output:
# Pyt
# thon
# Pyth
# Pto
# nohtyP
```

**▶ Console output:**
```text
Pyt
thon
Pyth
Pto
nohtyP
```

General:

```python
s[start : stop : step]

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

---

<a id="14-common-string-methods"></a>

# 14. Common String Methods

```python
s = "  Hello Python  "

print(s.lower())      #   hello python
print(s.upper())      #   HELLO PYTHON
print(s.strip())      # Hello Python
print(s.replace("Python", "World"))

# Output:
#   hello python  
#   HELLO PYTHON  
# Hello Python
#   Hello World
```

**▶ Console output:**
```text
  hello python  
  HELLO PYTHON  
Hello Python
  Hello World  
```

### Important methods

```text
lower()
upper()
capitalize()
title()
strip()
lstrip()
rstrip()
replace()
split()
join()
find()
index()
count()
startswith()
endswith()
```

Example:

```python
s = "apple,banana,mango"

fruits = s.split(",")
print(fruits)

print("-".join(fruits))

# Output:
# ['apple', 'banana', 'mango']
# apple-banana-mango
```

**▶ Console output:**
```text
['apple', 'banana', 'mango']
apple-banana-mango
```

---

<a id="15-string-checks"></a>

# 15. String Checks

```python
s = "Python123"

print(s.isalpha())
print(s.isdigit())
print(s.isalnum())
print(s.startswith("Py"))
print(s.endswith("123"))

# Output:
# False
# False
# True
# True
# True
```

**▶ Console output:**
```text
False
False
True
True
True
```

---

<a id="16-string-formatting"></a>

# 16. String Formatting

<a id="f-strings--preferred"></a>

## f-strings — preferred

```python
name = "Kunal"
age = 20

print(f"{name} is {age} years old.")

# Output: Kunal is 20 years old.
```

**▶ Console output:**
```text
Kunal is 20 years old.
```

Formatting numbers:

```python
pi = 3.1415926

print(f"{pi:.2f}")

# Output: 3.14
```

**▶ Console output:**
```text
3.14
```

---

<a id="part-d--list"></a>

# PART D — LIST

<a id="17-lists"></a>

# 17. Lists

A `list` is an **ordered, mutable collection**.

```python
nums = [10, 20, 30]

print(nums)

# Output: [10, 20, 30]
```

**▶ Console output:**
```text
[10, 20, 30]
```

Lists can contain different types:

```python
data = [10, "Python", 3.14, True]

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

---

<a id="18-list-access-and-slicing"></a>

# 18. List Access and Slicing

```python
nums = [10, 20, 30, 40, 50]

print(nums[0])       # 10
print(nums[-1])      # 50
print(nums[1:4])     # [20, 30, 40]
print(nums[::-1])    # [50, 40, 30, 20, 10]
```

**▶ Console output:**
```text
10
50
[20, 30, 40]
[50, 40, 30, 20, 10]
```

---

<a id="19-adding-elements"></a>

# 19. Adding Elements

<a id="append"></a>

## `append()`

Adds one element at the end.

```python
nums = [1, 2]
nums.append(3)

print(nums)

# Output: [1, 2, 3]
```

**▶ Console output:**
```text
[1, 2, 3]
```

<a id="extend"></a>

## `extend()`

Adds multiple elements.

```python
nums = [1, 2]
nums.extend([3, 4])

print(nums)

# Output: [1, 2, 3, 4]
```

**▶ Console output:**
```text
[1, 2, 3, 4]
```

<a id="insert"></a>

## `insert()`

```python
nums = [1, 3]
nums.insert(1, 2)

print(nums)

# Output: [1, 2, 3]
```

**▶ Console output:**
```text
[1, 2, 3]
```

---

<a id="20-removing-elements"></a>

# 20. Removing Elements

```python
nums = [10, 20, 30, 20]

nums.remove(20)     # removes first matching value
print(nums)

x = nums.pop()      # removes last and returns it
print(x)

# Output:
# [10, 30, 20]
# 20
```

**▶ Console output:**
```text
[10, 30, 20]
20
```

Other forms:

```python
nums.pop(0)     # remove by index
del nums[1]     # delete element
nums.clear()    # remove everything

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `nums = [10, 20, 30, 40]`; `nums` entered at the end.

**▶ Python REPL:**
```text
>>> nums.pop(0)     # remove by index
10
>>> del nums[1]     # delete element
>>> nums.clear()    # remove everything
>>> nums
[]
```

---

<a id="21-searching-and-counting"></a>

# 21. Searching and Counting

```python
nums = [10, 20, 30, 20]

print(20 in nums)
print(nums.index(20))
print(nums.count(20))

# Output:
# True
# 1
# 2
```

**▶ Console output:**
```text
True
1
2
```

---

<a id="22-sorting-lists"></a>

# 22. Sorting Lists

<a id="sort"></a>

## `sort()`

Modifies the list.

```python
nums = [4, 1, 3, 2]

nums.sort()
print(nums)

nums.sort(reverse=True)
print(nums)

# Output:
# [1, 2, 3, 4]
# [4, 3, 2, 1]
```

**▶ Console output:**
```text
[1, 2, 3, 4]
[4, 3, 2, 1]
```

<a id="sorted"></a>

## `sorted()`

Returns a new list.

```python
nums = [4, 1, 3, 2]

result = sorted(nums)

print(result)
print(nums)

# Output:
# [1, 2, 3, 4]
# [4, 1, 3, 2]
```

**▶ Console output:**
```text
[1, 2, 3, 4]
[4, 1, 3, 2]
```

---

<a id="23-list-operations"></a>

# 23. List Operations

```python
a = [1, 2]
b = [3, 4]

print(a + b)
print(a * 2)

# Output:
# [1, 2, 3, 4]
# [1, 2, 1, 2]
```

**▶ Console output:**
```text
[1, 2, 3, 4]
[1, 2, 1, 2]
```

---

<a id="24-list-traversal"></a>

# 24. List Traversal

```python
nums = [10, 20, 30]

for x in nums:
    print(x, end=" ")

# Output: 10 20 30
```

**▶ Console output:**
```text
10 20 30 
```

With indexes:

```python
for i in range(len(nums)):
    print(i, nums[i])

# Output:
# 0 10
# 1 20
# 2 30
```

*Sample:* `nums = [10, 20, 30]` (from the previous example).

**▶ Console output:**
```text
0 10
1 20
2 30
```

Better:

```python
for i, x in enumerate(nums):
    print(i, x)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `nums = [10, 20, 30]` (from the earlier example).

**▶ Console output:**
```text
0 10
1 20
2 30
```

---

<a id="25-list-comprehension"></a>

# 25. List Comprehension

Compact way to create lists.

```python
squares = [x * x for x in range(1, 6)]

print(squares)

# Output: [1, 4, 9, 16, 25]
```

**▶ Console output:**
```text
[1, 4, 9, 16, 25]
```

With condition:

```python
even = [x for x in range(10) if x % 2 == 0]

print(even)

# Output: [0, 2, 4, 6, 8]
```

**▶ Console output:**
```text
[0, 2, 4, 6, 8]
```

Transformation + condition:

```python
result = [x * 2 for x in range(6) if x % 2 == 0]

print(result)

# Output: [0, 4, 8]
```

**▶ Console output:**
```text
[0, 4, 8]
```

---

<a id="26-nested-lists--2d-lists"></a>

# 26. Nested Lists / 2D Lists

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6]
]

print(matrix[0][1])

# Output: 2
```

**▶ Console output:**
```text
2
```

Traversal:

```python
for row in matrix:
    for x in row:
        print(x, end=" ")

# Output: 1 2 3 4 5 6
```

*Sample:* `matrix = [[1, 2, 3], [4, 5, 6]]` (from the example above).

**▶ Console output:**
```text
1 2 3 4 5 6 
```

### Important: avoid this for independent rows

```python
# Wrong for many matrix modifications:
matrix = [[0] * 3] * 3

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

Use:

```python
matrix = [[0 for _ in range(3)] for _ in range(3)]

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

---

<a id="part-e--tuple"></a>

# PART E — TUPLE

<a id="27-tuples"></a>

# 27. Tuples

A tuple is an **ordered, immutable collection**.

```python
point = (10, 20)

print(point[0])

# Output: 10
```

**▶ Console output:**
```text
10
```

Single-element tuple:

```python
x = (10,)

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

*Sample:* `type(x)` entered afterwards.

**▶ Python REPL:**
```text
>>> x = (10,)
>>> type(x)
<class 'tuple'>
```

Without comma:

```python
x = (10)    # int, not tuple

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

*Sample:* `type(x)` entered afterwards.

**▶ Python REPL:**
```text
>>> x = (10)    # int, not tuple
>>> type(x)
<class 'int'>
```

---

<a id="28-tuple-unpacking"></a>

# 28. Tuple Unpacking

```python
point = (10, 20)

x, y = point

print(x, y)

# Output: 10 20
```

**▶ Console output:**
```text
10 20
```

Useful with functions and algorithms.

```python
a, b = b, a

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `a, b = 10, 20`; `a, b` entered afterwards.

**▶ Python REPL:**
```text
>>> a, b = b, a
>>> a, b
(20, 10)
```

---

<a id="29-tuple-methods"></a>

# 29. Tuple Methods

Only two major methods:

```python
t = (1, 2, 2, 3)

print(t.count(2))
print(t.index(3))

# Output:
# 2
# 3
```

**▶ Console output:**
```text
2
3
```

---

<a id="part-f--set"></a>

# PART F — SET

<a id="30-sets"></a>

# 30. Sets

A set stores **unique elements** and is useful for fast membership testing.

```python
s = {10, 20, 30, 20}

print(s)

# Output: {10, 20, 30}
```

**▶ Console output:**
```text
{10, 20, 30}
```

Set order should not be relied upon.

Empty set:

```python
s = set()

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

*Sample:* `type(s)` entered afterwards.

**▶ Python REPL:**
```text
>>> s = set()
>>> type(s)
<class 'set'>
```

`{}` creates an empty dictionary.

---

<a id="31-set-operations"></a>

# 31. Set Operations

```python
a = {1, 2, 3}
b = {3, 4, 5}

print(a | b)  # union
print(a & b)  # intersection
print(a - b)  # difference
print(a ^ b)  # symmetric difference

# Output:
# {1, 2, 3, 4, 5}
# {3}
# {1, 2}
# {1, 2, 4, 5}
```

**▶ Console output:**
```text
{1, 2, 3, 4, 5}
{3}
{1, 2}
{1, 2, 4, 5}
```

Methods:

```python
a.union(b)
a.intersection(b)
a.difference(b)
a.symmetric_difference(b)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `a = {1, 2, 3}` and `b = {3, 4, 5}` (from the previous example).

**▶ Python REPL:**
```text
>>> a.union(b)
{1, 2, 3, 4, 5}
>>> a.intersection(b)
{3}
>>> a.difference(b)
{1, 2}
>>> a.symmetric_difference(b)
{1, 2, 4, 5}
```

---

<a id="32-set-modification"></a>

# 32. Set Modification

```python
s = {1, 2}

s.add(3)
s.update([4, 5])

print(s)

s.remove(2)
s.discard(100)   # safe if absent

print(s)

# Output:
# {1, 2, 3, 4, 5}
# {1, 3, 4, 5}
```

**▶ Console output:**
```text
{1, 2, 3, 4, 5}
{1, 3, 4, 5}
```

### `remove()` vs `discard()`

- `remove(x)` → raises error if absent.
- `discard(x)` → does nothing if absent.

---

<a id="33-set-membership"></a>

# 33. Set Membership

```python
nums = {10, 20, 30}

print(20 in nums)

# Output: True
```

**▶ Console output:**
```text
True
```

Sets are commonly used for:

- duplicate removal
- membership testing
- set operations

---

<a id="part-g--dictionary"></a>

# PART G — DICTIONARY

<a id="34-dictionaries"></a>

# 34. Dictionaries

A dictionary stores **key-value pairs**.

```python
student = {
    "name": "Kunal",
    "age": 20,
    "marks": 85
}

print(student["name"])

# Output: Kunal
```

**▶ Console output:**
```text
Kunal
```

Keys must be hashable, commonly strings, integers or tuples.

---

<a id="35-accessing-dictionary-values"></a>

# 35. Accessing Dictionary Values

```python
student = {"name": "Kunal", "age": 20}

print(student["name"])
print(student.get("marks"))
print(student.get("marks", 0))

# Output:
# Kunal
# None
# 0
```

**▶ Console output:**
```text
Kunal
None
0
```

`get()` avoids `KeyError` for missing keys.

---

<a id="36-add-and-update"></a>

# 36. Add and Update

```python
student = {"name": "Kunal"}

student["age"] = 20
student["name"] = "Rahul"

print(student)

# Output: {'name': 'Rahul', 'age': 20}
```

**▶ Console output:**
```text
{'name': 'Rahul', 'age': 20}
```

---

<a id="37-remove-dictionary-items"></a>

# 37. Remove Dictionary Items

```python
d = {"a": 1, "b": 2, "c": 3}

x = d.pop("b")
print(x)

del d["a"]

print(d)

# Output:
# 2
# {'c': 3}
```

**▶ Console output:**
```text
2
{'c': 3}
```

Other:

```python
d.clear()

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `d = {'c': 3}` (what the previous example left); `d` entered afterwards.

**▶ Python REPL:**
```text
>>> d.clear()
>>> d
{}
```

---

<a id="38-dictionary-traversal"></a>

# 38. Dictionary Traversal

```python
student = {"name": "Kunal", "age": 20}

for key in student:
    print(key)

# Output:
# name
# age
```

**▶ Console output:**
```text
name
age
```

Values:

```python
for value in student.values():
    print(value)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `student = {"name": "Kunal", "age": 20}` (from the previous example).

**▶ Console output:**
```text
Kunal
20
```

Key-value pairs:

```python
for key, value in student.items():
    print(key, value)

# Output:
# name Kunal
# age 20
```

*Sample:* `student = {"name": "Kunal", "age": 20}`.

**▶ Console output:**
```text
name Kunal
age 20
```

---

<a id="39-dictionary-methods"></a>

# 39. Dictionary Methods

Important:

```text
keys()
values()
items()
get()
update()
pop()
popitem()
setdefault()
clear()
```

Example:

```python
d = {"a": 1}

d.update({"b": 2})
d.setdefault("c", 3)

print(d)

# Output: {'a': 1, 'b': 2, 'c': 3}
```

**▶ Console output:**
```text
{'a': 1, 'b': 2, 'c': 3}
```

---

<a id="40-dictionary-comprehension"></a>

# 40. Dictionary Comprehension

```python
squares = {x: x * x for x in range(1, 5)}

print(squares)

# Output: {1: 1, 2: 4, 3: 9, 4: 16}
```

**▶ Console output:**
```text
{1: 1, 2: 4, 3: 9, 4: 16}
```

---

<a id="41-frequency-counting"></a>

# 41. Frequency Counting

One of the most useful Data Structure patterns.

```python
nums = [1, 2, 2, 3, 1, 2]

freq = {}

for x in nums:
    freq[x] = freq.get(x, 0) + 1

print(freq)

# Output: {1: 2, 2: 3, 3: 1}
```

**▶ Console output:**
```text
{1: 2, 2: 3, 3: 1}
```

Using `Counter` later makes this shorter.

---

<a id="part-h--built-in-functions"></a>

# PART H — BUILT-IN FUNCTIONS

<a id="42-common-built-ins"></a>

# 42. Common Built-ins

```python
nums = [10, 20, 30, 40]

print(len(nums))     # 4
print(sum(nums))     # 100
print(min(nums))     # 10
print(max(nums))     # 40
print(sorted(nums))  # [10, 20, 30, 40]
```

**▶ Console output:**
```text
4
100
10
40
[10, 20, 30, 40]
```

Other high-value built-ins:

```text
abs()
round()
pow()
type()
isinstance()
range()
enumerate()
zip()
map()
filter()
any()
all()
reversed()
```

---

<a id="43-enumerate"></a>

# 43. `enumerate()`

```python
names = ["A", "B", "C"]

for i, name in enumerate(names):
    print(i, name)

# Output:
# 0 A
# 1 B
# 2 C
```

**▶ Console output:**
```text
0 A
1 B
2 C
```

---

<a id="44-zip"></a>

# 44. `zip()`

Combines corresponding elements.

```python
names = ["A", "B", "C"]
marks = [80, 90, 85]

for name, mark in zip(names, marks):
    print(name, mark)

# Output:
# A 80
# B 90
# C 85
```

**▶ Console output:**
```text
A 80
B 90
C 85
```

Convert into dictionary:

```python
d = dict(zip(names, marks))
print(d)

# Output: {'A': 80, 'B': 90, 'C': 85}
```

*Sample:* `names = ["A", "B", "C"]`, `marks = [80, 90, 85]` (from the previous example).

**▶ Console output:**
```text
{'A': 80, 'B': 90, 'C': 85}
```

---

<a id="45-map"></a>

# 45. `map()`

Applies a function to every item.

```python
nums = list(map(int, ["10", "20", "30"]))

print(nums)

# Output: [10, 20, 30]
```

**▶ Console output:**
```text
[10, 20, 30]
```

Common input:

```python
nums = list(map(int, input().split()))

# Result: Reads the specified input; conversion/unpacking requires valid values of the expected shape.
```

*Sample input:* `1 2 3 4 5` (typed after pressing Enter); `nums` entered afterwards to show the list.

**▶ Python REPL:**
```text
>>> nums = list(map(int, input().split()))
1 2 3 4 5
>>> nums
[1, 2, 3, 4, 5]
```

---

<a id="46-filter"></a>

# 46. `filter()`

Keeps elements satisfying a condition.

```python
nums = [1, 2, 3, 4, 5]

even = list(filter(lambda x: x % 2 == 0, nums))

print(even)

# Output: [2, 4]
```

**▶ Console output:**
```text
[2, 4]
```

List comprehension is often clearer:

```python
even = [x for x in nums if x % 2 == 0]

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `nums = [1, 2, 3, 4, 5]` (from the previous example); `even` entered afterwards.

**▶ Python REPL:**
```text
>>> even = [x for x in nums if x % 2 == 0]
>>> even
[2, 4]
```

---

<a id="47-any-and-all"></a>

# 47. `any()` and `all()`

```python
nums = [2, 4, 6]

print(all(x % 2 == 0 for x in nums))
print(any(x > 5 for x in nums))

# Output:
# True
# True
```

**▶ Console output:**
```text
True
True
```

- `all()` → every condition true
- `any()` → at least one true

---

<a id="part-i--functions"></a>

# PART I — FUNCTIONS

<a id="48-functions"></a>

# 48. Functions

Functions group reusable code.

```python
def add(a, b):
    return a + b

result = add(10, 20)

print(result)

# Output: 30
```

**▶ Console output:**
```text
30
```

---

<a id="49-parameters-and-arguments"></a>

# 49. Parameters and Arguments

```python
def greet(name):
    print("Hello", name)

greet("Kunal")

# Output: Hello Kunal
```

**▶ Console output:**
```text
Hello Kunal
```

### Default argument

```python
def greet(name="User"):
    print("Hello", name)

greet()
greet("Kunal")

# Output:
# Hello User
# Hello Kunal
```

**▶ Console output:**
```text
Hello User
Hello Kunal
```

---



<a id="mutable-defaults-and-shared-references"></a>

### Mutable defaults and shared references

```python
def append_value(value, items=None):
    if items is None:
        items = []
    items.append(value)
    return items

print(append_value(1), append_value(2))
# Output: [1] [2]; each omitted argument gets a fresh list.
rows = [[0] * 2] * 2
rows[0][0] = 9
print(rows)
# Output: [[9, 0], [9, 0]]; both rows refer to the same inner list.
```

**▶ Console output:**
```text
[1] [2]
[[9, 0], [9, 0]]
```

Default expressions are evaluated when the function is defined. A mutable default can intentionally share a cache, but accidental sharing is common. A shallow copy duplicates only the outer container; use independent row construction or deepcopy when nested independence is needed. Use == for value equality and is for identity/None, not numeric or string-value tests. [Python defaults](https://docs.python.org/3.12/tutorial/controlflow.html#default-argument-values).

<a id="50-keyword-arguments"></a>

# 50. Keyword Arguments

```python
def student(name, age):
    print(name, age)

student(age=20, name="Kunal")

# Output: Kunal 20
```

**▶ Console output:**
```text
Kunal 20
```

---

<a id="51-variable-length-arguments"></a>

# 51. Variable-Length Arguments

<a id="args"></a>

## `*args`

```python
def total(*nums):
    return sum(nums)

print(total(10, 20, 30))

# Output: 60
```

**▶ Console output:**
```text
60
```

<a id="kwargs"></a>

## `**kwargs`

```python
def show(**data):
    print(data)

show(name="Kunal", age=20)

# Output: {'name': 'Kunal', 'age': 20}
```

**▶ Console output:**
```text
{'name': 'Kunal', 'age': 20}
```

---

<a id="52-return-values"></a>

# 52. Return Values

A function can return multiple values.

```python
def calculate(a, b):
    return a + b, a - b

x, y = calculate(10, 3)

print(x, y)

# Output: 13 7
```

**▶ Console output:**
```text
13 7
```

Python actually returns them as a tuple.

---

<a id="53-scope"></a>

# 53. Scope

```python
x = 10

def test():
    x = 20
    print(x)

test()
print(x)

# Output:
# 20
# 10
```

**▶ Console output:**
```text
20
10
```

- Local variable → inside function
- Global variable → outside functions

Avoid unnecessary global state.

---

<a id="54-lambda-functions"></a>

# 54. Lambda Functions

Small anonymous function.

```python
square = lambda x: x * x

print(square(5))

# Output: 25
```

**▶ Console output:**
```text
25
```

Useful with sorting:

```python
students = [("A", 80), ("B", 95), ("C", 70)]

students.sort(key=lambda x: x[1])

print(students)

# Output: [('C', 70), ('A', 80), ('B', 95)]
```

**▶ Console output:**
```text
[('C', 70), ('A', 80), ('B', 95)]
```

---

<a id="55-recursion"></a>

# 55. Recursion

A function calling itself.

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))

# Output: 120
```

**▶ Console output:**
```text
120
```

Every recursion should have a **base case**.

---

<a id="part-j--modules"></a>

# PART J — MODULES

<a id="56-importing-modules"></a>

# 56. Importing Modules

```python
import math

print(math.sqrt(25))
print(math.factorial(5))

# Output:
# 5.0
# 120
```

**▶ Console output:**
```text
5.0
120
```

Specific import:

```python
from math import sqrt

print(sqrt(16))

# Output: 4.0
```

**▶ Console output:**
```text
4.0
```

Alias:

```python
import math as m

# Result: Imports the named APIs; no console output.
```

---

<a id="57-useful-math-functions"></a>

# 57. Useful `math` Functions

```python
import math

print(math.ceil(3.2))   # 4
print(math.floor(3.8))  # 3
print(math.sqrt(25))    # 5.0
print(math.gcd(12, 18)) # 6
print(math.pi)          # 3.141592653589793
```

**▶ Console output:**
```text
4
3
5.0
6
3.141592653589793
```

---

<a id="58-useful-random"></a>

# 58. Useful `random`

```python
import random

print(random.randint(1, 10))

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

**▶ Console output:**
```text
4
```

(Random: any integer from 1 to 10 can appear; this run printed 4.)

The result is random, so no fixed output.

---

<a id="part-k--exception-handling"></a>

# PART K — EXCEPTION HANDLING

<a id="59-try-except"></a>

# 59. `try-except`

Handles runtime errors.

```python
try:
    x = int("abc")
except ValueError:
    print("Invalid number")

# Output: Invalid number
```

**▶ Console output:**
```text
Invalid number
```

---

<a id="60-else-and-finally"></a>

# 60. `else` and `finally`

```python
try:
    x = 10 / 2
except ZeroDivisionError:
    print("Error")
else:
    print(x)
finally:
    print("Done")

# Output:
# 5.0
# Done
```

**▶ Console output:**
```text
5.0
Done
```

- `try` → risky code
- `except` → handles exception
- `else` → executes if no exception
- `finally` → executes regardless

---

<a id="61-raising-exceptions"></a>

# 61. Raising Exceptions

```python
def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b

print(divide(10, 2))

# Output: 5.0
```

**▶ Console output:**
```text
5.0
```

---

<a id="part-l--file-handling"></a>

# PART L — FILE HANDLING

<a id="62-reading-a-file"></a>

# 62. Reading a File

Preferred approach:

```python
with open("data.txt", "r") as file:
    content = file.read()

print(content)

# Result: Uses the named file and mode; reads depend on its contents, and write mode creates/truncates it.
```

*Sample:* `data.txt` contains two lines: `Hello Python` and `Welcome to file handling`.

**▶ Console output:**
```text
Hello Python
Welcome to file handling
```

`with` automatically closes the file.

---

<a id="63-writing-a-file"></a>

# 63. Writing a File

```python
with open("data.txt", "w") as file:
    file.write("Hello Python")

# Result: Uses the named file and mode; reads depend on its contents, and write mode creates/truncates it.
```

**▶ `data.txt` after running (nothing is printed to the console):**
```text
Hello Python
```

Modes:

```text
r  → read
w  → write/overwrite
a  → append
x  → create
b  → binary
```

---

<a id="64-reading-lines"></a>

# 64. Reading Lines

```python
with open("data.txt", "r") as file:
    lines = file.readlines()

for line in lines:
    print(line.strip())

# Result: Uses the named file and mode; reads depend on its contents, and write mode creates/truncates it.
```

*Sample:* the same two-line `data.txt`.

**▶ Console output:**
```text
Hello Python
Welcome to file handling
```

Efficient:

```python
with open("data.txt") as file:
    for line in file:
        print(line.strip())

# Result: Uses the named file and mode; reads depend on its contents, and write mode creates/truncates it.
```

*Sample:* the same two-line `data.txt`.

**▶ Console output:**
```text
Hello Python
Welcome to file handling
```

---

<a id="part-m--object-oriented-python"></a>

# PART M — OBJECT-ORIENTED PYTHON

<a id="65-class-and-object"></a>

# 65. Class and Object

A class defines the structure/behavior; an object is an instance.

```python
class Student:
    def __init__(self, name, marks):
        self.name = name
        self.marks = marks

    def display(self):
        print(self.name, self.marks)

s = Student("Kunal", 85)
s.display()

# Output: Kunal 85
```

**▶ Console output:**
```text
Kunal 85
```

---

<a id="66-self-and-__init__"></a>

# 66. `self` and `__init__`

```python
class Student:
    def __init__(self, name):
        self.name = name

# Result: Defines Student; definitions alone do not print a result.
```

- `self` refers to the current object.
- `__init__()` initializes object attributes.

---

<a id="67-class-variable"></a>

# 67. Class Variable

```python
class Student:
    college = "ABC College"

    def __init__(self, name):
        self.name = name

s = Student("Kunal")

print(s.name)
print(s.college)

# Output:
# Kunal
# ABC College
```

**▶ Console output:**
```text
Kunal
ABC College
```

---

<a id="68-inheritance"></a>

# 68. Inheritance

```python
class Animal:
    def speak(self):
        print("Animal sound")

class Dog(Animal):
    def bark(self):
        print("Bark")

d = Dog()
d.speak()
d.bark()

# Output:
# Animal sound
# Bark
```

**▶ Console output:**
```text
Animal sound
Bark
```

---

<a id="69-method-overriding"></a>

# 69. Method Overriding

```python
class Animal:
    def speak(self):
        print("Animal")

class Dog(Animal):
    def speak(self):
        print("Bark")

Dog().speak()

# Output: Bark
```

**▶ Console output:**
```text
Bark
```

---

<a id="70-encapsulation-convention"></a>

# 70. Encapsulation Convention

Python uses naming conventions rather than strict access modifiers.

```python
class Student:
    def __init__(self):
        self.name = "Kunal"      # public
        self._marks = 90         # protected convention
        self.__id = 101          # name-mangled

# Result: Defines Student; definitions alone do not print a result.
```

---

<a id="part-n--python-data-structure-toolkit"></a>

# PART N — PYTHON DATA STRUCTURE TOOLKIT

For Data Structures, Python's standard library is extremely useful.

Important modules:

```python
from collections import deque, Counter, defaultdict
import heapq

# Result: Imports the named APIs; no console output.
```

---

<a id="71-counter"></a>

# 71. `Counter`

Best for frequency counting.

```python
from collections import Counter

nums = [1, 2, 2, 3, 1, 2]

freq = Counter(nums)

print(freq)
print(freq[2])
print(freq.most_common(2))

# Output:
# Counter({2: 3, 1: 2, 3: 1})
# 3
# [(2, 3), (1, 2)]
```

**▶ Console output:**
```text
Counter({2: 3, 1: 2, 3: 1})
3
[(2, 3), (1, 2)]
```

String frequency:

```python
print(Counter("banana"))

# Output: Counter({'a': 3, 'n': 2, 'b': 1})
```

*Sample:* `from collections import Counter` (imported in the example above).

**▶ Console output:**
```text
Counter({'a': 3, 'n': 2, 'b': 1})
```

---

<a id="72-defaultdict"></a>

# 72. `defaultdict`

Automatically creates a default value.

```python
from collections import defaultdict

d = defaultdict(list)

d["fruit"].append("apple")
d["fruit"].append("mango")
d["color"].append("red")

print(dict(d))

# Output: {'fruit': ['apple', 'mango'], 'color': ['red']}
```

**▶ Console output:**
```text
{'fruit': ['apple', 'mango'], 'color': ['red']}
```

Very useful for grouping and adjacency lists.

---

<a id="73-deque"></a>

# 73. `deque`

Double-ended queue.

```python
from collections import deque

q = deque([1, 2, 3])

q.append(4)
q.appendleft(0)

print(q)

q.pop()
q.popleft()

print(q)

# Output:
# deque([0, 1, 2, 3, 4])
# deque([1, 2, 3])
```

**▶ Console output:**
```text
deque([0, 1, 2, 3, 4])
deque([1, 2, 3])
```

`deque` is preferred over `list` for efficient insertion/removal from both ends.

---

<a id="74-stack-using-list"></a>

# 74. Stack Using List

A stack follows **LIFO** — Last In, First Out.

```python
stack = []

stack.append(10)
stack.append(20)
stack.append(30)

print(stack.pop())
print(stack)

# Output:
# 30
# [10, 20]
```

**▶ Console output:**
```text
30
[10, 20]
```

Useful operations:

```python
append()  # push
pop()     # pop
stack[-1] # peek

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

---

<a id="75-queue-using-deque"></a>

# 75. Queue Using `deque`

A queue follows **FIFO** — First In, First Out.

```python
from collections import deque

q = deque()

q.append(10)
q.append(20)
q.append(30)

print(q.popleft())
print(q)

# Output:
# 10
# deque([20, 30])
```

**▶ Console output:**
```text
10
deque([20, 30])
```

Avoid:

```python
list.pop(0)

# Expected error: TypeError: descriptor 'pop' for 'list' objects doesn't apply to a 'int' object
```

**▶ Console output:**
```text
Traceback (most recent call last):
  File "main.py", line 1, in <module>
    list.pop(0)
    ~~~~~~~~^^^
TypeError: descriptor 'pop' for 'list' objects doesn't apply to a 'int' object
```

(Run literally, `list.pop(0)` calls the method on the `list` type itself rather than on a list object, hence this error.)

for large queues because shifting elements is inefficient.

---

<a id="part-o--linked-list"></a>

# PART O — LINKED LIST

<a id="76-singly-linked-list"></a>

# 76. Singly Linked List

A linked list consists of nodes where each node stores:

```text
data + next
```

Python has no built-in linked-list class, so implement it when needed.

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

# Result: Defines Node; definitions alone do not print a result.
```

---

<a id="77-creating-a-linked-list"></a>

# 77. Creating a Linked List

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

head = Node(10)
head.next = Node(20)
head.next.next = Node(30)

print(head.data)
print(head.next.data)

# Output:
# 10
# 20
```

**▶ Console output:**
```text
10
20
```

Structure:

```text
10 → 20 → 30 → None
```

---

<a id="78-traversing-linked-list"></a>

# 78. Traversing Linked List

```python
current = head

while current:
    print(current.data, end=" ")
    current = current.next

# Output: 10 20 30
```

*Sample:* the list `10 → 20 → 30` built in the linked-list example above.

**▶ Console output:**
```text
10 20 30 
```

---

<a id="79-insert-at-beginning"></a>

# 79. Insert at Beginning

```python
def insert_beginning(head, data):
    new_node = Node(data)
    new_node.next = head
    return new_node

head = insert_beginning(head, 5)

# List: 5 → 10 → 20 → 30

# Result: Defines insert_beginning and calls it, so head now points to the new node 5 in front of the existing list; this block itself prints nothing.
```

*Sample:* the list `10 → 20 → 30` built in the linked-list example above; the traversal loop from the previous example was added afterwards to print the list.

**▶ Console output:**
```text
5 10 20 30 
```

---

<a id="80-insert-at-end"></a>

# 80. Insert at End

```python
def insert_end(head, data):
    new_node = Node(data)

    if head is None:
        return new_node

    current = head
    while current.next:
        current = current.next

    current.next = new_node
    return head

# Result: Defines insert_end; definitions alone do not print a result.
```

*Sample:* the list `10 → 20 → 30` built in the linked-list example above; `head = insert_end(head, 40)` and the traversal loop added.

**▶ Console output:**
```text
10 20 30 40 
```

---

<a id="81-search-in-linked-list"></a>

# 81. Search in Linked List

```python
def search(head, key):
    current = head

    while current:
        if current.data == key:
            return True
        current = current.next

    return False

print(search(head, 20))

# Output: True
```

*Sample:* the list `10 → 20 → 30` built in the linked-list example above.

**▶ Console output:**
```text
True
```

---

<a id="82-delete-a-node"></a>

# 82. Delete a Node

Delete first occurrence:

```python
def delete(head, key):
    if head is None:
        return None

    if head.data == key:
        return head.next

    current = head

    while current.next:
        if current.next.data == key:
            current.next = current.next.next
            break
        current = current.next

    return head

# Result: Defines delete; definitions alone do not print a result.
```

*Sample:* the list `10 → 20 → 30` built in the linked-list example above; `head = delete(head, 20)` and the traversal loop added.

**▶ Console output:**
```text
10 30 
```

---

<a id="83-doubly-linked-list"></a>

# 83. Doubly Linked List

Each node contains:

```text
prev ← data → next
```

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.prev = None
        self.next = None

# Result: Defines Node; definitions alone do not print a result.
```

Advantage: traversal in both directions.

---

<a id="84-circular-linked-list"></a>

# 84. Circular Linked List

Last node points back to the first node.

```text
10 → 20 → 30
↑         ↓
└─────────┘
```

Important distinction:

```text
Singly:
last.next = None

Circular:
last.next = head
```

---

<a id="part-p--stack"></a>

# PART P — STACK

<a id="85-stack-concepts"></a>

# 85. Stack Concepts

**LIFO:** Last In, First Out.

Operations:

```text
push
pop
peek/top
is_empty
```

Python implementation:

```python
stack = []

stack.append(10)  # push
stack.append(20)

print(stack[-1])  # peek
print(stack.pop()) # pop

# Output:
# 20
# 20
```

**▶ Console output:**
```text
20
20
```

Applications:

- function calls
- recursion
- undo operations
- expression evaluation
- parentheses matching
- DFS

---

<a id="86-balanced-parentheses"></a>

# 86. Balanced Parentheses

Classic stack pattern:

```python
def balanced(s):
    stack = []
    pairs = {')': '(', ']': '[', '}': '{'}

    for ch in s:
        if ch in "([{":
            stack.append(ch)
        elif ch in pairs:
            if not stack or stack.pop() != pairs[ch]:
                return False

    return not stack

print(balanced("({[]})"))
print(balanced("([)]"))

# Output:
# True
# False
```

**▶ Console output:**
```text
True
False
```

---

<a id="part-q--queue"></a>

# PART Q — QUEUE

<a id="87-queue"></a>

# 87. Queue

**FIFO:** First In, First Out.

```text
Front → [10, 20, 30] ← Rear
```

Using `deque`:

```python
from collections import deque

q = deque([10, 20, 30])

q.append(40)
print(q.popleft())

# Output: 10
```

**▶ Console output:**
```text
10
```

Applications:

- scheduling
- buffering
- BFS
- task processing

---

<a id="88-priority-queue"></a>

# 88. Priority Queue

A priority queue removes the smallest/highest-priority element first.

Python uses a **min-heap** with `heapq`.

```python
import heapq

heap = []

heapq.heappush(heap, 30)
heapq.heappush(heap, 10)
heapq.heappush(heap, 20)

print(heapq.heappop(heap))

# Output: 10
```

**▶ Console output:**
```text
10
```

---

<a id="89-max-heap-pattern"></a>

# 89. Max-Heap Pattern

Python's `heapq` is a min-heap.

Use negative values for a max-heap:

```python
import heapq

heap = []

for x in [10, 30, 20]:
    heapq.heappush(heap, -x)

print(-heapq.heappop(heap))

# Output: 30
```

**▶ Console output:**
```text
30
```

---



<a id="python-version-and-heap-tie-handling"></a>

### Python version and heap tie handling

The negative-number technique remains portable. Python 3.14 additionally supplies public max-heap APIs; on older versions, the following imports are unavailable.

```python
# Python 3.14+
from heapq import heapify_max, heappop_max
values = [3, 9, 4]
heapify_max(values)
print(heappop_max(values))
# Output: 9. The remaining heap is not promised to be fully sorted.
```

**▶ Console output:**
```text
9
```

For heap tuples, tied priorities compare the next field. Store (priority, sequence_number, task) when task objects are not orderable. heappop([]) raises IndexError. Hash keys/cache arguments must be hashable; a tuple containing a list is still unhashable. bisect locates a position in O(log n), but inserting into a list costs O(n). [Heap reference](https://docs.python.org/3.14/library/heapq.html).

<a id="part-r--hash-table--hashing"></a>

# PART R — HASH TABLE / HASHING

<a id="90-hashing"></a>

# 90. Hashing

Python's:

- `dict`
- `set`

are hash-table-based structures.

Typical average complexity:

```text
search → O(1)
insert → O(1)
delete → O(1)
```

Example:

```python
seen = set()

for x in [10, 20, 10]:
    if x in seen:
        print("Duplicate:", x)
    seen.add(x)

# Output: Duplicate: 10
```

**▶ Console output:**
```text
Duplicate: 10
```

---

<a id="91-two-sum-pattern"></a>

# 91. Two-Sum Pattern

Use a dictionary/set instead of nested loops.

```python
nums = [2, 7, 11, 15]
target = 9

seen = set()

for x in nums:
    if target - x in seen:
        print("Pair:", target - x, x)
        break
    seen.add(x)

# Output: Pair: 2 7
```

**▶ Console output:**
```text
Pair: 2 7
```

Average complexity: **O(n)**.

---

<a id="part-s--trees"></a>

# PART S — TREES

<a id="92-tree-basics"></a>

# 92. Tree Basics

A tree is a hierarchical Data Structure.

Important terms:

```text
Root       → top node
Parent     → node having child
Child      → node below parent
Leaf       → node with no children
Edge       → connection
Height     → longest downward path
Depth      → distance from root
Subtree    → tree rooted at a node
```

Binary tree:

```text
        10
       /  \
      5    15
     / \
    2   7
```

Each node has at most two children.

---

<a id="93-binary-tree-node"></a>

# 93. Binary Tree Node

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None

# Result: Defines Node; definitions alone do not print a result.
```

Create:

```python
root = Node(10)
root.left = Node(5)
root.right = Node(15)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

---

<a id="94-tree-traversals"></a>

# 94. Tree Traversals

Three fundamental DFS traversals:

### Inorder

```text
Left → Root → Right
```

### Preorder

```text
Root → Left → Right
```

### Postorder

```text
Left → Right → Root
```

---

<a id="95-inorder-traversal"></a>

# 95. Inorder Traversal

```python
def inorder(root):
    if root:
        inorder(root.left)
        print(root.data, end=" ")
        inorder(root.right)

# Result: Defines inorder; definitions alone do not print a result.
```

*Sample:* the tree from above (`10` with children `5` and `15`); `inorder(root)` called.

**▶ Console output:**
```text
5 10 15 
```

For:

```text
    10
   /  \
  5    15
```

Output:

```text
5 10 15
```

---

<a id="96-preorder-traversal"></a>

# 96. Preorder Traversal

```python
def preorder(root):
    if root:
        print(root.data, end=" ")
        preorder(root.left)
        preorder(root.right)

# Result: Defines preorder; definitions alone do not print a result.
```

*Sample:* the same tree; `preorder(root)` called.

**▶ Console output:**
```text
10 5 15 
```

Output:

```text
10 5 15
```

---

<a id="97-postorder-traversal"></a>

# 97. Postorder Traversal

```python
def postorder(root):
    if root:
        postorder(root.left)
        postorder(root.right)
        print(root.data, end=" ")

# Result: Defines postorder; definitions alone do not print a result.
```

*Sample:* the same tree; `postorder(root)` called.

**▶ Console output:**
```text
5 15 10 
```

Output:

```text
5 15 10
```

---

<a id="98-level-order-traversal"></a>

# 98. Level-Order Traversal

Uses a queue.

```python
from collections import deque

def level_order(root):
    if not root:
        return

    q = deque([root])

    while q:
        node = q.popleft()
        print(node.data, end=" ")

        if node.left:
            q.append(node.left)

        if node.right:
            q.append(node.right)

# Result: Defines level_order; definitions alone do not print a result.
```

*Sample:* the same tree; `level_order(root)` called.

**▶ Console output:**
```text
10 5 15 
```

This is essentially **BFS on a tree**.

---

<a id="part-t--binary-search-tree"></a>

# PART T — BINARY SEARCH TREE

<a id="99-bst"></a>

# 99. BST

Binary Search Tree property:

```text
left subtree < root < right subtree
```

Example:

```text
       8
      / \
     3   10
    / \    \
   1   6    14
```

Search:

```python
def search(root, key):
    if root is None or root.data == key:
        return root

    if key < root.data:
        return search(root.left, key)

    return search(root.right, key)

# Result: Defines search; definitions alone do not print a result.
```

*Sample:* the same tree; `print(search(root, 15).data)` and `print(search(root, 7))` added.

**▶ Console output:**
```text
15
None
```

---

<a id="100-bst-insertion"></a>

# 100. BST Insertion

```python
def insert(root, key):
    if root is None:
        return Node(key)

    if key < root.data:
        root.left = insert(root.left, key)
    elif key > root.data:
        root.right = insert(root.right, key)

    return root

# Result: Defines insert; definitions alone do not print a result.
```

*Sample:* the same tree; `root = insert(root, 12)`, then `inorder(root)` (defined above).

**▶ Console output:**
```text
5 10 12 15 
```

For a valid BST, **inorder traversal produces sorted order**.

---

<a id="part-u--graph"></a>

# PART U — GRAPH

<a id="101-graph-basics"></a>

# 101. Graph Basics

A graph consists of:

```text
Vertices / Nodes
Edges / Connections
```

Types:

- directed
- undirected
- weighted
- unweighted
- cyclic
- acyclic

---

<a id="102-adjacency-list"></a>

# 102. Adjacency List

Most common practical representation.

```python
graph = {
    0: [1, 2],
    1: [0, 3],
    2: [0],
    3: [1]
}

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

For weighted graphs:

```python
graph = {
    0: [(1, 5), (2, 3)],
    1: [(0, 5)]
}

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

---

<a id="103-bfs"></a>

# 103. BFS

Breadth-First Search uses a queue.

```python
from collections import deque

def bfs(graph, start):
    visited = {start}
    q = deque([start])

    while q:
        node = q.popleft()
        print(node, end=" ")

        for nei in graph[node]:
            if nei not in visited:
                visited.add(nei)
                q.append(nei)

graph = {
    0: [1, 2],
    1: [0, 3],
    2: [0],
    3: [1]
}

bfs(graph, 0)

# Output: 0 1 2 3
```

**▶ Console output:**
```text
0 1 2 3 
```

---

<a id="104-dfs"></a>

# 104. DFS

Depth-First Search can use recursion or a stack.

### Recursive DFS

```python
def dfs(graph, node, visited):
    visited.add(node)
    print(node, end=" ")

    for nei in graph[node]:
        if nei not in visited:
            dfs(graph, nei, visited)

visited = set()
dfs(graph, 0, visited)

# Output: 0 1 3 2
```

*Sample:* `graph = {0: [1, 2], 1: [0, 3], 2: [0], 3: [1]}` (the graph from the BFS example).

**▶ Console output:**
```text
0 1 3 2 
```

### Iterative DFS

```python
stack = [0]
visited = set()

while stack:
    node = stack.pop()

    if node in visited:
        continue

    visited.add(node)
    print(node, end=" ")

    for nei in reversed(graph[node]):
        if nei not in visited:
            stack.append(nei)

# Output: 0 1 3 2
```

*Sample:* `graph = {0: [1, 2], 1: [0, 3], 2: [0], 3: [1]}` (the graph from the BFS example).

**▶ Console output:**
```text
0 1 3 2 
```

---

<a id="part-v--searching"></a>

# PART V — SEARCHING

<a id="105-linear-search"></a>

# 105. Linear Search

Checks elements one by one.

```python
def linear_search(nums, target):
    for i, x in enumerate(nums):
        if x == target:
            return i
    return -1

print(linear_search([10, 20, 30, 40], 30))

# Output: 2
```

**▶ Console output:**
```text
2
```

Complexity:

```text
Time: O(n)
Space: O(1)
```

Works on unsorted data.

---

<a id="106-binary-search"></a>

# 106. Binary Search

Requires **sorted data**.

```python
def binary_search(nums, target):
    low, high = 0, len(nums) - 1

    while low <= high:
        mid = (low + high) // 2

        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            low = mid + 1
        else:
            high = mid - 1

    return -1

nums = [10, 20, 30, 40, 50]

print(binary_search(nums, 40))

# Output: 3
```

**▶ Console output:**
```text
3
```

Complexity:

```text
Time: O(log n)
Space: O(1)
```

---

<a id="107-python-bisect"></a>

# 107. Python `bisect`

Useful for binary-search-based insertion/search.

```python
import bisect

nums = [10, 20, 30, 40]

print(bisect.bisect_left(nums, 30))
print(bisect.bisect_right(nums, 30))

# Output:
# 2
# 3
```

**▶ Console output:**
```text
2
3
```

Insert while maintaining sorted order:

```python
bisect.insort(nums, 25)

print(nums)

# Output: [10, 20, 25, 30, 40]
```

*Sample:* `import bisect` and `nums = [10, 20, 30, 40]` (from the previous example).

**▶ Console output:**
```text
[10, 20, 25, 30, 40]
```

---

<a id="part-w--sorting"></a>

# PART W — SORTING

<a id="108-bubble-sort"></a>

# 108. Bubble Sort

Repeatedly swaps adjacent elements.

```python
def bubble_sort(a):
    n = len(a)

    for i in range(n):
        swapped = False

        for j in range(n - i - 1):
            if a[j] > a[j + 1]:
                a[j], a[j + 1] = a[j + 1], a[j]
                swapped = True

        if not swapped:
            break

nums = [5, 2, 4, 1, 3]
bubble_sort(nums)

print(nums)

# Output: [1, 2, 3, 4, 5]
```

**▶ Console output:**
```text
[1, 2, 3, 4, 5]
```

Average/worst: `O(n²)`.

---

<a id="109-selection-sort"></a>

# 109. Selection Sort

Select minimum and place it at the correct position.

```python
def selection_sort(a):
    n = len(a)

    for i in range(n):
        min_idx = i

        for j in range(i + 1, n):
            if a[j] < a[min_idx]:
                min_idx = j

        a[i], a[min_idx] = a[min_idx], a[i]

nums = [5, 2, 4, 1]
selection_sort(nums)

print(nums)

# Output: [1, 2, 4, 5]
```

**▶ Console output:**
```text
[1, 2, 4, 5]
```

Time: `O(n²)`.

---

<a id="110-insertion-sort"></a>

# 110. Insertion Sort

Builds a sorted portion one element at a time.

```python
def insertion_sort(a):
    for i in range(1, len(a)):
        key = a[i]
        j = i - 1

        while j >= 0 and a[j] > key:
            a[j + 1] = a[j]
            j -= 1

        a[j + 1] = key

nums = [5, 2, 4, 1]
insertion_sort(nums)

print(nums)

# Output: [1, 2, 4, 5]
```

**▶ Console output:**
```text
[1, 2, 4, 5]
```

Worst: `O(n²)`.

---

<a id="111-python-built-in-sorting"></a>

# 111. Python Built-in Sorting

In real Python programming, prefer:

```python
nums = [5, 2, 4, 1]

print(sorted(nums))

# Output: [1, 2, 4, 5]
```

**▶ Console output:**
```text
[1, 2, 4, 5]
```

Or:

```python
nums.sort()

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `nums = [5, 2, 4, 1]` (from the previous example); `nums` entered afterwards.

**▶ Python REPL:**
```text
>>> nums.sort()
>>> nums
[1, 2, 4, 5]
```

Reverse:

```python
nums.sort(reverse=True)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `nums = [5, 2, 4, 1]`; `nums` entered afterwards.

**▶ Python REPL:**
```text
>>> nums.sort(reverse=True)
>>> nums
[5, 4, 2, 1]
```

Custom key:

```python
words = ["apple", "kiwi", "banana"]

words.sort(key=len)

print(words)

# Output: ['kiwi', 'apple', 'banana']
```

**▶ Console output:**
```text
['kiwi', 'apple', 'banana']
```

---

<a id="part-x--important-algorithmic-patterns"></a>

# PART X — IMPORTANT ALGORITHMIC PATTERNS

<a id="112-two-pointers"></a>

# 112. Two Pointers

Usually used on sorted arrays/strings.

```python
nums = [1, 2, 3, 4, 6]
target = 7

left, right = 0, len(nums) - 1

while left < right:
    total = nums[left] + nums[right]

    if total == target:
        print(nums[left], nums[right])
        break
    elif total < target:
        left += 1
    else:
        right -= 1

# Output: 1 6
```

**▶ Console output:**
```text
1 6
```

---

<a id="113-sliding-window"></a>

# 113. Sliding Window

Useful for contiguous subarrays/substrings.

Example: maximum sum of `k` consecutive elements.

```python
nums = [2, 1, 5, 1, 3, 2]
k = 3

window = sum(nums[:k])
best = window

for i in range(k, len(nums)):
    window += nums[i] - nums[i - k]
    best = max(best, window)

print(best)

# Output: 9
```

**▶ Console output:**
```text
9
```

Instead of recalculating every window, update it incrementally.

---

<a id="114-prefix-sum"></a>

# 114. Prefix Sum

Useful for fast range-sum queries.

```python
nums = [2, 4, 1, 5, 3]

prefix = [0]

for x in nums:
    prefix.append(prefix[-1] + x)

print(prefix)

# Sum from index 1 to 3:
print(prefix[4] - prefix[1])

# Output:
# [0, 2, 6, 7, 12, 15]
# 10
```

**▶ Console output:**
```text
[0, 2, 6, 7, 12, 15]
10
```

Formula:

```text
sum(l...r) = prefix[r + 1] - prefix[l]
```

---

<a id="115-matrix-traversal"></a>

# 115. Matrix Traversal

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

rows = len(matrix)
cols = len(matrix[0])

for i in range(rows):
    for j in range(cols):
        print(matrix[i][j], end=" ")

# Output: 1 2 3 4 5 6 7 8 9
```

**▶ Console output:**
```text
1 2 3 4 5 6 7 8 9 
```

---

<a id="116-transpose-of-matrix"></a>

# 116. Transpose of Matrix

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6]
]

transpose = [list(row) for row in zip(*matrix)]

print(transpose)

# Output: [[1, 4], [2, 5], [3, 6]]
```

**▶ Console output:**
```text
[[1, 4], [2, 5], [3, 6]]
```

---

<a id="part-y--heap--priority-data-structure"></a>

# PART Y — HEAP / PRIORITY DATA STRUCTURE

<a id="117-heap-operations"></a>

# 117. Heap Operations

```python
import heapq

nums = [5, 1, 4, 2, 3]

heapq.heapify(nums)

print(heapq.heappop(nums))
print(heapq.heappop(nums))

# Output:
# 1
# 2
```

**▶ Console output:**
```text
1
2
```

Important operations:

```text
heapify()      → O(n)
heappush()     → O(log n)
heappop()      → O(log n)
```

---

<a id="118-k-largest-elements"></a>

# 118. K Largest Elements

```python
import heapq

nums = [10, 4, 7, 20, 15, 3]

print(heapq.nlargest(3, nums))

# Output: [20, 15, 10]
```

**▶ Console output:**
```text
[20, 15, 10]
```

Similarly:

```python
heapq.nsmallest(3, nums)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `import heapq` and `nums = [10, 4, 7, 20, 15, 3]` (from the previous example).

**▶ Python REPL:**
```text
>>> heapq.nsmallest(3, nums)
[3, 4, 7]
```

---

<a id="part-z--advanced-python-data-structures"></a>

# PART Z — ADVANCED PYTHON DATA STRUCTURES

<a id="119-namedtuple"></a>

# 119. `namedtuple`

Provides tuple-like objects with named fields.

```python
from collections import namedtuple

Student = namedtuple("Student", ["name", "marks"])

s = Student("Kunal", 85)

print(s.name, s.marks)

# Output: Kunal 85
```

**▶ Console output:**
```text
Kunal 85
```

---

<a id="120-ordereddict"></a>

# 120. `OrderedDict`

Modern Python dictionaries preserve insertion order, so ordinary `dict` is generally sufficient.

```python
d = {"a": 1, "b": 2}

print(list(d))

# Output: ['a', 'b']
```

**▶ Console output:**
```text
['a', 'b']
```

---

<a id="121-defaultdict-for-graphs"></a>

# 121. `defaultdict` for Graphs

A particularly useful graph representation:

```python
from collections import defaultdict

graph = defaultdict(list)

edges = [(0, 1), (0, 2), (1, 3)]

for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)

print(dict(graph))

# Output: {0: [1, 2], 1: [0, 3], 2: [0], 3: [1]}
```

**▶ Console output:**
```text
{0: [1, 2], 1: [0, 3], 2: [0], 3: [1]}
```

---

<a id="part-aa--iterators-and-generators"></a>

# PART AA — ITERATORS AND GENERATORS

<a id="122-iterators"></a>

# 122. Iterators

An iterator provides elements one at a time.

```python
nums = iter([10, 20, 30])

print(next(nums))
print(next(nums))

# Output:
# 10
# 20
```

**▶ Console output:**
```text
10
20
```

---

<a id="123-generators"></a>

# 123. Generators

Generators produce values lazily using `yield`.

```python
def numbers():
    for i in range(1, 4):
        yield i

for x in numbers():
    print(x, end=" ")

# Output: 1 2 3
```

**▶ Console output:**
```text
1 2 3 
```

Useful when handling large data without storing everything in memory.

---

<a id="124-generator-expression"></a>

# 124. Generator Expression

```python
squares = (x * x for x in range(5))

print(next(squares))
print(next(squares))

# Output:
# 0
# 1
```

**▶ Console output:**
```text
0
1
```

Difference:

```text
list comprehension → creates list immediately
generator expression → produces values lazily
```

---

<a id="part-ab--decorators"></a>

# PART AB — DECORATORS

<a id="125-basic-decorator"></a>

# 125. Basic Decorator

A decorator modifies/wraps a function.

```python
def logger(func):
    def wrapper():
        print("Before")
        func()
        print("After")
    return wrapper

@logger
def greet():
    print("Hello")

greet()

# Output:
# Before
# Hello
# After
```

**▶ Console output:**
```text
Before
Hello
After
```

Know the `@decorator` syntax for practical Python.

---

<a id="part-ac--enum-and-dataclass"></a>

# PART AC — ENUM AND DATACLASS

<a id="126-enum"></a>

# 126. Enum

Useful for fixed named values.

```python
from enum import Enum

class Status(Enum):
    PENDING = 1
    DONE = 2

print(Status.DONE.value)

# Output: 2
```

**▶ Console output:**
```text
2
```

---

<a id="127-dataclass"></a>

# 127. Dataclass

Convenient for data-holding objects.

```python
from dataclasses import dataclass

@dataclass
class Student:
    name: str
    marks: int

s = Student("Kunal", 85)

print(s)

# Output: Student(name='Kunal', marks=85)
```

**▶ Console output:**
```text
Student(name='Kunal', marks=85)
```

---

<a id="part-ad--type-hints"></a>

# PART AD — TYPE HINTS

<a id="128-basic-type-hints"></a>

# 128. Basic Type Hints

```python
def add(a: int, b: int) -> int:
    return a + b

print(add(10, 20))

# Output: 30
```

**▶ Console output:**
```text
30
```

Lists:

```python
def total(nums: list[int]) -> int:
    return sum(nums)

# Result: Defines total; definitions alone do not print a result.
```

*Sample:* `print(total([1, 2, 3]))` added.

**▶ Console output:**
```text
6
```

Type hints improve readability and tooling but do not enforce types by themselves.

---

<a id="part-ae--important-python-coding-patterns"></a>

# PART AE — IMPORTANT PYTHON CODING PATTERNS

<a id="129-reverse-a-liststring"></a>

# 129. Reverse a List/String

```python
nums = [1, 2, 3]
s = "Python"

print(nums[::-1])
print(s[::-1])

# Output:
# [3, 2, 1]
# nohtyP
```

**▶ Console output:**
```text
[3, 2, 1]
nohtyP
```

---

<a id="130-remove-duplicates"></a>

# 130. Remove Duplicates

Preserve order:

```python
nums = [3, 1, 3, 2, 1]

result = list(dict.fromkeys(nums))

print(result)

# Output: [3, 1, 2]
```

**▶ Console output:**
```text
[3, 1, 2]
```

If order does not matter:

```python
result = list(set(nums))

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `nums = [3, 1, 3, 2, 1]` (from the previous example); `result` entered afterwards.

**▶ Python REPL:**
```text
>>> result = list(set(nums))
>>> result
[1, 2, 3]
```

(Set order is not guaranteed — small integers often happen to come out sorted in CPython, as here.)

---

<a id="131-find-maximumminimum"></a>

# 131. Find Maximum/Minimum

```python
nums = [10, 4, 25, 7]

print(max(nums))
print(min(nums))

# Output:
# 25
# 4
```

**▶ Console output:**
```text
25
4
```

With custom objects/data:

```python
students = [("A", 80), ("B", 95), ("C", 70)]

best = max(students, key=lambda x: x[1])

print(best)

# Output: ('B', 95)
```

**▶ Console output:**
```text
('B', 95)
```

---

<a id="132-count-frequencies"></a>

# 132. Count Frequencies

```python
from collections import Counter

s = "programming"

print(Counter(s))

# Output: Counter({'r': 2, 'g': 2, 'm': 2, 'p': 1, 'o': 1, 'a': 1, 'i': 1, 'n': 1})
```

**▶ Console output:**
```text
Counter({'r': 2, 'g': 2, 'm': 2, 'p': 1, 'o': 1, 'a': 1, 'i': 1, 'n': 1})
```

---

<a id="133-find-duplicate-elements"></a>

# 133. Find Duplicate Elements

```python
nums = [1, 2, 3, 2, 4, 1]

seen = set()
duplicates = set()

for x in nums:
    if x in seen:
        duplicates.add(x)
    else:
        seen.add(x)

print(duplicates)

# Output: {1, 2}
```

**▶ Console output:**
```text
{1, 2}
```

---

<a id="134-check-palindrome"></a>

# 134. Check Palindrome

```python
s = "madam"

print(s == s[::-1])

# Output: True
```

**▶ Console output:**
```text
True
```

---

<a id="135-factorial"></a>

# 135. Factorial

```python
def factorial(n):
    result = 1

    for i in range(2, n + 1):
        result *= i

    return result

print(factorial(5))

# Output: 120
```

**▶ Console output:**
```text
120
```

---

<a id="136-fibonacci"></a>

# 136. Fibonacci

Iterative version:

```python
a, b = 0, 1

for _ in range(7):
    print(a, end=" ")
    a, b = b, a + b

# Output: 0 1 1 2 3 5 8
```

**▶ Console output:**
```text
0 1 1 2 3 5 8 
```

---

<a id="137-prime-check"></a>

# 137. Prime Check

```python
import math

def is_prime(n):
    if n < 2:
        return False

    for i in range(2, math.isqrt(n) + 1):
        if n % i == 0:
            return False

    return True

print(is_prime(17))

# Output: True
```

**▶ Console output:**
```text
True
```

---

<a id="138-gcd-and-lcm"></a>

# 138. GCD and LCM

```python
import math

a, b = 12, 18

gcd = math.gcd(a, b)
lcm = abs(a * b) // gcd

print(gcd, lcm)

# Output: 6 36
```

**▶ Console output:**
```text
6 36
```

---

<a id="139-character--word-processing"></a>

# 139. Character / Word Processing

```python
text = "python data structures"

words = text.split()

print(len(words))
print(max(words, key=len))

# Output:
# 3
# structures
```

**▶ Console output:**
```text
3
structures
```

---

<a id="140-sorting-dictionary-by-value"></a>

# 140. Sorting Dictionary by Value

```python
d = {"A": 80, "B": 95, "C": 70}

result = sorted(d.items(), key=lambda x: x[1])

print(result)

# Output: [('C', 70), ('A', 80), ('B', 95)]
```

**▶ Console output:**
```text
[('C', 70), ('A', 80), ('B', 95)]
```

Descending:

```python
sorted(d.items(), key=lambda x: x[1], reverse=True)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `d = {"A": 80, "B": 95, "C": 70}` (from the previous example).

**▶ Python REPL:**
```text
>>> sorted(d.items(), key=lambda x: x[1], reverse=True)
[('B', 95), ('A', 80), ('C', 70)]
```

---

<a id="part-af--algorithm-complexity"></a>

# PART AF — ALGORITHM COMPLEXITY

<a id="141-big-o-quick-revision"></a>

# 141. Big-O Quick Revision

Big-O describes how running time/space grows with input size.

Common complexities:

| Complexity | Typical example |
|---|---|
| `O(1)` | list index access |
| `O(log n)` | binary search |
| `O(n)` | linear search |
| `O(n log n)` | efficient comparison sorting |
| `O(n²)` | nested loops / bubble sort |
| `O(2ⁿ)` | many brute-force recursive algorithms |
| `O(n!)` | permutations brute force |

---

<a id="142-common-python-operation-complexity"></a>

# 142. Common Python Operation Complexity

| Operation | Typical complexity |
|---|---:|
| `list[i]` | O(1) |
| `list.append()` | O(1) amortized |
| `list.pop()` | O(1) |
| `list.insert(0,x)` | O(n) |
| `list.pop(0)` | O(n) |
| `x in list` | O(n) |
| `x in set` | O(1) average |
| `dict[key]` | O(1) average |
| `set.add()` | O(1) average |
| `deque.append()` | O(1) |
| `deque.popleft()` | O(1) |
| binary search | O(log n) |
| sorting | O(n log n) |

---

<a id="part-ag--data-structure-complexity-quick-sheet"></a>

# PART AG — DATA STRUCTURE COMPLEXITY QUICK SHEET

| Data Structure | Access | Search | Insert | Delete |
|---|---:|---:|---:|---:|
| Array/List | O(1) | O(n) | O(n)* | O(n)* |
| Linked List | O(n) | O(n) | O(1)** | O(1)** |
| Stack | O(n) | O(n) | O(1) | O(1) |
| Queue | O(n) | O(n) | O(1) | O(1) |
| Hash Table | — | O(1) avg | O(1) avg | O(1) avg |
| BST | O(h) | O(h) | O(h) | O(h) |
| Heap | — | O(n) | O(log n) | O(log n) |

`*` depends on position.  
`**` when the relevant node/reference is already available.

For a balanced BST:

```text
h ≈ log n
```

For a badly skewed BST:

```text
h ≈ n
```

---

<a id="part-ah--data-structure-selection"></a>

# PART AH — DATA STRUCTURE SELECTION

<a id="143-which-structure-to-use"></a>

# 143. Which Structure to Use?

### Need indexed/random access

```python
list

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

### Need unique elements / fast membership

```python
set

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

### Need key → value mapping

```python
dict

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

### Need immutable sequence

```python
tuple

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

### Need stack

```python
list

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

### Need queue

```python
deque

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

### Need priority queue

```python
heapq

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

### Need frequency counting

```python
Counter

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

### Need grouping/default collections

```python
defaultdict

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

### Need hierarchical data

```text
Tree
```

### Need relationships/networks

```text
Graph
```

---

<a id="part-ai--complete-python-collection-comparison"></a>

# PART AI — COMPLETE PYTHON COLLECTION COMPARISON

| Structure | Ordered | Mutable | Duplicates | Main Use |
|---|---|---|---|---|
| `list` | Yes | Yes | Yes | General sequence |
| `tuple` | Yes | No | Yes | Fixed data |
| `set` | No* | Yes | No | Unique/membership |
| `dict` | Insertion order | Yes | Keys unique | Key-value data |
| `str` | Yes | No | Yes | Text |

\* Do not depend on set ordering.

---

<a id="part-aj--practical-input-patterns"></a>

# PART AJ — PRACTICAL INPUT PATTERNS

<a id="144-one-integer"></a>

## 144. One Integer

```python
n = int(input())

# Result: Reads the specified input; conversion/unpacking requires valid values of the expected shape.
```

*Sample input:* `5`; `n` entered afterwards.

**▶ Python REPL:**
```text
>>> n = int(input())
5
>>> n
5
```

<a id="multiple-integers"></a>

## Multiple Integers

```python
a, b, c = map(int, input().split())

# Result: Reads the specified input; conversion/unpacking requires valid values of the expected shape.
```

*Sample input:* `1 2 3`; `a, b, c` entered afterwards.

**▶ Python REPL:**
```text
>>> a, b, c = map(int, input().split())
1 2 3
>>> a, b, c
(1, 2, 3)
```

<a id="integer-list"></a>

## Integer List

```python
nums = list(map(int, input().split()))

# Result: Reads the specified input; conversion/unpacking requires valid values of the expected shape.
```

*Sample input:* `10 20 30`; `nums` entered afterwards.

**▶ Python REPL:**
```text
>>> nums = list(map(int, input().split()))
10 20 30
>>> nums
[10, 20, 30]
```

<a id="string-list"></a>

## String List

```python
words = input().split()

# Result: Reads the specified input; conversion/unpacking requires valid values of the expected shape.
```

*Sample input:* `hello world python`; `words` entered afterwards.

**▶ Python REPL:**
```text
>>> words = input().split()
hello world python
>>> words
['hello', 'world', 'python']
```

<a id="multiple-test-cases"></a>

## Multiple Test Cases

```python
t = int(input())

for _ in range(t):
    n = int(input())
    nums = list(map(int, input().split()))

# Result: Reads the specified input; conversion/unpacking requires valid values of the expected shape.
```

*Sample input:* `2` test cases — `3` / `1 2 3`, then `2` / `4 5` (the typed lines appear below the loop); `n, nums` entered afterwards shows the last test case.

**▶ Python REPL:**
```text
>>> t = int(input())
2
>>> for _ in range(t):
...     n = int(input())
...     nums = list(map(int, input().split()))
...
3
1 2 3
2
4 5
>>> n, nums
(2, [4, 5])
```

---

<a id="part-ak--practical-file--data-processing"></a>

# PART AK — PRACTICAL FILE / DATA PROCESSING

<a id="145-csv-with-standard-library"></a>

# 145. CSV with Standard Library

```python
import csv

with open("data.csv", newline="") as file:
    reader = csv.reader(file)

    for row in reader:
        print(row)

# Result: Uses the named file and mode; reads depend on its contents, and write mode creates/truncates it.
```

*Sample:* `data.csv` contains `name,marks` / `Kunal,85` / `Rahul,90`.

**▶ Console output:**
```text
['name', 'marks']
['Kunal', '85']
['Rahul', '90']
```

For dictionary rows:

```python
import csv

with open("data.csv", newline="") as file:
    reader = csv.DictReader(file)

    for row in reader:
        print(row["name"])

# Result: Uses the named file and mode; reads depend on its contents, and write mode creates/truncates it.
```

*Sample:* the same `data.csv`.

**▶ Console output:**
```text
Kunal
Rahul
```

---

<a id="part-al--json"></a>

# PART AL — JSON

<a id="146-json-handling"></a>

# 146. JSON Handling

```python
import json

data = {
    "name": "Kunal",
    "marks": 85
}

text = json.dumps(data)

print(text)

# Output: {"name": "Kunal", "marks": 85}
```

**▶ Console output:**
```text
{"name": "Kunal", "marks": 85}
```

Convert JSON string back:

```python
obj = json.loads(text)

print(obj["name"])

# Output: Kunal
```

*Sample:* `import json` and `text = '{"name": "Kunal", "marks": 85}'` (from the previous example).

**▶ Console output:**
```text
Kunal
```

---

<a id="part-am--module-structure"></a>

# PART AM — MODULE STRUCTURE

<a id="147-__name__--__main__"></a>

# 147. `__name__ == "__main__"`

Common Python program structure:

```python
def main():
    print("Program started")

if __name__ == "__main__":
    main()

# Output: Program started
```

**▶ Console output:**
```text
Program started
```

This allows a file to be imported without automatically running the main program.

---

<a id="part-an--important-built-in-methods-master-list"></a>

# PART AN — IMPORTANT BUILT-IN METHODS MASTER LIST

<a id="string"></a>

## String

```text
lower()
upper()
strip()
split()
join()
replace()
find()
index()
count()
startswith()
endswith()
isdigit()
isalpha()
isalnum()
```

<a id="list"></a>

## List

```text
append()
extend()
insert()
remove()
pop()
clear()
index()
count()
sort()
reverse()
copy()
```

<a id="set"></a>

## Set

```text
add()
update()
remove()
discard()
pop()
clear()
union()
intersection()
difference()
symmetric_difference()
issubset()
issuperset()
```

<a id="dictionary"></a>

## Dictionary

```text
get()
keys()
values()
items()
update()
pop()
popitem()
setdefault()
clear()
copy()
```

---

<a id="part-ao--high-value-collections-module"></a>

# PART AO — HIGH-VALUE `collections` MODULE

Remember this compact map:

```python
from collections import (
    Counter,
    defaultdict,
    deque
)

# Result: Imports the named APIs; no console output.
```

### Their purpose

```text
Counter      → frequency counting
defaultdict  → automatic default values/grouping
deque        → efficient queue/deque
```

---

<a id="part-ap--high-value-heapq"></a>

# PART AP — HIGH-VALUE `heapq`

```python
import heapq

# Result: Imports the named APIs; no console output.
```

Remember:

```text
heapq.heapify()
heapq.heappush()
heapq.heappop()
heapq.nlargest()
heapq.nsmallest()
```

---

<a id="part-aq--high-value-algorithmic-toolkit"></a>

# PART AQ — HIGH-VALUE ALGORITHMIC TOOLKIT

For practical Data Structures/algorithm coding, remember this progression:

```text
Basic loops
   ↓
Lists / Strings
   ↓
Set / Dictionary
   ↓
Sorting
   ↓
Two pointers
   ↓
Sliding window
   ↓
Prefix sum
   ↓
Stack
   ↓
Queue / Deque
   ↓
Binary search
   ↓
Recursion
   ↓
Linked List
   ↓
Tree
   ↓
Heap
   ↓
Graph
   ↓
BFS / DFS
```

---

<a id="final-rapid-revision-cheat-sheet"></a>

# FINAL RAPID-REVISION CHEAT SHEET

<a id="python-syntax"></a>

## Python syntax

```python
x = 10

if x > 5:
    print("Yes")

for i in range(5):
    print(i)

while x > 0:
    x -= 1

def add(a, b):
    return a + b

# Output:
# Yes
# 0
# 1
# 2
# 3
# 4
```

**▶ Console output:**
```text
Yes
0
1
2
3
4
```

---

<a id="core-collections"></a>

## Core collections

```python
lst = [1, 2, 3]

tup = (1, 2, 3)

st = {1, 2, 3}

d = {"a": 1, "b": 2}

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

---

<a id="most-used-operations"></a>

## Most-used operations

```python
lst.append(x)
lst.pop()
lst.sort()

x in st

d[key]
d.get(key)
d.items()
d.keys()
d.values()

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

*Sample:* `lst`, `st` and `d` from the previous example, with `x = 4` and `key = "a"`.

**▶ Python REPL:**
```text
>>> lst.append(x)
>>> lst.pop()
4
>>> lst.sort()
>>> x in st
False
>>> d[key]
1
>>> d.get(key)
1
>>> d.items()
dict_items([('a', 1), ('b', 2)])
>>> d.keys()
dict_keys(['a', 'b'])
>>> d.values()
dict_values([1, 2])
```

---

<a id="stack"></a>

## Stack

```python
stack.append(x)
stack.pop()
stack[-1]

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `stack = [10, 20]`, `x = 30`.

**▶ Python REPL:**
```text
>>> stack.append(x)
>>> stack.pop()
30
>>> stack[-1]
20
```

---

<a id="queue"></a>

## Queue

```python
from collections import deque

q = deque()
q.append(x)
q.popleft()

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `x = 10`.

**▶ Python REPL:**
```text
>>> from collections import deque
>>> q = deque()
>>> q.append(x)
>>> q.popleft()
10
```

---

<a id="frequency"></a>

## Frequency

```python
from collections import Counter

freq = Counter(nums)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `nums = [1, 2, 2, 3, 3, 3]`; `freq` entered afterwards.

**▶ Python REPL:**
```text
>>> from collections import Counter
>>> freq = Counter(nums)
>>> freq
Counter({3: 3, 2: 2, 1: 1})
```

---

<a id="grouping"></a>

## Grouping

```python
from collections import defaultdict

d = defaultdict(list)
d[key].append(value)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `key, value = "fruit", "apple"`; `d` entered afterwards.

**▶ Python REPL:**
```text
>>> from collections import defaultdict
>>> d = defaultdict(list)
>>> d[key].append(value)
>>> d
defaultdict(<class 'list'>, {'fruit': ['apple']})
```

---

<a id="heap"></a>

## Heap

```python
import heapq

heapq.heappush(heap, x)
heapq.heappop(heap)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `heap = [3, 8]`, `x = 1`.

**▶ Python REPL:**
```text
>>> import heapq
>>> heapq.heappush(heap, x)
>>> heapq.heappop(heap)
1
```

---

<a id="binary-search"></a>

## Binary search

```python
low, high = 0, len(a) - 1

while low <= high:
    mid = (low + high) // 2

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

---

<a id="bfs"></a>

## BFS

```python
q = deque([start])
visited = {start}

while q:
    node = q.popleft()

    for nei in graph[node]:
        if nei not in visited:
            visited.add(nei)
            q.append(nei)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `graph = {0: [1, 2], 1: [0, 3], 2: [0], 3: [1]}` (the graph from the BFS example); `start = 0`, `deque` imported; `visited` entered afterwards.

**▶ Python REPL:**
```text
>>> q = deque([start])
>>> visited = {start}
>>> while q:
...     node = q.popleft()
...     for nei in graph[node]:
...         if nei not in visited:
...             visited.add(nei)
...             q.append(nei)
...
>>> visited
{0, 1, 2, 3}
```

---

<a id="dfs"></a>

## DFS

```python
def dfs(node):
    visited.add(node)

    for nei in graph[node]:
        if nei not in visited:
            dfs(nei)

# Result: Defines dfs; definitions alone do not print a result.
```

*Sample:* `graph = {0: [1, 2], 1: [0, 3], 2: [0], 3: [1]}` (the graph from the BFS example); `visited = set()`; `dfs(0)` and `print(visited)` added.

**▶ Console output:**
```text
{0, 1, 2, 3}
```

---

<a id="linked-list"></a>

## Linked List

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

# Result: Defines Node; definitions alone do not print a result.
```

---

<a id="tree"></a>

## Tree

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None

# Result: Defines Node; definitions alone do not print a result.
```

---

<a id="one-page-mental-map"></a>

# One-Page Mental Map

```text
PYTHON
│
├── Fundamentals
│   ├── Variables
│   ├── Data Types
│   ├── Input / Output
│   ├── Operators
│   └── Type Conversion
│
├── Control Flow
│   ├── if / elif / else
│   ├── for
│   ├── while
│   ├── break / continue
│   └── pass
│
├── Core Data
│   ├── String
│   ├── List
│   ├── Tuple
│   ├── Set
│   └── Dictionary
│
├── Functions
│   ├── Parameters
│   ├── Return
│   ├── *args / **kwargs
│   ├── Lambda
│   └── Recursion
│
├── Python Utilities
│   ├── math
│   ├── collections
│   ├── heapq
│   ├── bisect
│   ├── json
│   └── csv
│
├── OOP
│   ├── Class / Object
│   ├── Constructor
│   ├── Inheritance
│   └── Overriding
│
└── DATA STRUCTURES & ALGORITHMS
    ├── Array / List
    ├── Linked List
    ├── Stack
    ├── Queue / Deque
    ├── Hashing
    ├── Heap / Priority Queue
    ├── Tree
    │   └── BST
    ├── Graph
    │   ├── BFS
    │   └── DFS
    ├── Searching
    │   ├── Linear
    │   └── Binary
    ├── Sorting
    └── Patterns
        ├── Two Pointers
        ├── Sliding Window
        └── Prefix Sum
```





<a id="python--dsa--part-2-new--under-covered-topics"></a>

# Python + DSA — PART 2: NEW / UNDER-COVERED TOPICS


---

<a id="1-previously-covered-topics"></a>

# 1. Previously Covered Topics

The following were already covered sufficiently earlier:

- Python fundamentals (repeated)
- Variables and data types (repeated)
- Type conversion (repeated)
- Input/output (repeated)
- Operators — basic arithmetic/logical/comparison (repeated)
- `if` / `elif` / `else` (repeated)
- `for` / `while` loops (repeated)
- `break` / `continue` / `pass` (repeated)
- Strings — basic operations (repeated)
- Lists — basic operations (repeated)
- Tuples (repeated)
- Sets (repeated)
- Dictionaries (repeated)
- List/dictionary comprehensions (repeated)
- Functions — basic/default/keyword/`*args`/`**kwargs` (repeated)
- Lambda (repeated)
- Basic recursion (repeated)
- Basic modules/imports (repeated)
- Basic exception handling (repeated)
- Basic file handling (repeated)
- Basic OOP (repeated)
- `Counter` (repeated)
- `defaultdict` (repeated)
- `deque` basics (repeated)
- Basic stack/queue (repeated)
- Linked List basics (repeated)
- Binary Tree basics and DFS traversals (repeated)
- BST basics (repeated)
- Basic graph representation (repeated)
- BFS / DFS basics (repeated)
- Linear/Binary Search (repeated)
- Basic sorting (repeated)
- Two pointers (repeated)
- Sliding window (repeated)
- Prefix sum (repeated)
- `heapq` basics (repeated)
- Basic Big-O (repeated)

The remaining revision starts below.

---

<a id="part-a--bit-manipulation"></a>

# PART A — BIT MANIPULATION

<a id="2-bitwise-operators"></a>

# 2. Bitwise Operators

Bitwise operations work directly on the binary representation of integers.

| Operator | Meaning |
|---|---|
| `&` | AND |
| `\|` | OR |
| `^` | XOR |
| `~` | NOT |
| `<<` | Left shift |
| `>>` | Right shift |

```python
a = 6       # 110
b = 3       # 011

print(a & b)    # 2  -> 010
print(a | b)    # 7  -> 111
print(a ^ b)    # 5  -> 101
print(a << 1)   # 12
print(a >> 1)   # 3

# Output:
# 2
# 7
# 5
# 12
# 3
```

**▶ Console output:**
```text
2
7
5
12
3
```

---

<a id="3-xor--important-properties"></a>

# 3. XOR — Important Properties

XOR (`^`) is extremely useful in DSA.

Remember:

```text
x ^ 0 = x
x ^ x = 0
x ^ y = y ^ x
(x ^ y) ^ z = x ^ (y ^ z)
```

### Find the unique element

Every element occurs twice except one:

```python
nums = [4, 1, 2, 1, 2]

ans = 0

for x in nums:
    ans ^= x

print(ans)

# Output: 4
```

**▶ Console output:**
```text
4
```

Why it works:

```text
4 ^ 1 ^ 2 ^ 1 ^ 2
= 4 ^ (1 ^ 1) ^ (2 ^ 2)
= 4
```

**Time:** `O(n)`  
**Space:** `O(1)`

---

<a id="4-check-oddeven-using-bits"></a>

# 4. Check Odd/Even Using Bits

The least significant bit determines parity.

```python
n = 17

if n & 1:
    print("Odd")
else:
    print("Even")

# Output: Odd
```

**▶ Console output:**
```text
Odd
```

Equivalent idea:

```text
n & 1 == 1 → odd
n & 1 == 0 → even
```

---

<a id="5-check--set--clear--toggle-a-bit"></a>

# 5. Check / Set / Clear / Toggle a Bit

Suppose bit position `i` is counted from `0` at the right.

<a id="check-bit"></a>

## Check bit

```python
n = 10       # 1010
i = 1

print((n >> i) & 1)

# Output: 1
```

**▶ Console output:**
```text
1
```

<a id="set-bit"></a>

## Set bit

```python
n = 8        # 1000
i = 1

n = n | (1 << i)

print(n)

# Output: 10
```

**▶ Console output:**
```text
10
```

<a id="clear-bit"></a>

## Clear bit

```python
n = 10       # 1010
i = 1

n = n & ~(1 << i)

print(n)

# Output: 8
```

**▶ Console output:**
```text
8
```

<a id="toggle-bit"></a>

## Toggle bit

```python
n = 10       # 1010
i = 1

n = n ^ (1 << i)

print(n)

# Output: 8
```

**▶ Console output:**
```text
8
```

### Quick formulas

```text
Check   → (n >> i) & 1
Set     → n | (1 << i)
Clear   → n & ~(1 << i)
Toggle  → n ^ (1 << i)
```

---

<a id="6-power-of-two"></a>

# 6. Power of Two

A positive power of two has exactly one set bit.

```python
n = 16

print(n > 0 and (n & (n - 1)) == 0)

# Output: True
```

**▶ Console output:**
```text
True
```

Examples:

```text
1   → 0001
2   → 0010
4   → 0100
8   → 1000
16  → 10000
```

---

<a id="7-remove-lowest-set-bit"></a>

# 7. Remove Lowest Set Bit

Very useful pattern:

```python
n = 12       # 1100

n = n & (n - 1)

print(n)

# Output: 8
```

**▶ Console output:**
```text
8
```

This removes the rightmost `1`.

---

<a id="8-count-set-bits"></a>

# 8. Count Set Bits

<a id="simple-approach"></a>

## Simple approach

```python
n = 13       # 1101

count = 0

while n:
    count += n & 1
    n >>= 1

print(count)

# Output: 3
```

**▶ Console output:**
```text
3
```

<a id="efficient-n--n-1-approach"></a>

## Efficient `n & (n-1)` approach

```python
n = 13
count = 0

while n:
    n &= n - 1
    count += 1

print(count)

# Output: 3
```

**▶ Console output:**
```text
3
```

**Time:** `O(number of set bits)`

Python also provides:

```python
print(13 .bit_count())

# Output: 3
```

**▶ Console output:**
```text
3
```

---

<a id="9-useful-integer-bit-methods"></a>

# 9. Useful Integer Bit Methods

```python
n = 10

print(n.bit_length())
print(n.bit_count())

# Output:
# 4
# 2
```

**▶ Console output:**
```text
4
2
```

Also useful:

```python
n.to_bytes(...)
int.from_bytes(...)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

These are more common in low-level/binary-data processing.

---

<a id="part-b--advanced-recursion"></a>

# PART B — ADVANCED RECURSION

<a id="10-recursion-patterns"></a>

# 10. Recursion Patterns

Recursion is especially useful for:

- Trees
- DFS
- Backtracking
- Divide and conquer
- DP

### Recursive binary-tree pattern

```python
def solve(node):
    if node is None:
        return

    solve(node.left)
    solve(node.right)

# Result: Defines solve; definitions alone do not print a result.
```

Think:

```text
Base case
   ↓
Process current state
   ↓
Recursive calls
```

---

<a id="11-recursion-with-return-value"></a>

# 11. Recursion with Return Value

Example: tree height.

```python
def height(root):
    if root is None:
        return 0

    return 1 + max(
        height(root.left),
        height(root.right)
    )

# Result: Defines height; definitions alone do not print a result.
```

*Sample:* tree `1` → children `2`, `3`; node `2` → children `4`, `5` (built with the `Node` class above); `print(height(root))` added.

**▶ Console output:**
```text
3
```

For:

```text
      10
     /  \
    5    15
```

```text
height = 2
```

**Time:** `O(n)`  
**Space:** `O(h)` recursion stack.

---

<a id="part-c--backtracking"></a>

# PART C — BACKTRACKING

<a id="12-backtracking"></a>

# 12. Backtracking

Backtracking explores possibilities, and **undoes the previous choice** when returning.

Common applications:

- permutations
- combinations
- subsets
- N-Queens
- Sudoku
- maze/path problems

Basic pattern:

```text
choose
   ↓
explore
   ↓
undo
```

---

<a id="13-generate-all-subsets"></a>

# 13. Generate All Subsets

```python
def subsets(nums):
    result = []

    def backtrack(i, path):
        if i == len(nums):
            result.append(path[:])
            return

        # Don't choose nums[i]
        backtrack(i + 1, path)

        # Choose nums[i]
        path.append(nums[i])
        backtrack(i + 1, path)
        path.pop()

    backtrack(0, [])
    return result

print(subsets([1, 2]))

# Output: [[], [2], [1], [1, 2]]
```

**▶ Console output:**
```text
[[], [2], [1], [1, 2]]
```

Key line:

```python
path.pop()

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `path = [1, 2]`; `path` entered afterwards.

**▶ Python REPL:**
```text
>>> path.pop()
2
>>> path
[1]
```

This is the **undo** step.

**Time:** `O(2ⁿ)`  
**Space:** `O(n)` recursion depth, excluding output.

---

<a id="14-generate-permutations"></a>

# 14. Generate Permutations

```python
def permutations(nums):
    result = []

    def backtrack(path, used):
        if len(path) == len(nums):
            result.append(path[:])
            return

        for i in range(len(nums)):
            if used[i]:
                continue

            used[i] = True
            path.append(nums[i])

            backtrack(path, used)

            path.pop()
            used[i] = False

    backtrack([], [False] * len(nums))
    return result

print(permutations([1, 2, 3]))

# Output:
# [[1, 2, 3], [1, 3, 2], [2, 1, 3],
#  [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```

**▶ Console output:**
```text
[[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```

**Time:** `O(n · n!)`

---

<a id="15-combination-pattern"></a>

# 15. Combination Pattern

Choose `k` elements:

```python
def combinations(nums, k):
    result = []

    def backtrack(start, path):
        if len(path) == k:
            result.append(path[:])
            return

        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    backtrack(0, [])
    return result

print(combinations([1, 2, 3], 2))

# Output: [[1, 2], [1, 3], [2, 3]]
```

**▶ Console output:**
```text
[[1, 2], [1, 3], [2, 3]]
```

Important difference:

```text
Subset       → choose / don't choose
Combination  → choose increasing indexes
Permutation  → any unused element
```

---

<a id="part-d--dynamic-programming"></a>

# PART D — DYNAMIC PROGRAMMING

<a id="16-dynamic-programming"></a>

# 16. Dynamic Programming

DP solves problems with **overlapping subproblems** by storing previous results.

Two major approaches:

```text
Top-down  → recursion + memoization
Bottom-up → iterative tabulation
```

---

<a id="17-memoization"></a>

# 17. Memoization

Fibonacci without repeated work:

```python
from functools import lru_cache

@lru_cache(None)
def fib(n):
    if n <= 1:
        return n

    return fib(n - 1) + fib(n - 2)

print(fib(10))

# Output: 55
```

**▶ Console output:**
```text
55
```

Without memoization, Fibonacci recursion is exponential.

With memoization:

**Time:** `O(n)`  
**Space:** `O(n)`

---

<a id="18-manual-memoization"></a>

# 18. Manual Memoization

```python
def fib(n, memo=None):
    if memo is None:
        memo = {}
    if n <= 1:
        return n

    if n in memo:
        return memo[n]

    memo[n] = fib(n - 1, memo) + fib(n - 2, memo)
    return memo[n]

print(fib(10))

# Output: 55
```

**▶ Console output:**
```text
55
```

For general reusable code, prefer safer patterns such as `lru_cache` rather than mutable default arguments.

---

<a id="19-bottom-up-dp"></a>

# 19. Bottom-Up DP

```python
def fib(n):
    if n <= 1:
        return n

    dp = [0] * (n + 1)
    dp[1] = 1

    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]

    return dp[n]

print(fib(10))

# Output: 55
```

**▶ Console output:**
```text
55
```

**Time:** `O(n)`  
**Space:** `O(n)`

---

<a id="20-space-optimized-dp"></a>

# 20. Space-Optimized DP

If only the previous two states are needed:

```python
def fib(n):
    a, b = 0, 1

    for _ in range(n):
        a, b = b, a + b

    return a

print(fib(10))

# Output: 55
```

**▶ Console output:**
```text
55
```

**Time:** `O(n)`  
**Space:** `O(1)`

---

<a id="21-climbing-stairs"></a>

# 21. Climbing Stairs

Number of ways to reach step `n`, taking 1 or 2 steps:

```python
def climb_stairs(n):
    a, b = 1, 1

    for _ in range(n):
        a, b = b, a + b

    return a

print(climb_stairs(5))

# Output: 8
```

**▶ Console output:**
```text
8
```

DP recurrence:

```text
dp[i] = dp[i-1] + dp[i-2]
```

---

<a id="22-01-knapsack"></a>

# 22. 0/1 Knapsack

Each item can be selected at most once.

```python
def knapsack(weights, values, capacity):
    dp = [0] * (capacity + 1)

    for w, v in zip(weights, values):
        for c in range(capacity, w - 1, -1):
            dp[c] = max(dp[c], dp[c - w] + v)

    return dp[capacity]

weights = [2, 3, 4]
values = [4, 5, 7]

print(knapsack(weights, values, 5))

# Output: 9
```

**▶ Console output:**
```text
9
```

Important:

```python
for c in range(capacity, w - 1, -1):
    dp[c] = max(dp[c], dp[c - w] + v)

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

*Sample:* one item with `w, v = 2, 4` processed into `dp = [0] * 6` (`capacity = 5`); `dp` entered afterwards.

**▶ Python REPL:**
```text
>>> for c in range(capacity, w - 1, -1):
...     dp[c] = max(dp[c], dp[c - w] + v)
...
>>> dp
[0, 0, 4, 4, 4, 4]
```

Reverse traversal prevents using the same item multiple times.

**Time:** `O(n × capacity)`  
**Space:** `O(capacity)`

---

<a id="23-coin-change"></a>

# 23. Coin Change

Minimum number of coins required.

```python
def coin_change(coins, amount):
    INF = amount + 1
    dp = [INF] * (amount + 1)
    dp[0] = 0

    for x in range(1, amount + 1):
        for coin in coins:
            if coin <= x:
                dp[x] = min(dp[x], dp[x - coin] + 1)

    return -1 if dp[amount] == INF else dp[amount]

print(coin_change([1, 2, 5], 11))

# Output: 3
```

**▶ Console output:**
```text
3
```

`11 = 5 + 5 + 1`

**Time:** `O(amount × number_of_coins)`

---

<a id="24-longest-common-subsequence"></a>

# 24. Longest Common Subsequence

LCS finds the longest sequence appearing in both strings in the same order.

```python
def lcs(a, b):
    n, m = len(a), len(b)
    dp = [[0] * (m + 1) for _ in range(n + 1)]

    for i in range(1, n + 1):
        for j in range(1, m + 1):
            if a[i - 1] == b[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

    return dp[n][m]

print(lcs("abcde", "ace"))

# Output: 3
```

**▶ Console output:**
```text
3
```

**Time:** `O(nm)`  
**Space:** `O(nm)`

---

<a id="25-longest-increasing-subsequence"></a>

# 25. Longest Increasing Subsequence

A practical `O(n log n)` approach:

```python
from bisect import bisect_left

def lis(nums):
    tails = []

    for x in nums:
        i = bisect_left(tails, x)

        if i == len(tails):
            tails.append(x)
        else:
            tails[i] = x

    return len(tails)

print(lis([10, 9, 2, 5, 3, 7, 101, 18]))

# Output: 4
```

**▶ Console output:**
```text
4
```

The length is `4`, e.g.:

```text
2, 3, 7, 101
```

**Time:** `O(n log n)`

---

<a id="part-e--greedy-algorithms"></a>

# PART E — GREEDY ALGORITHMS

<a id="26-greedy-technique"></a>

# 26. Greedy Technique

Greedy algorithms repeatedly make the **best-looking local choice**, aiming for a globally optimal result.

Common examples:

- Activity selection
- Fractional knapsack
- Interval scheduling
- Minimum spanning tree algorithms
- Huffman coding

Greedy does **not** work for every optimization problem.

---

<a id="27-activity--interval-selection"></a>

# 27. Activity / Interval Selection

Choose maximum number of non-overlapping activities.

```python
activities = [(1, 3), (2, 5), (4, 6), (6, 7), (5, 9)]

activities.sort(key=lambda x: x[1])

count = 0
end = float("-inf")

for start, finish in activities:
    if start >= end:
        count += 1
        end = finish

print(count)

# Output: 3
```

**▶ Console output:**
```text
3
```

The key greedy rule:

```text
Always select the activity that finishes earliest.
```

**Time:** `O(n log n)` because of sorting.

---

<a id="part-f--advanced-trees"></a>

# PART F — ADVANCED TREES

<a id="28-binary-tree-height"></a>

# 28. Binary Tree Height

Already introduced the implementation pattern; the important additional tree operation is:

```python
def height(root):
    if not root:
        return 0

    return 1 + max(height(root.left), height(root.right))

# Result: Defines height; definitions alone do not print a result.
```

*Sample:* tree `1` → children `2`, `3`; node `2` → children `4`, `5` (built with the `Node` class above); `print(height(root))` added.

**▶ Console output:**
```text
3
```

**Time:** `O(n)`.

---

<a id="29-count-nodes"></a>

# 29. Count Nodes

```python
def count_nodes(root):
    if root is None:
        return 0

    return 1 + count_nodes(root.left) + count_nodes(root.right)

# Result: Defines count_nodes; definitions alone do not print a result.
```

*Sample:* tree `1` → children `2`, `3`; node `2` → children `4`, `5` (built with the `Node` class above); `print(count_nodes(root))` added.

**▶ Console output:**
```text
5
```

---

<a id="30-sum-of-nodes"></a>

# 30. Sum of Nodes

```python
def tree_sum(root):
    if root is None:
        return 0

    return (
        root.data
        + tree_sum(root.left)
        + tree_sum(root.right)
    )

# Result: Defines tree_sum; definitions alone do not print a result.
```

*Sample:* tree `1` → children `2`, `3`; node `2` → children `4`, `5` (built with the `Node` class above); `print(tree_sum(root))` added.

**▶ Console output:**
```text
15
```

---

<a id="31-search-in-binary-tree"></a>

# 31. Search in Binary Tree

Unlike BST, an ordinary binary tree has no ordering guarantee.

```python
def find(root, target):
    if root is None:
        return False

    if root.data == target:
        return True

    return find(root.left, target) or find(root.right, target)

# Result: Defines find; definitions alone do not print a result.
```

*Sample:* tree `1` → children `2`, `3`; node `2` → children `4`, `5` (built with the `Node` class above); `print(find(root, 5), find(root, 9))` added.

**▶ Console output:**
```text
True False
```

**Time:** `O(n)`.

---

<a id="32-lowest-common-ancestor-in-binary-tree"></a>

# 32. Lowest Common Ancestor in Binary Tree

```python
def lca(root, p, q):
    if root is None or root is p or root is q:
        return root

    left = lca(root.left, p, q)
    right = lca(root.right, p, q)

    if left and right:
        return root

    return left or right

# Result: Defines lca; definitions alone do not print a result.
```

*Sample:* tree `1` → children `2`, `3`; node `2` → children `4`, `5` (built with the `Node` class above); `p` = node `4`, `q` = node `5`; `print(lca(root, p, q).data)` and `print(lca(root, p, root.right).data)` added.

**▶ Console output:**
```text
2
1
```

This is a very common tree-recursion pattern.

---



<a id="tree-conventions-and-recursion-boundaries"></a>

### Tree conventions and recursion boundaries

```python
# Uses height, diameter, and TreeNode/Node definitions appropriate to each part.
# For an empty tree: height(None) == 0 and diameter(None) == 0.
# For a one-node tree: node-count height is 1; edge-count diameter is 0,
# while the later node-count diameter is 1.
```

LCA-by-identity assumes both nodes belong to the tree; if one is missing, the simple routine may return the node it finds. Verify membership when absence is allowed. Duplicate-key BST policies must agree across insert/search/validation. Deep skewed trees can hit Python's recursion limit; iterative traversal avoids that limit without making the tree balanced. Recursive factorial, Fibonacci, bit-count loops, and exponent examples assume nonnegative integers unless explicitly stated otherwise; shifting a negative integer right does not converge to zero.

<a id="33-diameter-of-binary-tree"></a>

# 33. Diameter of Binary Tree

Diameter = longest path between two nodes.

```python
def diameter(root):
    ans = 0

    def height(node):
        nonlocal ans

        if node is None:
            return 0

        left = height(node.left)
        right = height(node.right)

        ans = max(ans, left + right)

        return 1 + max(left, right)

    height(root)
    return ans

# Result: Defines diameter; definitions alone do not print a result.
```

*Sample:* tree `1` → children `2`, `3`; node `2` → children `4`, `5` (built with the `Node` class above); `print(diameter(root))` added (longest path 4 → 2 → 1 → 3 has 3 edges).

**▶ Console output:**
```text
3
```

This version measures diameter in **edges**.

**Time:** `O(n)`.

---

<a id="34-balanced-binary-tree"></a>

# 34. Balanced Binary Tree

A tree is height-balanced if the height difference between left/right subtree is at most 1 at every node.

Efficient approach:

```python
def is_balanced(root):
    def height(node):
        if node is None:
            return 0

        left = height(node.left)
        if left == -1:
            return -1

        right = height(node.right)
        if right == -1:
            return -1

        if abs(left - right) > 1:
            return -1

        return 1 + max(left, right)

    return height(root) != -1

# Result: Defines is_balanced; definitions alone do not print a result.
```

*Sample:* tree `1` → children `2`, `3`; node `2` → children `4`, `5` (built with the `Node` class above); plus a right-leaning chain `1 → 2 → 3`; `print(is_balanced(root), is_balanced(chain))` added.

**▶ Console output:**
```text
True False
```

**Time:** `O(n)`.

---

<a id="35-bst-validation"></a>

# 35. BST Validation

```python
def is_bst(root, low=float("-inf"), high=float("inf")):
    if root is None:
        return True

    if not (low < root.data < high):
        return False

    return (
        is_bst(root.left, low, root.data)
        and is_bst(root.right, root.data, high)
    )

# Result: Defines is_bst; definitions alone do not print a result.
```

*Sample:* BST `bst` = `8` → `3`, `10`; `3` → `1`, `6`; `10` → right child `14`, and the non-BST tree `root` = `1` → `2`, `3`; `2` → `4`, `5`; `print(is_bst(bst), is_bst(root))` added.

**▶ Console output:**
```text
True False
```

Important: checking only immediate children is **not enough**.

---

<a id="36-bst-minimum--maximum"></a>

# 36. BST Minimum / Maximum

```python
def bst_min(root):
    while root.left:
        root = root.left
    return root.data

def bst_max(root):
    while root.right:
        root = root.right
    return root.data

# Result: Defines bst_min, bst_max; definitions alone do not print a result.
```

*Sample:* BST `bst` = `8` → `3`, `10`; `3` → `1`, `6`; `10` → right child `14`; `print(bst_min(bst), bst_max(bst))` added.

**▶ Console output:**
```text
1 14
```

Because:

```text
BST:
minimum → leftmost
maximum → rightmost
```

**Time:** `O(h)`.

---

<a id="part-g--trie"></a>

# PART G — TRIE

<a id="37-trie"></a>

# 37. Trie

A Trie is a tree specialized for strings/prefixes.

Useful for:

- autocomplete
- prefix search
- dictionary words
- word search

---

<a id="38-trie-implementation"></a>

# 38. Trie Implementation

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.end = False


class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root

        for ch in word:
            node = node.children.setdefault(ch, TrieNode())

        node.end = True

    def search(self, word):
        node = self.root

        for ch in word:
            if ch not in node.children:
                return False
            node = node.children[ch]

        return node.end

    def starts_with(self, prefix):
        node = self.root

        for ch in prefix:
            if ch not in node.children:
                return False
            node = node.children[ch]

        return True


trie = Trie()

trie.insert("apple")

print(trie.search("apple"))
print(trie.search("app"))
print(trie.starts_with("app"))

# Output:
# True
# False
# True
```

**▶ Console output:**
```text
True
False
True
```

For word length `L`:

```text
Insert: O(L)
Search: O(L)
Prefix search: O(L)
```

---

<a id="part-h--disjoint-set-union"></a>

# PART H — DISJOINT SET UNION

<a id="39-dsu--union-find"></a>

# 39. DSU / Union-Find

DSU maintains multiple **disjoint groups/components** and efficiently supports:

- finding which group an element belongs to
- merging two groups

Core operations:

```text
find(x)
union(a, b)
```

Two important optimizations:

```text
Path compression
Union by size/rank
```

---

<a id="40-dsu-implementation"></a>

# 40. DSU Implementation

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])

        return self.parent[x]

    def union(self, a, b):
        a = self.find(a)
        b = self.find(b)

        if a == b:
            return False

        if self.size[a] < self.size[b]:
            a, b = b, a

        self.parent[b] = a
        self.size[a] += self.size[b]

        return True


dsu = DSU(5)

dsu.union(0, 1)
dsu.union(1, 2)

print(dsu.find(2) == dsu.find(0))
print(dsu.find(3) == dsu.find(0))

# Output:
# True
# False
```

**▶ Console output:**
```text
True
False
```

With both optimizations, operations are effectively near `O(1)` amortized:

```text
O(α(n))
```

where `α` is the inverse Ackermann function.

---

<a id="41-dsu-for-cycle-detection"></a>

# 41. DSU for Cycle Detection

For an undirected graph:

```python
edges = [(0, 1), (1, 2), (2, 0)]

dsu = DSU(3)

has_cycle = False

for u, v in edges:
    if not dsu.union(u, v):
        has_cycle = True
        break

print(has_cycle)

# Output: True
```

*Sample:* the `DSU` class from the previous example.

**▶ Console output:**
```text
True
```

If `u` and `v` already belong to the same component, adding the edge creates a cycle.

---

<a id="part-i--advanced-graph-algorithms"></a>

# PART I — ADVANCED GRAPH ALGORITHMS

<a id="42-connected-components"></a>

# 42. Connected Components

For an undirected graph, run DFS/BFS from every unvisited node.

```python
def count_components(graph, n):
    visited = set()
    count = 0

    for node in range(n):
        if node in visited:
            continue

        count += 1
        stack = [node]

        while stack:
            u = stack.pop()

            if u in visited:
                continue

            visited.add(u)

            for v in graph[u]:
                if v not in visited:
                    stack.append(v)

    return count

# Result: Defines count_components; definitions alone do not print a result.
```

*Sample:* `graph = {0: [1], 1: [0], 2: [3], 3: [2], 4: []}` (components {0, 1}, {2, 3}, {4}); `print(count_components(graph, 5))` added.

**▶ Console output:**
```text
3
```

**Time:** `O(V + E)`.

---

<a id="43-cycle-detection--undirected-graph"></a>

# 43. Cycle Detection — Undirected Graph

DFS with parent tracking:

```python
def has_cycle(graph, n):
    visited = set()

    def dfs(node, parent):
        visited.add(node)

        for nei in graph[node]:
            if nei not in visited:
                if dfs(nei, node):
                    return True
            elif nei != parent:
                return True

        return False

    for node in range(n):
        if node not in visited:
            if dfs(node, -1):
                return True

    return False

# Result: Defines has_cycle; definitions alone do not print a result.
```

*Sample:* `triangle = {0: [1, 2], 1: [0, 2], 2: [0, 1]}` and `tree = {0: [1, 2], 1: [0, 3], 2: [0], 3: [1]}`; `print(has_cycle(triangle, 3), has_cycle(tree, 4))` added.

**▶ Console output:**
```text
True False
```

---

<a id="44-topological-sort"></a>

# 44. Topological Sort

Used for **Directed Acyclic Graphs (DAGs)**.

Typical applications:

- course prerequisites
- task dependencies
- build systems

---

<a id="45-kahns-algorithm"></a>

# 45. Kahn's Algorithm

Uses indegrees + queue.

```python
from collections import deque

def topo_sort(graph, n):
    indegree = [0] * n

    for u in graph:
        for v in graph[u]:
            indegree[v] += 1

    q = deque(
        i for i in range(n)
        if indegree[i] == 0
    )

    order = []

    while q:
        u = q.popleft()
        order.append(u)

        for v in graph[u]:
            indegree[v] -= 1

            if indegree[v] == 0:
                q.append(v)

    return order if len(order) == n else []

graph = {
    0: [1, 2],
    1: [3],
    2: [3],
    3: []
}

print(topo_sort(graph, 4))

# Output: [0, 1, 2, 3]
```

**▶ Console output:**
```text
[0, 1, 2, 3]
```

If fewer than `n` nodes are processed, a cycle exists.

**Time:** `O(V + E)`.

---

<a id="46-dijkstras-algorithm"></a>

# 46. Dijkstra's Algorithm

Finds shortest paths from one source when edge weights are **non-negative**.

Uses a min-heap.

```python
import heapq

def dijkstra(graph, start):
    dist = {node: float("inf") for node in graph}
    dist[start] = 0

    heap = [(0, start)]

    while heap:
        d, u = heapq.heappop(heap)

        if d != dist[u]:
            continue

        for v, weight in graph[u]:
            new_dist = d + weight

            if new_dist < dist[v]:
                dist[v] = new_dist
                heapq.heappush(heap, (new_dist, v))

    return dist


graph = {
    0: [(1, 4), (2, 1)],
    1: [(3, 1)],
    2: [(1, 2), (3, 5)],
    3: []
}

print(dijkstra(graph, 0))

# Output: {0: 0, 1: 3, 2: 1, 3: 4}
```

**▶ Console output:**
```text
{0: 0, 1: 3, 2: 1, 3: 4}
```

**Time:** approximately `O((V + E) log V)` with a binary heap.

### Important

Dijkstra **does not work correctly with negative edge weights**.

---



<a id="graph-domains-and-result-conventions"></a>

### Graph domains and result conventions

```python
# Uses dijkstra from this section; include every vertex, even isolated ones.
graph = {0: [(1, 2)], 1: [], 2: []}
print(dijkstra(graph, 0))
# Output: {0: 0, 1: 2, 2: inf}; vertex 2 is unreachable.
```

*Sample:* the `dijkstra` function from the previous example.

**▶ Console output:**
```text
{0: 0, 1: 2, 2: inf}
```

The later dictionary-growing alternative omits unreachable vertices instead. Dijkstra requires nonnegative weights; negative cycles have no finite shortest paths for affected vertices. Bellman–Ford's check concerns cycles reachable from its source. MST routines need a connected undirected graph; otherwise Prim visits one component and Kruskal builds a forest. Empty graphs need explicit handling, and valid vertex IDs must match the representation. Parent-only undirected cycle detection assumes no parallel edges.

<a id="47-bellman-ford"></a>

# 47. Bellman-Ford

Handles negative edge weights and can detect negative cycles.

```python
def bellman_ford(n, edges, source):
    dist = [float("inf")] * n
    dist[source] = 0

    for _ in range(n - 1):
        changed = False

        for u, v, w in edges:
            if dist[u] != float("inf") and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                changed = True

        if not changed:
            break

    # Negative cycle check
    for u, v, w in edges:
        if dist[u] != float("inf") and dist[u] + w < dist[v]:
            return None

    return dist

# Result: Defines bellman_ford; definitions alone do not print a result.
```

*Sample:* `edges = [(0, 1, 4), (0, 2, 1), (2, 1, 2), (1, 3, 1), (2, 3, 5)]` from source `0`, then a graph whose edges `1 → 2 → 1` form a negative cycle; the two `print(bellman_ford(...))` calls were added.

**▶ Console output:**
```text
[0, 3, 1, 4]
None
```

**Time:** `O(VE)`.

---

<a id="48-floyd-warshall"></a>

# 48. Floyd-Warshall

Finds shortest paths between **every pair** of vertices.

```python
def floyd_warshall(dist):
    n = len(dist)

    for k in range(n):
        for i in range(n):
            for j in range(n):
                dist[i][j] = min(
                    dist[i][j],
                    dist[i][k] + dist[k][j]
                )

    return dist

# Result: Defines floyd_warshall; definitions alone do not print a result.
```

*Sample:* `INF = float("inf")`, `dist = [[0, 4, INF], [INF, 0, 1], [2, INF, 0]]` (edges 0→1 = 4, 1→2 = 1, 2→0 = 2); each row of the result printed.

**▶ Console output:**
```text
[0, 4, 5]
[3, 0, 1]
[2, 6, 0]
```

**Time:** `O(V³)`  
**Space:** `O(V²)`

Useful for small graphs / all-pairs shortest paths.

---

<a id="part-j--minimum-spanning-tree"></a>

# PART J — MINIMUM SPANNING TREE

<a id="49-mst"></a>

# 49. MST

A Minimum Spanning Tree connects all vertices of a connected weighted undirected graph with minimum total edge weight.

Two major algorithms:

```text
Kruskal → sorting + DSU
Prim    → priority queue
```

---

<a id="50-kruskals-algorithm"></a>

# 50. Kruskal's Algorithm

```python
def kruskal(n, edges):
    edges.sort(key=lambda x: x[2])

    dsu = DSU(n)
    total = 0
    used = 0

    for u, v, w in edges:
        if dsu.union(u, v):
            total += w
            used += 1

            if used == n - 1:
                break

    return total


edges = [
    (0, 1, 10),
    (0, 2, 6),
    (0, 3, 5),
    (1, 3, 15),
    (2, 3, 4)
]

print(kruskal(4, edges))

# Output: 19
```

*Sample:* the `DSU` class from the cycle-detection example above.

**▶ Console output:**
```text
19
```

**Time:** `O(E log E)` mainly due to sorting.

---

<a id="51-prims-algorithm"></a>

# 51. Prim's Algorithm

Uses a min-heap to repeatedly select the cheapest connecting edge.

```python
import heapq

def prim(graph, n):
    visited = set()
    heap = [(0, 0)]
    total = 0

    while heap:
        weight, u = heapq.heappop(heap)

        if u in visited:
            continue

        visited.add(u)
        total += weight

        for v, w in graph[u]:
            if v not in visited:
                heapq.heappush(heap, (w, v))

    return total

# Result: Defines prim; definitions alone do not print a result.
```

*Sample:* weighted undirected graph with 5 vertices — edges 0-1 (2), 0-3 (6), 1-2 (3), 1-3 (8), 1-4 (5), 2-4 (7), 3-4 (9) — stored as `graph[u] = [(v, w), ...]`; `print(prim(graph, 5))` added.

**▶ Console output:**
```text
16
```

With adjacency lists and heap:

**Time:** approximately `O((V + E) log V)`.

---

<a id="part-k--advanced-graph-representations"></a>

# PART K — ADVANCED GRAPH REPRESENTATIONS

<a id="52-adjacency-matrix"></a>

# 52. Adjacency Matrix

Useful when the graph is dense or direct edge lookup is important.

```python
n = 4
matrix = [[0] * n for _ in range(n)]

matrix[0][1] = 1
matrix[1][0] = 1

print(matrix)

# Output:
# [[0, 1, 0, 0],
#  [1, 0, 0, 0],
#  [0, 0, 0, 0],
#  [0, 0, 0, 0]]
```

**▶ Console output:**
```text
[[0, 1, 0, 0], [1, 0, 0, 0], [0, 0, 0, 0], [0, 0, 0, 0]]
```

Comparison:

```text
Adjacency List  → O(V + E) space
Adjacency Matrix → O(V²) space
```

---

<a id="53-grid-as-a-graph"></a>

# 53. Grid as a Graph

Many grid problems are graph problems in disguise.

Four directions:

```python
directions = [
    (-1, 0),
    (1, 0),
    (0, -1),
    (0, 1)
]

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

Traversal:

```python
for dr, dc in directions:
    nr = r + dr
    nc = c + dc

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

Eight directions:

```python
directions = [
    (-1, -1), (-1, 0), (-1, 1),
    (0, -1),           (0, 1),
    (1, -1),  (1, 0),  (1, 1)
]

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

---

<a id="54-number-of-islands"></a>

# 54. Number of Islands

Classic grid DFS.

```python
def num_islands(grid):
    if not grid:
        return 0

    rows, cols = len(grid), len(grid[0])
    count = 0

    def dfs(r, c):
        if (
            r < 0 or r >= rows or
            c < 0 or c >= cols or
            grid[r][c] != "1"
        ):
            return

        grid[r][c] = "0"

        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "1":
                count += 1
                dfs(r, c)

    return count

# Result: Defines num_islands; definitions alone do not print a result.
```

*Sample:* `grid` rows `1100`, `1001`, `0011`, `1000` (as `"1"`/`"0"` strings); `print(num_islands(grid))` added.

**▶ Console output:**
```text
3
```

**Time:** `O(rows × cols)`.

---

<a id="part-l--advanced-stack-patterns"></a>

# PART L — ADVANCED STACK PATTERNS

<a id="55-monotonic-stack"></a>

# 55. Monotonic Stack

A monotonic stack maintains elements in increasing/decreasing order.

Used for:

- next greater element
- next smaller element
- stock span
- largest rectangle in histogram

---

<a id="56-next-greater-element"></a>

# 56. Next Greater Element

```python
def next_greater(nums):
    result = [-1] * len(nums)
    stack = []

    for i, x in enumerate(nums):
        while stack and nums[stack[-1]] < x:
            j = stack.pop()
            result[j] = x

        stack.append(i)

    return result

print(next_greater([2, 1, 2, 4, 3]))

# Output: [4, 2, 4, -1, -1]
```

**▶ Console output:**
```text
[4, 2, 4, -1, -1]
```

**Time:** `O(n)` because each element enters and leaves the stack once.

---

<a id="57-largest-rectangle-in-histogram"></a>

# 57. Largest Rectangle in Histogram

Classic monotonic-stack problem:

```python
def largest_rectangle(heights):
    stack = []
    best = 0

    heights.append(0)

    for i, h in enumerate(heights):
        while stack and heights[stack[-1]] > h:
            height = heights[stack.pop()]
            left = stack[-1] if stack else -1
            width = i - left - 1
            best = max(best, height * width)

        stack.append(i)

    heights.pop()
    return best

print(largest_rectangle([2, 1, 5, 6, 2, 3]))

# Output: 10
```

**▶ Console output:**
```text
10
```

**Time:** `O(n)`.

---

<a id="part-m--advanced-queue--deque-patterns"></a>

# PART M — ADVANCED QUEUE / DEQUE PATTERNS

<a id="58-monotonic-deque"></a>

# 58. Monotonic Deque

Useful for sliding-window maximum/minimum.

```python
from collections import deque

def sliding_max(nums, k):
    if not 1 <= k <= len(nums):
        raise ValueError("Invalid window size")
    q = deque()
    result = []

    for i, x in enumerate(nums):

        while q and q[0] <= i - k:
            q.popleft()

        while q and nums[q[-1]] <= x:
            q.pop()

        q.append(i)

        if i >= k - 1:
            result.append(nums[q[0]])

    return result

print(sliding_max([1, 3, -1, -3, 5, 3, 6, 7], 3))

# Output: [3, 3, 5, 5, 6, 7]
```

**▶ Console output:**
```text
[3, 3, 5, 5, 6, 7]
```

**Time:** `O(n)`.

---



<a id="window-sizes-and-algorithm-preconditions"></a>

### Window sizes and algorithm preconditions

```python
def checked_window_max(nums, k):
    if not 1 <= k <= len(nums):
        raise ValueError("Require 1 <= k <= len(nums)")
    return max(sum(nums[i:i+k]) for i in range(len(nums) - k + 1))

print(checked_window_max([-5, -2, -3], 2))
# Output: -5; initializing the best sum to zero would be wrong for all-negative data.
try:
    checked_window_max([], 0)
except ValueError as error:
    print(error)
# Output: Require 1 <= k <= len(nums)
```

**▶ Console output:**
```text
-5
Require 1 <= k <= len(nums)
```

This small checking example costs O(nk); the earlier incremental-sum/deque algorithms avoid repeated work. Binary search needs sorted/partitioned data; the insertion position len(nums) is valid but not indexable. A variable-size sum window generally needs nonnegative values for monotonic shrinking; prefix-sum hashing handles arbitrary signs. For grids require rectangular rows; zip(*matrix) silently truncates ragged input. Prefix queries here use 0 <= left <= right < n.

<a id="part-n--range--interval-problems"></a>

# PART N — RANGE / INTERVAL PROBLEMS

<a id="59-merge-intervals"></a>

# 59. Merge Intervals

```python
def merge(intervals):
    intervals.sort()

    result = []

    for start, end in intervals:
        if not result or start > result[-1][1]:
            result.append([start, end])
        else:
            result[-1][1] = max(result[-1][1], end)

    return result

print(merge([[1, 3], [2, 6], [8, 10], [9, 12]]))

# Output: [[1, 6], [8, 12]]
```

**▶ Console output:**
```text
[[1, 6], [8, 12]]
```

**Time:** `O(n log n)`.

---

<a id="60-interval-overlap"></a>

# 60. Interval Overlap

Two intervals overlap if:

```text
max(start1, start2) <= min(end1, end2)
```

```python
a = [1, 5]
b = [4, 8]

print(max(a[0], b[0]) <= min(a[1], b[1]))

# Output: True
```

**▶ Console output:**
```text
True
```

---

<a id="part-o--prefix--hashing-advanced-patterns"></a>

# PART O — PREFIX / HASHING ADVANCED PATTERNS

<a id="61-prefix-sum--hash-map"></a>

# 61. Prefix Sum + Hash Map

Find number of subarrays whose sum equals `k`.

```python
def subarray_sum(nums, k):
    freq = {0: 1}
    prefix = 0
    count = 0

    for x in nums:
        prefix += x

        count += freq.get(prefix - k, 0)

        freq[prefix] = freq.get(prefix, 0) + 1

    return count

print(subarray_sum([1, 1, 1], 2))

# Output: 2
```

**▶ Console output:**
```text
2
```

Key idea:

```text
current_prefix - old_prefix = k
```

**Time:** `O(n)` average.

---

<a id="62-longest-subarray-with-sum-k"></a>

# 62. Longest Subarray with Sum K

For general integers:

```python
def longest_sum_k(nums, k):
    first = {0: -1}
    prefix = 0
    best = 0

    for i, x in enumerate(nums):
        prefix += x

        if prefix - k in first:
            best = max(best, i - first[prefix - k])

        if prefix not in first:
            first[prefix] = i

    return best

print(longest_sum_k([10, 5, 2, 7, 1, 9], 15))

# Output: 4
```

**▶ Console output:**
```text
4
```

Important distinction:

```text
Store FIRST occurrence
→ gives maximum length.
```

---

<a id="part-p--advanced-binary-search"></a>

# PART P — ADVANCED BINARY SEARCH

<a id="63-binary-search-on-answer"></a>

# 63. Binary Search on Answer

Binary search is not limited to searching an array.

Use it when the answer space has a **monotonic true/false condition**.

Template:

```python
low, high = minimum_answer, maximum_answer

while low < high:
    mid = (low + high) // 2

    if feasible(mid):
        high = mid
    else:
        low = mid + 1

answer = low

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

---

<a id="64-lower-bound"></a>

# 64. Lower Bound

Find first index where value is `>= target`.

```python
from bisect import bisect_left

nums = [1, 2, 2, 4, 7]

print(bisect_left(nums, 2))

# Output: 1
```

**▶ Console output:**
```text
1
```

---

<a id="65-upper-bound"></a>

# 65. Upper Bound

Find first index where value is `> target`.

```python
from bisect import bisect_right

nums = [1, 2, 2, 4, 7]

print(bisect_right(nums, 2))

# Output: 3
```

**▶ Console output:**
```text
3
```

Remember:

```text
bisect_left  → first >= x
bisect_right → first > x
```

---

<a id="part-q--python-itertools"></a>

# PART Q — PYTHON `itertools`

<a id="66-itertools"></a>

# 66. `itertools`

Provides efficient iterator-based tools.

Useful for DSA:

```python
import itertools

# Result: Imports the named APIs; no console output.
```

---

<a id="67-product"></a>

# 67. `product()`

Cartesian product.

```python
from itertools import product

print(list(product([1, 2], ["A", "B"])))

# Output:
# [(1, 'A'), (1, 'B'), (2, 'A'), (2, 'B')]
```

**▶ Console output:**
```text
[(1, 'A'), (1, 'B'), (2, 'A'), (2, 'B')]
```

---

<a id="68-permutations"></a>

# 68. `permutations()`

```python
from itertools import permutations

print(list(permutations([1, 2, 3], 2)))

# Output:
# [(1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)]
```

**▶ Console output:**
```text
[(1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)]
```

---

<a id="69-combinations"></a>

# 69. `combinations()`

```python
from itertools import combinations

print(list(combinations([1, 2, 3], 2)))

# Output:
# [(1, 2), (1, 3), (2, 3)]
```

**▶ Console output:**
```text
[(1, 2), (1, 3), (2, 3)]
```

These are useful when the generated size is manageable.

---

<a id="70-accumulate"></a>

# 70. `accumulate()`

Prefix-style accumulation.

```python
from itertools import accumulate

nums = [1, 2, 3, 4]

print(list(accumulate(nums)))

# Output: [1, 3, 6, 10]
```

**▶ Console output:**
```text
[1, 3, 6, 10]
```

With multiplication:

```python
import operator
from itertools import accumulate

print(list(accumulate([1, 2, 3, 4], operator.mul)))

# Output: [1, 2, 6, 24]
```

**▶ Console output:**
```text
[1, 2, 6, 24]
```

---

<a id="71-groupby"></a>

# 71. `groupby()`

Groups **consecutive** equal keys, so sort first when grouping globally.

```python
from itertools import groupby

nums = [1, 1, 2, 2, 2, 3]

groups = [
    (key, len(list(group)))
    for key, group in groupby(nums)
]

print(groups)

# Output: [(1, 2), (2, 3), (3, 1)]
```

**▶ Console output:**
```text
[(1, 2), (2, 3), (3, 1)]
```

---

<a id="part-r--functools"></a>

# PART R — `functools`

<a id="72-lru_cache"></a>

# 72. `lru_cache`

Already used for DP; remember:

```python
from functools import lru_cache

@lru_cache(None)
def solve(state):
    ...

# Result: Defines solve; definitions alone do not print a result.
```

It automatically memoizes function results.

---

<a id="73-cache"></a>

# 73. `cache`

For simple memoization:

```python
from functools import cache

@cache
def fib(n):
    if n <= 1:
        return n

    return fib(n - 1) + fib(n - 2)

# Result: Defines fib; definitions alone do not print a result.
```

*Sample:* `print(fib(50))` added (instant thanks to the cache).

**▶ Console output:**
```text
12586269025
```

---

<a id="74-reduce"></a>

# 74. `reduce()`

Combines values into one result.

```python
from functools import reduce
import operator

nums = [1, 2, 3, 4]

product = reduce(operator.mul, nums, 1)

print(product)

# Output: 24
```

**▶ Console output:**
```text
24
```

Usually prefer `sum()`, loops, or comprehensions when they are clearer.

---

<a id="part-s--exception-handling-missing-details"></a>

# PART S — EXCEPTION HANDLING: MISSING DETAILS

<a id="75-multiple-exceptions"></a>

# 75. Multiple Exceptions

```python
try:
    x = int(input())
    result = 10 / x

except ValueError:
    print("Invalid integer")

except ZeroDivisionError:
    print("Cannot divide by zero")

# Result: Reads the specified input; conversion/unpacking requires valid values of the expected shape.
```

*Sample:* the program was run twice.

**▶ Console output — run 1, typed `abc`:**
```text
abc
Invalid integer
```

**▶ Console output — run 2, typed `0`:**
```text
0
Cannot divide by zero
```

Avoid catching every error blindly:

```python
# Avoid catching broadly unless you can handle or re-raise the failure:
try:
    int("bad")
except Exception:
    raise
# Result: Re-raises ValueError; a bare except clause alone is not a complete program.
```

**▶ Console output:**
```text
Traceback (most recent call last):
  File "main.py", line 3, in <module>
    int("bad")
    ~~~^^^^^^^
ValueError: invalid literal for int() with base 10: 'bad'
```

(The bare `raise` re-raises the original `ValueError`, so the program stops with this traceback.)

Catch the specific exception you expect.

---

<a id="76-custom-exception"></a>

# 76. Custom Exception

```python
class InvalidAgeError(Exception):
    pass


def check_age(age):
    if age < 0:
        raise InvalidAgeError("Age cannot be negative")

check_age(-1)

# Expected error: InvalidAgeError: Age cannot be negative
```

**▶ Console output:**
```text
Traceback (most recent call last):
  File "main.py", line 9, in <module>
    check_age(-1)
    ~~~~~~~~~^^^^
  File "main.py", line 7, in check_age
    raise InvalidAgeError("Age cannot be negative")
InvalidAgeError: Age cannot be negative
```

Custom exceptions are useful when a program needs meaningful application-specific errors.

---

<a id="part-t--advanced-python-collection-techniques"></a>

# PART T — ADVANCED PYTHON COLLECTION TECHNIQUES

<a id="77-dictionary-with-setdefault"></a>

# 77. Dictionary with `setdefault`

Useful for grouping:

```python
groups = {}

data = [
    ("fruit", "apple"),
    ("fruit", "mango"),
    ("color", "red")
]

for key, value in data:
    groups.setdefault(key, []).append(value)

print(groups)

# Output:
# {'fruit': ['apple', 'mango'], 'color': ['red']}
```

**▶ Console output:**
```text
{'fruit': ['apple', 'mango'], 'color': ['red']}
```

`defaultdict(list)` is generally cleaner for this pattern.

---

<a id="78-sorting-with-multiple-keys"></a>

# 78. Sorting with Multiple Keys

```python
students = [
    ("A", 80),
    ("B", 90),
    ("C", 80)
]

students.sort(key=lambda x: (-x[1], x[0]))

print(students)

# Output: [('B', 90), ('A', 80), ('C', 80)]
```

**▶ Console output:**
```text
[('B', 90), ('A', 80), ('C', 80)]
```

Meaning:

```text
marks → descending
name  → ascending
```

---

<a id="79-operatoritemgetter"></a>

# 79. `operator.itemgetter`

Often cleaner for sorting tuples:

```python
from operator import itemgetter

students = [
    ("A", 80),
    ("B", 90),
    ("C", 70)
]

students.sort(key=itemgetter(1))

print(students)

# Output: [('C', 70), ('A', 80), ('B', 90)]
```

**▶ Console output:**
```text
[('C', 70), ('A', 80), ('B', 90)]
```

---

<a id="part-u--python-equivalents-of-common-stl-structures"></a>

# PART U — PYTHON EQUIVALENTS OF COMMON STL STRUCTURES

<a id="80-c-stl--python-mapping"></a>

# 80. C++ STL → Python Mapping

| C++ STL | Python |
|---|---|
| `vector` | `list` |
| `array` | `list` |
| `string` | `str` |
| `stack` | `list` |
| `queue` | `collections.deque` |
| `priority_queue` | `heapq` |
| `set` | `set` |
| `unordered_set` | `set` |
| `map` | `dict` |
| `unordered_map` | `dict` |
| `multiset` | `Counter` / sorted approach |
| `multimap` | `dict[key] → list` / `defaultdict(list)` |
| `pair` | `tuple` |
| `tuple` | `tuple` |
| `lower_bound` | `bisect_left` |
| `upper_bound` | `bisect_right` |
| `sort` | `list.sort()` / `sorted()` |

---

<a id="81-python-equivalent-of-pair"></a>

# 81. Python Equivalent of `pair`

```python
point = (10, 20)

x, y = point

print(x, y)

# Output: 10 20
```

**▶ Console output:**
```text
10 20
```

---

<a id="82-python-equivalent-of-vectorvectorint"></a>

# 82. Python Equivalent of `vector<vector<int>>`

```python
matrix = [[0] * 3 for _ in range(4)]

print(matrix)

# Output:
# [[0, 0, 0], [0, 0, 0], [0, 0, 0], [0, 0, 0]]
```

**▶ Console output:**
```text
[[0, 0, 0], [0, 0, 0], [0, 0, 0], [0, 0, 0]]
```

---

<a id="83-python-equivalent-of-multiset"></a>

# 83. Python Equivalent of `multiset`

Python has **no built-in sorted multiset** in the standard library.

For frequency operations:

```python
from collections import Counter

ms = Counter([2, 2, 3, 5])

ms[2] += 1
ms[3] -= 1

print(ms)

# Output: Counter({2: 3, 5: 1, 3: 0})
```

**▶ Console output:**
```text
Counter({2: 3, 5: 1, 3: 0})
```

For simply counting occurrences, `Counter` is the correct standard-library choice.

For dynamically maintaining **sorted values**, Python's standard library does not provide a direct `multiset` equivalent; `bisect` + list can be used for smaller workloads.

---

<a id="part-v--important-missing-dsa-patterns"></a>

# PART V — IMPORTANT MISSING DSA PATTERNS

<a id="84-fast-input"></a>

# 84. Fast Input

For very large input, use:

```python
import sys

input = sys.stdin.readline

n = int(input())
nums = list(map(int, input().split()))

# Result: Reads the specified input; conversion/unpacking requires valid values of the expected shape.
```

*Sample input* (piped in with `python main.py < input.txt`): `5` on the first line and `1 2 3 4 5` on the second; `print(n, nums)` added to show the values read.

**▶ Console output:**
```text
5 [1, 2, 3, 4, 5]
```

For extremely large raw input:

```python
import sys

data = sys.stdin.buffer.read().split()

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

*Sample input* (piped in with `python main.py < input.txt`): `3` on the first line and `10 20 30` on the second; `print(data)` added.

**▶ Console output:**
```text
[b'3', b'10', b'20', b'30']
```

Then:

```python
nums = list(map(int, data))

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `data` as read by the previous example from the input `3` / `10 20 30`; `nums` entered afterwards.

**▶ Python REPL:**
```text
>>> nums = list(map(int, data))
>>> nums
[3, 10, 20, 30]
```

Useful in competitive-programming-style DSA problems.

---

<a id="85-matrix-rotation--90-clockwise"></a>

# 85. Matrix Rotation — 90° Clockwise

For a square matrix:

```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

matrix = [list(row) for row in zip(*matrix)]
matrix = [row[::-1] for row in matrix]

print(matrix)

# Output:
# [[7, 4, 1],
#  [8, 5, 2],
#  [9, 6, 3]]
```

**▶ Console output:**
```text
[[7, 4, 1], [8, 5, 2], [9, 6, 3]]
```

Pattern:

```text
transpose
   ↓
reverse each row (not the order of rows)
```

---

<a id="86-difference-array"></a>

# 86. Difference Array

Useful when many range updates are required.

For adding `value` to `[l, r]`:

```python
diff = [0] * (n + 1)

diff[l] += value
diff[r + 1] -= value

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `n = 5`; add `value = 10` to indexes `l = 1` … `r = 3`; `diff` entered afterwards.

**▶ Python REPL:**
```text
>>> diff = [0] * (n + 1)
>>> diff[l] += value
>>> diff[r + 1] -= value
>>> diff
[0, 10, 0, 0, -10, 0]
```

Recover final values using prefix sum:

```python
current = 0

for i in range(n):
    current += diff[i]
    arr[i] += current

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `arr = [1, 2, 3, 4, 5]` and the `diff` produced above (`[0, 10, 0, 0, -10, 0]`); `arr` entered afterwards.

**▶ Python REPL:**
```text
>>> current = 0
>>> for i in range(n):
...     current += diff[i]
...     arr[i] += current
...
>>> arr
[1, 12, 13, 14, 5]
```

Each range update becomes `O(1)`.

---

<a id="87-gcd-of-a-list"></a>

# 87. GCD of a List

```python
from math import gcd
from functools import reduce

nums = [12, 18, 24]

result = reduce(gcd, nums)

print(result)

# Output: 6
```

**▶ Console output:**
```text
6
```

---

<a id="88-sieve-of-eratosthenes"></a>

# 88. Sieve of Eratosthenes

Find all primes up to `n`.

```python
def sieve(n):
    prime = [True] * (n + 1)
    prime[0:2] = [False, False]

    for p in range(2, int(n ** 0.5) + 1):
        if prime[p]:
            for x in range(p * p, n + 1, p):
                prime[x] = False

    return [i for i in range(n + 1) if prime[i]]

print(sieve(20))

# Output: [2, 3, 5, 7, 11, 13, 17, 19]
```

**▶ Console output:**
```text
[2, 3, 5, 7, 11, 13, 17, 19]
```

**Time:** `O(n log log n)` approximately.

---

<a id="part-w--advanced-tree-structures"></a>

# PART W — ADVANCED TREE STRUCTURES

<a id="89-avl-tree--concept"></a>

# 89. AVL Tree — Concept

An AVL tree is a **self-balancing BST**.

For every node:

```text
balance factor = height(left) - height(right)
```

Valid:

```text
-1, 0, +1
```

Rotations restore balance:

```text
LL → right rotation
RR → left rotation
LR → left + right rotation
RL → right + left rotation
```

The key benefit:

```text
Search / Insert / Delete → O(log n)
```

For practical Python DSA, understanding the rotation patterns is more important than memorizing a large implementation unless your syllabus specifically requires AVL implementation.

---



<a id="one-concrete-rotation"></a>

### One concrete rotation

```python
class AVLNode:
    def __init__(self, value, left=None, right=None):
        self.value, self.left, self.right = value, left, right

def rotate_right(root):
    promoted = root.left
    root.left = promoted.right
    promoted.right = root
    return promoted

root = AVLNode(3, AVLNode(2, AVLNode(1)))
root = rotate_right(root)
print(root.value, root.left.value, root.right.value)
# Output: 2 1 3. The LL-heavy shape is balanced without changing sorted key order.
```

**▶ Console output:**
```text
2 1 3
```

A right rotation requires a left child. An LR case first rotates that child left; RR/RL mirror these operations. A full AVL insertion/deletion must recompute balance along the search path. If heights are cached, update the demoted node before the promoted node. This example demonstrates the rotation rather than claiming a complete AVL implementation.

<a id="90-segment-tree--concept"></a>

# 90. Segment Tree — Concept

A Segment Tree supports range queries and updates efficiently.

Typical operations:

```text
Build      → O(n)
Range query → O(log n)
Update      → O(log n)
```

Useful for:

- range sum
- range minimum
- range maximum
- dynamic range updates

A common iterative segment tree implementation:

```python
class SegmentTree:
    def __init__(self, nums):
        n = len(nums)
        self.n = n
        self.tree = [0] * (2 * n)

        for i in range(n):
            self.tree[n + i] = nums[i]

        for i in range(n - 1, 0, -1):
            self.tree[i] = self.tree[2 * i] + self.tree[2 * i + 1]

    def update(self, pos, value):
        pos += self.n
        self.tree[pos] = value

        while pos > 1:
            pos //= 2
            self.tree[pos] = self.tree[2 * pos] + self.tree[2 * pos + 1]

    def query(self, left, right):
        # [left, right)
        left += self.n
        right += self.n

        result = 0

        while left < right:
            if left & 1:
                result += self.tree[left]
                left += 1

            if right & 1:
                right -= 1
                result += self.tree[right]

            left //= 2
            right //= 2

        return result


st = SegmentTree([1, 2, 3, 4])

print(st.query(1, 4))

# Output: 9
```

**▶ Console output:**
```text
9
```

---

<a id="part-x--fenwick-tree--bit"></a>

# PART X — FENWICK TREE / BIT

<a id="91-fenwick-tree"></a>

# 91. Fenwick Tree

Also called **Binary Indexed Tree (BIT)**.

Useful for:

- prefix sums
- point updates
- frequency counting

Operations:

```text
Update → O(log n)
Query  → O(log n)
```

Basic implementation:

```python
class Fenwick:
    def __init__(self, n):
        self.bit = [0] * (n + 1)

    def update(self, i, delta):
        if not 1 <= i < len(self.bit):
            raise IndexError("Fenwick update index outside 1..n")
        while i < len(self.bit):
            self.bit[i] += delta
            i += i & -i

    def query(self, i):
        if not 0 <= i < len(self.bit):
            raise IndexError("Fenwick prefix index outside 0..n")
        result = 0

        while i > 0:
            result += self.bit[i]
            i -= i & -i

        return result


bit = Fenwick(5)

bit.update(1, 10)
bit.update(2, 20)
bit.update(3, 30)

print(bit.query(3))

# Output: 60
```

**▶ Console output:**
```text
60
```

Important bit trick:

```text
i & -i
```

extracts the lowest set bit.

---



<a id="one-based-indices-and-half-open-ranges"></a>

### One-based indices and half-open ranges

```python
# Uses Fenwick from this section.
bit = Fenwick(3)
bit.update(1, 4)
bit.update(3, 2)
print(bit.query(0), bit.query(3))
# Output: 0 6. Updates require 1 <= index <= n; prefix queries allow 0 <= index <= n.
```

*Sample:* the `Fenwick` class from the previous example.

**▶ Console output:**
```text
0 6
```

An update at zero never advances because 0 & -0 equals zero, so the corrected implementations reject it. A segment-tree query uses [left,right): query(2,2) returns zero, and query(0,n) covers the full array. Point updates require 0 <= index < n; an empty tree has no valid update. Distinguish add-delta Fenwick updates from set-value segment-tree updates.

<a id="part-y--shortest-path-pattern-selection"></a>

# PART Y — SHORTEST PATH PATTERN SELECTION

<a id="92-which-shortest-path-algorithm"></a>

# 92. Which Shortest-Path Algorithm?

```text
Unweighted graph
        ↓
       BFS

Weighted, non-negative edges
        ↓
     Dijkstra

Negative edges
        ↓
   Bellman-Ford

All-pairs shortest paths
        ↓
  Floyd-Warshall
```

This is an important algorithm-selection map.

---

<a id="part-z--graph-algorithm-selection"></a>

# PART Z — GRAPH ALGORITHM SELECTION

<a id="93-graph-problem--technique"></a>

# 93. Graph Problem → Technique

```text
Traversal
   → BFS / DFS

Connected components
   → BFS / DFS / DSU

Cycle in undirected graph
   → DFS / DSU

Topological ordering
   → Kahn / DFS

Shortest path, unweighted
   → BFS

Shortest path, non-negative weights
   → Dijkstra

Negative edge weights
   → Bellman-Ford

Minimum spanning tree
   → Kruskal / Prim

Dynamic connectivity
   → DSU
```

---

<a id="part-aa--dp-pattern-selection"></a>

# PART AA — DP PATTERN SELECTION

<a id="94-dp-thinking-shortcut"></a>

# 94. DP Thinking Shortcut

When a problem asks for:

```text
Number of ways
Minimum cost
Maximum value
Longest something
Can we achieve X?
```

check whether the problem has:

```text
Repeated states
+
Optimal/subproblem structure
```

Then consider DP.

Typical state patterns:

```text
dp[i]
dp[i][j]
dp[index][capacity]
dp[node]
dp[mask]
```

---

<a id="95-common-dp-categories"></a>

# 95. Common DP Categories

```text
1D DP
→ Fibonacci
→ Climbing stairs

Grid DP
→ Unique paths
→ Minimum path sum

Knapsack DP
→ 0/1 knapsack
→ Coin change

String DP
→ LCS
→ Edit distance

Subsequence DP
→ LIS

Tree DP
→ Maximum independent set
→ Diameter variants

Bitmask DP
→ Subset/state problems
```

---

<a id="part-ab--bitmask-dp"></a>

# PART AB — BITMASK DP

<a id="96-bitmask-for-subsets"></a>

# 96. Bitmask for Subsets

For `n` elements, an integer mask can represent a subset.

```python
nums = [10, 20, 30]

mask = 5       # 101

for i in range(len(nums)):
    if mask & (1 << i):
        print(nums[i], end=" ")

# Output: 10 30
```

**▶ Console output:**
```text
10 30 
```

Interpretation:

```text
bit = 1 → selected
bit = 0 → not selected
```

There are:

```text
2ⁿ
```

possible subsets.

---

<a id="part-ac--common-complexity-master-sheet"></a>

# PART AC — COMMON COMPLEXITY MASTER SHEET

<a id="97-algorithms"></a>

# 97. Algorithms

| Algorithm | Time |
|---|---:|
| Linear Search | O(n) |
| Binary Search | O(log n) |
| Bubble Sort | O(n²) |
| Selection Sort | O(n²) |
| Insertion Sort | O(n²) |
| Python sorting | O(n log n) |
| BFS | O(V + E) |
| DFS | O(V + E) |
| Dijkstra + heap | O((V+E) log V) |
| Bellman-Ford | O(VE) |
| Floyd-Warshall | O(V³) |
| Kruskal | O(E log E) |
| Prim + heap | O((V+E) log V) |
| DSU operation | ~O(α(n)) |
| Trie operation | O(L) |
| Segment tree query | O(log n) |
| Segment tree update | O(log n) |
| Fenwick query | O(log n) |
| Fenwick update | O(log n) |
| Sieve | O(n log log n) |

---

<a id="98-dsa-pattern-master-map"></a>

# 98. DSA Pattern Master Map

```text
ARRAY / STRING
│
├── Hash Map / Set
│   ├── Frequency
│   ├── Duplicate detection
│   └── Two Sum
│
├── Two Pointers
│   ├── Pair problems
│   └── Sorted arrays
│
├── Sliding Window
│   ├── Fixed window
│   └── Variable window
│
├── Prefix Sum
│   ├── Range sum
│   ├── Subarray sum
│   └── Difference array
│
├── Binary Search
│   ├── Sorted search
│   ├── Lower/upper bound
│   └── Search on answer
│
└── Sorting
    └── Interval problems

STACK
│
├── Parentheses
├── Next greater/smaller
├── Monotonic stack
└── Histogram

QUEUE / DEQUE
│
├── BFS
├── Sliding-window maximum
└── Level-order traversal

TREE
│
├── DFS
├── BFS
├── BST
├── LCA
├── Height
├── Diameter
├── Balanced tree
└── Trie

GRAPH
│
├── BFS / DFS
├── Components
├── Cycle detection
├── Topological sort
├── Dijkstra
├── Bellman-Ford
├── Floyd-Warshall
├── MST
│   ├── Kruskal
│   └── Prim
└── DSU

RECURSION
│
└── Backtracking
    ├── Subsets
    ├── Permutations
    ├── Combinations
    └── Constraint problems

OPTIMIZATION
│
├── Greedy
└── Dynamic Programming
    ├── 1D
    ├── 2D
    ├── Knapsack
    ├── Strings
    ├── Trees
    └── Bitmask
```

---

<a id="final-python--dsa-rapid-memory-sheet"></a>

# FINAL PYTHON + DSA RAPID MEMORY SHEET

<a id="python--dsa-toolkit"></a>

## Python → DSA toolkit

```python
# Hashing
set()
dict()
Counter()

# Queue / Deque
from collections import deque

# Grouping
from collections import defaultdict

# Heap
import heapq

# Binary search
import bisect

# DP memoization
from functools import cache, lru_cache

# Combinations / permutations
from itertools import combinations, permutations

# Prefix accumulation
from itertools import accumulate

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

<a id="bit-tricks"></a>

## Bit tricks

```python
n & 1                  # odd?
n & (n - 1)            # remove lowest set bit
(n >> i) & 1           # check bit i
n | (1 << i)           # set bit i
n & ~(1 << i)          # clear bit i
n ^ (1 << i)           # toggle bit i
x ^ x                  # 0
x ^ 0                  # x

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `n = 12` (`0b1100`), `i = 1`, `x = 7`.

**▶ Python REPL:**
```text
>>> n & 1                  # odd?
0
>>> n & (n - 1)            # remove lowest set bit
8
>>> (n >> i) & 1           # check bit i
0
>>> n | (1 << i)           # set bit i
14
>>> n & ~(1 << i)          # clear bit i
12
>>> n ^ (1 << i)           # toggle bit i
14
>>> x ^ x                  # 0
0
>>> x ^ 0                  # x
7
```

<a id="core-dsa-choices"></a>

## Core DSA choices

```text
Fast membership       → set
Key-value lookup      → dict
Frequency             → Counter
Grouping              → defaultdict
Stack                 → list
Queue                 → deque
Priority queue        → heapq
Sorted insertion      → bisect
Prefix/range sums      → prefix sum
Repeated range update → difference array
Connectivity           → DSU
Prefix strings         → Trie
Range queries          → Segment Tree / Fenwick Tree
```

<a id="algorithm-choices"></a>

## Algorithm choices

```text
Unsorted search       → Linear Search
Sorted search         → Binary Search
Unweighted shortest   → BFS
Weighted ≥ 0          → Dijkstra
Negative weights      → Bellman-Ford
All-pairs shortest    → Floyd-Warshall
Connectivity          → DFS/BFS/DSU
MST                   → Kruskal/Prim
Dependencies          → Topological Sort
All subsets           → Backtracking / bitmask
Optimization          → DP / Greedy
Next greater          → Monotonic Stack
Window maximum        → Monotonic Deque
```






<a id="python--dsa--quick-revision-new--insufficiently-covered-material"></a>

# Python + DSA — Quick Revision: New / Insufficiently Covered Material


---

<a id="1-python-fundamentals--core-collections"></a>

## 1. Python Fundamentals / Core Collections

### Python Fundamentals (repeated)

### Lists / Tuples / Sets / Dictionaries (repeated)

### Strings (repeated)

### Input / Output (repeated)

### Conditions / Loops / Functions (repeated)

### Recursion (repeated)

---

<a id="2-python-standard-library--dsa-focused"></a>

# 2. Python Standard Library — DSA-Focused

<a id="counter"></a>

## `Counter`

`Counter` is Python's convenient **frequency-map / multiset-like** structure.

```python
from collections import Counter

nums = [1, 2, 2, 3, 3, 3]

freq = Counter(nums)

print(freq)
print(freq[2])
print(freq.most_common(2))

# Output:
# Counter({3: 3, 2: 2, 1: 1})
# 2
# [(3, 3), (2, 2)]
```

**▶ Console output:**
```text
Counter({3: 3, 2: 2, 1: 1})
2
[(3, 3), (2, 2)]
```

Useful methods:

```python
c = Counter("aabbc")

print(c["a"])             # Output: 2
print(c.most_common())    # Output: [('a', 2), ('b', 2), ('c', 1)]
print(list(c.elements())) # Output: ['a', 'a', 'b', 'b', 'c']
```

*Sample:* `from collections import Counter` (imported in the previous example).

**▶ Console output:**
```text
2
[('a', 2), ('b', 2), ('c', 1)]
['a', 'a', 'b', 'b', 'c']
```

### Counter as a Multiset

```python
from collections import Counter

a = Counter([1, 1, 2, 3])
b = Counter([1, 2, 2])

print(a + b)
print(a - b)

# Output:
# Counter({1: 3, 2: 3, 3: 1})
# Counter({1: 1, 3: 1})
```

**▶ Console output:**
```text
Counter({1: 3, 2: 3, 3: 1})
Counter({1: 1, 3: 1})
```

**Typical use:** frequency counting, anagram checking, duplicate counting, multiset operations.

---

<a id="defaultdict"></a>

## `defaultdict`

Avoids repeatedly checking whether a key exists.

```python
from collections import defaultdict

graph = defaultdict(list)

graph[1].append(2)
graph[1].append(3)

print(graph)
# Output: defaultdict(<class 'list'>, {1: [2, 3]})
```

**▶ Console output:**
```text
defaultdict(<class 'list'>, {1: [2, 3]})
```

Frequency map:

```python
from collections import defaultdict

freq = defaultdict(int)

for x in [1, 2, 2, 3]:
    freq[x] += 1

print(dict(freq))
# Output: {1: 1, 2: 2, 3: 1}
```

**▶ Console output:**
```text
{1: 1, 2: 2, 3: 1}
```

Grouping:

```python
groups = defaultdict(list)

for name, department in [("A", "CS"), ("B", "IT"), ("C", "CS")]:
    groups[department].append(name)

print(dict(groups))
# Output: {'CS': ['A', 'C'], 'IT': ['B']}
```

*Sample:* `from collections import defaultdict` (imported in the previous example).

**▶ Console output:**
```text
{'CS': ['A', 'C'], 'IT': ['B']}
```

---

<a id="deque"></a>

## `deque`

Use `deque` when you need efficient operations from **both ends**.

See [73. `deque`](#73-deque) for the identical example.

Important operations:

| Operation | Complexity |
|---|---:|
| `append()` | O(1) |
| `appendleft()` | O(1) |
| `pop()` | O(1) |
| `popleft()` | O(1) |

### Queue

```python
from collections import deque

q = deque()

q.append(10)
q.append(20)

print(q.popleft())
print(q.popleft())

# Output:
# 10
# 20
```

**▶ Console output:**
```text
10
20
```

### Fixed-size deque

```python
from collections import deque

d = deque(maxlen=3)

for x in range(5):
    d.append(x)

print(d)
# Output: deque([2, 3, 4], maxlen=3)
```

**▶ Console output:**
```text
deque([2, 3, 4], maxlen=3)
```

(A deque created with `maxlen` also shows `maxlen=3` when printed.)

---

<a id="heapq--priority-queue"></a>

## `heapq` — Priority Queue

Python's `heapq` provides a **min-heap**.

```python
import heapq

heap = [5, 2, 8, 1]

heapq.heapify(heap)

print(heapq.heappop(heap))

heapq.heappush(heap, 3)

print(heap)

# Output:
# 1
# [2, 3, 8, 5]
```

**▶ Console output:**
```text
1
[2, 3, 8, 5]
```

### Max-Heap

Before Python 3.14, store negatives for a portable max-heap pattern; Python 3.14+ also has public max-heap functions.

```python
import heapq

heap = [-5, -2, -8]
heapq.heapify(heap)

print(-heapq.heappop(heap))

# Output: 8
```

**▶ Console output:**
```text
8
```

### `nsmallest()` / `nlargest()`

```python
import heapq

nums = [7, 2, 9, 1, 5]

print(heapq.nsmallest(2, nums))
print(heapq.nlargest(2, nums))

# Output:
# [1, 2]
# [9, 7]
```

**▶ Console output:**
```text
[1, 2]
[9, 7]
```

**Complexity:**  
`heappush/heappop`: `O(log n)`  
`heapify`: `O(n)`

---

<a id="bisect"></a>

## `bisect`

Useful for **binary search in sorted lists**.

```python
from bisect import bisect_left, bisect_right

nums = [1, 2, 2, 2, 4, 5]

print(bisect_left(nums, 2))
print(bisect_right(nums, 2))

# Output:
# 1
# 4
```

**▶ Console output:**
```text
1
4
```

- `bisect_left` → first valid position
- `bisect_right` → position after the last occurrence

### Insert while maintaining sorted order

```python
from bisect import insort

nums = [1, 3, 5]

insort(nums, 4)

print(nums)
# Output: [1, 3, 4, 5]
```

**▶ Console output:**
```text
[1, 3, 4, 5]
```

---

<a id="itertools"></a>

## `itertools`

Useful for generating combinations/permutations.

```python
from itertools import permutations, combinations

print(list(permutations([1, 2, 3], 2)))
print(list(combinations([1, 2, 3], 2)))

# Output:
# [(1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)]
# [(1, 2), (1, 3), (2, 3)]
```

**▶ Console output:**
```text
[(1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)]
[(1, 2), (1, 3), (2, 3)]
```

Other useful utilities:

See [70. `accumulate()`](#70-accumulate) for the identical example.

---

<a id="functools"></a>

## `functools`

### Memoization with `lru_cache`

See [17. Memoization](#17-memoization) for the identical example.

This is particularly useful for **DP / recursion with overlapping states**.

---

<a id="3-maths--number-theory-for-dsa"></a>

# 3. Maths / Number Theory for DSA

<a id="prime-number--efficient-check"></a>

## Prime Number — Efficient Check

A number `n` only needs to be checked up to `√n`.

```python
from math import isqrt

def is_prime(n):
    if n < 2:
        return False

    for i in range(2, isqrt(n) + 1):
        if n % i == 0:
            return False

    return True

print(is_prime(17))
print(is_prime(18))

# Output:
# True
# False
```

**▶ Console output:**
```text
True
False
```

**Time:** `O(√n)`  
**Space:** `O(1)`

---

<a id="sieve-of-eratosthenes"></a>

## Sieve of Eratosthenes

Find **all primes up to `n`** efficiently.

```python
def sieve(n):
    prime = [True] * (n + 1)

    if n >= 0:
        prime[0] = False
    if n >= 1:
        prime[1] = False

    for p in range(2, int(n ** 0.5) + 1):
        if prime[p]:
            for multiple in range(p * p, n + 1, p):
                prime[multiple] = False

    return [i for i in range(n + 1) if prime[i]]

print(sieve(20))

# Output: [2, 3, 5, 7, 11, 13, 17, 19]
```

**▶ Console output:**
```text
[2, 3, 5, 7, 11, 13, 17, 19]
```

**Time:** `O(n log log n)`  
**Space:** `O(n)`

---

<a id="gcd--euclids-algorithm"></a>

## GCD — Euclid's Algorithm

```python
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a

print(gcd(48, 18))
# Output: 6
```

**▶ Console output:**
```text
6
```

Python also provides:

```python
from math import gcd

print(gcd(48, 18))
# Output: 6
```

**▶ Console output:**
```text
6
```

**Time:** `O(log(min(a,b)))`  
**Space:** `O(1)`

---

<a id="lcm"></a>

## LCM

Formula:

`LCM(a,b) = |a × b| / GCD(a,b)`

```python
from math import gcd

def lcm(a, b):
    if a == 0 or b == 0:
        return 0
    return abs(a // gcd(a, b) * b)

print(lcm(12, 18))
# Output: 36
```

**▶ Console output:**
```text
36
```

Use `a // gcd(a,b) * b` rather than `a*b // gcd(...)` to reduce intermediate size.

---

<a id="print-all-divisors"></a>

## Print All Divisors

Only iterate up to `√n`.

```python
from math import isqrt

def divisors(n):
    result = []

    for i in range(1, isqrt(n) + 1):
        if n % i == 0:
            result.append(i)

            if i != n // i:
                result.append(n // i)

    return sorted(result)

print(divisors(36))
# Output: [1, 2, 3, 4, 6, 9, 12, 18, 36]
```

**▶ Console output:**
```text
[1, 2, 3, 4, 6, 9, 12, 18, 36]
```

**Time:** `O(√n)` plus sorting.

---

<a id="prime-factorisation"></a>

## Prime Factorisation

Repeatedly divide by prime factors.

```python
def prime_factors(n):
    factors = []

    d = 2

    while d * d <= n:
        while n % d == 0:
            factors.append(d)
            n //= d

        d += 1

    if n > 1:
        factors.append(n)

    return factors

print(prime_factors(84))
# Output: [2, 2, 3, 7]
```

**▶ Console output:**
```text
[2, 2, 3, 7]
```

---

<a id="prime-factors--unique-only"></a>

## Prime Factors — Unique Only

```python
def unique_prime_factors(n):
    factors = []

    d = 2

    while d * d <= n:
        if n % d == 0:
            factors.append(d)

            while n % d == 0:
                n //= d

        d += 1

    if n > 1:
        factors.append(n)

    return factors

print(unique_prime_factors(84))
# Output: [2, 3, 7]
```

**▶ Console output:**
```text
[2, 3, 7]
```

---

<a id="smallest-prime-factor--spf"></a>

## Smallest Prime Factor — SPF

SPF is useful when you need to factorise **many numbers efficiently**.

```python
def build_spf(n):
    spf = list(range(n + 1))

    if n >= 1:
        spf[1] = 1

    for i in range(2, int(n ** 0.5) + 1):
        if spf[i] == i:
            for j in range(i * i, n + 1, i):
                if spf[j] == j:
                    spf[j] = i

    return spf

spf = build_spf(100)  # Must cover the later query n=84.

n = 84
factors = []

while n > 1:
    factors.append(spf[n])
    n //= spf[n]

print(factors)
# Output: [2, 2, 3, 7]
```

**▶ Console output:**
```text
[2, 2, 3, 7]
```

**Build:** `O(n log log n)` approximately  
**Each factorisation:** proportional to number of prime factors.

---

<a id="armstrong-number"></a>

## Armstrong Number

For an `m`-digit number:

`sum(each digit^m) == original number`

```python
def is_armstrong(n):
    digits = str(n)
    power = len(digits)

    total = sum(int(d) ** power for d in digits)

    return total == n

print(is_armstrong(153))
print(is_armstrong(154))

# Output:
# True
# False
```

**▶ Console output:**
```text
True
False
```

---

<a id="modular-arithmetic"></a>

## Modular Arithmetic

Always reduce large values using `%`.

Useful properties:

```text
(a + b) % m = ((a % m) + (b % m)) % m
(a * b) % m = ((a % m) * (b % m)) % m
```

Python:

```python
print((10 + 15) % 7)
print((10 * 15) % 7)

# Output:
# 4
# 3
```

**▶ Console output:**
```text
4
3
```

### Modular exponentiation

Python has built-in efficient modular power:

```python
print(pow(2, 10, 1000))
# Output: 24
```

**▶ Console output:**
```text
24
```

`pow(a, b, m)` computes:

`a^b mod m`

without unnecessarily constructing the entire huge `a^b`.

---

<a id="fast--binary-exponentiation"></a>

## Fast / Binary Exponentiation

Compute `a^n` in `O(log n)`.

```python
def fast_power(a, n):
    result = 1

    while n > 0:
        if n & 1:
            result *= a

        a *= a
        n >>= 1

    return result

print(fast_power(2, 10))
# Output: 1024
```

**▶ Console output:**
```text
1024
```

### Modular Fast Exponentiation

```python
def mod_power(a, n, mod):
    if mod <= 0 or n < 0:
        raise ValueError("Require positive modulus and nonnegative exponent")
    result = 1 % mod
    a %= mod

    while n > 0:
        if n & 1:
            result = (result * a) % mod

        a = (a * a) % mod
        n >>= 1

    return result

print(mod_power(2, 10, 1000))
# Output: 24
```

**▶ Console output:**
```text
24
```

**Time:** `O(log n)`  
**Space:** `O(1)`

---

<a id="integer-square-root"></a>

## Integer Square Root

Avoid floating-point precision issues.

```python
from math import isqrt

print(isqrt(20))
print(isqrt(25))

# Output:
# 4
# 5
```

**▶ Console output:**
```text
4
5
```

`isqrt(n)` gives `⌊√n⌋`.

### Binary Search Square Root

```python
def integer_sqrt(n):
    low, high = 0, n
    answer = 0

    while low <= high:
        mid = (low + high) // 2

        if mid * mid <= n:
            answer = mid
            low = mid + 1
        else:
            high = mid - 1

    return answer

print(integer_sqrt(20))
# Output: 4
```

**▶ Console output:**
```text
4
```

**Time:** `O(log n)`.

---

<a id="useful-maths-utilities"></a>

## Useful Maths Utilities

```python
from math import gcd, lcm, factorial, isqrt

print(gcd(12, 18))       # Output: 6
print(lcm(12, 18))       # Output: 36
print(factorial(5))      # Output: 120
print(isqrt(17))         # Output: 4
```

**▶ Console output:**
```text
6
36
120
4
```

---

<a id="4-bitwise-operators--bit-manipulation"></a>

# 4. Bitwise Operators & Bit Manipulation

Bit operations work directly on binary representation.

| Operator | Meaning |
|---|---|
| `&` | AND |
| `\|` | OR |
| `^` | XOR |
| `~` | NOT |
| `<<` | left shift |
| `>>` | right shift |

```python
a = 5       # 101
b = 3       # 011

print(a & b)
print(a | b)
print(a ^ b)
print(a << 1)
print(a >> 1)

# Output:
# 1
# 7
# 6
# 10
# 2
```

**▶ Console output:**
```text
1
7
6
10
2
```

---

<a id="check-odd--even"></a>

## Check Odd / Even

```python
n = 7

print(n & 1)
# Output: 1
```

**▶ Console output:**
```text
1
```

`1` → odd  
`0` → even

---

<a id="check-the-k-th-bit"></a>

## Check the k-th Bit

```python
n = 10       # 1010
k = 1

print((n >> k) & 1)
# Output: 1
```

**▶ Console output:**
```text
1
```

---

<a id="set-the-k-th-bit"></a>

## Set the k-th Bit

```python
n = 8         # 1000
k = 1

n = n | (1 << k)

print(n)
# Output: 10
```

**▶ Console output:**
```text
10
```

---

<a id="clear-the-k-th-bit"></a>

## Clear the k-th Bit

```python
n = 10        # 1010
k = 1

n = n & ~(1 << k)

print(n)
# Output: 8
```

**▶ Console output:**
```text
8
```

---

<a id="toggle-the-k-th-bit"></a>

## Toggle the k-th Bit

```python
n = 10
k = 1

n = n ^ (1 << k)

print(n)
# Output: 8
```

**▶ Console output:**
```text
8
```

---

<a id="check-power-of-2"></a>

## Check Power of 2

For positive `n`:

```python
def is_power_of_two(n):
    return n > 0 and (n & (n - 1)) == 0

print(is_power_of_two(16))
print(is_power_of_two(18))

# Output:
# True
# False
```

**▶ Console output:**
```text
True
False
```

---

<a id="remove-lowest-set-bit"></a>

## Remove Lowest Set Bit

```python
n = 12       # 1100

n = n & (n - 1)

print(n)
# Output: 8
```

**▶ Console output:**
```text
8
```

---

<a id="count-set-bits"></a>

## Count Set Bits

```python
n = 13       # 1101

print(n.bit_count())
# Output: 3
```

**▶ Console output:**
```text
3
```

Manual pattern:

```python
def count_bits(n):
    count = 0

    while n:
        n &= n - 1
        count += 1

    return count

print(count_bits(13))
# Output: 3
```

**▶ Console output:**
```text
3
```

**Time:** `O(number of set bits)`.

---

<a id="xor-properties"></a>

## XOR Properties

The most important properties:

```text
x ^ x = 0
x ^ 0 = x
x ^ y ^ y = x
```

### Find the Single Number

Every other number occurs twice.

```python
nums = [4, 1, 2, 1, 2]

answer = 0

for x in nums:
    answer ^= x

print(answer)
# Output: 4
```

**▶ Console output:**
```text
4
```

**Time:** `O(n)`  
**Space:** `O(1)`

---

<a id="find-two-unique-numbers"></a>

## Find Two Unique Numbers

All others occur twice.

```python
nums = [1, 2, 1, 3, 2, 5]

xor_all = 0

for x in nums:
    xor_all ^= x

mask = xor_all & -xor_all

a = b = 0

for x in nums:
    if x & mask:
        a ^= x
    else:
        b ^= x

print(sorted([a, b]))
# Output: [3, 5]
```

**▶ Console output:**
```text
[3, 5]
```

---

<a id="5-common-dsa-patterns"></a>

# 5. Common DSA Patterns

<a id="prefix-sum"></a>

## Prefix Sum

```python
nums = [2, 4, 1, 3]

prefix = [0]

for x in nums:
    prefix.append(prefix[-1] + x)

print(prefix)
print(prefix[4] - prefix[1])

# Output:
# [0, 2, 6, 7, 10]
# 8
```

**▶ Console output:**
```text
[0, 2, 6, 7, 10]
8
```

Range sum `[l, r]`:

```python
range_sum = prefix[r + 1] - prefix[l]

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `prefix = [0, 2, 6, 7, 10]` (from `nums = [2, 4, 1, 3]` above), `l, r = 1, 3`; `range_sum` entered afterwards.

**▶ Python REPL:**
```text
>>> range_sum = prefix[r + 1] - prefix[l]
>>> range_sum
8
```

---

<a id="difference-array"></a>

## Difference Array

Useful for many **range updates**.

```python
n = 5
diff = [0] * (n + 1)

# Add 3 to indices 1..3
diff[1] += 3
diff[4] -= 3

arr = [0] * n
current = 0

for i in range(n):
    current += diff[i]
    arr[i] = current

print(arr)
# Output: [0, 3, 3, 3, 0]
```

**▶ Console output:**
```text
[0, 3, 3, 3, 0]
```

---

<a id="two-pointers"></a>

## Two Pointers

Common for sorted arrays / pair problems.

```python
nums = [1, 2, 3, 4, 6]
target = 6

left, right = 0, len(nums) - 1

while left < right:
    total = nums[left] + nums[right]

    if total == target:
        print(nums[left], nums[right])
        break
    elif total < target:
        left += 1
    else:
        right -= 1

# Output: 2 4
```

**▶ Console output:**
```text
2 4
```

---

<a id="sliding-window"></a>

## Sliding Window

```python
nums = [2, 1, 5, 1, 3, 2]
k = 3

window = sum(nums[:k])
best = window

for right in range(k, len(nums)):
    window += nums[right] - nums[right - k]
    best = max(best, window)

print(best)
# Output: 9
```

**▶ Console output:**
```text
9
```

---

<a id="monotonic-stack"></a>

## Monotonic Stack

Useful for **next greater/smaller element**, histogram problems, etc.

```python
nums = [2, 1, 2, 4, 3]
answer = [-1] * len(nums)
stack = []

for i, x in enumerate(nums):
    while stack and nums[stack[-1]] < x:
        answer[stack.pop()] = x

    stack.append(i)

print(answer)
# Output: [4, 2, 4, -1, -1]
```

**▶ Console output:**
```text
[4, 2, 4, -1, -1]
```

**Time:** `O(n)` because every element enters/leaves the stack at most once.

---

<a id="monotonic-deque--sliding-window-maximum"></a>

## Monotonic Deque — Sliding Window Maximum

```python
from collections import deque

nums = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3

dq = deque()
answer = []

for i, x in enumerate(nums):
    while dq and dq[0] <= i - k:
        dq.popleft()

    while dq and nums[dq[-1]] <= x:
        dq.pop()

    dq.append(i)

    if i >= k - 1:
        answer.append(nums[dq[0]])

print(answer)
# Output: [3, 3, 5, 5, 6, 7]
```

**▶ Console output:**
```text
[3, 3, 5, 5, 6, 7]
```

**Time:** `O(n)`  
**Space:** `O(k)`

---

<a id="6-trees"></a>

# 6. Trees

<a id="binary-tree"></a>

## Binary Tree

Basic node structure:

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

# Result: Defines TreeNode; definitions alone do not print a result.
```

Create a tree:

```python
root = TreeNode(1)
root.left = TreeNode(2)
root.right = TreeNode(3)

print(root.val)
print(root.left.val)
print(root.right.val)

# Output:
# 1
# 2
# 3
```

*Sample:* the `TreeNode` class from the previous example.

**▶ Console output:**
```text
1
2
3
```

---

<a id="tree-traversals"></a>

## Tree Traversals

### Inorder — Left → Root → Right

```python
def inorder(root):
    if not root:
        return

    inorder(root.left)
    print(root.val, end=" ")
    inorder(root.right)

inorder(root)
# Output: 2 1 3
```

*Sample:* `root` = `TreeNode(1)` with children `2` and `3` (from the example above).

**▶ Console output:**
```text
2 1 3 
```

### Preorder — Root → Left → Right

```python
def preorder(root):
    if not root:
        return

    print(root.val, end=" ")
    preorder(root.left)
    preorder(root.right)

preorder(root)
# Output: 1 2 3
```

*Sample:* `root` = `TreeNode(1)` with children `2` and `3` (from the example above).

**▶ Console output:**
```text
1 2 3 
```

### Postorder — Left → Right → Root

```python
def postorder(root):
    if not root:
        return

    postorder(root.left)
    postorder(root.right)
    print(root.val, end=" ")

postorder(root)
# Output: 2 3 1
```

*Sample:* `root` = `TreeNode(1)` with children `2` and `3` (from the example above).

**▶ Console output:**
```text
2 3 1 
```

### Level Order — BFS

```python
from collections import deque

def level_order(root):
    if not root:
        return []

    q = deque([root])
    result = []

    while q:
        node = q.popleft()
        result.append(node.val)

        if node.left:
            q.append(node.left)

        if node.right:
            q.append(node.right)

    return result

print(level_order(root))
# Output: [1, 2, 3]
```

*Sample:* `root` = `TreeNode(1)` with children `2` and `3` (from the example above).

**▶ Console output:**
```text
[1, 2, 3]
```

**Time:** `O(n)`  
**Space:** `O(n)` worst case.

---

<a id="height-of-binary-tree"></a>

## Height of Binary Tree

```python
def height(root):
    if not root:
        return 0

    return 1 + max(height(root.left), height(root.right))

print(height(root))
# Output: 2
```

*Sample:* `root` = `TreeNode(1)` with children `2` and `3` (from the example above).

**▶ Console output:**
```text
2
```

---

<a id="diameter-of-binary-tree"></a>

## Diameter of Binary Tree

Here diameter is measured in **number of nodes**.

```python
def diameter(root):
    best = 0

    def dfs(node):
        nonlocal best

        if not node:
            return 0

        left = dfs(node.left)
        right = dfs(node.right)

        best = max(best, left + right + 1)

        return 1 + max(left, right)

    dfs(root)
    return best

print(diameter(root))
# Output: 3
```

*Sample:* `root` = `TreeNode(1)` with children `2` and `3` (from the example above).

**▶ Console output:**
```text
3
```

**Time:** `O(n)`  
**Space:** `O(h)` recursion stack.

---

<a id="lowest-common-ancestor--binary-tree"></a>

## Lowest Common Ancestor — Binary Tree

```python
def lca(root, p, q):
    if not root or root is p or root is q:
        return root

    left = lca(root.left, p, q)
    right = lca(root.right, p, q)

    if left and right:
        return root

    return left or right

# Result: Defines lca; definitions alone do not print a result.
```

*Sample:* `root = TreeNode(1, TreeNode(2, TreeNode(4), TreeNode(5)), TreeNode(3))`, `p` = node `4`, `q` = node `5`; `print(lca(root, p, q).val)` added.

**▶ Console output:**
```text
2
```

---

<a id="7-binary-search-tree--advanced-operations"></a>

# 7. Binary Search Tree — Advanced Operations

BST property:

```text
left < root < right
```

### Search

```python
def search(root, key):
    while root:
        if root.val == key:
            return root
        elif key < root.val:
            root = root.left
        else:
            root = root.right

    return None

# Result: Defines search; definitions alone do not print a result.
```

*Sample:* BST `8` → `3`, `10`; `3` → `1`, `6`; `10` → right child `14` (built with `TreeNode`); `print(search(root, 6).val)` and `print(search(root, 7))` added.

**▶ Console output:**
```text
6
None
```

**Time:** `O(h)`.

---

<a id="insert-1"></a>

## Insert

```python
def insert(root, key):
    if not root:
        return TreeNode(key)

    if key < root.val:
        root.left = insert(root.left, key)
    elif key > root.val:
        root.right = insert(root.right, key)

    return root

# Result: Defines insert; definitions alone do not print a result.
```

*Sample:* BST `8` → `3`, `10`; `3` → `1`, `6`; `10` → right child `14` (built with `TreeNode`); after `root = insert(root, 7)` the tree's values were printed in inorder (sorted) order.

**▶ Console output:**
```text
[1, 3, 6, 7, 8, 10, 14]
```

---

<a id="validate-bst"></a>

## Validate BST

Use bounds rather than checking only immediate children.

```python
def is_valid_bst(root):
    def check(node, low, high):
        if not node:
            return True

        if not low < node.val < high:
            return False

        return (
            check(node.left, low, node.val)
            and check(node.right, node.val, high)
        )

    return check(root, float("-inf"), float("inf"))

# Result: Defines is_valid_bst; definitions alone do not print a result.
```

*Sample:* BST `8` → `3`, `10`; `3` → `1`, `6`; `10` → right child `14` (built with `TreeNode`); and `bad = TreeNode(5, TreeNode(6), TreeNode(7))`; `print(is_valid_bst(root), is_valid_bst(bad))` added.

**▶ Console output:**
```text
True False
```

---

<a id="8-trie"></a>

# 8. Trie

A Trie is useful for **prefix/string searching**.

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.end = False


class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root

        for ch in word:
            node = node.children.setdefault(ch, TrieNode())

        node.end = True

    def search(self, word):
        node = self.root

        for ch in word:
            if ch not in node.children:
                return False
            node = node.children[ch]

        return node.end

# Result: Defines TrieNode, Trie; definitions alone do not print a result.
```

Usage:

```python
trie = Trie()

trie.insert("apple")

print(trie.search("apple"))
print(trie.search("app"))

# Output:
# True
# False
```

*Sample:* the `TrieNode`/`Trie` classes from the previous example.

**▶ Console output:**
```text
True
False
```

---

<a id="9-graphs"></a>

# 9. Graphs

<a id="graph-representation--adjacency-list"></a>

## Graph Representation — Adjacency List

See [121. `defaultdict` for Graphs](#121-defaultdict-for-graphs) for the identical example.

For weighted graphs:

```python
graph[u].append((v, weight))

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `graph = defaultdict(list)`, `u, v, weight = 0, 1, 5`; `graph` entered afterwards.

**▶ Python REPL:**
```text
>>> graph[u].append((v, weight))
>>> graph
defaultdict(<class 'list'>, {0: [(1, 5)]})
```

---

<a id="bfs-1"></a>

## BFS

```python
from collections import deque

def bfs(graph, start):
    q = deque([start])
    visited = {start}
    order = []

    while q:
        node = q.popleft()
        order.append(node)

        for nei in graph[node]:
            if nei not in visited:
                visited.add(nei)
                q.append(nei)

    return order

# Result: Defines bfs; definitions alone do not print a result.
```

*Sample:* `graph = {0: [1, 2], 1: [0, 3], 2: [0], 3: [1]}` (the graph from the BFS example); `print(bfs(graph, 0))` added.

**▶ Console output:**
```text
[0, 1, 2, 3]
```

**Time:** `O(V + E)`  
**Space:** `O(V)`.

---

<a id="dfs--iterative"></a>

## DFS — Iterative

```python
def dfs(graph, start):
    stack = [start]
    visited = set()
    order = []

    while stack:
        node = stack.pop()

        if node in visited:
            continue

        visited.add(node)
        order.append(node)

        for nei in reversed(graph[node]):
            if nei not in visited:
                stack.append(nei)

    return order

# Result: Defines dfs; definitions alone do not print a result.
```

*Sample:* `graph = {0: [1, 2], 1: [0, 3], 2: [0], 3: [1]}` (the graph from the BFS example); `print(dfs(graph, 0))` added.

**▶ Console output:**
```text
[0, 1, 3, 2]
```

---

<a id="connected-components"></a>

## Connected Components

```python
def count_components(graph, n):
    visited = set()
    count = 0

    for node in range(n):
        if node in visited:
            continue

        count += 1
        stack = [node]
        visited.add(node)

        while stack:
            u = stack.pop()

            for v in graph[u]:
                if v not in visited:
                    visited.add(v)
                    stack.append(v)

    return count

# Result: Defines count_components; definitions alone do not print a result.
```

*Sample:* `graph = {0: [1], 1: [0], 2: [3], 3: [2], 4: []}` (components {0, 1}, {2, 3}, {4}); `print(count_components(graph, 5))` added.

**▶ Console output:**
```text
3
```

---

<a id="cycle-detection--undirected-graph"></a>

## Cycle Detection — Undirected Graph

Track the parent.

```python
def has_cycle(graph, n):
    visited = set()

    def dfs(u, parent):
        visited.add(u)

        for v in graph[u]:
            if v not in visited:
                if dfs(v, u):
                    return True
            elif v != parent:
                return True

        return False

    for node in range(n):
        if node not in visited and dfs(node, -1):
            return True

    return False

# Result: Defines has_cycle; definitions alone do not print a result.
```

*Sample:* `triangle = {0: [1, 2], 1: [0, 2], 2: [0, 1]}` and `tree = {0: [1, 2], 1: [0, 3], 2: [0], 3: [1]}`; `print(has_cycle(triangle, 3), has_cycle(tree, 4))` added.

**▶ Console output:**
```text
True False
```

---

<a id="cycle-detection--directed-graph"></a>

## Cycle Detection — Directed Graph

Use three states:

```text
0 = unvisited
1 = currently visiting
2 = completely processed
```

```python
def has_cycle_directed(graph, n):
    state = [0] * n

    def dfs(u):
        state[u] = 1

        for v in graph[u]:
            if state[v] == 1:
                return True

            if state[v] == 0 and dfs(v):
                return True

        state[u] = 2
        return False

    return any(state[i] == 0 and dfs(i) for i in range(n))

# Result: Defines has_cycle_directed; definitions alone do not print a result.
```

*Sample:* `cyclic = {0: [1], 1: [2], 2: [0]}` and `dag = {0: [1], 1: [2], 2: []}`; `print(has_cycle_directed(cyclic, 3), has_cycle_directed(dag, 3))` added.

**▶ Console output:**
```text
True False
```

---

<a id="10-bipartite-graph"></a>

# 10. Bipartite Graph

Color each node using two colors.

```python
from collections import deque

def is_bipartite(graph, n):
    color = [-1] * n

    for start in range(n):
        if color[start] != -1:
            continue

        color[start] = 0
        q = deque([start])

        while q:
            u = q.popleft()

            for v in graph[u]:
                if color[v] == -1:
                    color[v] = color[u] ^ 1
                    q.append(v)
                elif color[v] == color[u]:
                    return False

    return True

# Result: Defines is_bipartite; definitions alone do not print a result.
```

*Sample:* a 4-cycle `square = {0: [1, 3], 1: [0, 2], 2: [1, 3], 3: [2, 0]}` and `triangle = {0: [1, 2], 1: [0, 2], 2: [0, 1]}`; `print(is_bipartite(square, 4), is_bipartite(triangle, 3))` added.

**▶ Console output:**
```text
True False
```

**Time:** `O(V + E)`.

---

<a id="11-topological-sort"></a>

# 11. Topological Sort

Only for a **DAG — Directed Acyclic Graph**.

<a id="kahns-algorithm"></a>

## Kahn's Algorithm

Uses indegree + queue.

```python
from collections import deque

def topological_sort(graph, n):
    indegree = [0] * n

    for u in graph:
        for v in graph[u]:
            indegree[v] += 1

    q = deque(i for i in range(n) if indegree[i] == 0)
    order = []

    while q:
        u = q.popleft()
        order.append(u)

        for v in graph[u]:
            indegree[v] -= 1

            if indegree[v] == 0:
                q.append(v)

    return order if len(order) == n else []

# Result: Defines topological_sort; definitions alone do not print a result.
```

*Sample:* DAG `graph = {0: [1, 2], 1: [3], 2: [3], 3: []}`; `print(topological_sort(graph, 4))` added.

**▶ Console output:**
```text
[0, 1, 2, 3]
```

**Time:** `O(V + E)`  
**Space:** `O(V)`.

---

<a id="12-shortest-paths"></a>

# 12. Shortest Paths

<a id="bfs-shortest-path--unweighted-graph"></a>

## BFS Shortest Path — Unweighted Graph

Every edge has equal cost.

```python
from collections import deque

def shortest_path(graph, start):
    dist = {start: 0}
    q = deque([start])

    while q:
        u = q.popleft()

        for v in graph[u]:
            if v not in dist:
                dist[v] = dist[u] + 1
                q.append(v)

    return dist

# Result: Defines shortest_path; definitions alone do not print a result.
```

*Sample:* `graph = {0: [1, 2], 1: [0, 3], 2: [0], 3: [1]}` (the graph from the BFS example); `print(shortest_path(graph, 0))` added.

**▶ Console output:**
```text
{0: 0, 1: 1, 2: 1, 3: 2}
```

**Time:** `O(V + E)`.

---

<a id="dijkstras-algorithm"></a>

## Dijkstra's Algorithm

Use when edge weights are **non-negative**.

```python
import heapq

def dijkstra(graph, start):
    dist = {start: 0}
    heap = [(0, start)]

    while heap:
        d, u = heapq.heappop(heap)

        if d != dist[u]:
            continue

        for v, weight in graph[u]:
            new_dist = d + weight

            if new_dist < dist.get(v, float("inf")):
                dist[v] = new_dist
                heapq.heappush(heap, (new_dist, v))

    return dist

# Result: Defines dijkstra; definitions alone do not print a result.
```

*Sample:* `graph = {0: [(1, 4), (2, 1)], 1: [(3, 1)], 2: [(1, 2), (3, 5)], 3: []}` (`(neighbor, weight)` pairs); `print(dijkstra(graph, 0))` added.

**▶ Console output:**
```text
{0: 0, 1: 3, 2: 1, 3: 4}
```

**Time:** `O((V + E) log V)` with binary heap.

---

<a id="bellman-ford"></a>

## Bellman-Ford

Useful when negative edge weights are possible.

Core relaxation:

```python
def bellman_ford(n, edges, source):
    dist = [float("inf")] * n
    dist[source] = 0

    for _ in range(n - 1):
        changed = False

        for u, v, w in edges:
            if dist[u] != float("inf") and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                changed = True

        if not changed:
            break

    return dist

# Result: Defines bellman_ford; definitions alone do not print a result.
```

*Sample:* `edges = [(0, 1, 4), (0, 2, 1), (2, 1, 2), (1, 3, 1), (2, 3, 5)]`; `print(bellman_ford(4, edges, 0))` added.

**▶ Console output:**
```text
[0, 3, 1, 4]
```

**Time:** `O(VE)`  
**Space:** `O(V)`.

---

<a id="floyd-warshall"></a>

## Floyd-Warshall

All-pairs shortest paths.

See [48. Floyd-Warshall](#48-floyd-warshall) for the identical example.

**Time:** `O(V³)`  
**Space:** `O(V²)`.

---

<a id="13-dsu--union-find"></a>

# 13. DSU / Union-Find

Useful for:

- Connected components
- Cycle detection
- Kruskal's MST
- Dynamic connectivity

```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, a, b):
        a = self.find(a)
        b = self.find(b)

        if a == b:
            return False

        if self.size[a] < self.size[b]:
            a, b = b, a

        self.parent[b] = a
        self.size[a] += self.size[b]

        return True

# Result: Defines DSU; definitions alone do not print a result.
```

Usage:

```python
dsu = DSU(4)

print(dsu.union(0, 1))
print(dsu.union(1, 2))
print(dsu.union(0, 2))

# Output:
# True
# True
# False
```

*Sample:* the `DSU` class from the previous example.

**▶ Console output:**
```text
True
True
False
```

Path compression + union by size/rank gives approximately:

**Time:** `O(α(n))` per operation — effectively constant for practical sizes.

---

<a id="14-minimum-spanning-tree"></a>

# 14. Minimum Spanning Tree

<a id="kruskals-algorithm"></a>

## Kruskal's Algorithm

Sort edges by weight and use DSU.

```python
def kruskal(n, edges):
    edges.sort(key=lambda e: e[2])

    dsu = DSU(n)
    total = 0
    count = 0

    for u, v, w in edges:
        if dsu.union(u, v):
            total += w
            count += 1

            if count == n - 1:
                break

    return total

# Result: Defines kruskal; definitions alone do not print a result.
```

*Sample:* the `DSU` class above and `edges = [(0, 1, 10), (0, 2, 6), (0, 3, 5), (1, 3, 15), (2, 3, 4)]`; `print(kruskal(4, edges))` added.

**▶ Console output:**
```text
19
```

**Time:** `O(E log E)`.

---

<a id="prims-algorithm"></a>

## Prim's Algorithm

Uses a min-heap.

```python
import heapq

def prim(graph, n):
    visited = [False] * n
    heap = [(0, 0)]
    total = 0

    while heap:
        weight, u = heapq.heappop(heap)

        if visited[u]:
            continue

        visited[u] = True
        total += weight

        for v, w in graph[u]:
            if not visited[v]:
                heapq.heappush(heap, (w, v))

    return total

# Result: Defines prim; definitions alone do not print a result.
```

*Sample:* weighted undirected graph with 5 vertices — edges 0-1 (2), 0-3 (6), 1-2 (3), 1-3 (8), 1-4 (5), 2-4 (7), 3-4 (9) — stored as `graph[u] = [(v, w), ...]`; `print(prim(graph, 5))` added.

**▶ Console output:**
```text
16
```

**Time:** approximately `O(E log V)`.

---

<a id="15-dynamic-programming"></a>

# 15. Dynamic Programming

DP = **store results of overlapping subproblems** instead of recalculating them.

Two main styles:

- **Memoization:** top-down recursion + cache.
- **Tabulation:** bottom-up table.

---

<a id="memoization"></a>

## Memoization

See [17. Memoization](#17-memoization) for the identical example.

**Time:** `O(n)`  
**Space:** `O(n)`.

---

<a id="tabulation"></a>

## Tabulation

See [19. Bottom-Up DP](#19-bottom-up-dp) for the identical example.

---

<a id="space-optimization"></a>

## Space Optimization

If only previous states are needed:

```python
def fib(n):
    a, b = 0, 1

    for _ in range(n):
        a, b = b, a + b

    return a

print(fib(10))
# Output: 55
```

**▶ Console output:**
```text
55
```

**Time:** `O(n)`  
**Space:** `O(1)`.

---

<a id="01-knapsack"></a>

## 0/1 Knapsack

Each item can be selected **at most once**.

```python
def knapsack(weights, values, capacity):
    dp = [0] * (capacity + 1)

    for wt, val in zip(weights, values):
        for w in range(capacity, wt - 1, -1):
            dp[w] = max(dp[w], dp[w - wt] + val)

    return dp[capacity]

print(knapsack([1, 2, 3], [6, 10, 12], 5))
# Output: 22
```

**▶ Console output:**
```text
22
```

Important: iterate capacity **backward** for 0/1 knapsack.

---

<a id="unbounded-knapsack--coin-change"></a>

## Unbounded Knapsack / Coin Change

Items can be reused.

```python
def coin_change(coins, amount):
    INF = amount + 1
    dp = [INF] * (amount + 1)
    dp[0] = 0

    for coin in coins:
        for x in range(coin, amount + 1):
            dp[x] = min(dp[x], dp[x - coin] + 1)

    return -1 if dp[amount] == INF else dp[amount]

print(coin_change([1, 2, 5], 11))
# Output: 3
```

**▶ Console output:**
```text
3
```

`11 = 5 + 5 + 1`.

---

<a id="longest-common-subsequence--lcs"></a>

## Longest Common Subsequence — LCS

See [24. Longest Common Subsequence](#24-longest-common-subsequence) for the identical example.

**Time:** `O(nm)`  
**Space:** `O(nm)`.

---

<a id="longest-increasing-subsequence--on-log-n"></a>

## Longest Increasing Subsequence — O(n log n)

See [25. Longest Increasing Subsequence](#25-longest-increasing-subsequence) for the identical example.

**Time:** `O(n log n)`  
**Space:** `O(n)`.

---

<a id="house-robber-dp"></a>

## House Robber DP

```python
def rob(nums):
    prev2 = 0
    prev1 = 0

    for money in nums:
        current = max(prev1, prev2 + money)
        prev2, prev1 = prev1, current

    return prev1

print(rob([2, 7, 9, 3, 1]))
# Output: 12
```

**▶ Console output:**
```text
12
```

Pattern:

```text
current = max(skip_current, take_current)
```

---

<a id="dp-state-checklist"></a>

## DP State Checklist

When creating a DP solution, identify:

```text
1. State       → What does dp[i] represent?
2. Transition → How does dp[i] depend on previous states?
3. Base case   → Initial values?
4. Order       → In what order are states calculated?
5. Answer      → Which state contains the result?
```

This is the most reusable DP framework.

---

<a id="16-backtracking"></a>

# 16. Backtracking

Backtracking = **choose → recurse → undo**.

Basic template:

```python
def backtrack(start, path):
    if condition:
        result.append(path.copy())
        return

    for i in range(start, n):
        path.append(i)

        backtrack(i + 1, path)

        path.pop()

# Result: Defines backtrack; definitions alone do not print a result.
```

The `pop()` is the crucial **undo** step.

---

<a id="generate-subsets"></a>

## Generate Subsets

```python
def subsets(nums):
    result = []

    def backtrack(i, path):
        if i == len(nums):
            result.append(path.copy())
            return

        # Don't choose
        backtrack(i + 1, path)

        # Choose
        path.append(nums[i])
        backtrack(i + 1, path)
        path.pop()

    backtrack(0, [])
    return result

print(subsets([1, 2]))
# Output: [[], [2], [1], [1, 2]]
```

**▶ Console output:**
```text
[[], [2], [1], [1, 2]]
```

**Time:** `O(2^n)`.

---

<a id="generate-permutations"></a>

## Generate Permutations

```python
def permutations(nums):
    result = []
    used = [False] * len(nums)

    def backtrack(path):
        if len(path) == len(nums):
            result.append(path.copy())
            return

        for i in range(len(nums)):
            if used[i]:
                continue

            used[i] = True
            path.append(nums[i])

            backtrack(path)

            path.pop()
            used[i] = False

    backtrack([])

    return result

print(permutations([1, 2, 3]))
# Output: [[1, 2, 3], [1, 3, 2], [2, 1, 3],
#          [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```

**▶ Console output:**
```text
[[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]
```

---

<a id="17-greedy-algorithms"></a>

# 17. Greedy Algorithms

Greedy chooses the **best local option** at each step, when that strategy is proven to lead to the global optimum.

<a id="activity--interval-selection"></a>

## Activity / Interval Selection

Choose the interval that finishes earliest.

```python
def max_activities(intervals):
    intervals.sort(key=lambda x: x[1])

    count = 0
    end = float("-inf")

    for start, finish in intervals:
        if start >= end:
            count += 1
            end = finish

    return count

print(max_activities([(1, 3), (2, 4), (3, 5), (5, 7)]))
# Output: 3
```

**▶ Console output:**
```text
3
```

---

<a id="merge-intervals"></a>

## Merge Intervals

See [59. Merge Intervals](#59-merge-intervals) for the identical example.

**Time:** `O(n log n)` due to sorting.

---

<a id="18-fenwick-tree--binary-indexed-tree"></a>

# 18. Fenwick Tree / Binary Indexed Tree

Useful for:

- Prefix sums
- Point updates
- Dynamic cumulative frequencies

Both update and query take `O(log n)`.

```python
class Fenwick:
    def __init__(self, n):
        self.bit = [0] * (n + 1)

    def add(self, i, value):
        if not 1 <= i < len(self.bit):
            raise IndexError("Fenwick update index outside 1..n")
        while i < len(self.bit):
            self.bit[i] += value
            i += i & -i

    def prefix_sum(self, i):
        if not 0 <= i < len(self.bit):
            raise IndexError("Fenwick prefix index outside 0..n")
        total = 0

        while i > 0:
            total += self.bit[i]
            i -= i & -i

        return total

# Result: Defines Fenwick; definitions alone do not print a result.
```

Usage:

```python
fw = Fenwick(5)

fw.add(1, 10)
fw.add(2, 20)
fw.add(3, 30)

print(fw.prefix_sum(3))
# Output: 60
```

*Sample:* the `Fenwick` class from the previous example.

**▶ Console output:**
```text
60
```

---

<a id="19-segment-tree"></a>

# 19. Segment Tree

Useful when you need **range queries + updates** efficiently.

Basic sum segment tree:

```python
class SegmentTree:
    def __init__(self, nums):
        self.n = len(nums)
        self.tree = [0] * (2 * self.n)

        for i, x in enumerate(nums):
            self.tree[self.n + i] = x

        for i in range(self.n - 1, 0, -1):
            self.tree[i] = self.tree[2 * i] + self.tree[2 * i + 1]

    def update(self, i, value):
        i += self.n
        self.tree[i] = value

        while i > 1:
            i //= 2
            self.tree[i] = self.tree[2 * i] + self.tree[2 * i + 1]

    def query(self, left, right):
        # [left, right)
        left += self.n
        right += self.n
        result = 0

        while left < right:
            if left & 1:
                result += self.tree[left]
                left += 1

            if right & 1:
                right -= 1
                result += self.tree[right]

            left //= 2
            right //= 2

        return result

# Result: Defines SegmentTree; definitions alone do not print a result.
```

Usage:

```python
st = SegmentTree([1, 2, 3, 4])

print(st.query(1, 4))

st.update(2, 10)

print(st.query(1, 4))

# Output:
# 9
# 16
```

*Sample:* the `SegmentTree` class from the previous example.

**▶ Console output:**
```text
9
16
```

**Build:** `O(n)`  
**Query:** `O(log n)`  
**Update:** `O(log n)`.

---

<a id="20-python--c-stl-quick-mapping"></a>

# 20. Python ↔ C++ STL Quick Mapping

| C++ | Python |
|---|---|
| `vector` | `list` |
| `array` | `list` |
| `stack` | `list` |
| `queue` | `deque` |
| `deque` | `deque` |
| `priority_queue` | `heapq` |
| `set` | `set` |
| `unordered_set` | `set` |
| `map` | `dict` |
| `unordered_map` | `dict` |
| `multiset` | `Counter` / sorted list + `bisect` depending on need |
| `pair` | `tuple` |
| `sort()` | `list.sort()` / `sorted()` |
| `lower_bound` | `bisect_left()` |
| `upper_bound` | `bisect_right()` |

---

<a id="21-high-value-python-dsa-syntax"></a>

# 21. High-Value Python DSA Syntax

### Swap

```python
a, b = b, a

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `a, b = 1, 2`; `a, b` entered afterwards.

**▶ Python REPL:**
```text
>>> a, b = b, a
>>> a, b
(2, 1)
```

### Multiple assignment

```python
x, y, z = 1, 2, 3

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

### Frequency

```python
from collections import Counter

freq = Counter(nums)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `nums = [1, 1, 2]`; `freq` entered afterwards.

**▶ Python REPL:**
```text
>>> from collections import Counter
>>> freq = Counter(nums)
>>> freq
Counter({1: 2, 2: 1})
```

### Graph adjacency list

```python
from collections import defaultdict

graph = defaultdict(list)

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

### BFS queue

```python
from collections import deque

q = deque([start])
u = q.popleft()

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `start = 0`; `u` entered afterwards.

**▶ Python REPL:**
```text
>>> from collections import deque
>>> q = deque([start])
>>> u = q.popleft()
>>> u
0
```

### Min-heap

```python
import heapq

heapq.heappush(heap, value)
value = heapq.heappop(heap)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `heap = [3, 5]`, `value = 1`; `value, heap` entered afterwards.

**▶ Python REPL:**
```text
>>> import heapq
>>> heapq.heappush(heap, value)
>>> value = heapq.heappop(heap)
>>> value, heap
(1, [3, 5])
```

### Binary search

```python
from bisect import bisect_left

index = bisect_left(nums, target)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `nums = [10, 20, 30, 40]`, `target = 30`; `index` entered afterwards.

**▶ Python REPL:**
```text
>>> from bisect import bisect_left
>>> index = bisect_left(nums, target)
>>> index
2
```

### Infinite value

```python
INF = float("inf")

# Result: Executes the shown operations; returned expression values display automatically only in an interactive interpreter.
```

### Maximum/minimum

```python
max(a, b)
min(a, b)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `a, b = 3, 7`.

**▶ Python REPL:**
```text
>>> max(a, b)
7
>>> min(a, b)
3
```

### Fast modular power

```python
pow(a, b, mod)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `a, b, mod = 2, 10, 1000` (2¹⁰ = 1024).

**▶ Python REPL:**
```text
>>> pow(a, b, mod)
24
```

### Number of set bits

```python
n.bit_count()

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `n = 10` (`0b1010`).

**▶ Python REPL:**
```text
>>> n.bit_count()
2
```

### Integer square root

```python
from math import isqrt

isqrt(n)

# Context: Uses identifiers/imports established in this section; not a standalone example.
```

*Sample:* `n = 50`.

**▶ Python REPL:**
```text
>>> from math import isqrt
>>> isqrt(n)
7
```

---

<a id="22-final-quick-mental-map"></a>

# 22. Final Quick Mental Map

```text
Python DSA
│
├── Collections
│   ├── list
│   ├── dict
│   ├── set
│   ├── Counter
│   ├── defaultdict
│   └── deque
│
├── Utilities
│   ├── heapq
│   ├── bisect
│   ├── itertools
│   ├── functools
│   └── math
│
├── Maths
│   ├── Prime
│   ├── Sieve
│   ├── GCD / LCM
│   ├── Divisors
│   ├── Prime Factorisation
│   ├── SPF
│   ├── Armstrong
│   ├── Modular Arithmetic
│   ├── Fast Power
│   └── Square Root
│
├── Patterns
│   ├── Prefix Sum
│   ├── Difference Array
│   ├── Two Pointers
│   ├── Sliding Window
│   ├── Monotonic Stack
│   └── Monotonic Deque
│
├── Trees
│   ├── Binary Tree
│   ├── Traversals
│   ├── Height
│   ├── Diameter
│   ├── LCA
│   ├── BST
│   └── Trie
│
├── Graphs
│   ├── Representation
│   ├── BFS / DFS
│   ├── Components
│   ├── Cycles
│   ├── Bipartite
│   ├── Topological Sort
│   ├── BFS Shortest Path
│   ├── Dijkstra
│   ├── Bellman-Ford
│   ├── Floyd-Warshall
│   ├── MST
│   └── DSU
│
├── DP
│   ├── Memoization
│   ├── Tabulation
│   ├── Knapsack
│   ├── Coin Change
│   ├── LCS
│   ├── LIS
│   └── State Optimization
│
├── Backtracking
│   ├── Subsets
│   └── Permutations
│
└── Advanced
    ├── Fenwick Tree
    └── Segment Tree
```

**Core implementation patterns to remember:**  
`deque → BFS` · `heapq → priority queue/Dijkstra` · `Counter → frequencies/multiset` · `defaultdict → grouping/graphs` · `bisect → sorted-position/binary search` · `DSU → connectivity/MST` · `DP → state + transition + base case` · `backtracking → choose → recurse → undo` · `XOR → cancellation of pairs` · `sieve/SPF → repeated prime-number queries`.


<a id="original-user-requests"></a>

# Original user requests

## User

Original custom instructions no longer available

Help me with a **QUICK, COMPLETE, and SYSTEMATIC REVISION of Python with Data Structures** in **SIMPLE and CLEAR language**, following a **PROPER LOGICAL SEQUENCE from fundamentals to practically useful concepts**.

## 1. Revision Style & Depth

* This must be **PURE REVISION**, NOT a detailed teaching session.
* Keep the revision **QUICK but COMPLETE**.
* Do **NOT** provide in-depth theory, conceptual discussions, or unnecessarily lengthy explanations.
* Use **CONCISE explanations** and **EFFICIENT, PRACTICAL CODE EXAMPLES** instead of unnecessarily lengthy prose.
* Keep the focus strongly on **code, syntax, implementation, and practical usage**.
* A small amount of light theory is acceptable when necessary, preferably **one or two lines**, but the overall focus must remain on **quick practical revision**.
* The goal is **CODE-FOCUSED REVISION that is COMPLETE but QUICK**.

## 2. Logical Sequence

Cover Python with Data Structures in a **proper and logical order**, progressing from fundamentals to practically useful concepts.

* Start with the required fundamentals.
* Gradually move toward more advanced concepts and Data Structures.
* Within each major topic, maintain a sensible progression from **basic syntax → common usage → important variations/features → practical code**.
* When starting a **NEW BIG TOPIC**, briefly cover its basic theory/concept first, but keep it light because this is revision.
* For **smaller subtopics**, do not unnecessarily repeat or introduce lengthy theoretical explanations.
* When something outside the current concept is required to understand the example, include **ONLY the minimum necessary information**.

## 3. Strong Focus on Code Revision

The revision should primarily focus on **how to write and use Python code**, including wherever relevant:

* Declaration
* Initialization
* Syntax
* Variables
* Constants where applicable
* Data types
* Type conversion/casting
* Input
* Output
* Expressions
* Operations
* Operators
* Conditional statements
* Loops
* Functions
* Collections
* Data Structures
* Methods and commonly used built-ins
* Accessing, modifying, traversing, and processing data
* Practical implementation patterns
* Other important coding constructs

In general, prioritize **what I need to remember to actually write Python programs** over lengthy theoretical explanations.

## 4. Practical Code Examples

For important concepts, provide **short, efficient, practical code examples**.

Each example should help me quickly understand:

1. **The syntax**
2. **How the concept is actually used**
3. **The expected result/output**

Show the expected output **directly through comments inside the code itself**, so I can understand the code and its result together.

Example format:

```python
x = 10
y = 20
print(x + y)

# Output: 30
```

* Keep examples **compact and efficient**.
* Prefer one well-designed example that demonstrates multiple closely related points when appropriate.
* Avoid unnecessarily large programs when a small snippet is sufficient.
* Do not add code merely for the sake of adding examples; prioritize examples that improve revision.
* Make the examples practical and easy to recall during coding.

## 5. Standard / Good Practices

When a **good or standard programming practice** is relevant, **directly integrate it into the explanation or code where it naturally applies**.

* Do NOT create a separate section solely for "Good Practices" or "Best Practices".
* Keep such guidance short and practical.
* This is to ensure that the revision notes remain **concise, direct, and straightforward**.

For example, if there is a standard syntax or recommended coding approach, simply show/use it while explaining that concept instead of creating a separate theory section.

## 6. Theory Handling

* Keep theory **light and revision-oriented**.
* When beginning a **new major/big topic**, briefly explain the basic idea so I understand what the topic is before revising its syntax and code.
* Do NOT provide the same level of theoretical introduction for every small subtopic.
* For smaller concepts, go directly to the **syntax, usage, and code** whenever possible.
* Do not turn the revision into a textbook-style explanation.
* Include theory only when it helps me understand or remember the code.

## 7. What NOT to Include for Now

For this revision, **DO NOT include**:

* Interview questions
* In-depth explanations specifically for semester exams
* Practice questions
* Questions designed to test my revision
* "Most Important Topics for Semester Exams" sections
* Revision through questions in any form

I want to revise through **structured explanations and code**, NOT through questions.

Do not add practice exercises or quiz-style sections unless I explicitly ask for them later.

## 8. Completeness vs. Brevity

The revision must be **QUICK but COMPLETE**.

* Do NOT omit important concepts merely to make the revision shorter.
* Cover all important concepts that belong to the subject and are useful for practical Python/Data Structures revision.
* At the same time, do NOT expand every concept into unnecessary theory.
* For less important or rarely used concepts, keep the explanation brief while still mentioning them when they are part of the relevant topic.
* Prioritize **high-value syntax, constructs, operations, methods, patterns, and practical usage**.

The target is:

**Complete coverage + concise explanation + strong code focus + efficient revision.**

## 9. Avoid Repetition Across This Chat

Maintain awareness of everything already explained **earlier in this chat**.

* If a topic or subtopic has already been properly explained earlier, **DO NOT explain it again**.
* Instead, simply write:

`Topic Name (repeated)`

* Do not repeat previously explained theory, syntax, or examples unnecessarily.
* If a previously covered concept is required while explaining a new concept, refer to it briefly rather than teaching it again.
* **Prioritize NEW information** in every subsequent response.
* Only explain the parts that are genuinely new.
* Do not omit a new concept just because it is related to something previously discussed.

## 10. Formatting & Structure

Use a **clear, organized, exam-friendly revision structure**, but keep it concise.

Use:

* Proper topic headings
* Subtopics
* Bullet points
* Short explanations
* Syntax blocks
* Practical code examples
* Expected output as comments inside code

For example:

### 1. Topic

**What:** One or two concise lines if necessary.

**Syntax:**

```python
# syntax
```

**Example:**

```python
# practical example
# Output: ...
```

Do not force every concept into exactly this format if another compact structure is more suitable. The main goal is **clarity, consistency, and fast revision**.

## 11. Overall Priority

Follow these priorities throughout the revision:

**1. Completeness** — Do not omit important concepts.
**2. Code focus** — Prioritize syntax, implementation, operations, and practical usage.
**3. Quick revision** — Keep explanations concise and efficient.
**4. Logical sequence** — Move from fundamentals to practically useful concepts systematically.
**5. Minimal necessary theory** — Explain only enough theory to support understanding.
**6. Practical examples** — Use compact code with expected output in comments.
**7. No unnecessary repetition** — Mark previously covered topics as `(repeated)`.
**8. No questions** — Do not turn the revision into interview questions, practice questions, or question-based revision.

### Final Requirement

Provide a **QUICK, COMPLETE, CODE-FOCUSED REVISION of Python with Data Structures** that allows me to rapidly refresh the **syntax, declarations, initialization, data types, input/output, operations, operators, constructs, methods, Data Structures, and practical coding patterns** without getting buried in lengthy theory.

Keep it **simple, clear, systematic, concise, practical, and complete**.

**Do not sacrifice important concepts merely for brevity, but do not sacrifice quick revision by unnecessarily expanding the explanations.**



## User

# Python + DSA — Quick, Complete & Systematic Revision

Help me with a **QUICK, COMPLETE, and SYSTEMATIC REVISION of Python with Data Structures & Algorithms (DSA)** in **SIMPLE and CLEAR language**, following a **PROPER LOGICAL SEQUENCE from fundamentals to practically useful/advanced concepts**.

## 1. Scope — Prioritize Only What Has Not Been Properly Covered

**IMPORTANT:** Before explaining anything, consider everything that has already been covered **earlier in this chat**.

- **ONLY COVER topics/subtopics that have NOT already been properly covered.**
- If a topic was covered earlier but only **briefly, at a basic level, or incompletely**, cover the **missing/under-covered parts only**.
- **DO NOT repeat material that has already been properly explained.**
- If something was already properly covered, simply write:

`Topic Name (repeated)`

- Prioritize **NEW information** and areas that were previously covered only at a basic level.

In particular, give additional attention to topics such as:

- Trees
- Dynamic Programming (DP)
- Graphs
- Multiset / `Counter`-type concepts
- `deque`
- `try-except` / try-catch and exception handling
- Error handling
- Bitwise operators
- XOR and related bitwise operations/patterns
- STL / standard library equivalents and commonly used library data structures
- DSU / Disjoint Set Union / Union-Find
- Backtracking
- And any other important Python + DSA topics that were **not covered or were covered only at a basic level earlier**

**Do not limit the revision only to this list.** Identify other important missing or under-covered Python/DSA concepts and include them where relevant.

---

## 2. Revision Style — PURE REVISION

This must be **PURE REVISION**, NOT a detailed teaching session.

- Keep the revision **QUICK but COMPLETE**.
- Do **NOT** provide in-depth theory or lengthy conceptual explanations.
- Do **NOT** turn the revision into a textbook-style lesson.
- Use **CONCISE explanations** and **EFFICIENT, PRACTICAL CODE EXAMPLES** instead of unnecessarily lengthy prose.
- Keep the focus strongly on **code, syntax, implementation, operations, and practical usage**.
- A small amount of light theory is acceptable when necessary, preferably **one or two lines**.
- The overall focus must remain on **quick, practical, code-focused revision**.

The goal is:

**Complete coverage + concise explanation + strong code focus + fast revision.**

---

## 3. Logical Sequence

Cover the remaining Python + DSA topics in a **proper and logical sequence**.

Follow this general progression:

**Fundamentals → Python constructs → Collections → Useful Python features → Advanced Python concepts → Data Structures → Algorithms → Advanced DSA**

Within every major topic:

**Basic concept → syntax → common usage → important variations/features → practical implementation**

However:

- Do not repeat fundamentals that have already been properly covered.
- Start each **NEW BIG TOPIC** with a **very brief explanation of what it is and why it is used**.
- For smaller subtopics, go directly to syntax/code whenever possible.
- If a new concept requires some previously uncovered supporting concept, explain **ONLY the minimum necessary** to understand it.

Do not unnecessarily teach prerequisite concepts in depth.

---

## 4. Strong Focus on Code Revision

The revision should primarily focus on **HOW TO WRITE AND USE Python/DSA CODE**.

Prioritize wherever relevant:

- Declaration
- Initialization
- Syntax
- Variables
- Constants where applicable
- Data types
- Type conversion/casting
- Input
- Output
- Expressions
- Operations
- Operators
- Conditional statements
- Loops
- Functions
- Recursion
- Collections
- Data Structures
- Data Structure operations
- Methods
- Commonly used built-ins
- Standard library utilities
- Accessing data
- Modifying data
- Traversing data
- Searching
- Sorting
- Processing data
- Algorithm implementation
- Common coding patterns
- Time/space complexity where useful
- Practical implementation techniques

In general, prioritize **what I need to remember to actually WRITE Python/DSA programs** over lengthy theoretical explanations.

---

## 5. Practical Code Examples

For important concepts, provide **SHORT, EFFICIENT, PRACTICAL CODE EXAMPLES**.

Each example should help me quickly understand:

1. The **syntax**
2. How the concept is **actually used**
3. The **expected result/output**

Show the expected output **DIRECTLY THROUGH COMMENTS INSIDE THE CODE ITSELF**.

Use this style:

```python
x = 10
y = 20

print(x + y)

# Output: 30

```

### Code-example rules

- Keep examples **compact and efficient**.
- Prefer **one well-designed example** that demonstrates multiple closely related points when appropriate.
- Avoid unnecessarily large programs when a small snippet is sufficient.
- Do not add code merely for the sake of adding examples.
- Prioritize examples that improve **quick recall and practical implementation**.
- Make code easy to understand and easy to reproduce during coding.
- Whenever showing syntax, prefer **realistic practical examples** rather than meaningless toy code.

---

## 6. Good / Standard Practices

When a **good or standard programming practice** is relevant:

- **DIRECTLY INTEGRATE IT** into the explanation or code where it naturally applies.
- Keep it **short and practical**.
- Do **NOT** create a separate section called "Good Practices", "Best Practices", or similar.

For example, if there is a standard/recommended way to write something, simply use that approach in the example and briefly mention it if necessary.

The purpose is to keep the revision notes **concise, direct, and straightforward**.

---

## 7. Theory Handling

Keep theory **LIGHT and REVISION-ORIENTED**.

### For a NEW BIG TOPIC:

Briefly explain:

- What it is
- What it is used for
- The key idea required to understand the code

Keep this to roughly **one or two concise points/lines** whenever possible.

### For SMALLER SUBTOPICS:

- Do NOT provide another lengthy theoretical introduction.
- Go directly to:
  - syntax
  - operations
  - important methods
  - implementation
  - practical code

Theory should exist only when it helps me **understand or remember the code**.

---

## 8. Completeness vs. Brevity

The revision must be **QUICK but COMPLETE**.

- **DO NOT omit important concepts merely to make the revision shorter.**
- Cover all important Python + DSA concepts that are useful for practical revision.
- For less important or rarely used concepts, keep the explanation brief, but still mention them when they are relevant.
- Give greater depth to topics that were previously **missing or only minimally covered**.
- Do not expand every concept into unnecessary theory.

The target balance is:

**Complete coverage + concise explanations + strong code focus + efficient revision.**

---

## 9. Avoid Unnecessary Repetition Across This Chat

Maintain awareness of everything already explained earlier in this chat.

If a topic/subtopic has already been properly explained:

`Topic Name (repeated)`

Do **NOT** repeat:

- Previously explained theory
- Previously explained syntax
- Previously shown examples
- Previously covered basic operations

If a previously covered concept is required while explaining a **NEW concept**, simply refer to it briefly instead of teaching it again.

For example:

`Lists (repeated) — using list slicing here.`

Then continue directly with the **new concept**.

### Important:

If only **part** of a topic was previously covered, do NOT mark the entire topic as repeated.

Instead:

- Mark the already-covered part as repeated where appropriate.
- Explain the **new/missing/under-covered parts**.

**Always prioritize NEW information.**

---

## 10. Topics NOT to Include for Now

For this revision, **DO NOT include**:

- Interview questions
- In-depth explanations specifically for semester exams
- Practice questions
- Questions designed to test my revision
- "Most Important Topics for Semester Exams" sections
- Revision through questions in any form
- Quiz-style sections
- Exercises for me to solve

I want to revise through **STRUCTURED EXPLANATIONS + CODE**, NOT through questions.

Do not add practice exercises or question-based revision unless I explicitly ask for them later.

---

## 11. Important Python + DSA Coverage

While prioritizing only new/under-covered material, ensure the overall revision does not miss important areas such as:

### Python

- Advanced/less-covered syntax
- Functions and advanced function usage
- Recursion
- Lambda/functions as tools
- Comprehensions
- Iterators and generators
- Exception handling
- Error handling
- File handling where relevant
- Modules/packages
- Useful standard-library modules
- `collections`
- `heapq`
- `bisect`
- `itertools` where useful
- `functools` where useful
- Other practically important Python features

### Bit Manipulation

- Bitwise `&`, `|`, `^`, `~`
- Left/right shift
- XOR properties
- Checking/set/unset/toggle bits
- Odd/even using bits
- Power of two
- Counting set bits
- Common bit-manipulation patterns

### Data Structures

- Arrays/lists
- Strings
- Linked Lists
- Stack
- Queue
- `deque`
- Hashing
- Sets
- Dictionaries
- Multiset/frequency structures
- Heap/Priority Queue
- Trees
- Binary Trees
- BST
- Graphs
- DSU / Union-Find
- Other important structures where relevant

### Algorithms / Problem-Solving Patterns

- Searching
- Sorting
- Binary Search
- Recursion
- Backtracking
- Greedy techniques
- Two pointers
- Sliding window
- Prefix sum
- Hashing-based patterns
- Stack-based patterns
- Queue-based patterns
- BFS
- DFS
- Tree algorithms
- Graph algorithms
- Dynamic Programming
- Other important practical DSA patterns

Do NOT provide exhaustive theory for these. Cover their **syntax, implementation, operations, patterns, and practical code** efficiently.

---

## 12. Python Equivalent of Common DSA/STL Concepts

Whenever a concept is commonly associated with **C++ STL or other DSA implementations**, show the **Python equivalent** where useful.

For example:

- `vector` → `list`
- `stack` → `list`
- `queue` → `deque`
- `priority_queue` → `heapq`
- `set` → `set`
- `map` → `dict`
- `multiset` → appropriate Python approach such as `Counter`, sorted structures, or another suitable implementation depending on the requirement

Do not unnecessarily explain C++ STL itself. The focus is on **how to implement/use the equivalent concept in Python**.

---

## 13. Complexity

For important DSA operations and algorithms, briefly mention:

```text
Time: O(...)
Space: O(...)

```

Keep complexity explanations concise.

Do not provide lengthy Big-O theory unless it is necessary for understanding a new algorithm/data structure.

---

## 14. Formatting & Structure

Use a **clear, organized, systematic revision structure**.

Use:

- Proper topic headings
- Subtopics
- Bullet points
- Short explanations
- Syntax blocks
- Practical code examples
- Expected output as comments inside code
- Complexity where relevant

A typical structure can be:

### 1. Topic

**What:** One or two concise lines if necessary.

**Syntax:**

```python
# syntax

```

**Example:**

```python
# practical code
# Output: ...

```

**Complexity:** `O(...)` where relevant.

Do NOT force every concept into exactly this format if another compact format is clearer.

The priority is:

**Clarity + consistency + fast revision.**

---

## 15. Handling Dependencies

When explaining a new topic, if it requires something that has not yet been covered:

- Include **ONLY the minimum necessary prerequisite information**.
- Do not derail the revision into a separate detailed lesson.
- Return to the main topic immediately.

Example:

If explaining BFS requires `deque`, briefly introduce only the `deque` operations needed for BFS rather than giving a lengthy explanation of `deque`.

---

## 16. Overall Priority

Follow these priorities throughout the entire revision:

**1. NEW / UNDER-COVERED CONTENT**
Prioritize topics that have not been covered or were covered only at a basic level.

**2. COMPLETENESS**
Do not omit important Python or DSA concepts merely for brevity.

**3. CODE FOCUS**
Prioritize syntax, implementation, operations, methods, patterns, and practical usage.

**4. QUICK REVISION**
Keep explanations concise and efficient.

**5. LOGICAL SEQUENCE**
Move systematically from fundamentals toward advanced/practical DSA.

**6. MINIMAL NECESSARY THEORY**
Explain only enough theory to support understanding of the code.

**7. PRACTICAL EXAMPLES**
Use compact, efficient code with expected output shown as comments inside the code.

**8. NO UNNECESSARY REPETITION**
Previously covered material should simply be marked `(repeated)`.

**9. NO QUESTIONS**
Do not turn the revision into interview questions, practice questions, quizzes, or question-based revision.

---

# Final Requirement

Provide a **QUICK, COMPLETE, SYSTEMATIC, and CODE-FOCUSED REVISION of Python with DSA**.

The revision should allow me to rapidly refresh:

- Syntax
- Declaration
- Initialization
- Variables
- Data types
- Type conversion
- Input/output
- Expressions
- Operations
- Operators
- Control flow
- Functions
- Collections
- Methods
- Standard library utilities
- Data Structures
- Data Structure operations
- Algorithms
- DSA patterns
- Practical implementations
- Time/space complexity where relevant

**BUT ONLY explain what has not already been properly covered earlier in this chat.**

If something was already properly covered, write:

`Topic Name (repeated)`

If it was only partially/basicly covered, explain **ONLY the missing or under-covered portions**.

Keep everything:

**SIMPLE + CLEAR + SYSTEMATIC + CONCISE + PRACTICAL + CODE-FOCUSED + COMPLETE.**

**Do not sacrifice important concepts merely for brevity, but do not sacrifice quick revision by unnecessarily expanding explanations.**



## User

# Python + DSA — Quick, Complete & Systematic Revision

Help me with a **QUICK, COMPLETE, and SYSTEMATIC REVISION of Python with Data Structures & Algorithms (DSA)** in **SIMPLE and CLEAR language**, following a **PROPER LOGICAL SEQUENCE from fundamentals to practically useful/advanced concepts**.

## 1. MOST IMPORTANT RULE — ONLY COVER NEW OR INSUFFICIENTLY COVERED TOPICS

Before explaining anything, **carefully consider everything about Python and DSA that has already been explained earlier in this chat**.

### You MUST follow these rules:

- **ONLY explain topics/subtopics that:**
  1. have **NOT been covered earlier at all**, OR
  2. were covered only **briefly / at a basic level / incompletely**, so they now need a proper quick revision.
- **DO NOT re-explain** a topic that was already properly covered earlier.
- If a topic was already sufficiently explained earlier, simply write:

`Topic Name (repeated)`

and **move on without explaining it again**.

- If only a **specific subtopic** is new or insufficiently covered, revise **only that subtopic**, not the entire parent topic.
- If a topic was covered earlier but an important practical/code-related part was missing, cover **only the missing part**.
- **Do NOT create a separate section listing “Already sufficiently covered earlier.”**
- Do not waste revision space repeating previously covered material merely because it belongs to an important topic.
- **Prioritize NEW and INSUFFICIENTLY COVERED information over repetition.**

### Examples of topics/subtopics that MUST be covered if they have NOT already been properly covered:

Especially make sure to check for insufficient coverage of **Maths for DSA and how to implement the concepts in Python code**, including:

- Prime Numbers Logic
- Check whether a number is Prime or not
- Sieve of Eratosthenes
- GCD using Euclid's Algorithm
- LCM
- Armstrong Number Logic
- Modular Arithmetic
- Fast Exponentiation / Binary Exponentiation
- Power Exponentiation
- Print all Divisors of a Number
- Print all Prime Factors of a Number
- Prime Factorisation
- Smallest Prime Factor (SPF)
- Finding the Square Root of a Number
- and other important **Mathematical/Number-Theory concepts commonly used in DSA**, but **ONLY if they have not already been properly covered**.

Also check for other DSA/Python topics that may have been missed or covered only at a basic level, such as:

- Trees and their important concepts/implementations
- Binary Trees
- Binary Search Trees (BST)
- Tree Traversals
- Graphs
- Graph Representations
- BFS
- DFS
- Dynamic Programming (DP)
- Memoization
- Tabulation
- Backtracking
- Disjoint Set Union (DSU / Union-Find)
- Bitwise Operators
- Bit Manipulation
- XOR and common XOR patterns
- `deque`
- `Counter`
- `defaultdict`
- `heapq` / Priority Queue
- Multiset-like concepts in Python
- Other useful Python Standard Library / DSA utilities
- and any other important Python + DSA concept that has not already been properly covered.

**Do not assume that a topic is sufficiently covered just because its name was mentioned earlier. Check whether its actual concepts, syntax, implementation, and practical usage were properly covered.**

---

# 2. REVISION STYLE — PURE REVISION

This must be **PURE REVISION**, not a detailed teaching session.

- Keep the revision **QUICK but COMPLETE**.
- Do **NOT** provide lengthy theoretical explanations.
- Do **NOT** go deeply into concepts unless absolutely necessary to understand a new topic.
- Use **concise explanations + practical code**.
- Prefer **code-focused revision** over paragraphs of theory.
- Keep explanations short, direct, and easy to scan.
- **Do not make the revision artificially short by omitting important concepts.**
- The goal is:

**COMPLETE coverage of NEW/INSUFFICIENTLY COVERED material + QUICK revision format.**

---

# 3. FOCUS ON CODE REVISION

The primary focus should be on **HOW TO WRITE THE CODE**, not lengthy theory.

For every new/insufficiently covered Python concept, focus on things such as:

- Declaration
- Initialization
- Syntax
- Data types
- Variables
- Input
- Output
- Operations
- Operators
- Expressions
- Conditions
- Loops
- Functions
- Methods
- Built-in functions
- Important Python syntax
- Practical implementation
- Common coding patterns
- Useful Standard Library functions/classes
- DSA implementation patterns
- Time/space complexity where useful

In short:

> **Focus on practical CODE REVISION — what to write, how to write it, and what it produces.**

Do not spend excessive space explaining theoretical definitions that can be understood from a short explanation and a good code example.

---

# 4. CODE EXAMPLES — VERY IMPORTANT

For every important new or insufficiently covered concept, provide **efficient, practical Python code examples**.

The examples should:

- Be short and easy to understand.
- Demonstrate the actual syntax and implementation.
- Prefer practical DSA/coding patterns over artificial examples.
- Avoid unnecessary boilerplate.
- Use good/standard Python practices directly in the code.
- Be efficient where efficiency matters for DSA.
- Clearly demonstrate the expected result.

### ALWAYS SHOW EXPECTED OUTPUT INSIDE THE CODE ITSELF

Use comments inside the code, for example:

```python
n = 17

print(n % 2)
# Output: 1

```

For larger examples:

```python
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a

print(gcd(48, 18))
# Output: 6

```

Do **not** create a separate output section when the output can simply be shown as a comment inside the code.

This allows me to quickly understand:

**Syntax → Implementation → Result**

without having to search through the explanation.

---

# 5. LIGHT THEORY ONLY WHEN NECESSARY

Light theory is allowed, but keep it extremely concise.

- When starting a **NEW BIG TOPIC**, first provide a **very short basic introduction** (around 1–2 lines or a few concise points).
- For **smaller subtopics**, do not add unnecessary theoretical introductions.
- Explain only the minimum theory required to understand the code.
- Prefer:

**What it is → basic syntax/idea → code → output**

rather than long conceptual explanations.

---

# 6. MINIMUM PREREQUISITES ONLY

If a new concept requires something from another topic that has already been covered, **do not re-teach that prerequisite**.

If something genuinely outside the current concept is required:

- Include **ONLY the minimum necessary prerequisite**.
- Do not turn the prerequisite into another full topic.
- Keep the main focus on the new concept being revised.

For example, if a new DSA algorithm requires a small Python syntax feature, briefly explain only that syntax before using it.

---

# 7. GOOD / STANDARD PRACTICES

Do NOT create a separate section such as:

> “Good Practices”
> “Best Practices”
> “Standard Practices”

Instead, **DIRECTLY INTEGRATE good and standard practices into the revision itself**.

For example:

- Use meaningful variable names.
- Use Pythonic syntax where appropriate.
- Use efficient approaches for DSA.
- Avoid unnecessary code.
- Use appropriate built-in functions/data structures.
- Follow proper function structure.
- Mention a better/standard approach briefly when it is significantly preferable.

But keep all of this **inside the relevant topic/code explanation**, so the revision remains concise and straightforward.

---

# 8. PYTHON STANDARD LIBRARY / DSA EQUIVALENTS

When revising DSA, include useful Python Standard Library tools and their practical usage wherever relevant.

For example, when applicable:

- `list`
- `tuple`
- `set`
- `dict`
- `Counter`
- `defaultdict`
- `deque`
- `heapq`
- `bisect`
- `math`
- `itertools`
- `collections`
- `functools`

Also explain **Python equivalents of common DSA/STL-style structures** when relevant.

For example:

- C++ `vector` → Python `list`
- C++ `stack` → Python `list`
- C++ `queue` → Python `collections.deque`
- C++ `priority_queue` → Python `heapq`
- C++ `set` → Python `set`
- C++ `map` → Python `dict`
- C++ `multiset` → appropriate Python approach such as `Counter`, `heapq`, `bisect`, or another suitable structure depending on the requirement.

However, **do not explain these again if they were already properly covered earlier**. Follow the `(repeated)` rule.

---

# 9. DSA IMPLEMENTATION FOCUS

For DSA topics, prioritize:

- How to declare/create the data structure
- How to initialize it
- How to insert/add elements
- How to delete/remove elements
- How to access elements
- How to traverse it
- Important operations
- Common implementation patterns
- Python syntax used for the implementation
- Efficient algorithms
- Time complexity
- Space complexity
- Important edge cases only when necessary
- Practical code implementation

Keep theory minimal.

The emphasis should be on:

> **“How do I actually implement this in Python?”**

---

# 10. MATHS FOR DSA — CODE-FIRST REVISION

For Mathematical/Number-Theory concepts used in DSA, do not merely define the concept.

Focus on:

**Problem → Logic → Python implementation → Expected output → Complexity (if relevant)**

For example, for Prime Numbers:

- Basic idea in 1–2 lines
- Efficient logic for checking primality
- Python implementation
- Expected output inside code comments
- Complexity

For Sieve of Eratosthenes:

- Very short explanation
- Python implementation
- Example input/output inside comments
- Complexity

Follow the same approach for:

- GCD
- LCM
- Prime Factorisation
- Prime Factors
- SPF
- Divisors
- Armstrong Numbers
- Modular Arithmetic
- Fast Exponentiation
- Power Exponentiation
- Square Root
- and other relevant Maths-for-DSA concepts that are NEW or INSUFFICIENTLY COVERED.

---

# 11. COMPLEXITY

For algorithms and important DSA operations, briefly mention:

- **Time Complexity**
- **Space Complexity**

Keep this concise.

Example:

```text
Time: O(log n)
Space: O(1)

```

Do not provide lengthy complexity theory unless it is a genuinely new concept that requires minimal explanation.

---

# 12. LOGICAL SEQUENCE

Organize the revision in a **proper logical progression**.

Generally follow a sequence such as:

1. Python fundamentals/syntax that are NEW or insufficiently covered
2. Python data types and operations that are NEW or insufficiently covered
3. Python control flow and functions that are NEW or insufficiently covered
4. Useful Python features and Standard Library tools
5. Maths / Number Theory for DSA
6. Core data structures
7. Core algorithms
8. Searching and sorting
9. Common DSA patterns
10. Advanced/useful DSA topics such as Trees, Graphs, DP, Backtracking, DSU, Bit Manipulation, etc.

**However, do NOT blindly follow this entire sequence.**

Before each topic, check whether it was already sufficiently covered earlier.

If it was:

`Topic Name (repeated)`

Then continue to the next NEW or INSUFFICIENTLY COVERED topic.

The sequence should remain logical **within the material that actually needs revision**.

---

# 13. DO NOT INCLUDE THESE

For this revision, **DO NOT include**:

- Interview questions
- Interview preparation
- Practice questions
- Exercises to test my revision
- Quizzes
- Question-based revision
- “Test yourself” sections
- Long problem-solving sets
- In-depth semester-exam explanations
- Separate “Most Important Topics for Semester Exams” sections
- Unnecessarily lengthy theory
- Unnecessary repetition
- Separate “Good Practices” sections
- Separate “Already Covered” sections

I **DO NOT want revision through questions**.

The revision itself should directly provide the knowledge, syntax, implementation, and code.

---

# 14. NO UNNECESSARY REPETITION

This is extremely important.

If something was already properly explained earlier in this chat:

`Topic Name (repeated)`

**STOP THERE. Do not explain it again.**

If only part of a topic was covered earlier, do not repeat the whole topic. Cover only the missing/insufficient portion.

For example:

- If Lists were already properly covered but list slicing was not → revise only slicing.
- If recursion was already covered but recursion-based backtracking was not → revise backtracking without re-teaching basic recursion.
- If basic graphs were covered but graph representation/BFS/DFS implementation was not → revise only the missing parts.
- If basic exponentiation was covered but Fast/Binary Exponentiation was not → revise only Fast Exponentiation.
- If basic prime checking was covered but Sieve/SPF/Prime Factorisation was not → revise only those missing topics.

**Do not use repetition as an excuse to skip an important missing subtopic.**

---

# 15. COMPLETENESS RULE

Although this is a **quick revision**, it must still be **COMPLETE with respect to NEW and INSUFFICIENTLY COVERED material**.

Do NOT omit an important concept simply because the revision needs to be short.

Instead:

- Reduce unnecessary prose.
- Reduce redundant examples.
- Combine closely related concepts where appropriate.
- Use concise explanations.
- Use efficient code.

But **DO NOT remove important concepts merely to make the revision shorter**.

The target is:

> **Maximum useful coverage with minimum unnecessary explanation.**

---

# 16. FORMAT FOR EACH NEW TOPIC

Whenever possible, use a compact structure like:

### Topic Name

**What/Idea:** 1–2 lines maximum when needed.

**Syntax / Key Points:**

- concise point
- concise point
- concise point

**Code:**

```python
# practical example

# Output: ...

```

**Complexity:** `Time: O(...) | Space: O(...)`

For very small topics, simplify this format further instead of mechanically repeating all sections.

For larger topics, use multiple concise code examples when necessary.

---

# 17. FINAL OBJECTIVE

The final revision should feel like a **high-quality coding revision sheet**, not a textbook.

I should be able to quickly scan it and remember:

- What the syntax is
- How to declare and initialize things
- Which data type/data structure to use
- Which operations are available
- How to take input
- How to produce output
- How to implement the algorithm
- What the code produces
- What the efficient approach is
- What the basic complexity is

Keep everything **SIMPLE, CLEAR, PRACTICAL, CODE-FOCUSED, SYSTEMATIC, COMPLETE, and QUICK**.

Most importantly:

> **FIRST identify what has already been properly covered in this chat. THEN revise ONLY what is NEW or INSUFFICIENTLY COVERED.**

> **If already properly covered →** **`Topic Name (repeated)`**

> **If partially/basic covered → revise only the missing or insufficient parts.**

> **If not covered → provide a complete but concise revision of that topic.**

**Do not give me a section called “Already sufficiently covered earlier.”**

