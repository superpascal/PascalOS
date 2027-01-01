# PascalOS Specification: Kernel and Userland on SD Card

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification  
**References:** Filesystem Specification, Bootloader Specification

---

## 1. Overview

This specification defines how the PascalOS kernel and userland programs are stored and loaded from SD card. Both kernel and userland are stored as **relocatable modules** in the system partition, allowing for updates and extensions without hardware changes.

**Implementation Language:** Module format definition and module storage/loading code **MUST** be implemented in **SuperPascal**. Module format structures, module directory management, and module caching **MUST** all be in SuperPascal. Module loading uses the Module Loading and Linking specification (10_Module_Loading_Linking.md), which is also SuperPascal.

**Key Concepts:**
- **Module Format:** Relocatable modules with headers
- **System Partition:** Kernel and base userland stored here
- **User Partition:** User programs and extensions
- **Module Directory:** Runtime tracking of loaded modules
- **Module Caching:** Modules cached in RAM for performance

---

## 2. Storage Layout

### 2.1 System Partition Structure

**REQUIREMENT:** System partition **MUST** contain kernel and base userland.

**DIRECTORY STRUCTURE:**
```
/System/
├── KERNEL.MOD          # PascalOS kernel
├── Drivers/
│   ├── VIDEO.MOD      # Video driver
│   ├── KEYBOARD.MOD   # Keyboard driver
│   ├── MOUSE.MOD      # Mouse driver
│   ├── SERIAL.MOD     # Serial port driver
│   └── PRINTER.MOD    # Printer driver
├── Services/
│   ├── FILESYS.MOD    # File system service
│   ├── SCHEDULER.MOD  # Scheduler service
│   └── MEMORY.MOD     # Memory manager service
└── Userland/
    ├── SHELL.MOD      # Command shell
    ├── EDIT.MOD       # Text editor
    ├── LIST.MOD       # File lister
    └── ...            # Other base utilities
```

**PARTITION SIZE:**
- Minimum: 1MB
- Recommended: 2MB
- Maximum: 4MB (sufficient for kernel + base userland)

### 2.2 User Partition Structure

**REQUIREMENT:** User partition **MAY** contain user programs and data.

**DIRECTORY STRUCTURE:**
```
/User/
├── Programs/           # User programs
├── Games/             # Games
├── Documents/         # User documents
└── Extensions/        # User extensions
```

**PARTITION SIZE:**
- Remainder of SD card
- Typically: 28-30MB (on 32GB card)
- User-managed space

---

## 3. Module Format

### 3.1 Module Header

**REQUIREMENT:** All modules **MUST** begin with a module header.

**HEADER STRUCTURE:**
```pascal
type
  ModuleType = (mtKernel, mtDriver, mtService, mtProgram, mtLibrary, mtData);
  
  ModuleHeader = record
    Magic: DWord;           // Magic number: $50415343 = "PASC"
    Version: Word;          // Module version (major.minor)
    Type: ModuleType;       // Module type
    Size: DWord;            // Total module size in bytes
    EntryPoint: DWord;      // Entry point offset (0 if no entry)
    CodeSize: DWord;        // Code section size
    DataSize: DWord;        // Data section size
    StackSize: Word;        // Required stack size
    HeapSize: Word;         // Required heap size
    RelocCount: Word;       // Number of relocation entries
    ExportCount: Word;      // Number of exported symbols
    ImportCount: Word;      // Number of imported symbols
    Name: array[0..15] of Char;  // Module name (null-terminated)
    // ... relocation entries ...
    // ... export table ...
    // ... import table ...
  end;
```

**MAGIC NUMBER:**
- `$50415343` = "PASC" (PascalOS)
- Used to verify module format
- Must be at offset 0

### 3.2 Module Sections

**REQUIREMENT:** Modules **MUST** contain code and data sections.

**SECTIONS:**
1. **Header:** Module metadata (fixed size)
2. **Code Section:** Executable code (position-independent)
3. **Data Section:** Initialized data
4. **Relocation Entries:** Address fixups (if needed)
5. **Export Table:** Exported symbols (for linking)
6. **Import Table:** Imported symbols (for linking)

**LAYOUT:**
```
[Header] [Code] [Data] [Relocations] [Exports] [Imports]
```

### 3.3 Position-Independent Code

**REQUIREMENT:** Module code **MUST** be position-independent.

**REQUIREMENTS:**
- No absolute addresses in code
- PC-relative addressing
- Relocation entries for any absolute references
- Can be loaded at any address

**BENEFITS:**
- Modules can be loaded anywhere in memory
- No address conflicts
- Easy to relocate
- Supports module sharing

---

## 4. Kernel Module

### 4.1 Kernel Storage

**REQUIREMENT:** Kernel **MUST** be stored as `KERNEL.MOD` in system partition.

**LOCATION:**
- Path: `/System/KERNEL.MOD`
- Fixed filename for bootloader
- First file loaded on boot

**SIZE:**
- Typical: 64-128KB
- Maximum: 256KB (4 banks)
- Includes: Core kernel, scheduler, memory manager

### 4.2 Kernel Loading

**REQUIREMENT:** Bootloader **MUST** load kernel from SD card.

**LOADING SEQUENCE:**
1. Bootloader opens `/System/KERNEL.MOD`
2. Bootloader reads module header
3. Bootloader verifies magic number and version
4. Bootloader allocates memory for kernel
5. Bootloader reads code and data sections
6. Bootloader performs relocations (if needed)
7. Bootloader transfers control to kernel entry point

**MEMORY ALLOCATION:**
- Kernel loaded into Bank $00 (reserved for kernel)
- Code section: Top of bank
- Data section: After code
- Stack: Separate area

### 4.3 Kernel Entry Point

**REQUIREMENT:** Kernel **MUST** have entry point `KernelStart`.

**SIGNATURE:**
```pascal
procedure KernelStart;
```

**RESPONSIBILITIES:**
1. Initialize kernel data structures
2. Initialize system services
3. Load base userland modules
4. Create init process
5. Start scheduler

---

## 5. Userland Modules

### 5.1 Base Userland

**REQUIREMENT:** Base userland **MUST** be stored in system partition.

**BASE PROGRAMS:**
- `SHELL.MOD` - Command shell
- `EDIT.MOD` - Text editor
- `LIST.MOD` - File lister
- `COPY.MOD` - File copier
- `DELETE.MOD` - File deleter
- `DATE.MOD` - Date/time utility
- `HELP.MOD` - Help system

**STORAGE:**
- Path: `/System/Userland/`
- Loaded during kernel initialization
- Cached in RAM for fast access

### 5.2 User Programs

**REQUIREMENT:** User programs **MAY** be stored in user partition.

**STORAGE:**
- Path: `/User/Programs/`
- User-managed
- Loaded on demand

**LOADING:**
1. User requests program execution
2. Kernel searches for program file
3. Kernel loads program into process address space
4. Kernel starts program execution

---

## 6. Module Loading

### 6.1 Module Loader

**REQUIREMENT:** Kernel **MUST** provide module loading functionality.

**LOADING PROCESS:**
1. Open module file on SD card
2. Read module header
3. Verify module format (magic, version)
4. Check if module already loaded (module directory)
5. Allocate memory for module
6. Read code section
7. Read data section
8. Perform relocations
9. Resolve imports (if any)
10. Add module to module directory
11. Return module handle

**MODULE DIRECTORY:**
```pascal
type
  ModuleEntry = record
    Name: string;
    Handle: Pointer;
    LoadCount: Word;  // Reference count
    Address: DWord;   // Load address
  end;
  
var
  ModuleDirectory: array of ModuleEntry;
```

### 6.2 Module Caching

**REQUIREMENT:** Modules **SHOULD** be cached in RAM.

**CACHING STRATEGY:**
- First load: Read from SD card, cache in RAM
- Subsequent loads: Use cached copy (increment reference count)
- Unload: Decrement reference count, free when count = 0

**BENEFITS:**
- Faster program startup
- Reduced SD card wear
- Better performance

**MEMORY MANAGEMENT:**
- Cached modules consume RAM
- May need to unload unused modules
- LRU (Least Recently Used) eviction (optional)

### 6.3 Module Sharing

**REQUIREMENT:** Modules **MAY** be shared between processes.

**SHARING:**
- Code section: Read-only, can be shared
- Data section: Per-process copy
- Multiple processes can use same module code

**BENEFITS:**
- Memory efficiency
- Faster process creation
- Supports reentrant code

---

## 7. Module Relocation

### 7.1 Relocation Entries

**REQUIREMENT:** Modules **MAY** contain relocation entries.

**RELOCATION TYPES:**
- Absolute address fixup
- Relative address fixup
- Bank number fixup
- Import symbol resolution

**RELOCATION PROCESS:**
1. Load module at target address
2. For each relocation entry:
   - Read address to fix
   - Calculate new address (base + offset)
   - Write new address
3. Resolve imports (if any)

### 7.2 Import/Export

**REQUIREMENT:** Modules **MAY** export and import symbols.

**EXPORT TABLE:**
- List of exported symbols (procedures, variables)
- Used by other modules for linking

**IMPORT TABLE:**
- List of imported symbols
- Resolved at load time
- Links to exported symbols in other modules

**DYNAMIC LINKING:**
- Modules can link to other modules
- Resolved at load time
- Supports modular design

---

## 8. Update Mechanism

### 8.1 Kernel Update

**REQUIREMENT:** Kernel **MAY** be updated via SD card.

**UPDATE PROCESS:**
1. Load new kernel to temporary location
2. Verify kernel integrity
3. Replace old kernel file
4. Reboot system

**SAFETY:**
- Verify before replacing
- Keep backup copy
- Recovery mechanism if update fails

### 8.2 Userland Update

**REQUIREMENT:** Userland programs **MAY** be updated via SD card.

**UPDATE PROCESS:**
1. Load new program to temporary location
2. Verify program integrity
3. Replace old program file
4. Unload cached copy (if any)
5. Reload on next use

---

## 9. Compliance

### 9.1 Mandatory Requirements

The following requirements are **MANDATORY**:

1. Module format with header
2. Kernel stored as `KERNEL.MOD`
3. Base userland in system partition
4. Module loading functionality
5. Module directory tracking
6. Position-independent code
7. Relocation support

### 9.2 Recommended Practices

The following practices are **RECOMMENDED**:

1. Module caching in RAM
2. Module sharing between processes
3. Import/export for dynamic linking
4. Update mechanism
5. Module verification

---

## 10. References

- Filesystem Specification
- Bootloader Specification
- Module Format Documentation

---

## 11. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | December 2024 | Initial specification |

---

**End of Specification**
