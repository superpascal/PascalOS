# PascalOS Specification: I/O System

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the I/O system for PascalOS, covering keyboard, mouse, serial port, and printer interfaces. The I/O system provides a unified, device-independent interface for input and output operations, suitable for educational use and system programming.

**Implementation Language:** All I/O system code **MUST** be implemented in **SuperPascal**. I/O APIs, device abstraction, buffering, and I/O operations **MUST** all be in SuperPascal. I/O device drivers **MUST** be SuperPascal modules (see Driver Model specification). Hardware register access **MAY** use HAL functions or minimal assembly, but all I/O logic **MUST** be in SuperPascal.

**Key Concepts:**
- **Device Drivers:** Modular device drivers for each I/O device
- **Device Abstraction:** Unified API for all devices
- **Event-Driven I/O:** Interrupt or polling-based input
- **Buffering:** Input/output buffering for efficiency
- **Character and Block I/O:** Support for both character and block devices

---

## 2. I/O Architecture

### 2.1 Device Driver Model

**REQUIREMENT:** I/O devices **MUST** be accessed through device drivers.

**DRIVER STRUCTURE:**
- Each device has a driver module
- Drivers are loaded modules (`.MOD` files)
- Drivers register with device manager
- Drivers provide standard interface

**DRIVER INTERFACE:**
```pascal
type
  DeviceDriver = record
    Name: string;
    DeviceType: DeviceType;
    Open: function(device: DeviceHandle): Boolean;
    Close: function(device: DeviceHandle): Boolean;
    Read: function(device: DeviceHandle; buffer: OSPointer[Byte]; count: Word): Word;
    Write: function(device: DeviceHandle; buffer: OSPointer[Byte]; count: Word): Word;
    Control: function(device: DeviceHandle; command: Word; param: DWord): Boolean;
  end;
```

### 2.2 Device Manager

**REQUIREMENT:** Device manager **MUST** coordinate all I/O devices.

**RESPONSIBILITIES:**
- Driver registration
- Device enumeration
- Device opening/closing
- I/O request routing
- Error handling

**DEVICE TABLE:**
```pascal
type
  DeviceEntry = record
    Name: string;           // Device name (e.g., "KEYBOARD", "SERIAL1")
    Driver: ^DeviceDriver;  // Driver for this device
    Handle: DeviceHandle;   // Device handle
    Open: Boolean;          // Is device open?
  end;
  
var
  DeviceTable: array of DeviceEntry;
```

---

## 3. Keyboard Interface

### 3.1 Keyboard Hardware

**REQUIREMENT:** Keyboard **MUST** be connected via standard interface.

**HARDWARE OPTIONS:**
- PS/2 keyboard (via adapter)
- USB keyboard (via USB adapter)
- Matrix keyboard (custom hardware)
- Serial keyboard (via serial port)

**RECOMMENDED:** PS/2 keyboard for simplicity and compatibility.

### 3.2 Keyboard Driver

**REQUIREMENT:** Keyboard driver **MUST** provide character input.

**DRIVER MODULE:**
- `KEYBOARD.MOD` - Keyboard driver
- Loaded during system initialization
- Registered as device "KEYBOARD"

**INPUT BUFFER:**
- Circular buffer for key presses
- Interrupt or polling-based input
- Scan code to character conversion
- Special key handling (Ctrl, Alt, Shift)

**BUFFER STRUCTURE:**
```pascal
type
  KeyEvent = record
    ScanCode: Byte;
    Character: Char;
    Modifiers: Byte;  // Ctrl, Alt, Shift flags
  end;
  
var
  KeyboardBuffer: array[0..255] of KeyEvent;
  BufferHead: Byte;
  BufferTail: Byte;
```

### 3.3 Keyboard API

**REQUIREMENT:** Keyboard **MUST** provide standard I/O API.

**FUNCTIONS:**
```pascal
function KeyboardOpen: DeviceHandle;
function KeyboardRead(handle: DeviceHandle; var ch: Char): Boolean;
function KeyboardReadLine(handle: DeviceHandle; buffer: OSPointer[Char]; maxLen: Word): Word;
function KeyboardClose(handle: DeviceHandle): Boolean;
```

**USAGE:**
```pascal
var
  kb: DeviceHandle;
  ch: Char;
  
kb := KeyboardOpen;
if KeyboardRead(kb, ch) then
  WriteLn('Key pressed: ', ch);
KeyboardClose(kb);
```

### 3.4 Special Keys

**REQUIREMENT:** Keyboard driver **MUST** handle special keys.

**SPECIAL KEYS:**
- Function keys (F1-F12)
- Arrow keys
- Control keys (Ctrl, Alt, Shift)
- Escape key
- Enter key
- Backspace key

**HANDLING:**
- Scan code mapping
- Modifier key tracking
- Key combination detection

---

## 4. Mouse Interface

### 4.1 Mouse Hardware

**REQUIREMENT:** Mouse **MUST** be connected via standard interface.

**HARDWARE OPTIONS:**
- PS/2 mouse (via adapter)
- USB mouse (via USB adapter)
- Serial mouse (via serial port)
- Optical mouse (custom interface)

**RECOMMENDED:** PS/2 mouse for simplicity.

### 4.2 Mouse Driver

**REQUIREMENT:** Mouse driver **MUST** provide position and button input.

**DRIVER MODULE:**
- `MOUSE.MOD` - Mouse driver
- Loaded during system initialization
- Registered as device "MOUSE"

**MOUSE DATA:**
- X and Y position (relative or absolute)
- Button states (left, right, middle)
- Scroll wheel (if available)

**DATA STRUCTURE:**
```pascal
type
  MouseEvent = record
    X: Integer;        // X position (relative or absolute)
    Y: Integer;        // Y position (relative or absolute)
    Buttons: Byte;     // Button states (bit 0=left, 1=right, 2=middle)
    Scroll: Integer;    // Scroll wheel delta
  end;
```

### 4.3 Mouse API

**REQUIREMENT:** Mouse **MUST** provide standard I/O API.

**FUNCTIONS:**
```pascal
function MouseOpen: DeviceHandle;
function MouseRead(handle: DeviceHandle; var event: MouseEvent): Boolean;
function MouseGetPosition(handle: DeviceHandle; var x, y: Integer): Boolean;
function MouseGetButtons(handle: DeviceHandle): Byte;
function MouseClose(handle: DeviceHandle): Boolean;
```

**USAGE:**
```pascal
var
  mouse: DeviceHandle;
  event: MouseEvent;
  
mouse := MouseOpen;
if MouseRead(mouse, event) then
begin
  WriteLn('Mouse at: ', event.X, ', ', event.Y);
  if (event.Buttons and 1) <> 0 then
    WriteLn('Left button pressed');
end;
MouseClose(mouse);
```

---

## 5. Serial Port Interface

### 5.1 Serial Hardware

**REQUIREMENT:** Serial port **MUST** be available for communication.

**HARDWARE:**
- UART (Universal Asynchronous Receiver-Transmitter)
- RS-232 interface
- Standard baud rates (9600, 19200, 38400, etc.)

**CONFIGURATION:**
- Baud rate
- Data bits (7 or 8)
- Stop bits (1 or 2)
- Parity (none, even, odd)
- Flow control (none, hardware, software)

### 5.2 Serial Driver

**REQUIREMENT:** Serial driver **MUST** provide bidirectional communication.

**DRIVER MODULE:**
- `SERIAL.MOD` - Serial port driver
- Loaded during system initialization
- Registered as device "SERIAL1", "SERIAL2", etc.

**BUFFERING:**
- Input buffer (receive)
- Output buffer (transmit)
- Interrupt-driven or polling

**BUFFER STRUCTURE:**
```pascal
type
  SerialBuffer = record
    Data: array[0..255] of Byte;
    Head: Byte;
    Tail: Byte;
    Count: Byte;
  end;
```

### 5.3 Serial API

**REQUIREMENT:** Serial port **MUST** provide standard I/O API.

**FUNCTIONS:**
```pascal
function SerialOpen(port: Byte; baudRate: Word; config: SerialConfig): DeviceHandle;
function SerialRead(handle: DeviceHandle; buffer: OSPointer[Byte]; count: Word): Word;
function SerialWrite(handle: DeviceHandle; buffer: OSPointer[Byte]; count: Word): Word;
function SerialConfig(handle: DeviceHandle; config: SerialConfig): Boolean;
function SerialClose(handle: DeviceHandle): Boolean;
```

**CONFIGURATION:**
```pascal
type
  SerialConfig = record
    BaudRate: Word;
    DataBits: Byte;      // 7 or 8
    StopBits: Byte;      // 1 or 2
    Parity: ParityType;  // None, Even, Odd
    FlowControl: FlowControlType;
  end;
```

**USAGE:**
```pascal
var
  serial: DeviceHandle;
  config: SerialConfig;
  buffer: OSPointer[Byte];
  
config.BaudRate := 9600;
config.DataBits := 8;
config.StopBits := 1;
config.Parity := ptNone;
config.FlowControl := fcNone;

serial := SerialOpen(1, 9600, config);
buffer := BankAlloc(256);
SerialWrite(serial, buffer, 10);  // Send 10 bytes
SerialRead(serial, buffer, 10);   // Read 10 bytes
SerialClose(serial);
```

---

## 6. Printer Interface

### 6.1 Printer Hardware

**REQUIREMENT:** Printer **MUST** be connected via standard interface.

**HARDWARE OPTIONS:**
- Parallel port (Centronics)
- Serial port (RS-232)
- USB printer (via USB adapter)

**RECOMMENDED:** Parallel port for simplicity (if available).

### 6.2 Printer Driver

**REQUIREMENT:** Printer driver **MUST** provide text printing.

**DRIVER MODULE:**
- `PRINTER.MOD` - Printer driver
- Loaded during system initialization
- Registered as device "PRINTER"

**PRINTING:**
- Text mode printing
- Line-by-line output
- Form feed, line feed control
- Status checking

**PRINTER COMMANDS:**
- Print character
- Print line
- Form feed
- Line feed
- Carriage return
- Status check

### 6.3 Printer API

**REQUIREMENT:** Printer **MUST** provide standard I/O API.

**FUNCTIONS:**
```pascal
function PrinterOpen: DeviceHandle;
function PrinterWrite(handle: DeviceHandle; buffer: OSPointer[Byte]; count: Word): Word;
function PrinterPrintLine(handle: DeviceHandle; line: string): Boolean;
function PrinterFormFeed(handle: DeviceHandle): Boolean;
function PrinterGetStatus(handle: DeviceHandle): PrinterStatus;
function PrinterClose(handle: DeviceHandle): Boolean;
```

**STATUS:**
```pascal
type
  PrinterStatus = record
    Ready: Boolean;
    PaperOut: Boolean;
    Error: Boolean;
  end;
```

**USAGE:**
```pascal
var
  printer: DeviceHandle;
  
printer := PrinterOpen;
if PrinterGetStatus(printer).Ready then
begin
  PrinterPrintLine(printer, 'Hello, World!');
  PrinterFormFeed(printer);
end;
PrinterClose(printer);
```

---

## 7. Standard I/O API

### 7.1 Unified Interface

**REQUIREMENT:** All I/O devices **MUST** support standard I/O operations.

**STANDARD OPERATIONS:**
- `Open` - Open device
- `Close` - Close device
- `Read` - Read from device
- `Write` - Write to device
- `Control` - Device-specific control

**INTERFACE:**
```pascal
function DeviceOpen(name: string): DeviceHandle;
function DeviceRead(handle: DeviceHandle; buffer: OSPointer[Byte]; count: Word): Word;
function DeviceWrite(handle: DeviceHandle; buffer: OSPointer[Byte]; count: Word): Word;
function DeviceControl(handle: DeviceHandle; command: Word; param: DWord): Boolean;
function DeviceClose(handle: DeviceHandle): Boolean;
```

### 7.2 Standard Devices

**REQUIREMENT:** Standard device names **MUST** be reserved.

**STANDARD NAMES:**
- `KEYBOARD` - Keyboard input
- `MOUSE` - Mouse input
- `SERIAL1`, `SERIAL2` - Serial ports
- `PRINTER` - Printer output
- `CONSOLE` - Console output (screen)
- `NULL` - Null device (discards output)

**USAGE:**
```pascal
var
  kb, console: DeviceHandle;
  
kb := DeviceOpen('KEYBOARD');
console := DeviceOpen('CONSOLE');
// Use devices...
DeviceClose(kb);
DeviceClose(console);
```

---

## 8. Error Handling

### 8.1 Error Codes

**REQUIREMENT:** I/O operations **MUST** return error codes.

**ERROR CODES:**
- `IO_SUCCESS` - Operation successful
- `IO_ERROR` - General error
- `IO_NOT_READY` - Device not ready
- `IO_TIMEOUT` - Operation timeout
- `IO_INVALID_HANDLE` - Invalid device handle
- `IO_BUFFER_FULL` - Buffer full
- `IO_BUFFER_EMPTY` - Buffer empty

### 8.2 Error Reporting

**REQUIREMENT:** Errors **MUST** be reported clearly.

**REPORTING:**
- Return error code
- Set error status
- Log error message (optional)
- Provide recovery suggestions (if possible)

---

## 9. Compliance

### 9.1 Mandatory Requirements

The following requirements are **MANDATORY**:

1. Device driver model
2. Device manager
3. Keyboard driver and API
4. Mouse driver and API (if hardware available)
5. Serial port driver and API (if hardware available)
6. Printer driver and API (if hardware available)
7. Standard I/O API
8. Error handling

### 9.2 Recommended Practices

The following practices are **RECOMMENDED**:

1. Interrupt-driven I/O (for performance)
2. Input/output buffering
3. Device status monitoring
4. Configuration management
5. Hot-plug support (if applicable)

---

## 10. References

- 65C816 Hardware Documentation
- PS/2 Keyboard/Mouse Protocol
- RS-232 Serial Protocol
- Parallel Port Protocol

---

## 11. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | December 2024 | Initial specification |

---

**End of Specification**
