# PascalOS Specification: Interrupt Handling System

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the interrupt handling system for PascalOS on the 65C816 processor. The interrupt system provides mechanisms for handling hardware interrupts, software interrupts, and exceptions, enabling efficient I/O operations and system services.

**Implementation Language:** Interrupt entry/exit code and register save/restore **MUST** be in **65C816 assembly** (hardware requirement). Interrupt dispatcher logic, handler registration, and handler implementations **MUST** be in **SuperPascal**. Assembly code **MUST** call SuperPascal dispatcher functions. All interrupt handlers registered by drivers **MUST** be SuperPascal procedures.

**Key Concepts:**
- **Interrupt Vector Table:** Table of interrupt handler addresses
- **Interrupt Types:** IRQ, NMI, BRK, COP (syscall)
- **Handler Registration:** Drivers register interrupt handlers
- **Interrupt Priority:** Priority levels and handling order
- **Context Saving:** Register save/restore in handlers
- **Critical Sections:** Disable/enable interrupt mechanisms

**Design Inspiration:** Based on Zeal-8-bit-OS interrupt handling and 65C816 architecture.

---

## 2. Interrupt Types

### 2.1 Hardware Interrupts

**IRQ (Interrupt Request):**
- **Maskable:** Can be disabled via I flag
- **Sources:** Timer, keyboard, serial, video (VBLANK), etc.
- **Vector:** $FFFE/$FFFF (16-bit) or $00FFFE/$00FFFF (24-bit)
- **Priority:** Normal (can be interrupted by NMI)

**NMI (Non-Maskable Interrupt):**
- **Non-Maskable:** Cannot be disabled
- **Sources:** Critical hardware events, watchdog
- **Vector:** $FFFA/$FFFB (16-bit) or $00FFFA/$00FFFB (24-bit)
- **Priority:** Highest (cannot be interrupted)

### 2.2 Software Interrupts

**BRK (Break Instruction):**
- **Purpose:** Debugging, breakpoints
- **Vector:** $FFFE/$FFFF (shares with IRQ in emulation mode)
- **Usage:** Debugger breakpoints, assertions

**COP (Co-Processor Instruction):**
- **Purpose:** System calls
- **Vector:** $FFF4/$FFF5 (16-bit) or $00FFF4/$00FFF5 (24-bit)
- **Usage:** Syscall invocation (see Syscall Specification)

### 2.3 Exception Interrupts

**ABORT:**
- **Purpose:** Memory access violations (if supported)
- **Vector:** $FFF8/$FFF9 (16-bit) or $00FFF8/$00FFF9 (24-bit)
- **Usage:** MemoryGuard violations (if hardware support)

---

## 3. Interrupt Vector Table

### 3.1 Vector Table Structure

**REQUIREMENT:** Interrupt vectors **MUST** be stored in vector table.

**VECTOR TABLE LOCATION:**
- **Native Mode:** High memory (Bank 0xFF)
- **Vectors:** 24-bit addresses (3 bytes each)
- **Table Size:** 8 vectors × 3 bytes = 24 bytes

**VECTOR TABLE STRUCTURE:**
```pascal
type
  InterruptVector = record
    Address: DWord;  // 24-bit address (3 bytes, high byte = 0)
  end;
  
  InterruptVectorTable = record
    COP: InterruptVector;      // $FFF4/$FFF5 - System calls
    BRK: InterruptVector;      // $FFFE/$FFFF - Breakpoints
    ABORT: InterruptVector;     // $FFF8/$FFF9 - Abort (if supported)
    NMI: InterruptVector;       // $FFFA/$FFFB - Non-maskable
    RESET: InterruptVector;     // $FFFC/$FFFD - Reset
    IRQ: InterruptVector;       // $FFFE/$FFFF - Interrupt request
  end;
```

**VECTOR ADDRESSES:**
```
$00FFF4/$00FFF5 - COP (System calls)
$00FFF8/$00FFF9 - ABORT (Memory violations, if supported)
$00FFFA/$00FFFB - NMI (Non-maskable interrupt)
$00FFFC/$00FFFD - RESET (System reset)
$00FFFE/$00FFFF - IRQ/BRK (Interrupt request/Break)
```

### 3.2 Vector Table Initialization

**REQUIREMENT:** Vector table **MUST** be initialized at boot.

**INITIALIZATION:**
1. Set COP vector to syscall handler
2. Set BRK vector to breakpoint handler
3. Set NMI vector to NMI handler
4. Set IRQ vector to IRQ dispatcher
5. Set RESET vector to bootloader
6. Set ABORT vector (if supported)

---

## 4. Interrupt Handler Registration

### 4.1 Handler Structure

**REQUIREMENT:** Interrupt handlers **MUST** follow standard interface.

**HANDLER INTERFACE:**
```pascal
type
  InterruptHandler = procedure;
  
  InterruptSource = (
    INT_TIMER,      // Timer interrupt
    INT_KEYBOARD,   // Keyboard interrupt
    INT_SERIAL,     // Serial/UART interrupt
    INT_VIDEO,      // Video/VBLANK interrupt
    INT_STORAGE,    // Storage device interrupt
    INT_OTHER       // Other hardware interrupt
  );
  
  InterruptHandlerEntry = record
    Source: InterruptSource;
    Handler: InterruptHandler;
    Priority: Byte;  // 0-255, lower = higher priority
    Enabled: Boolean;
  end;
```

### 4.2 Handler Registration

**FUNCTION:** `InterruptRegister`

**DESCRIPTION:** Register interrupt handler.

**SIGNATURE:**
```pascal
function InterruptRegister(
  source: InterruptSource;
  handler: InterruptHandler;
  priority: Byte
): Boolean;
```

**BEHAVIOR:**
- Registers handler for interrupt source
- Sets priority (lower number = higher priority)
- Enables handler by default
- Returns True on success

**ERRORS:**
- Returns False if handler table full
- Returns False if invalid source

**FUNCTION:** `InterruptUnregister`

**DESCRIPTION:** Unregister interrupt handler.

**SIGNATURE:**
```pascal
function InterruptUnregister(source: InterruptSource): Boolean;
```

**BEHAVIOR:**
- Removes handler for interrupt source
- Returns True on success

### 4.3 Handler Table

**REQUIREMENT:** Kernel **MUST** maintain handler table.

**HANDLER TABLE:**
```pascal
const
  MAX_INTERRUPT_HANDLERS = 16;
  
var
  InterruptHandlerTable: array[0..MAX_INTERRUPT_HANDLERS-1] of InterruptHandlerEntry;
  InterruptHandlerCount: Byte;
```

**OPERATIONS:**
- **Registration:** Add handler to table
- **Unregistration:** Remove handler from table
- **Lookup:** Find handler by source
- **Dispatch:** Call handlers in priority order

---

## 5. Interrupt Dispatcher

### 5.1 IRQ Dispatcher

**REQUIREMENT:** IRQ dispatcher **MUST** route interrupts to handlers.

**DISPATCH ALGORITHM:**
1. Save CPU context (registers, flags)
2. Disable interrupts (prevent re-entrancy)
3. Identify interrupt source
4. Look up handlers for source
5. Call handlers in priority order
6. Clear interrupt flag in hardware
7. Restore CPU context
8. Re-enable interrupts
9. Return from interrupt (RTI)

**IMPLEMENTATION:**
```pascal
procedure IRQDispatcher;
var
  i: Byte;
  source: InterruptSource;
begin
  // Save context (done by CPU on interrupt)
  // Disable interrupts
  DisableInterrupts;
  
  // Identify source (read interrupt status register)
  source := IdentifyInterruptSource;
  
  // Call handlers in priority order
  for i := 0 to InterruptHandlerCount - 1 do
  begin
    if (InterruptHandlerTable[i].Source = source) and
       (InterruptHandlerTable[i].Enabled) then
    begin
      InterruptHandlerTable[i].Handler;
    end;
  end;
  
  // Clear interrupt flag
  ClearInterruptFlag;
  
  // Restore context
  // Re-enable interrupts
  EnableInterrupts;
  
  // RTI (done by CPU)
end;
```

### 5.2 NMI Handler

**REQUIREMENT:** NMI handler **MUST** handle non-maskable interrupts.

**NMI BEHAVIOR:**
- Cannot be disabled
- Highest priority
- Used for critical events
- Should be fast (minimal processing)

**NMI SOURCES:**
- Watchdog timer
- Critical hardware failures
- Power failure (if supported)

---

## 6. Interrupt Context Management

### 6.1 Context Saving

**REQUIREMENT:** Interrupt handlers **MUST** save CPU context.

**CPU CONTEXT:**
- **Registers:** A, X, Y (8-bit or 16-bit depending on mode)
- **Status Register:** P (flags)
- **Stack Pointer:** SP
- **Program Bank:** PBR (if in native mode)
- **Data Bank:** DBR (if in native mode)
- **Direct Page:** D (if in native mode)

**CONTEXT STRUCTURE:**
```pascal
type
  CPUContext = record
    A: Word;        // Accumulator (16-bit in native mode)
    X: Word;        // Index X (16-bit in native mode)
    Y: Word;        // Index Y (16-bit in native mode)
    P: Byte;        // Status register
    SP: Word;       // Stack pointer
    PBR: Byte;      // Program bank register
    DBR: Byte;      // Data bank register
    D: Word;        // Direct page register
  end;
```

**AUTOMATIC SAVING:**
- CPU automatically saves P, PBR, PC on interrupt
- Handler must save other registers if modified

### 6.2 Context Restoration

**REQUIREMENT:** Interrupt handlers **MUST** restore CPU context.

**RESTORATION:**
- Restore all modified registers
- CPU automatically restores P, PBR, PC on RTI
- Must restore in reverse order of saving

---

## 7. Interrupt Priority

### 7.1 Priority Levels

**REQUIREMENT:** Interrupts **MUST** have priority levels.

**PRIORITY LEVELS:**
- **0-63:** Critical (highest priority)
- **64-127:** High priority
- **128-191:** Normal priority
- **192-255:** Low priority (lowest)

**DEFAULT PRIORITIES:**
- **NMI:** 0 (highest, cannot be changed)
- **Timer:** 32
- **Keyboard:** 64
- **Serial:** 96
- **Video:** 128
- **Storage:** 160
- **Other:** 192

### 7.2 Priority Handling

**REQUIREMENT:** Handlers **MUST** be called in priority order.

**HANDLING ORDER:**
1. Sort handlers by priority (lower = higher)
2. Call handlers in sorted order
3. Higher priority handlers run first
4. Lower priority handlers can be interrupted

---

## 8. Interrupt Masking

### 8.1 Enable/Disable Interrupts

**FUNCTION:** `EnableInterrupts`

**DESCRIPTION:** Enable interrupts globally.

**SIGNATURE:**
```pascal
procedure EnableInterrupts;
```

**IMPLEMENTATION:**
```assembly
CLI  ; Clear interrupt disable flag
```

**FUNCTION:** `DisableInterrupts`

**DESCRIPTION:** Disable interrupts globally.

**SIGNATURE:**
```pascal
procedure DisableInterrupts;
```

**IMPLEMENTATION:**
```assembly
SEI  ; Set interrupt disable flag
```

### 8.2 Selective Masking

**REQUIREMENT:** System **MAY** support selective interrupt masking.

**SELECTIVE MASKING:**
- Mask specific interrupt sources
- Hardware interrupt controller (if available)
- Software interrupt mask register

**FUNCTION:** `MaskInterrupt`

**DESCRIPTION:** Mask specific interrupt source.

**SIGNATURE:**
```pascal
function MaskInterrupt(source: InterruptSource): Boolean;
```

**FUNCTION:** `UnmaskInterrupt`

**DESCRIPTION:** Unmask specific interrupt source.

**SIGNATURE:**
```pascal
function UnmaskInterrupt(source: InterruptSource): Boolean;
```

---

## 9. Critical Sections

### 9.1 Critical Section Definition

**REQUIREMENT:** Critical sections **MUST** disable interrupts.

**CRITICAL SECTIONS:**
- Code that must not be interrupted
- Shared data access
- Atomic operations
- Bank table updates

**PATTERN:**
```pascal
procedure CriticalOperation;
begin
  DisableInterrupts;
  try
    // Critical code here
    // ...
  finally
    EnableInterrupts;
  end;
end;
```

### 9.2 Nested Critical Sections

**REQUIREMENT:** System **MAY** support nested critical sections.

**NESTED SECTIONS:**
- Track nesting depth
- Only enable interrupts when depth = 0
- Prevents premature re-enabling

**IMPLEMENTATION:**
```pascal
var
  CriticalSectionDepth: Byte = 0;
  
procedure EnterCriticalSection;
begin
  DisableInterrupts;
  Inc(CriticalSectionDepth);
end;

procedure LeaveCriticalSection;
begin
  Dec(CriticalSectionDepth);
  if CriticalSectionDepth = 0 then
    EnableInterrupts;
end;
```

---

## 10. Interrupt-Driven I/O

### 10.1 Architecture

**REQUIREMENT:** I/O operations **MAY** use interrupt-driven mode.

**INTERRUPT-DRIVEN I/O:**
- Hardware generates interrupt on I/O event
- Handler processes I/O event
- More efficient than polling
- Reduces CPU usage

**EXAMPLES:**
- **Keyboard:** Interrupt on key press
- **Serial:** Interrupt on data received
- **Timer:** Interrupt on timer expiry
- **Video:** Interrupt on VBLANK

### 10.2 Buffer Management

**REQUIREMENT:** Interrupt handlers **MUST** use buffers for I/O.

**BUFFER PATTERN:**
- **Producer:** Interrupt handler adds data to buffer
- **Consumer:** User code reads data from buffer
- **Synchronization:** Locks or atomic operations
- **Overflow:** Handle buffer full condition

**EXAMPLE (Keyboard):**
```pascal
var
  KeyboardBuffer: array[0..255] of Byte;
  BufferHead: Byte = 0;
  BufferTail: Byte = 0;
  
procedure KeyboardInterruptHandler;
var
  key: Byte;
begin
  // Read key from hardware
  key := ReadKeyboardPort;
  
  // Add to buffer (with overflow check)
  if ((BufferHead + 1) mod 256) <> BufferTail then
  begin
    KeyboardBuffer[BufferHead] := key;
    BufferHead := (BufferHead + 1) mod 256;
  end;
  
  // Wake waiting process (if any)
  WakeKeyboardWaiter;
end;
```

---

## 11. Interrupt Performance

### 11.1 Handler Performance

**REQUIREMENT:** Interrupt handlers **MUST** be fast.

**PERFORMANCE GUIDELINES:**
- **Minimal Processing:** Do only essential work
- **Defer Work:** Queue work for later processing
- **No Blocking:** Don't wait for I/O in handler
- **No Syscalls:** Avoid syscalls in handler (if possible)

**TYPICAL HANDLER:**
1. Read hardware status
2. Clear interrupt flag
3. Add data to buffer
4. Wake waiting process
5. Return (RTI)

### 11.2 Interrupt Latency

**REQUIREMENT:** System **MUST** minimize interrupt latency.

**LATENCY SOURCES:**
- Interrupt disable time
- Handler execution time
- Context switch time
- Higher priority interrupts

**TARGET LATENCY:**
- **Critical interrupts:** < 100 microseconds
- **Normal interrupts:** < 1 millisecond
- **Low priority:** < 10 milliseconds

---

## 12. Error Handling

### 12.1 Handler Errors

**REQUIREMENT:** Interrupt handlers **MUST** handle errors gracefully.

**ERROR HANDLING:**
- Don't crash on handler errors
- Log errors (if logging available)
- Continue processing other handlers
- Report errors to kernel

**PATTERN:**
```pascal
procedure InterruptHandler;
begin
  try
    // Handler code
    // ...
  except
    // Log error
    LogError('Interrupt handler error');
    // Continue (don't crash)
  end;
end;
```

### 12.2 Missing Handlers

**REQUIREMENT:** System **MUST** handle missing handlers.

**BEHAVIOR:**
- If no handler registered, ignore interrupt
- Log warning (if logging available)
- Clear interrupt flag
- Continue execution

---

## 13. Compliance

### 13.1 Mandatory Requirements

**MUST:**
- ✅ Implement interrupt vector table
- ✅ Support IRQ and NMI interrupts
- ✅ Support handler registration
- ✅ Save/restore CPU context
- ✅ Handle interrupts in priority order
- ✅ Support interrupt enable/disable
- ✅ Support critical sections
- ✅ Handle errors gracefully

### 13.2 Optional Requirements

**MAY:**
- Support selective interrupt masking
- Support nested critical sections
- Support interrupt-driven I/O
- Support multiple handlers per source
- Support dynamic priority changes

---

## 14. Examples

### 14.1 Registering a Timer Interrupt Handler

```pascal
procedure TimerInterruptHandler;
begin
  // Update system clock
  UpdateSystemClock;
  
  // Wake sleeping processes
  CheckSleepingProcesses;
end;

begin
  // Register timer interrupt handler
  InterruptRegister(INT_TIMER, @TimerInterruptHandler, 32);
end;
```

### 14.2 Registering a Keyboard Interrupt Handler

```pascal
procedure KeyboardInterruptHandler;
var
  key: Byte;
begin
  // Read key from hardware
  key := ReadKeyboardPort;
  
  // Add to buffer
  if KeyboardBufferNotFull then
    AddToKeyboardBuffer(key);
    
  // Wake keyboard reader
  WakeKeyboardReader;
end;

begin
  // Register keyboard interrupt handler
  InterruptRegister(INT_KEYBOARD, @KeyboardInterruptHandler, 64);
end;
```

### 14.3 Critical Section Usage

```pascal
procedure UpdateBankTable(bank: Byte; state: BankState);
begin
  EnterCriticalSection;
  try
    // Update bank table (must be atomic)
    BankTable[bank].State := state;
    BankTable[bank].OwnerPID := CurrentProcessID;
  finally
    LeaveCriticalSection;
  end;
end;
```

---

## 15. References

- **65C816 Architecture:** Interrupt vectors and handling
- **Zeal-8-bit-OS Interrupt Handling:** Design patterns
- **PascalOS Syscall Specification:** COP interrupt usage
- **PascalOS Driver Model:** Interrupt handler registration

---

**End of Specification**
