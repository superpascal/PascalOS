# PascalOS Specification: Debugging and Diagnostics System

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the debugging and diagnostics system for PascalOS. The debugging system provides mechanisms for debugging processes, inspecting system state, setting breakpoints, and analyzing system behavior.

**Implementation Language:** All debugging and diagnostics code **MUST** be implemented in **SuperPascal**. Debugger interface, breakpoint management, register/memory inspection, process debugging, syscall tracing, and profiling **MUST** all be in SuperPascal. Breakpoint instruction replacement **MAY** use minimal assembly, but all debugging logic **MUST** be in SuperPascal.

**Key Concepts:**
- **Debugger Interface:** How debugger connects to system
- **Breakpoint Support:** Software breakpoints
- **Register Inspection:** Read/write CPU registers
- **Memory Inspection:** Read/write memory (with MemoryGuard)
- **Process Debugging:** Attach to process, step execution
- **System Call Tracing:** Trace syscall execution
- **Performance Profiling:** Measure execution time

**Design Inspiration:** Based on modern debugger interfaces and educational OS requirements.

---

## 2. Debugger Architecture

### 2.1 Debugger Connection

**REQUIREMENT:** Debugger **MUST** connect via standard interface.

**CONNECTION OPTIONS:**
- **Serial Port:** Primary connection method
- **Network:** Optional (if network available)
- **In-Process:** Debugger in same process (limited)

**DEBUGGER PROTOCOL:**
- Text-based protocol (human-readable)
- Command/response format
- Error codes for failures
- Timeout handling

### 2.2 Debugger Protocol

**REQUIREMENT:** Debugger **MUST** use standard protocol.

**PROTOCOL FORMAT:**
```
Command: <command> [arguments]\n
Response: <status> [data]\n
```

**COMMAND EXAMPLES:**
```
Command: break <address>
Response: OK

Command: continue
Response: OK

Command: step
Response: OK PC=0x010000

Command: registers
Response: OK A=0x1234 X=0x5678 Y=0x9ABC
```

---

## 3. Breakpoint Support

### 3.1 Software Breakpoints

**REQUIREMENT:** System **MUST** support software breakpoints.

**BREAKPOINT IMPLEMENTATION:**
- Replace instruction with BRK instruction
- Save original instruction
- On breakpoint hit, restore instruction
- Return control to debugger

**BREAKPOINT STRUCTURE:**
```pascal
type
  Breakpoint = record
    Address: DWord;        // Breakpoint address
    OriginalInstruction: Word;  // Original instruction (2 bytes)
    Enabled: Boolean;       // Is breakpoint enabled?
    HitCount: Word;        // Number of times hit
  end;
  
var
  BreakpointTable: array[0..MAX_BREAKPOINTS-1] of Breakpoint;
  BreakpointCount: Byte;
```

### 3.2 Breakpoint Operations

**FUNCTION:** `BreakpointSet`

**DESCRIPTION:** Set breakpoint at address.

**SIGNATURE:**
```pascal
function BreakpointSet(address: DWord): Boolean;
```

**BEHAVIOR:**
- Validate address (must be in code section)
- Save original instruction
- Replace with BRK instruction
- Add to breakpoint table
- Returns True on success

**FUNCTION:** `BreakpointClear`

**DESCRIPTION:** Clear breakpoint.

**SIGNATURE:**
```pascal
function BreakpointClear(address: DWord): Boolean;
```

**BEHAVIOR:**
- Find breakpoint in table
- Restore original instruction
- Remove from table
- Returns True on success

### 3.3 Breakpoint Handler

**REQUIREMENT:** Breakpoint handler **MUST** handle breakpoint hits.

**HANDLER BEHAVIOR:**
1. Detect BRK instruction
2. Find breakpoint in table
3. Restore original instruction
4. Save CPU context
5. Notify debugger
6. Wait for debugger command

---

## 4. Register Inspection

### 4.1 Register Read

**REQUIREMENT:** Debugger **MUST** read CPU registers.

**FUNCTION:** `Debugger_ReadRegisters`

**DESCRIPTION:** Read all CPU registers.

**SIGNATURE:**
```pascal
function Debugger_ReadRegisters(var context: CPUContext): Boolean;
```

**RETURNS:**
- CPU context with all registers
- True on success

### 4.2 Register Write

**REQUIREMENT:** Debugger **MUST** write CPU registers.

**FUNCTION:** `Debugger_WriteRegisters`

**DESCRIPTION:** Write CPU registers.

**SIGNATURE:**
```pascal
function Debugger_WriteRegisters(const context: CPUContext): Boolean;
```

**BEHAVIOR:**
- Update CPU registers
- Validate register values
- Returns True on success

**SAFETY:**
- Cannot write to reserved registers
- Cannot write invalid values
- Validates before writing

---

## 5. Memory Inspection

### 5.1 Memory Read

**REQUIREMENT:** Debugger **MUST** read memory (with MemoryGuard).

**FUNCTION:** `Debugger_ReadMemory`

**DESCRIPTION:** Read memory at address.

**SIGNATURE:**
```pascal
function Debugger_ReadMemory(
  address: DWord;
  buffer: OSPointer[Byte];
  count: Word
): Word;
```

**BEHAVIOR:**
- Read memory via MemoryGuard
- Validate address and bounds
- Copy to buffer
- Returns bytes read

**MEMORYGUARD INTEGRATION:**
- Uses OSPointer for safety
- Validates address ownership
- Checks bounds
- Returns error if invalid

### 5.2 Memory Write

**REQUIREMENT:** Debugger **MUST** write memory (with MemoryGuard).

**FUNCTION:** `Debugger_WriteMemory`

**DESCRIPTION:** Write memory at address.

**SIGNATURE:**
```pascal
function Debugger_WriteMemory(
  address: DWord;
  buffer: OSPointer[Byte];
  count: Word
): Word;
```

**BEHAVIOR:**
- Write memory via MemoryGuard
- Validate address and bounds
- Copy from buffer
- Returns bytes written

**SAFETY:**
- Only write to writable memory
- Validate ownership
- Check bounds

---

## 6. Process Debugging

### 6.1 Process Attachment

**REQUIREMENT:** Debugger **MUST** attach to processes.

**FUNCTION:** `Debugger_Attach`

**DESCRIPTION:** Attach debugger to process.

**SIGNATURE:**
```pascal
function Debugger_Attach(pid: Word): Boolean;
```

**BEHAVIOR:**
- Attach debugger to process
- Enable breakpoints for process
- Set process in debug mode
- Returns True on success

**DEBUG MODE:**
- Process stops on breakpoints
- Process stops on exceptions
- Debugger can inspect process state
- Debugger can control execution

### 6.2 Execution Control

**REQUIREMENT:** Debugger **MUST** control process execution.

**FUNCTIONS:**
```pascal
procedure Debugger_Continue(pid: Word);      // Continue execution
procedure Debugger_Step(pid: Word);         // Single step
procedure Debugger_Stop(pid: Word);          // Stop execution
procedure Debugger_Kill(pid: Word);          // Kill process
```

**EXECUTION CONTROL:**
- Continue: Resume normal execution
- Step: Execute one instruction, then stop
- Stop: Pause execution
- Kill: Terminate process

---

## 7. System Call Tracing

### 7.1 Trace Support

**REQUIREMENT:** System **MAY** support syscall tracing.

**TRACE FUNCTIONALITY:**
- Log all syscalls
- Log syscall parameters
- Log syscall return values
- Log syscall timing

**TRACE CONFIGURATION:**
```pascal
var
  TraceEnabled: Boolean = False;
  TraceProcessID: Word = 0;  // 0 = all processes
  TraceSyscalls: set of Byte;  // Which syscalls to trace
```

### 7.2 Trace Output

**REQUIREMENT:** Traces **MUST** be output to debugger.

**TRACE FORMAT:**
```
[TRACE] PID=5 SYSCALL=0x20 (VFSOpen) PARAMS=0x4000,0x0001 RET=0x03
[TRACE] PID=5 SYSCALL=0x22 (VFSRead) PARAMS=0x03,0x5000,0x0100 RET=0x0100
```

**TRACE INFORMATION:**
- Process ID
- Syscall number
- Syscall name
- Parameters
- Return value
- Execution time (if profiling enabled)

---

## 8. Performance Profiling

### 8.1 Profiling Support

**REQUIREMENT:** System **MAY** support performance profiling.

**PROFILING FUNCTIONALITY:**
- Measure function execution time
- Count function calls
- Measure syscall time
- Track resource usage

**PROFILING CONFIGURATION:**
```pascal
var
  ProfilingEnabled: Boolean = False;
  ProfilingProcessID: Word = 0;  // 0 = all processes
```

### 8.2 Profile Data

**REQUIREMENT:** Profile data **MUST** be accessible.

**PROFILE DATA:**
```pascal
type
  ProfileEntry = record
    FunctionName: string[32];
    CallCount: DWord;
    TotalTime: DWord;      // Microseconds
    MinTime: DWord;
    MaxTime: DWord;
    AvgTime: DWord;
  end;
  
var
  ProfileData: array[0..MAX_PROFILE_ENTRIES-1] of ProfileEntry;
```

### 8.3 Profile Output

**REQUIREMENT:** Profile data **MUST** be output to debugger.

**PROFILE FORMAT:**
```
[PROFILE] Function: VFSOpen
  Calls: 100
  Total: 5000 us
  Min: 10 us
  Max: 200 us
  Avg: 50 us
```

---

## 9. Diagnostic Tools

### 9.1 System Inspection

**REQUIREMENT:** Debugger **MUST** inspect system state.

**INSPECTION COMMANDS:**
- **Processes:** List all processes
- **Memory:** Show memory usage
- **Devices:** List open devices
- **Mailboxes:** List active mailboxes
- **Modules:** List loaded modules

### 9.2 Health Checks

**REQUIREMENT:** Debugger **MAY** perform health checks.

**HEALTH CHECKS:**
- Memory leak detection
- Resource leak detection
- Process state validation
- Data structure integrity

---

## 10. Debugger Integration

### 10.1 Kernel Integration

**REQUIREMENT:** Debugger **MUST** integrate with kernel.

**INTEGRATION:**
- Debugger runs in kernel context
- Debugger can access all system state
- Debugger can control all processes
- Debugger has special privileges

### 10.2 Process Integration

**REQUIREMENT:** Debugged processes **MUST** cooperate.

**COOPERATION:**
- Process stops on breakpoints
- Process stops on exceptions
- Process reports state to debugger
- Process accepts debugger commands

---

## 11. Compliance

### 11.1 Mandatory Requirements

**MUST:**
- ✅ Support debugger connection
- ✅ Support breakpoints
- ✅ Support register inspection
- ✅ Support memory inspection
- ✅ Support process debugging
- ✅ Support execution control

### 11.2 Optional Requirements

**MAY:**
- Support syscall tracing
- Support performance profiling
- Support health checks
- Support remote debugging
- Support source-level debugging

---

## 12. Examples

### 12.1 Setting a Breakpoint

```pascal
// Debugger sets breakpoint
if BreakpointSet($010400) then
  WriteLn('Breakpoint set at 0x010400')
else
  WriteLn('Failed to set breakpoint');
```

### 12.2 Inspecting Registers

```pascal
var
  context: CPUContext;
  
begin
  if Debugger_ReadRegisters(context) then
  begin
    WriteLn('A = $', IntToHex(context.A, 4));
    WriteLn('X = $', IntToHex(context.X, 4));
    WriteLn('Y = $', IntToHex(context.Y, 4));
    WriteLn('PC = $', IntToHex(context.PC, 6));
  end;
end;
```

### 12.3 Reading Memory

```pascal
var
  buffer: OSPointer[Byte];
  address: DWord;
  count: Word;
  
begin
  address := $010000;
  buffer := BankAlloc(256);
  count := Debugger_ReadMemory(address, buffer, 256);
  WriteLn('Read ', count, ' bytes from $', IntToHex(address, 6));
  BankFree(buffer);
end;
```

---

## 13. References

- **PascalOS Exception Handling:** Breakpoint exceptions
- **PascalOS MemoryGuard:** Memory inspection
- **PascalOS Process Management:** Process debugging
- **PascalOS Interrupt Handling:** Debugger interrupts

---

**End of Specification**
