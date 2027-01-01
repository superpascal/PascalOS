# Hardware MMU Options for PascalOS

**Version:** 1.0  
**Date:** December 2024  
**Status:** Planning Document

---

## Executive Summary

This document analyzes modern hardware MMU options that could be integrated with PascalOS to improve OSPointer performance and provide hardware-accelerated memory protection. While PascalOS currently uses software-based MemoryGuard, a hardware MMU could significantly improve performance and safety.

**Key Findings:**
- **CPLD/FPGA solutions** are viable for implementing custom MMU hardware
- **Hardware MMU could reduce OSPointer overhead** from 20-40 cycles to < 10 cycles
- **Modern CPLDs** (e.g., Altera MAX, Xilinx CoolRunner) are cost-effective and available
- **FPGA solutions** (e.g., Lattice iCE40, Xilinx Spartan) offer more flexibility
- **Hardware MMU would require** changes to PascalOS architecture but could be optional

**Decision: ⚠️ DEFERRED - "The juice is not worth the squeeze" (at least initially)**

**Rationale:**
- Software-only MemoryGuard is sufficient for educational goals
- Assembly optimization (10-27 cycles) should meet performance targets
- Hardware MMU adds complexity, cost, and development time
- Can be reconsidered later if performance proves insufficient
- Focus should be on getting software-only system working first

**Current Approach:**
- **Phase 1:** Implement PascalOS with software-only MemoryGuard ✅ **CURRENT**
- **Phase 2:** Optimize OSPointer to assembly (target: < 2 microseconds) ✅ **CURRENT**
- **Phase 3:** Hardware MMU - **DEFERRED** (not planned initially)

---

## 1. Current PascalOS Design

### 1.1 Software-Only MemoryGuard

**Current Status:**
- PascalOS uses **software-based MemoryGuard** (no hardware MMU)
- OSPointer operations require software bounds checking (20-40 cycles at 14 MHz)
- Memory protection is enforced via compiler + runtime checks
- Process isolation via bank-based separation (software-enforced)

**Performance Impact:**
- OSPointer access: 20-40 cycles (1.4-2.9 microseconds) in SuperPascal
- Target: < 14 cycles (< 1 microsecond) for acceptable performance
- **Gap:** 2-3x too slow without assembly optimization

### 1.2 Design Discrepancy

**Note:** The PascalOS README mentions "CPLD-based MMU" but the formal specifications explicitly state **NO hardware MMU**. This document explores whether a hardware MMU should be added.

---

## 2. Hardware MMU Options

### 2.1 CPLD-Based MMU

**What is a CPLD?**
- **CPLD (Complex Programmable Logic Device):** Programmable logic device with fixed architecture
- **Advantages:** Lower cost, lower power, simpler design, faster than FPGAs
- **Disadvantages:** Less flexible, smaller capacity than FPGAs
- **Cost:** $5-20 per chip
- **Examples:** Altera MAX II, Xilinx CoolRunner II, Lattice MachXO2

**CPLD MMU Design for 65C816:**
```
CPLD Functions:
1. Bank Register Interface (read/write PBR/DBR)
2. Address Translation (logical → physical bank mapping)
3. Bounds Checking (compare offset against bank size)
4. Permission Checking (read/write/execute flags)
5. Access Violation Detection (trap on violation)
6. Bank Table Lookup (O(1) hardware lookup)
```

**CPLD MMU Interface:**
- **Address Bus:** 24-bit (65C816 address bus)
- **Bank Registers:** PBR, DBR (8-bit each)
- **MMU Registers:** Bank mapping table, permission table
- **Control Signals:** MMU enable, trap on violation
- **Performance:** < 5 cycles for address translation + bounds check

**Example CPLD MMU Operation:**
```
1. CPU accesses memory at address (Bank:Offset)
2. CPLD receives address on address bus
3. CPLD looks up Bank in mapping table (hardware, < 1 cycle)
4. CPLD checks bounds (Offset < BankSize) (hardware, < 1 cycle)
5. CPLD checks permissions (hardware, < 1 cycle)
6. If valid: CPLD translates to physical address
7. If invalid: CPLD asserts trap signal (CPU exception)
8. Total overhead: < 5 cycles (vs 20-40 cycles software)
```

### 2.2 FPGA-Based MMU

**What is an FPGA?**
- **FPGA (Field-Programmable Gate Array):** Highly flexible programmable logic device
- **Advantages:** Very flexible, large capacity, can implement complex logic
- **Disadvantages:** Higher cost, higher power, more complex design
- **Cost:** $10-50 per chip
- **Examples:** Lattice iCE40, Xilinx Spartan-6, Altera Cyclone IV

**FPGA MMU Design:**
- Similar to CPLD but with more flexibility
- Can implement more complex features (TLB, cache, etc.)
- Can integrate other functions (video, I/O, etc.) in same chip
- More suitable for complex systems

**FPGA vs CPLD for PascalOS:**
- **CPLD:** Better for simple MMU (lower cost, lower power)
- **FPGA:** Better if integrating other functions (video, I/O)

### 2.3 Modern MMU Chips

**Dedicated MMU Chips:**
- Most modern MMU chips are designed for ARM/x86/RISC-V
- **No off-the-shelf MMU chips** for 65C816 available
- **Custom CPLD/FPGA solution required**

**Modern Memory Protection Units (MPUs):**
- ARM Cortex-M MPU (for ARM processors only)
- Not compatible with 65C816

**Conclusion:** Custom CPLD/FPGA implementation is the only viable option.

---

## 3. Hardware MMU Design for PascalOS

### 3.1 MMU Architecture

**Design Goals:**
- **Hardware-accelerated OSPointer checks** (< 5 cycles vs 20-40 cycles)
- **Bank-based memory protection** (64KB banks)
- **Process isolation** (per-process bank mapping)
- **Bounds checking** (hardware-enforced)
- **Permission checking** (read/write/execute flags)

**MMU Block Diagram:**
```
65C816 CPU
    ↓
Address Bus (24-bit)
    ↓
CPLD MMU
    ├─ Bank Mapping Table (256 entries)
    ├─ Bounds Checker (offset < 64KB)
    ├─ Permission Checker (R/W/X flags)
    └─ Trap Generator (violation → exception)
    ↓
Physical Memory (16MB)
```

### 3.2 MMU Register Interface

**MMU Control Registers (Memory-Mapped I/O):**
```
$FFE0: MMU_CTRL        - MMU enable/disable, mode
$FFE1: MMU_BANK_MAP    - Current process bank mapping (8 entries)
$FFE2: MMU_PERM        - Current process permissions
$FFE3: MMU_VIOLATION   - Last violation address (read-only)
$FFE4: MMU_STATUS      - MMU status flags
```

**Bank Mapping Table (per process):**
- 8 entries (one per logical bank 0-7)
- Each entry: Physical bank number (8-bit)
- Stored in CPLD internal memory
- Loaded via MMU_BANK_MAP register

**Permission Table (per process):**
- 8 entries (one per logical bank 0-7)
- Each entry: R/W/X flags (3 bits)
- Stored in CPLD internal memory
- Loaded via MMU_PERM register

### 3.3 MMU Operation

**Normal Memory Access:**
```
1. CPU generates address (Bank:Offset)
2. CPLD receives address on address bus
3. CPLD looks up logical bank in mapping table
4. CPLD checks bounds (Offset < 64KB) - always true for 16-bit offset
5. CPLD checks permissions (R/W/X)
6. If valid: CPLD allows access, translates to physical address
7. If invalid: CPLD asserts trap, CPU takes exception
```

**OSPointer Access (Hardware-Accelerated):**
```
1. OSPointer contains: BankID, Base, Length, Rights
2. Compiler generates: OS_MemRead(ptr, index)
3. Runtime checks:
   a. Index < Length (software check - 2-3 cycles)
   b. BankID valid (hardware MMU check - < 1 cycle)
   c. Permissions valid (hardware MMU check - < 1 cycle)
4. Hardware MMU performs address translation (< 1 cycle)
5. Memory access (2-4 cycles)
6. Total: 5-8 cycles (vs 20-40 cycles software-only)
```

**Performance Improvement:**
- **Software-only:** 20-40 cycles (1.4-2.9 microseconds)
- **Hardware MMU:** 5-8 cycles (0.36-0.57 microseconds)
- **Improvement:** 4-8x faster

### 3.4 MMU Integration with OSPointer

**Current OSPointer Structure:**
```pascal
type OSPointer[T] = record
  BankID: Byte;      // Physical bank number
  Base: Word;        // Base offset in bank
  Length: Word;      // Length in bytes
  Rights: Word;      // Read/Write/Execute flags
  Tag: Word;          // Capability tag (epoch)
end;
```

**With Hardware MMU:**
- **BankID:** Maps to logical bank (0-7) via MMU mapping table
- **Base/Length:** Still checked in software (bounds checking)
- **Rights:** Stored in MMU permission table (hardware-enforced)
- **Tag:** Still checked in software (capability validation)

**Hybrid Approach:**
- **Hardware MMU:** Bank mapping, permission checking, address translation
- **Software:** Bounds checking (index < Length), capability validation (Tag)

**Why Hybrid?**
- Hardware MMU can't easily check variable-length bounds (Length field)
- Capability tags (epoch) are too complex for simple CPLD
- Best of both worlds: Hardware for common checks, software for complex checks

---

## 4. Available CPLD/FPGA Options

### 4.1 Recommended CPLD Options

**1. Lattice MachXO2 (Recommended)**
- **Cost:** $5-15
- **Logic Cells:** 256-6864
- **Memory:** 2-240 KB
- **I/O Pins:** 22-335
- **Power:** Low (good for retro systems)
- **Tools:** Lattice Diamond (free)
- **Suitable for:** Simple MMU, bank mapping, basic protection

**2. Altera MAX II**
- **Cost:** $5-20
- **Logic Elements:** 240-2210
- **Memory:** 8-270 KB
- **I/O Pins:** 80-272
- **Power:** Low
- **Tools:** Quartus Prime Lite (free)
- **Suitable for:** Simple MMU, bank mapping

**3. Xilinx CoolRunner II**
- **Cost:** $5-15
- **Macrocells:** 32-512
- **I/O Pins:** 33-333
- **Power:** Very low
- **Tools:** ISE WebPack (free)
- **Suitable for:** Simple MMU (older but still available)

### 4.2 Recommended FPGA Options

**1. Lattice iCE40 (Recommended for Integration)**
- **Cost:** $10-30
- **Logic Cells:** 384-7680
- **Memory:** 16-128 KB
- **I/O Pins:** 21-206
- **Power:** Low
- **Tools:** Lattice iCEcube2 (free)
- **Suitable for:** MMU + other functions (video, I/O)

**2. Xilinx Spartan-6**
- **Cost:** $15-50
- **Logic Cells:** 3840-147443
- **Memory:** 108-4824 KB
- **I/O Pins:** 102-576
- **Power:** Medium
- **Tools:** ISE WebPack (free)
- **Suitable for:** Complex MMU + other functions

**3. Altera Cyclone IV**
- **Cost:** $15-40
- **Logic Elements:** 6272-149760
- **Memory:** 270-6480 KB
- **I/O Pins:** 72-532
- **Power:** Medium
- **Tools:** Quartus Prime Lite (free)
- **Suitable for:** Complex MMU + other functions

### 4.3 Cost-Benefit Analysis

**CPLD Solution:**
- **Cost:** $5-20 per board
- **Development Time:** 2-4 weeks (CPLD design)
- **Performance Gain:** 4-8x faster OSPointer
- **Complexity:** Low (simple logic)
- **Power:** Low (good for retro systems)
- **Recommendation:** ✅ **Best for PascalOS**

**FPGA Solution:**
- **Cost:** $10-50 per board
- **Development Time:** 4-8 weeks (FPGA design)
- **Performance Gain:** 4-8x faster OSPointer (same as CPLD)
- **Complexity:** Medium (more flexible)
- **Power:** Medium (higher than CPLD)
- **Recommendation:** ⚠️ **Only if integrating other functions**

---

## 5. Implementation Strategy

### 5.1 Phased Approach

**Phase 1: Software-Only (Current Design)**
- ✅ Implement PascalOS with software MemoryGuard
- ✅ Optimize OSPointer to assembly (10-27 cycles)
- ✅ Measure performance (target: < 2 microseconds)
- ✅ Validate system works correctly

**Phase 2: Hardware MMU Design (Optional)**
- Design CPLD MMU (if performance not acceptable)
- Implement MMU interface in HAL
- Add MMU detection and initialization
- Test hardware MMU functionality

**Phase 3: Hardware MMU Integration (Optional)**
- Modify OSPointer to use hardware MMU
- Optimize for hybrid hardware/software checks
- Measure performance improvement
- Validate correctness

### 5.2 HAL Integration

**MMU HAL Interface:**
```pascal
unit MMUHAL;

interface
  // MMU detection
  function MMU_IsAvailable: Boolean;
  
  // MMU control
  procedure MMU_Enable;
  procedure MMU_Disable;
  function MMU_IsEnabled: Boolean;
  
  // Bank mapping (per process)
  procedure MMU_SetBankMapping(logicalBank: Byte; physicalBank: Byte);
  function MMU_GetBankMapping(logicalBank: Byte): Byte;
  
  // Permissions (per process)
  procedure MMU_SetPermissions(bank: Byte; permissions: Byte);
  function MMU_GetPermissions(bank: Byte): Byte;
  
  // Violation handling
  function MMU_GetLastViolation: LongWord;
  procedure MMU_ClearViolation;
  
implementation
  // Platform-specific implementation
end.
```

**OSPointer Integration:**
- If MMU available: Use hardware for bank mapping + permissions
- If MMU not available: Use software-only (current design)
- Transparent to user code (HAL abstraction)

### 5.3 Backward Compatibility

**Requirement:** PascalOS **MUST** work without hardware MMU.

**Strategy:**
- **Default:** Software-only MemoryGuard (current design)
- **Optional:** Hardware MMU if available (detected at boot)
- **HAL Abstraction:** Kernel code doesn't know if MMU exists
- **Performance:** Hardware MMU improves performance but not required

---

## 6. Performance Impact Analysis

### 6.1 OSPointer Performance with Hardware MMU

**Current (Software-Only):**
- SuperPascal: 20-40 cycles (1.4-2.9 microseconds)
- Assembly: 10-27 cycles (0.7-1.9 microseconds)
- **Target:** < 14 cycles (< 1 microsecond)

**With Hardware MMU:**
- Bounds check (software): 2-3 cycles
- Bank mapping (hardware): < 1 cycle
- Permission check (hardware): < 1 cycle
- Address translation (hardware): < 1 cycle
- Memory access: 2-4 cycles
- **Total:** 5-8 cycles (0.36-0.57 microseconds)
- **Improvement:** 2-5x faster than assembly, 4-8x faster than SuperPascal

### 6.2 System-Wide Impact

**Memory-Intensive Program (500K accesses/second):**
- **Software-only (assembly):** 500K × 1.0 μs = 500 ms = **50% CPU time**
- **Hardware MMU:** 500K × 0.5 μs = 250 ms = **25% CPU time**
- **Savings:** 25% CPU time freed

**Heavy Memory Usage (1M accesses/second):**
- **Software-only (assembly):** 1000 ms = **100% CPU time** (at limit)
- **Hardware MMU:** 500 ms = **50% CPU time** (usable)
- **Savings:** System becomes usable (vs unusable)

### 6.3 Cost-Benefit

**Hardware MMU Benefits:**
- ✅ 2-5x faster OSPointer operations
- ✅ Hardware-enforced permissions (more secure)
- ✅ Lower CPU overhead (more CPU for applications)
- ✅ Better performance for memory-intensive programs

**Hardware MMU Costs:**
- ❌ Additional hardware ($5-20 per board)
- ❌ Development time (2-4 weeks CPLD design)
- ❌ Increased complexity (MMU interface, HAL changes)
- ❌ Testing and validation required

**Recommendation:**
- **Start with software-only** (proven, simpler)
- **Add hardware MMU later** if performance is insufficient
- **Make hardware MMU optional** (backward compatible)

---

## 7. Comparison with OS-9 Level 2

### 7.1 OS-9 Level 2 Hardware MMU

**GIME Chip (CoCo 3):**
- Integrated MMU in GIME chip
- 8KB block mapping (8 logical → 64 physical blocks)
- Hardware address translation
- Task 0/1 switching

**MEM_MAPPER2 (MC09):**
- Dedicated MMU chip
- 8KB block mapping
- Hardware address translation
- User/system mode switching

### 7.2 PascalOS Hardware MMU (Proposed)

**CPLD MMU:**
- 64KB bank mapping (8 logical → 256 physical banks)
- Hardware address translation
- Hardware permission checking
- Process isolation

**Key Differences:**
- **OS-9:** 8KB blocks (hardware MMU required)
- **PascalOS:** 64KB banks (software works, hardware optional)
- **OS-9:** MMU is mandatory for Level 2
- **PascalOS:** MMU is optional enhancement

---

## 8. Recommendations

### 8.1 Immediate (Phase 1) - ✅ CURRENT APPROACH

**Decision:** ✅ **Proceed with software-only MemoryGuard**

**Rationale:**
- Simpler design (no hardware dependency)
- Proven approach (works without MMU)
- Can optimize to assembly (10-27 cycles acceptable)
- Lower cost (no additional hardware)
- Faster development (no CPLD design needed)
- **"The juice is not worth the squeeze"** - benefits don't justify costs initially

**Action Items:**
1. Implement OSPointer in SuperPascal ✅
2. Optimize to assembly (target: < 2 microseconds) ✅ **IN PROGRESS**
3. Measure performance ✅ **PLANNED**
4. Validate system works correctly ✅ **PLANNED**

### 8.2 Future (Phase 2) - ⚠️ DEFERRED

**Decision:** ⚠️ **Hardware MMU DEFERRED - Not planned initially**

**Rationale:**
- Software-only approach is sufficient for educational goals
- Assembly optimization should meet performance targets
- Hardware MMU adds unnecessary complexity at this stage
- Can be reconsidered later if performance proves insufficient
- Focus should be on getting core system working first

**Conditions for Reconsidering Hardware MMU (Future):**
- Software-only performance is proven insufficient (< 2 microseconds not achievable even with assembly)
- Memory-intensive programs are unusable despite assembly optimization
- Hardware MMU development cost is justified by clear performance need
- Educational value of hardware MMU is high (advanced course material)

**If Reconsidering Hardware MMU (Future):**
1. Design CPLD MMU (Lattice MachXO2 recommended)
2. Implement MMU HAL interface
3. Add MMU detection and initialization
4. Modify OSPointer to use hardware checks
5. Measure performance improvement
6. Validate correctness

### 8.3 Design Principles

**Hardware MMU Design Principles:**
- ✅ **Optional:** System works without MMU
- ✅ **Transparent:** HAL abstraction hides MMU from kernel
- ✅ **Backward Compatible:** Existing code works with/without MMU
- ✅ **Educational:** Students can understand how MMU works
- ✅ **Cost-Effective:** CPLD solution (< $20 per board)

---

## 9. Conclusion

**Summary:**
- **Modern CPLD/FPGA solutions** are viable for implementing hardware MMU
- **Hardware MMU could improve OSPointer performance** by 4-8x
- **CPLD solution (Lattice MachXO2)** is recommended (low cost, low power)
- **Hardware MMU should be optional** (backward compatible)
- **Start with software-only** (simpler, proven)

**Final Decision:**
1. **Phase 1:** ✅ Implement PascalOS with software-only MemoryGuard (**CURRENT**)
2. **Phase 2:** ✅ Optimize OSPointer to assembly (target: < 2 microseconds) (**CURRENT**)
3. **Phase 3:** ⚠️ Hardware MMU - **DEFERRED** (not planned initially)
4. **Phase 4:** ⚠️ Hardware MMU integration - **DEFERRED** (not planned initially)

**Key Insight:**
Hardware MMU is a **performance optimization**, not a requirement. PascalOS can work perfectly well with software-only MemoryGuard. Hardware MMU would be a **nice-to-have enhancement** that improves performance but is not essential for the system to function.

**Decision Rationale:**
**"The juice is not worth the squeeze"** - The benefits of hardware MMU (4-8x performance improvement) do not justify the costs (hardware cost, development time, complexity) at this stage. Software-only MemoryGuard with assembly optimization should be sufficient for PascalOS's educational goals. Hardware MMU can be reconsidered in the future if performance proves insufficient, but it is not part of the initial implementation plan.

---

## 10. References

- **PascalOS Specifications:** `/PascalOS/OSspecification/`
- **OS-9 Level 2 MMU:** GIME chip (CoCo 3), MEM_MAPPER2 (MC09)
- **CPLD Options:** Lattice MachXO2, Altera MAX II, Xilinx CoolRunner II
- **FPGA Options:** Lattice iCE40, Xilinx Spartan-6, Altera Cyclone IV
- **Modern MMU Research:** CHERI, HardBound, MGX

---

**End of Analysis**
