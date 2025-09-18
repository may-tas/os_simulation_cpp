# 🖥️ Operating System Simulation in C++

## 📌 Overview

This project simulates core functionalities of a multiprogramming operating system using C++. It models process creation, scheduling, disk I/O, memory management with paging, and system calls like `fork`, `wait`, and `exit`. It also handles advanced OS concepts such as **zombie processes**, **ready queues**, and **Least Recently Used (LRU)** page replacement.

---

## 🚀 Features

- CPU scheduling and ready queue simulation  
- Process Control Blocks (PCBs) with parent-child hierarchy  
- Support for `fork()`, `exit()`, and `wait()` behavior  
- Disk I/O management with per-disk queues  
- Memory management with paging and LRU replacement  
- Snapshot commands to inspect CPU, ready queue, I/O, and memory state

---

## 🛠️ Technologies Used

- **Language**: C++  
- **Concepts**: OOP, STL (`vector`, `map`, `list`), Memory Management  
- **OS Topics**: Process lifecycle, Scheduling, Paging, I/O, Zombie processes

---

## 📂 Files

| File        | Description |
|-------------|-------------|
| `main.cpp`  | CLI to interact with the OS simulator |
| `os.h`      | Core logic for process, memory, and I/O handling |
| `pcb.h`     | Process Control Block implementation |
| `disk.h`    | Disk I/O system and queue handling |

---

## 🧪 Sample Commands

Once the simulation starts, use these commands interactively:

```text
A            → Create a new process  
Q            → Move current process from CPU to ready queue  
fork         → Fork the current process  
exit         → Terminate current process  
wait         → Wait for child processes  
m <addr>     → Memory access (e.g., m 128)  
d <n> <file> → Use disk n to read/write file  
D <n>        → Finish current disk I/O on disk n  
S r          → Snapshot of CPU + Ready Queue  
S i          → Snapshot of disk I/O states  
S m          → Snapshot of memory usage
