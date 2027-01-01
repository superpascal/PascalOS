# PascalOS Specification: System Initialization Sequence

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the complete system initialization sequence for PascalOS. This extends the bootloader specification (05_Bootloader.md) with detailed initialization steps, dependencies, error handling, and timing requirements.

**Implementation Language:** System initialization **MUST** be implemented in **SuperPascal** (called from bootloader after hand-off). Initialization orchestrates subsystem initialization, all of which **MUST** be in SuperPascal. Only Phase 0 (CPU/Memory) initialization **MUST** be in assembly (handled by bootloader). All subsequent phases **MUST** be in SuperPascal.

**Key Concepts:**
- **Initialization Order:** Exact sequence of subsystem initialization
- **Dependencies:** What must be initialized before what
- **Error Handling:** What to do if initialization fails
- **Logging:** Log initialization progress
- **Timing:** How long initialization takes
- **Recovery:** Can system recover from partial initialization?

**Design Inspiration:** Based on Zeal-8-bit-OS boot sequence and modern OS initialization.

---

## 2. Initialization Phases

### 2.1 Phase Overview

**REQUIREMENT:** Initialization **MUST** proceed in phases.

**INITIALIZATION PHASES:**
1. **Phase 0: CPU and Memory** - Basic CPU and memory setup
2. **Phase 1: Core Kernel** - Kernel data structures
3. **Phase 2: Memory Management** - MemoryGuard and bank management
4. **Phase 3: Interrupt System** - Interrupt vectors and handlers
5. **Phase 4: Timer System** - Timer initialization
6. **Phase 5: VFS** - Virtual File System
7. **Phase 6: Drivers** - Device drivers
8. **Phase 7: Services** - System services
9. **Phase 8: Userland** - Load initial userland program

### 2.2 Phase Dependencies

**REQUIREMENT:** Phases **MUST** respect dependencies.

**DEPENDENCY GRAPH:**
```
Phase 0 (CPU/Memory)
  ↓
Phase 1 (Core Kernel)
  ↓
Phase 2 (Memory Management)
  ↓
Phase 3 (Interrupt System)
  ↓
Phase 4 (Timer System) ──┐
  ↓                      │
Phase 5 (VFS)            │
  ↓                      │
Phase 6 (Drivers) ───────┘
  ↓
Phase 7 (Services)
  ↓
Phase 8 (Userland)
```

---

## 3. Phase 0: CPU and Memory

### 3.1 CPU Initialization

**STEPS:**
1. **Mode Switch:** Emulation → Native mode (XCE instruction)
2. **Register Setup:** Initialize PBR, DBR, D registers
3. **Stack Setup:** Initialize stack pointer
4. **Flags Setup:** Clear/set CPU flags as needed

**REQUIREMENT:** This phase **MUST** be in assembly.

**ERROR HANDLING:**
- If mode switch fails, system cannot continue
- Halt system, wait for reset

### 3.2 Memory Initialization

**STEPS:**
1. **BSS Clearing:** Zero kernel BSS section
2. **Driver BSS Clearing:** Zero driver BSS section
3. **Stack Validation:** Validate stack pointer
4. **Memory Test:** Basic memory test (optional)

**ERROR HANDLING:**
- If BSS clearing fails, log warning, continue
- If memory test fails, log error, continue (may be unreliable)

---

## 4. Phase 1: Core Kernel

### 4.1 Kernel Data Structures

**STEPS:**
1. **Process Table:** Initialize process table
2. **Bank Table:** Initialize bank table
3. **Device Table:** Initialize device table (per-process)
4. **Module Directory:** Initialize module directory
5. **Syscall Table:** Initialize syscall dispatch table

**REQUIREMENT:** All tables **MUST** be initialized before use.

**ERROR HANDLING:**
- If table initialization fails, kernel panic
- System cannot continue without core structures

### 4.2 Kernel Services

**STEPS:**
1. **Scheduler:** Initialize scheduler
2. **Memory Manager:** Initialize memory manager
3. **Error Handler:** Initialize error handler
4. **Logging:** Initialize logging (minimal, console only)

**ERROR HANDLING:**
- If scheduler fails, kernel panic
- If memory manager fails, kernel panic
- If logging fails, continue (logging optional)

---

## 5. Phase 2: Memory Management

### 5.1 MemoryGuard Initialization

**STEPS:**
1. **Bank Table Setup:** Mark reserved banks (0x00, 0xFF)
2. **Free Bank List:** Populate free bank list
3. **OSPointer Table:** Initialize OSPointer table
4. **MemoryGuard Validation:** Initialize validation routines

**REQUIREMENT:** MemoryGuard **MUST** be initialized before any memory allocation.

**ERROR HANDLING:**
- If bank table setup fails, kernel panic
- If free bank list fails, kernel panic

### 5.2 Memory Allocation

**STEPS:**
1. **Test Allocation:** Allocate test bank
2. **Test Free:** Free test bank
3. **Validate:** Verify allocation works

**ERROR HANDLING:**
- If test allocation fails, kernel panic
- System cannot function without memory allocation

---

## 6. Phase 3: Interrupt System

### 6.1 Interrupt Vector Setup

**STEPS:**
1. **Vector Table:** Initialize interrupt vector table
2. **COP Vector:** Set COP vector to syscall handler
3. **BRK Vector:** Set BRK vector to breakpoint handler
4. **IRQ Vector:** Set IRQ vector to IRQ dispatcher
5. **NMI Vector:** Set NMI vector to NMI handler

**REQUIREMENT:** Vectors **MUST** be set before enabling interrupts.

**ERROR HANDLING:**
- If vector setup fails, kernel panic
- System needs interrupts for I/O

### 6.2 Interrupt Handler Registration

**STEPS:**
1. **Handler Table:** Initialize handler table
2. **Default Handlers:** Register default handlers
3. **Interrupt Enable:** Enable interrupts (CLI)

**ERROR HANDLING:**
- If handler registration fails, log warning, continue
- System can function with limited interrupt support

---

## 7. Phase 4: Timer System

### 7.1 Timer Initialization

**STEPS:**
1. **Timer Abstraction:** Initialize timer abstraction layer
2. **Timer Drivers:** Initialize timer drivers (if available)
3. **Software Timer:** Initialize software timer fallback
4. **Timer Availability:** Check timer availability

**REQUIREMENT:** Timer **MUST** be initialized before services that need timing.

**ERROR HANDLING:**
- If timer init fails, use software timer
- Log warning if no hardware timer available
- System can function with software timer

---

## 8. Phase 5: Virtual File System

### 8.1 VFS Initialization

**STEPS:**
1. **VFS Structure:** Initialize VFS data structures
2. **Device Table:** Initialize per-process device tables
3. **Current Directory:** Set default current directory
4. **Path Resolution:** Initialize path resolution

**REQUIREMENT:** VFS **MUST** be initialized before filesystem access.

**ERROR HANDLING:**
- If VFS init fails, kernel panic
- System needs VFS for file operations

### 8.2 Filesystem Initialization

**STEPS:**
1. **SD Card Detection:** Detect SD card (via RP2350)
2. **FAT32 Mount:** Mount system partition (A:)
3. **FAT32 Mount:** Mount user partition (B:)
4. **Romdisk Mount:** Mount romdisk (if available)

**ERROR HANDLING:**
- If SD card not found, log error, continue (limited functionality)
- If mount fails, log error, retry or continue
- System can function without filesystem (limited)

---

## 9. Phase 6: Device Drivers

### 9.1 Driver Loading

**STEPS:**
1. **Driver Directory:** Locate driver directory (`A:/System/Drivers/`)
2. **Load Drivers:** Load all driver modules
3. **Driver Registration:** Register drivers with kernel
4. **Driver Initialization:** Call driver init functions

**DRIVER LOADING ORDER:**
1. Video driver (needed for output)
2. Keyboard driver (needed for input)
3. Serial driver (optional)
4. Storage drivers (if needed)
5. Other drivers

**ERROR HANDLING:**
- If driver load fails, log error, skip driver
- If critical driver fails (video), kernel panic
- If optional driver fails, continue without it

### 9.2 Default Devices

**STEPS:**
1. **STDOUT Setup:** Set default stdout (video or serial)
2. **STDIN Setup:** Set default stdin (keyboard)
3. **Device Validation:** Verify devices work

**ERROR HANDLING:**
- If stdout setup fails, use serial (if available)
- If stdin setup fails, log error, continue (limited)
- System can function with limited I/O

---

## 10. Phase 7: System Services

### 10.1 Service Loading

**STEPS:**
1. **Service Directory:** Locate service directory (`A:/System/Services/`)
2. **Load Services:** Load service modules
3. **Service Registration:** Register services
4. **Service Initialization:** Initialize services

**SERVICE LOADING ORDER:**
1. File system service
2. Scheduler service
3. Memory service
4. Other services

**ERROR HANDLING:**
- If service load fails, log error, skip service
- If critical service fails, kernel panic
- If optional service fails, continue without it

---

## 11. Phase 8: Userland

### 11.1 Initial Program Loading

**STEPS:**
1. **Locate Init:** Find init program (`A:/System/Userland/SHELL.MOD`)
2. **Load Module:** Load init module
3. **Resolve Dependencies:** Resolve module dependencies
4. **Initialize Module:** Call module init function
5. **Jump to Entry:** Jump to program entry point

**REQUIREMENT:** Init program **MUST** be loaded before system is ready.

**ERROR HANDLING:**
- If init not found, log error, loop forever
- If load fails, log error, loop forever
- System cannot continue without init program

---

## 12. Initialization Logging

### 12.1 Logging During Init

**REQUIREMENT:** Initialization **MUST** log progress.

**LOG POINTS:**
- Start of each phase
- Completion of each phase
- Errors during initialization
- Warnings during initialization
- Final "System ready" message

**LOG FORMAT:**
```
[INIT] Phase 0: CPU and Memory initialization...
[INIT] Phase 0: Complete
[INIT] Phase 1: Core Kernel initialization...
[INIT] Phase 1: Complete
...
[INIT] System ready. Loading SHELL.MOD...
```

### 12.2 Error Logging

**REQUIREMENT:** Initialization errors **MUST** be logged.

**ERROR LOGGING:**
- Log error message
- Log phase where error occurred
- Log error code
- Continue or halt based on error severity

---

## 13. Initialization Timing

### 13.1 Timing Requirements

**REQUIREMENT:** Initialization **MUST** complete in reasonable time.

**TARGET TIMES:**
- **Phase 0-2:** < 100ms (CPU, memory, core kernel)
- **Phase 3-4:** < 50ms (interrupts, timer)
- **Phase 5:** < 200ms (VFS, filesystem)
- **Phase 6:** < 500ms (drivers)
- **Phase 7:** < 300ms (services)
- **Phase 8:** < 200ms (userland)
- **Total:** < 1.5 seconds

**ACTUAL TIMES:**
- Depends on hardware speed
- Depends on SD card speed
- Depends on module sizes

### 13.2 Timing Measurement

**REQUIREMENT:** System **MAY** measure initialization time.

**MEASUREMENT:**
- Record start time (boot)
- Record phase completion times
- Log total initialization time
- Display on console (if video available)

---

## 14. Error Recovery

### 14.1 Recoverable Errors

**REQUIREMENT:** System **MUST** recover from recoverable errors.

**RECOVERABLE ERRORS:**
- Optional driver load failure
- Optional service load failure
- Non-critical filesystem errors
- Timer unavailability (use software timer)

**RECOVERY:**
- Log error
- Skip failed component
- Continue initialization
- System operates with reduced functionality

### 14.2 Fatal Errors

**REQUIREMENT:** System **MUST** handle fatal errors.

**FATAL ERRORS:**
- CPU initialization failure
- Memory initialization failure
- Core kernel initialization failure
- Critical driver failure (video)
- Init program load failure

**HANDLING:**
- Log fatal error
- Display error message (if possible)
- Halt system
- Wait for reset

---

## 15. Initialization State

### 15.1 State Tracking

**REQUIREMENT:** System **MUST** track initialization state.

**INITIALIZATION STATE:**
```pascal
type
  InitState = (
    INIT_NOT_STARTED,
    INIT_PHASE_0,
    INIT_PHASE_1,
    INIT_PHASE_2,
    INIT_PHASE_3,
    INIT_PHASE_4,
    INIT_PHASE_5,
    INIT_PHASE_6,
    INIT_PHASE_7,
    INIT_PHASE_8,
    INIT_COMPLETE,
    INIT_FAILED
  );
  
var
  SystemInitState: InitState = INIT_NOT_STARTED;
```

### 15.2 State Queries

**FUNCTION:** `GetInitState`

**DESCRIPTION:** Get current initialization state.

**SIGNATURE:**
```pascal
function GetInitState: InitState;
```

**USAGE:**
- Debugging: Check initialization progress
- Services: Wait for initialization complete
- Error handling: Determine what's initialized

---

## 16. Compliance

### 16.1 Mandatory Requirements

**MUST:**
- ✅ Initialize in correct order
- ✅ Respect phase dependencies
- ✅ Handle errors gracefully
- ✅ Log initialization progress
- ✅ Track initialization state
- ✅ Complete initialization before userland

### 16.2 Optional Requirements

**MAY:**
- Measure initialization time
- Support partial initialization
- Support initialization retry
- Support safe mode initialization

---

## 17. Examples

### 17.1 Complete Initialization Sequence

```
[INIT] Phase 0: CPU and Memory initialization...
[INIT] CPU: Emulation → Native mode
[INIT] Memory: BSS cleared
[INIT] Phase 0: Complete (50ms)

[INIT] Phase 1: Core Kernel initialization...
[INIT] Process table: Initialized
[INIT] Bank table: Initialized
[INIT] Phase 1: Complete (20ms)

[INIT] Phase 2: Memory Management initialization...
[INIT] MemoryGuard: Initialized
[INIT] Phase 2: Complete (10ms)

[INIT] Phase 3: Interrupt System initialization...
[INIT] Interrupt vectors: Set
[INIT] Phase 3: Complete (5ms)

[INIT] Phase 4: Timer System initialization...
[INIT] Timer: Hardware timer available
[INIT] Phase 4: Complete (5ms)

[INIT] Phase 5: VFS initialization...
[INIT] VFS: Initialized
[INIT] SD Card: Detected
[INIT] FAT32: Mounted (A:)
[INIT] FAT32: Mounted (B:)
[INIT] Phase 5: Complete (200ms)

[INIT] Phase 6: Device Drivers initialization...
[INIT] Driver: VIDEO.MOD loaded
[INIT] Driver: KEYBOARD.MOD loaded
[INIT] Driver: SERIAL.MOD loaded
[INIT] Phase 6: Complete (400ms)

[INIT] Phase 7: System Services initialization...
[INIT] Service: FILESYS.MOD loaded
[INIT] Service: SCHEDULER.MOD loaded
[INIT] Phase 7: Complete (200ms)

[INIT] Phase 8: Userland initialization...
[INIT] Loading: SHELL.MOD
[INIT] Module: Loaded and initialized
[INIT] Phase 8: Complete (150ms)

[INIT] System ready. Total initialization time: 1040ms
```

---

## 18. References

- **PascalOS Bootloader:** Boot sequence
- **PascalOS MemoryGuard:** Memory initialization
- **PascalOS Interrupt Handling:** Interrupt initialization
- **PascalOS VFS:** VFS initialization
- **PascalOS Driver Model:** Driver initialization
- **Zeal-8-bit-OS Boot:** Design patterns

---

**End of Specification**
