# PascalOS Specification: Filesystem on SD Card

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the filesystem requirements for PascalOS on SD card storage. PascalOS uses **FAT32** filesystem for compatibility with modern systems, accessed via an RP2350 co-processor that handles low-level SD card communication and filesystem operations.

**Implementation Language:** All filesystem code **MUST** be implemented in **SuperPascal**. File operations, directory operations, and RP2350 command protocol implementation **MUST** all be in SuperPascal. Low-level SPI/UART/I2C communication with RP2350 **MAY** use minimal assembly or HAL functions, but all filesystem logic **MUST** be in SuperPascal.

**Key Concepts:**
- **FAT32 Filesystem:** Standard format for compatibility
- **RP2350 Co-Processor:** Handles SD card interface and filesystem
- **Command Protocol:** Simple protocol between 65C816 and RP2350
- **Partition Strategy:** System partition + User partition
- **Module Storage:** Kernel and userland stored as files

---

## 2. Storage Architecture

### 2.1 SD Card Interface

**REQUIREMENT:** SD card **MUST** be accessed via RP2350 co-processor.

**ARCHITECTURE:**
```
65C816 → SPI/UART/I2C → RP2350 → SD Card → FAT32 Filesystem
```

**RP2350 RESPONSIBILITIES:**
- SD card SPI interface
- FAT32 filesystem implementation (FatFS library)
- Command protocol with 65C816
- File operations (read, write, open, close, etc.)

**HARDWARE:**
- **RP2350 Board:** LILYGO T-PICO-2350 (built-in SD slot) or Raspberry Pi Pico 2 + SD breakout
- **SD Card:** Standard microSD card (up to 32GB recommended)
- **Interface:** SPI communication between 65C816 and RP2350

### 2.2 Partition Strategy

**REQUIREMENT:** SD card **MUST** be partitioned into system and user partitions.

**PARTITION LAYOUT:**
1. **System Partition (FAT32):** ~1-2MB
   - Bootloader (if updatable)
   - Kernel module
   - Base OS modules
   - Base userland utilities
   - Read-only or read-write (updatable)

2. **User Partition (FAT32):** Remainder of card
   - User files
   - User programs
   - User extensions
   - Removable/portable

**PARTITION TABLE:**
- Standard MBR partition table
- Two primary partitions (System + User)
- FAT32 format for both partitions

---

## 3. Filesystem Format

### 3.1 FAT32 Requirements

**REQUIREMENT:** Filesystem **MUST** use FAT32 format.

**RATIONALE:**
- Compatibility with modern systems (Windows, Mac, Linux)
- Well-documented format
- Simple structure (suitable for educational use)
- RP2350 supports FatFS library (FAT32 implementation)

**FAT32 CHARACTERISTICS:**
- Cluster size: 4KB-32KB (depending on partition size)
- Maximum file size: 4GB
- Maximum partition size: 2TB (practical limit: 32GB for SD cards)
- Directory structure: Hierarchical

### 3.2 File Naming

**REQUIREMENT:** File names **MUST** follow FAT32 naming conventions.

**CONVENTIONS:**
- 8.3 format: `FILENAME.EXT` (8 characters + 3 character extension)
- Long filenames: Supported (VFAT extension)
- Case-insensitive (but case-preserving)
- Valid characters: A-Z, 0-9, and some special characters

**MODULE NAMING:**
- Kernel: `KERNEL.MOD`
- Userland programs: `PROGRAM.MOD` or `PROGRAM.EXE`
- Data files: `.DAT`, `.TXT`, etc.

---

## 4. Command Protocol

### 4.1 Protocol Overview

**REQUIREMENT:** 65C816 **MUST** communicate with RP2350 via simple command protocol.

**COMMUNICATION:**
- Interface: SPI, UART, or I2C (SPI recommended)
- Protocol: Text-based or binary (text recommended for simplicity)
- Format: Command + Parameters + Response

### 4.2 File Operations

**REQUIREMENT:** Protocol **MUST** support standard file operations.

**COMMANDS:**
```
OPEN <filename> <mode>     // Open file (r/w/a)
READ <handle> <length>    // Read data from file
WRITE <handle> <data>      // Write data to file
CLOSE <handle>             // Close file
SEEK <handle> <position>   // Seek to position
SIZE <handle>              // Get file size
```

**RESPONSES:**
```
OK <data>                  // Success with data
OK                         // Success without data
ERROR <code> <message>     // Error with code and message
```

**FILE HANDLES:**
- Numeric handle returned by OPEN
- Used for subsequent operations
- Valid until CLOSE

### 4.3 Directory Operations

**REQUIREMENT:** Protocol **MUST** support directory operations.

**COMMANDS:**
```
LIST [path]                // List directory contents
MKDIR <dirname>           // Create directory
RMDIR <dirname>           // Remove directory
DELETE <filename>         // Delete file
RENAME <old> <new>        // Rename file/directory
EXISTS <filename>         // Check if file exists
```

**RESPONSES:**
- LIST returns file list (one per line)
- Other operations return OK or ERROR

### 4.4 System Operations

**REQUIREMENT:** Protocol **MUST** support system-level operations.

**COMMANDS:**
```
MOUNT <partition>          // Mount partition (System/User)
UNMOUNT <partition>        // Unmount partition
FORMAT <partition>         // Format partition (dangerous!)
INFO                      // Get filesystem info
```

---

## 5. File System API (65C816 Side)

### 5.1 High-Level API

**REQUIREMENT:** PascalOS **MUST** provide high-level file system API.

**FILE OPERATIONS:**
```pascal
function FileOpen(filename: string; mode: FileMode): FileHandle;
function FileRead(handle: FileHandle; buffer: OSPointer[Byte]; length: Word): Word;
function FileWrite(handle: FileHandle; buffer: OSPointer[Byte]; length: Word): Word;
function FileClose(handle: FileHandle): Boolean;
function FileSeek(handle: FileHandle; position: DWord): Boolean;
function FileSize(handle: FileHandle): DWord;
```

**DIRECTORY OPERATIONS:**
```pascal
function DirList(path: string): FileList;
function DirCreate(path: string): Boolean;
function DirDelete(path: string): Boolean;
```

**FILE MANAGEMENT:**
```pascal
function FileDelete(filename: string): Boolean;
function FileExists(filename: string): Boolean;
function FileRename(oldname: string; newname: string): Boolean;
```

### 5.2 Implementation

**REQUIREMENT:** File system API **MUST** translate to RP2350 commands.

**IMPLEMENTATION:**
1. High-level API call (e.g., `FileOpen`)
2. Format command for RP2350 (e.g., `OPEN filename r`)
3. Send command via SPI/UART/I2C
4. Wait for response
5. Parse response
6. Return result to caller

**ERROR HANDLING:**
- Translate RP2350 error codes to PascalOS error codes
- Provide clear error messages
- Handle communication failures

---

## 6. Module Storage

### 6.1 Module File Format

**REQUIREMENT:** Modules **MUST** be stored as files on SD card.

**MODULE STRUCTURE:**
- Module header (metadata)
- Code section
- Data section
- Relocation entries (if needed)

**FILE NAMING:**
- Kernel: `KERNEL.MOD`
- Drivers: `DRIVER_*.MOD`
- Programs: `PROGRAM.MOD` or `PROGRAM.EXE`
- Libraries: `LIB_*.MOD`

### 6.2 Module Loading

**REQUIREMENT:** Module loader **MUST** read modules from SD card.

**LOADING PROCESS:**
1. Open module file on SD card
2. Read module header
3. Verify module format (magic number, version)
4. Allocate memory for module
5. Read code section
6. Read data section
7. Perform relocations (if needed)
8. Close file
9. Add module to module directory

**CACHING:**
- Modules can be cached in RAM
- Module directory tracks loaded modules
- Subsequent loads reuse cached modules (if present)

---

## 7. Boot Process

### 7.1 Kernel Loading

**REQUIREMENT:** Bootloader **MUST** load kernel from SD card.

**LOADING SEQUENCE:**
1. Bootloader initializes RP2350 communication
2. Bootloader opens `KERNEL.MOD` file
3. Bootloader reads kernel into RAM
4. Bootloader closes file
5. Bootloader transfers control to kernel

**ALTERNATIVE:**
- Kernel could be in fixed location (sector 0 or known offset)
- Simpler but less flexible

### 7.2 Userland Loading

**REQUIREMENT:** Kernel **MUST** load userland programs from SD card.

**LOADING SEQUENCE:**
1. Process requests program execution
2. Kernel searches for program file (e.g., `SHELL.MOD`)
3. Kernel opens file
4. Kernel loads program into process address space
5. Kernel starts program execution

---

## 8. Error Handling

### 8.1 File System Errors

**REQUIREMENT:** File system **MUST** handle errors gracefully.

**ERROR CONDITIONS:**
- File not found
- Permission denied
- Disk full
- I/O error
- Communication failure with RP2350

**ERROR RESPONSES:**
- Return error code
- Log error message
- Provide recovery suggestions (if possible)

### 8.2 Recovery

**REQUIREMENT:** System **SHOULD** support filesystem recovery.

**RECOVERY MECHANISMS:**
- FAT table validation
- Directory structure validation
- Bad cluster marking
- Filesystem check utility (optional)

---

## 9. Compliance

### 9.1 Mandatory Requirements

The following requirements are **MANDATORY**:

1. FAT32 filesystem format
2. RP2350 co-processor interface
3. Command protocol for file operations
4. High-level file system API
5. Module storage as files
6. Kernel loading from SD card
7. Error handling

### 9.2 Recommended Practices

The following practices are **RECOMMENDED**:

1. Partition strategy (System + User)
2. Module caching in RAM
3. Filesystem recovery utilities
4. Long filename support (VFAT)
5. Directory structure organization

---

## 10. References

- FAT32 Specification
- FatFS Library Documentation
- RP2350 Co-Processor Specification
- SD Card Storage Analysis

---

## 11. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | December 2024 | Initial specification |

---

**End of Specification**
