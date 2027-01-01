# PascalOS Specification: Virtual File System (VFS)

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the Virtual File System (VFS) for PascalOS, providing a unified interface for files, directories, and device drivers. The VFS abstraction allows user programs to interact with storage and I/O devices through a consistent API, regardless of the underlying implementation.

**Implementation Language:** All VFS code **MUST** be implemented in **SuperPascal**. VFS path resolution, device table management, file operations, and directory operations **MUST** all be in SuperPascal. No assembly code is required for VFS implementation.

**Key Concepts:**
- **Unified Interface:** Files, directories, and drivers use the same API
- **Device Table:** Array of opened "devices" (files, directories, or drivers)
- **Path Resolution:** VFS determines if path refers to file, directory, or driver
- **Standard I/O:** Predefined stdin and stdout devices
- **MemoryGuard Integration:** All operations use OSPointer for memory safety

**Design Inspiration:** Based on Zeal-8-bit-OS VFS architecture, adapted for PascalOS and SuperPascal.

---

## 2. VFS Architecture

### 2.1 Architecture Overview

**VFS LAYER DIAGRAM:**
```
User Program
    ↓
VFS API (Syscalls)
    ↓
    ├──→ File System Layer
    │       ├──→ FAT32 (SD Card via RP2350)
    │       └──→ Romdisk (optional, read-only)
    │
    └──→ Driver Layer
            ├──→ Keyboard Driver
            ├──→ Video/Text Driver
            ├──→ Serial/UART Driver
            ├──→ Printer Driver
            └──→ Other Device Drivers
```

**REQUIREMENT:** All file, directory, and device operations **MUST** go through the VFS layer.

**BENEFITS:**
- Consistent API for all I/O operations
- Easy to add new file systems or drivers
- Transparent to user programs
- Centralized error handling and validation

---

## 3. Device Table

### 3.1 Device Table Structure

**REQUIREMENT:** VFS **MUST** maintain a device table for each process.

**DEVICE TABLE:**
```pascal
type
  DeviceHandle = Byte;  // 0-255, device descriptor
  
  DeviceEntry = record
    DeviceType: (DEV_FILE, DEV_DIRECTORY, DEV_DRIVER);
    FileSystem: ^FileSystem;      // For files/directories
    Driver: ^DeviceDriver;         // For drivers
    Context: OSPointer[Byte];     // Device-specific context
    Flags: Word;                   // Open flags (O_RDONLY, O_WRONLY, etc.)
    Position: DWord;               // Current position (for files)
  end;
  
  DeviceTable = array[0..MAX_OPENED_DEVICES-1] of DeviceEntry;
```

**CONSTRAINTS:**
- Maximum opened devices per process: **16** (configurable)
- Device handles are process-local (not global)
- Device table is stored in process control block
- Standard I/O uses fixed handles: **STDIN = 0, STDOUT = 1**

### 3.2 Standard I/O Devices

**REQUIREMENT:** Every process **MUST** have stdin and stdout pre-opened.

**STANDARD DEVICES:**
- **STDIN (0):** Standard input (typically keyboard)
- **STDOUT (1):** Standard output (typically video/text)

**INITIALIZATION:**
- Kernel opens stdin/stdout during process creation
- Default drivers assigned (keyboard, video)
- Can be redirected via `dup` or `swap` syscalls

---

## 4. Unified VFS API

### 4.1 Core Operations

**REQUIREMENT:** All VFS operations **MUST** use OSPointer for memory safety.

**CORE SYSCALLS:**
```pascal
// Open a file, directory, or driver
function VFSOpen(
  path: OSPointer[Byte];      // Path string (null-terminated)
  flags: Word                 // Open flags (O_RDONLY, O_WRONLY, etc.)
): DeviceHandle;

// Close a device
function VFSClose(
  dev: DeviceHandle
): Boolean;

// Read from device
function VFSRead(
  dev: DeviceHandle;
  buffer: OSPointer[Byte];    // Output buffer
  count: Word                 // Bytes to read
): Word;                      // Bytes actually read

// Write to device
function VFSWrite(
  dev: DeviceHandle;
  buffer: OSPointer[Byte];    // Input buffer
  count: Word                 // Bytes to write
): Word;                      // Bytes actually written

// Seek (for files)
function VFSSeek(
  dev: DeviceHandle;
  offset: DWord;              // Offset
  whence: Byte                 // SEEK_SET, SEEK_CUR, SEEK_END
): Boolean;

// Get device status
function VFSStat(
  dev: DeviceHandle;
  stat: OSPointer[StatStruct]  // Output stat structure
): Boolean;

// I/O control (for drivers)
function VFSIOCtl(
  dev: DeviceHandle;
  command: Word;              // Command code
  param: OSPointer[Byte]      // Command parameter
): Boolean;
```

### 4.2 Path Resolution

**REQUIREMENT:** VFS **MUST** determine if path refers to file, directory, or driver.

**PATH FORMATS:**
- **File/Directory:** `"A:filename.txt"` or `"/path/to/file"`
- **Driver:** `"#VIDEO"` or `"#KEYBOARD"` (starts with `#`)

**RESOLUTION ALGORITHM:**
1. If path starts with `#`, treat as driver name
2. Otherwise, treat as file/directory path
3. Check current directory context
4. Resolve through mounted file systems

**DRIVER NAMES:**
- Maximum 8 characters (excluding `#`)
- Case-insensitive
- Examples: `#VIDEO`, `#KEYBOARD`, `#SERIAL`, `#PRINTER`

---

## 5. File System Integration

### 5.1 File System Interface

**REQUIREMENT:** File systems **MUST** implement a standard interface.

**FILE SYSTEM INTERFACE:**
```pascal
type
  FileSystem = record
    Name: string[8];
    Mount: function(disk: DeviceHandle; letter: Char): Boolean;
    Unmount: function(letter: Char): Boolean;
    Open: function(path: OSPointer[Byte]; flags: Word): ^FileContext;
    Close: function(context: ^FileContext): Boolean;
    Read: function(context: ^FileContext; buffer: OSPointer[Byte]; count: Word): Word;
    Write: function(context: ^FileContext; buffer: OSPointer[Byte]; count: Word): Word;
    Seek: function(context: ^FileContext; offset: DWord; whence: Byte): Boolean;
    Stat: function(path: OSPointer[Byte]; stat: OSPointer[StatStruct]): Boolean;
    Mkdir: function(path: OSPointer[Byte]): Boolean;
    Rmdir: function(path: OSPointer[Byte]): Boolean;
    Remove: function(path: OSPointer[Byte]): Boolean;
    Opendir: function(path: OSPointer[Byte]): ^DirContext;
    Readdir: function(context: ^DirContext; entry: OSPointer[DirEntry]): Boolean;
    Closedir: function(context: ^DirContext): Boolean;
  end;
```

**SUPPORTED FILE SYSTEMS:**
- **FAT32:** Primary filesystem (SD card via RP2350)
- **Romdisk:** Optional read-only filesystem (embedded in ROM)

### 5.2 Mount Points

**REQUIREMENT:** File systems **MUST** be mounted to drive letters.

**DRIVE LETTERS:**
- **A-Z:** 26 possible drive letters
- **A:** System partition (kernel, userland)
- **B:** User partition (user files)
- **C-Z:** Additional storage (if available)

**MOUNT OPERATION:**
```pascal
function VFSMount(
  device: DeviceHandle;       // Physical storage device
  letter: Char;               // Drive letter (A-Z)
  filesystem: ^FileSystem     // File system type
): Boolean;
```

---

## 6. Driver Integration

### 6.1 Driver Interface

**REQUIREMENT:** Drivers **MUST** implement a standard interface.

**DRIVER INTERFACE:**
```pascal
type
  DeviceDriver = record
    Name: string[8];
    DeviceType: (DRV_KEYBOARD, DRV_VIDEO, DRV_SERIAL, DRV_PRINTER, DRV_OTHER);
    Init: function: Boolean;
    Deinit: function: Boolean;
    Open: function(flags: Word): OSPointer[Byte];  // Returns context
    Close: function(context: OSPointer[Byte]): Boolean;
    Read: function(context: OSPointer[Byte]; buffer: OSPointer[Byte]; count: Word): Word;
    Write: function(context: OSPointer[Byte]; buffer: OSPointer[Byte]; count: Word): Word;
    Seek: function(context: OSPointer[Byte]; offset: DWord; whence: Byte): Boolean;
    IOCtl: function(context: OSPointer[Byte]; command: Word; param: OSPointer[Byte]): Boolean;
  end;
```

**DRIVER REGISTRATION:**
- Drivers register at kernel initialization
- Driver lookup by name (case-insensitive)
- Drivers can be loaded modules (`.MOD` files)

### 6.2 Driver Types

**SUPPORTED DRIVER TYPES:**
- **Keyboard:** Input device (character input)
- **Video/Text:** Output device (text mode display)
- **Serial/UART:** Bidirectional communication
- **Printer:** Output device (parallel or serial)
- **Other:** Custom drivers

---

## 7. Open Flags

### 7.1 Flag Definitions

**REQUIREMENT:** Open flags **MUST** be standardized.

**FLAG CONSTANTS:**
```pascal
const
  O_RDONLY  = $0000;  // Read-only
  O_WRONLY  = $0001;  // Write-only
  O_RDWR    = $0002;  // Read-write
  O_APPEND  = $0004;  // Append mode (seek to end before write)
  O_TRUNC   = $0008;  // Truncate file to zero length
  O_CREAT   = $0010;  // Create file if it doesn't exist
  O_NONBLOCK = $0020; // Non-blocking I/O (for drivers)
```

**FLAG BEHAVIOR:**
- **O_RDONLY:** Can only read
- **O_WRONLY:** Can only write
- **O_RDWR:** Can read and write (shared cursor)
- **O_APPEND:** Before each write, seek to end
- **O_TRUNC:** Set file size to 0 on open
- **O_CREAT:** Create file if it doesn't exist
- **O_NONBLOCK:** Don't block on read/write (for drivers)

---

## 8. Seek Operations

### 8.1 Seek Whence Values

**REQUIREMENT:** Seek operations **MUST** support standard whence values.

**WHENCE CONSTANTS:**
```pascal
const
  SEEK_SET = 0;  // From beginning of file
  SEEK_CUR = 1;  // From current position
  SEEK_END = 2;  // From end of file
```

**SEEK BEHAVIOR:**
- **SEEK_SET:** Set position to `offset` from start
- **SEEK_CUR:** Set position to current + `offset`
- **SEEK_END:** Set position to end + `offset`

**CONSTRAINTS:**
- Seek only applies to files (not directories or some drivers)
- Position is 32-bit (DWord) for large files
- Invalid seeks return error

---

## 9. Stat Structure

### 9.1 Stat Structure Definition

**REQUIREMENT:** Stat structure **MUST** provide file/directory metadata.

**STAT STRUCTURE:**
```pascal
type
  StatStruct = record
    Flags: Byte;              // Is file? Is directory?
    Size: DWord;               // File size in bytes
    Date: DateStruct;          // Modification date
    Name: string[16];         // Filename (8.3 format)
  end;
  
const
  STAT_IS_FILE = $01;
  STAT_IS_DIR  = $00;
```

**STAT FIELDS:**
- **Flags:** File type (file or directory)
- **Size:** File size (0 for directories)
- **Date:** Modification date/time
- **Name:** Filename (8.3 format with extension)

---

## 10. Error Handling

### 10.1 Error Codes

**REQUIREMENT:** VFS operations **MUST** return standardized error codes.

**ERROR CODES:**
```pascal
const
  VFS_SUCCESS            = 0;
  VFS_ERROR              = 1;
  VFS_NOT_IMPLEMENTED   = 2;
  VFS_NO_MORE_ENTRY      = 3;
  VFS_INVALID_PARAMETER = 4;
  VFS_INVALID_SYSCALL   = 5;
  VFS_CANNOT_READ        = 6;
  VFS_CANNOT_WRITE       = 7;
  VFS_FILE_NOT_FOUND     = 8;
  VFS_PATH_NOT_FOUND     = 9;
  VFS_ACCESS_DENIED      = 10;
  VFS_DEVICE_BUSY        = 11;
  VFS_NO_SPACE           = 12;
  VFS_INVALID_DEVICE     = 13;
  VFS_ALREADY_OPEN       = 14;
  VFS_NOT_OPEN           = 15;
```

**ERROR PROPAGATION:**
- All VFS syscalls return error code
- `0` (VFS_SUCCESS) = success
- Non-zero = error (see error codes above)
- User programs check return values

---

## 11. Directory Operations

### 11.1 Directory API

**REQUIREMENT:** VFS **MUST** support directory operations.

**DIRECTORY SYSCALLS:**
```pascal
// Create directory
function VFSMkdir(
  path: OSPointer[Byte]
): Boolean;

// Remove directory
function VFSRmdir(
  path: OSPointer[Byte]
): Boolean;

// Change current directory
function VFSChdir(
  path: OSPointer[Byte]
): Boolean;

// Get current directory
function VFSCurdir(
  buffer: OSPointer[Byte];    // Output buffer
  size: Word                   // Buffer size
): Boolean;

// Open directory for reading
function VFSOpendir(
  path: OSPointer[Byte]
): DeviceHandle;

// Read directory entry
function VFSReaddir(
  dev: DeviceHandle;
  entry: OSPointer[DirEntry]  // Output entry
): Boolean;

// Close directory
function VFSClosedir(
  dev: DeviceHandle
): Boolean;
```

### 11.2 Directory Entry Structure

**DIRECTORY ENTRY:**
```pascal
type
  DirEntry = record
    Name: string[16];         // Filename (8.3 format)
    Flags: Byte;              // File or directory
    Size: DWord;               // File size
    Date: DateStruct;          // Modification date
  end;
```

---

## 12. Process-Specific Context

### 12.1 Current Directory

**REQUIREMENT:** Each process **MUST** have its own current directory.

**CURRENT DIRECTORY:**
- Stored in process control block
- Default: `A:\` (system partition root)
- Changed via `VFSChdir` syscall
- Used for relative path resolution

**PATH RESOLUTION:**
- Absolute paths: `"A:\path\to\file"`
- Relative paths: `"file.txt"` (relative to current directory)
- Drive letters: `"A:"`, `"B:"`, etc.

### 12.2 Device Table Per Process

**REQUIREMENT:** Each process **MUST** have its own device table.

**ISOLATION:**
- Device handles are process-local
- Process A's handle 3 ≠ Process B's handle 3
- Standard I/O (0, 1) are process-specific
- Device table cleared on process exit

---

## 13. Integration with MemoryGuard

### 13.1 OSPointer Usage

**REQUIREMENT:** All VFS operations **MUST** use OSPointer for memory safety.

**OSPOINTER REQUIREMENTS:**
- Path strings: `OSPointer[Byte]`
- Buffers: `OSPointer[Byte]`
- Context structures: `OSPointer[Byte]`
- Stat structures: `OSPointer[StatStruct]`

**BOUNDS CHECKING:**
- VFS validates OSPointer bounds before use
- Buffer sizes validated against OSPointer length
- Invalid OSPointer returns error

### 13.2 Process Isolation

**REQUIREMENT:** VFS **MUST** enforce process isolation.

**ISOLATION MECHANISMS:**
- Device tables are process-specific
- OSPointer validation (process ownership)
- File system access checks
- Driver access restrictions

---

## 14. Implementation Requirements

### 14.1 Kernel Requirements

**REQUIREMENT:** Kernel **MUST** implement VFS layer.

**KERNEL COMPONENTS:**
- VFS dispatcher (route to file system or driver)
- Device table management
- Path resolution
- Error handling
- MemoryGuard integration

### 14.2 File System Requirements

**REQUIREMENT:** File systems **MUST** implement standard interface.

**FILE SYSTEM COMPONENTS:**
- Mount/unmount operations
- File operations (open, close, read, write, seek)
- Directory operations (mkdir, rmdir, opendir, readdir)
- Stat operations

### 14.3 Driver Requirements

**REQUIREMENT:** Drivers **MUST** implement standard interface.

**DRIVER COMPONENTS:**
- Initialization/deinitialization
- Open/close operations
- Read/write operations
- IOCtl for device-specific commands

---

## 15. Performance Considerations

### 15.1 Buffer Management

**REQUIREMENT:** VFS **MUST** efficiently manage buffers.

**BUFFER STRATEGY:**
- Use OSPointer for all buffers
- Validate bounds before operations
- Minimize copying (direct access when safe)
- Cache frequently accessed paths

### 15.2 Path Resolution

**REQUIREMENT:** Path resolution **MUST** be efficient.

**OPTIMIZATION:**
- Cache current directory
- Resolve drive letters quickly
- Minimize string operations
- Early validation

---

## 16. Compliance

### 16.1 Mandatory Requirements

**MUST:**
- ✅ Implement unified VFS API
- ✅ Maintain device table per process
- ✅ Support standard I/O (stdin/stdout)
- ✅ Use OSPointer for all memory operations
- ✅ Enforce process isolation
- ✅ Return standardized error codes
- ✅ Support file and directory operations
- ✅ Support driver operations

### 16.2 Optional Requirements

**MAY:**
- Support additional file systems
- Support additional driver types
- Implement path caching
- Support symbolic links (future)
- Support file permissions (future)

---

## 17. Examples

### 17.1 Opening a File

```pascal
var
  path: OSPointer[Byte];
  handle: DeviceHandle;
  
begin
  // Allocate OSPointer for path string
  path := BankAlloc(64);
  // Copy path string: "A:test.txt"
  // ... (copy string to path)
  
  // Open file for reading
  handle := VFSOpen(path, O_RDONLY);
  if handle = INVALID_HANDLE then
    WriteLn('Failed to open file')
  else
    WriteLn('File opened successfully');
    
  // Use file...
  VFSClose(handle);
  BankFree(path);
end;
```

### 17.2 Reading from Keyboard

```pascal
var
  buffer: OSPointer[Byte];
  count: Word;
  
begin
  // Open keyboard driver
  handle := VFSOpen('#KEYBOARD', O_RDONLY);
  
  // Allocate buffer
  buffer := BankAlloc(256);
  
  // Read from keyboard
  count := VFSRead(handle, buffer, 256);
  WriteLn('Read ', count, ' bytes');
  
  // Close keyboard
  VFSClose(handle);
  BankFree(buffer);
end;
```

### 17.3 Writing to Video

```pascal
var
  buffer: OSPointer[Byte];
  message: string = 'Hello, PascalOS!';
  
begin
  // Open video driver
  handle := VFSOpen('#VIDEO', O_WRONLY);
  
  // Allocate buffer
  buffer := BankAlloc(64);
  // Copy message to buffer
  // ... (copy string to buffer)
  
  // Write to video
  VFSWrite(handle, buffer, Length(message));
  
  // Close video
  VFSClose(handle);
  BankFree(buffer);
end;
```

---

## 18. References

- **Zeal-8-bit-OS VFS:** Design inspiration
- **PascalOS Filesystem Specification:** FAT32 integration
- **PascalOS I/O System Specification:** Driver integration
- **PascalOS Pointer Specifications:** OSPointer usage
- **PascalOS MemoryGuard:** Process isolation

---

**End of Specification**
