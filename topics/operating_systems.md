# Study Guide: Operating Systems (OS)

Operating Systems questions in the BUET M.Sc. exam focus heavily on scheduling mathematics, deadlock conditions, and memory management address calculations.

---

## 📌 Core Topics to Cover

### 1. Process Management & CPU Scheduling
- **Process States:** Transition states (Ready, Running, Waiting, Terminated).
- **Scheduling Algorithms:** 
  - First-Come First-Served (FCFS).
  - Shortest Job First (SJF) & Shortest Remaining Time First (SRTF).
  - Round Robin (RR) (with varying time quantums).
  - Priority Scheduling.
- **Metrics to Calculate:** Waiting Time, Turnaround Time, Response Time, and Gantt chart representation.

### 2. Process Synchronization
- **Critical Section Problem:** Mutual exclusion, progress, and bounded waiting.
- **Synchronization Primitives:** Semaphores (Binary vs. Counting) and Mutexes.
- **Classical Problems:** Producer-Consumer (Bounded-Buffer), Readers-Writers, and Dining Philosophers.

### 3. Deadlocks
- **Four Necessary Conditions:** Mutual Exclusion, Hold and Wait, No Preemption, and Circular Wait.
- **Deadlock Handling:**
  - *Avoidance:* Banker's Algorithm (safe vs. unsafe states, resource allocation tables).
  - *Prevention:* Breaking one of the four necessary conditions.
  - *Detection and Recovery:* Resource Allocation Graphs (RAG) and cycle detection.

### 4. Memory Management & Virtual Memory
- **Address Translation:** Logical (Virtual) address to Physical address mapping.
- **Paging & Segmentation:**
  - Page table structure, Page Table Entries (PTE), Page size calculations.
  - Translation Lookaside Buffer (TLB) hits/misses and Effective Access Time (EAT).
- **Page Replacement Algorithms:**
  - First-In-First-Out (FIFO) (including Belady's Anomaly).
  - Least Recently Used (LRU).
  - Optimal (OPT) page replacement.

### 5. Storage & File Systems
- **Disk Scheduling:** FCFS, SSTF, SCAN, C-SCAN, LOOK, C-LOOK.

---

## 📝 Frequently Asked Question Patterns in BUET

1. **Deadlock Conditions:** List the four necessary conditions for deadlocks and explain how to prevent them.
2. **Scheduling Calculations:** Given a table of process arrival times and burst times, draw a Gantt chart and calculate the average waiting time for Round Robin or SRTF.
3. **Paging Math:** Given a logical address size, page size, and physical memory size, calculate the number of bits required for the page offset, page number, and frame number.
4. **Page Replacement Trace:** Trace page faults for a reference string using LRU or Optimal algorithms.
5. **Multitasking/Multiprogramming/Multithreading:** Definitions and core differences.
