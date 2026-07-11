# Study Guide: Computer Architecture & Microprocessors

Computer Architecture questions in the BUET admission test focus on pipelining efficiency, hazard mitigation, memory hierarchies (cache), and digital clock dividers/counters.

---

## 📌 Core Topics to Cover

### 1. Instruction Pipelining & Hazards
- **Pipelining Stages:** Instruction Fetch (IF), Instruction Decode (ID), Execute (EX), Memory Access (MEM), Write Back (WB).
- **Pipeline Hazards & Mitigation:**
  - **Structural Hazard:** Resource conflicts (e.g., unified cache vs. Harvard architecture). Mitigated by separating Instruction and Data caches.
  - **Data Hazard:** RAW (Read-After-Write), WAR (Write-After-Read), WAW (Write-After-Write). Mitigated by **Data Forwarding (Bypassing)**, register renaming, or compiler-inserted stalls.
  - **Control Hazard:** Branching. Mitigated by **Branch Prediction** (Static/Dynamic), **Delayed Branching**, and **Branch Target Buffers (BTB)**.

### 2. Processor Design Paradigm: RISC vs. CISC
- **RISC:** Reduced instruction set, simple instructions (mostly single-cycle), register-to-register architecture, load/store model, hardwired control.
- **CISC:** Complex instruction set, variable-length instructions, memory-to-memory operations, microprogrammed control.

### 3. Superscalar Architecture
- **Concept:** executing multiple instructions in parallel per clock cycle by dispatching them to redundant execution units.
- **Pentium vs. 80386:** The Intel Pentium has dual execution pipelines (U and V) making it superscalar, whereas the 80386 has a single execution unit (scalar).

### 4. Cache Memory Organization
- **Cache Mapping:** Direct mapped, Fully Associative, and Set-Associative mapping.
- **Write Policies:** Write-Through (updates cache and main memory simultaneously) vs. Write-Back (updates main memory only upon block eviction using dirty bits).
- **Merits/Demerits:** Write-Through has high consistency but higher latency; Write-Back has lower latency but higher complexity and consistency overhead.

### 5. Clock Dividers & Flip-Flops
- **Clock Division:** Using D Flip-Flops to divide a clock frequency by $2^n$ by connecting the inverted output ($\bar{Q}$) to the $D$ input.
- **Counters:** Designing MOD-N up/down counters using T Flip-Flops (e.g., MOD-12 up counter resetting at binary 12 via active-low Clear pins).

### 6. Assembly Programming
- Basic instructions (`mov`, `add`, `push`, `pop`, conditional branches).
- Limitations of relative branch offsets in conditional branch instructions (relative addressing vs. absolute addressing).

---

## 📝 Frequently Asked Question Patterns in BUET

1. **Pipeline Timing Diagrams:** Trace instruction execution through pipeline stages showing where data dependencies occur and how many stalls are introduced.
2. **Clock Divider Design:** Sketch a circuit using D Flip-Flops to convert a 100 MHz clock to 50 MHz or 25 MHz.
3. **Counter Logic Diagrams:** Draw a MOD-12 or MOD-10 counter using T Flip-Flops and NAND gates for reset logic.
4. **CISC vs. RISC:** Distinguish between CISC and RISC based on pipeline design, instruction complexity, and memory access.
5. **Cache Write Policies:** Explain the difference between write-through and write-back caches, listing their relative pros and cons.
