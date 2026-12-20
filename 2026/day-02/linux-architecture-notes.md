# Day 02 – Linux Architecture, Processes, and systemd

## 1: What are the core components of Linux?

### Kernel: Manages CPU, memory, hardware and processes.

### User Space: Where users run applications and programs.

### Shell: Allows users to interact with Linux through commands.

### Init/Systemd: Starts and manages system services.

## 2: What is a process in Linux?

### A process is a program that is currently being executed. Every process has a unique Process ID (PID).

Example: Opening a browser creates one or more processes.

## 3: How is a process created in Linux?

### - fork() – Creates a new child process.
### - exec() – Loads a new program into a process.
### - exit() – Ends a process.

## 4: How does Linux manage processes?

### The kernel decides which process gets CPU time and memory. It helps multiple programs work at the same time.

## 5: What are the different process states in Linux?

### - Running (R): Running or ready to run.
### - Sleeping (S): Waiting for something.
### - Uninterruptible Sleep (D): Usually waiting for hardware or storage.
### - Stopped (T): The process is paused.
### - Zombie (Z): The process has finished, but its parent has not collected its exit status.

## 6: What is systemd?

### Systemd is a tool that starts and manages services in Linux. It usually has a Process ID of 1.

## 7: What does systemd do?
### - Starts services when Linux boots.
### - Stops and restarts services.
### - Checks service status.
### - Manages service dependencies.
### - Restarts failed services when configured.

## 8: Why is systemd important?

### Systemd helps us manage services, find problems and keep the system working properly.

## 9: Why is Linux important for DevOps engineers?

### - To find and fix system problems.
### - To monitor CPU and memory usage.
### - To manage services.
### - To check error logs.
### - To fix application failures.

## 10: What did I learn today?

#### Today, I learned how Linux works, how processes are created and managed, and how systemd manages services. I also learned some useful Linux commands for monitoring and troubleshooting systems.

## 11: What are the five Linux commands I would use daily?

### ps - View processes
### top - Monitor CPU and memory usage
### free - Check memory usage
### systemctl - Manage system services
### journalctl - View system logs


