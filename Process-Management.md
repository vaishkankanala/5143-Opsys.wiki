# Process Management
![Process Life Cycle](https://github.com/user-attachments/assets/a3099c8f-8749-44a6-816d-3c082c87d782)
<img src="https://github.com/user-attachments/assets/a3099c8f-8749-44a6-816d-3c082c87d782" width="200" />
## What is a Process?

A process is an active instance of a program in execution. It consists of multiple components, including:
- **Code**: The executable program instructions.
- **Data**: The information processed by the program.
- **Program Counter**: Tracks the instruction being executed.
- **Stack**: Maintains function calls and local variables.

---

## Key Concepts

### Threads
Threads are lightweight units of a process that share the same memory but operate independently. They enable concurrent execution within a process.

### Process States
Processes transition through the following states during their lifecycle:
1. **New**: Process creation.
2. **Ready**: Prepared for execution.
3. **Running**: Actively being executed.
4. **Waiting**: Waiting for a resource or event.
5. **Terminated**: Completion or termination of execution.

### Process Control Block (PCB)
The PCB is a data structure maintained by the operating system to store process metadata, including:
- Process ID
- Process state
- CPU registers
- Memory allocation details

### Context Switching
Context switching is the act of saving the state of a currently running process and restoring the state of the next process to be executed. This enables multitasking and efficient CPU utilization.

---

## Inter-Process Communication (IPC)

IPC mechanisms allow processes to communicate and synchronize their actions:
- **Pipes**: Unidirectional communication channels.
- **Message Queues**: Enable message exchange between processes.
- **Shared Memory**: Provides a shared region for processes to exchange data.
- **Sockets**: Facilitate communication over a network.

---