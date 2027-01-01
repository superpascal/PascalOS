# Lattice MachXO2 CPLD: Extended Memory Banking (L1/L2/L3)

**Version:** 1.0  
**Date:** December 2024  
**Status:** Planning Document

---

## Executive Summary

**Key Insight:** If adding a Lattice MachXO2 CPLD to PascalOS, the **primary justification** should be **extended memory banking** - allowing the 65C816 to access more than its native 16MB limit. Many other functions (video, I/O, timers) can be handled by RP2350 (Pi Pico), but **extended memory banking requires hardware memory controller logic** that only a CPLD/FPGA can provide efficiently.

**Memory Tiers:**
- **L1 Memory:** 64KB (native 65C816 direct address space at any moment)
- **L2 Memory:** 16MB (native 65C816 24-bit address space limit)
- **L3 Memory:** 128MB+ (extended memory beyond 16MB, requires hardware remapping)

**CPLD Function:**
The MachXO2 CPLD acts as a **hardware memory controller** that:
- Maps L3 memory (128MB+) into the CPU's address space
- Provides hardware-accelerated bank switching between memory regions
- Allows the CPU to see **multiple memory regions simultaneously** (not just one at a time)
- Transparently remaps banks to different physical memory regions

**Recommendation:**
- ✅ **High Value:** Extended memory banking (L3: 128MB+) is the **primary justification** for CPLD
- ⚠️ **Medium Value:** L2 (16MB) is native to 65C816, no CPLD needed
- ✅ **Critical Feature:** Hardware-accelerated simultaneous access to multiple memory regions

---

## 1. Memory Architecture Overview

### 1.1 65C816 Native Memory Limits

**Hardware Constraints:**
- **24-bit address bus:** Maximum 16MB (16,777,216 bytes) directly addressable
- **256 banks of 64KB each:** Bank 0x00 to 0xFF
- **Direct addressing:** CPU can only directly address 16MB without hardware assistance
- **Bank switching:** Software-controlled via PBR/DBR registers

**Current PascalOS Model:**
- **L1:** 64KB visible at any moment (one bank via DBR)
- **L2:** 16MB total addressable (256 banks × 64KB)
- **L3:** Not accessible (hardware limit)

### 1.2 Extended Memory Requirements

**User Requirement:**
- **L1 Memory:** 64KB (native direct address space)
- **L2 Memory:** 16MB (native 24-bit address space)
- **L3 Memory:** 128MB+ (extended memory beyond 16MB)

**Key Challenge:**
- 65C816 **cannot directly address** more than 16MB
- Need **hardware remapping** to access L3 memory
- CPLD/FPGA must act as **memory controller** to map L3 into address space

---

## 2. Extended Memory Banking Architecture

### 2.1 Three-Tier Memory Model

**L1 Memory (64KB - Native Direct Access):**
```
CPU Register Access:
- DBR (Data Bank Register): Currently visible 64KB bank
- PBR (Program Bank Register): Currently executing code bank
- Direct addressing: 16-bit offset within current bank
- No hardware assistance needed
```

**L2 Memory (16MB - Native 24-bit Address Space):**
```
CPU Bank Switching:
- 256 banks × 64KB = 16MB total
- Software-controlled via PBR/DBR registers
- All banks accessible via bank switching
- No hardware assistance needed
```

**L3 Memory (128MB+ - Extended Memory):**
```
Hardware Remapping Required:
- Physical RAM: 128MB, 256MB, 512MB, or more
- CPU can only see 16MB at a time (L2 limit)
- CPLD remaps banks to different physical memory regions
- Multiple 16MB regions accessible via hardware remapping
```

### 2.2 CPLD Memory Controller Function

**Primary Function:**
The MachXO2 CPLD acts as a **hardware memory controller** that:

1. **Address Translation:**
   - Translates CPU's 24-bit address (L2: 16MB) to physical address (L3: 128MB+)
   - Maps multiple 16MB regions into CPU's address space
   - Provides transparent access to extended memory

2. **Bank Remapping:**
   - Remaps individual banks to different physical memory regions
   - Allows mixing banks from different 16MB regions
   - Hardware-accelerated bank switching

3. **Simultaneous Access:**
   - Allows CPU to see **multiple memory regions at once**
   - Not limited to one 16MB region at a time
   - Fine-grained control over which banks map to which regions

**Key Difference from Previous "Window Bank" Approach:**
- **Previous:** One bank (window) could access extended memory, rest stayed in primary 16MB
- **New Requirement:** CPU should be able to see **multiple memory regions simultaneously**
- **Benefit:** More flexible, better performance, less copying

---

## 3. Hardware Memory Controller Design

### 3.1 Address Translation Architecture

**Physical Memory Layout (L3: 128MB Example):**
```
Physical RAM (128MB):
  Region 0: 0x00000000 - 0x00FFFFFF (16MB) ← L2 native
  Region 1: 0x01000000 - 0x01FFFFFF (16MB) ← L3 extended
  Region 2: 0x02000000 - 0x02FFFFFF (16MB) ← L3 extended
  Region 3: 0x03000000 - 0x03FFFFFF (16MB) ← L3 extended
  Region 4: 0x04000000 - 0x04FFFFFF (16MB) ← L3 extended
  Region 5: 0x05000000 - 0x05FFFFFF (16MB) ← L3 extended
  Region 6: 0x06000000 - 0x06FFFFFF (16MB) ← L3 extended
  Region 7: 0x07000000 - 0x07FFFFFF (16MB) ← L3 extended

Total: 8 regions × 16MB = 128MB
```

**CPU Address Space (L2: 16MB):**
```
CPU sees 16MB at a time:
  Bank 0x00-0xFF: 16MB address space
  ← CPLD remaps to different physical regions
```

**CPLD Remapping:**
```
CPLD maintains mapping table:
  Bank 0x00 → Region 0, Bank 0x00 (L2 native)
  Bank 0x01 → Region 0, Bank 0x01 (L2 native)
  Bank 0x02 → Region 1, Bank 0x00 (L3 extended)
  Bank 0x03 → Region 1, Bank 0x01 (L3 extended)
  Bank 0x04 → Region 2, Bank 0x00 (L3 extended)
  ...
  Bank 0xFE → Region 7, Bank 0xFE (L3 extended)
  Bank 0xFF → Region 0, Bank 0xFF (ROM/BIOS)
```

### 3.2 Per-Bank Remapping (Recommended)

**Approach:**
Each of the 256 banks can be independently remapped to any physical memory region.

**Hardware Implementation:**
```
CPLD Bank Mapping Table:
  - 256 entries (one per bank)
  - Each entry: [Region Select (4 bits), Physical Bank (8 bits)]
  - Total: 256 × 12 bits = 3,072 bits = 384 bytes
  - Stored in CPLD internal memory or external register file
```

**Address Translation Logic:**
```
CPU Address: [Bank (8 bits), Offset (16 bits)]
CPLD Translation:
  1. Read mapping table entry for Bank
  2. Extract Region Select and Physical Bank
  3. Calculate physical address:
     Physical Address = (Region Select << 24) | (Physical Bank << 16) | Offset
  4. Generate chip select and address lines to physical memory
```

**Example:**
```
CPU accesses Bank 0x02, Offset 0x1234:
  1. CPLD reads mapping: Bank 0x02 → Region 1, Physical Bank 0x00
  2. Physical Address = (1 << 24) | (0x00 << 16) | 0x1234
                     = 0x01001234
  3. CPLD generates chip select for Region 1 RAM
  4. CPLD outputs address 0x01001234 to memory controller
```

### 3.3 Simultaneous Multi-Region Access

**Key Feature:**
CPU can access banks from **multiple regions simultaneously** without remapping.

**Example:**
```
Bank 0x01 → Region 0, Bank 0x01 (L2 native)
Bank 0x02 → Region 1, Bank 0x00 (L3 extended)
Bank 0x03 → Region 2, Bank 0x00 (L3 extended)
Bank 0x04 → Region 1, Bank 0x01 (L3 extended)

CPU can access all these banks simultaneously:
  - Set DBR = 0x01 → Access Region 0
  - Set DBR = 0x02 → Access Region 1
  - Set DBR = 0x03 → Access Region 2
  - Set DBR = 0x04 → Access Region 1 (different bank)

No need to remap - all regions accessible at once!
```

**Benefit:**
- **No copying required** - can access extended memory directly
- **Better performance** - no bank switching overhead
- **More flexible** - mix banks from different regions

---

## 4. CPLD Implementation Details

### 4.1 MachXO2 Resource Requirements

**Bank Mapping Table:**
- **256 entries** × 12 bits = 3,072 bits = 384 bytes
- **MachXO2-2000:** 112 Kbits memory ✅ **FITS** (plenty of room)
- **MachXO2-1200:** 64 Kbits memory ✅ **FITS** (sufficient)

**Address Translation Logic:**
- **Address decoder:** ~100-200 LUTs (bank number → mapping table index)
- **Address calculation:** ~200-300 LUTs (region select + physical bank + offset)
- **Chip select generation:** ~50-100 LUTs (generate CS for each region)
- **Total:** ~350-600 LUTs

**Control Registers:**
- **Mapping table write port:** ~100-200 LUTs (write mapping entries)
- **Region select registers:** ~50-100 LUTs (control registers)
- **Total:** ~150-300 LUTs

**Total CPLD Resources:**
- **Logic:** ~500-900 LUTs
- **Memory:** ~384 bytes (mapping table)
- **I/O Pins:** ~30-40 pins (address bus, data bus, control signals)

**MachXO2-2000 Capacity:**
- **Available:** 2,000 LUTs, 112 Kbits memory
- **Used:** ~500-900 LUTs, ~384 bytes memory
- **Remaining:** ~1,100-1,500 LUTs, ~13 Kbytes memory
- ✅ **PLENTY OF ROOM** for additional functions if needed

### 4.2 I/O Interface

**Memory-Mapped I/O Registers:**
```
$DF00: MEM_CTRL_REG       - Memory controller control register
$DF01: MEM_MAP_SEL        - Bank mapping table select (which bank to map)
$DF02: MEM_MAP_REGION     - Region select for mapping (4 bits)
$DF03: MEM_MAP_BANK       - Physical bank for mapping (8 bits)
$DF04: MEM_MAP_WRITE      - Write mapping entry (triggers update)
$DF05: MEM_MAP_READ       - Read mapping entry (returns current mapping)
$DF06: MEM_REGION_COUNT   - Number of 16MB regions available (read-only)
$DF07: MEM_TOTAL_SIZE     - Total memory size in MB (read-only)
```

**Usage:**
```pascal
// Map Bank 0x02 to Region 1, Physical Bank 0x00
OutPort($DF01, $02);           // Select bank 0x02
OutPort($DF02, $01);           // Region 1
OutPort($DF03, $00);           // Physical Bank 0x00
OutPort($DF04, $01);           // Write mapping (triggers update)

// Read current mapping for Bank 0x02
OutPort($DF01, $02);           // Select bank 0x02
mapping := InPort($DF05);      // Read mapping (returns region/bank)
```

### 4.3 Address Translation Timing

**Critical Path:**
```
CPU Address → CPLD Mapping Lookup → Physical Address → Memory Access
```

**Timing Requirements:**
- **Mapping lookup:** 1-2 clock cycles (table lookup in CPLD memory)
- **Address calculation:** 1 clock cycle (addition/concatenation)
- **Chip select generation:** 1 clock cycle (decode region)
- **Total overhead:** 3-4 clock cycles

**Performance Impact:**
- **Native L2 access:** No overhead (direct mapping)
- **L3 extended access:** 3-4 clock cycles overhead
- **Acceptable:** Minimal impact for extended memory access

---

## 5. Software Interface

### 5.1 Extended Memory API

**OS-Level API:**
```pascal
// Extended memory information
type
  ExtendedMemoryInfo = record
    RegionCount: Byte;        // Number of 16MB regions
    TotalSizeMB: Word;       // Total memory size in MB
    AvailableMB: Word;       // Available memory in MB
  end;

// Get extended memory information
function ExtendedMemoryGetInfo(var info: ExtendedMemoryInfo): Boolean;

// Map bank to extended memory region
function ExtendedMemoryMapBank(
  bank: Byte;                 // CPU bank number (0x00-0xFF)
  region: Byte;              // Physical region (0-15 for 256MB)
  physicalBank: Byte         // Physical bank in region (0x00-0xFF)
): Boolean;

// Get current bank mapping
function ExtendedMemoryGetBankMapping(
  bank: Byte;
  var region: Byte;
  var physicalBank: Byte
): Boolean;

// Allocate extended memory (returns OSPointer with region info)
function ExtendedMemoryAlloc(
  size: Word;                 // Size in bytes (must be multiple of 64KB)
  var region: Byte;          // Returns region number
  var bank: Byte             // Returns bank number
): Boolean;

// Free extended memory
function ExtendedMemoryFree(region: Byte; bank: Byte): Boolean;
```

### 5.2 OSPointer Extension

**Extended OSPointer:**
```pascal
type
  ExtendedOSPointer = record
    Region: Byte;             // Physical region (0 = L2 native, 1+ = L3 extended)
    Bank: Byte;               // Bank number in region
    Base: Word;               // Base offset in bank
    Length: Word;             // Length in bytes
    Rights: Word;             // Access rights (READ, WRITE, EXEC)
  end;
```

**MemoryGuard Integration:**
- OSPointer includes region information
- Bounds checking includes region validation
- Access validation checks region permissions
- Transparent to user code (OSPointer API unchanged)

### 5.3 Memory Allocation Strategy

**L2 Native Memory (Region 0):**
- **Allocation:** Standard bank allocation (existing PascalOS mechanism)
- **Access:** Direct (no remapping needed)
- **Performance:** Full speed (no overhead)

**L3 Extended Memory (Regions 1+):**
- **Allocation:** Extended memory allocator
- **Access:** Via bank remapping (hardware-assisted)
- **Performance:** Slight overhead (3-4 clock cycles per access)

**Hybrid Allocation:**
- **Kernel/OS:** Prefer L2 native memory (better performance)
- **User processes:** Can use L2 or L3 (OS decides)
- **Large buffers:** Prefer L3 extended memory (more space available)

---

## 6. Use Cases and Benefits

### 6.1 Large Data Buffers

**Use Case:**
- Programs need large buffers (>16MB total)
- Use L3 extended memory for buffers
- Access directly via bank remapping (no copying)

**Example:**
```pascal
var
  largeBuffer: ExtendedOSPointer;
  
begin
  // Allocate 2MB buffer in L3 extended memory
  ExtendedMemoryAlloc(2048 * 1024, region, bank);
  
  // Map bank to access buffer
  ExtendedMemoryMapBank(bank, region, 0);
  
  // Access buffer directly (no copying needed)
  // CPU can access buffer via bank switching
  // ...
end;
```

**Benefit:**
- ✅ **No copying required** - direct access to extended memory
- ✅ **Large capacity** - 128MB+ available
- ✅ **Good performance** - hardware-accelerated access

### 6.2 Multiple Large Processes

**Use Case:**
- Multiple processes, each needing >16MB
- Use L3 extended memory for additional process memory
- Each process can have banks in different regions

**Example:**
```pascal
// Process 1: Banks in Region 0 (L2) and Region 1 (L3)
Process1_Bank1 := 0x01;  // Region 0 (L2 native)
Process1_Bank2 := 0x02;  // Region 1 (L3 extended)

// Process 2: Banks in Region 2 (L3) and Region 3 (L3)
Process2_Bank1 := 0x03;  // Region 2 (L3 extended)
Process2_Bank2 := 0x04;  // Region 3 (L3 extended)

// All processes can run simultaneously
// CPU can access all banks via bank switching
```

**Benefit:**
- ✅ **More processes** - 128MB+ allows many large processes
- ✅ **Better isolation** - processes in different regions
- ✅ **Flexible allocation** - mix L2 and L3 as needed

### 6.3 Memory-Mapped Files

**Use Case:**
- Map large files into extended memory
- Access file data directly via bank remapping
- Efficient for large file operations

**Example:**
```pascal
var
  fileData: ExtendedOSPointer;
  
begin
  // Map 10MB file to L3 extended memory
  ExtendedMemoryMapFile('large.dat', 10 * 1024 * 1024, region, bank);
  
  // Access file data directly (no copying)
  // Process file in chunks via bank switching
  // ...
  
  ExtendedMemoryUnmapFile(region, bank);
end;
```

**Benefit:**
- ✅ **Large files** - 128MB+ allows very large files
- ✅ **Direct access** - no copying to L2 needed
- ✅ **Efficient** - hardware-accelerated access

---

## 7. Comparison: CPLD vs Software-Only

### 7.1 Software-Only Approach (Current)

**Limitations:**
- ❌ **16MB hard limit** - cannot access more than 16MB
- ❌ **No extended memory** - L3 memory not accessible
- ❌ **Limited processes** - constrained by 16MB total

**Current PascalOS:**
- Uses native 16MB address space
- Bank allocation within 16MB
- No extended memory support

### 7.2 CPLD-Enhanced Approach (Proposed)

**Benefits:**
- ✅ **128MB+ accessible** - hardware remapping enables L3 memory
- ✅ **Simultaneous access** - multiple regions accessible at once
- ✅ **Hardware-accelerated** - fast bank remapping
- ✅ **Transparent** - software sees standard bank interface

**Trade-offs:**
- ⚠️ **Hardware cost** - $10-15 per board (MachXO2 CPLD)
- ⚠️ **Design complexity** - CPLD design and verification
- ⚠️ **Slight overhead** - 3-4 clock cycles for L3 access

### 7.3 Cost-Benefit Analysis

**If Extended Memory Needed:**
- ✅ **CPLD is essential** - software cannot access >16MB
- ✅ **High value** - enables 128MB+ systems
- ✅ **Worth the cost** - $10-15 is reasonable for 8x memory capacity

**If Extended Memory Not Needed:**
- ❌ **CPLD not justified** - 16MB is sufficient
- ❌ **Save cost** - $10-15 per board adds up
- ❌ **Simpler design** - no CPLD complexity

**Recommendation:**
- **If targeting 128MB+ systems:** CPLD is **essential** and **high value**
- **If 16MB is sufficient:** CPLD is **not justified** for memory banking alone

---

## 8. Implementation Strategy

### 8.1 Phase 1: Basic Bank Remapping

**Goal:**
- Implement per-bank remapping to L3 extended memory
- Support 128MB (8 regions × 16MB)
- Basic API for bank mapping

**Hardware:**
- CPLD bank mapping table (256 entries)
- Address translation logic
- Chip select generation

**Software:**
- Extended memory API
- Bank mapping functions
- OSPointer extension

### 8.2 Phase 2: Advanced Features

**Goal:**
- Support larger memory (256MB, 512MB, 1GB)
- Memory allocation manager
- Automatic bank mapping

**Hardware:**
- Extended region support (more than 8 regions)
- Larger mapping table if needed

**Software:**
- Memory allocator for L3
- Automatic region selection
- MemoryGuard integration

### 8.3 Phase 3: Optimization

**Goal:**
- Performance optimization
- Caching frequently accessed regions
- DMA support if available

**Hardware:**
- Performance optimizations
- Cache for mapping table
- DMA controller (if resources allow)

**Software:**
- Performance monitoring
- Optimization heuristics
- DMA integration

---

## 9. Recommendations

### 9.1 Primary Justification: Extended Memory Banking

**If Adding MachXO2 CPLD:**
- ✅ **Primary function:** Extended memory banking (L3: 128MB+)
- ✅ **High value:** Enables 8x memory capacity (16MB → 128MB+)
- ✅ **Essential:** Software cannot access >16MB without hardware
- ✅ **Worth the cost:** $10-15 is reasonable for 8x memory

**Secondary Functions (If Resources Allow):**
- Video Controller (if RP2350 not handling video)
- Interrupt Controller (if RP2350 not handling interrupts)
- Other functions (lower priority)

### 9.2 Minimum Viable CPLD

**MachXO2-1200:**
- **Logic:** 1,200 LUTs
- **Memory:** 64 Kbits
- **Extended Memory Banking:** ~500-900 LUTs, ~384 bytes ✅ **FITS**
- **Remaining:** ~300-700 LUTs for other functions

**MachXO2-2000 (Recommended):**
- **Logic:** 2,000 LUTs
- **Memory:** 112 Kbits
- **Extended Memory Banking:** ~500-900 LUTs, ~384 bytes ✅ **FITS**
- **Remaining:** ~1,100-1,500 LUTs for other functions

### 9.3 Decision Framework

**Add MachXO2 CPLD if:**
- ✅ **Extended memory needed** (128MB+ systems)
- ✅ **Multiple large processes** (need >16MB total)
- ✅ **Large data buffers** (need >16MB buffers)
- ✅ **Memory-mapped files** (need >16MB files)

**Skip MachXO2 CPLD if:**
- ❌ **16MB is sufficient** (no need for extended memory)
- ❌ **Simple systems** (text-only, small programs)
- ❌ **Budget is tight** ($10-15 per board is significant)
- ❌ **Complexity concern** (CPLD design is non-trivial)

---

## 10. Conclusion

**Summary:**
If adding a Lattice MachXO2 CPLD to PascalOS, the **primary justification** should be **extended memory banking** - enabling the 65C816 to access L3 memory (128MB+) beyond its native 16MB limit.

**Key Points:**
1. **L1 (64KB):** Native direct access - no CPLD needed
2. **L2 (16MB):** Native 24-bit address space - no CPLD needed
3. **L3 (128MB+):** Extended memory - **CPLD essential** for hardware remapping

**CPLD Function:**
- Acts as **hardware memory controller**
- Provides **per-bank remapping** to L3 extended memory
- Enables **simultaneous access** to multiple memory regions
- **Transparent** to software (standard bank interface)

**Value Assessment:**
- **High Value:** Extended memory banking (primary justification)
- **Essential:** Software cannot access >16MB without hardware
- **Worth the Cost:** $10-15 is reasonable for 8x memory capacity

**Final Recommendation:**
- **If extended memory needed:** CPLD is **essential** and **high value**
- **If 16MB sufficient:** CPLD is **not justified** for memory banking alone
- **Other functions:** Can be handled by RP2350 or are lower priority

---

## 11. References

- **65C816 Architecture:** 24-bit address space, 16MB limit
- **PascalOS Bank Sizing:** `/PascalOS/OSspecification/02_Bank_Sizing.md`
- **Extended Memory Double Banking:** `/PascalOS/docs/AI_Planning/18_Extended_Memory_Double_Banking.md`
- **Lattice MachXO2 Data Sheet:** CPLD specifications
- **Memory Controller Design:** Address translation, bank remapping

---

**End of Analysis**
