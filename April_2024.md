# BUET M.Sc. in CSE Admission Test - April 2024 Session

**Time:** 1 Hour 30 Minutes  
**Total Marks:** 300 (30 Questions × 10 Marks each)

---

### Q1. What is overfitting? How can you avoid it?
- **Overfitting:** Occurs when a machine learning model learns the training data too well, capturing noise and random fluctuations rather than the underlying pattern. As a result, the model performs exceptionally well on the training data but fails to generalize to unseen test data.
- **Methods to Avoid Overfitting:**
  1. **Regularization:** Adding a penalty term to the loss function (e.g., L1 Lasso, L2 Ridge).
  2. **Cross-Validation:** Using $k$-fold cross-validation to assess generalization performance.
  3. **Pruning:** Pruning decision trees to remove nodes that provide little predictive power.
  4. **Dropout:** Randomly disabling neurons during training in neural networks.
  5. **Data Augmentation:** Increasing training dataset size by generating modified copies of existing data.

---

### Q2. Why is the Pumping Lemma only used for negative proofing (proving non-regularity)?
- The Pumping Lemma defines a **necessary condition** for a language to be regular.
- If a language is regular, it *must* satisfy the pumping lemma. However, if a language satisfies the pumping lemma, it is **not guaranteed** to be regular (i.e., the condition is necessary but not sufficient).
- Since satisfying the lemma does not prove regularity, we can only use its violation (proof by contradiction) to prove that a language is **not regular**.

---

### Q3. How does a DHCP Starvation Attack work?
- **Mechanism:** An attacker broadcasts a flood of DHCP Discover messages with spoofed MAC addresses.
- **Outcome:** The DHCP server responds to each request by leasing an IP address from its pool. Within seconds, the server's entire pool of IP addresses is exhausted.
- **Consequence:** Legitimate clients requesting an IP address are denied access, resulting in a Denial of Service (DoS) for the network.
- **Defense:** Enable **DHCP Snooping** and port security on network switches to limit the rate of DHCP requests per port.

---

### Q4. Networking: Subnet, Host Range, and Network IP derivation.
Given a host IP and its subnet mask (e.g., `192.168.10.45/27`):
- Subnet mask `/27` is `255.255.255.224` (block size of $32$).
- **Subnet Address (Network IP):** Found by bitwise AND of IP with mask $\rightarrow$ `192.168.10.32`.
- **First Usable Host:** `192.168.10.33`.
- **Last Usable Host:** `192.168.10.62`.
- **Broadcast IP:** `192.168.10.63`.
- **Host Range:** `192.168.10.33` to `192.168.10.62`.

---

### Q5. Scripting Code Output (Quick Sort).
Quick Sort works by selecting a "pivot" element and partitioning the array such that elements smaller than the pivot go to the left, and larger elements go to the right. The process is recursively applied to sub-arrays.

---

### Q6. C++ Code Output: Unsigned Integer Comparison.
```cpp
#include <iostream>
using namespace std;
int main() {
    unsigned int i = 10;
    if (i > -1) {
        cout << "Yes";
    } else {
        cout << "No";
    }
    return 0;
}
```
- **Output:** `No`
- **Explanation:**
  - `i` is an `unsigned int` (value $10$).
  - In the expression `i > -1`, the signed value `-1` is implicitly promoted to an `unsigned int`.
  - In two's complement, `-1` represented as an unsigned int is the maximum possible value for an unsigned integer (`4,294,967,295` for 32-bit systems).
  - Therefore, `10 > 4294967295` evaluates to **false**, and the code prints `No`.

---

### Q7. DBMS Query: Topic Counts.
Given a schema where articles have topics, to count the number of articles per topic:
```sql
SELECT topic_name, COUNT(*) 
FROM articles 
GROUP BY topic_name;
```

---

### Q8. What is a Functional Interface in Java? Give an example.
- **Definition:** A Functional Interface is an interface in Java that contains **exactly one abstract method**. It can have multiple default or static methods. It is used to support Lambda expressions.
- **Example:**
```java
@FunctionalInterface
interface Calculator {
    int operate(int a, int b);
}

public class Main {
    public static void main(String[] args) {
        Calculator add = (a, b) -> a + b;
        System.out.println("Result: " + add.operate(5, 3)); // Prints 8
    }
}
```

---

### Q9. Predictive parsing cell entry rules in LL(1).
For each production rule $A \rightarrow \alpha$:
1. For each terminal $a \in \text{FIRST}(\alpha)$, add $A \rightarrow \alpha$ to table cell $M[A, a]$.
2. If $\epsilon \in \text{FIRST}(\alpha)$:
   - For each terminal $b \in \text{FOLLOW}(A)$, add $A \rightarrow \alpha$ to table cell $M[A, b]$.
   - If $\$$ is in $\text{FOLLOW}(A)$, add $A \rightarrow \alpha$ to $M[A, \$]$.

---

### Q10. Algorithm for checking a loop in a Singly Linked List.
Use **Floyd's Cycle-Finding Algorithm** (Tortoise and Hare):
1. Initialize two pointers, `slow` and `fast`, to the head of the list.
2. Traverse the list: move `slow` by one step and `fast` by two steps.
3. If `slow` and `fast` meet at any node, a loop exists.
4. If `fast` reaches `NULL` (end of list), no loop exists.

```c
int hasCycle(struct Node* head) {
    struct Node *slow = head, *fast = head;
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {
            return 1; // Cycle found
        }
    }
    return 0; // No cycle
}
```

---

### Q11. Run-Length Probability Analysis.
Analyze consecutive runs of binary events (success probability $P$, failure probability $Q = 1-P$) to determine expected run lengths using probability mass functions.

---

### Q12. Define P and NP classes. Differentiate between Approximation and Heuristic algorithms.
- **Class P:** The set of decision problems solvable by a deterministic Turing machine in polynomial time.
- **Class NP:** The set of decision problems verifiable in polynomial time by a deterministic Turing machine (or solvable in polynomial time by a non-deterministic Turing machine).
- **Difference:**
  - **Approximation Algorithm:** A polynomial-time algorithm that provides a mathematically *guaranteed* bound on how close the solution is to the optimal solution (e.g., within 2x of optimal).
  - **Heuristic Algorithm:** A search method that finds a good solution quickly without any mathematical guarantees on optimality or performance bounds.

---

### Q13. Build an XOR gate using a 2-to-4 decoder and a NOR gate.
A 2-to-4 decoder has inputs $A, B$ and active-high outputs representing minterms:
- $D_0 = A'B'$
- $D_1 = A'B$
- $D_2 = AB'$
- $D_3 = AB$
- **XOR Logic:** $A \oplus B = A'B + AB' = D_1 + D_2$.
- **NOR Implementation:**
  - The NOR of $D_0$ and $D_3$ gives:
    $$\text{NOR}(D_0, D_3) = \overline{D_0 + D_3} = \overline{A'B' + AB} = \text{XNOR}' = \text{XOR} = A'B + AB'$$
  - **Connection:** Feed $D_0$ and $D_3$ into the input pins of a 2-input NOR gate. The output of the NOR gate will be $A \oplus B$.

---

### Q14. Strategy Design Pattern for Sorting.
The **Strategy Pattern** is a behavioral design pattern that enables selecting an algorithm's behavior at runtime.
- **Structure:**
  - Define a common interface `SortStrategy` with method `sort()`.
  - Create concrete implementations: `InsertionSort`, `SelectionSort`, `QuickSort`.
  - The context class contains a reference to `SortStrategy` and delegates the sorting action to it, allowing the client to switch sorting algorithms dynamically.

---

### Q15. Why is A* optimal? Give the conditions.
A* search is guaranteed to find the path of optimal (lowest) cost if:
1. **Admissibility:** The heuristic function $h(n)$ never overestimates the actual cost to reach the goal (i.e., $h(n) \le h^*(n)$).
2. **Consistency (Monotonicity):** For every node $n$ and successor $n'$ generated by action $a$:
   $$h(n) \le c(n, a, n') + h(n')$$
   where $c(n, a, n')$ is the actual transition cost. Consistency is required for optimality when searching graphs (rather than trees).

---

### Q16. Top reasons for failure in Software Projects.
1. **Unclear or Changing Requirements:** Creeping scope and poorly defined objectives.
2. **Poor Planning and Estimations:** Unrealistic schedules and budget underestimation.
3. **Lack of User Involvement:** Developing features that do not align with user needs.
4. **Poor Communication:** Friction and silos between developers, stakeholders, and clients.
5. **Inadequate Risk Management:** Failing to identify and mitigate risks early in the project.
