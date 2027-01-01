# PascalOS Specification: System Call Interface

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the system call (syscall) interface for PascalOS. System calls provide the mechanism for user programs to request services from the kernel, including file operations, process management, memory allocation, and device I/O.

**Implementation Language:** Syscall entry/exit code **MUST** be in **65C816 assembly** (COP interrupt handler entry/exit). All syscall implementation logic **MUST** be in **SuperPascal**. The syscall dispatcher, parameter extraction, and all syscall functions **MUST** be in SuperPascal. Assembly code **MUST** call SuperPascal dispatcher. SuperPascal runtime **MUST** provide syscall stubs (SuperPascal procedures that generate COP instructions).

**Key Concepts:**
- **Software Interrupt:** Syscalls invoked via COP (Co-Processor) instruction
- **Register Convention:** Parameters passed in 65C816 registers
- **Error Codes:** Standardized error return values
- **MemoryGuard Integration:** All memory operations validated
- **Process Isolation:** Syscalls enforce process boundaries

**Design Inspiration:** Based on Zeal-8-bit-OS syscall design, adapted for 65C816 and SuperPascal.

---

## 2. Syscall Invocation

### 2.1 Software Interrupt Mechanism

**REQUIREMENT:** Syscalls **MUST** be invoked via software interrupt.

**INVOCATION:**
- **Instruction:** `COP` (Co-Processor) instruction
- **Vector:** COP interrupt vector points to syscall handler
- **Mode:** Native mode (16-bit registers)
- **Stack:** Kernel switches to kernel stack on entry

**COP INSTRUCTION:**
```assembly
COP  ; Triggers COP interrupt vector
```

**SYSCALL HANDLER:**
1. Save user context (registers, stack)
2. Switch to kernel stack
3. Read syscall number from register A
4. Validate syscall number
5. Dispatch to syscall routine
6. Perform operation (with MemoryGuard checks)
7. Return result in register A
8. Restore user context
9. Return to user (RTI)

### 2.2 Register Convention

**REQUIREMENT:** Parameters **MUST** follow standard register convention.

**REGISTER USAGE:**
```
A (16-bit)  = Syscall number
X (16-bit)  = Parameter 1 (or low word of parameter)
Y (16-bit)  = Parameter 2 (or high word of parameter)
C (8-bit)   = Parameter 3 (small value)
D (8-bit)   = Parameter 4 (small value)
```

**RETURN VALUE:**
- **A (16-bit):** Return value or error code
- **Carry Flag:** Additional status (set = error, clear = success)
- **Zero Flag:** Additional status (set = zero result, clear = non-zero)

**PARAMETER BLOCKS:**
- For complex parameters (OSPointer, structures), pass pointer in X/Y
- Parameter block in user memory (zero page or known location)
- Kernel reads from user memory (with bounds checking)

---

## 3. Syscall Table

### 3.1 Syscall Numbers

**REQUIREMENT:** Syscalls **MUST** have assigned numbers.

**SYSCALL TABLE:**
```
Category: Process Management (0x00-0x0F)
  0x00 - ProcessSpawn      - Spawn new process
  0x01 - ProcessExit       - Exit current process
  0x02 - ProcessYield      - Yield to scheduler
  0x03 - ProcessGetPID    - Get process ID
  0x04 - ProcessWait      - Wait for child process

Category: Memory Management (0x10-0x1F)
  0x10 - BankAlloc         - Allocate memory bank
  0x11 - BankFree          - Free memory bank
  0x12 - BankGrant         - Grant bank to process
  0x13 - BankRevoke        - Revoke bank from process
  0x14 - MemRead8          - Read byte from OSPointer
  0x15 - MemWrite8         - Write byte to OSPointer
  0x16 - MemRead16         - Read word from OSPointer
  0x17 - MemWrite16        - Write word to OSPointer

Category: VFS Operations (0x20-0x3F)
  0x20 - VFSOpen           - Open file/directory/driver
  0x21 - VFSClose           - Close device
  0x22 - VFSRead             - Read from device
  0x23 - VFSWrite            - Write to device
  0x24 - VFSSeek             - Seek in file
  0x25 - VFSStat             - Get device status
  0x26 - VFSIOCtl            - I/O control
  0x27 - VFSMkdir            - Create directory
  0x28 - VFSRmdir            - Remove directory
  0x29 - VFSChdir            - Change directory
  0x2A - VFSCurdir           - Get current directory
  0x2B - VFSOpendir          - Open directory
  0x2C - VFSReaddir          - Read directory entry
  0x2D - VFSClosedir         - Close directory
  0x2E - VFSRemove           - Remove file
  0x2F - VFSMount            - Mount filesystem

Category: IPC Operations (0x40-0x4F)
  0x40 - MailboxCreate      - Create mailbox
  0x41 - MailboxCreateMulti - Create multi-channel mailbox
  0x42 - MailboxSend         - Send message
  0x43 - MailboxReceive     - Receive message
  0x44 - MailboxDestroy      - Destroy mailbox

Category: Time Operations (0x50-0x5F)
  0x50 - TimeGet            - Get current time
  0x51 - TimeSet             - Set current time
  0x52 - TimeSleep           - Sleep for duration

Category: System Information (0x60-0x6F)
  0x60 - SysGetVersion       - Get OS version
  0x61 - SysGetInfo          - Get system information
```

### 3.2 Syscall Categories

**CATEGORIES:**
- **Process Management:** Process creation, termination, scheduling
- **Memory Management:** Bank allocation, OSPointer operations
- **VFS Operations:** File, directory, driver operations
- **IPC Operations:** Inter-process communication
- **Time Operations:** Time and sleep operations
- **System Information:** System queries

---

## 4. Process Management Syscalls

### 4.1 ProcessSpawn

**SYSCALL:** `0x00 - ProcessSpawn`

**DESCRIPTION:** Spawn a new process.

**PARAMETERS:**
- **X:** Pointer to entry point (24-bit address in X:Y format)
- **Y:** High word of entry point (if needed)
- **C:** Number of banks to allocate (1-255)

**RETURNS:**
- **A:** Process ID (PID) on success, 0 on error
- **Carry:** Set on error

**BEHAVIOR:**
- Allocates memory banks for new process
- Loads process code (if needed)
- Initializes process control block
- Adds process to ready queue
- Returns PID to caller

**ERRORS:**
- `ERR_NO_MEMORY` - No free banks available
- `ERR_INVALID_PARAMETER` - Invalid entry point or bank count

### 4.2 ProcessExit

**SYSCALL:** `0x01 - ProcessExit`

**DESCRIPTION:** Exit current process.

**PARAMETERS:**
- **A (low byte):** Exit code (0-255)

**RETURNS:**
- Never returns (process terminated)

**BEHAVIOR:**
- Closes all opened devices
- Frees allocated memory banks
- Removes process from ready queue
- Notifies parent process (if any)
- Schedules next process

### 4.3 ProcessYield

**SYSCALL:** `0x02 - ProcessYield`

**DESCRIPTION:** Yield CPU to scheduler.

**PARAMETERS:**
- None

**RETURNS:**
- **A:** 0 on success

**BEHAVIOR:**
- Saves current process context
- Schedules next ready process
- Restores new process context
- Returns to new process

### 4.4 ProcessGetPID

**SYSCALL:** `0x03 - ProcessGetPID`

**DESCRIPTION:** Get current process ID.

**PARAMETERS:**
- None

**RETURNS:**
- **A:** Current process ID

**BEHAVIOR:**
- Returns PID from process control block

### 4.5 ProcessWait

**SYSCALL:** `0x04 - ProcessWait`

**DESCRIPTION:** Wait for child process to exit.

**PARAMETERS:**
- **X:** Child process ID

**RETURNS:**
- **A:** Child exit code
- **Carry:** Set on error

**BEHAVIOR:**
- Blocks until child process exits
- Returns child's exit code
- Removes child from process table

**ERRORS:**
- `ERR_INVALID_PARAMETER` - Invalid PID
- `ERR_NOT_CHILD` - Process is not a child

---

## 5. Memory Management Syscalls

### 5.1 BankAlloc

**SYSCALL:** `0x10 - BankAlloc`

**DESCRIPTION:** Allocate memory bank(s).

**PARAMETERS:**
- **X:** Number of banks to allocate (1-255)

**RETURNS:**
- **A:** Bank ID (0-255) on success, 0 on error
- **Carry:** Set on error
- **X:** OSPointer handle (if single bank)

**BEHAVIOR:**
- Allocates contiguous memory banks
- Zeroes allocated memory
- Creates OSPointer capability
- Returns bank ID and OSPointer

**ERRORS:**
- `ERR_NO_MEMORY` - No free banks available
- `ERR_INVALID_PARAMETER` - Invalid bank count

### 5.2 BankFree

**SYSCALL:** `0x11 - BankFree`

**DESCRIPTION:** Free memory bank(s).

**PARAMETERS:**
- **X:** Bank ID (or OSPointer handle)

**RETURNS:**
- **A:** 0 on success, error code on failure
- **Carry:** Set on error

**BEHAVIOR:**
- Validates bank ownership
- Zeroes bank memory
- Frees bank(s) for reuse
- Invalidates OSPointer

**ERRORS:**
- `ERR_INVALID_PARAMETER` - Invalid bank ID
- `ERR_ACCESS_DENIED` - Bank not owned by process

### 5.3 MemRead8

**SYSCALL:** `0x14 - MemRead8`

**DESCRIPTION:** Read byte from OSPointer.

**PARAMETERS:**
- **X:** OSPointer handle (low word)
- **Y:** Index (offset within OSPointer)

**RETURNS:**
- **A (low byte):** Byte value read
- **Carry:** Set on error

**BEHAVIOR:**
- Validates OSPointer (ownership, bounds, rights)
- Checks index < OSPointer.Length
- Reads byte from [Bank:Base+Index]
- Returns byte value

**ERRORS:**
- `ERR_INVALID_PARAMETER` - Invalid OSPointer
- `ERR_ACCESS_DENIED` - No read right
- `ERR_OUT_OF_BOUNDS` - Index >= Length

### 5.4 MemWrite8

**SYSCALL:** `0x15 - MemWrite8`

**DESCRIPTION:** Write byte to OSPointer.

**PARAMETERS:**
- **X:** OSPointer handle (low word)
- **Y:** Index (offset within OSPointer)
- **C:** Byte value to write

**RETURNS:**
- **A:** 0 on success, error code on failure
- **Carry:** Set on error

**BEHAVIOR:**
- Validates OSPointer (ownership, bounds, rights)
- Checks index < OSPointer.Length
- Writes byte to [Bank:Base+Index]
- Returns success

**ERRORS:**
- `ERR_INVALID_PARAMETER` - Invalid OSPointer
- `ERR_ACCESS_DENIED` - No write right
- `ERR_OUT_OF_BOUNDS` - Index >= Length

---

## 6. VFS Syscalls

### 6.1 VFSOpen

**SYSCALL:** `0x20 - VFSOpen`

**DESCRIPTION:** Open file, directory, or driver.

**PARAMETERS:**
- **X:** Pointer to path string (OSPointer[Byte])
- **Y:** Open flags (O_RDONLY, O_WRONLY, etc.)

**RETURNS:**
- **A:** Device handle (0-255) on success, INVALID_HANDLE on error
- **Carry:** Set on error

**BEHAVIOR:**
- Resolves path (file, directory, or driver)
- Opens device
- Adds to device table
- Returns device handle

**ERRORS:**
- `ERR_FILE_NOT_FOUND` - File doesn't exist
- `ERR_ACCESS_DENIED` - Permission denied
- `ERR_NO_MORE_ENTRY` - Device table full

### 6.2 VFSClose

**SYSCALL:** `0x21 - VFSClose`

**DESCRIPTION:** Close device.

**PARAMETERS:**
- **A (low byte):** Device handle

**RETURNS:**
- **A:** 0 on success, error code on failure
- **Carry:** Set on error

**BEHAVIOR:**
- Validates device handle
- Closes device
- Removes from device table
- Frees resources

**ERRORS:**
- `ERR_INVALID_PARAMETER` - Invalid handle
- `ERR_NOT_OPEN` - Device not open

### 6.3 VFSRead

**SYSCALL:** `0x22 - VFSRead`

**DESCRIPTION:** Read from device.

**PARAMETERS:**
- **A (low byte):** Device handle
- **X:** Pointer to buffer (OSPointer[Byte])
- **Y:** Count (bytes to read)

**RETURNS:**
- **A:** Bytes read (0-65535)
- **Carry:** Set on error

**BEHAVIOR:**
- Validates device handle
- Reads from device
- Copies to buffer (with bounds checking)
- Returns bytes read

**ERRORS:**
- `ERR_INVALID_PARAMETER` - Invalid handle or buffer
- `ERR_CANNOT_READ` - Read error
- `ERR_ACCESS_DENIED` - No read permission

### 6.4 VFSWrite

**SYSCALL:** `0x23 - VFSWrite`

**DESCRIPTION:** Write to device.

**PARAMETERS:**
- **A (low byte):** Device handle
- **X:** Pointer to buffer (OSPointer[Byte])
- **Y:** Count (bytes to write)

**RETURNS:**
- **A:** Bytes written (0-65535)
- **Carry:** Set on error

**BEHAVIOR:**
- Validates device handle
- Reads from buffer (with bounds checking)
- Writes to device
- Returns bytes written

**ERRORS:**
- `ERR_INVALID_PARAMETER` - Invalid handle or buffer
- `ERR_CANNOT_WRITE` - Write error
- `ERR_ACCESS_DENIED` - No write permission

---

## 7. IPC Syscalls

### 7.1 MailboxCreate

**SYSCALL:** `0x40 - MailboxCreate`

**DESCRIPTION:** Create mailbox for IPC.

**PARAMETERS:**
- **X:** Target process ID
- **Y:** Flags (reserved, 0 for now)

**RETURNS:**
- **A:** Mailbox ID on success, 0 on error
- **Carry:** Set on error

**BEHAVIOR:**
- Allocates 64KB bank for mailbox
- Splits bank (32KB send, 32KB receive)
- Initializes locks and queues
- Returns mailbox ID

**ERRORS:**
- `ERR_NO_MEMORY` - No free banks
- `ERR_INVALID_PARAMETER` - Invalid PID

### 7.2 MailboxSend

**SYSCALL:** `0x42 - MailboxSend`

**DESCRIPTION:** Send message via mailbox.

**PARAMETERS:**
- **A (low byte):** Mailbox ID
- **C:** Channel ID (0-15)
- **X:** Pointer to message (OSPointer[Byte])
- **Y:** Message size (bytes)

**RETURNS:**
- **A:** 0 on success, error code on failure
- **Carry:** Set on error

**BEHAVIOR:**
- Validates mailbox and channel
- Acquires send lock
- Copies message to send queue
- Releases lock
- Wakes receiver (if blocked)

**ERRORS:**
- `ERR_INVALID_PARAMETER` - Invalid mailbox or channel
- `ERR_NO_SPACE` - Queue full
- `ERR_ACCESS_DENIED` - Not mailbox participant

### 7.3 MailboxReceive

**SYSCALL:** `0x43 - MailboxReceive`

**DESCRIPTION:** Receive message via mailbox.

**PARAMETERS:**
- **A (low byte):** Mailbox ID
- **C:** Channel ID (0-15)
- **X:** Pointer to buffer (OSPointer[Byte])
- **Y:** Buffer size (bytes)

**RETURNS:**
- **A:** Bytes received (0-65535)
- **Carry:** Set on error

**BEHAVIOR:**
- Validates mailbox and channel
- Acquires receive lock
- Waits for message (if queue empty)
- Copies message from queue
- Releases lock

**ERRORS:**
- `ERR_INVALID_PARAMETER` - Invalid mailbox or channel
- `ERR_ACCESS_DENIED` - Not mailbox participant

---

## 8. Error Codes

### 8.1 Standard Error Codes

**REQUIREMENT:** All syscalls **MUST** return standardized error codes.

**ERROR CODE CONSTANTS:**
```pascal
const
  ERR_SUCCESS            = 0;
  ERR_ERROR              = 1;
  ERR_NOT_IMPLEMENTED    = 2;
  ERR_NO_MORE_ENTRY      = 3;
  ERR_INVALID_PARAMETER  = 4;
  ERR_INVALID_SYSCALL    = 5;
  ERR_CANNOT_READ        = 6;
  ERR_CANNOT_WRITE       = 7;
  ERR_FILE_NOT_FOUND     = 8;
  ERR_PATH_NOT_FOUND     = 9;
  ERR_ACCESS_DENIED      = 10;
  ERR_DEVICE_BUSY        = 11;
  ERR_NO_SPACE           = 12;
  ERR_INVALID_DEVICE     = 13;
  ERR_ALREADY_OPEN       = 14;
  ERR_NOT_OPEN           = 15;
  ERR_NO_MEMORY          = 16;
  ERR_OUT_OF_BOUNDS       = 17;
  ERR_NOT_CHILD           = 18;
```

**ERROR PROPAGATION:**
- Error code in register A (non-zero = error)
- Carry flag set on error
- Zero flag may indicate specific conditions

---

## 9. SuperPascal Integration

### 9.1 Runtime Stubs

**REQUIREMENT:** SuperPascal runtime **MUST** provide syscall stubs.

**STUB FUNCTIONS:**
```pascal
// Process management
function ProcessSpawn(entryPoint: Pointer; banks: Byte): Word;
function ProcessExit(code: Byte);
procedure ProcessYield;
function ProcessGetPID: Word;
function ProcessWait(pid: Word): Byte;

// Memory management
function BankAlloc(count: Byte): OSPointer[Byte];
function BankFree(ptr: OSPointer[Byte]): Boolean;
function MemRead8(ptr: OSPointer[Byte]; index: Word): Byte;
procedure MemWrite8(ptr: OSPointer[Byte]; index: Word; value: Byte);

// VFS operations
function VFSOpen(path: OSPointer[Byte]; flags: Word): DeviceHandle;
function VFSClose(dev: DeviceHandle): Boolean;
function VFSRead(dev: DeviceHandle; buffer: OSPointer[Byte]; count: Word): Word;
function VFSWrite(dev: DeviceHandle; buffer: OSPointer[Byte]; count: Word): Word;
```

**IMPLEMENTATION:**
- Stubs set up registers
- Invoke COP instruction
- Return result from register A
- Handle errors (set error flag or raise exception)

### 9.2 Compiler Integration

**REQUIREMENT:** Compiler **MUST** generate syscall invocations.

**CODE GENERATION:**
- Function calls to syscall stubs
- Register setup for parameters
- COP instruction insertion
- Result extraction from registers
- Error handling code

---

## 10. Security and Validation

### 10.1 Parameter Validation

**REQUIREMENT:** Kernel **MUST** validate all syscall parameters.

**VALIDATION CHECKS:**
- Syscall number in valid range
- Parameter bounds checking
- OSPointer validation (ownership, bounds, rights)
- Device handle validation
- Process ID validation

### 10.2 MemoryGuard Integration

**REQUIREMENT:** All memory operations **MUST** go through MemoryGuard.

**CHECKS:**
- OSPointer ownership (process must own pointer)
- Bounds checking (index < Length)
- Rights checking (read/write permissions)
- Bank validation (bank exists and is valid)

---

## 11. Performance Considerations

### 11.1 Syscall Overhead

**CONSIDERATIONS:**
- Register save/restore
- Stack switching
- Parameter validation
- MemoryGuard checks
- Context switching (if yield occurs)

**OPTIMIZATION:**
- Minimize register saves
- Fast path for common operations
- Cache frequently accessed data
- Batch operations when possible

### 11.2 Interrupt Handling

**REQUIREMENT:** Syscalls **MUST** handle interrupts correctly.

**BEHAVIOR:**
- Disable interrupts during critical sections
- Re-enable interrupts after validation
- Handle nested interrupts (if supported)
- Preserve interrupt state

---

## 12. Compliance

### 12.1 Mandatory Requirements

**MUST:**
- ✅ Implement all defined syscalls
- ✅ Use COP instruction for invocation
- ✅ Follow register convention
- ✅ Return standardized error codes
- ✅ Validate all parameters
- ✅ Enforce MemoryGuard checks
- ✅ Maintain process isolation

### 12.2 Optional Requirements

**MAY:**
- Add additional syscalls (with new numbers)
- Optimize for specific use cases
- Add syscall tracing/debugging
- Support syscall hooks (for debugging)

---

## 13. Examples

### 13.1 Opening a File

```pascal
var
  path: OSPointer[Byte];
  handle: DeviceHandle;
  
begin
  path := BankAlloc(64);
  // Copy "A:test.txt" to path...
  
  handle := VFSOpen(path, O_RDONLY);
  if handle = INVALID_HANDLE then
    WriteLn('Failed to open file')
  else
    WriteLn('File opened: handle ', handle);
    
  VFSClose(handle);
  BankFree(path);
end;
```

### 13.2 Reading from File

```pascal
var
  handle: DeviceHandle;
  buffer: OSPointer[Byte];
  count: Word;
  
begin
  handle := VFSOpen(path, O_RDONLY);
  buffer := BankAlloc(1024);
  
  count := VFSRead(handle, buffer, 1024);
  WriteLn('Read ', count, ' bytes');
  
  VFSClose(handle);
  BankFree(buffer);
end;
```

### 13.3 Allocating Memory

```pascal
var
  ptr: OSPointer[Byte];
  
begin
  ptr := BankAlloc(1);  // Allocate 1 bank (64KB)
  if ptr.Length = 0 then
    WriteLn('Allocation failed')
  else
    WriteLn('Allocated bank: ', ptr.Bank);
    
  // Use memory...
  MemWrite8(ptr, 0, 42);
  WriteLn('Value: ', MemRead8(ptr, 0));
  
  BankFree(ptr);
end;
```

---

## 14. References

- **Zeal-8-bit-OS Syscalls:** Design inspiration
- **PascalOS VFS Specification:** VFS syscall details
- **PascalOS MemoryGuard:** Memory syscall details
- **PascalOS IPC Specification:** IPC syscall details
- **65C816 Instruction Set:** COP instruction details

---

**End of Specification**
