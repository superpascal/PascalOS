# Zeal-8-bit-OS Analysis for PascalOS

**Date:** December 2024  
**Purpose:** Analyze Zeal-8-bit-OS to identify useful specifications, kernel design patterns, and functionality that can be adapted for PascalOS

---

## Executive Summary

Zeal-8-bit-OS is a **mono-threaded, ROM-able operating system** written entirely in Z80 assembly for Z80 computers. It is inspired by Linux and CP/M, designed for simplicity and portability. While PascalOS targets the 65C816 (not Z80), many design patterns and concepts are directly applicable.

**Key Findings:**
- ✅ **Virtual File System (VFS)** architecture - excellent abstraction layer
- ✅ **Syscall table** with standardized interface - clean ABI design
- ✅ **Driver model** with unified interface - modular and extensible
- ✅ **Disk abstraction** (26 disks A-Z) - simple and effective
- ✅ **File system abstraction** - supports multiple FS types
- ✅ **Unified device/file/directory interface** - elegant design
- ✅ **Romdisk** concept - useful for embedded init programs
- ✅ **Configurable kernel** (menuconfig) - build-time configuration
- ✅ **Portable target system** - clean separation of kernel and target code

---

## 1. Virtual File System (VFS) Architecture

### 1.1 ZealOS VFS Design

**ARCHITECTURE:**
```
User Program
    ↓
VFS (Virtual File System)
    ↓
    ├──→ Disk Module
    │       └──→ File System (ZealFS, RawTable, FAT16)
    │
    └──→ Driver Module
            └──→ Driver Implementation (video, keyboard, serial, etc.)
```

**KEY CONCEPTS:**
- **Unified Interface:** Files, directories, and drivers all use same API (open, read, write, close, seek, ioctl)
- **Device Table:** Array of opened "devs" (can be file, directory, or driver)
- **Standard I/O:** STDIN (1) and STDOUT (0) are special device entries
- **Path Resolution:** VFS determines if path is file or driver based on prefix (`#` for drivers)

### 1.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **VFS abstraction layer** - Perfect fit for PascalOS
- ✅ **Unified device/file/directory interface** - Matches PascalOS design goals
- ✅ **Driver registration system** - Can be adapted for SuperPascal
- ✅ **Standard I/O concept** - Already planned, can use ZealOS approach

**RECOMMENDATION:**
Create a **VFS specification** for PascalOS based on ZealOS design, adapted for:
- SuperPascal language (not assembly)
- 65C816 architecture (not Z80)
- OSPointer-based memory (not raw pointers)
- MemoryGuard integration

---

## 2. Syscall System

### 2.1 ZealOS Syscall Design

**SYSCALL TABLE (27 syscalls):**
```
0  - read      | 9  - chdir     | 18 - msleep
1  - write     | 10 - curdir    | 19 - settime
2  - open      | 11 - opendir   | 20 - gettime
3  - close     | 12 - readdir   | 21 - setdate
4  - dstat     | 13 - rm        | 22 - getdate
5  - stat      | 14 - mount     | 23 - map
6  - seek      | 15 - exit      | 24 - swap
7  - ioctl     | 16 - exec      | 25 - palloc
8  - mkdir     | 17 - dup       | 26 - pfree
```

**SYSCALL INTERFACE:**
- Syscall number in register `L`
- Parameters in specific registers (H, BC, DE, etc.)
- Invoke via `RST $08` instruction
- Return value in register `A`
- Error codes standardized

**PARAMETER CONSTRAINTS:**
- Buffers must not cross 16KB page boundaries
- All parameters validated before processing
- Clear register usage conventions

### 2.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **Syscall table approach** - Clean, extensible
- ✅ **Standardized error codes** - Already planned
- ✅ **Parameter validation** - Essential for safety
- ✅ **Register conventions** - Adapt to 65C816 registers

**DIFFERENCES:**
- PascalOS uses **software interrupts** (not RST instructions)
- PascalOS uses **SuperPascal procedures** (not assembly)
- PascalOS has **MemoryGuard** (additional validation)

**RECOMMENDATION:**
Create a **Syscall Specification** for PascalOS with:
- Syscall table (similar to ZealOS)
- Parameter passing conventions (65C816-specific)
- Error code standardization
- Integration with MemoryGuard

---

## 3. Driver Model

### 3.1 ZealOS Driver Design

**DRIVER STRUCTURE:**
```assembly
SECTION DRV_VECTORS
DEFB "DRV0"              ; Driver name (4 chars)
DEFW my_driver0_init     ; Initialization
DEFW my_driver0_read     ; Read function
DEFW my_driver0_write    ; Write function
DEFW my_driver0_open     ; Open function
DEFW my_driver0_close    ; Close function
DEFW my_driver0_seek     ; Seek function
DEFW my_driver0_ioctl    ; I/O control
DEFW my_driver0_deinit   ; Deinitialization
```

**DRIVER INTERFACE:**
- Standard function table (8 functions)
- Driver registration with VFS
- Driver lookup by name
- Unified interface (same as files)

**DRIVER TYPES:**
- Video drivers (text mode, graphics)
- Keyboard drivers (PS/2, parallel)
- Serial drivers (UART)
- Storage drivers (CompactFlash, SD card)

### 3.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **Driver function table** - Can use SuperPascal procedure pointers
- ✅ **Driver registration** - Fits PascalOS modular design
- ✅ **Unified interface** - Matches VFS design
- ✅ **Driver lookup** - Simple and effective

**RECOMMENDATION:**
Create a **Driver Model Specification** for PascalOS:
- Driver structure (SuperPascal record type)
- Driver registration API
- Driver lookup mechanism
- Integration with VFS

---

## 4. File System Design

### 4.1 ZealOS File Systems

**SUPPORTED FILE SYSTEMS:**
1. **RawTable** - Simple table-based FS
2. **ZealFS** - Custom filesystem with bitmap allocation
3. **FAT16** - Standard FAT16 (planned/partial)
4. **HostFS** - Host filesystem (for emulation)

**ZEALFS DESIGN:**
- Page-based allocation (256-65536 bytes per page)
- Bitmap for free page tracking
- Directory entries (32 bytes each)
- File metadata (name, size, date, flags)
- Hierarchical directory structure

**FILE ENTRY STRUCTURE:**
```assembly
zealfs_entry_flags  DS.B 1      ; Flags (occupied, is_dir, etc.)
zealfs_entry_name   DS.B 16     ; Filename (8.3 format)
zealfs_entry_start  DS.B 2      ; Start page index
zealfs_entry_size   DS.B 4      ; File size in bytes
zealfs_entry_date   DS.B DATE_STRUCT_SIZE
zealfs_entry_rsvd   DS.B 1
```

### 4.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **File system abstraction** - Already planned (FAT32)
- ✅ **Multiple FS support** - Can add ZealFS or similar
- ✅ **Directory structure** - Useful reference
- ✅ **Metadata design** - Can adapt for PascalOS

**DIFFERENCES:**
- PascalOS uses **FAT32** (via RP2350)
- PascalOS has **SD card** (not CompactFlash)
- PascalOS uses **OSPointer** (not raw pointers)

**RECOMMENDATION:**
Consider adding **custom filesystem** option (like ZealFS) for:
- Educational value (students can understand it)
- Better performance (optimized for 65C816)
- Simpler than FAT32 (easier to implement)

---

## 5. Disk Abstraction

### 5.1 ZealOS Disk Model

**DISK CONCEPT:**
- Up to 26 disks (A-Z drive letters)
- Each disk can be mounted with a filesystem
- Disk abstraction separates physical storage from filesystem
- Disk drivers handle low-level I/O

**MOUNT OPERATION:**
```assembly
mount(device, letter, filesystem)
```
- `device` - Physical storage device
- `letter` - Drive letter (A-Z)
- `filesystem` - FS type (ZealFS, RawTable, etc.)

### 5.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **Drive letter concept** - Simple and familiar
- ✅ **Mount operation** - Useful for SD card partitions
- ✅ **Disk abstraction** - Separates storage from filesystem

**RECOMMENDATION:**
Consider **drive letter system** for PascalOS:
- `A:` - System partition (kernel, userland)
- `B:` - User partition (user files)
- `C:` - Additional storage (if available)

---

## 6. Romdisk Concept

### 6.1 ZealOS Romdisk

**CONCEPT:**
- Read-only filesystem embedded in ROM
- Contains initial programs (`init.bin` and utilities)
- Accessed via special filesystem driver
- Programs loaded from romdisk at boot

**CONTENTS:**
- `init.bin` - Initial shell/program
- Utilities: `cat`, `ls`, `cp`, `rm`, `mkdir`, `cd`, `echo`, `date`, `sleep`, etc.
- All embedded in ROM image

### 6.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **Romdisk for init** - Useful for boot programs
- ✅ **Embedded utilities** - Can include base userland
- ✅ **Read-only storage** - Safe, can't be corrupted

**RECOMMENDATION:**
Consider **romdisk option** for PascalOS:
- Embed base userland in ROM (optional)
- Faster boot (no SD card access for init)
- Fallback if SD card fails
- Educational value (see how embedded systems work)

---

## 7. Kernel Configuration System

### 7.1 ZealOS Configuration

**MENUCONFIG SYSTEM:**
- Python-based `kconfiglib` for configuration
- Build-time configuration options
- Generates `osconfig.asm` with configuration values
- Options include:
  - Maximum opened files
  - Maximum path length
  - MMU vs no-MMU mode
  - Target-specific options
  - Feature flags

**CONFIGURATION OPTIONS:**
```c
CONFIG_KERNEL_MAX_OPENED_DEVICES
CONFIG_KERNEL_MAX_PATH_LENGTH
CONFIG_KERNEL_TARGET_HAS_MMU
CONFIG_KERNEL_STACK_ADDR
CONFIG_KERNEL_MAX_NESTED_PROGRAMS
```

### 7.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **Build-time configuration** - Very useful
- ✅ **Feature flags** - Enable/disable features
- ✅ **Target-specific options** - Platform configuration

**RECOMMENDATION:**
Create **Configuration System** for PascalOS:
- Use CMake or similar (already planned)
- Configuration file for build options
- Generate configuration header for SuperPascal
- Options for:
  - Maximum processes
  - Maximum mailboxes
  - Maximum opened files
  - MemoryGuard options
  - Target-specific features

---

## 8. Target Portability

### 8.1 ZealOS Portability

**ARCHITECTURE:**
```
kernel/          - Core kernel (platform-independent)
target/          - Platform-specific code
    ├── zeal8bit/
    ├── trs80/
    └── agon/
```

**SEPARATION:**
- Kernel code is platform-independent
- Target code handles:
  - MMU interface
  - Interrupt vectors
  - Hardware initialization
  - Device drivers
  - Linker scripts

### 8.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **Clean separation** - Already planned
- ✅ **Target abstraction** - Useful for multiple platforms
- ✅ **Modular design** - Matches PascalOS goals

**RECOMMENDATION:**
Maintain **target abstraction** in PascalOS:
- Core kernel in SuperPascal (platform-independent)
- Target-specific code in separate directories
- Clean interfaces between kernel and target

---

## 9. Program Execution Model

### 9.1 ZealOS Execution

**EXEC SYSCALL:**
- `exec(name, argv, mode)` - Execute program
- Two modes:
  - `EXEC_OVERRIDE_PROGRAM` - Replace current program
  - `EXEC_PRESERVE_PROGRAM` - Keep current, load new (nested)
- Maximum nesting depth (configurable)
- Shared device table between programs
- Exit code returned to parent

**PROGRAM LOADING:**
- Load binary from filesystem
- Map to user pages (MMU mode)
- Jump to entry point
- Clean up on exit

### 9.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **Exec syscall** - Already planned
- ✅ **Nested execution** - Useful for shell/scripts
- ✅ **Exit codes** - Standard practice
- ⚠️ **Shared device table** - May conflict with process isolation

**DIFFERENCES:**
- PascalOS has **process isolation** (MemoryGuard)
- PascalOS uses **module format** (not raw binaries)
- PascalOS has **cooperative multitasking** (not mono-threaded)

**RECOMMENDATION:**
Adapt **exec model** for PascalOS:
- Support nested execution (shell → program → sub-program)
- Maintain process isolation (separate device tables)
- Use module format (relocatable modules)
- Return exit codes to parent

---

## 10. Error Handling

### 10.1 ZealOS Error Codes

**ERROR CODES:**
```assembly
ERR_SUCCESS = 0
ERR_FAILURE = 1
ERR_NOT_IMPLEMENTED = 2
ERR_NO_MORE_ENTRY = 3
ERR_INVALID_PARAMETER = 4
ERR_INVALID_SYSCALL = 5
ERR_CANNOT_READ = 6
ERR_CANNOT_WRITE = 7
...
```

**ERROR PROPAGATION:**
- All syscalls return error code in register A
- `0` = success, non-zero = error
- Error codes are standardized
- User programs check return values

### 10.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **Standardized error codes** - Essential
- ✅ **Error propagation** - Already planned
- ✅ **Return value convention** - Simple and effective

**RECOMMENDATION:**
Create **Error Code Specification** for PascalOS:
- Standard error codes (similar to ZealOS)
- Error code constants in SuperPascal
- Error handling guidelines
- Integration with exception system (if used)

---

## 11. Userland Programs

### 11.1 ZealOS Userland

**BASE PROGRAMS:**
- `init` - Shell/interactive command processor
- `cat` - Display file contents
- `ls` - List directory
- `cp` - Copy file
- `rm` - Remove file
- `mkdir` - Create directory
- `cd` - Change directory
- `echo` - Echo text
- `date` - Date/time utility
- `sleep` - Sleep/delay
- `hexdump` - Hex dump utility
- `less` - Pager (view file)
- `uart` - UART configuration
- `xfer` - File transfer

**PROGRAM STRUCTURE:**
- Written in Z80 assembly
- Use syscall interface
- Standard entry point
- Exit with code

### 11.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **Program list** - Similar to PascalOS requirements
- ✅ **Shell concept** - Already planned
- ✅ **Utility programs** - Reference for implementation

**DIFFERENCES:**
- PascalOS programs in **SuperPascal** (not assembly)
- PascalOS uses **module format** (not raw binaries)
- PascalOS has **cooperative multitasking** (not mono-threaded)

**RECOMMENDATION:**
Use ZealOS userland as **reference** for:
- Program functionality
- Command-line interface design
- Error handling patterns
- User experience

---

## 12. Memory Management

### 12.1 ZealOS Memory Model

**MMU MODE:**
- 4 virtual pages of 16KB each
- Page 0: Kernel (fixed, never swapped)
- Page 1-3: User programs (swappable)
- Maximum program size: 48KB (3 pages)

**NO-MMU MODE:**
- Single address space
- Kernel and user share memory
- No isolation
- Simpler but less safe

**PAGE ALLOCATION:**
- `palloc()` - Allocate page
- `pfree(page)` - Free page
- `map(dst, src)` - Map physical to virtual

### 12.2 Applicability to PascalOS

**ADAPTATION:**
- ⚠️ **Different architecture** - 65C816 vs Z80
- ⚠️ **Different page size** - 64KB banks vs 16KB pages
- ✅ **Page allocation concept** - Similar to bank allocation
- ✅ **Memory mapping** - Useful for device access

**DIFFERENCES:**
- PascalOS uses **64KB banks** (not 16KB pages)
- PascalOS has **MemoryGuard** (software isolation)
- PascalOS uses **OSPointer** (not raw addresses)

**RECOMMENDATION:**
Adapt **memory management concepts**:
- Bank allocation (similar to page allocation)
- Memory mapping for devices (via OSPointer)
- Keep MemoryGuard approach (different from ZealOS)

---

## 13. Build System

### 13.1 ZealOS Build System

**TOOLS:**
- CMake (recommended) or Make
- Python3 + kconfiglib (menuconfig)
- Z88DK assembler (z80asm)
- Custom tools (pack, concat, xfer)

**BUILD PROCESS:**
1. Configure (menuconfig)
2. Generate config file
3. Assemble kernel
4. Build drivers
5. Build romdisk
6. Pack into final image

### 13.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **CMake build system** - Already planned
- ✅ **Configuration system** - Useful
- ✅ **Modular build** - Matches PascalOS design

**RECOMMENDATION:**
Use **similar build system**:
- CMake for build management
- Configuration system (menuconfig or similar)
- Module-based compilation
- Image packing tools

---

## 14. Documentation and Headers

### 14.1 ZealOS Headers

**HEADER FILES:**
- Assembly headers (z88dk-z80asm, gnu-as)
- C headers (SDCC)
- Examples for each language
- Clear API documentation

**HEADER STRUCTURE:**
```
kernel_headers/
├── sdcc/          - C headers
├── z88dk-z80asm/  - Assembly headers
├── gnu-as/        - GNU AS headers
└── examples/      - Example programs
```

### 14.2 Applicability to PascalOS

**ADAPTATION:**
- ✅ **Language-specific headers** - Useful for SuperPascal
- ✅ **Example programs** - Educational value
- ✅ **API documentation** - Essential

**RECOMMENDATION:**
Create **kernel headers** for PascalOS:
- SuperPascal unit files (`.pas` modules)
- API documentation
- Example programs
- Integration guides

---

## 15. Recommendations for PascalOS

### 15.1 High-Priority Adaptations

1. **Virtual File System (VFS) Specification**
   - Unified file/directory/driver interface
   - Device table management
   - Path resolution
   - Standard I/O

2. **Syscall Specification**
   - Syscall table
   - Parameter conventions (65C816)
   - Error codes
   - Integration with MemoryGuard

3. **Driver Model Specification**
   - Driver structure
   - Registration system
   - Lookup mechanism
   - Unified interface

4. **Configuration System**
   - Build-time configuration
   - Feature flags
   - Target-specific options
   - Generated headers

### 15.2 Medium-Priority Adaptations

5. **Disk Abstraction**
   - Drive letter system (A-Z)
   - Mount operation
   - Disk/FS separation

6. **Romdisk Support**
   - Embedded filesystem
   - Base userland in ROM
   - Fallback mechanism

7. **Error Code Standardization**
   - Standard error codes
   - Error propagation
   - Error handling guidelines

### 15.3 Low-Priority Adaptations

8. **Custom Filesystem**
   - ZealFS-like design
   - Educational value
   - Performance optimization

9. **Program Execution Model**
   - Nested execution
   - Exit codes
   - Process inheritance

10. **Build System Enhancements**
    - Configuration tools
    - Image packing
    - Module management

---

## 16. Design Patterns to Adopt

### 16.1 Unified Interface Pattern

**CONCEPT:** Files, directories, and drivers all use the same interface.

**BENEFITS:**
- Simplicity (one API for everything)
- Consistency (same operations everywhere)
- Extensibility (easy to add new types)

**APPLICATION:**
- PascalOS VFS can use same pattern
- OSPointer-based access
- SuperPascal procedure interface

### 16.2 Device Table Pattern

**CONCEPT:** Array of opened "devs" (files, directories, drivers).

**BENEFITS:**
- Simple file descriptor system
- Easy to manage opened resources
- Standard I/O (STDIN/STDOUT)

**APPLICATION:**
- PascalOS can use similar table
- OSPointer-based entries
- Process-specific tables (isolation)

### 16.3 Driver Registration Pattern

**CONCEPT:** Drivers register themselves with kernel at boot.

**BENEFITS:**
- Modular design
- Easy to add/remove drivers
- Runtime driver discovery

**APPLICATION:**
- PascalOS driver system
- SuperPascal module-based
- Dynamic loading (optional)

---

## 17. Things NOT to Adopt

### 17.1 Mono-Threading

**ZEALOS:** Single-threaded, no multitasking.

**PASCALOS:** Cooperative multitasking (different design).

**REASON:** PascalOS needs multitasking for educational value.

### 17.2 Assembly-Only Implementation

**ZEALOS:** Entirely in Z80 assembly.

**PASCALOS:** Primarily SuperPascal (assembly only where needed).

**REASON:** PascalOS goal is SuperPascal-first design.

### 17.3 Raw Pointer Model

**ZEALOS:** Direct memory access, no protection.

**PASCALOS:** MemoryGuard with OSPointer.

**REASON:** PascalOS prioritizes safety and education.

---

## 18. Summary

### 18.1 Key Takeaways

**STRENGTHS OF ZEALOS:**
- Clean, simple design
- Excellent VFS abstraction
- Good driver model
- Portable architecture
- Well-documented

**APPLICABLE TO PASCALOS:**
- VFS architecture
- Syscall system
- Driver model
- Configuration system
- Build system approach

**NOT APPLICABLE:**
- Mono-threading (PascalOS has multitasking)
- Assembly-only (PascalOS is SuperPascal-first)
- Raw pointers (PascalOS has MemoryGuard)

### 18.2 Next Steps

1. **Create VFS Specification** - Based on ZealOS design
2. **Create Syscall Specification** - Adapted for 65C816
3. **Create Driver Model Specification** - SuperPascal-based
4. **Create Configuration Specification** - Build-time options
5. **Review and adapt** - Integrate with existing PascalOS specs

---

## 19. References

- Zeal-8-bit-OS Repository: `/Users/casibbald/Workspace/casibbald/SuperPascal/Zeal/Zeal-8-bit-OS`
- ZealOS README.md
- ZealOS kernel source code
- ZealOS header files
- ZealOS userland programs

---

**End of Analysis**
