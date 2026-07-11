# BUET M.Sc. in CSE Admission Test - April 2019 Session

**Time:** 1 Hour 30 Minutes  
**Total Marks:** 300 (30 Questions × 10 Marks each)

---

### Q1. Implementation of logic functions using minimum gates.
Functions: $F_1 = A + B$, $F_2 = AB$.
1. **Using Minimum NAND Gates:**
   - $F_2 = AB = \overline{\overline{AB}}$ (2 NAND gates: one for NAND, one as inverter).
   - $F_1 = A + B = \overline{\overline{A} \cdot \overline{B}}$ (3 NAND gates: two as inverters for inputs $A$ and $B$, one to NAND them).
2. **Using Minimum NOR Gates:**
   - $F_1 = A + B = \overline{\overline{A+B}}$ (2 NOR gates: one for NOR, one as inverter).
   - $F_2 = AB = \overline{\overline{A} + \overline{B}}$ (3 NOR gates: two as inverters for inputs $A$ and $B$, one to NOR them).

---

### Q2. For a graph with 100 vertices and more than 300 edges, which representation is preferred?
**Adjacency List** is preferred.
- **Reason:** The maximum possible edges in a simple graph with 100 vertices is $V(V-1)/2 = 100 \times 99 / 2 = 4950$. A graph with $300$ edges is **sparse** (since $E \ll V^2$).
- **Space Comparison:**
  - Adjacency Matrix requires $O(V^2) = 10,000$ cells.
  - Adjacency List requires $O(V + E) = 100 + 300 = 400$ node references, which is significantly more space-efficient.

---

### Q3. Java String Comparison Code Output.
```java
public static void main(String args[]) {
    String s = new String("hello");
    String ss = "hello";
    String sp = "hello";
    System.out.print(s.compareTo(ss) + " "); 
    System.out.print((s == ss) + " ");
    System.out.print((s == sp) + " ");
    System.out.print((ss == sp));
}
```
- **Output:** `0 false false true`
- **Explanation:**
  - `s.compareTo(ss)` returns `0` because their character sequences are identical.
  - `s == ss` evaluates to `false` because `s` is created using `new` on the heap, whereas `ss` references a string in the String Pool.
  - `s == sp` evaluates to `false` (same reason as above).
  - `ss == sp` evaluates to `true` because both literal references point to the same object in the String Pool.

---

### Q4. Bellman-Ford Algorithm with Negative Weights.
- The Bellman-Ford algorithm finds the shortest paths from a single source to all vertices in a weighted graph.
- It supports **negative edge weights**.
- It runs for $V-1$ iterations, relaxing all edges. If a further relaxation in the $V$-th iteration changes any distance, it indicates the presence of a **negative weight cycle** (and no finite shortest path exists).

---

### Q5. Enqueue and Dequeue using a Singly Linked List in $O(1)$ time.
Maintain both `head` (front) and `tail` (rear) pointers:
- **Enqueue:** Create new node, link `tail.next = new_node`, and update `tail = new_node`.
- **Dequeue:** Retrieve value from `head`, update `head = head.next`, and free the old head.
- **Time Complexity:** $O(1)$ since no traversal is required.

---

### Q6. Write assembly code for Push and Pop using only: `mov`, `add`.
Let the stack pointer be `SP`, and stack grows downwards in memory:
- **Push Register `A`:**
  ```assembly
  add SP, -2       ; Decrement stack pointer (assuming 16-bit word)
  mov [SP], A      ; Store A at the memory address pointed by SP
  ```
- **Pop into Register `B`:**
  ```assembly
  mov B, [SP]      ; Load data from stack into B
  add SP, 2        ; Increment stack pointer to free the slot
  ```

---

### Q7. Creating an object of a non-static Inner Class in Java.
```java
class Outer {
    class Inner {
        void display() { System.out.println("Inner class"); }
    }
}
// Instantiation:
Outer outer = new Outer();
Outer.Inner inner = outer.new Inner();
inner.display();
```

---

### Q8. SQL Update query with conditional cost adjustments.
```sql
UPDATE Products
SET cost = CASE 
    WHEN cost < 500 THEN cost * 1.10
    WHEN cost > 1000 THEN cost * 0.90
    ELSE cost
END;
```

---

### Q9. SQL Triggers.
A trigger is a database object that automatically executes a specified set of SQL statements when a specified event (such as `INSERT`, `UPDATE`, or `DELETE`) occurs on a table.

---

### Q10. Construct an NFA that accepts binary strings having an odd number of 1s or an even number of 0s.
Create two separate branches from the start state with $\epsilon$-transitions:
- **Branch 1 (Odd 1s):** Two-state NFA that toggles on reading `1` and loops on `0`.
- **Branch 2 (Even 0s):** Two-state NFA that toggles on reading `0` and loops on `1`.

```mermaid
graph LR
    S((Start)) -->|&epsilon;| Q0((Q0))
    S -->|&epsilon;| P0(((P0)))
    
    Q0 -->|0| Q0
    Q0 -->|1| Q1(((Q1)))
    Q1 -->|0| Q1
    Q1 -->|1| Q0
    
    P0 -->|1| P0
    P0 -->|0| P1((P1))
    P1 -->|1| P1
    P1 -->|0| P0
```

---

### Q11. Class Diagram of an Online Shopping Website.
Classes: `Customer`, `Order`, `Product`, `ShoppingCart`, `Payment`.
- Relationships: `Customer` has a `ShoppingCart` (1-to-1). `Customer` places `Order` (1-to-many). `Order` contains `Product` (many-to-many).

---

### Q12. State Diagram for the Online Shopping Website.
States: `Cart Empty` $\rightarrow$ `Item Added` $\rightarrow$ `Checkout` $\rightarrow$ `Payment Pending` $\rightarrow$ `Order Confirmed` $\rightarrow$ `Shipped` $\rightarrow$ `Delivered`.

---

### Q13. Software Maintenance Life Cycle (SMLC).
Phases:
1. **Identification & Classification** (bugs, enhancements)
2. **Analysis** (scope and impact)
3. **Design** (modifying structure)
4. **Implementation** (coding changes)
5. **Testing** (regression testing)
6. **Delivery & Deployment**.

---

### Q14. Levels of Software Testing.
1. **Unit Testing:** Tests individual components/functions in isolation.
2. **Integration Testing:** Tests interactions between combined modules.
3. **System Testing:** Tests the complete, integrated software package.
4. **Acceptance Testing:** Performed by the client to verify business requirements (Alpha/Beta testing).

---

### Q15. When does IDDFS perform worse than DFS?
**Iterative Deepening Depth-First Search (IDDFS)** performs worse than DFS in terms of overhead time when the solution is deep in the tree and the branching factor $b$ is small (e.g., in a narrow, deep tree). IDDFS repeatedly regenerates nodes at upper levels, adding $O(d)$ redundant checks.

---

### Q16. C Pointer Code Analysis.
If a function returns the address of a local variable (e.g., `int* func() { int x = 10; return &x; }`), it leads to a **dangling pointer** because the local variable stack memory is deallocated when the function returns.

---

### Q17. Relationship diagram between P, NP, NP-Hard, and NP-Complete.
Assuming $P \neq NP$:

```text
       _______________________
      |                       |
      |        NP-Hard        |
      |   _________________   |
      |  |                 |  |
      |  |   NP-Complete   |  |
      |__|_________________|__|
         |                 |
         |       NP        |
         |    _________    |
         |   |         |   |
         |   |    P    |   |
         |___|_________|___|
```

---

### Q18. C Function to reverse a string without using global variables.
```c
void reverseString(char* str) {
    int len = 0;
    while (str[len] != '\0') len++;
    for (int i = 0; i < len / 2; i++) {
        char temp = str[i];
        str[i] = str[len - 1 - i];
        str[len - 1 - i] = temp;
    }
}
```

---

### Q19. Elimination of Left Recursion.
For a rule: $A \rightarrow A\alpha \mid \beta$
We eliminate left recursion by introducing a new state $A'$:
$$A \rightarrow \beta A'$$
$$A' \rightarrow \alpha A' \mid \epsilon$$

---

### Q20. Limitation of Assembly Branch instructions (e.g., `beq`, `bne`).
Most conditional branch instructions in architectures like MIPS use a relative offset (e.g., 16-bit offset), which limits the branch target to a range of $[-32768, 32767]$ words from the current instruction. Branches outside this range require jump instructions (`j` or `jr`) which support larger absolute addresses.

---

### Q21. Java String manipulation code output.
Java strings are **immutable**. Operations like `str.replace()` return a new string, leaving the original string unchanged unless explicitly reassigned (e.g., `str = str.replace(...)`).

---

### Q22. Networking Topologies.
- **Mesh Topology:** Every device is connected directly to every other device. High redundancy, very expensive.
- **Star Topology:** All devices connect to a central hub/switch. Easy to manage, but the hub is a single point of failure.

---

### Q23. Subnet mask for 512 subnets.
To create 512 ($2^9$) subnets, we need to borrow $9$ host bits for the network prefix:
- If starting from Class B (`/16`), new prefix is $16 + 9 = 25$ bits.
- **Subnet Mask:** `/25` or `255.255.255.128`.

---

### Q24. Compute the sum of palindrome numbers between 100 and 999.
A three-digit palindrome is of the form $XYX$, where $X \in [1, 9]$ and $Y \in [0, 9]$.
- Value of $XYX = 100X + 10Y + X = 101X + 10Y$.
- Summing for all $9$ values of $X$ and $10$ values of $Y$:
  $$\sum_{X=1}^9 \sum_{Y=0}^9 (101X + 10Y) = \sum_{X=1}^9 \left( 1010X + 10 \times 45 \right) = \sum_{X=1}^9 (1010X + 450)$$
  $$\text{Sum} = 1010 \left( \frac{9 \times 10}{2} \right) + 9 \times 450 = 1010 \times 45 + 4050 = 45450 + 4050 = 49500$$
- **Answer:** $49,500$

---

### Q25. Pigeonhole Problem.
An auditorium has a seating capacity of 800. How many seats must be occupied to guarantee that at least two people seated have the same first and last initials?
- Total possible unique initial combinations (using 26 letters of the English alphabet) = $26 \times 26 = 676$.
- By the Pigeonhole Principle, to guarantee at least one match, the number of people (occupied seats) must exceed the number of categories.
- **Answer:** $676 + 1 = 677$ occupied seats.

---

### Q26. Page Memory Calculation.
Given page size = 4KB ($2^{12}$ bytes):
- Lower 12 bits of virtual address represent the page offset.
- Upper bits represent the virtual page number (translated to physical frame number using the page table).

---

### Q27. Memory Banking (Interleaving).
Memory banking splits main memory into multiple independent modules (banks).
- **Benefit:** Allows the CPU to access multiple memory banks in parallel, overlapping access latency and increasing effective memory bandwidth.
