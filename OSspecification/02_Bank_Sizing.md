# PascalOS Specification: Bank Sizing

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the memory bank sizing requirements for PascalOS running on the WDC 65C816 processor. Bank sizing is **architecturally determined** by the 65C816 CPU and is **not configurable** by the operating system.

**Implementation Language:** Bank sizing defines **architectural constants** and **data structures** that **MUST** be defined in **SuperPascal**. Bank table structures, allocation rules, and bank management code **MUST** all be implemented in **SuperPascal**. No assembly code is required for bank sizing implementation.

---

## 2. Architectural Requirements

### 2.1 Hardware Constraints

The WDC 65C816 processor provides:
- **24-bit address bus:** Maximum 16MB (16,777,216 bytes) addressable memory
- **16-bit registers:** 64KB (65,536 bytes) visible in direct address space at any time
- **8-bit bank number:** 256 possible bank identifiers (0x00 to 0xFF)
- **Bank switching:** Access to different 64KB windows via bank registers

### 2.2 Bank Size Definition

**REQUIREMENT:** Each memory bank **MUST** be exactly **64KB (65,536 bytes)**.

**RATIONALE:**
- The 24-bit address space is naturally divided into 256 banks of 64KB each
- Bank number (8-bit) directly maps to 64KB boundaries: `physical_address = (bank_number << 16) | offset`
- Hardware bank switching expects 64KB alignment
- No alternative bank sizes are supported by the 65C816 architecture

**FORMAL DEFINITION:**
```
Bank Size = 64KB = 65,536 bytes = 2^16 bytes
Total Banks = 256 = 2^8 banks
Total Addressable Memory = 256 × 64KB = 16MB = 16,777,216 bytes
```

---

## 3. Bank Address Mapping

### 3.1 Address Calculation

**REQUIREMENT:** Bank addresses **MUST** be calculated as:

```
Physical Address = (Bank Number × 65536) + Offset
```

Where:
- `Bank Number` is an 8-bit value (0x00 to 0xFF)
- `Offset` is a 16-bit value (0x0000 to 0xFFFF)
- `Physical Address` is a 24-bit value (0x000000 to 0xFFFFFF)

**EXAMPLES:**
```
Bank 0x00: Addresses 0x000000 to 0x00FFFF
Bank 0x01: Addresses 0x010000 to 0x01FFFF
Bank 0x02: Addresses 0x020000 to 0x02FFFF
...
Bank 0xFE: Addresses 0xFE0000 to 0xFEFFFF
Bank 0xFF: Addresses 0xFF0000 to 0xFFFFFF
```

### 3.2 Bank Boundaries

**REQUIREMENT:** Bank boundaries **MUST** be aligned to 64KB (0x10000) boundaries.

**VALIDATION:**
- Bank N starts at address `N × 0x10000`
- Bank N ends at address `(N × 0x10000) + 0xFFFF`
- No bank may span across 64KB boundaries

---

## 4. Reserved Banks

### 4.1 Kernel Bank

**REQUIREMENT:** Bank 0x00 **MUST** be reserved for the PascalOS kernel.

**ALLOCATION:**
- Bank 0x00 is **permanently allocated** to the kernel
- Bank 0x00 **MUST NOT** be allocated to user processes
- Bank 0x00 **MUST NOT** be returned to the free bank pool

**CONTENTS:**
- Kernel code
- Kernel data structures
- Process control blocks
- I/O buffers
- System tables

### 4.2 ROM/BIOS Banks

**REQUIREMENT:** Bank 0xFF **MUST** be reserved for system ROM/BIOS.

**ALLOCATION:**
- Bank 0xFF is **permanently reserved** for firmware/ROM
- Bank 0xFF **MUST NOT** be allocated to any process
- Bank 0xFF **MUST NOT** be returned to the free bank pool

**OPTIONAL:** Bank 0xFE may also be reserved for ROM/BIOS depending on hardware configuration.

---

## 5. Bank Allocation Pool

### 5.1 Available Banks

**REQUIREMENT:** The bank allocation pool **MUST** exclude reserved banks.

**CALCULATION:**
```
Total Banks = 256
Reserved Banks = 2 (Bank 0x00: Kernel, Bank 0xFF: ROM)
Available Banks = 254 (Banks 0x01 to 0xFE)
```

**CONSERVATIVE ESTIMATE:** 254 banks available for allocation.

### 5.2 OS Subprocess Banks

**REQUIREMENT:** OS subprocesses **MUST** allocate banks from the available pool during system initialization.

**ALLOCATION GUIDELINES:**
- OS subprocesses: 5-10 processes typically
- Banks per OS subprocess: 1-4 banks each
- Total OS subprocess banks: 15-30 banks (typical)

**OS SUBPROCESS EXAMPLES:**
- File System Service: 2 banks
- Graphics Driver: 2-3 banks
- Audio Service: 1-2 banks
- Network Driver: 1 bank (if present)
- Scheduler Service: 1 bank
- Memory Manager: 1 bank
- Device Manager: 1-2 banks

**REQUIREMENT:** OS subprocess banks **MUST** be allocated before user processes begin execution.

### 5.3 User Process Banks

**REQUIREMENT:** User processes **MAY** allocate banks from the remaining available pool.

**ALLOCATION GUIDELINES:**
- Typical user process: 1-4 banks
- Primary/foreground app: 5-8 banks (exception case)
- Banks return to free pool when process terminates

**CALCULATION (Conservative):**
```
Available Banks = 254
OS Subprocess Banks = 30 (worst case)
─────────────────────────
User Process Banks = 224 (conservative estimate)
```

**PRACTICAL LIMITS:**
- Maximum user processes (1 bank each): 224 processes
- Practical maximum (1-4 banks each): 40-80 processes
- Educational use: 10-20 processes (more than sufficient)

---

## 6. Bank Table Structure

### 6.1 Bank Table Definition

**REQUIREMENT:** The kernel **MUST** maintain a bank table with one entry per bank.

**STRUCTURE:**
```pascal
type
  BankState = (bsFree, bsAllocated, bsReserved);
  
  BankTableEntry = record
    State: BankState;        // Current state of the bank
    OwnerPID: Word;          // Process ID that owns this bank (0 = kernel/unowned)
    Size: Word;              // Always 65536 (64KB) - fixed by architecture
    AllocTime: DWord;        // Timestamp of allocation (for debugging/tracking)
  end;
  
var
  BankTable: array[0..255] of BankTableEntry;  // One entry per bank
```

### 6.2 Free Bank List

**REQUIREMENT:** The kernel **MUST** maintain a free bank list for O(1) allocation.

**STRUCTURE:**
```pascal
var
  FreeBankList: array[0..255] of Byte;  // Stack of free bank indices
  FreeBankCount: Byte;                   // Number of free banks (0-255)
```

**OPERATIONS:**
- **Allocation:** Pop from free list (O(1))
- **Free:** Push to free list (O(1))
- **Lookup:** Direct table access `BankTable[bank]` (O(1))

### 6.3 Initialization

**REQUIREMENT:** Bank table **MUST** be initialized during kernel startup.

**INITIALIZATION SEQUENCE:**
1. Mark Bank 0x00 as `bsReserved` (kernel)
2. Mark Bank 0xFF as `bsReserved` (ROM)
3. Mark all other banks (0x01 to 0xFE) as `bsFree`
4. Populate free bank list with banks 0x01 to 0xFE
5. Set `FreeBankCount` to 254

**REQUIREMENT:** OS subprocesses **MUST** allocate their banks after table initialization and before user processes begin.

---

## 7. Bank Allocation Rules

### 7.1 Whole-Bank Allocation

**REQUIREMENT:** Memory allocation **MUST** be performed in whole-bank units.

**RATIONALE:**
- Simplifies memory management
- Eliminates sub-bank fragmentation
- Matches hardware bank switching model
- Provides clear process isolation boundaries

**IMPLICATION:** If a process requests less than 64KB, it **MUST** receive a full 64KB bank.

### 7.2 Multi-Bank Allocation

**REQUIREMENT:** Processes **MAY** request multiple banks for large allocations.

**ALLOCATION PATTERNS:**
- **Minimal process:** 1 bank
- **Typical process:** 1-4 banks
- **Large process:** 4+ banks
- **Primary app:** 5-8 banks (exception)

**REQUIREMENT:** Multi-bank allocations **SHOULD** use contiguous bank numbers when possible (for simplicity, not required for functionality).

### 7.3 Bank Deallocation

**REQUIREMENT:** When a process terminates, all its banks **MUST** be:
1. Zeroed (for security)
2. Marked as `bsFree` in bank table
3. Added to free bank list
4. OwnerPID set to 0

**REQUIREMENT:** Bank deallocation **MUST** be atomic with respect to allocation operations.

---

## 8. Performance Requirements

### 8.1 Allocation Performance

**REQUIREMENT:** Bank allocation **MUST** complete in O(1) time.

**IMPLEMENTATION:**
- Use free bank list (stack-based)
- Direct table lookup for validation
- No search operations required

### 8.2 Bank Switching Performance

**REQUIREMENT:** Bank switching overhead **MUST** be minimal (< 1% of typical access patterns).

**IMPLEMENTATION:**
- Update bank register: 2-3 CPU cycles
- No cache/TLB effects (65C816 has no hardware cache)
- Optimize by keeping frequently accessed data in same bank

---

## 9. Error Conditions

### 9.1 Out of Banks

**REQUIREMENT:** If no free banks are available, allocation **MUST** fail with an appropriate error code.

**ERROR HANDLING:**
- Return `nil` OSPointer or error code
- Log allocation failure
- Process may retry or terminate gracefully

### 9.2 Invalid Bank Number

**REQUIREMENT:** Bank numbers **MUST** be validated to be in range [0x01, 0xFE] for user allocation.

**VALIDATION:**
- Bank 0x00: Reserved (kernel only)
- Bank 0xFF: Reserved (ROM only)
- Bank 0xFE: May be reserved (hardware-dependent)
- Banks 0x01 to 0xFD: Available for allocation

### 9.3 Double Allocation

**REQUIREMENT:** Attempting to allocate an already-allocated bank **MUST** be prevented.

**PROTECTION:**
- Check `BankTable[bank].State` before allocation
- Only allocate if state is `bsFree`
- Update state atomically to `bsAllocated`

---

## 10. Compliance

### 10.1 Mandatory Requirements

The following requirements are **MANDATORY** and **MUST** be implemented:

1. Bank size fixed at 64KB (architecturally required)
2. Bank 0x00 reserved for kernel
3. Bank 0xFF reserved for ROM
4. Bank table with one entry per bank
5. Free bank list for O(1) allocation
6. Whole-bank allocation only
7. Bank zeroing on deallocation
8. O(1) allocation performance

### 10.2 Recommended Practices

The following practices are **RECOMMENDED** but not mandatory:

1. Contiguous bank allocation for multi-bank requests
2. OS subprocess allocation during initialization
3. Primary app exception (5-8 banks)
4. Bank usage tracking for debugging

---

## 11. References

- WDC 65C816 Processor Specification
- PascalOS MemoryGuard Specification
- PascalOS Architecture Documentation

---

## 12. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | December 2024 | Initial specification |

---

**End of Specification**
