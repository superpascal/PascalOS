# PascalOS Specification: Concurrency Design

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification  
**References:** SuperPascal Language Specification, Historical SuperPascal Concurrency Analysis

---

## 1. Overview

This specification defines the concurrency model for PascalOS, based on SuperPascal's cooperative multitasking and message-passing semantics. PascalOS implements **cooperative scheduling** with **synchronous message passing** via channels, providing deterministic parallelism suitable for educational use.

**Implementation Language:** All concurrency code **MUST** be implemented in **SuperPascal**. The scheduler, process management, channel implementation, and context switching logic **MUST** all be in SuperPascal. Context switching register save/restore **MAY** use minimal assembly if the compiler cannot generate efficient save/restore code, but all scheduling logic **MUST** be in SuperPascal.

**Key Concepts:**
- **Cooperative Multitasking:** Processes yield explicitly, no preemption
- **Synchronous Channels:** Rendezvous-based message passing
- **Parallel Constructs:** `parallel` and `forall` statements from SuperPascal
- **Process Isolation:** Each process has separate address space
- **Deterministic Execution:** Predictable, repeatable behavior

---

## 2. Concurrency Model

### 2.1 Cooperative Scheduling

**REQUIREMENT:** PascalOS **MUST** use cooperative scheduling (no preemption).

**SCHEDULING MODEL:**
- Processes yield control explicitly via `yield` or blocking operations
- No timer-based preemption
- No interrupt-driven context switches
- Deterministic execution order

**RATIONALE:**
- Educational clarity (predictable behavior)
- Simpler debugging (no race conditions from preemption)
- Aligns with SuperPascal's deterministic semantics
- Matches historical SuperPascal design

**YIELD POINTS:**
- Explicit `yield` statement
- Channel send/receive operations (blocking)
- System calls that block (I/O operations)
- Process completion

### 2.2 Process Model

**REQUIREMENT:** Each process **MUST** have its own address space and activation record.

**PROCESS STRUCTURE:**
```pascal
type
  Process = record
    PID: Word;              // Process identifier
    PC: DWord;              // Program counter
    BlockPointer: DWord;     // Block pointer (for nested blocks)
    Link: ^Process;         // Link to next process in queue
    State: ProcessState;    // Running, Ready, Blocked, Terminated
    AddressSpace: Byte;     // Address space ID (ASD)
    Stack: OSPointer[Byte]; // Stack memory
    Heap: OSPointer[Byte];  // Heap memory
  end;
```

**PROCESS STATES:**
- **Running:** Currently executing
- **Ready:** Ready to run (in ready queue)
- **Blocked:** Waiting for I/O or channel operation
- **Terminated:** Process completed

**ACTIVATION RECORD:**
- Minimal context: PC, Block Pointer, Link (3 words)
- Full context: All registers, stack pointer (for stackful coroutines)
- Context size depends on implementation (minimal vs full)

### 2.3 Ready Queue

**REQUIREMENT:** Scheduler **MUST** maintain a ready queue of runnable processes.

**QUEUE STRUCTURE:**
- FIFO (First-In-First-Out) by default
- Circular linked list of process descriptors
- Head pointer to first ready process
- Tail pointer to last ready process

**OPERATIONS:**
- `Enqueue(process)` - Add process to ready queue
- `Dequeue()` - Remove and return next process
- `IsEmpty()` - Check if queue is empty

**SCHEDULING:**
- Round-robin through ready queue
- Process runs until it yields or blocks
- Next process selected from queue head

---

## 3. SuperPascal Concurrency Constructs

### 3.1 Parallel Statement

**REQUIREMENT:** PascalOS **MUST** support SuperPascal's `parallel` statement.

**SYNTAX:**
```pascal
parallel
  process
    Statement1;
  endprocess |
  process
    Statement2;
  endprocess |
  process
    Statement3;
  endprocess
endparallel
```

**SEMANTICS:**
1. All processes in `parallel` block are activated
2. Each process gets its own activation record
3. Processes execute cooperatively (cooperative multitasking)
4. Execution continues after `endparallel` only when all processes complete
5. If all processes block (deadlock), runtime error is raised

**PROCESS ACTIVATION:**
- Each process gets its own activation record
- Activation record contains: Program Counter, Block Pointer, Link
- Processes are added to ready queue
- Scheduler selects next ready process (FIFO by default)

**CONTEXT SWITCHING:**
- Occurs at blocking operations (send/receive)
- Occurs when process completes
- Minimal overhead: only 3 words saved/restored per process (on retro platforms)

**DEADLOCK DETECTION:**
- If all processes are blocked and ready queue is empty → deadlock
- Runtime raises deadlock error with line number information

**EXAMPLE:**
```pascal
parallel
  process
    ComputeA;  // Process 1
  endprocess |
  process
    ComputeB;  // Process 2
  endprocess
endparallel
// Execution continues here only after both processes complete
```

### 3.2 Forall Statement

**REQUIREMENT:** PascalOS **MUST** support SuperPascal's `forall` statement.

**SYNTAX:**
```pascal
forall i := 1 to 10 do
  Process(i);
```

**SEMANTICS:**
1. Evaluate loop bounds (once)
2. Create one process per iteration value
3. Each process executes statement body with its loop variable value
4. All processes execute concurrently
5. Execution continues after `forall` only when all processes complete

**PROCESS CREATION:**
- Number of processes = `upper - lower + 1`
- Each process gets its own copy of loop variable
- All processes share same statement body (code)

**EXAMPLE:**
```pascal
forall i := 1 to 10 do
  Process(i);  // Creates 10 processes, each with different i value
```

**RULES:**
- Loop variable is read-only in body
- Initial and final expressions evaluated once
- All processes must complete before continuing
- Processes cannot share mutable state (compile-time checked)

### 3.3 Channel Communication

**REQUIREMENT:** PascalOS **MUST** support SuperPascal's synchronous channels.

**CHANNEL TYPES:**
```pascal
type
  IntChannel = channel[integer];
  StringChannel = channel[string];
  RecordChannel = channel[MyRecord];
```

**CHANNEL OPERATIONS:**
- `open(ch)` - Open channel for communication
- `send(ch, value)` - Send value on channel (blocks until receiver ready)
- `receive(ch, variable)` - Receive value from channel (blocks until sender ready)
- `close(ch)` - Close channel (optional)

**SYNCHRONOUS RENDEZVOUS:**
- Both sender and receiver must be ready
- Direct stack-to-stack copy (zero-copy)
- Both processes continue after rendezvous
- Deterministic execution order

**SEND SEMANTICS:**
1. Check channel is open
2. Search for matching receiver on same channel
3. If receiver found: copy message data, wake receiver, continue
4. If no receiver: block current process, add to channel wait queue, context switch

**RECEIVE SEMANTICS:**
1. Check channel is open
2. Search for matching sender on same channel
3. If sender found: copy message data, wake sender, continue
4. If no sender: block current process, add to channel wait queue, context switch

**EXAMPLE:**
```pascal
type IntChannel = channel[integer];
var c: IntChannel;
var value: integer;

open(c);

parallel
  process
    send(c, 42);  // Blocks until receiver ready
  endprocess |
  process
    receive(c, value);  // Blocks until sender ready
  endprocess
endparallel
// Both processes continue after rendezvous
```

---

## 4. Process Management

### 4.1 Process Creation

**REQUIREMENT:** Processes **MUST** be created via OS system calls or language constructs.

**CREATION METHODS:**
1. **Language Constructs:** `parallel` and `forall` statements
2. **System Calls:** `ProcessSpawn(entryPoint, banks)` - Spawn new process

**PROCESS SPAWN:**
```pascal
function ProcessSpawn(entryPoint: Pointer; bankAlloc: Word): PID;
```

**SEMANTICS:**
1. Allocate process descriptor
2. Allocate address space (banks)
3. Load process code into address space
4. Initialize stack
5. Create activation record
6. Add to ready queue
7. Return process ID (PID)

### 4.2 Process Termination

**REQUIREMENT:** Processes **MUST** clean up resources on termination.

**TERMINATION SEQUENCE:**
1. Process completes execution
2. Free allocated memory (banks)
3. Remove from ready queue
4. Free process descriptor
5. Wake any processes waiting on this process (if any)

**SYSTEM CALL:**
```pascal
procedure ProcessTerminate;
```

### 4.3 Process Yielding

**REQUIREMENT:** Processes **MUST** yield control explicitly.

**YIELD OPERATIONS:**
- `yield` statement - Explicit yield
- Channel send/receive - Implicit yield (if blocked)
- Blocking I/O - Implicit yield

**SYSTEM CALL:**
```pascal
procedure Yield;
```

**SEMANTICS:**
1. Save current process context
2. Add current process to ready queue (if not blocking)
3. Select next process from ready queue
4. Restore next process context
5. Continue execution of next process

---

## 5. Context Switching

### 5.1 Minimal Context Switching

**REQUIREMENT:** PascalOS **SHOULD** support minimal context switching for efficiency.

**MINIMAL CONTEXT (3 words):**
- Program Counter (PC)
- Block Pointer
- Link (to next process)

**USE CASE:**
- Historical SuperPascal compatibility
- Minimal overhead
- Suitable for simple parallel constructs

**LIMITATIONS:**
- Cannot suspend in nested procedure calls
- Limited to top-level parallel blocks
- Stack not preserved between yields

### 5.2 Full Stackful Context Switching

**REQUIREMENT:** PascalOS **SHOULD** support full stackful context switching for flexibility.

**FULL CONTEXT:**
- All CPU registers (A, X, Y, SP, etc.)
- Stack pointer
- Program counter
- Status flags

**USE CASE:**
- Modern coroutine-style concurrency
- Can suspend in nested procedures
- Full stack preservation
- More flexible but higher overhead

**IMPLEMENTATION:**
- Save entire stack frame
- Restore entire stack frame
- Higher memory usage per process

### 5.3 Hybrid Approach

**REQUIREMENT:** PascalOS **MAY** use hybrid approach (minimal for simple cases, full for complex).

**STRATEGY:**
- Use minimal context for simple `parallel` blocks
- Use full context for process spawning
- Compiler/runtime decides based on context

---

## 6. Disjointness Checking

### 6.1 Compile-Time Checking

**REQUIREMENT:** Compiler **MUST** check for disjointness of mutable state in parallel processes.

**DISJOINTNESS RULES:**
- Processes cannot share mutable variables
- Processes can share read-only data (constants, immutable)
- Processes can communicate via channels
- Array elements accessed by different processes must be disjoint

**CHECKING ALGORITHM:**
- Static analysis of variable access
- Track which variables are read/written by each process
- Error if mutable variable accessed by multiple processes
- Allow if variable is read-only or accessed via channels

**ERROR REPORTING:**
- Clear error messages indicating shared mutable state
- Suggest using channels for communication
- Line numbers for problematic accesses

### 6.2 Runtime Checking

**REQUIREMENT:** Runtime **MAY** perform additional disjointness checks (optional).

**RUNTIME CHECKS:**
- Array bounds checking (already required)
- Channel validation
- Process isolation (address space separation)

---

## 7. Deadlock Detection

### 7.1 Deadlock Condition

**REQUIREMENT:** Runtime **MUST** detect deadlocks and report them.

**DEADLOCK CONDITION:**
- All processes are blocked
- Ready queue is empty
- No process can make progress

**DETECTION:**
- Check if all processes are blocked
- Check if ready queue is empty
- If both true → deadlock

### 7.2 Deadlock Reporting

**REQUIREMENT:** Deadlock errors **MUST** include useful debugging information.

**ERROR INFORMATION:**
- Deadlock detected message
- List of blocked processes
- Channel wait queues
- Process states
- Line numbers (if available)

**EXAMPLE:**
```
Deadlock detected:
  Process 1: Blocked on channel 'c1' (waiting for receiver)
  Process 2: Blocked on channel 'c2' (waiting for sender)
  Ready queue: empty
```

---

## 8. Implementation Requirements

### 8.1 Scheduler Implementation

**REQUIREMENT:** Scheduler **MUST** be implemented in SuperPascal (not assembly).

**SCHEDULER STRUCTURE:**
```pascal
procedure Scheduler;
var
  current: ^Process;
begin
  while true do
  begin
    current := DequeueReady;
    if current = nil then
      Idle;  // No processes ready
    else
    begin
      ExecuteProcess(current);
      if current.State = Ready then
        EnqueueReady(current);
    end;
  end;
end;
```

### 8.2 Channel Implementation

**REQUIREMENT:** Channels **MUST** be implemented with wait queues.

**CHANNEL STRUCTURE:**
```pascal
type
  Channel[T] = record
    Open: Boolean;
    SenderQueue: ^Process;  // Queue of waiting senders
    ReceiverQueue: ^Process; // Queue of waiting receivers
  end;
```

**WAIT QUEUE OPERATIONS:**
- Add process to wait queue (on block)
- Remove process from wait queue (on wake)
- Match sender with receiver (rendezvous)

---

## 9. Compliance

### 9.1 Mandatory Requirements

The following requirements are **MANDATORY**:

1. Cooperative scheduling (no preemption)
2. Support for `parallel` statement
3. Support for `forall` statement
4. Support for synchronous channels
5. Process isolation (separate address spaces)
6. Ready queue management
7. Context switching at yield points
8. Deadlock detection
9. Compile-time disjointness checking

### 9.2 Recommended Practices

The following practices are **RECOMMENDED**:

1. Full stackful context switching (for flexibility)
2. Runtime disjointness checking (additional safety)
3. Process priority (if needed)
4. Process debugging support
5. Performance monitoring

---

## 10. References

- SuperPascal Language Specification: `02_Grammar.md` (Sections 6.14, 6.15, 6.16)
- SuperPascal Language Specification: `04_Semantics.md` (Section 9)
- SuperPascal Language Specification: `03_TypeSystem.md` (Section 2.5)
- Combined Concurrency Analysis
- Historical SuperPascal Concurrency Analysis

---

## 11. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | December 2024 | Initial specification |

---

**End of Specification**
