# Process Scheduling

<img src="https://github.com/user-attachments/assets/6f2b2638-497e-4eca-a64b-ef981150eec8" width="400" />

## Scheduling Types

### Preemptive Scheduling  
Preemptive scheduling allows the operating system to interrupt and switch a running process to another. This ensures that higher-priority tasks can execute promptly, improving system responsiveness.

### Non-Preemptive Scheduling  
Non-preemptive scheduling ensures that a process runs to completion once it starts. It is simpler but less flexible, potentially leading to longer wait times for other processes.

---

## Scheduling Algorithms

### First-Come, First-Served (FCFS)  
Executes processes in the order of arrival. Simple but may result in the "convoy effect" as short processes wait behind longer ones.

### Shortest Job Next (SJN)  
Selects the process with the shortest execution time. It minimizes the average waiting time but requires knowledge of execution times, which is often not feasible.

### Priority Scheduling  
Assigns processes based on priority levels. Processes with higher priorities execute first, but starvation can occur for lower-priority tasks unless addressed.

### Round Robin (RR)  
Allocates a fixed time slice (quantum) to each process in a cyclic order. Fair and suitable for time-sharing systems but may increase context switching overhead.

### Shortest Remaining Time (SRT)  
A preemptive version of SJN, where the process with the least remaining time is selected next. It optimizes turnaround time but requires accurate execution estimates.

### Multi-Level Queue Scheduling  
Divides processes into categories, such as foreground and background, with separate queues. Scheduling is done independently within and across these queues.

### Multi-Level Feedback Queue Scheduling  
An extension of multi-level queue scheduling where processes can move between queues based on their behavior and execution characteristics. It adapts dynamically to process needs.

---