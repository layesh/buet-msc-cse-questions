# Study Guide: Database Management Systems (DBMS)

Database Management Systems questions in the BUET admission test focus heavily on design paradigms (E-R Diagrams), schema design/refinement (Normalization), and coding (SQL DDL/DML and Triggers).

---

## 📌 Core Topics to Cover

### 1. Entity-Relationship (E-R) Modeling
- **Components:** Entities (weak vs. strong), Attributes (key, composite, multi-valued, derived), and Relationships.
- **Structural Constraints:**
  - Cardinality Ratios (1:1, 1:N, N:M).
  - Participation Constraints: **Total/Full participation** (double lines, entity must exist in relationship) vs. **Partial participation** (single line).
- **Mapping to Relational Schema:** How to convert an E-R diagram into SQL tables (including handling many-to-many relationships using cross-reference tables).

### 2. Relational Schema Normalization
- **Functional Dependencies (FDs):** Finding closures of attribute sets ($X^+$) and detecting **Candidate Keys**.
- **Normal Forms:**
  - **1NF:** Atomic values only.
  - **2NF:** No partial dependency (non-prime attributes must depend on the *whole* candidate key).
  - **3NF:** No transitive dependency ($X \rightarrow A$ where $X$ is a superkey or $A$ is prime).
  - **BCNF:** For every non-trivial dependency $X \rightarrow A$, $X$ must be a superkey.
- **Decomposition:** Lossless-join and dependency-preserving decompositions.

### 3. SQL Queries & Relational Algebra
- **SQL DDL:** Creating tables with constraints (`PRIMARY KEY`, `FOREIGN KEY` with `ON DELETE CASCADE/SET NULL`, `UNIQUE`, `CHECK`, `NOT NULL`).
- **SQL DML:** `SELECT` queries using `JOIN` (inner, outer), aggregate functions (`SUM`, `AVG`, `COUNT`), and `GROUP BY ... HAVING`.
- **Triggers:** Writing database triggers to automate tasks on `INSERT`, `UPDATE`, or `DELETE`.

### 4. Indexing & Storage
- **B and B+ Trees:** Structure and properties.
  - Difference: B+ Trees store all actual data pointers/records in the leaf nodes, while B-trees store them in both internal and leaf nodes.
- **Hashing:** Static and dynamic hashing.

### 5. Transactions & Concurrency Control
- **ACID Properties:** Atomicity, Consistency, Isolation, Durability.
- **Conflict Serializability:** Checking if a schedule is conflict serializable using precedence graphs.
- **Concurrency Control Protocols:** Two-Phase Locking (2PL), Strict 2PL, and Timestamp ordering.

---

## 📝 Frequently Asked Question Patterns in BUET

1. **E-R Diagram Design:** Draw an E-R diagram for a real-world scenario (e.g., student course enrollment or company project management) showing participation constraints, and list the corresponding relational tables.
2. **Normalization:** Given a relation $R(A,B,C,D,E)$ and a set of FDs, find the candidate keys, identify the highest normal form, and decompose it into 3NF/BCNF.
3. **SQL Triggers:** Write a complete trigger to update a inventory/stock table automatically when an order is placed.
4. **Conditional Updates:** Write SQL queries to perform conditional modifications (e.g., update product prices based on ranges).
