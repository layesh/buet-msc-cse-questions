# BUET M.Sc. CSE Admission Test: Practice Question Bank & Solutions

This document contains detailed, step-by-step solutions to the 60 practice questions designed to mirror the style and difficulty of real BUET M.Sc. in CSE admission tests.

---

## 4.1 Data Structures & Algorithms (10)

### Q1. A graph has 200 vertices and 250 edges. Which representation (adjacency matrix or adjacency list) would you choose, and why? What if the edge count were 15,000?
1. **Case 1: $E = 250$ (Sparse Graph)**
   - **Choice:** Adjacency List.
   - **Reason:** The maximum possible edges in a simple graph with $V=200$ is $V(V-1)/2 = 19,900$. Here, $E=250 \ll V^2$, meaning the graph is sparse.
   - **Space Comparison:** Adjacency Matrix takes $O(V^2) = 40,000$ cells. Adjacency List takes $O(V + E) = 200 + 250 = 450$ node links, which is significantly smaller.
2. **Case 2: $E = 15,000$ (Dense Graph)**
   - **Choice:** Adjacency Matrix.
   - **Reason:** $E = 15,000$ is close to the maximum limit of $19,900$, indicating a dense graph. The matrix is preferred here because it offers $O(1)$ edge lookups and takes less overhead memory than pointers in a linked list.

---

### Q2. Show how to implement both enqueue and dequeue in $O(1)$ time using a singly linked list. State which pointers you maintain and why both operations stay $O(1)$.
- **Pointers Maintained:**
  - `front`: points to the first node of the list.
  - `rear`: points to the last node of the list.
- **Operations:**
  - **Enqueue(x):**
    1. Create a new node.
    2. If the queue is empty, set `front = rear = new_node`.
    3. If not empty, set `rear.next = new_node` and update `rear = new_node`.
    - *Why $O(1)$:* Access is direct via the `rear` pointer; no traversal is needed.
  - **Dequeue():**
    1. If empty, return error.
    2. Store data from `front`.
    3. Update `front = front.next`. If `front` becomes `NULL`, set `rear = NULL`.
    4. Free the old node.
    - *Why $O(1)$:* Access is direct via the `front` pointer.

---

### Q3. Run Bellman-Ford on a 4-node graph containing one negative edge. Explain why Dijkstra may fail here, and how Bellman-Ford detects a negative cycle.
Let the graph be $V = \{A, B, C, D\}$, with edges: $A \xrightarrow{4} B$, $B \xrightarrow{-2} C$, $C \xrightarrow{1} D$, and $A \xrightarrow{1} C$.
- **Bellman-Ford Trace:**
  - Initialize distances: $d(A) = 0$, $d(B) = d(C) = d(D) = \infty$.
  - **Iteration 1:**
    - Relax $A \xrightarrow{4} B \implies d(B) = 4$.
    - Relax $A \xrightarrow{1} C \implies d(C) = 1$.
  - **Iteration 2:**
    - Relax $B \xrightarrow{-2} C \implies d(C) = \min(1, 4-2) = 1$ (no change).
    - Relax $C \xrightarrow{1} D \implies d(D) = 2$.
  - **Iteration 3:** No changes occur. Final distances: $d(A)=0, d(B)=4, d(C)=1, d(D)=2$.
- **Why Dijkstra Fails:** Dijkstra assumes once a node is visited/closed, its shortest path is finalized. If a negative edge is processed later, it might yield a shorter path to an already closed node, which Dijkstra cannot update.
- **Negative Cycle Detection:** Bellman-Ford runs a $V$-th iteration (4th iteration here). If any distance value decreases during this iteration, it indicates a negative cycle exists.

---

### Q4. An algorithm takes 21 steps on a $7\times7$ input following $T(n) = k \cdot n^c$ behavior. Derive the step count for an $n \times n$ input and compute it for $n = 14$.
Assuming the step count depends on the dimension $n$:
- **Case 1: Linear Scaling ($c=1$):**
  $$T(7) = k \cdot 7 = 21 \implies k = 3 \implies T(n) = 3n$$
  For $n = 14$: $T(14) = 3 \times 14 = \mathbf{42\text{ steps}}$.
- **Case 2: Cubic Scaling ($c=3$ - Matrix Multiplication):**
  $$T(7) = k \cdot 7^3 = 343k = 21 \implies k = \frac{21}{343} = \frac{3}{49}$$
  $$T(n) = \frac{3}{49} n^3$$
  For $n = 14$: $T(14) = \frac{3}{49} \times 2744 = 3 \times 56 = \mathbf{168\text{ steps}}$.

---

### Q5. Given the recurrence $T(n) = 2T(n/2) + n$, solve it using the Master theorem and name one algorithm with this recurrence.
- **Parameters:** $a = 2, b = 2, f(n) = n$.
- **Compare:** $n^{\log_b a} = n^{\log_2 2} = n^1 = n$.
- Since $f(n) = \Theta(n^{\log_b a}) = \Theta(n)$, **Case 2** of the Master Theorem applies.
- **Solution:** $T(n) = \Theta(n \log n)$.
- **Algorithm:** **Merge Sort**.

---

### Q6. Insert the keys 42, 17, 55, 8, 29, 61, 50 into an initially empty BST. Draw the tree and give its inorder traversal. What is the worst-case height for 7 keys?
- **Tree Structure:**
```text
        42
       /  \
      17   55
     /  \  / \
    8   29 50 61
```
- **Inorder Traversal (always sorted):** `8, 17, 29, 42, 50, 55, 61`.
- **Worst-Case Height:** A skewed BST (where keys are inserted in sorted order) has a height of **6** (0-indexed).

---

### Q7. Compare quicksort and mergesort with respect to: worst-case complexity, stability, and extra memory. When would you prefer each?
| Feature | Quick Sort | Merge Sort |
| :--- | :--- | :--- |
| **Worst-Case Time** | $O(n^2)$ | $O(n \log n)$ |
| **Stability** | Unstable | Stable |
| **Extra Memory** | $O(\log n)$ (stack space) | $O(n)$ (temp arrays) |

- **Prefer Quick Sort:** When memory is highly constrained (in-place requirement) and average-case speed is critical.
- **Prefer Merge Sort:** When sorting linked lists, or when stability is required (preserving order of duplicate elements).

---

### Q8. A hash table of size 11 uses linear probing. Insert keys 22, 33, 44, 12, 23 with $h(k) = k \bmod 11$. Show the final table and count total probes.
- **Insertions:**
  - 22: $22 \bmod 11 = 0$. Index 0. (1 probe)
  - 33: $33 \bmod 11 = 0 \rightarrow$ Collision at 0. Probes index 1. (2 probes)
  - 44: $44 \bmod 11 = 0 \rightarrow$ Collision at 0, 1. Probes index 2. (3 probes)
  - 12: $12 \bmod 11 = 1 \rightarrow$ Collision at 1, 2. Probes index 3. (3 probes)
  - 23: $23 \bmod 11 = 1 \rightarrow$ Collision at 1, 2, 3. Probes index 4. (4 probes)
- **Final Table:**
  `[0: 22, 1: 33, 2: 44, 3: 12, 4: 23, 5: empty, ..., 10: empty]`
- **Total Probes:** $1 + 2 + 3 + 3 + 4 = \mathbf{13\text{ probes}}$.

---

### Q9. Explain the difference between a B-tree and a B+ tree. Why are B+ trees preferred for database indexing?
- **Differences:**
  - **Data Storage:** B-tree stores keys and record pointers in both internal and leaf nodes. B+ tree stores all actual records/data pointers *only* in the leaf nodes; internal nodes store only index keys.
  - **Leaf Links:** Leaf nodes of a B+ tree are linked sequentially as a linked list; B-tree leaf nodes are independent.
- **Why B+ is preferred:**
  1. **Larger Fan-out:** Internal nodes have no data pointers, making them smaller and allowing more keys per node. This reduces the height of the tree.
  2. **Fast Range Queries:** The linked list at the leaf level allows scanning records in $O(\log n + k)$ time instead of traversing up and down the tree structure.

---

### Q10. State the greedy choice used by Kruskal's algorithm. For a graph with 6 vertices and 9 weighted edges of your choosing, trace the algorithm and give the MST cost.
- **Greedy Choice:** Sort all edges in non-decreasing order of weight, and repeatedly select the edge with the lowest weight that does not form a cycle in the current forest.
- **Graph:** Vertices $V = \{1, 2, 3, 4, 5, 6\}$.
  - Edges: $(1-2, 1)$, $(2-3, 2)$, $(3-4, 3)$, $(4-5, 4)$, $(5-6, 5)$, $(1-6, 6)$, $(2-5, 7)$, $(3-6, 8)$, $(1-4, 9)$.
- **Trace:**
  - Select $(1-2, 1)$ $\implies$ MST edges: $\{(1-2)\}$
  - Select $(2-3, 2)$ $\implies$ MST edges: $\{(1-2), (2-3)\}$
  - Select $(3-4, 3)$ $\implies$ MST edges: $\{(1-2), (2-3), (3-4)\}$
  - Select $(4-5, 4)$ $\implies$ MST edges: $\{(1-2), (2-3), (3-4), (4-5)\}$
  - Select $(5-6, 5)$ $\implies$ MST edges: $\{(1-2), (2-3), (3-4), (4-5), (5-6)\}$ (Contains all 6 vertices, stop).
- **MST Cost:** $1 + 2 + 3 + 4 + 5 = \mathbf{15}$.

---

## 4.2 Database Management Systems (8)

### Q11. Relation employee(id, name, salary) has 8 tuples and works_on(id, project, hours) has 20 tuples. How many tuples does SELECT * FROM employee, works_on return? How many if a natural join is used and every works_on.id matches?
1. **Cross Join (`SELECT * FROM employee, works_on`):**
   - Returns the Cartesian product: $|Employee| \times |Works\_on| = 8 \times 20 = \mathbf{160\text{ tuples}}$.
2. **Natural Join (every `works_on.id` matches):**
   - Since every ID in the 20 tuples of `works_on` matches exactly one ID in the `employee` table, the natural join yields exactly one row per `works_on` tuple.
   - **Result:** $\mathbf{20\text{ tuples}}$.

---

### Q12. A B+ tree index has order $n = 128$. What is the maximum number of record pointers a leaf node can hold? What is the maximum number of children of an internal node?
- For an order $n$ B+ tree:
  - An internal node can have at most $n$ children/pointers.
  - A leaf node can hold at most $n-1$ key-value pairs/record pointers.
- **Maximum record pointers in leaf node:** $128 - 1 = \mathbf{127}$.
- **Maximum children of internal node:** $\mathbf{128}$.

---

### Q13. Write a single SQL UPDATE that raises price by 10% where price < 500 and reduces it by 10% where price > 2000, leaving other rows unchanged.
```sql
UPDATE Products
SET price = CASE
    WHEN price < 500 THEN price * 1.10
    WHEN price > 2000 THEN price * 0.90
    ELSE price
END;
```

---

### Q14. Complete a trigger that, after every INSERT into orders, updates stock in the products table. Write the full CREATE TRIGGER statement.
```sql
CREATE TRIGGER update_stock
AFTER INSERT ON orders
FOR EACH ROW
BEGIN
    UPDATE products
    SET stock = stock - NEW.quantity
    WHERE product_id = NEW.product_id;
END;
```

---

### Q15. Given R(A,B,C,D) with FDs A->B, B->C, decide the highest normal form of R and decompose it to BCNF. Show that your decomposition is lossless.
1. **Find Candidate Keys:**
   - $D$ is not on the RHS of any FD.
   - $(AD)^+ = \{A, D, B, C\} = R$.
   - **Candidate Key:** $AD$.
2. **Identify Highest Normal Form:**
   - **1NF:** Satisfied (attributes are atomic).
   - **2NF:** Failed. We have $A \rightarrow B$, where $A$ is a subset of candidate key $AD$ (partial dependency).
   - **Highest Normal Form:** **1NF**.
3. **BCNF Decomposition:**
   - Step 1: Decompose on partial dependency $A \rightarrow B \implies R_1(A, B)$ and $R_2(A, C, D)$.
   - Step 2: In $R_2$, we have FD $B \rightarrow C$ which manifests as $A \rightarrow C$ (via $A \rightarrow B \rightarrow C$). Decompose $R_2$ on $A \rightarrow C \implies R_3(A, C)$ and $R_4(A, D)$.
   - **Final relations:** $R_1(A, B)$, $R_3(A, C)$, $R_4(A, D)$.
4. **Lossless Join Proof:**
   - $R_1 \cap R_3 = \{A\}$, which is the primary key of $R_1$. Thus, $R_1 \bowtie R_3$ is lossless.
   - $(R_1 \cup R_3) \cap R_4 = \{A\}$, which is the primary key of $R_1 \cup R_3$. Thus, the decomposition is lossless.

---

### Q16. Define each ACID property in one sentence and give a one-line banking example where losing that property causes a concrete failure.
1. **Atomicity:** All operations of a transaction must complete successfully or none do.
   - *Failure:* Money is debited from Account A, but the system crashes before crediting Account B.
2. **Consistency:** A transaction must transition the database from one valid state to another.
   - *Failure:* A transfer occurs that results in the total bank balance changing.
3. **Isolation:** Concurrent transactions must execute without interference.
   - *Failure:* Two transfers read the same balance and update it simultaneously, causing a lost update.
4. **Durability:** Once committed, transaction effects must survive system failures.
   - *Failure:* A successful deposit is lost from memory after a sudden power outage.

---

### Q17. Compare RAID 0, RAID 1, and RAID 5 in terms of redundancy, minimum disks, and read/write performance.
| Feature | RAID 0 (Striping) | RAID 1 (Mirroring) | RAID 5 (Distributed Parity) |
| :--- | :--- | :--- | :--- |
| **Redundancy** | None | Full (Mirror) | Single disk failure tolerance |
| **Min Disks** | 2 | 2 | 3 |
| **Read Speed** | Very High | High | High |
| **Write Speed** | Very High | Low | Low (due to parity overhead) |

---

### Q18. Two transactions T1 and T2 both read and then update the same balance. Show an interleaving that produces a lost update, and state which locking protocol prevents it.
- **Interleaving:**
  1. $T_1$ reads Balance $B = 100$.
  2. $T_2$ reads Balance $B = 100$.
  3. $T_1$ writes $B = 100 - 10 = 90$.
  4. $T_2$ writes $B = 100 - 20 = 80$ (overwrites $T_1$'s update, losing it).
- **Prevention:** **Two-Phase Locking (2PL)** protocol prevents this.

---

## 4.3 Operating Systems (8)

### Q19. Processes P1..P4 arrive at times 0,1,2,3 with burst times 8,4,9,5. Draw the Gantt chart for SJF (non-preemptive) and compute the average waiting time.
- **Execution Order (Non-preemptive SJF):**
  - At $t=0$, only $P_1$ has arrived. Run $P_1$ until $t=8$.
  - At $t=8$, processes $P_2, P_3, P_4$ are ready. Burst times: $P_2=4$, $P_4=5$, $P_3=9$. Run $P_2$ from $8-12$.
  - Run $P_4$ from $12-17$.
  - Run $P_3$ from $17-26$.

- **Gantt Chart:**
```text
|   P1   |  P2  |   P4   |     P3     |
0        8     12       17           26
```
- **Waiting Times ($WT = \text{Start Time} - \text{Arrival Time}$):**
  - $P_1: 0 - 0 = 0$
  - $P_2: 8 - 1 = 7$
  - $P_4: 12 - 3 = 9$
  - $P_3: 17 - 2 = 15$
- **Average Waiting Time:** $\frac{0 + 7 + 9 + 15}{4} = \mathbf{7.75\text{ time units}}$.

---

### Q20. A system uses 4 KB pages with a 32-bit logical address. How many bits form the offset? How many entries does a single-level page table have?
- **Page Size:** 4 KB $= 2^{12}$ bytes $\implies$ **Offset bits = 12**.
- **Page Number Bits:** $32 - 12 = 20$ bits.
- **Page Table Entries:** $2^{20} = \mathbf{1,048,576\text{ entries}}$.

---

### Q21. For the reference string 1,2,3,4,1,2,5,1,2,3,4,5 with 3 frames, count page faults under FIFO and LRU. Which performs better here?
String: `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`
1. **FIFO:**
   - `1`: [1] (Fault)
   - `2`: [1, 2] (Fault)
   - `3`: [1, 2, 3] (Fault)
   - `4`: [2, 3, 4] (Fault, 1 evicted)
   - `1`: [3, 4, 1] (Fault, 2 evicted)
   - `2`: [4, 1, 2] (Fault, 3 evicted)
   - `5`: [1, 2, 5] (Fault, 4 evicted)
   - `1`: [1, 2, 5] (Hit)
   - `2`: [1, 2, 5] (Hit)
   - `3`: [2, 5, 3] (Fault, 1 evicted)
   - `4`: [5, 3, 4] (Fault, 2 evicted)
   - `5`: [5, 3, 4] (Hit)
   - **FIFO Page Faults:** **9**.

2. **LRU:**
   - `1`: [1] (Fault)
   - `2`: [1, 2] (Fault)
   - `3`: [1, 2, 3] (Fault)
   - `4`: [2, 3, 4] (Fault, 1 evicted)
   - `1`: [3, 4, 1] (Fault, 2 evicted)
   - `2`: [4, 1, 2] (Fault, 3 evicted)
   - `5`: [1, 2, 5] (Fault, 4 evicted)
   - `1`: [2, 5, 1] (Hit)
   - `2`: [5, 1, 2] (Hit)
   - `3`: [1, 2, 3] (Fault, 5 evicted)
   - `4`: [2, 3, 4] (Fault, 1 evicted)
   - `5`: [3, 4, 5] (Fault, 2 evicted)
   - **LRU Page Faults:** **10**.
- **Result:** **FIFO** performs better here (9 faults vs 10 faults).

---

### Q22. State the four necessary conditions for deadlock. For each, name one prevention technique.
1. **Mutual Exclusion:** Make resources shareable (e.g., spooling printers).
2. **Hold and Wait:** Force processes to request all resources at start (no waiting while holding).
3. **No Preemption:** If resource cannot be allocated, preallocated resources are forcibly released.
4. **Circular Wait:** Impose a total ordering on all resource allocations.

---

### Q23. Using semaphores, write pseudocode for the producer-consumer problem with a bounded buffer of size N. Identify each semaphore's initial value.
- **Semaphores:**
  - `mutex = 1` (binary semaphore for critical section access).
  - `empty = N` (counting semaphore tracking empty slots).
  - `full = 0` (counting semaphore tracking filled slots).

```text
Producer:
    while (true):
        produce item
        wait(empty)
        wait(mutex)
        add item to buffer
        signal(mutex)
        signal(full)

Consumer:
    while (true):
        wait(full)
        wait(mutex)
        remove item from buffer
        signal(mutex)
        signal(empty)
        consume item
```

---

### Q24. Explain the difference between a process and a thread. Why is context switching between threads of the same process cheaper?
- **Difference:** A process is an independent execution unit with its own virtual memory space allocated by the OS. A thread is a lightweight execution unit *within* a process that shares the parent process's memory space and resources.
- **Cheaper Context Switching:** Switching between threads of the same process does not require modifying the page table or flushing the TLB cache, which are the most computationally expensive parts of process context switching.

---

### Q25. Run the Banker's algorithm on a system with 3 resource types and 4 processes and determine whether the state is safe.
Assume resources $A, B, C$ with total units $(10, 5, 7)$.
- **Allocation:**
  - $P_0(0,1,0), P_1(2,0,0), P_2(3,0,2), P_3(2,1,1)$ $\implies$ Total Allocated = $(7, 2, 3)$.
- **Available:** $\text{Total} - \text{Allocated} = (3, 3, 4)$.
- **Max Need:**
  - $P_0(7,5,3), P_1(3,2,2), P_2(9,0,2), P_3(2,2,2)$
- **Remaining Need ($\text{Max} - \text{Allocation}$):**
  - $P_0(7,4,3), P_1(1,2,2), P_2(6,0,0), P_3(0,1,1)$
- **Trace:**
  - Compare available $(3,3,4)$ to needs. $P_3$ needs $(0,1,1) \le (3,3,4)$ $\implies$ Run $P_3$.
    - New Available = $(3,3,4) + (2,1,1) = (5,4,5)$.
  - $P_1$ needs $(1,2,2) \le (5,4,5)$ $\implies$ Run $P_1$.
    - New Available = $(5,4,5) + (2,0,0) = (7,4,5)$.
  - $P_0$ needs $(7,4,3) \le (7,4,5)$ $\implies$ Run $P_0$.
    - New Available = $(7,4,5) + (0,1,0) = (7,5,5)$.
  - $P_2$ needs $(6,0,0) \le (7,5,5)$ $\implies$ Run $P_2$.
- **Result:** Safe sequence exists: $\langle P_3, P_1, P_0, P_2 \rangle$. The state is **safe**.

---

### Q26. What is thrashing? Describe one way the OS detects it and one way it responds.
- **Thrashing:** A state where a system spends more time page faulting and swapping pages in/out of secondary storage than executing actual instructions.
- **Detection:** Monitoring CPU utilization. If CPU utilization is low while page fault frequency is extremely high, the OS detects thrashing.
- **Response:** Implementing a **Working Set Model** to allocate sufficient frames to active processes, or suspending/terminating low-priority processes to free memory.

---

## 4.4 Computer Networks (8)

### Q27. You are given the network 172.16.0.0/16 and must create at least 512 subnets. Determine the new subnet mask, the number of hosts per subnet, and the address range of the third subnet.
1. **Subnet Mask:**
   - To get $512$ subnets, we need $9$ subnet bits (since $2^9 = 512$).
   - New prefix length: $16 + 9 = 25$ bits.
   - **Subnet Mask:** `/25` (or `255.255.255.128`).
2. **Hosts per Subnet:**
   - Remaining host bits = $32 - 25 = 7$.
   - **Hosts:** $2^7 - 2 = \mathbf{126\text{ usable hosts}}$.
3. **Third Subnet Address Range:**
   - Subnet size = $128$ IP addresses.
   - Subnet 1: `172.16.0.0` to `172.16.0.127`
   - Subnet 2: `172.16.0.128` to `172.16.0.255`
   - **Subnet 3 Range:** `172.16.1.0` to `172.16.1.127` (Usable hosts: `172.16.1.1` to `172.16.1.126`).

---

### Q28. If every device in a network of n devices is directly connected to every other device, name the topology and derive the number of links required for $n = 12$.
- **Topology:** **Mesh Topology** (Full Mesh).
- **Formula:** $\text{Links} = \frac{n(n-1)}{2}$.
- For $n = 12$:
  $$\text{Links} = \frac{12 \times 11}{2} = \mathbf{66\text{ links}}.$$

---

### Q29. A new phone system allows only one party to transmit at a time, but either side may initiate. Name this transmission mode and contrast it with the mode used by normal mobile calls.
- **Transmission Mode:** **Half-Duplex**.
- **Contrast:** Normal mobile calls use **Full-Duplex** transmission, which allows both parties to transmit and receive data simultaneously over separate frequency channels.

---

### Q30. List the OSI layers top to bottom and place these correctly: TCP, IP, Ethernet, HTTP, fiber-optic signaling.
1. **Application Layer:** HTTP
2. **Presentation Layer**
3. **Session Layer**
4. **Transport Layer:** TCP
5. **Network Layer:** IP
6. **Data Link Layer:** Ethernet
7. **Physical Layer:** Fiber-optic signaling

---

### Q31. Explain the TCP three-way handshake with a labeled diagram of flags and sequence numbers.
The three-way handshake establishes a reliable TCP connection:
1. **Client $\rightarrow$ Server:** Sends `SYN` (Synchronize) packet with a random client sequence number `Seq = x`.
2. **Server $\rightarrow$ Client:** Responds with `SYN-ACK` packet. Sets flags `SYN = 1, ACK = 1`, sequence number `Seq = y`, and acknowledgment number `Ack = x + 1`.
3. **Client $\rightarrow$ Server:** Sends `ACK` packet. Sets flag `ACK = 1`, sequence number `Seq = x + 1`, and acknowledgment number `Ack = y + 1`.

```text
Client                       Server
  | ----- SYN (Seq=x) ----->   |
  | <--- SYN-ACK (Seq=y, ----  |
  |      Ack=x+1) ------------ |
  | ----- ACK (Seq=x+1, -----> |
  |      Ack=y+1) ------------ |
```

---

### Q32. Distance vector vs link state routing: compare convergence speed, message overhead, and the count-to-infinity problem. Name one protocol of each type.
| Feature | Distance Vector | Link State |
| :--- | :--- | :--- |
| **Convergence Speed** | Slow | Fast |
| **Message Overhead** | Low (only exchanges with neighbors) | High (floods entire network) |
| **Count-to-Infinity** | Vulnerable | Immune |
| **Example Protocol** | **RIP** | **OSPF** |

---

### Q33. A 1500-byte frame is sent over a 10 Mbps link with 5 ms propagation delay. Compute transmission delay and total latency for one frame.
- **Data Size ($L$):** 1500 bytes $= 1500 \times 8 = 12,000$ bits.
- **Bandwidth ($R$):** 10 Mbps $= 10^7$ bps.
- **Transmission Delay ($D_{tx}$):**
  $$D_{tx} = \frac{L}{R} = \frac{12,000}{10,000,000} = 0.0012\text{ s} = \mathbf{1.2\text{ ms}}$$
- **Total Latency ($D_{total}$):**
  $$D_{total} = D_{tx} + D_{prop} = 1.2\text{ ms} + 5.0\text{ ms} = \mathbf{6.2\text{ ms}}.$$

---

### Q34. Compute the CRC for data 1101011011 with generator 10011, showing the division steps.
- **Generator length:** 5 bits $\implies$ append 4 zeros to data: `11010110110000`.
- **Modulo-2 XOR Division:**
```text
Generator: 10011 ) 11010110110000 ( Quotient
                   10011
                   -----
                    10011
                    10011
                    -----
                     00001011
                         10011
                         -----
                          010000
                           10011
                           -----
                            001100
                              10011
                              -----
                               10110
                               10011
                               -----
                                01010  --> Remainder/CRC: 1010
```
- **CRC Remainder:** **1010**

---

## 4.5 Digital Logic Design (7)

### Q35. Given F1 = A + B and F2 = AB, implement each using (a) the minimum number of NAND gates only, and (b) the minimum number of NOR gates only.
1. **NAND gates only:**
   - $F_2 = AB = \overline{\overline{AB}}$ (2 NAND gates).
   - $F_1 = A+B = \overline{\overline{A} \cdot \overline{B}}$ (3 NAND gates: 2 as inverters, 1 to combine).
2. **NOR gates only:**
   - $F_1 = A+B = \overline{\overline{A+B}}$ (2 NOR gates).
   - $F_2 = AB = \overline{\overline{A} + \overline{B}}$ (3 NOR gates: 2 as inverters, 1 to combine).

---

### Q36. Simplify $F(A,B,C,D) = \sum m(0,1,2,5,8,9,10)$ using a K-map and draw the minimal circuit.
- **Cells (1s):** 0, 1, 2, 5, 8, 9, 10.
- **Groups:**
  - Quad 1 (cells 0, 1, 8, 9) $\implies$ $B'C'$
  - Quad 2 (cells 0, 2, 8, 10) $\implies$ $B'D'$
  - Pair 3 (cells 1, 5) $\implies$ $A'C'D$
- **Minimized Expression:** $F = B'C' + B'D' + A'C'D$

---

### Q37. Design a mod-6 synchronous counter using JK flip-flops. Show the state table and excitation inputs.
State sequence: $000 \rightarrow 001 \rightarrow 010 \rightarrow 011 \rightarrow 100 \rightarrow 101 \rightarrow 000$.
- **Excitation Table (extract):**
| $Q_2 Q_1 Q_0$ | $Q_{2(next)} Q_{1(next)} Q_{0(next)}$ | $J_2 K_2$ | $J_1 K_1$ | $J_0 K_0$ |
| :--- | :--- | :--- | :--- | :--- |
| `000` | `001` | `0X` | `0X` | `1X` |
| `001` | `010` | `0X` | `1X` | `X1` |
| `010` | `011` | `0X` | `X0` | `1X` |
| `011` | `100` | `1X` | `X1` | `X1` |
| `100` | `101` | `X0` | `0X` | `1X` |
| `101` | `000` | `X1` | `0X` | `X1` |

Using K-maps:
- $J_0 = 1, K_0 = 1$
- $J_1 = Q_2'Q_0, K_1 = Q_0$
- $J_2 = Q_1Q_0, K_2 = Q_0$

---

### Q38. Convert $(2AF)_{16}$ to binary, octal, and decimal. Then compute the 8-bit 2's complement representation of -83.
1. **Hex to Bin/Oct/Dec:**
   - Binary: `0010 1010 1111` $\implies$ **`1010101111`**.
   - Octal: Grouping binary by 3 $\rightarrow$ `1 010 101 111` $\implies$ **`1257`**.
   - Decimal: $2 \times 16^2 + 10 \times 16 + 15 = 512 + 160 + 15 = \mathbf{687}$.
2. **8-bit 2's complement of -83:**
   - $+83$ in binary: `01010011`.
   - Invert bits (1's complement): `10101100`.
   - Add 1: **`10101101`**.

---

### Q39. Derive the truth table and gate-level circuit of a full adder using only two half adders and one OR gate.
- **Logic Equations:**
  - $Sum = A \oplus B \oplus C_{in}$
  - $C_{out} = AB + C_{in}(A \oplus B)$
- **Wiring:**
  - Half Adder 1 takes inputs $A$ and $B$, producing $S_1 = A \oplus B$ and $C_1 = AB$.
  - Half Adder 2 takes inputs $S_1$ and $C_{in}$, producing $Sum = S_1 \oplus C_{in}$ and $C_2 = S_1 \cdot C_{in}$.
  - Connect $C_1$ and $C_2$ to the OR gate to output $C_{out} = C_1 + C_2$.

---

### Q40. Design a 4-to-1 multiplexer from 2-to-1 multiplexers. How many are needed?
- **Number needed:** **3**.
- **Design:**
  - Level 1: MUX A (takes inputs $I_0, I_1$ with select line $S_0$), MUX B (takes inputs $I_2, I_3$ with select line $S_0$).
  - Level 2: MUX C (takes outputs of MUX A and MUX B as inputs, with select line $S_1$). The output of MUX C is the final output.

---

### Q41. Draw the state diagram of a Moore machine that outputs 1 whenever the last three input bits are 101.
```text
States:
- S0: Reset/Start state.
- S1: Pattern matched '1'.
- S2: Pattern matched '10'.
- S3: Pattern matched '101' (Moore Output = 1).

Transitions:
- S0 --(1)--> S1, S0 --(0)--> S0
- S1 --(0)--> S2, S1 --(1)--> S1
- S2 --(1)--> S3, S2 --(0)--> S0
- S3 --(0)--> S2, S3 --(1)--> S1
```

---

## 4.6 Theory of Computation & Compilers (6)

### Q42. Write a regular expression for the set of all binary strings containing at least one 0 and at least one 1. Justify briefly.
- **Regular Expression:** `(0+1)*0(0+1)*1(0+1)* + (0+1)*1(0+1)*0(0+1)*`
- **Justification:** Any such string must either have a `0` appearing before a `1` (captured by the first term) or a `1` appearing before a `0` (captured by the second term).

---

### Q43. Draw a DFA that accepts binary strings divisible by 3. How many states are required and why can it not be done with fewer?
- **States:** 3 states ($q_0$ representing remainder 0, $q_1$ for remainder 1, $q_2$ for remainder 2).
- **Transitions:**
  - $q_0 \xrightarrow{0} q_0$, $q_0 \xrightarrow{1} q_1$
  - $q_1 \xrightarrow{0} q_2$, $q_1 \xrightarrow{1} q_0$
  - $q_2 \xrightarrow{0} q_1$, $q_2 \xrightarrow{1} q_2$
- **Why it cannot be done with fewer:** By Myhill-Nerode theorem, division by 3 partition the binary strings into exactly 3 equivalence classes corresponding to remainders $\{0, 1, 2\}$, which requires at least 3 distinct states.

---

### Q44. Convert the NFA with transitions $q_0 \xrightarrow{a} \{q_0, q_1\}$, $q_1 \xrightarrow{b} \{q_2\}$ ($q_2$ accepting) into an equivalent DFA using subset construction.
DFA states:
- Start state: $[q_0]$.
- **Transitions:**
  - $[q_0] \xrightarrow{a} [q_0, q_1]$
  - $[q_0] \xrightarrow{b} \emptyset$
  - $[q_0, q_1] \xrightarrow{a} [q_0, q_1]$
  - $[q_0, q_1] \xrightarrow{b} [q_2]$
  - $[q_2] \xrightarrow{a} \emptyset$
  - $[q_2] \xrightarrow{b} \emptyset$
- **Accepting state:** $[q_2]$.

---

### Q45. Rank LL(1), SLR, LALR, and CLR parsers by the typical size of their parsing tables, and state which grammars each can handle.
- **Size Ranking (Smallest to Largest):**
  $$\text{LL}(1) < \text{SLR} \approx \text{LALR} \ll \text{CLR}$$
- **Grammar Capabilities:**
  - LL(1): Can only parse non-left-recursive, factored LL(1) grammars.
  - SLR: Simple LR, handles simple shift-reduce conflicts.
  - LALR: Handles most practical programming language grammars (smaller states than CLR).
  - CLR: Most powerful; handles any LR(1) grammar.

---

### Q46. Show that the grammar $S \rightarrow S + S \mid S * S \mid id$ is ambiguous by giving two parse trees for $id + id * id$.
- **Parse Tree 1 (Left Grouping):**
  $(S + S) * S \implies (id + id) * id$.
- **Parse Tree 2 (Right Grouping):**
  $S + (S * S) \implies id + (id * id)$.
- Since two unique parse trees exist for the same input string, the grammar is ambiguous.

---

### Q47. Is the language $\{ a^n b^n \mid n \ge 0 \}$ regular? Prove your answer with the pumping lemma.
- **No, it is not regular.**
- **Proof:**
  - Assume $L$ is regular. Let $p$ be the pumping length.
  - Choose string $s = a^p b^p \in L$.
  - By the lemma, $s = xyz$ where $|xy| \le p$ and $|y| > 0$.
  - Therefore, $y$ must consist solely of $a$'s (since it's in the first $p$ characters).
  - Pump $y$ to $xy^2z$. The resulting string will have more $a$'s than $b$'s, which is not in $L$. Contradiction.

---

## 4.7 OOP & Programming (6)

### Q48. Predict the output:
```java
String s = new String("exam");
String t = "exam";
String u = "exam";
System.out.print((s == t) + " "); 
System.out.print((t == u) + " "); 
System.out.print(s.equals(t));
```
- **Output:** `false true true`
- **Explanation:**
  - `s == t` is false because `s` was allocated on the heap, bypassing the pool checks, while `t` resides in the String Pool.
  - `t == u` is true because both literal references point to the same object in the String Constant Pool.
  - `s.equals(t)` is true because their character values are identical.

---

### Q49. Given class Outer containing a non-static class Inner, write the exact Java statement(s) needed to create an Inner object from outside Outer.
```java
Outer outer = new Outer();
Outer.Inner inner = outer.new Inner();
```

---

### Q50. In the Factory pattern, explain (a) why new product classes can be added without modifying client code, and (b) why the client never needs to know the concrete class names.
- (a) The client code interacts solely with the abstract Product interface. Instantiation is delegated to the Factory class. When a new product is added, only the factory configuration changes, leaving client code untouched.
- (b) Because the factory method returns the type of the abstract interface, hiding the concrete implementation details from the client.

---

### Q51. Differentiate method overloading from overriding with one code example each, and state which is resolved at compile time vs run time.
- **Overloading (Compile-Time):** Multiple methods with the same name but different signatures within the same class.
  ```java
  int add(int a, int b) { return a+b; }
  double add(double a, double b) { return a+b; }
  ```
- **Overriding (Run-Time):** Redefining a parent class method in the child class with the same signature.
  ```java
  class Animal { void sound() { System.out.println("Sound"); } }
  class Dog extends Animal { @Override void sound() { System.out.println("Bark"); } }
  ```

---

### Q52. What does this C snippet print, and why?
```c
#include <stdio.h>

void f() {
    static int c = 0;
    c++;
    printf("%d", c);
}

int main() {
    f(); f(); f();
    return 0;
}
```
- **Output:** `123`
- **Explanation:** The variable `c` is static, which means it is initialized to 0 only once and preserves its value across subsequent function calls.

---

### Q53. Explain why an abstract class may have constructors while an interface (pre-Java 8) may not, and when you would choose each.
- **Abstract Class:** Can have instance fields/states, so a constructor is needed to initialize the parent state when a subclass is instantiated.
- **Interface:** Pre-Java 8 interfaces cannot hold state (instance fields) and only specify behavior, hence they do not require constructors.
- **Choice:** Choose an Abstract Class when sharing state or partial implementation code. Choose an Interface when defining a protocol/contract for unrelated classes.

---

## 4.8 Architecture, Assembly & Discrete Math (7)

### Q54. Using only the instructions `mov a,b` and `add a,b` (and a register `k` holding constant 1 or -1), write assembly sequences implementing PUSH x and POP x with stack pointer register `sp`.
- **PUSH `x` (Decrement SP, then write):**
  ```assembly
  add sp, k        ; k contains -1 (assuming 1-byte elements)
  mov [sp], x
  ```
- **POP `x` (Read from SP, then increment):**
  ```assembly
  mov x, [sp]
  add sp, k        ; k contains 1
  ```

---

### Q55. A 5-stage pipeline runs 100 instructions with 2 stalls per data hazard occurring 20 times. Compute the speedup over a non-pipelined design.
- **Pipelined Execution Cycles ($C_{pipe}$):**
  - Ideal cycles = $5 + (100 - 1) = 104$ cycles.
  - Total Stalls = $20 \times 2 = 40$ cycles.
  - $C_{pipe} = 104 + 40 = 144$ cycles.
- **Non-Pipelined Execution Cycles ($C_{non\_pipe}$):**
  - $C_{non\_pipe} = 100 \times 5 = 500$ cycles.
- **Speedup:**
  $$\text{Speedup} = \frac{C_{non\_pipe}}{C_{pipe}} = \frac{500}{144} \approx \mathbf{3.47}$$

---

### Q56. A direct-mapped cache has 64 lines of 16 bytes each with 16-bit addresses. Split the address into tag, index, and offset bits.
- **Offset bits:** $\log_2(16\text{ bytes}) = 4$ bits.
- **Index bits:** $\log_2(64\text{ lines}) = 6$ bits.
- **Tag bits:** $16 - (6 + 4) = 6$ bits.
- **Address Split:** Tag = 6 bits, Index = 6 bits, Offset = 4 bits.

---

### Q57. An auditorium seats 900 people. How many seats must be occupied to guarantee two people share the same first and last initials (26 letters each)? Show the pigeonhole argument.
- **Pigeonholes ($m$):** Total possible unique initial combinations = $26 \times 26 = 676$.
- **Pigeons ($n$):** Number of occupied seats.
- **Pigeonhole Principle:** To guarantee at least two people fall into the same category, $n > m$.
- **Answer:** $676 + 1 = \mathbf{677\text{ occupied seats}}$.

---

### Q58. Write the logic (pseudocode) to compute the sum of all palindromic numbers between 100 and 999, and state the final sum's parity with reasoning.
```text
sum = 0
For X from 1 to 9:
    For Y from 0 to 9:
        palindrome = 100*X + 10*Y + X
        sum = sum + palindrome
```
- **Sum Parity:** **Even**.
- **Reasoning:** The sum is $49,500$ (see April 2019 Q24 for calculation), which is divisible by 2. Alternatively, sum of even terms always results in an even sum.

---

### Q59. How many ways can 5 distinct books be arranged on a shelf so that two particular books are never adjacent?
- **Total arrangements of 5 books:** $5! = 120$ ways.
- **Arrangements where they *are* adjacent:**
  - Treat the 2 books as a single block $\implies 4! = 24$ ways.
  - The 2 books can swap places inside the block $\implies 2! = 2$ ways.
  - Total adjacent arrangements = $24 \times 2 = 48$ ways.
- **Arrangements where they are *never* adjacent:** $120 - 48 = \mathbf{72\text{ ways}}$.

---

### Q60. Solve the recurrence $a_n = 3a_{n-1} - 2a_{n-2}$, $a_0 = 2$, $a_1 = 3$, and give a closed form.
- **Characteristic Equation:** $r^2 - 3r + 2 = 0 \implies (r-1)(r-2) = 0$.
- **Roots:** $r_1 = 1$, $r_2 = 2$.
- **General Solution:** $a_n = A \cdot (1)^n + B \cdot (2)^n = A + B \cdot 2^n$.
- **Apply Boundary Conditions:**
  - For $n=0$: $A + B = 2$
  - For $n=1$: $A + 2B = 3$
- **Solve for constants:** Subtracting the equations $\implies B = 1$, which gives $A = 1$.
- **Closed Form:** $a_n = \mathbf{1 + 2^n}$.
