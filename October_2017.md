# BUET M.Sc. in CSE Admission Test - October 2017 Session

**Time:** 1 Hour 30 Minutes  
**Total Marks:** 300 (30 Questions × 10 Marks each)

---

### Q1. If a matrix multiplication algorithm needs 21 steps for a $7 \times 7$ matrix multiplication, how many steps would it need for a $n \times n$ matrix multiplication?
We can analyze this using different scaling assumptions:
1. **Cubic Complexity ($O(n^3)$):** Standard matrix multiplication is $O(n^3)$. If the step function is $S(n) = c n^3$:
   $$S(7) = c \cdot 7^3 = 343c = 21 \implies c = \frac{21}{343} = \frac{3}{49}$$
   Thus, for a $n \times n$ matrix, it needs:
   $$S(n) = \frac{3}{49} n^3 \text{ steps}$$
2. **Linear Complexity in Dimension ($O(n)$):** If the steps scale linearly with the dimension ($S(n) = c n$):
   $$S(7) = 7c = 21 \implies c = 3 \implies S(n) = 3n \text{ steps}$$

---

### Q2. Explain the algorithm of how computers perform division.
Computers perform binary division using shift-and-subtract algorithms. The two main types are **Restoring Division** and **Non-Restoring Division**:
- **Restoring Division:**
  1. Initialize Register $A$ to 0, and Register $Q$ with the dividend. Register $M$ contains the divisor.
  2. Shift left register pair $AQ$.
  3. Subtract $M$ from $A$ ($A \leftarrow A - M$).
  4. If the sign bit of $A$ is 1 (negative), set $Q_0 = 0$ and *restore* $A$ by adding $M$ ($A \leftarrow A + M$). Otherwise, set $Q_0 = 1$.
  5. Repeat for all bits of the dividend.
- **Non-Restoring Division:** Avoids the restoration step by performing conditional additions/subtractions in subsequent steps based on the sign of $A$, reducing execution time.

---

### Q3. What are the bottlenecks of greedy AI algorithms?
- **Local Optima (Myopic Decisions):** Greedy algorithms make locally optimal choices at each step, which can lead to a suboptimal global solution (getting stuck in local maxima/minima).
- **No Backtracking:** Once a choice is made, it cannot be undone, even if it leads to a dead end.
- **Irreversibility:** In dynamic state spaces, greedy choices can prevent reaching the goal state entirely if the optimal path requires taking a temporary step backward.

---

### Q4. Why are AI algorithms designed after goals rather than problems?
- **Flexibility:** Goal-based agents focus on *what* state to achieve (the goal) rather than *how* to solve a specific hardcoded problem. This makes them highly adaptable to changing environments.
- **Explicit Knowledge Representation:** The agent can dynamically search and plan paths using explicit representations of actions and outcomes, rather than relying on a fixed, pre-compiled set of rules for a single problem.

---

### Q5. C Pointer Arithmetic (Multidimensional Arrays).
Given a 2D array `int A[3][4]`, explain:
- `A` points to the first row (type: `int (*)[4]`).
- `*A` or `A[0]` points to the first element of the first row (type: `int *`).
- `A + i` points to the $i$-th row.
- `*(A + i) + j` is the address of `A[i][j]`.
- `*(*(A + i) + j)` retrieves the value of `A[i][j]`.

---

### Q6. Insert a number in a sorted linked list using pointer notation (no array brackets `[]` allowed).
```c
struct Node {
    int data;
    struct Node* next;
};

void insertSorted(struct Node** head_ref, struct Node* new_node) {
    struct Node** current = head_ref;
    
    // Traverse using a pointer-to-pointer
    while (*current != NULL && (*current)->data < new_node->data) {
        current = &((*current)->next);
    }
    
    new_node->next = *current;
    *current = new_node;
}
```

---

### Q7. Rewrite Java Swing code using Lambda Expressions.
- **Traditional Anonymous Class:**
```java
button.addActionListener(new ActionListener() {
    @Override
    public void actionPerformed(ActionEvent e) {
        System.out.println("Button Clicked");
    }
});
```
- **Lambda Expression:**
```java
button.addActionListener(e -> System.out.println("Button Clicked"));
```

---

### Q8. Calculate factorial using standard C++ Threads (avoiding `pthread`).
```cpp
#include <iostream>
#include <thread>

void calculateFactorial(int n, unsigned long long* result) {
    unsigned long long fact = 1;
    for (int i = 1; i <= n; ++i) {
        fact *= i;
    }
    *result = fact;
}

int main() {
    int n = 10;
    unsigned long long result = 0;
    std::thread t(calculateFactorial, n, &result);
    t.join(); // Wait for thread to finish
    std::cout << "Factorial of " << n << " is: " << result << std::endl;
    return 0;
}
```

---

### Q9. ER Diagram.
An E-R diagram represents entities, their attributes, and relationships. (Represented using standard Chen or Crow's Foot notation; see April 2017 Q5 for a detailed example).

---

### Q10. SQL DDL code including constraints.
```sql
CREATE TABLE Departments (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    salary DECIMAL(10,2) CHECK (salary > 0),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES Departments(dept_id) ON DELETE SET NULL
);
```

---

### Q11. Computer Architecture Fill in the Blanks.
1. The CPU register that holds the address of the next instruction is the **Program Counter (PC)**.
2. **Instruction pipelining** increases instruction throughput.
3. The speedup of a pipeline is degraded by **stalls (hazards)**.
4. **Microprogramming** is an alternative to hardwired control units.

---

### Q12. Cache memory functional position, write-through vs write-back.
- **Position:** Placed between the CPU registers and main memory (L1, L2, L3 caches) to bridge the speed gap.
- **Write-Through Cache:**
  - *Mechanism:* Writes data to both the cache block and main memory simultaneously.
  - *Pros:* Simple to implement; memory is always consistent with cache.
  - *Cons:* Higher write latency due to slow main memory access.
- **Write-Back Cache:**
  - *Mechanism:* Writes data only to the cache block. The corresponding main memory block is updated only when the cache block is replaced (marked with a *dirty bit*).
  - *Pros:* Fast writes (doesn't wait for main memory).
  - *Cons:* More complex; memory is inconsistent with cache until write-back occurs.

---

### Q13. Why is the Intel Pentium a superscalar processor but the 80386 is not?
- **Pentium:** Has a dual-pipeline architecture (the U and V pipelines) that allows it to execute two instructions in parallel per clock cycle.
- **80386:** A traditional scalar processor with a single instruction execution unit, allowing it to execute at most one instruction per clock cycle.

---

### Q14. Advantages of AVR microcontrollers over the 80386 MPU.
1. **Single-chip Integration:** AVR contains CPU, RAM, ROM (Flash), and I/O peripherals on a single chip, whereas the 80386 requires external memory and I/O controllers.
2. **Power Efficiency:** AVR is optimized for low power consumption, making it suitable for battery-operated systems.
3. **RISC Architecture:** AVR uses a simplified RISC instruction set, executing most instructions in a single clock cycle, whereas the 80386 is CISC.

---

### Q15. Implement a Queue using a Linked List.
```c
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node* next;
};

struct Queue {
    struct Node *front, *rear;
};

void enqueue(struct Queue* q, int value) {
    struct Node* temp = (struct Node*)malloc(sizeof(struct Node));
    temp->data = value;
    temp->next = NULL;
    if (q->rear == NULL) {
        q->front = q->rear = temp;
        return;
    }
    q->rear->next = temp;
    q->rear = temp;
}

int dequeue(struct Queue* q) {
    if (q->front == NULL) return -1; // Queue empty
    struct Node* temp = q->front;
    int data = temp->data;
    q->front = q->front->next;
    if (q->front == NULL) q->rear = NULL;
    free(temp);
    return data;
}
```
- **Time Complexity:** $O(1)$ for both `enqueue` and `dequeue` operations.

---

### Q16. How can you search a number in $O(1)$ average complexity?
By using a **Hash Table (Hashing)**.
- A hash function maps the input keys to specific indices in an array.
- In the average case, searching, insertion, and deletion can be performed in $O(1)$ time. (Worst case can degrade to $O(n)$ in case of hash collisions, which are managed using Chaining or Open Addressing).

---

### Q17. Operating System Memory Math.
Given logical address bits and page size, calculate physical address:
- $\text{Logical Address} = \text{Page Number} + \text{Page Offset}$.
- $\text{Page Offset Bits} = \log_2(\text{Page Size})$.
- Physical Address is obtained by mapping the Page Number to the Frame Number via the page table, then appending the Page Offset.

---

### Q18. What are the four conditions for a Deadlock to occur?
1. **Mutual Exclusion:** At least one resource must be held in a non-shareable mode (only one process can use it at a time).
2. **Hold and Wait:** A process must be holding at least one resource and waiting to acquire additional resources held by other processes.
3. **No Preemption:** Resources cannot be forcibly taken from a process; they can only be released voluntarily.
4. **Circular Wait:** A closed chain of processes exists such that each process holds a resource that the next process in the chain is waiting to acquire.

---

### Q19. K-Map with Don't Cares.
Don't cares ($X$) can be grouped with minterms ($1$s) if they help form a larger group (like a quad or octet), which simplifies the expression. If they do not help form a larger group, they are left ungrouped (treated as 0).

---

### Q20. Convert a 100 MHz clock to 50 MHz and 25 MHz using only D Flip-Flops.
Connect the inverted output ($\bar{Q}$) of a D-FF to its own D input. This configuration acts as a **divide-by-2 frequency divider**.
- **Stage 1 (100 MHz $\rightarrow$ 50 MHz):** Connect the 100 MHz clock to the CLK input of the first D-FF. The output $Q_1$ will oscillate at 50 MHz.
- **Stage 2 (50 MHz $\rightarrow$ 25 MHz):** Connect $Q_1$ (50 MHz) to the CLK input of the second D-FF. The output $Q_2$ will oscillate at 25 MHz.

```text
100MHz CLK ---> [CLK  FF1  Q] ----------> 50MHz Clock (Q1)
                  ^       |
                  |___D___|
                  
50MHz (Q1)  ---> [CLK  FF2  Q] ----------> 25MHz Clock (Q2)
                  ^       |
                  |___D___|
```

---

### Q21. Waterfall Model Advantages and Disadvantages.
- **Advantages:**
  - Simple and easy to understand and manage.
  - Phased development ensures clear milestones and deliverables.
  - Works well for small projects where requirements are very clear and fixed.
- **Disadvantages:**
  - High risk and uncertainty; not suitable for complex or object-oriented projects.
  - Poor model for long and ongoing projects.
  - No working software is produced until late in the life cycle.
  - Hard to incorporate requirement changes once testing has started.

---

### Q22. Use Case Diagram of an E-commerce Service.
Actors: `Customer`, `Admin`, `Payment Gateway`.
- Customer Use Cases: `View Item`, `Add to Cart`, `Checkout`, `Make Payment`.
- Admin Use Cases: `Manage Inventory`, `Update Order Status`.
- Payment Gateway: `Process Payment` (extends `Make Payment`).

---

### Q23. Context-Free Grammar (CFG) for even-length non-empty palindromes over $\{a, b, c\}$.
Even-length palindromes have matching characters on both outer edges and must eventually resolve to a pair of matching characters (`aa`, `bb`, or `cc`).
- **CFG:**
  $$S \rightarrow aSa \mid bSb \mid cSc \mid aa \mid bb \mid cc$$

---

### Q24. Three-Operand Operations and Data Structures.
- **Meaning:** Instructions that specify three operands (typically two inputs and one destination, e.g., `ADD R1, R2, R3` representing $R1 = R2 + R3$).
- **Usefulness:** Minimizes register traffic and results in a more concise assembly program.
- **Data Structures in Compilers:**
  - **Quadruples:** Record structure with fields: `(op, arg1, arg2, result)`.
  - **Triples:** Record structure with fields: `(op, arg1, arg2)`. The result is referenced by the index of the triple itself.

---

### Q25. Villagers Logic Riddle (Liar vs Truthful).
- **Riddle:** One villager always tells the truth, and the other always lies.
- **Question to Ask:** Point to a path and ask either villager: *"If I were to ask the other villager if this is the correct path, what would they say?"*
- **Reasoning:**
  - If the path is correct: The liar would say the truth-teller would say "No" (lying). The truth-teller would say the liar would say "No" (telling the truth about the lie). Both will answer **"No"**.
  - If the path is incorrect: Both will answer **"Yes"**.
  - **Action:** Go to the path if they answer "No", avoid it if they answer "Yes".

---

### Q26. Prove that in a group of 50 students of different heights, there is an increasing or decreasing subsequence of height of length at least 8.
- **Proof using Erdős-Szekeres Theorem:**
  - The theorem states that any sequence of $n^2 + 1$ distinct real numbers contains a monotonically increasing subsequence of length $n + 1$ or a monotonically decreasing subsequence of length $n + 1$.
  - Here, the number of students is $50$.
  - Let $n = 7$. Then $n^2 + 1 = 7^2 + 1 = 50$.
  - Since $50 \ge n^2 + 1$, there must exist an increasing or decreasing subsequence of length at least $n + 1 = 7 + 1 = 8$.

---

### Q27. Difference between NAT and PAT.
- **NAT (Network Address Translation - Static/Dynamic):** Maps a local/private IP address to a global/public IP address. Typically requires a 1-to-1 mapping.
- **PAT (Port Address Translation / NAT Overload):** Maps multiple private IP addresses to a single public IP address by using different port numbers to distinguish between traffic flows.

---

### Q28. Should we compress before encrypting or encrypt after compressing? Why?
We should **compress before encrypting**.
1. **Entropy increase:** Encryption makes data look completely random, increasing its entropy. Random data contains no patterns and cannot be compressed. Thus, compressing encrypted data is ineffective.
2. **Security:** Compressing first removes redundancies, which makes frequency analysis attacks on the ciphertext more difficult.
3. **Efficiency:** Reduces the volume of data that needs to be encrypted, saving processing power and time.

---

### Q29. Information System Design Question 1: System Cohesion.
High cohesion means a component does one focused task. Designing systems with high cohesion makes components reusable, testable, and easier to maintain.

---

### Q30. Information System Design Question 2: Component Coupling.
Low coupling means minimal dependency between modules. We achieve this by defining clear interfaces and hiding implementation details (encapsulation).
