# Study Guide: Digital Logic Design (DLD)

Digital Logic Design is a Tier-1 subject that regularly appears in the BUET M.Sc. admission test. The questions cover number systems, boolean simplification, combinational circuit design, flip-flops, and counters.

---

## 📌 Core Topics to Cover

### 1. Number Systems & Signed Representations
- **Base Conversions:** Converting between Binary, Octal, Decimal, and Hexadecimal.
- **Signed Numbers:** Representation of negative numbers using:
  - Sign-Magnitude.
  - 1's Complement.
  - **2's Complement** (most common in modern CPUs).
    - *Math:* To represent $-X$ in $N$-bit 2's complement: invert the bits of the binary representation of $X$ and add $1$.

### 2. Boolean Algebra & K-Maps
- **Boolean Laws:** Commutative, Associative, Distributive, Identity, Complement, and **De Morgan's Laws**:
  $$\overline{A + B} = \overline{A} \cdot \overline{B}$$
  $$\overline{A \cdot B} = \overline{A} + \overline{B}$$
- **Karnaugh Maps (K-Maps):** Simplification of logic functions (up to 4 variables) including **Don't-Care conditions ($X$)** to form optimal groupings (pairs, quads, octets).
- **Universal Gates:** Implementing standard functions using **NAND gates only** or **NOR gates only**.

### 3. Combinational Logic Circuits
- **Adders:** Half Adder and Full Adder design.
  - *Full Adder:* Implementable using two Half Adders and one OR gate.
- **Decoder & Encoder:**
  - $N$-to-$2^N$ decoders (e.g., 2-to-4 decoder) and their active-high/active-low outputs.
  - Designing logic gates or XOR functions using decoders and other simple gates.
- **Multiplexer (MUX):**
  - Designing larger MUXes using smaller MUXes (e.g., implementing 4-to-1 MUX using 2-to-1 MUXes).

### 4. Sequential Logic Circuits & Flip-Flops
- **Flip-Flops:** SR, JK, D, and T Flip-Flops.
  - **Excitation Tables:** Knowing what inputs are required to transition from state $Q_n$ to $Q_{n+1}$.
  - **Characteristic Equations:**
    - D-FF: $Q_{n+1} = D$
    - T-FF: $Q_{n+1} = T \oplus Q_n$
    - JK-FF: $Q_{n+1} = JQ'_n + K'Q_n$

### 5. Counters & Registers
- **Asynchronous (Ripple) vs. Synchronous Counters.**
- **MOD-N Counters:** Designing counters that count up to $N-1$ and reset (e.g., MOD-6 synchronous counter, MOD-12 ripple counter).
- **Finite State Machine (FSM) Design:** Mealy vs. Moore machines. Drawing state transition diagrams and deriving next-state logic.

---

## 📝 Frequently Asked Question Patterns in BUET

1. **Universal Gate Implementations:** Realize $F_1 = A+B$ and $F_2 = AB$ using the minimum number of NAND gates only, or NOR gates only.
2. **K-Map Simplification:** Simplify a given expression with don't-care conditions and draw the simplified circuit.
3. **Synchronous Counter Design:** Design a MOD-6 synchronous counter using JK or D flip-flops, showing the state table, excitation inputs, and logic diagram.
4. **MUX Cascading:** Design a 4-to-1 multiplexer using only 2-to-1 multiplexers.
5. **Base Conversions:** Convert hexadecimal values to octal/decimal, and find the 8-bit 2's complement of a negative decimal number.
