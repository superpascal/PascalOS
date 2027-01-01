# PascalOS Specification: Driver Model

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the driver model for PascalOS. Drivers provide a standardized interface for accessing hardware devices, allowing the kernel and user programs to interact with I/O devices in a uniform manner.

**Implementation Language:** All drivers **MUST** be implemented as **SuperPascal modules**. Driver interface functions, driver logic, and driver data structures **MUST** all be in SuperPascal. Driver interrupt handlers **MUST** be SuperPascal procedures (called from assembly interrupt entry code). Hardware register access **MAY** use inline assembly or HAL functions, but all driver logic **MUST** be in SuperPascal.

**Key Concepts:**
- **Standard Interface:** All drivers implement the same function table
- **Driver Registration:** Drivers register with kernel at initialization
- **Driver Lookup:** Drivers found by name (case-insensitive)
- **Context Management:** Each driver instance has its own context
- **VFS Integration:** Drivers accessible via VFS (e.g., `#KEYBOARD`)

**Design Inspiration:** Based on Zeal-8-bit-OS driver model, adapted for SuperPascal and MemoryGuard.

---

## 2. Driver Architecture

### 2.1 Driver Structure

**REQUIREMENT:** All drivers **MUST** implement the standard driver interface.

**DRIVER INTERFACE:**
```pascal
type
  DeviceType = (
    DRV_KEYBOARD,   // Keyboard input device
    DRV_VIDEO,      // Video/text output device
    DRV_SERIAL,     // Serial/UART communication
    DRV_PRINTER,    // Printer output device
    DRV_STORAGE,    // Storage device (SD card, etc.)
    DRV_OTHER       // Other device types
  );
  
  DriverFunction = function(context: OSPointer[Byte]; ...): ...;
  
  DeviceDriver = record
    Name: string[8];           // Driver name (e.g., "KEYBOARD")
    DeviceType: DeviceType;     // Device type
    Init: function: Boolean;    // Initialization
    Deinit: function: Boolean;  // Deinitialization
    Open: function(flags: Word): OSPointer[Byte];  // Open device, returns context
    Close: function(context: OSPointer[Byte]): Boolean;  // Close device
    Read: function(context: OSPointer[Byte]; buffer: OSPointer[Byte]; count: Word): Word;
    Write: function(context: OSPointer[Byte]; buffer: OSPointer[Byte]; count: Word): Word;
    Seek: function(context: OSPointer[Byte]; offset: DWord; whence: Byte): Boolean;
    IOCtl: function(context: OSPointer[Byte]; command: Word; param: OSPointer[Byte]): Boolean;
  end;
```

**DRIVER FUNCTIONS:**
- **Init:** Called once at kernel startup
- **Deinit:** Called once at kernel shutdown
- **Open:** Called when device is opened (returns context)
- **Close:** Called when device is closed
- **Read:** Read data from device
- **Write:** Write data to device
- **Seek:** Seek in device (if applicable)
- **IOCtl:** Device-specific control operations

### 2.2 Driver Context

**REQUIREMENT:** Each opened device instance **MUST** have its own context.

**CONTEXT STRUCTURE:**
- Context is driver-specific (opaque to VFS)
- Allocated by driver's `Open` function
- Returned as `OSPointer[Byte]`
- Freed by driver's `Close` function
- Stored in device table entry

**CONTEXT USAGE:**
- Driver stores device state in context
- Context passed to all driver operations
- Context validated by driver (ownership, validity)
- Context size determined by driver

---

## 3. Driver Registration

### 3.1 Registration Process

**REQUIREMENT:** Drivers **MUST** register with kernel at initialization.

**REGISTRATION:**
```pascal
function DriverRegister(driver: ^DeviceDriver): Boolean;
```

**REGISTRATION STEPS:**
1. Validate driver structure
2. Check for duplicate name
3. Call driver's `Init` function
4. Add driver to driver table
5. Return success

**DRIVER TABLE:**
- Array of driver pointers
- Maximum drivers: **32** (configurable)
- Lookup by name (case-insensitive)
- Sorted by name (for binary search)

### 3.2 Driver Lookup

**REQUIREMENT:** Drivers **MUST** be found by name.

**LOOKUP FUNCTION:**
```pascal
function DriverFind(name: string): ^DeviceDriver;
```

**LOOKUP ALGORITHM:**
1. Convert name to uppercase
2. Binary search driver table (if sorted)
3. Linear search (fallback)
4. Return driver pointer or nil

**NAME FORMAT:**
- Maximum 8 characters
- Case-insensitive
- Examples: `"KEYBOARD"`, `"VIDEO"`, `"SERIAL"`

---

## 4. Driver Types

### 4.1 Keyboard Driver

**DEVICE TYPE:** `DRV_KEYBOARD`

**FUNCTIONALITY:**
- Character input
- Key press events
- Blocking/non-blocking modes
- Key code translation

**IOCtl COMMANDS:**
- `IOCTL_KEYBOARD_SET_MODE` - Set blocking/non-blocking
- `IOCTL_KEYBOARD_GET_MODE` - Get current mode
- `IOCTL_KEYBOARD_FLUSH` - Flush input buffer

**CONTEXT:**
```pascal
type
  KeyboardContext = record
    Mode: Byte;              // Blocking/non-blocking
    Buffer: OSPointer[Byte]; // Input buffer
    Head: Word;              // Buffer head
    Tail: Word;              // Buffer tail
  end;
```

### 4.2 Video/Text Driver

**DEVICE TYPE:** `DRV_VIDEO`

**FUNCTIONALITY:**
- Text output
- Cursor control
- Color control
- Screen clearing

**IOCtl COMMANDS:**
- `IOCTL_VIDEO_SET_CURSOR` - Set cursor position
- `IOCTL_VIDEO_GET_CURSOR` - Get cursor position
- `IOCTL_VIDEO_SET_COLOR` - Set text color
- `IOCTL_VIDEO_CLEAR` - Clear screen

**CONTEXT:**
```pascal
type
  VideoContext = record
    CursorX: Word;           // Cursor X position
    CursorY: Word;           // Cursor Y position
    Color: Byte;             // Current color
    Width: Word;             // Screen width
    Height: Word;            // Screen height
  end;
```

### 4.3 Serial/UART Driver

**DEVICE TYPE:** `DRV_SERIAL`

**FUNCTIONALITY:**
- Bidirectional communication
- Baud rate configuration
- Parity/stop bit configuration
- Flow control

**IOCtl COMMANDS:**
- `IOCTL_SERIAL_SET_BAUD` - Set baud rate
- `IOCTL_SERIAL_GET_BAUD` - Get baud rate
- `IOCTL_SERIAL_SET_PARITY` - Set parity
- `IOCTL_SERIAL_SET_FLOW` - Set flow control

**CONTEXT:**
```pascal
type
  SerialContext = record
    BaudRate: Word;          // Baud rate
    Parity: Byte;            // Parity setting
    StopBits: Byte;          // Stop bits
    FlowControl: Byte;       // Flow control
    Buffer: OSPointer[Byte]; // RX/TX buffers
  end;
```

### 4.4 Printer Driver

**DEVICE TYPE:** `DRV_PRINTER`

**FUNCTIONALITY:**
- Text output
- Page control
- Status queries

**IOCtl COMMANDS:**
- `IOCTL_PRINTER_GET_STATUS` - Get printer status
- `IOCTL_PRINTER_RESET` - Reset printer
- `IOCTL_PRINTER_FORM_FEED` - Form feed

**CONTEXT:**
```pascal
type
  PrinterContext = record
    Status: Byte;            // Printer status
    Column: Word;             // Current column
    Line: Word;               // Current line
  end;
```

### 4.5 Storage Driver

**DEVICE TYPE:** `DRV_STORAGE`

**FUNCTIONALITY:**
- Block read/write
- Sector access
- Device identification

**IOCtl COMMANDS:**
- `IOCTL_STORAGE_GET_SIZE` - Get device size
- `IOCTL_STORAGE_READ_SECTOR` - Read sector
- `IOCTL_STORAGE_WRITE_SECTOR` - Write sector

**CONTEXT:**
```pascal
type
  StorageContext = record
    DeviceID: Byte;          // Device identifier
    SectorSize: Word;         // Sector size
    TotalSectors: DWord;     // Total sectors
  end;
```

---

## 5. Driver Implementation

### 5.1 Driver Module Structure

**REQUIREMENT:** Drivers **MUST** be implemented as SuperPascal modules.

**MODULE STRUCTURE:**
```pascal
unit KeyboardDriver;

interface
  // Driver interface declarations
  
implementation
  // Driver implementation
  
  // Driver registration
  initialization
    DriverRegister(@KeyboardDriver);
end.
```

**DRIVER EXPORTS:**
- Driver record (with function pointers)
- Initialization code
- Registration call

### 5.2 Driver Initialization

**REQUIREMENT:** Driver `Init` **MUST** initialize hardware.

**INITIALIZATION STEPS:**
1. Initialize hardware registers
2. Set up interrupt handlers (if needed)
3. Allocate driver resources
4. Return success/failure

**INITIALIZATION CODE:**
```pascal
function KeyboardInit: Boolean;
begin
  // Initialize keyboard hardware
  // Set up interrupt handler
  // Allocate buffers
  Result := True;
end;
```

### 5.3 Driver Open/Close

**REQUIREMENT:** Driver `Open` **MUST** allocate context.

**OPEN OPERATION:**
```pascal
function KeyboardOpen(flags: Word): OSPointer[Byte];
var
  context: OSPointer[KeyboardContext];
begin
  // Allocate context
  context := BankAlloc(SizeOf(KeyboardContext));
  if context.Length = 0 then
    Result := nil
  else
  begin
    // Initialize context
    MemWrite16(context, OffsetOf(KeyboardContext.Mode), flags);
    Result := context;
  end;
end;
```

**CLOSE OPERATION:**
```pascal
function KeyboardClose(context: OSPointer[Byte]): Boolean;
begin
  // Validate context
  // Free resources
  BankFree(context);
  Result := True;
end;
```

### 5.4 Driver Read/Write

**REQUIREMENT:** Driver `Read`/`Write` **MUST** handle data transfer.

**READ OPERATION:**
```pascal
function KeyboardRead(
  context: OSPointer[Byte];
  buffer: OSPointer[Byte];
  count: Word
): Word;
var
  bytesRead: Word;
begin
  bytesRead := 0;
  // Read from keyboard hardware
  // Copy to buffer (with bounds checking)
  // Update context
  Result := bytesRead;
end;
```

**WRITE OPERATION:**
```pascal
function KeyboardWrite(
  context: OSPointer[Byte];
  buffer: OSPointer[Byte];
  count: Word
): Word;
var
  bytesWritten: Word;
begin
  bytesWritten := 0;
  // Read from buffer (with bounds checking)
  // Write to keyboard hardware
  // Update context
  Result := bytesWritten;
end;
```

---

## 6. VFS Integration

### 6.1 Driver Access via VFS

**REQUIREMENT:** Drivers **MUST** be accessible via VFS.

**PATH FORMAT:**
- Driver paths start with `#`
- Format: `"#DRIVERNAME"`
- Examples: `"#KEYBOARD"`, `"#VIDEO"`, `"#SERIAL"`

**VFS RESOLUTION:**
1. Check if path starts with `#`
2. Extract driver name
3. Look up driver by name
4. Call driver's `Open` function
5. Add to device table

### 6.2 Device Table Integration

**REQUIREMENT:** Driver instances **MUST** be stored in device table.

**DEVICE TABLE ENTRY:**
```pascal
type
  DeviceEntry = record
    DeviceType: (DEV_FILE, DEV_DIRECTORY, DEV_DRIVER);
    Driver: ^DeviceDriver;         // Driver pointer (for drivers)
    Context: OSPointer[Byte];       // Driver context
    Flags: Word;                    // Open flags
  end;
```

**OPERATIONS:**
- `VFSOpen("#KEYBOARD", ...)` → Opens keyboard driver
- `VFSRead(handle, ...)` → Calls driver's `Read`
- `VFSWrite(handle, ...)` → Calls driver's `Write`
- `VFSClose(handle)` → Calls driver's `Close`

---

## 7. Error Handling

### 7.1 Driver Error Codes

**REQUIREMENT:** Drivers **MUST** return standardized error codes.

**ERROR CODES:**
- `ERR_SUCCESS` - Operation successful
- `ERR_ERROR` - General error
- `ERR_INVALID_PARAMETER` - Invalid parameter
- `ERR_DEVICE_BUSY` - Device busy
- `ERR_CANNOT_READ` - Read error
- `ERR_CANNOT_WRITE` - Write error

**ERROR PROPAGATION:**
- Driver returns error code
- VFS propagates to user program
- User program checks return value

### 7.2 Error Recovery

**REQUIREMENT:** Drivers **MUST** handle errors gracefully.

**ERROR HANDLING:**
- Validate all parameters
- Check hardware status
- Return appropriate error codes
- Don't crash on errors
- Log errors (if logging enabled)

---

## 8. Driver Loading

### 8.1 Static Drivers

**REQUIREMENT:** Core drivers **MUST** be statically linked.

**STATIC DRIVERS:**
- Keyboard driver
- Video/text driver
- Serial driver (if available)
- Printer driver (if available)

**LINKING:**
- Drivers compiled into kernel
- Registered at kernel initialization
- Always available

### 8.2 Dynamic Drivers

**REQUIREMENT:** Optional drivers **MAY** be loaded dynamically.

**DYNAMIC LOADING:**
- Drivers as `.MOD` files
- Loaded via module loader
- Registered after loading
- Can be unloaded (if supported)

**LOADING PROCESS:**
1. Load `.MOD` file from filesystem
2. Relocate module code
3. Call module initialization
4. Module registers driver
5. Driver available for use

---

## 9. Performance Considerations

### 9.1 Driver Efficiency

**CONSIDERATIONS:**
- Minimize context switching
- Efficient buffer management
- Hardware register access
- Interrupt handling

**OPTIMIZATION:**
- Use direct hardware access (when safe)
- Minimize copying
- Cache frequently accessed data
- Batch operations

### 9.2 Interrupt Handling

**REQUIREMENT:** Drivers **MUST** handle interrupts correctly.

**INTERRUPT BEHAVIOR:**
- Disable interrupts during critical sections
- Re-enable interrupts after operations
- Handle interrupt-driven I/O
- Preserve interrupt state

---

## 10. Compliance

### 10.1 Mandatory Requirements

**MUST:**
- ✅ Implement standard driver interface
- ✅ Register with kernel at initialization
- ✅ Support Open/Close operations
- ✅ Support Read/Write operations
- ✅ Use OSPointer for all memory operations
- ✅ Return standardized error codes
- ✅ Integrate with VFS

### 10.2 Optional Requirements

**MAY:**
- Support Seek operation (if applicable)
- Support IOCtl commands (device-specific)
- Support dynamic loading
- Support multiple instances
- Support hot-plugging (future)

---

## 11. Examples

### 11.1 Keyboard Driver Example

```pascal
unit KeyboardDriver;

interface
  // Driver interface

implementation
var
  KeyboardDriver: DeviceDriver;

function KeyboardInit: Boolean;
begin
  // Initialize keyboard hardware
  Result := True;
end;

function KeyboardOpen(flags: Word): OSPointer[Byte];
var
  context: OSPointer[KeyboardContext];
begin
  context := BankAlloc(SizeOf(KeyboardContext));
  if context.Length > 0 then
  begin
    MemWrite16(context, OffsetOf(KeyboardContext.Mode), flags);
    Result := context;
  end
  else
    Result := nil;
end;

function KeyboardRead(
  context: OSPointer[Byte];
  buffer: OSPointer[Byte];
  count: Word
): Word;
begin
  // Read from keyboard
  Result := 0;  // Bytes read
end;

// ... other functions ...

initialization
  KeyboardDriver.Name := 'KEYBOARD';
  KeyboardDriver.DeviceType := DRV_KEYBOARD;
  KeyboardDriver.Init := @KeyboardInit;
  KeyboardDriver.Open := @KeyboardOpen;
  KeyboardDriver.Read := @KeyboardRead;
  // ... set other function pointers ...
  DriverRegister(@KeyboardDriver);
end.
```

### 11.2 Using a Driver

```pascal
var
  handle: DeviceHandle;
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

---

## 12. References

- **Zeal-8-bit-OS Driver Model:** Design inspiration
- **PascalOS VFS Specification:** VFS integration
- **PascalOS I/O System Specification:** I/O device details
- **PascalOS Syscall Specification:** Syscall interface

---

**End of Specification**
