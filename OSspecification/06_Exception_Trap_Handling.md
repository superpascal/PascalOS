# PascalOS Specification: Exception and Trap Handling

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the exception and trap handling system for PascalOS on the 65C816 processor. The exception system provides mechanisms for handling CPU exceptions, illegal instructions, arithmetic errors, and system traps, enabling robust error handling and system recovery.

**Implementation Language:** Exception entry/exit code and CPU context save/restore **MUST** be in **65C816 assembly** (hardware requirement). Exception processing logic, handler registration, and handler implementations **MUST** be in **SuperPascal**. Assembly code **MUST** call SuperPascal exception processing functions. All exception handlers **MUST** be SuperPascal procedures.

**Key Concepts:**
- **Exception Types:** Illegal instruction, divide by zero, stack overflow, etc.
- **Exception Vectors:** Vector table for exception handlers
- **Exception Context:** CPU state at time of exception
- **Exception Propagation:** How exceptions are handled
- **Recovery Mechanisms:** System recovery from exceptions
- **Crash Handling:** System crash detection and handling

**Design Inspiration:** Based on 65C816 exception handling and educational OS requirements.

---

## 2. Exception Types

### 2.1 CPU Exceptions

**ILLEGAL INSTRUCTION:**
- **Cause:** Invalid opcode executed
- **Detection:** CPU generates exception
- **Recovery:** Terminate process, log error
- **Frequency:** Rare (compiler prevents most)

**DIVIDE BY ZERO:**
- **Cause:** Division by zero
- **Detection:** CPU generates exception (if supported)
- **Recovery:** Terminate process, log error
- **Frequency:** Rare (runtime checks prevent most)

**STACK OVERFLOW:**
- **Cause:** Stack pointer exceeds stack bounds
- **Detection:** Software check or hardware (if supported)
- **Recovery:** Terminate process, log error
- **Frequency:** Rare (compiler/runtime checks)

**STACK UNDERFLOW:**
- **Cause:** Stack pointer below stack base
- **Detection:** Software check
- **Recovery:** Terminate process, log error
- **Frequency:** Rare

### 2.2 Memory Exceptions

**MEMORY ACCESS VIOLATION:**
- **Cause:** Access to invalid memory (via MemoryGuard)
- **Detection:** MemoryGuard runtime check
- **Recovery:** Terminate process, log error
- **Frequency:** Possible (programming errors)

**OUT OF BOUNDS:**
- **Cause:** Array index out of bounds
- **Detection:** Compiler/runtime bounds check
- **Recovery:** Raise exception, terminate process
- **Frequency:** Possible (programming errors)

**USE AFTER FREE:**
- **Cause:** Access to freed memory
- **Detection:** MemoryGuard validation
- **Recovery:** Terminate process, log error
- **Frequency:** Possible (programming errors)

### 2.3 System Exceptions

**SYSCALL ERROR:**
- **Cause:** Invalid syscall or syscall failure
- **Detection:** Syscall handler
- **Recovery:** Return error code to caller
- **Frequency:** Common (normal error handling)

**ASSERTION FAILURE:**
- **Cause:** Assertion condition false
- **Detection:** Assert macro/function
- **Recovery:** Terminate process, log error
- **Frequency:** Development/debugging

**KERNEL PANIC:**
- **Cause:** Unrecoverable kernel error
- **Detection:** Kernel code
- **Recovery:** System halt, display error
- **Frequency:** Very rare (kernel bugs)

---

## 3. Exception Vector Table

### 3.1 Exception Vectors

**REQUIREMENT:** Exceptions **MUST** use exception vectors.

**EXCEPTION VECTORS:**
- **ABORT:** $FFF8/$FFF9 (if hardware supported)
- **BRK:** $FFFE/$FFFF (breakpoint/assertion)
- **COP:** $FFF4/$FFF5 (syscall trap)

**VECTOR TABLE:**
```pascal
type
  ExceptionVector = record
    Address: DWord;  // 24-bit handler address
  end;
  
  ExceptionVectorTable = record
    ABORT: ExceptionVector;   // Memory violations (if supported)
    BRK: ExceptionVector;      // Breakpoints, assertions
    COP: ExceptionVector;      // System calls
  end;
```

### 3.2 Vector Initialization

**REQUIREMENT:** Exception vectors **MUST** be initialized at boot.

**INITIALIZATION:**
1. Set ABORT vector to abort handler (if supported)
2. Set BRK vector to breakpoint handler
3. Set COP vector to syscall handler
4. Store vectors in vector table

---

## 4. Exception Handler Registration

### 4.1 Handler Interface

**REQUIREMENT:** Exception handlers **MUST** follow standard interface.

**HANDLER INTERFACE:**
```pascal
type
  ExceptionType = (
    EXC_ILLEGAL_INSTRUCTION,
    EXC_DIVIDE_BY_ZERO,
    EXC_STACK_OVERFLOW,
    EXC_STACK_UNDERFLOW,
    EXC_MEMORY_VIOLATION,
    EXC_OUT_OF_BOUNDS,
    EXC_USE_AFTER_FREE,
    EXC_ASSERTION_FAILURE,
    EXC_KERNEL_PANIC
  );
  
  ExceptionContext = record
    Type: ExceptionType;
    PC: DWord;          // Program counter at exception
    PBR: Byte;          // Program bank register
    A: Word;            // Accumulator
    X: Word;            // Index X
    Y: Word;            // Index Y
    P: Byte;            // Status register
    SP: Word;           // Stack pointer
    DBR: Byte;          // Data bank register
    D: Word;            // Direct page register
    ErrorCode: Word;    // Additional error information
  end;
  
  ExceptionHandler = procedure(const context: ExceptionContext);
```

### 4.2 Handler Registration

**FUNCTION:** `ExceptionRegister`

**DESCRIPTION:** Register exception handler.

**SIGNATURE:**
```pascal
function ExceptionRegister(
  excType: ExceptionType;
  handler: ExceptionHandler
): Boolean;
```

**BEHAVIOR:**
- Registers handler for exception type
- Replaces previous handler (if any)
- Returns True on success

**FUNCTION:** `ExceptionUnregister`

**DESCRIPTION:** Unregister exception handler.

**SIGNATURE:**
```pascal
function ExceptionUnregister(excType: ExceptionType): Boolean;
```

**BEHAVIOR:**
- Removes handler for exception type
- Restores default handler
- Returns True on success

---

## 5. Exception Handling Flow

### 5.1 Exception Detection

**REQUIREMENT:** System **MUST** detect exceptions.

**DETECTION METHODS:**
- **Hardware:** CPU generates exception (illegal instruction, etc.)
- **Software:** Runtime checks (bounds, null pointer, etc.)
- **MemoryGuard:** Memory access validation
- **Assertions:** Assert macro checks

### 5.2 Exception Processing

**REQUIREMENT:** Exceptions **MUST** be processed consistently.

**PROCESSING FLOW:**
1. **Detect Exception:** Hardware or software detection
2. **Save Context:** Save CPU state to ExceptionContext
3. **Identify Type:** Determine exception type
4. **Lookup Handler:** Find registered handler
5. **Call Handler:** Invoke exception handler
6. **Handler Action:** Handler decides recovery or termination
7. **Cleanup:** Clean up resources
8. **Recovery/Termination:** Recover or terminate process

**IMPLEMENTATION:**
```pascal
procedure ProcessException(excType: ExceptionType; errorCode: Word);
var
  context: ExceptionContext;
  handler: ExceptionHandler;
begin
  // Save CPU context
  context := SaveCPUContext;
  context.Type := excType;
  context.ErrorCode := errorCode;
  
  // Lookup handler
  handler := GetExceptionHandler(excType);
  
  if handler <> nil then
  begin
    // Call handler
    handler(context);
  end
  else
  begin
    // Default handler
    DefaultExceptionHandler(context);
  end;
end;
```

---

## 6. Default Exception Handlers

### 6.1 Process Exception Handler

**REQUIREMENT:** Process exceptions **MUST** have default handler.

**DEFAULT BEHAVIOR:**
1. Log exception (if logging available)
2. Display error message (if video available)
3. Terminate process
4. Free process resources
5. Continue system operation

**IMPLEMENTATION:**
```pascal
procedure DefaultProcessExceptionHandler(const context: ExceptionContext);
begin
  // Log exception
  LogException(context);
  
  // Display error
  DisplayExceptionError(context);
  
  // Terminate process
  ProcessTerminate(CurrentProcessID, context.ErrorCode);
end;
```

### 6.2 Kernel Exception Handler

**REQUIREMENT:** Kernel exceptions **MUST** have default handler.

**DEFAULT BEHAVIOR:**
1. Log exception
2. Display kernel panic message
3. Halt system
4. Wait for reset

**IMPLEMENTATION:**
```pascal
procedure DefaultKernelExceptionHandler(const context: ExceptionContext);
begin
  // Log exception
  LogKernelException(context);
  
  // Display panic
  DisplayKernelPanic(context);
  
  // Halt system
  HaltSystem;
  
  // Infinite loop (wait for reset)
  while True do
    ; // Halt
end;
```

---

## 7. Exception Context

### 7.1 Context Structure

**REQUIREMENT:** Exception context **MUST** capture CPU state.

**CONTEXT FIELDS:**
- **Type:** Exception type
- **PC:** Program counter (where exception occurred)
- **PBR:** Program bank register
- **Registers:** A, X, Y, P, SP, DBR, D
- **ErrorCode:** Additional error information

**CONTEXT USAGE:**
- Debugging (show where exception occurred)
- Error reporting (detailed error messages)
- Recovery (restore state if recovering)
- Logging (record exception details)

### 7.2 Context Saving

**REQUIREMENT:** Context **MUST** be saved before handler execution.

**SAVING PROCESS:**
1. CPU automatically saves P, PBR, PC on interrupt/exception
2. Handler saves remaining registers
3. Store in ExceptionContext structure
4. Pass to exception handler

---

## 8. Exception Recovery

### 8.1 Recovery Strategies

**REQUIREMENT:** System **MUST** support exception recovery.

**RECOVERY STRATEGIES:**
- **Terminate Process:** Kill offending process
- **Return Error:** Return error code to caller
- **Retry Operation:** Retry failed operation
- **Fallback:** Use alternative code path
- **System Halt:** Halt system (kernel panic)

### 8.2 Process Termination

**REQUIREMENT:** Process exceptions **MUST** terminate process.

**TERMINATION PROCESS:**
1. Save exception context
2. Log exception
3. Free process resources
4. Remove from process table
5. Notify parent process (if any)
6. Continue system operation

### 8.3 Error Return

**REQUIREMENT:** Some exceptions **MAY** return error codes.

**ERROR RETURN:**
- Syscall errors return error codes
- Function errors return error codes
- No process termination
- Caller handles error

---

## 9. Crash Handling

### 9.1 Crash Detection

**REQUIREMENT:** System **MUST** detect crashes.

**CRASH TYPES:**
- **Process Crash:** Process exception
- **Kernel Panic:** Unrecoverable kernel error
- **System Hang:** System stops responding
- **Watchdog Timeout:** Watchdog timer expires

### 9.2 Crash Dumps

**REQUIREMENT:** System **MAY** save crash dumps.

**CRASH DUMP CONTENTS:**
- Exception context
- Process state
- Memory state (relevant banks)
- System state
- Stack traces (if available)

**DUMP STORAGE:**
- Serial output (if available)
- SD card file (if filesystem available)
- Memory (for post-mortem analysis)

### 9.3 System Recovery

**REQUIREMENT:** System **MUST** handle crashes gracefully.

**RECOVERY OPTIONS:**
- **Process Crash:** Terminate process, continue system
- **Kernel Panic:** Halt system, wait for reset
- **System Hang:** Watchdog reset (if available)
- **Repeated Crashes:** Boot in safe mode (if implemented)

---

## 10. Assertions

### 10.1 Assert Macro

**REQUIREMENT:** System **MUST** support assertions.

**ASSERT MACRO:**
```pascal
procedure Assert(condition: Boolean; message: string);
begin
  if not condition then
  begin
    RaiseException(EXC_ASSERTION_FAILURE, message);
  end;
end;
```

**USAGE:**
```pascal
Assert(ptr <> nil, 'Pointer is nil');
Assert(index < length, 'Index out of bounds');
```

### 10.2 Assertion Behavior

**REQUIREMENT:** Assertions **MUST** behave consistently.

**BEHAVIOR:**
- **Debug Build:** Assertions active, terminate on failure
- **Release Build:** Assertions disabled (optional)
- **Error Message:** Display assertion message
- **Termination:** Terminate process on failure

---

## 11. Error Reporting

### 11.1 Error Messages

**REQUIREMENT:** Exceptions **MUST** provide error messages.

**ERROR MESSAGE FORMAT:**
```
Exception: <Type>
Process: <PID>
Location: <Bank>:<Address>
Message: <Error message>
```

**EXAMPLE:**
```
Exception: EXC_OUT_OF_BOUNDS
Process: 5
Location: 0x01:0x4000
Message: Array index 100 exceeds length 50
```

### 11.2 Error Logging

**REQUIREMENT:** Exceptions **MUST** be logged (if logging available).

**LOG FORMAT:**
- Timestamp
- Exception type
- Process ID
- Location
- Error message
- Context (if available)

---

## 12. Compliance

### 12.1 Mandatory Requirements

**MUST:**
- ✅ Support exception detection
- ✅ Support exception handlers
- ✅ Save exception context
- ✅ Terminate process on exception
- ✅ Log exceptions (if logging available)
- ✅ Handle kernel panics
- ✅ Support assertions

### 12.2 Optional Requirements

**MAY:**
- Support exception recovery
- Support crash dumps
- Support system recovery
- Support safe mode
- Support watchdog timer

---

## 13. Examples

### 13.1 Handling Out of Bounds Exception

```pascal
procedure ArrayAccess(arr: OSPointer[Integer]; index: Word);
begin
  if index >= arr.Length then
  begin
    RaiseException(EXC_OUT_OF_BOUNDS, 'Array index out of bounds');
  end;
  
  // Safe access
  value := arr[index];
end;
```

### 13.2 Handling Memory Violation

```pascal
function MemRead(ptr: OSPointer[Byte]; index: Word): Byte;
begin
  // Validate OSPointer (MemoryGuard)
  if not ValidateOSPointer(ptr) then
  begin
    RaiseException(EXC_MEMORY_VIOLATION, 'Invalid OSPointer');
  end;
  
  // Check bounds
  if index >= ptr.Length then
  begin
    RaiseException(EXC_OUT_OF_BOUNDS, 'Index out of bounds');
  end;
  
  // Safe read
  Result := OS_MemRead8(ptr, index);
end;
```

### 13.3 Kernel Panic Handler

```pascal
procedure KernelPanic(message: string);
var
  context: ExceptionContext;
begin
  // Create context
  context := SaveCPUContext;
  context.Type := EXC_KERNEL_PANIC;
  context.ErrorCode := 0;
  
  // Log panic
  LogKernelPanic(message, context);
  
  // Display panic
  DisplayKernelPanic(message);
  
  // Halt system
  HaltSystem;
end;
```

---

## 14. References

- **65C816 Architecture:** Exception vectors and handling
- **PascalOS Interrupt Handling:** Related interrupt system
- **PascalOS MemoryGuard:** Memory violation detection
- **PascalOS Syscall Specification:** Syscall error handling

---

**End of Specification**
