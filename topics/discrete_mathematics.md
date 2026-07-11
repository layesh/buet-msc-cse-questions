# Study Guide: Discrete Mathematics (DM)

Discrete Mathematics questions in the BUET M.Sc. exam test structural reasoning, combinatorial proofs, and application of discrete theorems.

---

## 📌 Core Topics to Cover

### 1. Pigeonhole Principle (PHP)
- **Standard PHP:** If $n$ items are put into $m$ containers, and $n > m$, then at least one container must contain more than one item.
- **Generalized PHP:** If $n$ items are put into $m$ containers, then at least one container must contain at least $\lceil n/m \rceil$ items.
- **Applications:** Calculating guarantees (e.g., number of people needed to guarantee two have the same initials, birthdays, or cards).

### 2. Mathematical Induction
- **Weak Induction:** Proving base case $P(b)$, assuming $P(k)$ is true, and proving $P(k+1)$.
- **Strong Induction:** Assuming $P(i)$ is true for all base cases up to $k$, and proving $P(k+1)$.
- **Postage Stamp Problems:** Proving that any postage value $n \ge c$ can be formed using only stamps of values $a$ and $b$ (e.g., 8-cent and 9-cent stamps, 3-cent and 5-cent stamps).

### 3. Inclusion-Exclusion Principle
- Used to find the size of the union of multiple sets.
  $$|A \cup B \cup C| = |A| + |B| + |C| - (|A \cap B| + |A \cap C| + |B \cap C|) + |A \cap B \cap C|$$
- **Applications:** Finding the count of integers up to $N$ that are *not* divisible by a set of prime numbers (e.g., 3, 5, or 7).

### 4. Set Theory & Functions
- **Function Properties:** 
  - **Injective (One-to-One):** $f(x) = f(y) \implies x = y$.
  - **Surjective (Onto):** For every $y \in Y$, there exists $x \in X$ such that $f(x) = y$.
  - **Bijective:** Both injective and surjective.
- Proving these properties mathematically for a given function $f(x)$.

### 5. Sequence Proofs & Erdős-Szekeres Theorem
- **Erdős-Szekeres Theorem:** Any sequence of $n^2 + 1$ distinct real numbers contains a monotonically increasing subsequence of length $n + 1$ or a monotonically decreasing subsequence of length $n + 1$.
- **Applications:** Proving height subsequence guarantees in a group of students (e.g., showing 50 students must contain an increasing/decreasing height subsequence of length 8).

---

## 📝 Frequently Asked Question Patterns in BUET

1. **Pigeonhole Principle Math:** An auditorium has a seating capacity of 800. How many seats must be occupied to guarantee that at least two people share the same first and last initials?
2. **Induction Proof:** Prove that any postage value $n \ge 16$ can be formed using only 8-cent and 9-cent stamps.
3. **Inclusion-Exclusion Calculation:** Find the number of integers less than or equal to 100 that are not divisible by 3, 5, or 7.
4. **Function Bijectivity Proof:** Prove whether a given function (e.g., $f(x) = 2x + 3$) is bijective.
5. **Subsequence Proofs:** Prove that a sequence of 50 heights contains a monotonic subsequence of length at least 8.
