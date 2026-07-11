# Study Guide: Computer Networks (CN)

Computer Networks is a core subject in the BUET admission test. The questions are divided between subnetting math, routing logic, and protocol descriptions.

---

## 📌 Core Topics to Cover

### 1. IP Addressing & CIDR Subnetting
- **IPv4 Addressing:** Classful (A, B, C, D) vs. Classless Inter-Domain Routing (CIDR).
- **Subnetting Calculations:**
  - Finding the **Network Address (Subnet IP)** and **Broadcast Address**.
  - Determining the **first and last usable host IPs** in a range.
  - Designing subnets based on host requirements (borrowing network bits).
  - Variable-Length Subnet Masking (VLSM).

### 2. Network Models & Protocols
- **OSI Model vs. TCP/IP Model:** Functions of each layer and protocol mapping (e.g., Router operates at Layer 3, Switch at Layer 2).
- **Application Layer Protocols:**
  - **HTTP/HTTPS:** Port 80/443, stateless nature, SSL/TLS handshake.
  - **SSH:** Port 22, secure shell.
  - **SMTP:** Port 25, mail transfer.
  - **DNS:** Port 53, domain name translation.
  - **DHCP:** Dynamic Host Configuration Protocol.
    - *Must know:* **DHCP Starvation & Spoofing attacks** (how they work and how to mitigate using DHCP Snooping).

### 3. Transport Layer
- **TCP vs. UDP:** Connection-oriented vs. connectionless, header structures.
- **TCP Mechanisms:**
  - Three-Way Handshake (SYN $\rightarrow$ SYN-ACK $\rightarrow$ ACK).
  - Flow Control (Sliding Window protocol).
  - Congestion Control (Slow Start, Congestion Avoidance, Fast Retransmit, Fast Recovery).

### 4. Network Layer & Routing
- **Longest Prefix Match (LPM):** Resolving routing table lookups by matching destination IPs to the prefix with the largest mask.
- **NAT vs. PAT:** Network Address Translation (1-to-1) vs. Port Address Translation / NAT Overload (many-to-1).

### 5. Security & Miscellaneous
- **Network Topologies:** Mesh, Star, Bus, Ring (redundancy and cabling requirements).
- **Security:** Firewalls, symmetric vs. asymmetric encryption, compressing before encrypting.

---

## 📝 Frequently Asked Question Patterns in BUET

1. **Subnetting Math:** Given a host IP (e.g., `172.16.20.80/26`), find the subnet network address, broadcast address, and host range.
2. **Subnet Allocation:** Given a base IP block (e.g., `192.168.1.0/24`), allocate subnets for multiple departments with different host requirements (e.g., Sales: 50 hosts, HR: 10 hosts).
3. **Routing Table Lookup:** Given a routing table with CIDR entries, determine which interface a packet with a specific destination IP will be forwarded to using Longest Prefix Match.
4. **Port Numbers:** Write down the standard port numbers of protocols like HTTPS, SSH, SMTP, and DNS.
5. **Security Attacks:** Explain how a DHCP starvation attack works and how to prevent it.
