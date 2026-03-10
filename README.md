# Simple Operating System
This project is a high-fidelity simulation of core Operating System components, designed to manage virtual resources (CPUs and RAM) for concurrent user processes. The system features a multi-layered architecture that bridges the gap between software applications and simulated hardware.

# System Architecture
The OS is organized into three primary layers to facilitate multi-processing and resource isolation:
* **Software Layer:** Manages multiple concurrent processes (PID 0 to N), each with its own execution context (PCB).
* **OS Kernel Layer:** Includes *MLQ Scheduler* - implements a Multi-Level Queue policy with 140 priority levels to determine process execution order and *Virtual Memory Engine* - isolates process memory spaces and handles virtual-to-physical address translation.
* **Hardware Simulation:** Simulates multi-core CPUs (Primary execution), RAM (Physical memory), and SWAP devices (Secondary storage).
# Key Features
## CPU Scheduling (MLQ Policy)
The scheduler employs a MLQ algorithm inspired by the Linux kernel:
- Priority Queues: 140 distinct priority levels, where lower values indicate higher priority
- Roung-Robin Execution: Processes within the same priority level are executed in time-slices using a round-robin style
- Multi-CPU Support: The dispatcher efficiently allocates processes to multiple available virtual CPUs

## Paging-Based Memory Management
A sophisticated memory subsystem provides complete process isolation through virtual memory:
* **Address Scheme:** Supports a 22-bit CPU address bus with 256B page sizes and a 16,000-entry page table.
* **Memory Hierarchy:** Includes *RAM (MEMRAM)* - the primary random-access memory for actice process pages and *SWAP (MEMSWP)* - the secondary storage supporting up to 4 devices for page overflow.
* **Core Operations:** Implements `ALLOC`, `FREE`, `READ`, `WRITE`
* **Demand Paging:** Utilizes a FIFO replacement policy to handle page faults and swap pages between RAM and SWAP.

## System Call Interface
Standardized interface `SYSCALL` allowing user applications to request kernel-level services:
- `listsyscall`: Displays available system calls
- `memmap`: Advanced memory mapping operations including limit increments and page swapping
- `killall`: Terminates processes by name, managing cleanup in the process and scheduling queues.

## Concurrency and Synchronization
Designed for multi-CPU environments, the system uses mutex locks to ensure thread-safe access to shared resources like the ready queue and physical memory frames.

# Technical Implementation
- Progamming Language: `C`
- Build System: `Makefile`
- Core Modules:
  * `sched.c` - MLQ logic and process picking
  * `mm.c`-`mm-vm.c` - Virtual memory and paging logic
  * `queue.c` - Priority queue operations
