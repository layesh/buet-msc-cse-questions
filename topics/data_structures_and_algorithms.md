# Study Guide: Data Structures & Algorithms (DSA)

Data Structures & Algorithms is one of the most heavily weighted subjects in the BUET M.Sc. admission test. The questions focus on mathematical analysis, dry-running algorithms, and implementing basic data structures.

---

## 📌 Core Topics to Cover

### 1. Complexity Analysis
- **Asymptotic Notations:** Big-O ($O$), Omega ($\Omega$), and Theta ($\Theta$).
- **Recurrence Relations:** Solving recurrences using the Master Theorem, Recursion Tree method, and Substitution method.
- **Time/Space Complexities:** Analyze given loops or recursive functions to derive their time complexity.

### 2. Sorting & Searching Algorithms
- **Comparison-Based Sorts:** Quick Sort, Merge Sort, Heap Sort, and Insertion Sort.
  - *Must know:* Best, average, and worst-case time complexities, and stability of each.
  - *Heap Sort:* Constructing a Max/Min-Heap from a given array, heapify operations, and extracting elements.
- **Searching:** Binary Search (implementation, complexities).

### 3. Non-Linear Data Structures (Trees & Graphs)
- **Binary Search Trees (BST):** Insertion, deletion, search operations.
- **Self-Balancing Trees:** AVL trees (rotations) and B/B+ Trees (insertion, splits, leaf linking).
- **Tree Traversals:** Reconstructing a binary tree from combinations of Pre-order, In-order, and Post-order traversals.

### 4. Graph Algorithms
- **Graph Representations:** Adjacency List vs. Adjacency Matrix (when to use which).
- **Traversals:** Breadth-First Search (BFS) and Depth-First Search (DFS).
- **Minimum Spanning Trees (MST):** Kruskal's Algorithm (using Union-Find) and Prim's Algorithm.
- **Shortest Paths:**
  - Dijkstra's Algorithm (non-negative edge weights).
  - Bellman-Ford Algorithm (handles negative weights, detects negative cycles).
  - Floyd-Warshall Algorithm (All-pairs shortest path).

### 5. Algorithmic Paradigms
- **Greedy Algorithms:** Fractional Knapsack, Huffman Coding, Activity Selection.
  - *Must know:* Bottlenecks (local optima, lack of backtracking).
- **Dynamic Programming (DP):** 0/1 Knapsack, Longest Common Subsequence (LCS), Matrix Chain Multiplication.
- **Divide and Conquer:** Binary Search, Quick/Merge Sort.

---

## 📝 Frequently Asked Question Patterns in BUET

1. **Heap Construction:** Given an array, draw the resulting Max-Heap.
2. **Shortest Path Execution:** Step-by-step table trace for Dijkstra's or Bellman-Ford on a given graph.
3. **Queue/Stack Implementations:** Implementing queues or stacks using linked lists in $O(1)$ time, or implementing a queue using two stacks.
4. **Tree Reconstruction:** Draw a binary tree given its Pre-order and In-order traversals.
5. **Binary Search Tree Rotation:** Draw the AVL tree after inserting specific elements.
