# PascalOS Specification: Bootloader

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the bootloader requirements for PascalOS on the 65C816 processor. The bootloader is responsible for system initialization, CPU mode switching, kernel loading, and basic memory setup before transferring control to the SuperPascal kernel.

**IMPORTANT:** PascalOS does **NOT** have a hardware Memory Management Unit (MMU). Process isolation is provided by **MemoryGuard**, a software-based capability system. See the MemoryGuard specification for details.

**Implementation Language:** The bootloader **MUST** be primarily implemented in **65C816 assembly** because it requires direct CPU register manipulation, mode switching, and hardware initialization that cannot be performed in SuperPascal. The bootloader **MUST** hand off control to SuperPascal kernel code after initialization. Any high-level logic (e.g., file system access for kernel loading) **SHOULD** be minimal and **MAY** use SuperPascal if the compiler supports early-stage execution.

**Key Responsibilities:**
- CPU initialization and mode switching
- Hardware initialization
- Kernel loading from storage
- Basic memory bank setup
- Hand-off to SuperPascal kernel

---

## 2. Boot Sequence

**IMPORTANT:** PascalOS does **NOT** have a hardware Memory Management Unit (MMU). The bootloader does **NOT** configure or enable an MMU. Process isolation is provided by **MemoryGuard**, a software-based capability system implemented by the kernel after boot. See the MemoryGuard specification for details.

### 2.1 Power-On Reset

**REQUIREMENT:** On power-on, the 65C816 CPU **MUST** fetch the reset vector from ROM address `$FFFFC/$FFFFD`.

**INITIAL STATE:**
- CPU starts in **emulation mode** (6502-compatible)
- Access limited to lowest 64KB (bank $00)
- Stack must reside in bank $00
- Reset vector points to ROM boot code

**ROM LAYOUT:**
- **ROM Location:** Highest 32-64KB of address space (Bank $FF)
- **Reset Vector:** `$FFFFC/$FFFFD` (24-bit address)
- **Boot Code:** Minimal monitor/bootloader in ROM

### 2.2 CPU Initialization

**REQUIREMENT:** Bootloader **MUST** initialize CPU state before mode switch.

**INITIALIZATION SEQUENCE:**
1. Set program bank register (PBR) to $00
2. Set data bank register (DBR) to $00
3. Set direct page register (D) to $00
4. Initialize stack pointer (SP) to page $01 (emulation mode requirement)
5. Clear CPU flags as needed

**ASSEMBLY REQUIREMENT:** These steps **MUST** be in assembly (cannot be done in high-level language).

### 2.3 Native Mode Switch

**REQUIREMENT:** Bootloader **MUST** switch CPU from emulation mode to native 16-bit mode.

**SWITCH SEQUENCE:**
1. Execute `XCE` instruction to clear emulation flag
2. CPU now in native 16-bit mode
3. Full 24-bit address space accessible
4. 16-bit registers available
5. Relocate stack pointer to safe area (still in bank $00 initially)

**ASSEMBLY REQUIREMENT:** Mode switch **MUST** be in assembly (`XCE` instruction).

**POST-SWITCH STATE:**
- Native 16-bit mode active
- 24-bit addressing enabled
- Stack relocated to safe area
- Ready for kernel loading

### 2.4 Minimal Monitor

**REQUIREMENT:** ROM **MUST** include a minimal monitor for low-level operations.

**MONITOR CAPABILITIES:**
- Serial console output (for debugging)
- Simple command parsing (optional)
- Memory examination (for debugging)
- Register inspection (for debugging)

**PRIMARY FUNCTION:**
- Locate and load PascalOS kernel from storage

**IMPLEMENTATION:**
- Minimal size (few KB of assembly)
- Educational value (students can inspect)
- Debugging aid (examine system state)

### 2.5 Kernel Loading

**REQUIREMENT:** Bootloader **MUST** load kernel image from persistent storage into RAM.

**STORAGE SOURCES:**
- SD card (primary)
- Flash memory (alternative)
- Fixed ROM location (fallback)

**LOADING PROCESS:**
1. Locate kernel image on storage
   - Fixed filename: `KERNEL.MOD` (or similar)
   - Fixed location: First sector or known offset
   - Or: Search filesystem for kernel file
2. Read kernel image into RAM
   - Destination: Known physical address (e.g., Bank $00, offset $1000)
   - Size: Read from kernel header or fixed size
3. Verify kernel integrity (optional)
   - Checksum validation
   - Magic number check
   - Size validation

**STORAGE INTERFACE:**
- SD card via RP2350 co-processor (recommended)
- Or: Direct SPI interface (advanced)
- Or: Flash memory interface

**KERNEL FORMAT:**
- Relocatable module format
- Module header with metadata
- Position-independent code
- Entry point specified in header

### 2.6 MemoryGuard Initialization

**REQUIREMENT:** Bootloader **MUST** set up basic memory structures for MemoryGuard.

**IMPORTANT CLARIFICATION:**
- PascalOS **does NOT have a hardware MMU**
- There is **no hardware-enforced memory protection**
- Process isolation is provided by **MemoryGuard** (software-based capability system)
- MemoryGuard uses language restrictions, compiler checks, and OS-managed capabilities
- See MemoryGuard specification for full details

**INITIAL STATE:**
- Kernel loaded at known physical address (Bank $00)
- No hardware memory protection active
- Memory is bank-switched (65C816 native feature)
- Software-based isolation will be enforced by kernel

**MEMORY SETUP:**
1. Initialize bank table structure (if needed by bootloader)
2. Reserve Bank $00 for kernel (mark as allocated)
3. Reserve Bank $FF for ROM (mark as reserved)
4. Kernel will initialize full MemoryGuard system after hand-off

**BANK REGISTERS:**
- 65C816 has Data Bank Register (DBR) and Program Bank Register (PBR)
- These are used for bank switching (hardware feature)
- **NOT** for memory protection (no hardware enforcement)
- MemoryGuard uses these registers to help with process isolation (software-enforced)

**NO MMU CONFIGURATION:**
- There is no MMU to configure
- There is no page table to set up
- There is no address translation
- MemoryGuard provides software-based isolation instead

**ASSEMBLY REQUIREMENT:** Basic memory setup **MUST** be in assembly (direct hardware access).

### 2.7 Hand-off to Kernel

**REQUIREMENT:** Bootloader **MUST** transfer control to kernel entry point cleanly.

**HAND-OFF SEQUENCE:**
1. Set CPU registers for kernel entry
   - Program bank register (PBR) to kernel's bank ($00)
   - Stack pointer to kernel's stack area
   - Data bank register (DBR) to kernel's bank ($00)
2. Clear or set CPU flags as required
3. Load kernel entry point address
4. Jump to kernel entry point

**ENTRY POINT:**
- Specified in kernel module header
- Typically: `KernelStart` procedure in SuperPascal
- First high-level language code to execute

**TRANSITION:**
- From: Assembly bootloader code
- To: SuperPascal kernel code
- Clean hand-off with known CPU state

**POST-HAND-OFF:**
- Kernel will initialize MemoryGuard system
- Kernel will set up bank table and free bank list
- Kernel will initialize process isolation mechanisms
- All memory protection is software-based (MemoryGuard)

---

## 3. Bootloader Implementation

### 3.1 Code Organization

**REQUIREMENT:** Bootloader **MUST** be primarily in assembly with minimal high-level code.

**STRUCTURE:**
```
bootloader/
├── reset.asm          # Reset vector handler
├── init.asm           # CPU initialization
├── monitor.asm        # Minimal monitor
├── loader.asm         # Kernel loading
├── memory.asm         # Basic memory setup
└── handoff.asm        # Kernel hand-off
```

**ASSEMBLY REQUIREMENTS:**
- Reset vector handling
- CPU mode switching
- Hardware register manipulation
- Basic memory bank setup
- Low-level I/O (storage access)

**NOTE:** There is no MMU configuration code because PascalOS does not have a hardware MMU. MemoryGuard provides software-based process isolation.

**HIGH-LEVEL CODE:**
- None in bootloader (all assembly)
- Kernel entry point is first SuperPascal code

### 3.2 Storage Access

**REQUIREMENT:** Bootloader **MUST** support loading kernel from SD card.

**PRIMARY METHOD: RP2350 Co-Processor**
- Communication: SPI/UART/I2C to RP2350
- Protocol: Simple command protocol
- Commands: `READ <sector> <count>`, `OPEN <file>`, etc.
- RP2350 handles: SD card interface, FAT32 filesystem

**ALTERNATIVE METHOD: Direct SPI**
- Bit-banging SPI via VIA (advanced)
- Direct SD card communication
- Requires FAT32 implementation in bootloader (complex)

**RECOMMENDED:** Use RP2350 co-processor for simplicity.

### 3.3 Kernel Image Format

**REQUIREMENT:** Kernel **MUST** be in relocatable module format.

**MODULE HEADER:**
```pascal
type
  ModuleHeader = record
    Magic: DWord;           // Magic number (e.g., $50415343 = "PASC")
    Version: Word;          // Module version
    Type: Byte;             // Module type (kernel, driver, etc.)
    Size: DWord;            // Module size in bytes
    EntryPoint: DWord;      // Entry point offset
    CodeSize: DWord;        // Code section size
    DataSize: DWord;        // Data section size
    RelocCount: Word;       // Number of relocation entries
    // ... relocation entries ...
  end;
```

**REQUIREMENTS:**
- Position-independent code
- Relocation entries for address fixups
- Entry point specified
- Size information for loading

### 3.4 Error Handling

**REQUIREMENT:** Bootloader **MUST** handle errors gracefully.

**ERROR CONDITIONS:**
- Kernel file not found
- Kernel file corrupted
- Insufficient memory
- Memory setup failure
- Storage access failure

**ERROR RESPONSES:**
- Display error message (serial console)
- Halt system (infinite loop)
- Or: Return to monitor for user intervention

**ERROR MESSAGES:**
- Clear, human-readable messages
- Indicate what failed and why
- Suggest recovery steps if possible

---

## 4. Bootloader Storage

### 4.1 Storage Location

**REQUIREMENT:** Bootloader **MUST** be stored in non-volatile memory.

**OPTIONS:**
1. **ROM (Recommended):** Bootloader in system ROM
   - Permanent, cannot be corrupted
   - Always available on power-on
   - Cannot be updated (hardware change required)

2. **FRAM (Alternative):** Bootloader in FRAM
   - Updatable via firmware update
   - Non-volatile, fast writes
   - 8KB sufficient for bootloader

3. **SD Card (Not Recommended):** Bootloader on SD card
   - Requires minimal ROM to load from SD
   - More complex, less reliable
   - Not recommended for production

**RECOMMENDED:** Bootloader in ROM, kernel on SD card.

### 4.2 Bootloader Size

**REQUIREMENT:** Bootloader **MUST** be minimal in size.

**TARGET SIZE:**
- 4-8KB total
- Fits in small ROM or FRAM
- Keeps complexity low

**SIZE BREAKDOWN:**
- Reset/Init: ~1KB
- Monitor: ~2KB
- Loader: ~2KB
- Memory Setup: ~0.5KB
- Hand-off: ~0.5KB
- **Total: ~6KB**

---

## 5. Kernel Entry Point

### 5.1 Entry Point Signature

**REQUIREMENT:** Kernel entry point **MUST** be a procedure with known signature.

**SIGNATURE:**
```pascal
procedure KernelStart;
```

**PARAMETERS:**
- None (bootloader sets up environment)
- Or: Boot info structure pointer (optional)

**RETURN:**
- Never returns (kernel runs indefinitely)

### 5.2 Initial Kernel Tasks

**REQUIREMENT:** Kernel entry point **MUST** perform early initialization.

**INITIALIZATION SEQUENCE:**
1. Initialize MemoryGuard system
   - Set up bank table
   - Initialize free bank list
   - Reserve kernel and ROM banks
   - Set up OSPointer capability system
2. Set up internal data structures
   - Free memory lists
   - Process control blocks
   - Module directory
   - Device tables
3. Initialize system services
   - Scheduler
   - Memory manager (MemoryGuard)
   - Device manager
4. Create first process (init)
   - Allocate process descriptor
   - Assign memory banks (via MemoryGuard)
   - Load init module (shell or initial program)
   - Add to ready queue
5. Start scheduler
   - Transfer control to first process
   - Begin cooperative multitasking

---

## 6. Bootloader Update

### 6.1 Update Mechanism

**REQUIREMENT:** Bootloader **SHOULD** support firmware updates (if in FRAM).

**UPDATE PROCESS:**
1. Load new bootloader from SD card
2. Verify bootloader integrity
3. Write new bootloader to FRAM
4. Reboot system

**SAFETY:**
- Verify before writing
- Keep backup copy if possible
- Recovery mechanism if update fails

### 6.2 Update Restrictions

**REQUIREMENT:** Bootloader updates **MUST** be carefully controlled.

**RESTRICTIONS:**
- Only from trusted sources
- Verification required
- Recovery mechanism needed
- User confirmation recommended

---

## 7. Compliance

### 7.1 Mandatory Requirements

The following requirements are **MANDATORY**:

1. Reset vector handling
2. CPU initialization (emulation mode)
3. Native mode switch (XCE instruction)
4. Kernel loading from storage
5. Basic memory bank setup (for MemoryGuard)
6. Clean hand-off to kernel
7. Error handling
8. Assembly implementation for low-level operations

**IMPORTANT:** There is **NO MMU configuration** because PascalOS does not have a hardware MMU. MemoryGuard provides software-based process isolation.

### 7.2 Recommended Practices

The following practices are **RECOMMENDED**:

1. Minimal monitor for debugging
2. Kernel integrity verification
3. Bootloader update mechanism (if in FRAM)
4. Clear error messages
5. Recovery mechanisms
6. MemoryGuard initialization preparation

---

## 8. References

- 65C816 Processor Specification
- PascalOS Architecture Documentation
- Module Format Specification
- **PascalOS MemoryGuard Specification** - Software-based process isolation (no hardware MMU)
- Bank Sizing Specification

---

## 9. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | December 2024 | Initial specification |

---

**End of Specification**
