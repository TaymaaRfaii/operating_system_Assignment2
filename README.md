# Operating Systems 2025 – Assignment 2: Synchronization

## Overview
**Assignment 2** of the Operating Systems course (Spring 2025, Ben-Gurion University).  
The assignment focuses on **process synchronization** in xv6 using **Peterson locks** and **Tournament Tree locks**.  

By completing this assignment, we explore:
- Process synchronization
- Mutual exclusion
- Sleep and wakeup mechanisms in the xv6 kernel
- Multi-process coordination

## Contents
- **Peterson Locks**: Implemented a 2-process mutual exclusion lock in the xv6 kernel.
- **Tournament Tree Locks**: Built a multi-process lock using Peterson locks as building blocks in userspace.
- **Test Programs**:
  - `tournament.c`: Demonstrates multi-process critical section access using the tournament lock.
  - `libtournament.c`: Userspace library implementing tournament tree API.

## System Calls
Four system calls were implemented for Peterson locks:

1. `int peterson_create(void);`  
   Creates a new Peterson lock and returns its ID.

2. `int peterson_acquire(int lock_id, int role);`  
   Acquires the lock for the specified role (0 or 1).

3. `int peterson_release(int lock_id, int role);`  
   Releases the lock for the specified role.

4. `int peterson_destroy(int lock_id);`  
   Destroys the lock and invalidates its ID.

## Tournament Tree API (Userspace)
- `int tournament_create(int processes);`  
  Creates a tournament tree for `processes` (must be a power of 2 ≤ 16).

- `int tournament_acquire(void);`  
  Acquires the locks along the path to the root.

- `int tournament_release(void);`  
  Releases all acquired locks in reverse order.

## Compilation & Execution
1. Add `libtournament.c` to the `ULIB` variable in the Makefile.  
2. Compile xv6 with your modifications:
   ```bash
   make clean
   make
   make clean
   make
