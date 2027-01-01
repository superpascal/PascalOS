# PascalOS Operating System Specification

**Version:** 1.0  
**Date:** December 2024

---

## Overview

This directory contains the formal specifications for PascalOS, an educational operating system for the WDC 65C816 processor. These specifications define the requirements, behavior, and interfaces that implementations **MUST** follow.

---

## Implementation Language Requirements

**CRITICAL:** All PascalOS implementations **MUST** follow these language requirements:

### Primary Language: SuperPascal

- **All kernel code, drivers, services, and userland programs MUST be implemented in SuperPascal**
- SuperPascal is the primary and preferred implementation language
- All high-level logic, data structures, and algorithms must be in SuperPascal
- SuperPascal provides type safety, memory safety (via OSPointer), and structured programming

### Assembly Language: Mandatory and Performance Optimization

Assembly language (6502 or 65C816) **MUST** be used in two cases:

**1. Mandatory Hardware Requirements:**
- **Bootloader:** CPU initialization, mode switching (emulation → native), reset vector handling
- **Interrupt Handlers:** Interrupt entry/exit code, register save/restore, interrupt vector setup
- **Exception Handlers:** Exception entry/exit code, CPU context save/restore
- **HAL Low-Level Operations:** Direct CPU register access, mode switching, interrupt enable/disable
- **Context Switching:** CPU register save/restore during process context switches (if compiler cannot generate efficient code)

**2. Performance Optimization (Justified by Measurement):**
- **OSPointer Operations:** ⭐ **MANDATORY** - Called on every memory access. At 14 MHz, SuperPascal implementation (20-40 cycles = 1.4-2.9 μs) is 2-3x too slow. Assembly optimization (10-27 cycles = 0.7-1.9 μs) is **required** for acceptable performance. Without it, moderate memory usage (500K accesses/sec) consumes 100% CPU time, making system unusable.
- **Performance-Critical Paths:** Code that must meet strict timing requirements (< 100 microseconds for interrupts, < 50 microseconds for context switches)
- **Hot Paths:** Frequently executed code (thousands of times per second)
- **Critical Loops:** Tight loops in performance-sensitive code
- **Large Block Operations:** Memory operations >1KB that benefit from assembly

**Assembly Requirements:**
- Assembly code **MUST** be minimal and well-documented
- Assembly **MUST** interface cleanly with SuperPascal code
- Assembly **MUST** follow SuperPascal calling conventions
- Assembly **MUST** be 65C816 native mode (not 6502 emulation mode) after boot
- Assembly optimizations **MUST** be justified by performance measurements
- **See 24_Performance_Optimization.md for detailed performance guidelines**

### Language Restrictions

- **NO C/C++ code** - PascalOS is SuperPascal-only
- **NO Rust code** - SuperPascal is the systems language
- **NO other high-level languages** - SuperPascal is the exclusive high-level language
- **Assembly only where hardware mandates it** - All other code in SuperPascal

### Compiler Integration

- SuperPascal compiler **MUST** generate 65C816 native code
- SuperPascal compiler **MUST** support inline assembly for critical sections
- SuperPascal compiler **MUST** handle calling conventions for assembly interop
- SuperPascal runtime **MUST** provide syscall stubs and runtime support

---

## Specification Documents

*(Specifications are numbered in implementation order - see IMPLEMENTATION_ORDER.md)*

### 01_Hardware_Abstraction_Layer.md

**Hardware Abstraction Layer (HAL) Specification**

Defines the Hardware Abstraction Layer for PascalOS:
- HAL architecture (kernel → HAL interface → platform implementation → hardware)
- HAL components (CPU HAL, Memory HAL, Interrupt HAL, Timer HAL, I/O HAL, Device HAL)
- CPU HAL (mode operations, register operations, stack operations, flag operations)
- Memory HAL (bank operations, memory access, memory test, memory zeroing)
- Interrupt HAL (vector operations, interrupt control, interrupt status, interrupt masking)
- Timer HAL (timer configuration, timer control, timer value, timer interrupt)
- I/O HAL (port read/write, port direction, pull-up/pull-down)
- Device HAL (device detection, device configuration, device status)
- Platform detection (platform identification, feature detection)
- HAL initialization sequence
- HAL interface (standard interface, platform implementation)
- Portability (kernel portability rules, platform porting process)

**Status:** Complete

---

### 02_Bank_Sizing.md

**Bank Sizing Specification**

Defines the memory bank sizing requirements for PascalOS:
- Bank size: 64KB (architecturally fixed)
- Total banks: 256 (0x00 to 0xFF)
- Reserved banks: Kernel (0x00), ROM (0xFF)
- Available banks: 254 (conservative: 224 after OS subprocesses)
- Bank table structure and allocation rules

**Status:** Complete

---

### 03_Pointer_Specifications.md

**Pointer Specifications**

Defines the pointer model for PascalOS based on SuperPascal:
- Two-tier pointer system (raw pointers vs OSPointer)
- Execution modes (BAREMETAL vs USER)
- OSPointer type system and access methods
- Memory management API (BankAlloc, BankFree)
- Compiler and runtime enforcement
- Bounds checking and capability validation

**Status:** Complete

---

### 04_Configuration_System.md

**Configuration System Specification**

Defines the build-time configuration system for PascalOS:
- Configuration sources (defaults, file, CMake, environment)
- Configuration file format (key-value pairs)
- Configuration categories (process, memory, VFS, IPC, drivers, features, target)
- Configuration processing and validation
- Generated SuperPascal configuration header
- CMake integration
- Configuration usage in code
- Conditional compilation
- Dependency checking
- Build integration

**Status:** Complete

---

### 05_Bootloader.md

**Bootloader Specification**

Defines the bootloader requirements for PascalOS:
- CPU initialization and mode switching (emulation to native)
- Kernel loading from SD card
- Basic memory bank setup (MemoryGuard initialization)
- Hand-off to SuperPascal kernel
- Error handling and recovery
- Bootloader storage and update mechanism

**Note:** PascalOS does NOT have a hardware MMU. Process isolation is provided by MemoryGuard (software-based).

**Status:** Complete

---

### 06_Exception_Trap_Handling.md

**Exception and Trap Handling Specification**

Defines the exception and trap handling system for PascalOS:
- Exception types (illegal instruction, divide by zero, stack overflow, memory violations, etc.)
- Exception vector table structure
- Exception handler registration
- Exception context structure (CPU state)
- Exception handling flow (detection, processing, recovery)
- Default exception handlers (process, kernel)
- Exception recovery strategies (terminate, return error, retry)
- Process termination on exception
- Kernel panic handling (halt system)
- Assertion support (assert macro)
- Error reporting and logging
- Crash context saving

**Status:** Complete

---

### 07_Error_Recovery_Crash_Handling.md

**Error Recovery and Crash Handling Specification**

Defines error recovery and crash handling for PascalOS:
- Crash types (process crashes, kernel panics, system hangs)
- Crash detection (exception-based, watchdog-based)
- Crash context structure (CPU state, error information, stack trace)
- Crash dumps (contents, storage: serial, SD card, memory)
- Process crash handling (detection, termination, resource cleanup, parent notification)
- Kernel panic handling (detection, halt system, wait for reset)
- System recovery strategies (process crash, driver error, service error, automatic recovery)
- Watchdog timer (operation, integration, timeout)
- Safe mode (concept, trigger conditions, safe mode boot)
- Error reporting (error messages, error logging)
- Recovery limits and timeouts

**Status:** Complete

---

### 08_Interrupt_Handling_System.md

**Interrupt Handling System Specification**

Defines the interrupt handling system for PascalOS:
- Interrupt types (IRQ, NMI, BRK, COP)
- Interrupt vector table structure and initialization
- Interrupt handler registration and lookup
- Interrupt dispatcher (IRQ, NMI handlers)
- Interrupt context management (save/restore)
- Interrupt priority system (0-255 levels)
- Interrupt masking (enable/disable, selective)
- Critical sections (nested support)
- Interrupt-driven I/O architecture
- Buffer management for interrupt handlers
- Interrupt performance (latency, handler speed)
- Error handling in interrupt handlers

**Status:** Complete

---

### 09_System_Initialization_Sequence.md

**System Initialization Sequence Specification (Detailed)**

Detailed specification for complete system initialization:
- Initialization phases (8 phases: CPU/Memory, Core Kernel, Memory Management, Interrupts, Timer, VFS, Drivers, Services, Userland)
- Phase dependencies and dependency graph
- Phase 0: CPU and Memory (mode switch, BSS clearing)
- Phase 1: Core Kernel (process table, bank table, device table, module directory, syscall table)
- Phase 2: Memory Management (MemoryGuard, bank table setup, free bank list)
- Phase 3: Interrupt System (vector setup, handler registration)
- Phase 4: Timer System (timer abstraction, drivers, software fallback)
- Phase 5: VFS (VFS structure, filesystem mounting)
- Phase 6: Device Drivers (driver loading, registration, default devices)
- Phase 7: System Services (service loading, registration)
- Phase 8: Userland (init program loading)
- Initialization logging (progress, errors, warnings)
- Initialization timing (target times, measurement)
- Error recovery (recoverable vs fatal errors)
- Initialization state tracking

**Status:** Complete

---

### 10_Module_Loading_Linking.md

**Module Loading and Linking Specification (Detailed)**

Detailed specification for module loading and linking:
- Module loading algorithm (locate, validate, allocate, load, relocate, resolve, initialize)
- Module location and search order
- Memory allocation for modules (bank allocation)
- Module relocation algorithm (relocation table, address adjustment)
- Symbol resolution (import/export tables, symbol lookup)
- Dependency resolution (dependency table, recursive loading, version checking)
- Module caching (cache strategy, cache management, LRU replacement)
- Module initialization (init function, initialization process)
- Module directory (structure, operations: add, lookup, remove, list)
- Error handling (loading errors, recovery, cleanup)
- Performance considerations (caching, lazy loading, batch loading)

**Status:** Complete

---

### 11_Concurrency_Design.md

**Concurrency Design Specification**

Defines the concurrency model for PascalOS:
- Cooperative scheduling (no preemption)
- SuperPascal parallel and forall statements
- Synchronous channel communication
- Process management and context switching
- Disjointness checking (compile-time and runtime)
- Deadlock detection

**Status:** Complete

---

### 12_Syscall_Specification.md

**System Call Interface Specification**

Defines the syscall interface for PascalOS:
- Software interrupt mechanism (COP instruction)
- Register convention (65C816-specific)
- Syscall table (27+ syscalls organized by category)
- Process management syscalls (spawn, exit, yield, wait)
- Memory management syscalls (BankAlloc, BankFree, MemRead/Write)
- VFS syscalls (open, close, read, write, seek, stat)
- IPC syscalls (mailbox create, send, receive)
- Time syscalls (get, set, sleep)
- System information syscalls
- Error code standardization
- SuperPascal runtime integration
- Security and validation (MemoryGuard)
- Performance considerations

**Status:** Complete

---

### 13_Timer_System.md

**Timer System Specification**

Defines the timer and time management system for PascalOS:
- Timer architecture (driver-based abstraction)
- Timer functions (sleep, get time, set time)
- Time structure (milliseconds, 16-bit)
- Date structure (BCD format, year/month/day/time)
- Timer drivers (hardware and software)
- Timer sources (RTC, VBLANK, system timer, software fallback)
- Timer availability checking
- Timer integration (scheduler, drivers)
- Time calculations (conversion, validation)
- Performance considerations (accuracy, overhead)
- Boot-time warnings for unavailable timers

**Status:** Complete

---

### 14_System_Logging_Monitoring.md

**System Logging and Monitoring Specification**

Defines the logging and monitoring system for PascalOS:
- Log levels (DEBUG, INFO, WARNING, ERROR, FATAL)
- Log format (structured with timestamps)
- Log destinations (console, file, serial, null)
- Logging API (LogDebug, LogInfo, LogWarning, LogError, LogFatal, LogFormat)
- Log level filtering and component filtering
- Log file management (location, rotation)
- System metrics (uptime, process count, memory usage, CPU usage)
- Resource tracking (banks, devices, mailboxes)
- Health monitoring (health checks, alerts)
- Performance monitoring (syscall count, timing, I/O operations)
- Logging initialization and performance optimization

**Status:** Complete

---

### 15_Filesystem_SDCard.md

**Filesystem on SD Card Specification**

Defines the filesystem requirements for PascalOS:
- FAT32 filesystem format
- RP2350 co-processor interface
- Command protocol for file operations
- High-level file system API
- Partition strategy (System + User)
- Module storage as files

**Status:** Complete

---

### 16_VFS_Specification.md

**Virtual File System (VFS) Specification**

Defines the unified VFS interface for PascalOS:
- Unified interface for files, directories, and drivers
- Device table management (per-process)
- Standard I/O (stdin/stdout)
- Path resolution (files vs drivers)
- File system integration (FAT32, Romdisk)
- Driver integration (keyboard, video, serial, printer)
- Open flags and seek operations
- Stat structure for metadata
- Error handling and codes
- MemoryGuard integration (OSPointer-based)
- Process isolation

**Status:** Complete

---

### 17_Kernel_Userland_SD.md

**Kernel and Userland on SD Card Specification**

Defines how kernel and userland are stored and loaded:
- Module format (relocatable modules with headers)
- System partition structure
- Kernel module storage and loading
- Userland module storage and loading
- Module directory and caching
- Module relocation and linking

**Status:** Complete

---

### 18_Driver_Model.md

**Driver Model Specification**

Defines the driver model for PascalOS:
- Standard driver interface (8 functions: Init, Deinit, Open, Close, Read, Write, Seek, IOCtl)
- Driver registration and lookup
- Driver context management
- Driver types (keyboard, video, serial, printer, storage)
- Driver implementation (SuperPascal modules)
- VFS integration (driver access via `#DRIVERNAME`)
- Device table integration
- Error handling and recovery
- Static and dynamic driver loading
- Performance considerations

**Status:** Complete

---

### 19_IO_System.md

**I/O System Specification**

Defines the I/O system for PascalOS:
- Device driver model and device manager
- Keyboard interface and API
- Mouse interface and API
- Serial port interface and API
- Printer interface and API
- Standard I/O API and error handling

**Status:** Complete

---

### 20_String_Utilities.md

**String Utilities Specification**

Defines the string utility functions for PascalOS:
- Core string functions (length, copy, compare, concatenate)
- String manipulation (trim, case conversion)
- String search (character, substring)
- String tokenization (delimiter-based)
- Character classification (alpha, digit, space, print)
- Number parsing (integer, hex, decimal)
- Number formatting (int to string, hex to string)
- String formatting (printf-like with format specifiers)
- Memory operations (copy, set, compare)
- UTF-8 support (optional, future)
- MemoryGuard integration (OSPointer-based)
- SuperPascal native functions

**Status:** Complete

---

### 21_IPC_Mailbox.md

**IPC Mailbox System Specification**

Defines the inter-process communication system for PascalOS:
- Single-bank split mailbox design (send and receive halves in one 64KB bank)
- Fixed 32KB split (send half: 0x0000-0x7FFF, receive half: 0x8000-0xFFFF)
- Multi-channel support (1-16 channel pairs per mailbox with negotiation)
- Mutex/lock synchronization for cooperative multitasking
- Bidirectional message passing between processes
- Message queue implementation (one queue per half/channel)
- Integration with SuperPascal channels
- MemoryGuard integration (OSPointer-based)
- Memory efficient (64KB per mailbox, 50% reduction vs two-bank design)
- Sequence diagrams for single and multi-channel scenarios

**Status:** Complete

---

### 22_Userland_Programs.md

**Userland Programs Specification**

Defines required and recommended userland programs:
- Essential programs (SHELL, EDIT, LIST, COPY, DELETE, etc.)
- Recommended programs (CAT, ECHO, DIR, PROCS, etc.)
- Program structure and module format
- Command registration with shell
- Advanced programs (development tools, system utilities, games)

**Status:** Complete

---

### 23_Debugging_Diagnostics_System.md

**Debugging and Diagnostics System Specification**

Defines the debugging and diagnostics system for PascalOS:
- Debugger architecture (connection options: serial, network, in-process)
- Debugger protocol (text-based, command/response format)
- Breakpoint support (software breakpoints, breakpoint operations, breakpoint handler)
- Register inspection (register read/write, CPU context)
- Memory inspection (memory read/write with MemoryGuard integration)
- Process debugging (process attachment, execution control: continue, step, stop, kill)
- System call tracing (trace support, trace configuration, trace output)
- Performance profiling (profiling support, profile data, profile output)
- Diagnostic tools (system inspection, health checks)
- Debugger integration (kernel integration, process integration)

**Status:** Complete

---

### 24_Performance_Optimization.md

**Performance Optimization and Assembly Use Specification**

Defines performance requirements and guidelines for assembly optimization:
- SuperPascal performance characteristics (native code compilation, expected 5-20% slower than assembly)
- Performance-critical paths (interrupt handlers, context switching, syscalls, memory operations)
- Performance targets (< 100 microseconds for critical interrupts, < 50 microseconds for context switches)
- Assembly optimization guidelines (when to use assembly, when not to use assembly)
- Inline assembly vs standalone assembly (prefer inline for small operations)
- Performance measurement (profiling, benchmarking, validation)
- Optimization strategy (measure first, optimize hot paths, maintain correctness)
- Expected performance ratios (SuperPascal vs assembly for different operations)
- Performance monitoring (metrics, reporting, warnings)

**KEY FINDING:** SuperPascal compiles to native code and should be within 10-15% of hand-written assembly for typical code. Assembly optimization is justified only when performance targets are not met after measurement.

**Status:** Complete

---

## Implementation Order

See **IMPLEMENTATION_ORDER.md** for the recommended order of implementing these specifications based on dependencies and prerequisites.

The implementation is organized into **9 phases**:
- **Phase 0:** Foundation & Architecture (HAL, memory model, pointers, configuration)
- **Phase 1:** Boot & Basic Error Handling (bootloader, exceptions, crash handling)
- **Phase 2:** Core Kernel Infrastructure (interrupts, initialization)
- **Phase 3:** Memory & Process Management (module loading, concurrency)
- **Phase 4:** System Services & Time (syscalls, timer, logging)
- **Phase 5:** Storage & File System (filesystem, VFS, module storage)
- **Phase 6:** I/O & Drivers (driver model, I/O system, string utilities)
- **Phase 7:** Inter-Process Communication (IPC mailboxes)
- **Phase 8:** Userland & Development Tools (user programs, debugging)
- **Phase 9:** Performance Optimization (optional, after measurement)

**Critical Path:** HAL → Bank Sizing → Pointers → Bootloader → Interrupts → Syscalls → Basic Concurrency → Drivers → Userland

---

## Specification Format

All specifications in this directory follow a consistent format:

1. **Overview** - High-level description
2. **Requirements** - Mandatory requirements (MUST)
3. **Recommendations** - Optional practices (SHOULD/MAY)
4. **Error Conditions** - Error handling requirements
5. **Compliance** - Mandatory vs. recommended items
6. **References** - Related documents

---

## Requirement Levels

Specifications use standard requirement keywords:

- **MUST / REQUIRED:** Mandatory requirement, non-compliance is a specification violation
- **SHOULD / RECOMMENDED:** Strong recommendation, should be followed unless there's a good reason not to
- **MAY / OPTIONAL:** Optional feature, may be implemented or omitted

---

## Status

This specification set is under active development. Documents marked as "Complete" are stable; others may change.

---

**Last Updated:** December 2024
