# Study Guide: Theory of Computation & Compiler Design

This subject contains highly theoretical questions, focusing on drawing finite automata (DFAs/NFAs), writing regular expressions, context-free grammars, and compiler parser table operations.

---

## 📌 Core Topics to Cover

### 1. Finite Automata & Regular Expressions
- **DFA Construction:** Design Deterministic Finite Automata for languages (e.g., strings ending with "aa", containing odd/even number of symbols, divisible by $N$).
- **NFA Construction:** Non-deterministic Finite Automata (using $\epsilon$-transitions for "OR" languages).
- **Regular Expressions:** Writing regexes for specific patterns (e.g., alphanumeric strings followed by even digits).

### 2. Context-Free Grammars (CFGs)
- **CFG Design:** Constructing grammars for languages like even-length palindromes over $\{a, b, c\}$.
- **Ambiguity:** Proving a grammar is ambiguous by showing multiple derivation trees for a single string.

### 3. Pumping Lemma
- **Goal:** Proving a language is **not regular** (by contradiction).
- *Must know:* Why Pumping Lemma cannot be used to prove a language *is* regular (it is a necessary, not sufficient condition).

### 4. Grammar Preprocessing
- **Left Recursion Elimination:** Removing direct and indirect left recursion (preventing infinite loops in top-down parsing).
  $$A \rightarrow A\alpha \mid \beta \implies A \rightarrow \beta A', \quad A' \rightarrow \alpha A' \mid \epsilon$$
- **Left Factoring:** Resolving common prefixes in production rules to allow deterministic parsing decisions.

### 5. Parser Table Construction (LL(1) Parsing)
- **First & Follow Sets:**
  - **FIRST(X):** Set of terminals that begin strings derived from $X$.
  - **FOLLOW(A):** Set of terminals that can appear immediately to the right of $A$.
- **Parsing Table Entries:**
  - For $A \rightarrow \alpha$, add production to $M[A, a]$ for each $a \in \text{FIRST}(\alpha)$.
  - If $\epsilon \in \text{FIRST}(\alpha)$, add $A \rightarrow \alpha$ to $M[A, b]$ for each $b \in \text{FOLLOW}(A)$.

### 6. Compiler Phases
- Lexical Analysis (scanning) $\rightarrow$ Syntax Analysis (parsing) $\rightarrow$ Semantic Analysis (type checking) $\rightarrow$ Intermediate Code Generation (ICG) $\rightarrow$ Code Optimization $\rightarrow$ Target Code Generation.

---

## 📝 Frequently Asked Question Patterns in BUET

1. **DFA/NFA Design:** Construct a DFA for binary strings ending with a specific sequence, or construct an NFA for a combination of conditions (e.g., odd 1s OR even 0s).
2. **CFG Design:** Write the CFG for non-empty even-length palindromes.
3. **Pumping Lemma Explanation:** Why is the Pumping Lemma only used for negative proofing?
4. **Left Recursion Elimination:** Eliminate left recursion from a given set of grammar rules.
5. **First & Follow Calculation:** Given a grammar, calculate $\text{FIRST}$ and $\text{FOLLOW}$ sets for all non-terminals, and write the predictive parsing table entries.
