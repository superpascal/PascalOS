# Lattice MachXO2 CPLD: RAM-Based Swap Space (L1/L2/L3)

**Version:** 1.0  
**Date:** December 2024  
**Status:** Planning Document

---

## Executive Summary

**Key Insight:** Instead of directly mapping L3 memory into the address space, use L3 as a **RAM-based swap space** - similar to traditional virtual memory, but swapping to RAM instead of disk. The CPLD acts as a **hardware memory management unit (MMU)** that handles page swapping between L2 (active memory) and L3 (swap space).

**Memory Architecture:**
- **L1 Memory (64KB):** Direct access via DBR - no mapping needed
- **L2 Memory (16MB):** Full address space, all banks accessible - **active memory**
- **L3 Memory (128MB+):** RAM-based swap space - **backing store** (like disk, but RAM)

**CPLD Function:**
The MachXO2 CPLD acts as a **hardware MMU** that:
- Tracks which pages are in L2 (active) vs L3 (swapped out)
- Handles page faults (access to page in L3)
- Swaps pages from L3 to L2 when accessed (page-in)
- Swaps pages from L2 to L3 when L2 is full (page-out)
- Provides transparent virtual memory to software

**Benefits:**
- ✅ **Full L2 available** - all 16MB can be used as active memory
- ✅ **L3 as swap** - 128MB+ available as backing store
- ✅ **Hardware-accelerated** - CPLD handles swapping automatically
- ✅ **Transparent** - software sees standard 16MB address space
- ✅ **No disk I/O** - swapping to RAM is much faster than disk

**Recommendation:**
- ✅ **High Value:** RAM-based swap space is excellent use of CPLD
- ✅ **Better than direct mapping:** More flexible, better memory utilization
- ✅ **Educational value:** Teaches virtual memory concepts with RAM swap

---

## 1. Memory Architecture Overview

### 1.1 Three-Tier Memory Model

**L1 Memory (64KB - Direct Access):**
```
CPU Register Access:
- DBR (Data Bank Register): Currently visible 64KB bank
- PBR (Program Bank Register): Currently executing code bank
- Direct addressing: 16-bit offset within current bank
- No mapping needed - direct access
```

**L2 Memory (16MB - Active Memory):**
```
CPU Address Space:
- 256 banks × 64KB = 16MB total
- All banks accessible via bank switching
- This is the "active" memory - pages currently in use
- CPLD maps these banks to physical L2 RAM or swapped-in L3 pages
```

**L3 Memory (128MB+ - Swap Space):**
```
RAM-Based Swap Space:
- Physical RAM: 128MB, 256MB, 512MB, or more
- Used as backing store for swapped-out pages
- Pages swapped from L2 to L3 when L2 is full
- Pages swapped from L3 to L2 when accessed (page fault)
- Like disk swap, but much faster (RAM vs disk)
```

### 1.2 Virtual Memory Model

**Concept:**
- **Virtual Address Space:** 16MB (L2) - what software sees
- **Physical Memory:** 16MB (L2) + 128MB+ (L3) - actual RAM
- **Page Size:** 64KB (one bank = one page)
- **Total Virtual Memory:** 16MB + 128MB+ = 144MB+ virtual address space

**Page States:**
- **In L2 (Active):** Page is in L2 RAM, directly accessible
- **In L3 (Swapped Out):** Page is in L3 swap space, not accessible
- **Not Allocated:** Page doesn't exist yet (lazy allocation)

**CPLD Page Table:**
- Tracks which pages are in L2 vs L3
- Maps virtual bank numbers to physical locations
- Handles page faults automatically

---

## 2. CPLD Hardware MMU Design

### 2.1 Page Table Structure

**Page Table Entry (PTE):**
```
Each of 256 banks has a PTE:
  Bit 0-7:   Physical Bank in L2 (if in L2)
  Bit 8-15:  Physical Bank in L3 (if in L3)
  Bit 16:    Present bit (1 = in L2, 0 = in L3 or not allocated)
  Bit 17:    Dirty bit (1 = modified, 0 = clean)
  Bit 18:    Accessed bit (1 = recently accessed, 0 = not accessed)
  Bit 19-23: Reserved for future use
```

**Page Table Location:**
- Stored in CPLD internal memory or external register file
- 256 entries × 24 bits = 6,144 bits = 768 bytes
- MachXO2-2000 has 112 Kbits memory ✅ **FITS** (plenty of room)

**Page Table Access:**
- CPLD reads PTE on every memory access
- Determines if page is in L2 or L3
- Handles page fault if page not in L2

### 2.2 Address Translation

**CPU Address:**
```
CPU Address: [Bank (8 bits), Offset (16 bits)]
```

**CPLD Translation:**
```
1. Read PTE for Bank number
2. Check Present bit:
   - If Present = 1: Page is in L2
     → Use Physical Bank from PTE
     → Access L2 RAM directly
   - If Present = 0: Page is in L3 or not allocated
     → Generate page fault
     → CPLD triggers page-in operation
```

**Page-In Operation (Hardware-Assisted):**
```
1. CPLD generates page fault interrupt
2. OS page fault handler:
   a. Find free bank in L2 (or evict one)
   b. Read page from L3 swap space
   c. Write page to L2
   d. Update PTE (set Present=1, update Physical Bank)
3. Retry memory access
```

**Page-Out Operation (OS-Controlled):**
```
1. OS decides to evict page from L2
2. OS writes page to L3 swap space
3. OS updates PTE (set Present=0, update L3 Physical Bank)
4. OS frees L2 bank
```

### 2.3 Hardware Page Fault Handling

**CPLD Page Fault Detection:**
```
On memory access:
1. CPLD reads PTE for Bank
2. If Present = 0:
   - CPLD generates page fault interrupt (NMI or IRQ)
   - CPLD stores faulting address in register
   - CPU jumps to page fault handler
```

**Page Fault Handler (OS):**
```pascal
procedure PageFaultHandler(faultingBank: Byte);
var
  freeBank: Byte;
  l3Bank: Byte;
begin
  // Find free bank in L2 (or evict one)
  freeBank := FindFreeBankInL2;
  if freeBank = $FF then
    freeBank := EvictPageFromL2;  // Select page to evict
  
  // Read page from L3 swap space
  l3Bank := GetL3BankForVirtualBank(faultingBank);
  CopyPageFromL3ToL2(l3Bank, freeBank);
  
  // Update PTE
  UpdatePTE(faultingBank, freeBank, Present := True);
  
  // Retry memory access (CPU will retry automatically)
end;
```

### 2.4 Simultaneous L1/L2 Access

**Key Feature:**
- **L1 (64KB):** Direct access via DBR - no mapping, no swap
- **L2 (16MB):** Virtual address space - pages swapped in/out
- **L3 (128MB+):** Swap space - backing store

**L1 Access (No Swap):**
```
CPU accesses via DBR:
- DBR = 0x01 → Access Bank 0x01 directly
- No page table lookup needed
- No swap possible (L1 is always in L2)
- Fastest access (no overhead)
```

**L2 Access (With Swap):**
```
CPU accesses via bank switching:
- Set DBR = 0x02 → Access Bank 0x02
- CPLD checks PTE for Bank 0x02
- If Present = 1: Access L2 directly
- If Present = 0: Page fault, swap in from L3
```

**L3 Access (Swap Operations Only):**
```
OS accesses L3 for swap operations:
- Read page from L3 → Write to L2 (page-in)
- Read page from L2 → Write to L3 (page-out)
- Direct access to L3 via CPLD swap registers
```

---

## 3. CPLD Implementation Details

### 3.1 MachXO2 Resource Requirements

**Page Table:**
- **256 entries** × 24 bits = 6,144 bits = 768 bytes
- **MachXO2-2000:** 112 Kbits memory ✅ **FITS** (plenty of room)
- **MachXO2-1200:** 64 Kbits memory ✅ **FITS** (sufficient)

**Address Translation Logic:**
- **PTE lookup:** ~100-200 LUTs (bank number → PTE index)
- **Present bit check:** ~50-100 LUTs (check if page in L2)
- **Address calculation:** ~200-300 LUTs (physical bank + offset)
- **Page fault generation:** ~50-100 LUTs (interrupt generation)
- **Total:** ~400-700 LUTs

**Swap Control Logic:**
- **Page-in control:** ~100-200 LUTs (DMA-like transfer control)
- **Page-out control:** ~100-200 LUTs (DMA-like transfer control)
- **Swap register interface:** ~50-100 LUTs (I/O registers)
- **Total:** ~250-500 LUTs

**Total CPLD Resources:**
- **Logic:** ~650-1,200 LUTs
- **Memory:** ~768 bytes (page table)
- **I/O Pins:** ~30-40 pins (address bus, data bus, control signals)

**MachXO2-2000 Capacity:**
- **Available:** 2,000 LUTs, 112 Kbits memory
- **Used:** ~650-1,200 LUTs, ~768 bytes memory
- **Remaining:** ~800-1,350 LUTs, ~13 Kbytes memory
- ✅ **PLENTY OF ROOM** for additional functions if needed

### 3.2 I/O Interface

**Memory-Mapped I/O Registers:**
```
$DF00: MMU_CTRL_REG       - MMU control register
$DF01: MMU_PTE_SEL        - Page table entry select (which bank)
$DF02: MMU_PTE_DATA       - Page table entry data (read/write)
$DF03: MMU_PTE_WRITE      - Write PTE (triggers update)
$DF04: MMU_FAULT_ADDR     - Page fault address (read-only)
$DF05: MMU_FAULT_BANK     - Page fault bank (read-only)
$DF06: MMU_SWAP_CTRL      - Swap control register
$DF07: MMU_SWAP_SRC       - Swap source (L2 bank or L3 bank)
$DF08: MMU_SWAP_DST       - Swap destination (L2 bank or L3 bank)
$DF09: MMU_SWAP_START     - Start swap operation
$DF0A: MMU_SWAP_STATUS    - Swap status (read-only)
$DF0B: MMU_L3_REGION      - L3 region select (for swap operations)
$DF0C: MMU_L3_BANK        - L3 bank select (for swap operations)
```

**Usage:**
```pascal
// Read PTE for Bank 0x02
OutPort($DF01, $02);           // Select bank 0x02
pte := InPort($DF02);          // Read PTE

// Write PTE for Bank 0x02
OutPort($DF01, $02);           // Select bank 0x02
OutPort($DF02, pte);           // Write PTE data
OutPort($DF03, $01);           // Write PTE (triggers update)

// Swap page from L3 to L2
OutPort($DF06, SWAP_PAGE_IN);  // Set swap direction
OutPort($DF07, l3Bank);        // Source: L3 bank
OutPort($DF08, l2Bank);        // Destination: L2 bank
OutPort($DF09, $01);           // Start swap operation
// Wait for swap to complete...
status := InPort($DF0A);       // Read swap status
```

### 3.3 Address Translation Timing

**Critical Path:**
```
CPU Address → CPLD PTE Lookup → Present Check → Physical Address → Memory Access
```

**Timing Requirements:**
- **PTE lookup:** 1-2 clock cycles (table lookup in CPLD memory)
- **Present bit check:** 1 clock cycle (bit test)
- **Address calculation:** 1 clock cycle (physical bank + offset)
- **Total overhead (L2 hit):** 3-4 clock cycles

**Page Fault Overhead:**
- **Page fault detection:** 3-4 clock cycles (same as L2 hit)
- **Page fault interrupt:** 10-20 clock cycles (interrupt overhead)
- **Page-in operation:** 10,000-20,000 clock cycles (64KB copy)
- **Total page fault:** ~10,000-20,000 clock cycles (~0.7-1.4 ms at 14MHz)

**Performance Impact:**
- **L2 hit (page in L2):** 3-4 clock cycles overhead (minimal)
- **L2 miss (page in L3):** ~10,000-20,000 clock cycles (significant, but acceptable for swap)

---

## 4. Software Interface

### 4.1 Virtual Memory API

**OS-Level API:**
```pascal
// Virtual memory information
type
  VirtualMemoryInfo = record
    L2SizeMB: Word;            // L2 active memory size (16MB)
    L3SizeMB: Word;             // L3 swap space size (128MB+)
    TotalVirtualMB: Word;       // Total virtual memory (L2 + L3)
    FreeL2MB: Word;             // Free L2 memory
    FreeL3MB: Word;              // Free L3 swap space
    PagesInL2: Word;             // Number of pages in L2
    PagesInL3: Word;             // Number of pages in L3
  end;

// Get virtual memory information
function VirtualMemoryGetInfo(var info: VirtualMemoryInfo): Boolean;

// Allocate virtual memory (may be in L2 or L3)
function VirtualMemoryAlloc(
  size: Word;                    // Size in bytes (must be multiple of 64KB)
  var bank: Byte                 // Returns virtual bank number
): Boolean;

// Free virtual memory
function VirtualMemoryFree(bank: Byte): Boolean;

// Force page to be in L2 (swap in if needed)
function VirtualMemoryPageIn(bank: Byte): Boolean;

// Force page to be swapped out to L3
function VirtualMemoryPageOut(bank: Byte): Boolean;

// Get page status
function VirtualMemoryGetPageStatus(
  bank: Byte;
  var inL2: Boolean;
  var inL3: Boolean
): Boolean;
```

### 4.2 OSPointer Extension

**Virtual OSPointer:**
```pascal
type
  VirtualOSPointer = record
    VirtualBank: Byte;           // Virtual bank number (0x00-0xFF)
    Base: Word;                  // Base offset in bank
    Length: Word;                // Length in bytes
    Rights: Word;                // Access rights (READ, WRITE, EXEC)
    // Note: Physical location (L2 or L3) is managed by CPLD/OS
  end;
```

**MemoryGuard Integration:**
- OSPointer uses virtual bank numbers
- CPLD handles physical location (L2 or L3)
- Bounds checking uses virtual addresses
- Page faults handled automatically by CPLD

### 4.3 Page Replacement Strategy

**Page Replacement Algorithms:**
- **LRU (Least Recently Used):** Swap out least recently used page
- **FIFO (First In First Out):** Swap out oldest page
- **Clock Algorithm:** Circular buffer with reference bits

**OS Page Replacement:**
```pascal
function EvictPageFromL2: Byte;
var
  victimBank: Byte;
begin
  // Select page to evict (LRU, FIFO, or Clock algorithm)
  victimBank := SelectVictimPage;
  
  // Write page to L3 swap space
  WritePageToL3(victimBank);
  
  // Update PTE (set Present=0)
  UpdatePTE(victimBank, Present := False);
  
  // Return freed bank
  Result := victimBank;
end;
```

---

## 5. Use Cases and Benefits

### 5.1 Large Virtual Address Space

**Use Case:**
- Programs need more than 16MB virtual memory
- Use L3 as swap space to provide 144MB+ virtual address space
- Pages swapped in/out automatically by CPLD

**Example:**
```pascal
var
  largeBuffer: VirtualOSPointer;
  
begin
  // Allocate 32MB virtual memory (more than L2's 16MB)
  VirtualMemoryAlloc(32 * 1024 * 1024, bank);
  
  // Access buffer - CPLD handles page faults automatically
  // Pages swapped in from L3 as needed
  // ...
end;
```

**Benefit:**
- ✅ **Large virtual memory** - 144MB+ virtual address space
- ✅ **Automatic swapping** - CPLD handles page faults
- ✅ **Transparent** - software sees standard 16MB address space

### 5.2 Multiple Large Processes

**Use Case:**
- Multiple processes, each needing >16MB
- Use L3 swap space to provide virtual memory for all processes
- Pages swapped in/out as processes run

**Example:**
```pascal
// Process 1: 32MB virtual memory
Process1_Bank1 := AllocateVirtualBank;  // May be in L2 or L3
Process1_Bank2 := AllocateVirtualBank;  // May be in L2 or L3
// ...

// Process 2: 32MB virtual memory
Process2_Bank1 := AllocateVirtualBank;  // May be in L2 or L3
Process2_Bank2 := AllocateVirtualBank;  // May be in L2 or L3
// ...

// All processes can run simultaneously
// CPLD swaps pages in/out as needed
```

**Benefit:**
- ✅ **More processes** - 144MB+ virtual memory allows many large processes
- ✅ **Automatic management** - CPLD handles swapping
- ✅ **Better utilization** - L2 used efficiently, L3 as backing store

### 5.3 Memory Overcommitment

**Use Case:**
- Allocate more virtual memory than physical L2 RAM
- Use L3 swap space to provide virtual memory
- Pages swapped in/out as needed

**Example:**
```pascal
// Allocate 64MB virtual memory (but only 16MB L2 RAM)
// L3 swap space provides backing store
VirtualMemoryAlloc(64 * 1024 * 1024, bank);

// Access memory - CPLD swaps pages in/out automatically
// Some pages in L2, some in L3
// ...
```

**Benefit:**
- ✅ **Memory overcommitment** - allocate more than physical RAM
- ✅ **Efficient use** - L2 used for active pages, L3 for inactive
- ✅ **Automatic** - CPLD handles swapping transparently

---

## 6. Comparison: RAM Swap vs Direct Mapping

### 6.1 Direct Mapping Approach (Previous)

**Architecture:**
- L3 memory directly mapped into address space
- Per-bank remapping to L3 regions
- CPU can access L3 directly (with remapping overhead)

**Limitations:**
- ❌ **Complex mapping** - 256 banks × multiple regions
- ❌ **Limited flexibility** - fixed mapping
- ❌ **No virtual memory** - no swap, no overcommitment

### 6.2 RAM Swap Approach (Proposed)

**Architecture:**
- L2 is active memory (16MB)
- L3 is swap space (128MB+)
- CPLD handles page swapping automatically

**Benefits:**
- ✅ **Full L2 available** - all 16MB can be used as active memory
- ✅ **Virtual memory** - 144MB+ virtual address space
- ✅ **Automatic swapping** - CPLD handles page faults
- ✅ **Memory overcommitment** - allocate more than physical RAM
- ✅ **Better utilization** - L2 for active pages, L3 for inactive

**Trade-offs:**
- ⚠️ **Page fault overhead** - ~10,000-20,000 cycles per page fault
- ⚠️ **Swap operations** - slower than direct access
- ⚠️ **Complexity** - page table, page replacement, etc.

### 6.3 Recommendation

**RAM Swap Approach is Better:**
- ✅ **More flexible** - virtual memory, overcommitment
- ✅ **Better utilization** - L2 for active, L3 for inactive
- ✅ **Educational value** - teaches virtual memory concepts
- ✅ **Full L2 available** - all 16MB can be active memory

**Use Direct Mapping if:**
- ❌ Need direct access to L3 (no swap overhead)
- ❌ Simple use case (no virtual memory needed)
- ❌ Performance critical (cannot tolerate page faults)

---

## 7. Implementation Strategy

### 7.1 Phase 1: Basic Page Table

**Goal:**
- Implement page table in CPLD
- Track which pages are in L2 vs L3
- Handle page faults (generate interrupt)

**Hardware:**
- CPLD page table (256 entries)
- PTE lookup logic
- Page fault generation

**Software:**
- Page fault handler
- Basic page-in operation
- PTE update functions

### 7.2 Phase 2: Hardware-Assisted Swapping

**Goal:**
- CPLD handles page swapping (DMA-like)
- Automatic page-in on page fault
- Page-out on eviction

**Hardware:**
- Swap control logic
- DMA-like transfer control
- Swap status registers

**Software:**
- Page replacement algorithm
- Swap coordination
- Memory allocation manager

### 7.3 Phase 3: Optimization

**Goal:**
- Performance optimization
- Prefetching (swap in pages before needed)
- Caching (keep frequently accessed pages in L2)

**Hardware:**
- Prefetch logic
- Cache for frequently accessed pages

**Software:**
- Prefetch heuristics
- Cache management
- Performance monitoring

---

## 8. Recommendations

### 8.1 Primary Justification: RAM-Based Swap Space

**If Adding MachXO2 CPLD:**
- ✅ **Primary function:** RAM-based swap space (L3 as backing store)
- ✅ **High value:** Enables virtual memory, memory overcommitment
- ✅ **Educational value:** Teaches virtual memory concepts
- ✅ **Full L2 available:** All 16MB can be active memory

**Benefits:**
- ✅ **144MB+ virtual memory** (16MB L2 + 128MB+ L3)
- ✅ **Automatic swapping** (CPLD handles page faults)
- ✅ **Memory overcommitment** (allocate more than physical RAM)
- ✅ **Better utilization** (L2 for active, L3 for inactive)

### 8.2 Minimum Viable CPLD

**MachXO2-1200:**
- **Logic:** 1,200 LUTs
- **Memory:** 64 Kbits
- **RAM Swap:** ~650-1,200 LUTs, ~768 bytes ✅ **FITS**
- **Remaining:** ~0-550 LUTs (tight, but workable)

**MachXO2-2000 (Recommended):**
- **Logic:** 2,000 LUTs
- **Memory:** 112 Kbits
- **RAM Swap:** ~650-1,200 LUTs, ~768 bytes ✅ **FITS**
- **Remaining:** ~800-1,350 LUTs (plenty of room)

### 8.3 Decision Framework

**Add MachXO2 CPLD if:**
- ✅ **Virtual memory needed** (more than 16MB virtual address space)
- ✅ **Memory overcommitment** (allocate more than physical RAM)
- ✅ **Multiple large processes** (need >16MB total)
- ✅ **Educational value** (teach virtual memory concepts)

**Skip MachXO2 CPLD if:**
- ❌ **16MB is sufficient** (no need for virtual memory)
- ❌ **Simple systems** (text-only, small programs)
- ❌ **Budget is tight** ($10-15 per board is significant)
- ❌ **Performance critical** (cannot tolerate page fault overhead)

---

## 9. Conclusion

**Summary:**
Using L3 memory as a **RAM-based swap space** is an excellent use of the MachXO2 CPLD. The CPLD acts as a **hardware MMU** that provides virtual memory with automatic page swapping.

**Key Points:**
1. **L1 (64KB):** Direct access - no mapping, no swap
2. **L2 (16MB):** Active memory - pages currently in use
3. **L3 (128MB+):** Swap space - backing store for swapped-out pages

**CPLD Function:**
- Acts as **hardware MMU**
- Tracks page locations (L2 vs L3)
- Handles page faults automatically
- Swaps pages in/out transparently

**Value Assessment:**
- **High Value:** Virtual memory, memory overcommitment
- **Educational Value:** Teaches virtual memory concepts
- **Full L2 Available:** All 16MB can be active memory
- **Worth the Cost:** $10-15 is reasonable for virtual memory support

**Final Recommendation:**
- **If virtual memory needed:** CPLD is **essential** and **high value**
- **If 16MB sufficient:** CPLD is **not justified** for swap space alone
- **RAM swap is better than direct mapping:** More flexible, better utilization

---

## 10. References

- **65C816 Architecture:** 24-bit address space, 16MB limit
- **Virtual Memory Concepts:** Paging, page swapping, page faults
- **PascalOS Bank Sizing:** `/PascalOS/OSspecification/02_Bank_Sizing.md`
- **Extended Memory Banking:** `/PascalOS/docs/AI_Planning/28_MachXO2_Extended_Memory_Banking.md`
- **Lattice MachXO2 Data Sheet:** CPLD specifications

---

**End of Analysis**
