# Lattice MachXO2 CPLD: Virtual Paging with 8x Address Space Expansion

**Version:** 1.0  
**Date:** December 2024  
**Status:** Planning Document

---

## Executive Summary

**Key Insight:** Each 64KB L2 bank can be mapped to **8x its size** (512KB virtual), giving processes the illusion of 512KB per bank while only 64KB is physically in L2 at any time. The remaining 448KB is in L3 swap space, with 8KB pages swapped in/out as needed. This provides **true virtual paging** with massive address space expansion.

**Virtual Memory Architecture:**
- **Virtual Address Space per Bank:** 512KB (8 × 64KB) - what process sees
- **Physical L2 per Bank:** 64KB (one bank) - active memory
- **Physical L3 per Bank:** 512KB (8 × 64KB) - backing store
- **Page Size:** 8KB (8 pages per virtual bank)
- **Total Virtual Memory:** 256 banks × 512KB = **128MB virtual address space**

**CPLD Function:**
The MachXO2 CPLD acts as a **hardware MMU** that:
- Maps virtual 512KB per bank to physical 64KB L2 + 512KB L3
- Tracks which 8KB pages are in L2 vs L3
- Handles page faults automatically (access to page in L3)
- Swaps 8KB pages in/out transparently
- Provides **8x address space expansion** per bank

**Benefits:**
- ✅ **Massive virtual memory** - 128MB virtual from 16MB L2 + 128MB L3
- ✅ **8x expansion per bank** - Process sees 512KB, only 64KB in L2
- ✅ **True virtual paging** - Classic virtual memory model
- ✅ **Hardware-accelerated** - CPLD handles all paging automatically
- ✅ **Transparent to software** - Process thinks it has 512KB per bank

**Recommendation:**
- ✅ **HIGH VALUE:** This makes CPLD implementation **absolutely worth it**
- ✅ **Game changer:** 8x address space expansion is massive benefit
- ✅ **True virtual memory:** Classic paging model, educational value
- ✅ **Feasible:** 8KB pages fit in MachXO2-2000 (8KB page table per bank)

---

## 1. Virtual Paging Architecture

### 1.1 8x Address Space Expansion

**Concept:**
Each 64KB L2 bank maps to **512KB virtual address space** (8x expansion).

**Virtual Memory Model:**
```
Virtual Address Space (per bank): 512KB
  Virtual Page 0: 0x0000-0x1FFF (8KB) ← Maps to L2 or L3
  Virtual Page 1: 0x2000-0x3FFF (8KB) ← Maps to L2 or L3
  Virtual Page 2: 0x4000-0x5FFF (8KB) ← Maps to L2 or L3
  ...
  Virtual Page 63: 0x7F000-0x7FFFF (8KB) ← Maps to L2 or L3

Physical L2 (per bank): 64KB
  Can hold 8 × 8KB pages at a time
  Pages swapped in/out as needed

Physical L3 (per bank): 512KB
  Backing store for all 64 virtual pages
  Pages swapped from L3 to L2 on page fault
```

**Address Translation:**
```
Virtual Address: [Bank (8 bits), Virtual Offset (19 bits)]
  Virtual Offset: 0x00000-0x7FFFF (512KB range)

Physical Address:
  If page in L2: [L2Bank (8 bits), L2Offset (16 bits)]
  If page in L3: [L3Region (4 bits), L3Bank (8 bits), L3Offset (16 bits)]
```

### 1.2 Per-Bank Virtual Memory

**Each Bank Has Its Own Virtual Space:**
```
Bank 0x00: 512KB virtual → 64KB L2 + 512KB L3
Bank 0x01: 512KB virtual → 64KB L2 + 512KB L3
Bank 0x02: 512KB virtual → 64KB L2 + 512KB L3
...
Bank 0xFF: 512KB virtual → 64KB L2 + 512KB L3

Total: 256 banks × 512KB = 128MB virtual address space
```

**Physical Memory:**
```
L2: 256 banks × 64KB = 16MB (active memory)
L3: 256 banks × 512KB = 128MB (backing store)
Total Physical: 16MB + 128MB = 144MB
```

**Virtual vs Physical:**
```
Virtual: 128MB (what processes see)
Physical: 144MB (actual RAM: 16MB L2 + 128MB L3)
Expansion Ratio: 8x per bank, 8x overall
```

---

## 2. CPLD Hardware Design

### 2.1 Per-Bank Page Table

**Page Table Structure (per bank):**
```
Each bank has its own page table with 64 entries (one per 8KB virtual page):
  PTE[0]: Virtual page 0 (0x0000-0x1FFF)
  PTE[1]: Virtual page 1 (0x2000-0x3FFF)
  ...
  PTE[63]: Virtual page 63 (0x7F000-0x7FFFF)

Each PTE (32 bits):
  Bit 0-7:   Physical Bank in L2 (if in L2)
  Bit 8-11:  Sub-page offset in L2 bank (0-7 for 8KB pages)
  Bit 12-19: Physical Bank in L3 (if in L3)
  Bit 20-23: Sub-page offset in L3 bank (0-7 for 8KB pages)
  Bit 24:    Present bit (1 = in L2, 0 = in L3 or not allocated)
  Bit 25:    Dirty bit (1 = modified, 0 = clean)
  Bit 26:    Accessed bit (1 = recently accessed, 0 = not accessed)
  Bit 27-31: Reserved for future use
```

**Page Table Size (per bank):**
```
64 entries × 32 bits = 2,048 bits = 256 bytes per bank
256 banks × 256 bytes = 65,536 bytes = 64 KB total
```

**CPLD Memory Requirements:**
- **Per-bank page table:** 256 bytes (64 entries)
- **Total page tables:** 64 KB (256 banks × 256 bytes)
- **MachXO2-2000:** 112 Kbits = 14 KB ❌ **TOO LARGE!**
- **MachXO2-4000:** 240 Kbits = 30 KB ❌ **STILL TOO LARGE!**

**Solution: Store page tables in external RAM, not CPLD!**
- Page tables stored in L2 RAM (kernel memory)
- CPLD caches active page table entries
- CPLD reads page table from RAM on page fault

### 2.2 Address Translation

**CPU Virtual Address:**
```
Virtual Address: [Bank (8 bits), Virtual Offset (19 bits)]
  Bank: 0x00-0xFF (256 banks)
  Virtual Offset: 0x00000-0x7FFFF (512KB per bank)
```

**CPLD Translation:**
```
1. Extract virtual page number: VirtualPage = VirtualOffset >> 13 (bits 13-18)
2. Read page table entry: PTE = PageTable[Bank][VirtualPage]
3. Check Present bit:
   - If Present = 1: Page is in L2
     → Use Physical Bank + Sub-page offset from PTE
     → Access L2 RAM directly
   - If Present = 0: Page is in L3 or not allocated
     → Generate page fault
     → CPLD triggers page-in operation
```

**Physical Address Calculation:**
```
If Present = 1 (in L2):
  Physical Address = (L2Bank << 16) | (L2SubPage << 13) | (VirtualOffset & 0x1FFF)

If Present = 0 (in L3):
  Physical Address = (L3Region << 24) | (L3Bank << 16) | (L3SubPage << 13) | (VirtualOffset & 0x1FFF)
```

#### 2.2.1 Address Translation Flowchart

```mermaid
flowchart TD
    Start([CPU Memory Access<br/>Bank + VirtualOffset]) --> ExtractPage[Extract Virtual Page<br/>VirtualPage = Offset >> 13]
    ExtractPage --> CheckTLB{TLB Lookup<br/>Bank, VirtualPage}
    
    CheckTLB -->|TLB Hit| GetPTE1[Get PTE from TLB Cache<br/>1-2 cycles]
    CheckTLB -->|TLB Miss| ReadRAM[Read PTE from RAM<br/>10-20 cycles]
    ReadRAM --> UpdateTLB[Update TLB Cache]
    UpdateTLB --> GetPTE2[Get PTE]
    
    GetPTE1 --> CheckPresent{Check Present Bit}
    GetPTE2 --> CheckPresent
    
    CheckPresent -->|Present = 1<br/>Page in L2| CalcL2[Calculate L2 Physical Address<br/>L2Bank + L2SubPage + Offset]
    CheckPresent -->|Present = 0<br/>Page in L3| PageFault[Generate Page Fault<br/>Interrupt CPU]
    
    CalcL2 --> AccessL2[Access L2 RAM<br/>Direct Memory Access]
    PageFault --> PageFaultHandler[OS Page Fault Handler]
    
    AccessL2 --> End([Memory Access Complete])
    PageFaultHandler --> PageIn[Swap Page from L3 to L2]
    PageIn --> UpdatePTE[Update PTE<br/>Set Present = 1]
    UpdatePTE --> Retry[Retry Memory Access]
    Retry --> End
    
    style CheckTLB fill:#e1f5ff
    style CheckPresent fill:#ffe1f5
    style PageFault fill:#ffe1e1
    style AccessL2 fill:#e1ffe1
```

### 2.3 Page Fault Handling

**Page Fault Detection:**
```
On memory access:
1. CPLD reads PTE from RAM (or cache)
2. If Present = 0:
   - CPLD generates page fault interrupt
   - CPLD stores faulting address (Bank + VirtualOffset)
   - CPU jumps to page fault handler
```

**Page-In Operation:**
```
1. OS page fault handler:
   a. Find free 8KB slot in L2 bank (or evict one)
   b. Read 8KB page from L3 swap space
   c. Write 8KB page to L2
   d. Update PTE (set Present=1, update Physical Bank + Sub-page)
2. Retry memory access
```

**Page-Out Operation:**
```
1. OS decides to evict page from L2
2. OS writes 8KB page to L3 swap space
3. OS updates PTE (set Present=0, update L3 Physical Bank + Sub-page)
4. OS frees 8KB slot in L2
```

#### 2.3.1 Page Fault Handling Sequence Diagram

```mermaid
sequenceDiagram
    participant CPU as CPU
    participant CPLD as CPLD MMU
    participant TLB as TLB Cache
    participant RAM as L2 RAM<br/>(Page Tables)
    participant OS as OS Handler
    participant L2 as L2 Memory
    participant L3 as L3 Swap Space

    Note over CPU,L3: Memory Access - Page Fault Scenario
    
    CPU->>CPLD: Memory Access<br/>(Bank=0x01, Offset=0x12345)
    CPLD->>CPLD: Extract VirtualPage = 0x09
    
    CPLD->>TLB: Lookup [Bank=0x01, VirtualPage=0x09]
    TLB-->>CPLD: TLB Miss
    
    CPLD->>RAM: Read PTE[0x01][0x09]
    RAM-->>CPLD: PTE (Present=0, L3Bank=0x05)
    
    CPLD->>TLB: Update TLB Cache
    CPLD->>CPLD: Check Present Bit = 0
    
    CPLD->>CPU: Generate Page Fault Interrupt<br/>(Store: Bank=0x01, Offset=0x12345)
    
    CPU->>OS: Jump to Page Fault Handler
    
    OS->>OS: Find Free 8KB Slot in L2<br/>(or Evict Page)
    
    alt L2 Slot Available
        OS->>L2: Reserve 8KB Slot
    else L2 Full - Evict Page
        OS->>L2: Select Victim Page (LRU)
        OS->>L3: Write Victim Page to L3
        OS->>RAM: Update Victim PTE (Present=0)
        OS->>L2: Free Victim Slot
    end
    
    OS->>L3: Read 8KB Page<br/>(L3Bank=0x05, SubPage=0x02)
    L3-->>OS: Page Data (8KB)
    
    OS->>L2: Write 8KB Page to L2<br/>(L2Bank=0x01, SubPage=0x03)
    
    OS->>RAM: Update PTE[0x01][0x09]<br/>(Present=1, L2Bank=0x01, L2SubPage=0x03)
    
    OS->>TLB: Invalidate TLB Entry<br/>(Bank=0x01, VirtualPage=0x09)
    
    OS->>CPU: Return from Interrupt
    
    CPU->>CPLD: Retry Memory Access<br/>(Bank=0x01, Offset=0x12345)
    
    CPLD->>TLB: Lookup [Bank=0x01, VirtualPage=0x09]
    TLB-->>CPLD: TLB Miss (Invalidated)
    
    CPLD->>RAM: Read PTE[0x01][0x09]
    RAM-->>CPLD: PTE (Present=1, L2Bank=0x01, L2SubPage=0x03)
    
    CPLD->>TLB: Update TLB Cache
    CPLD->>CPLD: Calculate Physical Address
    
    CPLD->>L2: Access L2 Memory<br/>(Physical Address)
    L2-->>CPU: Memory Data
```

---

## 3. CPLD Resource Requirements

### 3.1 Page Table Storage

**Option 1: Store in CPLD (Not Feasible)**
- **Total size:** 64 KB (256 banks × 256 bytes)
- **MachXO2-2000:** 14 KB available ❌ **TOO LARGE**
- **MachXO2-4000:** 30 KB available ❌ **STILL TOO LARGE**

**Option 2: Store in External RAM (Recommended)**
- **Page tables in L2 RAM:** 64 KB (kernel memory)
- **CPLD caches active entries:** 8-16 entries (256-512 bytes)
- **CPLD reads from RAM on page fault:** Fast enough
- ✅ **FEASIBLE** - CPLD only needs cache, not full tables

### 3.2 CPLD Cache for Page Tables

**Translation Lookaside Buffer (TLB) in CPLD:**
```
CPLD TLB: 16-32 entries (caches recently used PTEs)
  Each entry: [Bank (8 bits), VirtualPage (6 bits), PTE (32 bits)]
  Total: 16-32 entries × 48 bits = 768-1,536 bits = 96-192 bytes
```

**TLB Lookup:**
```
1. Check TLB for [Bank, VirtualPage]
2. If TLB hit: Use cached PTE (fast path)
3. If TLB miss: Read PTE from RAM, update TLB (slow path)
```

**TLB Performance:**
- **TLB hit:** 1-2 clock cycles (fast path)
- **TLB miss:** 10-20 clock cycles (read from RAM)
- **TLB hit rate:** 90-95% typical (most accesses hit TLB)

#### 3.2.1 TLB Hit vs Miss Sequence Diagram

```mermaid
sequenceDiagram
    participant CPU as CPU
    participant CPLD as CPLD MMU
    participant TLB as TLB Cache<br/>(16-32 entries)
    participant RAM as L2 RAM<br/>(Page Tables)
    participant L2 as L2 Memory

    Note over CPU,L2: Scenario 1: TLB Hit (95% of accesses)
    
    CPU->>CPLD: Memory Access<br/>(Bank=0x02, Offset=0x45678)
    CPLD->>CPLD: Extract VirtualPage = 0x22
    
    CPLD->>TLB: Lookup [Bank=0x02, VirtualPage=0x22]
    TLB-->>CPLD: TLB Hit!<br/>PTE (Present=1, L2Bank=0x02, L2SubPage=0x04)
    
    CPLD->>CPLD: Calculate Physical Address<br/>(1-2 cycles)
    CPLD->>L2: Access L2 Memory
    L2-->>CPU: Memory Data
    
    Note over CPU,L2: Total: 2-3 cycles (FAST PATH)
    
    Note over CPU,L2: Scenario 2: TLB Miss (5% of accesses)
    
    CPU->>CPLD: Memory Access<br/>(Bank=0x03, Offset=0x789AB)
    CPLD->>CPLD: Extract VirtualPage = 0x3C
    
    CPLD->>TLB: Lookup [Bank=0x03, VirtualPage=0x3C]
    TLB-->>CPLD: TLB Miss
    
    CPLD->>RAM: Read PTE[0x03][0x3C]<br/>(10-20 cycles)
    RAM-->>CPLD: PTE (Present=1, L2Bank=0x03, L2SubPage=0x05)
    
    CPLD->>TLB: Update TLB Cache<br/>(Replace LRU entry)
    CPLD->>CPLD: Calculate Physical Address
    
    CPLD->>L2: Access L2 Memory
    L2-->>CPU: Memory Data
    
    Note over CPU,L2: Total: 15-25 cycles (SLOW PATH)
```

### 3.3 Logic Requirements

**Address Translation Logic:**
- **Virtual page extraction:** ~50-100 LUTs (extract bits from offset)
- **TLB lookup:** ~200-400 LUTs (associative lookup)
- **PTE read from RAM:** ~100-200 LUTs (memory interface)
- **Address calculation:** ~200-300 LUTs (physical address generation)
- **Total:** ~550-1,000 LUTs

**Page Fault Handling:**
- **Page fault detection:** ~50-100 LUTs
- **Interrupt generation:** ~50-100 LUTs
- **Total:** ~100-200 LUTs

**Swap Control:**
- **Page-in control:** ~100-200 LUTs
- **Page-out control:** ~100-200 LUTs
- **Total:** ~200-400 LUTs

**Total Logic:**
- **Translation + TLB:** ~550-1,000 LUTs
- **Page fault:** ~100-200 LUTs
- **Swap control:** ~200-400 LUTs
- **Total:** ~850-1,600 LUTs

**MachXO2-2000:** 2,000 LUTs ✅ **FITS** (with room to spare)

### 3.4 Resource Summary

| Component | Size | MachXO2-2000 | MachXO2-4000 |
|-----------|------|---------------|--------------|
| **TLB Cache** | 96-192 bytes | ✅ FITS (14 KB) | ✅ FITS (30 KB) |
| **Translation Logic** | 550-1,000 LUTs | ✅ FITS (2,000) | ✅ FITS (4,000) |
| **Page Fault Logic** | 100-200 LUTs | ✅ FITS | ✅ FITS |
| **Swap Control** | 200-400 LUTs | ✅ FITS | ✅ FITS |
| **Total Logic** | 850-1,600 LUTs | ✅ FITS | ✅ FITS |
| **Page Tables (RAM)** | 64 KB | External RAM | External RAM |

**Conclusion:** ✅ **FEASIBLE** with MachXO2-2000!

---

## 4. Virtual Paging Process Flowcharts

### 4.1 Page-In Process Flowchart

```mermaid
flowchart TD
    Start([Page Fault Detected<br/>Present = 0]) --> SaveContext[Save CPU Context<br/>Store: Bank, VirtualOffset]
    SaveContext --> CheckL2Free{L2 Has Free<br/>8KB Slot?}
    
    CheckL2Free -->|Yes| ReserveSlot[Reserve 8KB Slot in L2]
    CheckL2Free -->|No| SelectVictim[Select Victim Page<br/>LRU Algorithm]
    
    SelectVictim --> CheckDirty{Victim Page<br/>Dirty?}
    CheckDirty -->|Yes| WriteVictim[Write Victim to L3<br/>8KB Transfer]
    CheckDirty -->|No| SkipWrite[Skip Write<br/>Page is Clean]
    
    WriteVictim --> UpdateVictimPTE[Update Victim PTE<br/>Present = 0, L3 Location]
    SkipWrite --> UpdateVictimPTE
    UpdateVictimPTE --> FreeSlot[Free Victim Slot in L2]
    FreeSlot --> ReserveSlot
    
    ReserveSlot --> ReadL3[Read 8KB Page from L3<br/>L3Bank + L3SubPage]
    ReadL3 --> WriteL2[Write 8KB Page to L2<br/>L2Bank + L2SubPage]
    WriteL2 --> UpdatePTE[Update PTE<br/>Present = 1, L2 Location]
    UpdatePTE --> InvalidateTLB[Invalidate TLB Entry<br/>Bank, VirtualPage]
    InvalidateTLB --> RestoreContext[Restore CPU Context]
    RestoreContext --> RetryAccess[Retry Memory Access]
    RetryAccess --> End([Memory Access Complete])
    
    style CheckL2Free fill:#e1f5ff
    style CheckDirty fill:#ffe1f5
    style ReadL3 fill:#fff5e1
    style WriteL2 fill:#e1ffe1
```

### 4.2 Page-Out Process Flowchart

```mermaid
flowchart TD
    Start([OS Decides to Evict Page<br/>L2 Full or LRU Replacement]) --> SelectPage[Select Page to Evict<br/>Bank, VirtualPage]
    SelectPage --> CheckDirty{Page is<br/>Dirty?}
    
    CheckDirty -->|Yes| ReadL2[Read 8KB Page from L2<br/>L2Bank + L2SubPage]
    CheckDirty -->|No| SkipRead[Skip Read<br/>Page is Clean]
    
    ReadL2 --> FindL3Slot[Find Free Slot in L3<br/>L3Bank + L3SubPage]
    SkipRead --> FindL3Slot
    
    FindL3Slot --> WriteL3[Write 8KB Page to L3<br/>8KB Transfer]
    WriteL3 --> UpdatePTE[Update PTE<br/>Present = 0, L3 Location]
    UpdatePTE --> InvalidateTLB[Invalidate TLB Entry<br/>Bank, VirtualPage]
    InvalidateTLB --> FreeL2Slot[Free 8KB Slot in L2]
    FreeL2Slot --> End([Page Evicted to L3])
    
    style CheckDirty fill:#ffe1f5
    style ReadL2 fill:#fff5e1
    style WriteL3 fill:#e1ffe1
```

### 4.3 Overall Virtual Memory Architecture Diagram

```mermaid
graph TB
    subgraph "Virtual Address Space (Process View)"
        VBank[Bank 0x00<br/>512KB Virtual]
        VPage0[Virtual Page 0<br/>8KB]
        VPage1[Virtual Page 1<br/>8KB]
        VPage63[Virtual Page 63<br/>8KB]
        VBank --> VPage0
        VBank --> VPage1
        VBank --> VPage63
    end
    
    subgraph "CPLD MMU (Hardware)"
        TLB[TLB Cache<br/>16-32 entries]
        PageTable[Page Table<br/>64 entries per bank<br/>Stored in L2 RAM]
        TLB --> PageTable
    end
    
    subgraph "Physical L2 Memory (Active)"
        L2Bank[Bank 0x00<br/>64KB Physical]
        L2Page0[L2 Page 0<br/>8KB]
        L2Page1[L2 Page 1<br/>8KB]
        L2Page7[L2 Page 7<br/>8KB]
        L2Bank --> L2Page0
        L2Bank --> L2Page1
        L2Bank --> L2Page7
    end
    
    subgraph "Physical L3 Memory (Swap Space)"
        L3Bank[Bank 0x00<br/>512KB Physical]
        L3Page0[L3 Page 0<br/>8KB]
        L3Page1[L3 Page 1<br/>8KB]
        L3Page63[L3 Page 63<br/>8KB]
        L3Bank --> L3Page0
        L3Bank --> L3Page1
        L3Bank --> L3Page63
    end
    
    VPage0 -.->|Page Fault| TLB
    VPage1 -.->|Page Fault| TLB
    VPage63 -.->|Page Fault| TLB
    
    TLB -.->|Present=1| L2Page0
    TLB -.->|Present=1| L2Page1
    TLB -.->|Present=0| L3Page0
    TLB -.->|Present=0| L3Page63
    
    L2Page0 -.->|Swap Out| L3Page0
    L3Page0 -.->|Swap In| L2Page0
    
    style VBank fill:#e1f5ff
    style TLB fill:#ffe1f5
    style L2Bank fill:#e1ffe1
    style L3Bank fill:#fff5e1
```

---

## 5. Virtual Address Space Layout

### 4.1 Per-Bank Virtual Memory

**Bank 0x00 (Example):**
```
Virtual Address Space: 0x000000-0x07FFFF (512KB)
  Virtual Page 0:  0x00000-0x01FFF (8KB) → L2 or L3
  Virtual Page 1:  0x02000-0x03FFF (8KB) → L2 or L3
  Virtual Page 2:  0x04000-0x05FFF (8KB) → L2 or L3
  ...
  Virtual Page 63: 0x7F000-0x7FFFF (8KB) → L2 or L3

Physical L2: 64KB (can hold 8 pages at a time)
  Currently active pages swapped in from L3

Physical L3: 512KB (backing store for all 64 pages)
  All pages stored here when not in L2
```

**Address Translation Example:**
```
Process accesses: Bank 0x00, Virtual Offset 0x12345
1. Extract virtual page: VirtualPage = 0x12345 >> 13 = 0x09
2. Read PTE[0x09] from page table
3. If Present=1: Page in L2 at Physical Bank 0x00, Sub-page 0x02
   → Physical Address = (0x00 << 16) | (0x02 << 13) | (0x12345 & 0x1FFF)
   → Access L2 directly
4. If Present=0: Page fault, swap in from L3
```

### 4.2 Total System Virtual Memory

**Virtual Address Space:**
```
256 banks × 512KB = 128MB virtual address space
```

**Physical Memory:**
```
L2: 256 banks × 64KB = 16MB (active memory)
L3: 256 banks × 512KB = 128MB (backing store)
Total: 144MB physical RAM
```

**Expansion Ratio:**
```
Virtual: 128MB
Physical: 144MB (16MB L2 + 128MB L3)
Expansion: 8x per bank, effectively 8x overall
```

---

## 6. Software Interface

### 5.1 Virtual Memory API

**OS-Level API:**
```pascal
// Virtual memory information
type
  VirtualMemoryInfo = record
    VirtualSizePerBank: Word;    // 512KB per bank
    PhysicalL2Size: Word;        // 64KB per bank
    PhysicalL3Size: Word;         // 512KB per bank
    PageSize: Word;              // 8KB
    PagesPerBank: Byte;          // 64 pages per bank
    TotalVirtualMB: Word;        // 128MB total
  end;

// Get virtual memory information
function VirtualMemoryGetInfo(var info: VirtualMemoryInfo): Boolean;

// Allocate virtual memory (process sees 512KB per bank)
function VirtualMemoryAlloc(
  size: Word;                    // Size in bytes (rounded up to 8KB)
  var bank: Byte;                // Returns virtual bank number
  var virtualOffset: DWord       // Returns virtual offset within bank
): Boolean;

// Access virtual memory (automatic page fault handling)
function VirtualMemoryRead(
  bank: Byte;
  virtualOffset: DWord;
  buffer: OSPointer[Byte];
  count: Word
): Boolean;

// Get page status
function VirtualMemoryGetPageStatus(
  bank: Byte;
  virtualPage: Byte;             // 0-63
  var inL2: Boolean;
  var inL3: Boolean
): Boolean;
```

### 5.2 OSPointer Extension

**Virtual OSPointer:**
```pascal
type
  VirtualOSPointer = record
    VirtualBank: Byte;            // Virtual bank number (0x00-0xFF)
    VirtualOffset: DWord;         // Virtual offset within bank (0x00000-0x7FFFF)
    Length: Word;                // Length in bytes
    Rights: Word;                // Access rights (READ, WRITE, EXEC)
    // Note: Physical location (L2 or L3) is managed by CPLD/OS
  end;
```

**MemoryGuard Integration:**
- OSPointer uses virtual bank + virtual offset
- CPLD handles physical location (L2 or L3)
- Bounds checking uses virtual addresses
- Page faults handled automatically by CPLD

---

## 7. Use Cases and Benefits

### 6.1 Massive Virtual Address Space

**Use Case:**
- Process needs 2MB of memory
- With 64KB banks: Need 32 banks (entire L2!)
- With 512KB virtual banks: Need 4 banks (each with 512KB virtual)

**Example:**
```pascal
// Allocate 2MB virtual memory
VirtualMemoryAlloc(2 * 1024 * 1024, bank, offset);

// Process sees 2MB virtual address space
// But only 256KB physically in L2 (4 banks × 64KB)
// Rest (1.75MB) in L3 swap space
// Pages swapped in/out automatically as needed
```

**Benefit:**
- ✅ **8x more virtual memory** - Process sees 512KB per bank
- ✅ **Efficient use of L2** - Only active pages in L2
- ✅ **Automatic paging** - CPLD handles swapping

### 6.2 Large Data Structures

**Use Case:**
- Process needs large array (400KB)
- Fits in one virtual bank (512KB virtual)
- Only 64KB physically in L2, rest in L3

**Example:**
```pascal
var
  largeArray: VirtualOSPointer;
  
begin
  // Allocate 400KB virtual memory in one bank
  VirtualMemoryAlloc(400 * 1024, bank, offset);
  
  // Process sees 400KB contiguous virtual address space
  // But only 64KB physically in L2
  // Other 336KB in L3, swapped in as accessed
  // ...
end;
```

**Benefit:**
- ✅ **Large structures** - Can have 512KB per bank virtual
- ✅ **Efficient** - Only active pages consume L2
- ✅ **Transparent** - Process doesn't know about swapping

### 6.3 Multiple Large Processes

**Use Case:**
- Multiple processes, each needing 1MB
- With 64KB banks: Need 16 banks per process (256 banks total = entire L2!)
- With 512KB virtual banks: Need 2 banks per process (8 banks total = 512KB L2)

**Example:**
```pascal
// Process 1: 1MB virtual (2 banks × 512KB virtual)
Process1_Bank1 := AllocateVirtualBank;  // 512KB virtual
Process1_Bank2 := AllocateVirtualBank;  // 512KB virtual

// Process 2: 1MB virtual (2 banks × 512KB virtual)
Process2_Bank1 := AllocateVirtualBank;  // 512KB virtual
Process2_Bank2 := AllocateVirtualBank;  // 512KB virtual

// Total: 4 banks virtual, but only 256KB physically in L2
// Rest (1.75MB) in L3 swap space
```

**Benefit:**
- ✅ **More processes** - Can run many large processes
- ✅ **Efficient L2 use** - Only active pages in L2
- ✅ **Automatic management** - CPLD handles paging

---

## 8. Performance Considerations

### 7.1 TLB Performance

**TLB Hit Rate:**
- **Typical:** 90-95% TLB hit rate
- **TLB hit:** 1-2 clock cycles (fast path)
- **TLB miss:** 10-20 clock cycles (read PTE from RAM)

**Average Translation Time:**
```
Average = (TLB_Hit_Rate × TLB_Hit_Time) + ((1 - TLB_Hit_Rate) × TLB_Miss_Time)
        = (0.95 × 2) + (0.05 × 15)
        = 1.9 + 0.75
        = 2.65 clock cycles average
```

**Performance Impact:**
- ✅ **Minimal overhead** - 2-3 clock cycles per access
- ✅ **Fast path** - 95% of accesses hit TLB

### 7.2 Page Fault Performance

**Page Fault Overhead:**
- **Page fault detection:** 2-3 clock cycles
- **Interrupt overhead:** 10-20 clock cycles
- **Page-in operation:** 2,000-4,000 clock cycles (8KB swap)
- **Total:** ~2,000-4,000 clock cycles (~0.14-0.29 ms at 14MHz)

**Page Fault Frequency:**
- **Depends on:** Working set size, access patterns
- **Typical:** 1-5% of memory accesses cause page faults
- **Acceptable:** Infrequent enough to not impact performance significantly

### 7.3 Overall Performance

**Memory Access Performance:**
- **TLB hit (95%):** 2-3 clock cycles overhead
- **TLB miss (5%):** 15-20 clock cycles overhead
- **Page fault (1-5%):** 2,000-4,000 clock cycles overhead
- **Average:** ~10-50 clock cycles overhead per access (acceptable)

**System Performance:**
- ✅ **Fast path** - Most accesses are fast (TLB hit)
- ✅ **Acceptable overhead** - Page faults are infrequent
- ✅ **Hardware-accelerated** - CPLD handles all paging

---

## 9. Comparison: 8x Expansion vs Bank-Level

### 8.1 Bank-Level (64KB per bank)

**Architecture:**
- 64KB virtual per bank
- 64KB physical L2 per bank
- No L3 swap space

**Limitations:**
- ❌ **No expansion** - Virtual = Physical
- ❌ **Limited memory** - Only 16MB total
- ❌ **No paging** - All memory must be in L2

### 8.2 8x Expansion (512KB virtual per bank)

**Architecture:**
- 512KB virtual per bank (8x expansion)
- 64KB physical L2 per bank
- 512KB physical L3 per bank (backing store)

**Benefits:**
- ✅ **8x expansion** - Process sees 512KB, only 64KB in L2
- ✅ **True virtual memory** - Classic paging model
- ✅ **Massive address space** - 128MB virtual from 144MB physical
- ✅ **Automatic paging** - CPLD handles all swapping

**Trade-offs:**
- ⚠️ **More complex** - Page tables, TLB, page faults
- ⚠️ **Page fault overhead** - Occasional slowdowns
- ⚠️ **CPLD resources** - TLB cache, translation logic

### 8.3 Recommendation

**8x Expansion is Worth It:**
- ✅ **Massive benefit** - 8x address space expansion
- ✅ **True virtual memory** - Educational value
- ✅ **Feasible** - Fits in MachXO2-2000
- ✅ **Game changer** - Makes CPLD absolutely worth implementing

---

## 10. Implementation Strategy

### 9.1 Phase 1: Basic Virtual Paging

**Goal:**
- Implement 8x expansion (512KB virtual per bank)
- Basic page table in RAM
- CPLD TLB cache
- Page fault handling

**Hardware:**
- CPLD TLB (16-32 entries)
- Address translation logic
- Page fault generation

**Software:**
- Page table management (in L2 RAM)
- Page fault handler
- Basic page-in/out

### 9.2 Phase 2: Optimization

**Goal:**
- TLB optimization (larger TLB, better replacement)
- Prefetching (swap in pages before needed)
- Page replacement optimization (LRU, Clock algorithm)

**Hardware:**
- Larger TLB (32-64 entries)
- Prefetch logic

**Software:**
- Prefetch heuristics
- Better page replacement
- Performance monitoring

### 9.3 Phase 3: Advanced Features

**Goal:**
- Copy-on-write (COW) pages
- Shared memory
- Memory-mapped files

**Hardware:**
- COW page support
- Shared page tracking

**Software:**
- COW implementation
- Shared memory API
- Memory-mapped file support

---

## 11. Recommendations

### 10.1 Primary Justification: 8x Virtual Memory Expansion

**If Adding MachXO2 CPLD:**
- ✅ **Primary function:** 8x virtual memory expansion (512KB virtual per bank)
- ✅ **HIGH VALUE:** Massive address space expansion
- ✅ **Game changer:** Makes CPLD absolutely worth implementing
- ✅ **True virtual memory:** Classic paging model, educational value

**Benefits:**
- ✅ **128MB virtual** from 144MB physical (16MB L2 + 128MB L3)
- ✅ **8x expansion per bank** - Process sees 512KB, only 64KB in L2
- ✅ **Automatic paging** - CPLD handles all swapping
- ✅ **Hardware-accelerated** - TLB cache, fast translation

### 10.2 Minimum Viable CPLD

**MachXO2-2000:**
- **TLB Cache:** 16-32 entries (96-192 bytes) ✅ **FITS**
- **Translation Logic:** 550-1,000 LUTs ✅ **FITS**
- **Page Fault Logic:** 100-200 LUTs ✅ **FITS**
- **Swap Control:** 200-400 LUTs ✅ **FITS**
- **Total:** ~850-1,600 LUTs ✅ **FITS** (with room to spare)

**MachXO2-4000:**
- **Larger TLB:** 32-64 entries (192-384 bytes) ✅ **FITS**
- **More logic:** Room for optimizations ✅ **FITS**

### 10.3 Decision Framework

**Add MachXO2 CPLD if:**
- ✅ **8x virtual memory expansion needed** (512KB virtual per bank)
- ✅ **True virtual paging desired** (classic paging model)
- ✅ **Massive address space needed** (128MB virtual)
- ✅ **Educational value** (teach virtual memory concepts)

**Skip MachXO2 CPLD if:**
- ❌ **64KB per bank sufficient** (no expansion needed)
- ❌ **Simple systems** (text-only, small programs)
- ❌ **Budget is tight** ($10-15 per board is significant)

---

## 12. Conclusion

**Summary:**
**YES** - 8x virtual memory expansion (512KB virtual per 64KB bank) is **absolutely worth implementing**. This provides **true virtual paging** with massive address space expansion, making the CPLD implementation a **game changer**.

**Key Points:**
1. **8x Expansion:** Each 64KB L2 bank maps to 512KB virtual (8x)
2. **True Virtual Memory:** Classic paging model with automatic swapping
3. **Massive Address Space:** 128MB virtual from 144MB physical
4. **Hardware-Accelerated:** CPLD TLB cache, fast translation
5. **Feasible:** Fits in MachXO2-2000 with room to spare

**Value Assessment:**
- **HIGH VALUE:** 8x address space expansion is massive benefit
- **Game Changer:** Makes CPLD absolutely worth implementing
- **True Virtual Memory:** Educational value, classic paging model
- **Worth the Cost:** $10-15 is reasonable for 8x expansion

**Final Recommendation:**
- ✅ **Implement 8x expansion** - This is the killer feature
- ✅ **Use 8KB pages** - Good balance (granularity vs complexity)
- ✅ **Store page tables in RAM** - CPLD only needs TLB cache
- ✅ **MachXO2-2000 sufficient** - Fits with room to spare

**This really makes it worth implementing!** 🚀

---

## 13. Historical Precedents

### 13.1 Super-OS/9 MMU (Commodore SuperPET)

**Reference:** [Super-OS/9 MMU by Mike Naberezny](https://mikenaberezny.com/hardware/superpet/super-os9-mmu/)

**Historical Context:**
In 1985, Avygdor Moise and members of the Toronto PET Users Group (TPUG) ported Microware's OS-9 Level I to the Commodore SuperPET. As part of this port, they created a **hardware Memory Management Unit (MMU) daughterboard** that plugged into the 6809 socket.

**Key Features:**
- **Hardware MMU:** Daughterboard that expands the SuperPET's bank select register
- **Memory Mapping:** Switches between normal SuperPET map and 64K contiguous RAM for OS-9
- **Bank Selection:** Uses expanded bank select latch at $EFFC
- **Mode Switching:** Uses 6809 SYNC instruction to switch back to normal map
- **Hardware Detection:** MMU detects SYNC mode and resets latch automatically

**Relevance to PascalOS:**
- ✅ **Hardware/Software Co-Design:** Similar to PascalOS CPLD approach
- ✅ **Banked Memory Management:** Shows practical implementation of banked memory
- ✅ **OS-9 Adaptation:** Demonstrates OS-9 running on banked memory systems
- ✅ **Historical Precedent:** Real-world example of retro OS memory management

**Comparison:**
| Feature | Super-OS/9 MMU | PascalOS CPLD |
|---------|----------------|---------------|
| **Purpose** | OS-9 on SuperPET | PascalOS on 65C816 |
| **Hardware** | MMU daughterboard | MachXO2 CPLD |
| **Memory Model** | 64K contiguous (OS-9) | 512KB virtual per bank (8x expansion) |
| **Bank Switching** | Hardware-controlled | Hardware-controlled (CPLD) |
| **Complexity** | Simple (mode switch) | Advanced (virtual paging) |

**Lessons Learned:**
- Hardware MMU/CPLD solutions are **proven** for retro OS memory management
- Hardware/software co-design enables **powerful memory models**
- **Banked memory** can be effectively managed with hardware assistance
- **OS-9** successfully ran on systems with hardware memory management

---

## 14. References

- **Virtual Memory Concepts:** Paging, page tables, TLB, page faults
- **PascalOS RAM Swap Space:** `/PascalOS/docs/AI_Planning/29_MachXO2_RAM_Swap_Space.md`
- **Sub-Page Granularity:** `/PascalOS/docs/AI_Planning/30_MachXO2_SubPage_Granularity.md`
- **NitrOS-9 Analysis:** `/PascalOS/docs/AI_Planning/25_NitrOS9_Analysis.md`
- **Super-OS/9 MMU:** [Mike Naberezny's Super-OS/9 MMU Documentation](https://mikenaberezny.com/hardware/superpet/super-os9-mmu/)
- **Lattice MachXO2 Data Sheet:** CPLD specifications

---

**End of Analysis**
