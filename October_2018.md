# BUET M.Sc. in CSE Admission Test - October 2018 Session

**Time:** 1 Hour 30 Minutes  
**Total Marks:** 300 (30 Questions × 10 Marks each)

---

### Q1. Draw the maximum heap structure from a given array: `[10, 20, 15, 30, 40]`
To build a Max-Heap from the array, we heapify the elements from the last non-leaf node down to the root:
- **Initial Array Representation:**
```text
      10
     /  \
    20   15
   /  \
  30  40
```
- **Heapify at index 1 (node value 20):** Compare 20 with its children 30 and 40. Swap 20 and 40:
```text
      10
     /  \
    40   15
   /  \
  30  20
```
- **Heapify at index 0 (root node value 10):** Compare 10 with its children 40 and 15. Swap 10 and 40. Then, compare 10 with 30 and 20. Swap 10 and 30:
```text
      40
     /  \
    30   15
   /  \
  10  20
```
- **Final Max-Heap Array:** `[40, 30, 15, 10, 20]`

---

### Q2. Write the time complexity of Binary Search.
- **Best Case:** $O(1)$ (when the middle element is the key).
- **Average Case:** $O(\log n)$.
- **Worst Case:** $O(\log n)$ (when the element is at the far ends or not in the array).

---

### Q3. Why must left-recursion be eliminated to build a top-down parser?
Top-down parsers (like LL(1) predictive parsers) use recursive descent.
- If a grammar is left-recursive (e.g., $A \rightarrow A\alpha \mid \beta$), the parser will attempt to expand $A$ by calling the function for $A$ repeatedly without consuming any input symbol.
- This leads to an **infinite recursion loop** (stack overflow) and prevents the parser from terminating.

---

### Q4. Draw the DFA of words ending with "aa" over the alphabet $\Sigma = \{a, b\}$.
- **States:**
  - $q_0$: Start state (no 'a' read yet, or just read 'b').
  - $q_1$: Read exactly one 'a'.
  - $q_2$: Read two or more 'a's (Accepting State).

```mermaid
stateDiagram-v2
    [*] --> q0
    q0 --> q1 : a
    q0 --> q0 : b
    q1 --> q2 : a
    q1 --> q0 : b
    q2 --> q2 : a
    q2 --> q0 : b
    q2 --> [*]
```

---

### Q5. C Code Output: String Comparison.
Given:
```c
char str1[] = "hello";
char str2[] = "hello";
if (str1 == str2) printf("Equal");
else printf("Not Equal");
```
- **Output:** `Not Equal`
- **Explanation:** `str1` and `str2` are separate character arrays allocated at different memory locations. The comparison `str1 == str2` compares their base memory addresses, which are distinct, hence it evaluates to false. To compare values, `strcmp(str1, str2) == 0` should be used.

---

### Q6. C Code compilation check.
If we compile a C file that initializes an array using a non-const variable as its size (e.g., `int n = 10; int arr[n];`), in C99 this is valid (Variable Length Array - VLA). In older C standards (like C89), this causes a compilation error.

---

### Q7. C++ Constructor compilation issue.
If a class defines a parameterized constructor:
```cpp
class Box {
    int w;
public:
    Box(int width) { w = width; }
};
```
And we try to instantiate it without arguments: `Box b;`, it will fail to compile.
- **Solution:** Add a default constructor `Box() {}` or provide default arguments to the parameter: `Box(int width = 0)`.

---

### Q8. Find the length of each string in a List in Java without using a `for` loop.
We can use Java Streams (Java 8+):
```java
List<String> list = Arrays.asList("apple", "banana", "cherry");
List<Integer> lengths = list.stream()
                            .map(String::length)
                            .collect(Collectors.toList());
lengths.forEach(System.out::println);
```

---

### Q9. Find the number of integers not divisible by 3, 5, or 7 which are less than or equal to 100.
We use the **Inclusion-Exclusion Principle**:
- Let $U$ be the set of integers $\{1, 2, \dots, 100\}$, so $|U| = 100$.
- Let $A, B, C$ be the subsets divisible by 3, 5, and 7 respectively:
  - $|A| = \lfloor 100/3 \rfloor = 33$
  - $|B| = \lfloor 100/5 \rfloor = 20$
  - $|C| = \lfloor 100/7 \rfloor = 14$
- Intersections:
  - $|A \cap B| = \lfloor 100/15 \rfloor = 6$
  - $|A \cap C| = \lfloor 100/21 \rfloor = 4$
  - $|B \cap C| = \lfloor 100/35 \rfloor = 2$
  - $|A \cap B \cap C| = \lfloor 100/105 \rfloor = 0$
- Divisible by 3, 5, or 7:
  $$|A \cup B \cup C| = 33 + 20 + 14 - (6 + 4 + 2) + 0 = 67 - 12 = 55$$
- **Not divisible by 3, 5, or 7:**
  $$\text{Result} = |U| - |A \cup B \cup C| = 100 - 55 = 45$$

---

### Q10. Logic Riddle (Rafiq at Platform).
- If person A says "B is a liar" and B says "C is a liar" etc., we analyze the truth values systematically.
- If $A$ is True $\rightarrow B$ is Liar $\rightarrow C$ is True.
- By checking who is truthful and who is lying, we determine the correct train to take based on the statements.

---

### Q11. Minimize boolean function.
We draw the truth table or K-map for the given digital logic diagram and use Boolean algebra laws (like Distributive, De Morgan's, and Consensus theorems) to obtain the simplified product-of-sums or sum-of-products.

---

### Q12. Identify circuit from Truth Table.
By looking at the outputs for all combinations of inputs:
- If output is 1 only when inputs have an odd number of 1s, it is an **XOR** gate.
- If output matches addition rules, it represents a **Half Adder** or **Full Adder**.

---

### Q13. Why does branching pose a problem for pipelining? How do we tackle it?
- **Problem:** When a branch instruction (e.g., jump, branch-if-equal) is fetched, the CPU does not know the next instruction's address until the branch condition is evaluated in a later stage. If the branch is taken, all instructions currently in the pipeline must be discarded (**control hazard/branch penalty**), causing stalls.
- **Solutions:**
  1. **Branch Prediction:** Hardware guesses whether the branch will be taken (Static or Dynamic prediction).
  2. **Delayed Branching:** The compiler places an instruction that should always execute in the slot immediately following the branch.
  3. **Branch Target Buffer (BTB):** Cache memory storing branch targets for faster resolution.

---

### Q14. IP Address Assignment.
We allocate subnet blocks using CIDR based on host requirements. We assign:
- Network Address to the subnet.
- IP addresses from the host range to device interfaces.
- Default Gateway to the router interface.

---

### Q15. OOP Class Design: Employees and Projects.
```java
import java.util.List;

class Employee {
    private int empId;
    private String name;
    private List<Project> projects;
    
    // Getters and Setters
}

class Project {
    private int projectId;
    private String projectName;
    private List<Employee> teamMembers;
    
    // Getters and Setters
}
```

---

### Q16. Bottlenecks of the Greedy Algorithm.
(See October 2017 Q3 for the answer).

---

### Q17. Find the critical path of scheduling.
1. Draw the activity network diagram showing task dependencies and durations.
2. Calculate the Earliest Start (ES) and Latest Finish (LF) times for each task.
3. The path with **zero slack/float** is the **Critical Path**. It represents the minimum time required to complete the project.

---

### Q18. Microprocessor Pin Identification.
If the pin diagram has:
- `AD0 - AD7` multiplexed address/data bus, `ALE` (Address Latch Enable), `HOLD`, `HLDA` $\rightarrow$ it is the **Intel 8085**.
- `AD0 - AD15` and `MN/MX` (Minimum/Maximum mode) $\rightarrow$ it is the **Intel 8086**.

---

### Q19. CISC vs RISC Flow Diagram.
- **RISC (Reduced Instruction Set Computer):** Simple instructions executing in one clock cycle, heavy use of registers, hardwired control.
- **CISC (Complex Instruction Set Computer):** Complex instructions executing in multiple cycles, memory-to-memory operations, microprogrammed control.

---

### Q20. Shell Commands.
1. Create a directory tree: `mkdir -p parent/child/grandchild`
2. Delete folder with all its contents: `rm -rf folder_name`
3. Find a word in two files: `grep "word" file1.txt file2.txt`

---

### Q21. Four conditions of Deadlock.
(See October 2017 Q18 for the answer).

---

### Q22. SQL Command Classification.
- **DDL (Data Definition Language):** Defines database structure (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`).
- **DML (Data Manipulation Language):** Manipulates data (`SELECT`, `INSERT`, `UPDATE`, `DELETE`).
- **DCL (Data Control Language):** Controls access privileges (`GRANT`, `REVOKE`).
- **TCL (Transaction Control Language):** Manages transactions (`COMMIT`, `ROLLBACK`, `SAVEPOINT`).
- *Classifying commands:*
  - `SELECT`: DML
  - `INSERT`: DML
  - `GRANT`: DCL
  - `ALTER`: DDL
  - `MODIFY` (part of ALTER): DDL
  - `COMMIT`: TCL
  - `ROLLBACK`: TCL

---

### Q23. Assembly code analysis.
Understand registers and instruction actions:
- `mov a, b` $\rightarrow a = b$.
- `add a, k` $\rightarrow a = a + k$.

---

### Q24. E-R Diagram.
(See April 2017 Q5 for reference).

---

### Q25. What is Business Logic Design? How is it implemented?
- **Concept:** Business logic represents the real-world rules, workflows, and constraints that govern how data is created, stored, and changed in an application.
- **Implementation:** Typically implemented in the **Service Layer** (Backend) of a multi-tier application architecture (e.g., MVC model) using classes/methods to enforce validation rules before interacting with the database.

---

### Q26. Design of 1000 Functions with 600 Lines of Code.
Refactor code using design patterns (e.g., Template Method, Strategy, Command Patterns) or modular microservices to reduce redundancy, maximize reuse, and ensure maintainability.

---

### Q27. Standard Protocol Port Numbers.
- **HTTPS:** 443
- **HTTP:** 80
- **SSH:** 22
- **SMTP:** 25
- **FTP:** 20 (Data), 21 (Control)
- **DNS:** 53
