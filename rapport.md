# Operating System Simulation Checkpoint

## Part 1: Process Scheduling

**Scenario**:
- **P1**: Arrival 0, Burst 5
- **P2**: Arrival 1, Burst 3
- **P3**: Arrival 2, Burst 1

### 1. First-Come, First-Served (FCFS)
In FCFS, processes are executed in the order they arrive.

**Execution Order**:
1.  **P1** arrives at 0, runs for 5 units (0-5).
2.  **P2** arrives at 1, waits for P1, runs for 3 units (5-8).
3.  **P3** arrives at 2, waits for P1 and P2, runs for 1 unit (8-9).

**Gantt Chart**:
```mermaid
gantt
    title FCFS Scheduling
    dateFormat S
    axisFormat %S
    section CPU
    P1 :p1, 0, 5s
    P2 :p2, 5, 3s
    P3 :p3, 8, 1s
```

**Waiting Time Calculation**:
- **P1**: Starts 0, Arrived 0 $\rightarrow$ Wait = 0
- **P2**: Starts 5, Arrived 1 $\rightarrow$ Wait = 4
- **P3**: Starts 8, Arrived 2 $\rightarrow$ Wait = 6
- **Average Waiting Time**: $(0 + 4 + 6) / 3 = 3.33$ time units.

---

### 2. Round Robin (Quantum = 2)
In Round Robin, the CPU is shared in time slices.

**Execution Trace**:
- **Time 0**: P1 arrives. Queue: [P1]
- **Time 0-2**: P1 runs (Rem: 3). **P2 arrives at 1**. Queue end of T2: [P2, P1]
- **Time 2-4**: P2 runs (Rem: 1). **P3 arrives at 2**. Queue end of T4: [P3, P1, P2]
- **Time 4-5**: P3 runs (Burst 1). **P3 Done at 5**. Queue: [P1, P2]
- **Time 5-7**: P1 runs (Rem: 1). Queue: [P2, P1]
- **Time 7-8**: P2 runs (Burst 1). **P2 Done at 8**. Queue: [P1]
- **Time 8-9**: P1 runs (Burst 1). **P1 Done at 9**.

**Gantt Chart**:
```mermaid
gantt
    title Round Robin (Q=2)
    dateFormat S
    axisFormat %S
    section CPU
    P1 :p1_1, 0, 2s
    P2 :p2_1, 2, 2s
    P3 :p3_1, 4, 1s
    P1 :p1_2, 5, 2s
    P2 :p2_2, 7, 1s
    P1 :p1_3, 8, 1s
```

**Waiting Time Calculation**:
Formula: $Wait = FinishTime - ArrivalTime - BurstTime$
- **P3**: Finishes at 5. Wait = $5 - 2 - 1 = 2$
- **P2**: Finishes at 8. Wait = $8 - 1 - 3 = 4$
- **P1**: Finishes at 9. Wait = $9 - 0 - 5 = 4$
- **Average Waiting Time**: $(4 + 4 + 2) / 3 = 3.33$ time units.

### Conclusion
Both algorithms resulted in the same average waiting time (3.33) for this specific set of data. However, **Round Robin is more responsive**.
- In RR, the short process P3 finished at Time 5.
- In FCFS, P3 had to wait for everyone else, finishing at Time 9.
rr allows shorter tasks to complete faster and provides better interactivity.

---

## Part 2: Process Synchronization

**Scenario**: Two processes (P1, P2) increment a shared counter 100 times.

### The Problem (Race Condition)
Without synchronization, a race condition occurs.
1. P1 reads `counter` (e.g., value 5) into a register.
2. Context switch occurs.
3. P2 reads `counter` (still 5) into its register.
4. P2 increments and writes 6.
5. P1 resumes, increments its register (5 -> 6), and writes 6.
**Result**: Two increments happened, but the counter only increased by 1.

### Solution: Mutex (Mutual Exclusion)
We use a **Mutex** (lock) to ensure that only one process can enter the "Critical Section" (the increment operation) at a time.

### Pseudocode
```text
Shared Variable: counter = 0
Shared Object: mutex = match

Process P1 / P2:
    Loop 100 times:
        wait(mutex)   // Lock / Acquire

            // Critical Section
            temp = counter
            temp = temp + 1
            counter = temp

        signal(mutex) // Unlock / Release
```

---

## Part 3: Memory Management

**Scenario**: 3 Page Frames. Request string: `1, 2, 3, 2, 4, 1, 5`.

### 1. FIFO (First-In, First-Out)
Replaces the oldest page in memory.

| Request | Memory | Action | Fault? |
| :--- | :--- | :--- | :---: |
| **1** | `[1] - -` | Load 1 | Yes |
| **2** | `[1, 2] -` | Load 2 | Yes |
| **3** | `[1, 2, 3]` | Load 3 | Yes |
| **2** | `[1, 2, 3]` | Hit | No |
| **4** | `[4, 2, 3]` | Replace 1 (Oldest) | Yes |
| **1** | `[4, 1, 3]` | Replace 2 (Next Oldest)| Yes |
| **5** | `[4, 1, 5]` | Replace 3 (Next Oldest)| Yes |

**Total Page Faults**: 6

### 2. LRU (Least Recently Used)
Replaces the page that hasn't been used for the longest time.

| Request | Memory | Action | Fault? |
| :--- | :--- | :--- | :---: |
| **1** | `[1] - -` | Load 1 | Yes |
| **2** | `[1, 2] -` | Load 2 | Yes |
| **3** | `[1, 2, 3]` | Load 3 | Yes |
| **2** | `[1, 2, 3]` | Hit (LRU order: 1, 3, **2**) | No |
| **4** | `[4, 2, 3]` | Replace 1 (Least Rec.) | Yes |
| **1** | `[4, 2, 1]` | Replace 3 (Least Rec.) | Yes |
| **5** | `[4, 5, 1]` | Replace 2 (Least Rec.) | Yes |

**Total Page Faults**: 6

### Conclusion
In this specific limited scenario, both FIFO and LRU performed equally with **6 page faults**.
- Generally, **LRU performs better** in real-world scenarios because it accounts for locality of reference (keeping frequently used items).
- FIFO suffers from "Belady's Anomaly" (more frames can sometimes lead to more faults), whereas LRU does not.

---

## Part 4: Disk Scheduling

**Scenario**: Head at 53. Queue: `98, 183, 37, 122, 14, 124, 65, 67`.

### 1. FCFS (First-Come, First-Served)
Order: 53 -> 98 -> 183 -> 37 -> 122 -> 14 -> 124 -> 65 -> 67

| Move | Distance |
| :--- | :--- |
| 53 $\rightarrow$ 98 | 45 |
| 98 $\rightarrow$ 183 | 85 |
| 183 $\rightarrow$ 37 | 146 |
| 37 $\rightarrow$ 122 | 85 |
| 122 $\rightarrow$ 14 | 108 |
| 14 $\rightarrow$ 124 | 110 |
| 124 $\rightarrow$ 65 | 59 |
| 65 $\rightarrow$ 67 | 2 |
| **Total** | **640** |

### 2. SSTF (Shortest Seek Time First)
Moves to the closest pending request.

**Order**:
1. Start at **53**.
2. Closest is **65** (dist 12).
3. Closest is **67** (dist 2).
4. Closest is **37** (dist 30).
5. Closest is **14** (dist 23).
6. From 14, Closest is **98** (dist 84).
7. Closest is **122** (dist 24).
8. Closest is **124** (dist 2).
9. Closest is **183** (dist 59).

Sequence: 53 -> 65 -> 67 -> 37 -> 14 -> 98 -> 122 -> 124 -> 183

| Move | Distance |
| :--- | :--- |
| 53 $\rightarrow$ 65 | 12 |
| 65 $\rightarrow$ 67 | 2 |
| 67 $\rightarrow$ 37 | 30 |
| 37 $\rightarrow$ 14 | 23 |
| 14 $\rightarrow$ 98 | 84 |
| 98 $\rightarrow$ 122 | 24 |
| 122 $\rightarrow$ 124 | 2 |
| 124 $\rightarrow$ 183 | 59 |
| **Total** | **236** |

### Conclusion
**SSTF is significantly more efficient**.
- FCFS Total Head Movement: **640** tracks.
- SSTF Total Head Movement: **236** tracks.
SSTF reduced the mechanical movement by nearly 63%, which would result in much faster file access times.
