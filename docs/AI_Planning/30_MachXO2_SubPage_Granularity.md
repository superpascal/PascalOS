# Lattice MachXO2 CPLD: Sub-Page Granularity for RAM Swap

**Version:** 1.0  
**Date:** December 2024  
**Status:** Planning Document

---

## Executive Summary

**Key Question:** Can an L2 bank (64KB) be subdivided into smaller blocks (e.g., 4KB, 8KB, 16KB) that can be individually swapped out to L3?

**Answer:** **YES** - This is technically feasible and provides significant benefits, but adds complexity. The CPLD can track sub-pages within each 64KB bank and swap them independently.

**Benefits:**
- ✅ **Finer granularity** - Swap only what's needed (4KB vs 64KB)
- ✅ **Less wasted memory** - Don't swap entire 64KB if only 4KB is needed
- ✅ **Better memory utilization** - More efficient use of L2 active memory
- ✅ **Reduced swap overhead** - Swap smaller chunks (faster)

**Trade-offs:**
- ⚠️ **More complex page table** - Need to track sub-pages per bank
- ⚠️ **More page faults** - More granular = more frequent faults
- ⚠️ **More CPLD resources** - Larger page table, more logic
- ⚠️ **More complex software** - Sub-page management in OS

**Recommendation:**
- ✅ **4KB or 8KB pages** are good compromise (balance granularity vs complexity)
- ✅ **16KB pages** are simpler but less granular
- ⚠️ **64KB pages** (bank-level) are simplest but least efficient

---

## 1. Sub-Page Architecture Overview

### 1.1 Current Design (Bank-Level Swapping)

**Current Approach:**
- **Page Size:** 64KB (one bank = one page)
- **Swap Unit:** Entire 64KB bank
- **Page Table:** 256 entries (one per bank)

**Limitations:**
- ❌ **Coarse granularity** - Must swap entire 64KB even if only 4KB is needed
- ❌ **Wasted memory** - If only 4KB of a bank is used, still swap entire 64KB
- ❌ **Inefficient** - Large swap operations for small memory needs

### 1.2 Proposed Design (Sub-Page Swapping)

**Proposed Approach:**
- **Page Size:** 4KB, 8KB, or 16KB (sub-pages within 64KB bank)
- **Swap Unit:** Individual sub-pages
- **Page Table:** 256 banks × N sub-pages per bank = 256N entries

**Benefits:**
- ✅ **Finer granularity** - Swap only needed sub-pages
- ✅ **Better utilization** - More efficient use of L2 memory
- ✅ **Faster swaps** - Smaller swap operations (4KB vs 64KB)

**Example:**
```
64KB Bank divided into 16 × 4KB sub-pages:
  Sub-page 0:  0x0000-0x0FFF (4KB)
  Sub-page 1:  0x1000-0x1FFF (4KB)
  Sub-page 2:  0x2000-0x2FFF (4KB)
  ...
  Sub-page 15: 0xF000-0xFFFF (4KB)

Each sub-page can be independently:
  - In L2 (active)
  - In L3 (swapped out)
  - Not allocated
```

---

## 2. Page Size Options

### 2.1 4KB Pages (Recommended)

**Architecture:**
- **Pages per Bank:** 16 sub-pages (64KB ÷ 4KB = 16)
- **Total Pages:** 256 banks × 16 = 4,096 pages
- **Page Table Size:** 4,096 entries × 24 bits = 98,304 bits = 12,288 bytes

**Benefits:**
- ✅ **Fine granularity** - Swap only 4KB at a time
- ✅ **Minimal waste** - Very little internal fragmentation
- ✅ **Standard size** - Matches modern systems (x86, ARM)

**Trade-offs:**
- ⚠️ **Large page table** - 12KB (fits in MachXO2-2000: 112 Kbits)
- ⚠️ **More page faults** - 16x more potential faults per bank
- ⚠️ **More complex** - More entries to manage

**CPLD Resources:**
- **Page Table:** 12,288 bytes (fits in MachXO2-2000: 112 Kbits = 14 KB)
- **Logic:** ~800-1,500 LUTs (sub-page lookup, address calculation)
- ✅ **FITS** in MachXO2-2000

### 2.2 8KB Pages

**Architecture:**
- **Pages per Bank:** 8 sub-pages (64KB ÷ 8KB = 8)
- **Total Pages:** 256 banks × 8 = 2,048 pages
- **Page Table Size:** 2,048 entries × 24 bits = 49,152 bits = 6,144 bytes

**Benefits:**
- ✅ **Good granularity** - Swap 8KB at a time (reasonable)
- ✅ **Smaller page table** - 6KB (half of 4KB)
- ✅ **Matches OS-9** - OS-9 Level 2 used 8KB pages

**Trade-offs:**
- ⚠️ **Less granular** - 2x larger than 4KB
- ⚠️ **More waste** - Slightly more internal fragmentation

**CPLD Resources:**
- **Page Table:** 6,144 bytes (fits easily)
- **Logic:** ~700-1,200 LUTs
- ✅ **FITS** easily in MachXO2-2000

### 2.3 16KB Pages

**Architecture:**
- **Pages per Bank:** 4 sub-pages (64KB ÷ 16KB = 4)
- **Total Pages:** 256 banks × 4 = 1,024 pages
- **Page Table Size:** 1,024 entries × 24 bits = 24,576 bits = 3,072 bytes

**Benefits:**
- ✅ **Simpler** - Fewer pages to manage
- ✅ **Smaller page table** - 3KB (quarter of 4KB)
- ✅ **Faster lookups** - Fewer entries to search

**Trade-offs:**
- ⚠️ **Less granular** - 4x larger than 4KB
- ⚠️ **More waste** - More internal fragmentation

**CPLD Resources:**
- **Page Table:** 3,072 bytes (fits easily)
- **Logic:** ~600-1,000 LUTs
- ✅ **FITS** easily in MachXO2-2000

### 2.4 Comparison

| Page Size | Pages/Bank | Total Pages | Page Table | Granularity | Complexity |
|-----------|------------|-------------|------------|-------------|------------|
| **4KB**   | 16         | 4,096       | 12 KB      | ⭐⭐⭐ Best  | ⚠️ High    |
| **8KB**   | 8          | 2,048       | 6 KB       | ⭐⭐ Good   | ⭐ Medium  |
| **16KB**  | 4          | 1,024       | 3 KB       | ⭐ Fair     | ⭐⭐ Low   |
| **64KB**  | 1          | 256         | 768 bytes  | ❌ Poor     | ⭐⭐⭐ Simplest |

**Recommendation:**
- **4KB** if fine granularity is critical and CPLD resources allow
- **8KB** is good compromise (recommended)
- **16KB** if simplicity is more important than granularity

---

## 3. CPLD Hardware Design

### 3.1 Sub-Page Page Table Structure

**Page Table Entry (PTE) for Sub-Pages:**
```
Each sub-page has a PTE:
  Bit 0-7:   Physical Bank in L2 (if in L2)
  Bit 8-15:  Physical Bank in L3 (if in L3)
  Bit 16-19: Sub-page offset in L2 bank (0-15 for 4KB pages)
  Bit 20-23: Sub-page offset in L3 bank (0-15 for 4KB pages)
  Bit 24:    Present bit (1 = in L2, 0 = in L3 or not allocated)
  Bit 25:    Dirty bit (1 = modified, 0 = clean)
  Bit 26:    Accessed bit (1 = recently accessed, 0 = not accessed)
  Bit 27-31: Reserved for future use
```

**Page Table Organization:**
```
For 4KB pages (16 sub-pages per bank):
  Bank 0x00: PTE[0] to PTE[15]  (16 entries)
  Bank 0x01: PTE[16] to PTE[31] (16 entries)
  ...
  Bank 0xFF: PTE[4080] to PTE[4095] (16 entries)

Total: 4,096 PTEs
```

**Address Calculation:**
```
PTE Index = (Bank Number × PagesPerBank) + SubPageNumber
SubPageNumber = (Offset >> 12) for 4KB pages
                (Offset >> 13) for 8KB pages
                (Offset >> 14) for 16KB pages
```

### 3.2 Address Translation

**CPU Address:**
```
CPU Address: [Bank (8 bits), Offset (16 bits)]
```

**CPLD Translation (4KB pages example):**
```
1. Extract sub-page number: SubPage = Offset >> 12 (bits 12-15)
2. Calculate PTE index: PTEIndex = (Bank × 16) + SubPage
3. Read PTE for PTEIndex
4. Check Present bit:
   - If Present = 1: Sub-page is in L2
     → Use Physical Bank + Sub-page offset from PTE
     → Access L2 RAM directly
   - If Present = 0: Sub-page is in L3 or not allocated
     → Generate page fault
     → CPLD triggers page-in operation
```

**Physical Address Calculation:**
```
If Present = 1 (in L2):
  Physical Address = (L2Bank << 16) | (L2SubPage << 12) | (Offset & 0xFFF)

If Present = 0 (in L3):
  Physical Address = (L3Region << 24) | (L3Bank << 16) | (L3SubPage << 12) | (Offset & 0xFFF)
```

### 3.3 Sub-Page Swap Operations

**Page-In Operation (4KB sub-page):**
```
1. CPLD generates page fault interrupt
2. OS page fault handler:
   a. Find free 4KB slot in L2 (or evict one)
   b. Read 4KB sub-page from L3 swap space
   c. Write 4KB sub-page to L2
   d. Update PTE (set Present=1, update Physical Bank + Sub-page offset)
3. Retry memory access
```

**Page-Out Operation (4KB sub-page):**
```
1. OS decides to evict sub-page from L2
2. OS writes 4KB sub-page to L3 swap space
3. OS updates PTE (set Present=0, update L3 Physical Bank + Sub-page offset)
4. OS frees 4KB slot in L2
```

**Swap Performance:**
- **4KB swap:** ~1,000-2,000 clock cycles (~0.07-0.14 ms at 14MHz)
- **8KB swap:** ~2,000-4,000 clock cycles (~0.14-0.29 ms at 14MHz)
- **16KB swap:** ~4,000-8,000 clock cycles (~0.29-0.57 ms at 14MHz)
- **64KB swap:** ~10,000-20,000 clock cycles (~0.7-1.4 ms at 14MHz)

**Benefit:** Smaller pages = faster swaps!

---

## 4. CPLD Resource Requirements

### 4.1 Page Table Size

**4KB Pages:**
- **Entries:** 4,096
- **Size:** 4,096 × 32 bits = 131,072 bits = 16,384 bytes = 16 KB
- **MachXO2-2000:** 112 Kbits = 14 KB ❌ **TOO LARGE!**
- **MachXO2-4000:** 240 Kbits = 30 KB ✅ **FITS**

**8KB Pages:**
- **Entries:** 2,048
- **Size:** 2,048 × 32 bits = 65,536 bits = 8,192 bytes = 8 KB
- **MachXO2-2000:** 112 Kbits = 14 KB ✅ **FITS**

**16KB Pages:**
- **Entries:** 1,024
- **Size:** 1,024 × 32 bits = 32,768 bits = 4,096 bytes = 4 KB
- **MachXO2-2000:** 112 Kbits = 14 KB ✅ **FITS** easily

**64KB Pages (Bank-Level):**
- **Entries:** 256
- **Size:** 256 × 24 bits = 6,144 bits = 768 bytes
- **MachXO2-2000:** 112 Kbits = 14 KB ✅ **FITS** easily

### 4.2 Logic Requirements

**Sub-Page Lookup:**
- **Sub-page extraction:** ~50-100 LUTs (extract bits from offset)
- **PTE index calculation:** ~100-200 LUTs (Bank × PagesPerBank + SubPage)
- **PTE lookup:** ~200-400 LUTs (table lookup)
- **Address calculation:** ~200-300 LUTs (physical address generation)
- **Total:** ~550-1,000 LUTs

**Swap Control:**
- **Page-in control:** ~100-200 LUTs
- **Page-out control:** ~100-200 LUTs
- **Swap register interface:** ~50-100 LUTs
- **Total:** ~250-500 LUTs

**Total Logic:**
- **4KB pages:** ~800-1,500 LUTs
- **8KB pages:** ~800-1,500 LUTs (same logic, different constants)
- **16KB pages:** ~800-1,500 LUTs (same logic, different constants)
- **64KB pages:** ~650-1,200 LUTs (simpler, no sub-page logic)

### 4.3 Resource Summary

| Page Size | Page Table | Logic (LUTs) | MachXO2-2000 | MachXO2-4000 |
|-----------|------------|--------------|--------------|--------------|
| **4KB**   | 16 KB      | 800-1,500    | ❌ Too large | ✅ FITS      |
| **8KB**   | 8 KB       | 800-1,500    | ✅ FITS      | ✅ FITS      |
| **16KB**  | 4 KB       | 800-1,500    | ✅ FITS      | ✅ FITS      |
| **64KB**  | 768 bytes  | 650-1,200    | ✅ FITS      | ✅ FITS      |

**Recommendation:**
- **MachXO2-2000:** Use **8KB or 16KB** pages (4KB too large)
- **MachXO2-4000:** Can use **4KB** pages if fine granularity needed

---

## 5. Software Interface

### 5.1 Sub-Page API

**OS-Level API:**
```pascal
// Sub-page information
type
  SubPageInfo = record
    PageSize: Word;             // 4KB, 8KB, or 16KB
    PagesPerBank: Byte;         // 16, 8, or 4
    TotalPages: Word;           // 4,096, 2,048, or 1,024
  end;

// Get sub-page information
function SubPageGetInfo(var info: SubPageInfo): Boolean;

// Allocate virtual memory (sub-page granularity)
function VirtualMemoryAllocSubPage(
  size: Word;                    // Size in bytes (rounded up to page size)
  var bank: Byte;                // Returns virtual bank number
  var subPage: Byte              // Returns sub-page number within bank
): Boolean;

// Get sub-page status
function VirtualMemoryGetSubPageStatus(
  bank: Byte;
  subPage: Byte;
  var inL2: Boolean;
  var inL3: Boolean
): Boolean;

// Force sub-page to be in L2 (swap in if needed)
function VirtualMemorySubPageIn(bank: Byte; subPage: Byte): Boolean;

// Force sub-page to be swapped out to L3
function VirtualMemorySubPageOut(bank: Byte; subPage: Byte): Boolean;
```

### 5.2 OSPointer Extension

**Sub-Page OSPointer:**
```pascal
type
  SubPageOSPointer = record
    VirtualBank: Byte;           // Virtual bank number (0x00-0xFF)
    SubPage: Byte;               // Sub-page number within bank (0-15 for 4KB)
    Base: Word;                  // Base offset within sub-page
    Length: Word;                // Length in bytes
    Rights: Word;                // Access rights (READ, WRITE, EXEC)
  end;
```

**MemoryGuard Integration:**
- OSPointer uses virtual bank + sub-page numbers
- CPLD handles physical location (L2 or L3)
- Bounds checking uses virtual addresses
- Page faults handled automatically by CPLD

---

## 6. Use Cases and Benefits

### 6.1 Fine-Grained Memory Management

**Use Case:**
- Process needs 8KB of memory
- With 64KB pages: Must allocate entire 64KB bank (56KB wasted)
- With 4KB pages: Allocate 2 × 4KB pages (no waste)

**Example:**
```pascal
// Allocate 8KB virtual memory
VirtualMemoryAllocSubPage(8192, bank, subPage);

// With 4KB pages: Uses 2 sub-pages (8KB total, no waste)
// With 64KB pages: Uses 1 bank (64KB total, 56KB wasted)
```

**Benefit:**
- ✅ **Less waste** - Allocate only what's needed
- ✅ **Better utilization** - More efficient use of L2 memory

### 6.2 Partial Bank Swapping

**Use Case:**
- Bank has 4KB active, 60KB inactive
- With 64KB pages: Must swap entire 64KB (including active 4KB)
- With 4KB pages: Swap only inactive 60KB (keep active 4KB in L2)

**Example:**
```pascal
// Bank 0x02 has:
//   Sub-page 0: Active (4KB) - keep in L2
//   Sub-pages 1-15: Inactive (60KB) - can swap to L3

// Swap out inactive sub-pages
for i := 1 to 15 do
  VirtualMemorySubPageOut($02, i);

// Active sub-page 0 stays in L2
// Inactive sub-pages 1-15 swapped to L3
```

**Benefit:**
- ✅ **Partial swapping** - Swap only what's not needed
- ✅ **Keep active data** - Active sub-pages stay in L2

### 6.3 Faster Swap Operations

**Use Case:**
- Need to swap out memory
- With 64KB pages: Swap 64KB (~0.7-1.4 ms)
- With 4KB pages: Swap 4KB (~0.07-0.14 ms) - 10x faster!

**Example:**
```pascal
// Swap out 4KB sub-page
VirtualMemorySubPageOut(bank, subPage);
// Takes ~0.07-0.14 ms (4KB swap)

// vs swapping entire 64KB bank
VirtualMemoryPageOut(bank);
// Takes ~0.7-1.4 ms (64KB swap) - 10x slower!
```

**Benefit:**
- ✅ **Faster swaps** - Smaller pages = faster operations
- ✅ **Less overhead** - Less time spent swapping

---

## 7. Comparison: Sub-Page vs Bank-Level

### 7.1 Bank-Level Swapping (Current)

**Architecture:**
- 64KB pages (one bank = one page)
- 256 pages total
- 768 bytes page table

**Benefits:**
- ✅ **Simple** - Easy to understand and implement
- ✅ **Small page table** - Minimal memory overhead
- ✅ **Fewer page faults** - Less frequent faults

**Limitations:**
- ❌ **Coarse granularity** - Must swap entire 64KB
- ❌ **Wasted memory** - Internal fragmentation
- ❌ **Slower swaps** - 64KB swap operations

### 7.2 Sub-Page Swapping (Proposed)

**Architecture:**
- 4KB, 8KB, or 16KB pages (sub-pages within bank)
- 4,096, 2,048, or 1,024 pages total
- 16KB, 8KB, or 4KB page table

**Benefits:**
- ✅ **Fine granularity** - Swap only what's needed
- ✅ **Less waste** - Better memory utilization
- ✅ **Faster swaps** - Smaller swap operations

**Limitations:**
- ⚠️ **More complex** - More entries to manage
- ⚠️ **Larger page table** - More memory overhead
- ⚠️ **More page faults** - More frequent faults

### 7.3 Recommendation

**Use Sub-Pages if:**
- ✅ **Fine granularity needed** (better memory utilization)
- ✅ **Faster swaps desired** (smaller swap operations)
- ✅ **CPLD resources allow** (MachXO2-2000 for 8KB/16KB, MachXO2-4000 for 4KB)

**Use Bank-Level if:**
- ❌ **Simplicity is priority** (easier to understand)
- ❌ **CPLD resources limited** (smaller CPLD)
- ❌ **64KB granularity acceptable** (coarse is OK)

**Recommended:**
- **8KB pages** - Good balance (granularity vs complexity)
- **16KB pages** - Simpler alternative
- **4KB pages** - Only if MachXO2-4000 and fine granularity critical

---

## 8. Implementation Strategy

### 8.1 Phase 1: Bank-Level (Current)

**Goal:**
- Implement basic RAM swap with 64KB pages
- Simple page table (256 entries)
- Bank-level swapping

**Hardware:**
- CPLD page table (256 entries)
- Bank-level address translation
- Page fault generation

**Software:**
- Page fault handler
- Bank-level page-in/out
- Basic memory allocation

### 8.2 Phase 2: Sub-Page Support (Optional)

**Goal:**
- Add sub-page support (8KB or 16KB)
- Sub-page page table
- Sub-page swapping

**Hardware:**
- Extended page table (2,048 or 1,024 entries)
- Sub-page address translation
- Sub-page swap control

**Software:**
- Sub-page API
- Sub-page allocation
- Sub-page page-in/out

### 8.3 Phase 3: Optimization (Future)

**Goal:**
- Performance optimization
- Prefetching (swap in sub-pages before needed)
- Caching (keep frequently accessed sub-pages in L2)

**Hardware:**
- Prefetch logic
- Cache for frequently accessed sub-pages

**Software:**
- Prefetch heuristics
- Cache management
- Performance monitoring

---

## 9. Recommendations

### 9.1 Page Size Selection

**For MachXO2-2000:**
- ✅ **8KB pages** (recommended) - Good balance
- ✅ **16KB pages** (alternative) - Simpler
- ❌ **4KB pages** - Too large for page table

**For MachXO2-4000:**
- ✅ **4KB pages** (if fine granularity critical)
- ✅ **8KB pages** (recommended) - Good balance
- ✅ **16KB pages** (alternative) - Simpler

### 9.2 Implementation Priority

**Phase 1: Bank-Level (64KB pages)**
- Start with simple bank-level swapping
- Validate architecture
- Get basic virtual memory working

**Phase 2: Sub-Page Support (8KB or 16KB)**
- Add sub-page support if needed
- Improve memory utilization
- Faster swap operations

**Phase 3: Optimization**
- Performance tuning
- Prefetching
- Caching

### 9.3 Decision Framework

**Use Sub-Pages if:**
- ✅ **Better memory utilization needed** (reduce waste)
- ✅ **Faster swaps desired** (smaller swap operations)
- ✅ **CPLD resources allow** (MachXO2-2000 for 8KB/16KB)

**Use Bank-Level if:**
- ❌ **Simplicity is priority** (easier to understand)
- ❌ **64KB granularity acceptable** (coarse is OK)
- ❌ **CPLD resources limited** (smaller CPLD)

---

## 10. Conclusion

**Summary:**
Yes, L2 banks **can** be subdivided into smaller blocks (4KB, 8KB, 16KB) that can be individually swapped out. This provides **finer granularity** and **better memory utilization**, but adds complexity.

**Key Points:**
1. **4KB pages:** Finest granularity, but requires MachXO2-4000 (16KB page table)
2. **8KB pages:** Good balance, fits in MachXO2-2000 (8KB page table) ⭐ **Recommended**
3. **16KB pages:** Simpler, fits easily (4KB page table)
4. **64KB pages:** Simplest, but least efficient (768 bytes page table)

**Recommendation:**
- **Start with 64KB pages** (bank-level) for simplicity
- **Add 8KB sub-pages** if better utilization needed
- **Use 4KB pages** only if MachXO2-4000 and fine granularity critical

**Final Answer:**
✅ **YES** - Sub-page granularity is feasible and beneficial, with **8KB pages** being the recommended compromise between granularity and complexity.

---

## 11. References

- **Virtual Memory Concepts:** Page sizes, page tables, swapping
- **PascalOS RAM Swap Space:** `/PascalOS/docs/AI_Planning/29_MachXO2_RAM_Swap_Space.md`
- **PascalOS Bank Sizing:** `/PascalOS/OSspecification/02_Bank_Sizing.md`
- **Lattice MachXO2 Data Sheet:** CPLD specifications

---

**End of Analysis**
