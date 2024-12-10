# Deadlock

<img src="https://github.com/user-attachments/assets/3384aff2-3095-4bc2-b6e6-d8575305a47b" width="400" />

## What is Deadlock?  
A deadlock occurs when two or more processes are unable to proceed because each is waiting for a resource held by another, leading to indefinite blocking.

---

## Deadlock Conditions  
For a deadlock to occur, the following conditions must be simultaneously true:  
1. **Mutual Exclusion**: At least one resource must be non-shareable.  
2. **Hold and Wait**: A process holding a resource is waiting for additional resources held by other processes.  
3. **No Preemption**: Resources cannot be forcibly removed from a process.  
4. **Circular Wait**: A set of processes form a circular chain, each waiting for a resource held by the next.

---

## Deadlock Handling  

### Detection  
Deadlocks can be identified using algorithms to analyze resource allocation graphs. Once detected, corrective actions like process termination or resource preemption can be taken.

### Prevention  
Deadlocks can be prevented by breaking one of the necessary conditions. For example:  
- Avoid circular waits by imposing an order on resource requests.  
- Use a "no hold and wait" policy.

### Avoidance  
Algorithms like **Banker’s Algorithm** ensure that the system always remains in a safe state by preemptively analyzing resource allocations.

---

![Deadlock Graph](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e4/Deadlock_graph.svg/800px-Deadlock_graph.svg.png "Deadlock Graph")
