# 📅 6-Week Study Plan & Exam Day Strategy

This guide provides a structured, day-by-day plan to prepare for the BUET M.Sc. in CSE admission test over a 6-week period. It is designed to prioritize high-yield Tier-1 subjects early.

---

## 📌 Six-Week Study Plan (Day-by-Day)

*Assumes ~2.5–3 hours daily on weekdays and 5–6 hours on Friday/Saturday.*

### 🗓️ Week 1: Database Management Systems (DBMS)
- **Days 1-2:** Master E-R model design and mapping. Practice normal forms (1NF, 2NF, 3NF, BCNF) and attribute closure calculations ($X^+$). Solve at least 10 FD/decomposition exercises.
- **Days 3-4:** Deep dive into SQL. Focus on joins, subqueries, group by, conditional updates (using `CASE`), and SQL triggers.
- **Day 5:** Learn indexing, specifically B+ tree fan-out and leaf node calculations.
- **Day 6:** Study transaction ACID properties, serializability graphs, locking protocols (2PL), and storage/RAID levels.
- **Day 7:** Solve all DBMS questions from 3 real past papers + [Practice Question Bank](practice_questions_and_solutions.md).

### 🗓️ Week 2: Operating Systems (OS)
- **Days 1-2:** CPU scheduling. Practice drawing Gantt charts and calculating waiting/turnaround times for Round Robin, SJF, and SRTF.
- **Day 3:** Process synchronization. Solve classical synchronization problems (Producer-Consumer, Dining Philosophers) using semaphores.
- **Day 4:** Deadlocks. Practice checking for safe states using the Banker's Algorithm and RAG cycle detection.
- **Days 5-6:** Memory management. Focus on paging/segmentation address translations (calculating offset bits, page numbers) and page replacement algorithm traces (LRU, Optimal).
- **Day 7:** Solve all OS questions from past papers.

### 🗓️ Week 3: Computer Networks & Digital Logic Design
- **Days 1-2:** Subnetting drills. Solve 20 subnet-mask problems (calculating network address, host range, subnet mask for $N$ subnets).
- **Day 3:** Study TCP/UDP protocols, 3-way handshake, socket concepts, and transmission modes (simplex, duplex).
- **Day 4:** Learn distance vector vs. link state routing algorithms, and CRC error detection calculations.
- **Days 5-6:** Digital logic. Practice NAND/NOR-only implementations, K-map simplifications, and synchronous/asynchronous counter designs (using JK/D Flip-Flops).
- **Day 7:** Solve past-paper questions on Computer Networks and Digital Logic.

### 🗓️ Week 4: TOC, Compilers & Computer Architecture
- **Days 1-2:** DFA/NFA designs and converting finite automata to regular expressions.
- **Day 3:** Learn NFA-to-DFA subset construction and Pumping Lemma proofs.
- **Day 4:** Study compiler front-end parsing algorithms (LL(1), SLR, LALR, CLR), calculating First/Follow sets, and left recursion removal.
- **Day 5:** Computer Architecture. Solve pipeline speedup and CPI calculations. Focus on cache tag/index/offset address splits.
- **Day 6:** Write assembly sequences for restricted instruction sets (like implementing push/pop using only `mov` and `add`).
- **Day 7:** Review past questions on Compilers, Automata, and Architecture.

### 🗓️ Week 5: OOP/Java, Discrete Math & DSA Polish
- **Days 1-2:** Study Java String Constant Pool behavior, inner classes, and design patterns (Factory, Singleton, Observer). Write and run the code snippets yourself.
- **Day 3:** Differentiate method overloading vs. overriding, static variables, and abstract classes vs. interfaces.
- **Days 4-5:** Discrete Math. Master the Pigeonhole Principle, strong induction (postage stamp proofs), and recurrence relations.
- **Day 6:** DSA review. Practice explaining algorithms (Bellman-Ford, Kruskal's, Hashing) in prose or pseudocode rather than raw code.
- **Day 7:** Complete remaining past-paper questions.

### 🗓️ Week 6: Full Mock Week
- **Day 1:** Set a timer for 1.5 hours and solve the 2019 written paper under strict exam conditions.
- **Day 2:** Self-grade your 2019 paper and identify weak spots.
- **Day 3:** Set a timer for 1 hour and solve the 2021 online MCQ paper.
- **Day 4:** Review and drill your weakest subjects.
- **Day 5:** Timed practice of the 2017 and 2016 papers.
- **Day 6:** Timed practice of the 2024 paper.
- **Day 7:** Light revision of your error notebook only. Do not study any new topics.

---

## 🎯 Exam-Day Strategy & Final Tips

- **Attempt Every Question:** Partial marks are heavily awarded in BUET written exams. If you cannot solve a problem completely, write down the formula, list the variables, and show your initial steps.
- **Be Concise and Keyword-Dense:** Examiners grade hundreds of scripts. A compact, 3-line answer containing terms like *"lossless decomposition"*, *"functional dependency"*, or *"BCNF"* will score full marks, whereas a page of vague prose will not.
- **Show Formulas First:** In mathematical questions (subnetting, paging, pipeline speedup), write down the raw formula before inserting values. If your final calculation has a typo, the formula earns you partial credit.
- **Manage Your Time:** You have 1.5 hours (90 minutes) for 30 questions. That is exactly **3 minutes per question**. If a question takes longer, flag it, write down your initial steps, and move on. Return to it at the end.
- **Maintain an Error Notebook:** From Week 1, keep a notebook containing every mistake you make during practice. Use Week 6 Day 7 to review only this notebook.
