# PascalOS Specification: Extended Memory via Double Banking

**Version:** 1.0  
**Date:** December 2024  
**Status:** Design Analysis and Specification

---

## 1. Overview

This specification analyzes the concept of **double banking** (also called **memory windowing** or **memory overlays**) to potentially access more than 16MB of physical RAM on a 65C816-based system. This addresses the architectural limitation of the 65C816's 24-bit address space (16MB maximum) while allowing systems with more physical RAM to be utilized.

**Key Concepts:**
- **24-bit Address Space Limit:** 65C816 can directly address only 16MB
- **Double Banking:** Use one bank as a "window" to access larger physical memory
- **Hardware Remapping:** CPLD/FPGA remaps banks to different physical memory regions
- **Control Bank:** One bank contains mapping tables/pointers
- **Memory Windows:** Different 16MB regions swapped into address space

**Design Inspiration:** Based on Commander X16 memory banking and similar systems that use hardware remapping.

---

## 2. Architectural Constraints

### 2.1 65C816 Address Space Limit

**HARDWARE LIMITATION:**
- **24-bit address bus:** Maximum 16,777,216 bytes (16MB)
- **256 banks of 64KB each:** Bank 0x00 to 0xFF
- **Direct addressing:** CPU can only directly address 16MB
- **No hardware extension:** Address bus width is fixed

**IMPLICATION:**
- Cannot directly address more than 16MB
- Any solution must use hardware remapping
- Software-only solutions cannot exceed 16MB

### 2.2 Physical Memory Possibilities

**SCENARIO:**
- System has 32MB, 64MB, or more physical RAM
- CPU can only see 16MB at a time
- Need mechanism to access remaining memory

**SOLUTION APPROACH:**
- Use hardware (CPLD/FPGA) to remap banks
- Swap different 16MB regions into address space
- Use one bank as "control bank" for mapping

---

## 3. Double Banking Concept

### 3.1 Basic Concept

**DOUBLE BANKING DEFINITION:**
Double banking uses one memory bank as a **window** or **overlay** that can be remapped by hardware to point to different physical memory regions. This allows access to more than 16MB of physical RAM by swapping different 16MB regions into the CPU's address space.

**ANALOGY:**
- Think of the 16MB address space as a "window"
- Physical RAM is a larger "backing store"
- Hardware can move the window to different parts of the backing store
- CPU always sees 16MB, but which 16MB changes

### 3.2 Commander X16 Approach

**COMMANDER X16 MEMORY BANKING:**
- **65C02 (original):** 16-bit address space (64KB)
- **Banked RAM:** 8KB window ($A000-$BFFF) into 256 banks
- **Total:** Up to 2MB accessible via bank switching
- **65C816 (X16GS):** Can access 16MB directly (no banking needed)

**KEY INSIGHT:**
- X16 uses bank switching to access more than 64KB
- Still within physical memory limits
- Banking is a way to organize memory, not exceed address space

**APPLICATION TO PASCALOS:**
- Similar concept, but at 16MB level instead of 64KB
- Use hardware to remap entire 16MB regions
- Access 32MB, 64MB, or more via remapping

---

## 4. Hardware Remapping Architecture

### 4.1 Memory Window Concept

**MEMORY WINDOW ARCHITECTURE:**
```
Physical RAM (e.g., 64MB):
  Region 0: 0x000000 - 0x00FFFF (16MB) ← Currently mapped
  Region 1: 0x010000 - 0x01FFFF (16MB) ← Can be mapped
  Region 2: 0x020000 - 0x02FFFF (16MB) ← Can be mapped
  Region 3: 0x030000 - 0x03FFFF (16MB) ← Can be mapped

CPU Address Space (16MB):
  Bank 0x00-0xFF: Always visible
  ← Hardware remaps to different physical regions
```

**REQUIREMENT:**
- CPLD/FPGA implements remapping logic
- Bank register selects which 16MB region is visible
- Remapping is transparent to CPU
- CPU always sees 16MB, but which 16MB changes

### 4.2 Control Bank Approach

**CONTROL BANK CONCEPT:**
Use one bank (e.g., Bank 0xFE) as a **control bank** that contains:
- Mapping tables (which physical region each bank points to)
- Pointer structures (indirect addressing)
- Memory management metadata

**CONTROL BANK STRUCTURE:**
```pascal
type
  BankMappingEntry = record
    PhysicalRegion: Byte;      // Which 16MB region (0-3 for 64MB)
    PhysicalBank: Byte;        // Which bank in that region
    Valid: Boolean;            // Is this mapping valid?
  end;
  
  ControlBank = record
    MappingTable: array[0..255] of BankMappingEntry;
    CurrentRegion: Byte;       // Currently active 16MB region
    RegionCount: Byte;         // Number of 16MB regions available
  end;
```

**USAGE:**
- Kernel reads control bank to determine mappings
- Kernel updates mappings when switching regions
- Hardware uses mappings to remap banks

---

## 5. Implementation Strategies

### 5.1 Strategy 1: Region-Based Remapping

**APPROACH:**
- Divide physical RAM into 16MB regions
- Hardware remaps entire address space to different region
- Simple, but requires remapping all banks at once

**HARDWARE:**
- Region select register (I/O port)
- CPLD remaps all 256 banks to selected region
- Fast switching, but coarse granularity

**EXAMPLE:**
```pascal
// Switch to Region 1 (second 16MB)
OutPort(REGION_SELECT_PORT, 1);

// Now CPU sees physical addresses 0x010000-0x01FFFF
// But CPU still addresses them as 0x000000-0x00FFFF
```

**ADVANTAGES:**
- Simple hardware implementation
- Fast region switching
- Transparent to software

**DISADVANTAGES:**
- Can only see one 16MB region at a time
- Cannot mix banks from different regions
- Requires careful memory management

### 5.2 Strategy 2: Per-Bank Remapping

**APPROACH:**
- Each bank can be independently remapped
- Hardware remaps individual banks to different physical regions
- More flexible, but more complex hardware

**HARDWARE:**
- Bank mapping table in CPLD
- Each bank has independent mapping
- Can mix banks from different regions

**EXAMPLE:**
```pascal
// Map Bank 0x01 to Region 1, Bank 0
SetBankMapping(0x01, 1, 0);

// Map Bank 0x02 to Region 2, Bank 0
SetBankMapping(0x02, 2, 0);

// Now Bank 0x01 points to Region 1, Bank 0x02 points to Region 2
```

**ADVANTAGES:**
- Maximum flexibility
- Can mix banks from different regions
- Fine-grained control

**DISADVANTAGES:**
- Complex hardware (256 mapping entries)
- Slower bank switching
- More complex memory management

### 5.3 Strategy 3: Window Bank (Recommended)

**APPROACH:**
- Reserve one bank (e.g., Bank 0xFE) as a "window"
- Hardware remaps this bank to different physical regions
- Use window bank to access extended memory
- Other banks remain in primary 16MB region

**HARDWARE:**
- Window bank select register
- CPLD remaps only window bank
- Simple, practical approach

**EXAMPLE:**
```pascal
// Set window bank to Region 1, Bank 5
SetWindowBank(1, 5);

// Now Bank 0xFE points to physical Region 1, Bank 5
// Can access 64KB from extended memory via Bank 0xFE
```

**ADVANTAGES:**
- Simple hardware (one mapping)
- Practical for most use cases
- Easy to implement
- Can access extended memory in 64KB chunks

**DISADVANTAGES:**
- Only one bank can access extended memory at a time
- Requires copying data if need more than 64KB
- Slightly more complex software

---

## 6. Software Interface

### 6.1 Extended Memory API

**REQUIREMENT:** Extended memory **MUST** be accessed via OS API.

**API FUNCTIONS:**
```pascal
// Get extended memory information
function ExtendedMemoryGetInfo(var regionCount: Byte; var totalMB: Word): Boolean;

// Map window bank to extended memory region
function ExtendedMemoryMapWindow(region: Byte; bank: Byte): Boolean;

// Allocate extended memory (returns OSPointer)
function ExtendedMemoryAlloc(size: Word): OSPointer[Byte];

// Free extended memory
function ExtendedMemoryFree(ptr: OSPointer[Byte]): Boolean;

// Copy data to/from extended memory
function ExtendedMemoryCopy(
  dest: OSPointer[Byte];
  src: OSPointer[Byte];
  count: Word
): Boolean;
```

### 6.2 MemoryGuard Integration

**REQUIREMENT:** Extended memory **MUST** use OSPointer.

**INTEGRATION:**
- Extended memory allocations return OSPointer
- OSPointer includes region/bank information
- MemoryGuard validates extended memory access
- Bounds checking includes region validation

**OSPOINTER EXTENSION:**
```pascal
type
  ExtendedOSPointer = record
    Region: Byte;        // Which 16MB region (0 = primary)
    Bank: Byte;         // Bank number in region
    Base: Word;          // Base offset in bank
    Length: Word;        // Length in bytes
    Rights: Word;        // Access rights
  end;
```

---

## 7. Use Cases

### 7.1 Large Data Buffers

**USE CASE:**
- Programs need large buffers (>16MB total)
- Use extended memory for buffers
- Copy data to/from extended memory as needed

**EXAMPLE:**
```pascal
var
  largeBuffer: OSPointer[Byte];
  
begin
  // Allocate 2MB buffer in extended memory
  largeBuffer := ExtendedMemoryAlloc(2048 * 1024);
  
  // Use window bank to access buffer
  // Copy data in 64KB chunks
  // ...
  
  ExtendedMemoryFree(largeBuffer);
end;
```

### 7.2 Memory-Mapped Files

**USE CASE:**
- Map large files into extended memory
- Access file data via window bank
- Efficient for large file operations

**EXAMPLE:**
```pascal
var
  fileData: OSPointer[Byte];
  
begin
  // Map 10MB file to extended memory
  fileData := ExtendedMemoryMapFile('large.dat', 10 * 1024 * 1024);
  
  // Access file data via window bank
  // Process data in chunks
  // ...
  
  ExtendedMemoryUnmapFile(fileData);
end;
```

### 7.3 Process Memory Expansion

**USE CASE:**
- Process needs more than 16MB total memory
- Allocate some banks in extended memory
- Mix primary and extended memory

**EXAMPLE:**
```pascal
var
  primaryBank: OSPointer[Byte];
  extendedBank: OSPointer[Byte];
  
begin
  // Allocate in primary 16MB
  primaryBank := BankAlloc(1);
  
  // Allocate in extended memory
  extendedBank := ExtendedMemoryAlloc(65536);
  
  // Use both banks
  // ...
end;
```

---

## 8. Hardware Requirements

### 8.1 CPLD/FPGA Implementation

**REQUIREMENT:** Extended memory **REQUIRES** hardware support.

**CPLD FUNCTIONS:**
- Bank mapping logic
- Region selection
- Address translation
- Window bank remapping

**IMPLEMENTATION:**
- Region select register (I/O port)
- Bank mapping table (if per-bank remapping)
- Address translation logic
- Chip select generation

### 8.2 Memory Controller

**REQUIREMENT:** Memory controller **MUST** support multiple regions.

**CONTROLLER FEATURES:**
- Multiple chip selects (one per region)
- Region selection logic
- Address decoding for regions
- Bank mapping support

---

## 9. Performance Considerations

### 9.1 Bank Switching Overhead

**CONSIDERATIONS:**
- Bank switching requires I/O operation
- CPLD remapping may add latency
- Copy operations for large data

**OPTIMIZATION:**
- Minimize bank switches
- Batch operations
- Cache frequently accessed regions
- Use DMA if available

### 9.2 Memory Access Patterns

**CONSIDERATIONS:**
- Sequential access is efficient
- Random access may require frequent switches
- Large contiguous allocations preferred

**RECOMMENDATIONS:**
- Allocate large contiguous blocks
- Use window bank for sequential access
- Minimize switching between regions

---

## 10. Limitations and Trade-offs

### 10.1 Architectural Limitations

**HARD LIMITS:**
- 24-bit address space is fixed
- Cannot directly address more than 16MB
- Requires hardware remapping
- Software-only solutions impossible

### 10.2 Practical Limitations

**SOFTWARE LIMITS:**
- Only one window bank at a time (Strategy 3)
- Requires copying for large data
- More complex memory management
- Performance overhead

### 10.3 Complexity Trade-offs

**TRADE-OFFS:**
- **Simple (Region-based):** Easy but inflexible
- **Complex (Per-bank):** Flexible but complex
- **Practical (Window bank):** Balanced approach

---

## 11. Comparison with Commander X16

### 11.1 Commander X16 Approach

**X16 BANKING:**
- 65C02: 16-bit address space (64KB)
- Banked RAM: 8KB window into 256 banks (2MB total)
- Banking register at $0000
- Software-controlled bank switching

**X16GS (65C816):**
- Can access 16MB directly
- No banking needed for 16MB
- Still uses banking for organization

### 11.2 PascalOS Adaptation

**PASCALOS APPROACH:**
- 65C816: 24-bit address space (16MB)
- Extended memory: Window bank into multiple 16MB regions
- Hardware-controlled remapping
- OS-managed extended memory

**KEY DIFFERENCES:**
- X16: Software banking within 16MB
- PascalOS: Hardware remapping beyond 16MB
- X16: User-controlled banking
- PascalOS: OS-managed extended memory

---

## 12. Implementation Recommendations

### 12.1 Recommended Approach: Window Bank

**RECOMMENDATION:** Use **Strategy 3 (Window Bank)** for PascalOS.

**RATIONALE:**
- Simple hardware implementation
- Practical for most use cases
- Easy to integrate with MemoryGuard
- Good performance characteristics

**IMPLEMENTATION:**
1. Reserve Bank 0xFE as window bank
2. Hardware remaps window bank to extended memory
3. OS manages window bank mapping
4. User programs access via OSPointer API

### 12.2 Hardware Design

**CPLD FUNCTIONS:**
- Window bank select register
- Address translation for window bank
- Region selection logic
- Chip select generation

**I/O REGISTERS:**
```pascal
const
  WINDOW_BANK_REGION = $DF00;  // Region select (0-15 for 256MB)
  WINDOW_BANK_NUMBER = $DF01;  // Bank number in region (0-255)
  WINDOW_BANK_ENABLE = $DF02;  // Enable/disable window bank
```

### 12.3 Software Design

**OS COMPONENTS:**
- Extended memory manager
- Window bank scheduler
- OSPointer extension for extended memory
- MemoryGuard integration

**API DESIGN:**
- Simple, high-level API
- OSPointer-based access
- Automatic window bank management
- Transparent to user programs

---

## 13. Future Considerations

### 13.1 Multiple Window Banks

**FUTURE ENHANCEMENT:**
- Support multiple window banks
- More flexible memory access
- Requires more complex hardware

### 13.2 DMA Support

**FUTURE ENHANCEMENT:**
- DMA for extended memory transfers
- Reduce CPU overhead
- Faster data movement

### 13.3 Virtual Memory

**FUTURE ENHANCEMENT:**
- Swap extended memory to storage
- Virtual memory system
- Very complex, probably not needed

---

## 14. Compliance

### 14.1 Mandatory Requirements

**MUST:**
- ✅ Require hardware support (CPLD/FPGA)
- ✅ Use OSPointer for extended memory
- ✅ Integrate with MemoryGuard
- ✅ Provide OS API for access
- ✅ Document hardware requirements

### 14.2 Optional Requirements

**MAY:**
- Support multiple window banks
- Support DMA transfers
- Support virtual memory
- Support per-bank remapping

---

## 15. Summary

### 15.1 Key Points

**DOUBLE BANKING CONCEPT:**
- Use hardware to remap banks to extended memory
- Window bank approach is recommended
- Requires CPLD/FPGA implementation
- OS-managed via OSPointer API

**ARCHITECTURAL LIMITS:**
- 24-bit address space is hard limit
- Cannot directly address more than 16MB
- Hardware remapping required
- Software-only solutions impossible

**PRACTICAL APPROACH:**
- Window bank (Strategy 3) is best balance
- Simple hardware, practical software
- Good performance characteristics
- Easy to integrate with MemoryGuard

### 15.2 Recommendations

**FOR PASCALOS:**
1. **Implement Window Bank Approach:** Simple and practical
2. **Hardware Support Required:** CPLD/FPGA for remapping
3. **OS-Managed API:** OSPointer-based access
4. **MemoryGuard Integration:** Extended memory uses OSPointer
5. **Documentation:** Clear hardware and software requirements

---

## 16. References

- **Commander X16 Memory Banking:** Design inspiration
- **65C816 Architecture:** 24-bit address space limits
- **PascalOS MemoryGuard:** OSPointer integration
- **CPLD/FPGA Design:** Hardware remapping

---

**End of Specification**
