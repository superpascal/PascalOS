# PascalOS Specification: IPC Mailbox System

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification  
**References:** Concurrency Design, MemoryGuard, Bank Sizing

---

## 1. Overview

This specification defines the Inter-Process Communication (IPC) mailbox system for PascalOS. Mailboxes provide **bidirectional message passing** between processes using a **single memory bank split in half** with **locks/mutexes** for synchronization. This design provides safe, deterministic communication suitable for educational use while minimizing memory usage.

**Implementation Language:** All IPC mailbox code **MUST** be implemented in **SuperPascal**. Mailbox creation, message sending/receiving, channel negotiation, lock/mutex operations, and queue management **MUST** all be in SuperPascal. No assembly code is required for IPC implementation.

**Key Concepts:**
- **Single-Bank Split Design:** One bank split in half (32KB send, 32KB receive)
- **Lock/Mutex Synchronization:** Prevents race conditions in cooperative multitasking
- **MemoryGuard Integration:** Uses OSPointer for safe memory access
- **Blocking Operations:** Send/receive block until message available
- **Deterministic Behavior:** Predictable, repeatable message delivery

---

## 2. Mailbox Architecture

### 2.1 Single-Bank Split Design

**REQUIREMENT:** Each mailbox **MUST** use a single memory bank, split to accommodate one or more channel pairs.

**BASIC CASE (Single Channel Pair):**
- **Single Bank:** One 64KB bank allocated per mailbox
- **Send Half:** First 32KB (0x0000-0x7FFF) for process A → process B messages
- **Receive Half:** Second 32KB (0x8000-0xFFFF) for process B → process A messages
- Both processes have access to the entire bank (via OSPointer)
- Bank is allocated by kernel when mailbox is created

**MULTI-CHANNEL CASE (Multiple Channel Pairs):**
- **Single Bank:** One 64KB bank allocated per mailbox
- **Channel Negotiation:** Processes negotiate number of channel pairs needed
- **Bank Carving:** Bank is divided into multiple channel pair regions
- **Buffer Space:** Safety buffer between each channel pair region
- Each channel pair has its own send/receive areas and locks
- Supports multiple coroutines within a process communicating with another process

**BIDIRECTIONAL COMMUNICATION (Single Channel):**
```
Process A                    Process B
    |                            |
    |--- Send Half (A→B) ------->|
    |   (0x0000-0x7FFF)          |
    |                            |
    |<--- Receive Half (B→A) ----|
    |   (0x8000-0xFFFF)          |
    |                            |
```

**MULTI-CHANNEL COMMUNICATION:**
```
Process A (Multiple Coroutines)    Process B
    |                                  |
    |--- Channel 0 Send (A→B) ------->|
    |   Coroutine 0                    |
    |--- Channel 1 Send (A→B) ------->|
    |   Coroutine 1                    |
    |--- Channel 2 Send (A→B) ------->|
    |   Coroutine 2                    |
    |                                  |
    |<--- Channel 0 Receive (B→A) ----|
    |<--- Channel 1 Receive (B→A) ----|
    |<--- Channel 2 Receive (B→A) ----|
```

### 2.1.1 Communication Sequence Diagrams

**SIMPLE TWO-WAY CHANNEL SEQUENCE:**

```mermaid
sequenceDiagram
    participant PA as Process A
    participant Kernel as Kernel
    participant MB as Mailbox Bank
    participant PB as Process B

    Note over PA,PB: Mailbox Creation
    PA->>Kernel: MailboxCreate(ProcessB)
    Kernel->>MB: Allocate Bank (64KB)
    Kernel->>MB: Initialize Send Half (0x0000-0x7FFF)
    Kernel->>MB: Initialize Receive Half (0x8000-0xFFFF)
    Kernel->>PA: Grant OSPointer
    Kernel->>PB: Grant OSPointer
    Kernel->>PA: Return MailboxID

    Note over PA,PB: Process A Sends to Process B
    PA->>Kernel: MailboxSend(mailbox, 0, msg)
    Kernel->>MB: Acquire Send Lock (bank[0])
    Kernel->>MB: Enqueue Message (Send Queue)
    Kernel->>MB: Release Send Lock
    Kernel->>PB: Wake Receiver (if waiting)
    Kernel->>PA: Return Success

    Note over PA,PB: Process B Receives from Process A
    PB->>Kernel: MailboxReceive(mailbox, 0, msg)
    Kernel->>MB: Acquire Receive Lock (bank[32768])
    Kernel->>MB: Dequeue Message (Receive Queue)
    Kernel->>MB: Release Receive Lock
    Kernel->>PB: Return Message

    Note over PA,PB: Process B Sends to Process A
    PB->>Kernel: MailboxSend(mailbox, 0, msg)
    Kernel->>MB: Acquire Receive Lock (bank[32768])
    Kernel->>MB: Enqueue Message (Receive Queue)
    Kernel->>MB: Release Receive Lock
    Kernel->>PA: Wake Receiver (if waiting)
    Kernel->>PB: Return Success

    Note over PA,PB: Process A Receives from Process B
    PA->>Kernel: MailboxReceive(mailbox, 0, msg)
    Kernel->>MB: Acquire Send Lock (bank[0])
    Kernel->>MB: Dequeue Message (Send Queue)
    Kernel->>MB: Release Send Lock
    Kernel->>PA: Return Message
```

**MULTIPLE COROUTINE SENDER/RECEIVER PAIRS SEQUENCE:**

```mermaid
sequenceDiagram
    participant CA0 as Process A<br/>Coroutine 0
    participant CA1 as Process A<br/>Coroutine 1
    participant CA2 as Process A<br/>Coroutine 2
    participant Kernel as Kernel
    participant MB as Mailbox Bank<br/>(3 Channels)
    participant CB0 as Process B<br/>Coroutine 0
    participant CB1 as Process B<br/>Coroutine 1
    participant CB2 as Process B<br/>Coroutine 2

    Note over CA0,CB2: Mailbox Creation (3 Channels)
    CA0->>Kernel: MailboxCreateMulti(ProcessB, 3)
    Kernel->>MB: Allocate Bank (64KB)
    Kernel->>MB: Carve into 3 Channel Pairs
    Kernel->>MB: Initialize Channel 0 (Send/Receive)
    Kernel->>MB: Initialize Channel 1 (Send/Receive)
    Kernel->>MB: Initialize Channel 2 (Send/Receive)
    Kernel->>CA0: Grant OSPointer
    Kernel->>CB0: Grant OSPointer
    Kernel->>CA0: Return MailboxID

    Note over CA0,CB2: Parallel Communication
    par Coroutine 0 Communication
        CA0->>Kernel: MailboxSend(mailbox, 0, msg0)
        Kernel->>MB: Acquire Channel 0 Send Lock
        Kernel->>MB: Enqueue (Channel 0 Send)
        Kernel->>MB: Release Lock
        Kernel->>CB0: Wake Receiver
        Kernel->>CA0: Success
        
        CB0->>Kernel: MailboxReceive(mailbox, 0, msg0)
        Kernel->>MB: Acquire Channel 0 Receive Lock
        Kernel->>MB: Dequeue (Channel 0 Receive)
        Kernel->>MB: Release Lock
        Kernel->>CB0: Return Message
    and Coroutine 1 Communication
        CA1->>Kernel: MailboxSend(mailbox, 1, msg1)
        Kernel->>MB: Acquire Channel 1 Send Lock
        Kernel->>MB: Enqueue (Channel 1 Send)
        Kernel->>MB: Release Lock
        Kernel->>CB1: Wake Receiver
        Kernel->>CA1: Success
        
        CB1->>Kernel: MailboxReceive(mailbox, 1, msg1)
        Kernel->>MB: Acquire Channel 1 Receive Lock
        Kernel->>MB: Dequeue (Channel 1 Receive)
        Kernel->>MB: Release Lock
        Kernel->>CB1: Return Message
    and Coroutine 2 Communication
        CA2->>Kernel: MailboxSend(mailbox, 2, msg2)
        Kernel->>MB: Acquire Channel 2 Send Lock
        Kernel->>MB: Enqueue (Channel 2 Send)
        Kernel->>MB: Release Lock
        Kernel->>CB2: Wake Receiver
        Kernel->>CA2: Success
        
        CB2->>Kernel: MailboxReceive(mailbox, 2, msg2)
        Kernel->>MB: Acquire Channel 2 Receive Lock
        Kernel->>MB: Dequeue (Channel 2 Receive)
        Kernel->>MB: Release Lock
        Kernel->>CB2: Return Message
    end

    Note over CA0,CB2: Bidirectional Communication
    CB0->>Kernel: MailboxSend(mailbox, 0, reply0)
    Kernel->>MB: Acquire Channel 0 Receive Lock
    Kernel->>MB: Enqueue (Channel 0 Receive)
    Kernel->>MB: Release Lock
    Kernel->>CA0: Wake Receiver
    Kernel->>CB0: Success
    
    CA0->>Kernel: MailboxReceive(mailbox, 0, reply0)
    Kernel->>MB: Acquire Channel 0 Send Lock
    Kernel->>MB: Dequeue (Channel 0 Send)
    Kernel->>MB: Release Lock
    Kernel->>CA0: Return Message
```

**RATIONALE:**
- Memory efficient (64KB instead of 128KB per mailbox)
- Clear separation of send/receive directions
- Supports multiple coroutines per process
- Flexible channel negotiation
- Buffer space prevents channel interference
- Educational clarity (see how channels are carved up)
- Reduces bank allocation overhead

### 2.2 Mailbox Structure

**REQUIREMENT:** Mailbox **MUST** be a kernel-managed object.

**MAILBOX STRUCTURE:**
```pascal
type
  MailboxID = Word;  // Unique mailbox identifier
  ChannelID = Byte;  // Channel identifier within mailbox
  
  ChannelPair = record
    ChannelID: ChannelID;
    SendOffset: Word;        // Offset to send area in bank
    ReceiveOffset: Word;     // Offset to receive area in bank
    SendSize: Word;          // Size of send area
    ReceiveSize: Word;       // Size of receive area
    SendLock: Mutex;         // Lock for send area
    ReceiveLock: Mutex;      // Lock for receive area
    SendQueue: MessageQueue; // Queue in send area
    ReceiveQueue: MessageQueue; // Queue in receive area
  end;
  
  Mailbox = record
    ID: MailboxID;
    ProcessA: PID;              // First process
    ProcessB: PID;              // Second process
    Bank: OSPointer[Byte];      // Single bank (carved into channels)
    ChannelCount: Byte;         // Number of channel pairs
    Channels: array[0..15] of ChannelPair; // Up to 16 channel pairs
    Open: Boolean;              // Is mailbox open?
  end;
```

**NOTE:** For backward compatibility, single-channel mailboxes use `ChannelCount = 1` with fixed 32KB split.

**MEMORY LAYOUT (Single Channel Pair, 64KB):**
```
Mailbox Bank (64KB):
├── Send Half (0x0000-0x7FFF, 32KB)
│   ├── Lock/Mutex (4 bytes at 0x0000)
│   ├── Queue Header (16 bytes at 0x0004)
│   └── Message Slots (remainder of send half)
│
└── Receive Half (0x8000-0xFFFF, 32KB)
    ├── Lock/Mutex (4 bytes at 0x8000)
    ├── Queue Header (16 bytes at 0x8004)
    └── Message Slots (remainder of receive half)
```

**MEMORY LAYOUT (Multiple Channel Pairs, 64KB):**
```
Mailbox Bank (64KB):
├── Channel 0 Send Area
│   ├── Lock/Mutex (4 bytes)
│   ├── Queue Header (16 bytes)
│   └── Message Slots
│
├── Buffer Space (safety gap)
│
├── Channel 0 Receive Area
│   ├── Lock/Mutex (4 bytes)
│   ├── Queue Header (16 bytes)
│   └── Message Slots
│
├── Buffer Space (safety gap)
│
├── Channel 1 Send Area
│   ├── Lock/Mutex (4 bytes)
│   ├── Queue Header (16 bytes)
│   └── Message Slots
│
├── Buffer Space (safety gap)
│
├── Channel 1 Receive Area
│   ├── Lock/Mutex (4 bytes)
│   ├── Queue Header (16 bytes)
│   └── Message Slots
│
└── ... (additional channel pairs)
```

**OFFSET CALCULATIONS (Single Channel):**
- Send Half Base: `bank[0]` (offset 0x0000)
- Receive Half Base: `bank[32768]` (offset 0x8000)
- Send Lock: `bank[0]` (4 bytes)
- Receive Lock: `bank[32768]` (4 bytes)
- Send Queue: `bank[4]` (starts after lock)
- Receive Queue: `bank[32772]` (starts after lock)

**OFFSET CALCULATIONS (Multi-Channel):**
- Each channel pair has negotiated offsets
- Offsets stored in `ChannelPair` structure
- Buffer space between channel pairs (configurable, typically 256-512 bytes)

### 2.3 Channel Negotiation

**REQUIREMENT:** Processes **MUST** negotiate the number of channel pairs before mailbox creation.

**NEGOTIATION PROCESS:**
1. Process A requests mailbox creation with desired channel count
2. Process B accepts or proposes different channel count
3. Processes agree on final channel count (1-16 channels)
4. Kernel calculates bank layout based on channel count
5. Kernel allocates bank and carves it into channel regions
6. Kernel initializes locks and queues for each channel

**NEGOTIATION API:**
```pascal
function MailboxNegotiate(processB: PID; requestedChannels: Byte; 
                          var agreedChannels: Byte): Boolean;
```

**NEGOTIATION SEMANTICS:**
- Process A calls `MailboxNegotiate` with desired channel count
- Process B receives negotiation request (via message or callback)
- Process B responds with accepted channel count (may be less than requested)
- If both agree, mailbox is created with agreed channel count
- If negotiation fails, mailbox creation fails

**CHANNEL COUNT LIMITS:**
- Minimum: 1 channel pair (default, backward compatible)
- Maximum: 16 channel pairs (practical limit for 64KB bank)
- Recommended: 2-4 channel pairs for typical use

### 2.4 Bank Carving Algorithm

**REQUIREMENT:** Kernel **MUST** carve bank into channel regions with buffer space.

**CARVING PROCESS:**
1. Calculate total space needed per channel pair:
   - Send area: Lock (4) + Header (16) + Message slots
   - Receive area: Lock (4) + Header (16) + Message slots
   - Buffer space: 256-512 bytes (safety gap)
2. Divide available bank space (64KB) by channel count
3. Allocate regions sequentially with buffer gaps
4. Store offsets in `ChannelPair` structures

**CARVING FORMULA:**
```
Total Bank Size = 65536 bytes
Buffer Size = 256 bytes (per gap)
Channels = N

Space per channel = (65536 - (N * BufferSize)) / N
Send area per channel = Space per channel / 2
Receive area per channel = Space per channel / 2
```

**EXAMPLE (4 Channels):**
```
Bank Size: 65536 bytes
Buffers: 4 * 256 = 1024 bytes
Available: 65536 - 1024 = 64512 bytes
Per Channel: 64512 / 4 = 16128 bytes
Send/Receive per channel: 16128 / 2 = 8064 bytes each
```

**LAYOUT EXAMPLE (4 Channels):**
```
Offset 0x0000:     Channel 0 Send (8064 bytes)
Offset 0x1F80:     Buffer (256 bytes)
Offset 0x2080:     Channel 0 Receive (8064 bytes)
Offset 0x3F80:     Buffer (256 bytes)
Offset 0x4080:     Channel 1 Send (8064 bytes)
Offset 0x5F80:     Buffer (256 bytes)
Offset 0x6080:     Channel 1 Receive (8064 bytes)
Offset 0x7F80:     Buffer (256 bytes)
Offset 0x8080:     Channel 2 Send (8064 bytes)
... (continues for all channels)
```

### 2.1.2 Sequence Diagram Notes

**SINGLE CHANNEL DIAGRAM EXPLANATION:**
- Shows complete lifecycle: creation, send, receive, bidirectional communication
- Demonstrates lock acquisition/release for each operation
- Shows kernel mediation of all mailbox operations
- Illustrates how Process A and Process B use opposite halves for send/receive

**MULTI-CHANNEL DIAGRAM EXPLANATION:**
- Shows mailbox creation with 3 channel pairs
- Demonstrates parallel communication across multiple channels
- Each coroutine uses its own channel ID (0, 1, 2)
- Shows independent locks per channel (no interference)
- Illustrates bidirectional communication per channel
- Parallel execution (par/and blocks) shows concurrent operations

**KEY OBSERVATIONS:**
- All operations go through kernel (MemoryGuard enforcement)
- Locks prevent race conditions in cooperative multitasking
- Each channel is independent (separate locks, queues)
- Buffer space between channels prevents accidental overlap
- Processes can have multiple coroutines using different channels simultaneously

**BLOCKING BEHAVIOR SEQUENCE:**

```mermaid
sequenceDiagram
    participant PA as Process A
    participant Kernel as Kernel
    participant MB as Mailbox Bank
    participant Scheduler as Scheduler
    participant PB as Process B

    Note over PA,PB: Receiver Blocks (Queue Empty)
    PB->>Kernel: MailboxReceive(mailbox, 0, msg)
    Kernel->>MB: Acquire Receive Lock
    Kernel->>MB: Check Queue (Empty)
    Kernel->>Scheduler: Block Process B
    Kernel->>Scheduler: Add to Wait Queue
    Kernel->>Scheduler: Yield (Context Switch)
    Scheduler->>PA: Resume Process A

    Note over PA,PB: Sender Wakes Receiver
    PA->>Kernel: MailboxSend(mailbox, 0, msg)
    Kernel->>MB: Acquire Send Lock
    Kernel->>MB: Enqueue Message
    Kernel->>MB: Release Send Lock
    Kernel->>Scheduler: Wake Process B (from Wait Queue)
    Kernel->>Scheduler: Add Process B to Ready Queue
    Kernel->>PA: Return Success

    Note over PA,PB: Receiver Continues
    Scheduler->>PB: Resume Process B
    Kernel->>MB: Acquire Receive Lock
    Kernel->>MB: Dequeue Message (now available)
    Kernel->>MB: Release Receive Lock
    Kernel->>PB: Return Message
```

**BLOCKING DIAGRAM EXPLANATION:**
- Shows what happens when receiver tries to receive from empty queue
- Process blocks and yields control (cooperative multitasking)
- Sender wakes blocked receiver when message arrives
- Scheduler manages ready queue and wait queues
- Demonstrates deterministic blocking behavior

---

## 3. Lock/Mutex Mechanism

### 3.1 Mutex Structure

**REQUIREMENT:** Mailbox **MUST** use mutexes for synchronization.

**MUTEX STRUCTURE:**
```pascal
type
  Mutex = record
    Locked: Boolean;      // Is mutex locked?
    Owner: PID;           // Process that owns lock (if locked)
    WaitQueue: ^Process;  // Queue of waiting processes
  end;
```

**COOPERATIVE MULTITASKING:**
- No hardware atomic operations needed
- Simple check-and-set (no preemption during check)
- If locked, process yields and waits
- If unlocked, process acquires lock and continues

### 3.2 Lock Operations

**REQUIREMENT:** Mutex **MUST** provide lock and unlock operations.

**LOCK OPERATION:**
```pascal
procedure MutexLock(var m: Mutex);
begin
  while m.Locked do
  begin
    // Another process has lock
    EnqueueWait(m.WaitQueue, CurrentProcess);
    Yield;  // Yield to other processes
  end;
  // Lock acquired
  m.Locked := true;
  m.Owner := CurrentProcess.PID;
end;
```

**UNLOCK OPERATION:**
```pascal
procedure MutexUnlock(var m: Mutex);
begin
  if m.Owner <> CurrentProcess.PID then
    RaiseError('Not lock owner');
  
  m.Locked := false;
  m.Owner := 0;
  
  // Wake next waiting process
  if m.WaitQueue <> nil then
  begin
    process := DequeueWait(m.WaitQueue);
    EnqueueReady(process);
  end;
end;
```

**COOPERATIVE SAFETY:**
- Check and set happen atomically (no preemption)
- If lock is held, process yields (cooperative)
- Next process can acquire lock when current unlocks
- Deterministic behavior (no race conditions)

---

## 4. Message Queue

### 4.1 Queue Structure

**REQUIREMENT:** Each bank **MUST** contain a message queue.

**QUEUE STRUCTURE:**
```pascal
type
  MessageHeader = record
    Size: Word;        // Message size in bytes
    Type: Byte;        // Message type
    Reserved: Byte;    // Reserved for future use
  end;
  
  Message = record
    Header: MessageHeader;
    Data: array[0..MaxMessageSize-1] of Byte;
  end;
  
  MessageQueue = record
    Head: Word;        // Index of first message
    Tail: Word;        // Index of last message
    Count: Word;       // Number of messages
    MaxMessages: Word; // Maximum messages in queue
    Messages: OSPointer[Message]; // Pointer to message array
  end;
```

**QUEUE LAYOUT:**
- Fixed-size message slots
- Circular buffer implementation
- Head/Tail pointers for FIFO
- Count for quick empty/full check

### 4.2 Queue Operations

**REQUIREMENT:** Queue **MUST** support enqueue and dequeue operations.

**QUEUE OFFSET CALCULATION:**
- Send Queue: Base offset 0x0004 (after send lock)
- Receive Queue: Base offset 0x8004 (after receive lock)
- Queue header at base offset
- Message slots start after header

**ENQUEUE:**
```pascal
function QueueEnqueue(var q: MessageQueue; msg: Message): Boolean;
begin
  if q.Count >= q.MaxMessages then
    Exit(false);  // Queue full
  
  // Add message at tail
  // Calculate message slot address: base + header_size + (tail * message_size)
  q.Messages[q.Tail] := msg;
  q.Tail := (q.Tail + 1) mod q.MaxMessages;
  q.Count := q.Count + 1;
  Exit(true);
end;
```

**DEQUEUE:**
```pascal
function QueueDequeue(var q: MessageQueue; var msg: Message): Boolean;
begin
  if q.Count = 0 then
    Exit(false);  // Queue empty
  
  // Remove message from head
  // Calculate message slot address: base + header_size + (head * message_size)
  msg := q.Messages[q.Head];
  q.Head := (q.Head + 1) mod q.MaxMessages;
  q.Count := q.Count - 1;
  Exit(true);
end;
```

**NOTE:** Message slots are accessed via OSPointer indexing with calculated offsets within the bank.

---

## 5. Mailbox Operations

### 5.1 Mailbox Creation

**REQUIREMENT:** Mailbox **MUST** be created via system call with channel negotiation.

**SYSTEM CALL (Single Channel - Backward Compatible):**
```pascal
function MailboxCreate(processB: PID): MailboxID;
```
Creates mailbox with 1 channel pair (default).

**SYSTEM CALL (Multi-Channel):**
```pascal
function MailboxCreateMulti(processB: PID; channelCount: Byte): MailboxID;
```
Creates mailbox with negotiated channel count.

**CREATION PROCESS (Single Channel):**
1. Allocate single memory bank (64KB)
2. Initialize send half (first 32KB):
   - Initialize send mutex at offset 0x0000
   - Initialize send queue header at offset 0x0004
   - Set up message slots in remainder of send half
3. Initialize receive half (second 32KB):
   - Initialize receive mutex at offset 0x8000
   - Initialize receive queue header at offset 0x8004
   - Set up message slots in remainder of receive half
4. Create mailbox structure (ChannelCount = 1)
5. Grant OSPointer to both processes
6. Register mailbox in kernel
7. Return mailbox ID

**CREATION PROCESS (Multi-Channel):**
1. Negotiate channel count with process B (if not pre-negotiated)
2. Allocate single memory bank (64KB)
3. Calculate bank layout (carve into channel regions)
4. For each channel pair:
   - Calculate send/receive offsets
   - Initialize send mutex at send offset
   - Initialize send queue header (after mutex)
   - Initialize receive mutex at receive offset
   - Initialize receive queue header (after mutex)
   - Set up message slots in remainder of each area
   - Add buffer space between channel pairs
5. Create mailbox structure with channel array
6. Grant OSPointer to both processes
7. Register mailbox in kernel
8. Return mailbox ID

**MEMORY ALLOCATION:**
- Single Bank: `BankAlloc(65536)` → OSPointer[Byte]
- Bank zeroed on allocation
- **Single Channel:** Split into two halves: Send (0x0000-0x7FFF) and Receive (0x8000-0xFFFF)
- **Multi-Channel:** Carved into channel regions with buffer space
- OSPointer granted to both processes

**EXAMPLE:**
```pascal
var
  mailbox: MailboxID;
  otherPID: PID;
  
otherPID := ProcessSpawn(OtherProcess, 2);
mailbox := MailboxCreate(otherPID);
```

### 5.2 Mailbox Send

**REQUIREMENT:** Send operation **MUST** use specified channel with lock.

**SYSTEM CALL:**
```pascal
function MailboxSend(mailbox: MailboxID; channel: ChannelID; msg: Message): Boolean;
```

**SEND PROCESS:**
1. Look up mailbox by ID
2. Verify current process is ProcessA or ProcessB
3. Verify channel ID is valid (0 to ChannelCount-1)
4. Get channel pair structure for specified channel
5. Acquire send lock for channel (mutex at channel.SendOffset)
6. Enqueue message in channel's send queue
7. Release send lock
8. Wake any waiting receivers on this channel
9. Return success

**OFFSET CALCULATION (Single Channel):**
- Send lock: `mailbox.Bank[0]` (4 bytes)
- Send queue header: `mailbox.Bank[4]` (16 bytes)
- Send message slots: `mailbox.Bank[20]` onwards (within first 32KB)

**OFFSET CALCULATION (Multi-Channel):**
- Send lock: `mailbox.Bank[channel.SendOffset]` (4 bytes)
- Send queue header: `mailbox.Bank[channel.SendOffset + 4]` (16 bytes)
- Send message slots: `mailbox.Bank[channel.SendOffset + 20]` onwards (within channel.SendSize)

**BLOCKING BEHAVIOR:**
- If queue is full, block until space available
- Process yields while waiting
- Woken when receiver dequeues message

**EXAMPLE (Single Channel):**
```pascal
var
  msg: Message;
  mailbox: MailboxID;
  
msg.Header.Size := 10;
msg.Header.Type := 1;
// ... fill msg.Data ...
if not MailboxSend(mailbox, 0, msg) then  // Channel 0
  WriteLn('Send failed');
```

**EXAMPLE (Multi-Channel):**
```pascal
var
  msg: Message;
  mailbox: MailboxID;
  
// Coroutine 0 sends on channel 0
msg.Header.Size := 10;
msg.Header.Type := 1;
MailboxSend(mailbox, 0, msg);

// Coroutine 1 sends on channel 1
msg.Header.Size := 20;
msg.Header.Type := 2;
MailboxSend(mailbox, 1, msg);
```

### 5.3 Mailbox Receive

**REQUIREMENT:** Receive operation **MUST** use specified channel with lock.

**SYSTEM CALL:**
```pascal
function MailboxReceive(mailbox: MailboxID; channel: ChannelID; var msg: Message): Boolean;
```

**RECEIVE PROCESS:**
1. Look up mailbox by ID
2. Verify current process is ProcessA or ProcessB
3. Verify channel ID is valid (0 to ChannelCount-1)
4. Get channel pair structure for specified channel
5. Acquire receive lock for channel (mutex at channel.ReceiveOffset)
6. Dequeue message from channel's receive queue
7. Release receive lock
8. Return message and success

**OFFSET CALCULATION (Single Channel):**
- Receive lock: `mailbox.Bank[32768]` (4 bytes, offset 0x8000)
- Receive queue header: `mailbox.Bank[32772]` (16 bytes, offset 0x8004)
- Receive message slots: `mailbox.Bank[32788]` onwards (within second 32KB)

**OFFSET CALCULATION (Multi-Channel):**
- Receive lock: `mailbox.Bank[channel.ReceiveOffset]` (4 bytes)
- Receive queue header: `mailbox.Bank[channel.ReceiveOffset + 4]` (16 bytes)
- Receive message slots: `mailbox.Bank[channel.ReceiveOffset + 20]` onwards (within channel.ReceiveSize)

**BLOCKING BEHAVIOR:**
- If queue is empty, block until message available
- Process yields while waiting
- Woken when sender enqueues message

**EXAMPLE (Single Channel):**
```pascal
var
  msg: Message;
  mailbox: MailboxID;
  
if MailboxReceive(mailbox, 0, msg) then  // Channel 0
begin
  WriteLn('Received message type: ', msg.Header.Type);
  // ... process msg.Data ...
end;
```

**EXAMPLE (Multi-Channel):**
```pascal
var
  msg: Message;
  mailbox: MailboxID;
  
// Coroutine 0 receives on channel 0
if MailboxReceive(mailbox, 0, msg) then
  ProcessMessage0(msg);

// Coroutine 1 receives on channel 1
if MailboxReceive(mailbox, 1, msg) then
  ProcessMessage1(msg);
```

### 5.4 Mailbox Destruction

**REQUIREMENT:** Mailbox **MUST** be destroyed when no longer needed.

**SYSTEM CALL:**
```pascal
function MailboxDestroy(mailbox: MailboxID): Boolean;
```

**DESTRUCTION PROCESS:**
1. Verify current process owns mailbox
2. Wait for all pending operations to complete
3. Free mailbox bank (BankFree)
4. Remove mailbox from kernel registry
5. Return success

**SAFETY:**
- Only owner process can destroy
- All messages processed before destruction
- Bank returned to free pool
- OSPointer invalidated

---

## 6. Process Perspective

### 6.1 Process A View

**FROM PROCESS A'S PERSPECTIVE (Single Channel):**
- **Send Half (0x0000-0x7FFF):** Process A sends messages to Process B
- **Receive Half (0x8000-0xFFFF):** Process A receives messages from Process B
- Process A has OSPointer to entire bank
- Process A uses send lock (at bank[0]) for send half
- Process A uses receive lock (at bank[32768]) for receive half

**FROM PROCESS A'S PERSPECTIVE (Multi-Channel):**
- **Channel 0 Send:** Process A coroutine 0 sends to Process B
- **Channel 0 Receive:** Process A coroutine 0 receives from Process B
- **Channel 1 Send:** Process A coroutine 1 sends to Process B
- **Channel 1 Receive:** Process A coroutine 1 receives from Process B
- ... (additional channels for additional coroutines)
- Process A has OSPointer to entire bank
- Each coroutine uses its channel's locks

### 6.2 Process B View

**FROM PROCESS B'S PERSPECTIVE (Single Channel):**
- **Send Half (0x0000-0x7FFF):** Process B receives messages from Process A
- **Receive Half (0x8000-0xFFFF):** Process B sends messages to Process A
- Process B has OSPointer to entire bank
- Process B uses receive lock (at bank[0]) for send half (opposite direction)
- Process B uses send lock (at bank[32768]) for receive half (opposite direction)

**FROM PROCESS B'S PERSPECTIVE (Multi-Channel):**
- **Channel 0 Send:** Process B receives from Process A coroutine 0
- **Channel 0 Receive:** Process B sends to Process A coroutine 0
- **Channel 1 Send:** Process B receives from Process A coroutine 1
- **Channel 1 Receive:** Process B sends to Process A coroutine 1
- ... (additional channels)
- Process B has OSPointer to entire bank
- Process B uses channels in reverse (receives from send, sends to receive)

**NOTE:** The send/receive areas are named from Process A's perspective. Process B uses them in reverse:
- Process B receives from Process A's send areas
- Process B sends to Process A's receive areas

---

## 7. Integration with SuperPascal Channels

### 7.1 Channel to Mailbox Mapping

**REQUIREMENT:** SuperPascal channels **MAY** be implemented using mailboxes.

**MAPPING (Single Channel):**
- Language-level `channel[T]` → OS-level mailbox (single channel)
- `send(ch, value)` → `MailboxSend(mailbox, 0, message)`
- `receive(ch, variable)` → `MailboxReceive(mailbox, 0, message)`
- Compiler/runtime handles translation

**MAPPING (Multi-Channel):**
- Language-level `parallel` block with multiple channels → OS-level mailbox (multi-channel)
- Each channel in `parallel` block maps to a channel ID in mailbox
- `send(ch1, value)` → `MailboxSend(mailbox, channelID1, message)`
- `receive(ch2, variable)` → `MailboxReceive(mailbox, channelID2, message)`
- Compiler/runtime handles channel ID assignment

**BENEFITS:**
- Language channels map to OS mailboxes
- Multiple coroutines can use different channels
- Students see both language and OS levels
- Educational value (see how channels are carved up in memory)

### 7.2 Channel Implementation

**IMPLEMENTATION (Single Channel):**
```pascal
// Language: send(ch, 42)
// Compiler generates:
var
  msg: Message;
  
msg.Header.Size := SizeOf(Integer);
msg.Header.Type := ChannelType;
Move(42, msg.Data, SizeOf(Integer));
MailboxSend(ch.MailboxID, 0, msg);  // Channel 0
```

**IMPLEMENTATION (Multi-Channel):**
```pascal
// Language: parallel
//   process send(ch1, 42); endprocess |
//   process send(ch2, 100); endprocess
// endparallel

// Compiler generates:
// Coroutine 0:
MailboxSend(mailbox, 0, msg1);  // Channel 0

// Coroutine 1:
MailboxSend(mailbox, 1, msg2);  // Channel 1
```

**CHANNEL ID ASSIGNMENT:**
- Compiler assigns channel IDs based on channel declaration order
- Or: Runtime assigns channel IDs during mailbox creation
- Channel IDs are opaque to user code (managed by compiler/runtime)

---

## 8. Error Handling

### 8.1 Error Conditions

**REQUIREMENT:** Mailbox operations **MUST** handle errors gracefully.

**ERROR CONDITIONS:**
- Invalid mailbox ID
- Invalid channel ID (out of range)
- Process not authorized
- Queue full (send)
- Queue empty (receive)
- Mailbox destroyed
- Lock timeout (if implemented)
- Channel negotiation failure

**ERROR RESPONSES:**
- Return error code
- Log error message
- Process continues (does not crash)

### 8.2 Deadlock Prevention

**REQUIREMENT:** Mailbox system **SHOULD** prevent deadlocks.

**PREVENTION:**
- Timeout on lock acquisition (optional)
- Deadlock detection (all processes blocked)
- Clear error messages
- Process termination on deadlock (if detected)

---

## 9. Performance Considerations

### 9.1 Memory Usage

**MEMORY REQUIREMENTS (Single Channel):**
- 1 bank per mailbox (64KB total)
- Split into two halves: 32KB each
- Queue overhead: ~20 bytes per half (lock + header)
- Message slots: remainder of each half (~32KB - 20 bytes)
- Typical: 500-1000 messages per half (depending on message size)

**MEMORY REQUIREMENTS (Multi-Channel):**
- 1 bank per mailbox (64KB total)
- Carved into N channel pairs with buffer space
- Per channel overhead: ~40 bytes (2 locks + 2 headers)
- Buffer space: 256-512 bytes per gap
- Message slots: remainder divided among channels
- Typical: 100-500 messages per channel (depending on channel count and message size)
- **Example (4 channels):** ~8000 bytes per channel, ~500 messages per channel

**MEMORY SAVINGS:**
- 50% reduction compared to two-bank design (64KB vs 128KB)
- Supports multiple coroutines without additional banks
- Efficient use of single bank for multiple channels

### 9.2 Synchronization Overhead

**LOCK OVERHEAD:**
- Lock acquisition: ~10-20 CPU cycles
- Queue operations: ~50-100 CPU cycles
- Message copy: ~100-500 CPU cycles (depending on size)
- Total: Minimal overhead for cooperative multitasking

---

## 10. Compliance

### 10.1 Mandatory Requirements

The following requirements are **MANDATORY**:

1. Single-bank design (64KB per mailbox)
2. Support for single channel pair (backward compatible)
3. Support for multiple channel pairs (1-16 channels)
4. Channel negotiation before mailbox creation
5. Bank carving algorithm with buffer space
6. Mutex/lock synchronization (one lock per channel area)
7. Message queue in each channel area
8. Blocking send/receive operations with channel ID
9. Mailbox creation/destruction
10. Process authorization
11. MemoryGuard integration (OSPointer)
12. Error handling
13. Fixed split at 32KB boundary for single channel (0x8000)
14. Negotiated offsets for multi-channel

### 10.2 Recommended Practices

The following practices are **RECOMMENDED**:

1. Channel to mailbox mapping
2. Deadlock detection
3. Timeout on operations
4. Message type system
5. Queue size limits
6. Dynamic channel negotiation
7. Buffer size configuration (256-512 bytes)
8. Channel ID assignment by compiler/runtime

---

## 11. References

- Concurrency Design Specification
- MemoryGuard Specification
- Bank Sizing Specification
- SuperPascal Language Specification (Channels)

---

## 12. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | December 2024 | Initial specification |

---

**End of Specification**
