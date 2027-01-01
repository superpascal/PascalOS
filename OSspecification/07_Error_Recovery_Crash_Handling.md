# PascalOS Specification: Error Recovery and Crash Handling

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the error recovery and crash handling system for PascalOS. The system provides mechanisms for detecting crashes, saving crash information, recovering from errors, and handling system panics.

**Implementation Language:** All error recovery and crash handling code **MUST** be implemented in **SuperPascal**. Crash detection, crash context saving, crash dumps, recovery strategies, and panic handling **MUST** all be in SuperPascal. CPU context save/restore **MAY** use minimal assembly (if compiler cannot generate efficient code), but all recovery logic **MUST** be in SuperPascal.

**Key Concepts:**
- **Crash Detection:** Detect system and process crashes
- **Crash Dumps:** Save system state on crash
- **System Recovery:** Recover from errors when possible
- **Process Crash Handling:** Handle process crashes gracefully
- **Kernel Panic Handling:** Handle kernel panics
- **Watchdog Timer:** Detect hung systems
- **Safe Mode:** Boot in safe mode on repeated crashes

**Design Inspiration:** Based on modern OS crash handling and educational OS requirements.

---

## 2. Crash Types

### 2.1 Process Crashes

**PROCESS CRASH:**
- **Definition:** Process terminates abnormally
- **Causes:** Exception, assertion failure, memory violation
- **Impact:** Process terminated, system continues
- **Recovery:** Terminate process, free resources, continue

**PROCESS CRASH HANDLING:**
1. Detect crash (exception, assertion, etc.)
2. Save crash context
3. Log crash information
4. Terminate process
5. Free process resources
6. Notify parent process (if any)
7. Continue system operation

### 2.2 Kernel Panics

**KERNEL PANIC:**
- **Definition:** Unrecoverable kernel error
- **Causes:** Kernel bug, corruption, hardware failure
- **Impact:** System cannot continue
- **Recovery:** Halt system, wait for reset

**KERNEL PANIC HANDLING:**
1. Detect panic condition
2. Save panic context
3. Log panic information
4. Display panic message
5. Halt system
6. Wait for reset

### 2.3 System Hangs

**SYSTEM HANG:**
- **Definition:** System stops responding
- **Causes:** Deadlock, infinite loop, hardware failure
- **Impact:** System unresponsive
- **Recovery:** Watchdog reset (if available)

**HANG DETECTION:**
- Watchdog timer (if available)
- Heartbeat monitoring
- Timeout detection

---

## 3. Crash Detection

### 3.1 Exception-Based Detection

**REQUIREMENT:** System **MUST** detect crashes via exceptions.

**DETECTION:**
- CPU exceptions (illegal instruction, etc.)
- Memory violations (MemoryGuard)
- Assertion failures
- Stack overflow/underflow

**DETECTION PROCESS:**
1. Exception handler catches exception
2. Determine if fatal (process or kernel)
3. Trigger crash handling

### 3.2 Watchdog Detection

**REQUIREMENT:** System **MAY** use watchdog timer for hang detection.

**WATCHDOG TIMER:**
- Hardware timer (if available)
- Software timer (fallback)
- Reset system if not fed within timeout

**WATCHDOG OPERATION:**
1. Initialize watchdog timer
2. Kernel feeds watchdog periodically
3. If watchdog not fed, system reset
4. Reset clears hang condition

---

## 4. Crash Context

### 4.1 Context Structure

**REQUIREMENT:** System **MUST** save crash context.

**CRASH CONTEXT:**
```pascal
type
  CrashContext = record
    Type: CrashType;        // Process crash or kernel panic
    Timestamp: DWord;        // Time of crash
    ProcessID: Word;         // Process ID (if process crash)
    ExceptionType: ExceptionType;  // Exception type
    PC: DWord;              // Program counter
    PBR: Byte;              // Program bank register
    A: Word;                // Accumulator
    X: Word;                // Index X
    Y: Word;                // Index Y
    P: Byte;                // Status register
    SP: Word;               // Stack pointer
    ErrorCode: Word;        // Error code
    Message: string[128];   // Error message
    StackTrace: array[0..15] of DWord;  // Stack trace (if available)
  end;
```

### 4.2 Context Saving

**REQUIREMENT:** Context **MUST** be saved before crash handling.

**SAVING PROCESS:**
1. Save CPU registers
2. Save program counter
3. Save stack pointer
4. Save error information
5. Save stack trace (if possible)
6. Store in CrashContext structure

---

## 5. Crash Dumps

### 5.1 Dump Contents

**REQUIREMENT:** System **MAY** save crash dumps.

**DUMP CONTENTS:**
- Crash context
- Process state (if process crash)
- Memory state (relevant banks)
- System state
- Stack trace
- Log buffer (recent log entries)

### 5.2 Dump Storage

**REQUIREMENT:** Crash dumps **MUST** be stored persistently.

**STORAGE OPTIONS:**
- **Serial Output:** Send dump to serial port
- **SD Card File:** Save dump to file (`A:/System/crash.dmp`)
- **Memory:** Store in reserved memory (for post-mortem)

**DUMP FORMAT:**
- Text format (human-readable)
- Structured format (machine-readable)
- Include timestamp
- Include system version

---

## 6. Process Crash Handling

### 6.1 Crash Detection

**REQUIREMENT:** Process crashes **MUST** be detected.

**DETECTION:**
- Exception in process code
- Assertion failure
- Memory violation
- Stack overflow

**DETECTION PROCESS:**
1. Exception handler catches exception
2. Check if exception is in user process
3. If yes, trigger process crash handling

### 6.2 Crash Handling

**REQUIREMENT:** Process crashes **MUST** be handled gracefully.

**HANDLING PROCESS:**
1. **Save Context:** Save crash context
2. **Log Crash:** Log crash information
3. **Display Error:** Display error to user (if possible)
4. **Terminate Process:** Terminate crashed process
5. **Free Resources:** Free process memory and resources
6. **Notify Parent:** Notify parent process (if any)
7. **Continue System:** Continue system operation

**IMPLEMENTATION:**
```pascal
procedure HandleProcessCrash(
  pid: Word;
  exception: ExceptionType;
  context: ExceptionContext
);
begin
  // Save crash context
  SaveCrashContext(pid, context);
  
  // Log crash
  LogError('PROCESS', Format('Process %d crashed: %s', [pid, ExceptionTypeToString(exception)]));
  
  // Display error (if video available)
  DisplayProcessCrash(pid, exception);
  
  // Terminate process
  ProcessTerminate(pid, context.ErrorCode);
  
  // Free resources (done by ProcessTerminate)
  // Continue system operation
end;
```

### 6.3 Parent Notification

**REQUIREMENT:** Parent process **MUST** be notified of child crash.

**NOTIFICATION:**
- Set child exit code
- Wake parent if waiting
- Return exit code to parent

---

## 7. Kernel Panic Handling

### 7.1 Panic Detection

**REQUIREMENT:** Kernel panics **MUST** be detected.

**PANIC CONDITIONS:**
- Unrecoverable kernel error
- Kernel data corruption
- Critical resource exhaustion
- Hardware failure

**PANIC TRIGGERS:**
- Kernel assertion failure
- Critical memory allocation failure
- Interrupt handler failure
- Scheduler failure

### 7.2 Panic Handling

**REQUIREMENT:** Kernel panics **MUST** halt system.

**HANDLING PROCESS:**
1. **Save Context:** Save panic context
2. **Log Panic:** Log panic information
3. **Display Panic:** Display panic message
4. **Save Dump:** Save crash dump (if possible)
5. **Halt System:** Halt CPU
6. **Wait for Reset:** Infinite loop, wait for reset

**IMPLEMENTATION:**
```pascal
procedure KernelPanic(message: string);
var
  context: CrashContext;
begin
  // Disable interrupts
  DisableInterrupts;
  
  // Save panic context
  context := SavePanicContext(message);
  
  // Log panic
  LogFatal('KERNEL', 'Kernel panic: ' + message);
  
  // Display panic (if video available)
  DisplayKernelPanic(message, context);
  
  // Save dump (if filesystem available)
  SaveCrashDump(context);
  
  // Halt system
  HaltSystem;
  
  // Infinite loop (wait for reset)
  while True do
    ; // Halt
end;
```

---

## 8. System Recovery

### 8.1 Recovery Strategies

**REQUIREMENT:** System **MUST** recover from recoverable errors.

**RECOVERY STRATEGIES:**
- **Process Crash:** Terminate process, continue system
- **Driver Error:** Unload driver, continue without it
- **Service Error:** Restart service, continue
- **Memory Error:** Free corrupted memory, continue
- **Filesystem Error:** Remount filesystem, continue

### 8.2 Automatic Recovery

**REQUIREMENT:** System **MAY** attempt automatic recovery.

**AUTOMATIC RECOVERY:**
- Retry failed operation
- Use alternative code path
- Fall back to simpler operation
- Restart failed component

**RECOVERY LIMITS:**
- Maximum retry count
- Maximum recovery attempts
- Timeout for recovery
- Give up after limit reached

---

## 9. Watchdog Timer

### 9.1 Watchdog Operation

**REQUIREMENT:** System **MAY** use watchdog timer.

**WATCHDOG FUNCTION:**
- Monitor system health
- Reset system if hung
- Prevent infinite loops
- Detect deadlocks

**WATCHDOG IMPLEMENTATION:**
```pascal
procedure WatchdogInit(timeout_ms: Word);
begin
  // Initialize watchdog hardware (if available)
  // Set timeout
  // Start watchdog
end;

procedure WatchdogFeed;
begin
  // Feed watchdog (reset timer)
  // Called periodically by kernel
end;
```

### 9.2 Watchdog Integration

**REQUIREMENT:** Kernel **MUST** feed watchdog periodically.

**FEEDING:**
- Feed in main kernel loop
- Feed in scheduler
- Feed in interrupt handlers (if safe)
- Feed every 100-500ms

**TIMEOUT:**
- Default: 2-5 seconds
- Configurable via configuration
- Reset system if timeout exceeded

---

## 10. Safe Mode

### 10.1 Safe Mode Concept

**REQUIREMENT:** System **MAY** support safe mode.

**SAFE MODE:**
- Boot with minimal features
- Skip optional drivers
- Skip optional services
- Use default configuration
- Enable maximum logging

**TRIGGER CONDITIONS:**
- Repeated crashes on boot
- Configuration corruption
- Critical driver failure
- Manual trigger (boot option)

### 10.2 Safe Mode Boot

**REQUIREMENT:** Safe mode **MUST** boot successfully.

**SAFE MODE BOOT:**
1. Detect safe mode trigger
2. Set safe mode flag
3. Skip optional initialization
4. Use minimal configuration
5. Enable verbose logging
6. Boot to minimal shell

---

## 11. Error Reporting

### 11.1 Error Messages

**REQUIREMENT:** Crashes **MUST** provide error messages.

**ERROR MESSAGE FORMAT:**
```
CRASH: <Type>
Process: <PID> (if process crash)
Location: <Bank>:<Address>
Exception: <Exception Type>
Message: <Error Message>
```

**EXAMPLE:**
```
CRASH: Process Crash
Process: 5
Location: 0x01:0x4000
Exception: EXC_OUT_OF_BOUNDS
Message: Array index 100 exceeds length 50
```

### 11.2 Error Logging

**REQUIREMENT:** Crashes **MUST** be logged.

**LOG FORMAT:**
- Timestamp
- Crash type
- Process ID (if applicable)
- Exception type
- Location
- Error message
- Stack trace (if available)

---

## 12. Compliance

### 12.1 Mandatory Requirements

**MUST:**
- ✅ Detect process crashes
- ✅ Detect kernel panics
- ✅ Save crash context
- ✅ Handle process crashes gracefully
- ✅ Handle kernel panics (halt system)
- ✅ Log crash information
- ✅ Free resources on process crash

### 12.2 Optional Requirements

**MAY:**
- Support crash dumps
- Support watchdog timer
- Support safe mode
- Support automatic recovery
- Support crash reporting

---

## 13. Examples

### 13.1 Process Crash Example

```pascal
// Process accesses invalid memory
var
  ptr: OSPointer[Byte];
  
begin
  ptr := BankAlloc(1);
  BankFree(ptr);
  
  // Use after free (will crash)
  value := ptr[0];  // Exception: EXC_USE_AFTER_FREE
  // Process terminated, system continues
end;
```

### 13.2 Kernel Panic Example

```pascal
// Kernel detects corruption
if BankTable[0].State <> bsReserved then
begin
  KernelPanic('Bank table corruption: Bank 0 not reserved');
  // System halts, waits for reset
end;
```

### 13.3 Watchdog Example

```pascal
// Main kernel loop
while True do
begin
  // Feed watchdog
  WatchdogFeed;
  
  // Process ready queue
  ProcessReadyQueue;
  
  // Yield to scheduler
  ProcessYield;
end;
```

---

## 14. References

- **PascalOS Exception Handling:** Exception detection
- **PascalOS Process Management:** Process termination
- **PascalOS Logging:** Crash logging
- **PascalOS System Initialization:** Safe mode boot

---

**End of Specification**
