# PascalOS Specification: Hardware Abstraction Layer (HAL)

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the Hardware Abstraction Layer (HAL) for PascalOS. The HAL provides a standardized interface for accessing hardware, enabling the kernel to be portable across different hardware platforms while maintaining platform-specific optimizations.

**Implementation Language:** The HAL interface **MUST** be implemented in SuperPascal. Low-level hardware register access **MUST** use 65C816 assembly where direct CPU register manipulation is required (e.g., PBR, DBR, interrupt enable/disable). All HAL functions **MUST** be callable from SuperPascal code.

**Key Concepts:**
- **HAL Interface:** Standard interface for hardware access
- **Platform Detection:** Detect available hardware
- **Hardware Register Access:** Safe register read/write
- **Hardware Initialization:** Platform-specific initialization
- **Feature Detection:** Detect hardware features
- **Portability:** Enable porting to other platforms

**Design Inspiration:** Based on modern OS HAL design and embedded system practices.

---

## 2. HAL Architecture

### 2.1 HAL Structure

**REQUIREMENT:** HAL **MUST** separate kernel from hardware.

**ARCHITECTURE:**
```
Kernel Code (Platform-Independent)
    ↓
HAL Interface (Standard API)
    ↓
Platform Implementation (Platform-Specific)
    ↓
Hardware
```

**BENEFITS:**
- Kernel code is portable
- Platform code is isolated
- Easy to port to new platforms
- Platform-specific optimizations possible

### 2.2 HAL Components

**HAL COMPONENTS:**
- **CPU HAL:** CPU-specific operations
- **Memory HAL:** Memory controller operations
- **Interrupt HAL:** Interrupt controller operations
- **Timer HAL:** Timer hardware operations
- **I/O HAL:** I/O port operations
- **Device HAL:** Device-specific operations

---

## 3. CPU HAL

### 3.1 CPU Operations

**REQUIREMENT:** CPU HAL **MUST** abstract CPU operations.

**CPU OPERATIONS:**
```pascal
unit CPUHAL;

interface
  // Mode operations
  procedure CPU_SwitchToNativeMode;
  function CPU_GetMode: (MODE_EMULATION, MODE_NATIVE);
  
  // Register operations
  procedure CPU_SetPBR(bank: Byte);
  function CPU_GetPBR: Byte;
  procedure CPU_SetDBR(bank: Byte);
  function CPU_GetDBR: Byte;
  procedure CPU_SetD(page: Word);
  function CPU_GetD: Word;
  
  // Stack operations
  procedure CPU_SetSP(pointer: Word);
  function CPU_GetSP: Word;
  
  // Flag operations
  procedure CPU_EnableInterrupts;
  procedure CPU_DisableInterrupts;
  function CPU_InterruptsEnabled: Boolean;
  
  // Cache operations (if supported)
  procedure CPU_FlushCache;
  procedure CPU_InvalidateCache;
  
implementation
  // Platform-specific implementation
end.
```

### 3.2 CPU Detection

**REQUIREMENT:** HAL **MUST** detect CPU features.

**CPU FEATURES:**
- CPU type (65C816)
- Native mode support
- Interrupt support
- Cache support (if any)

**DETECTION FUNCTION:**
```pascal
type
  CPUFeatures = record
    Type: string[8];           // "65C816"
    NativeMode: Boolean;        // Native mode supported
    Interrupts: Boolean;        // Interrupts supported
    Cache: Boolean;             // Cache supported
  end;
  
function CPU_DetectFeatures(var features: CPUFeatures): Boolean;
```

---

## 4. Memory HAL

### 4.1 Memory Operations

**REQUIREMENT:** Memory HAL **MUST** abstract memory operations.

**MEMORY OPERATIONS:**
```pascal
unit MemoryHAL;

interface
  // Bank operations
  procedure Memory_SetBank(bank: Byte; address: DWord);
  function Memory_GetBank(bank: Byte): DWord;
  
  // Memory access
  function Memory_ReadByte(address: DWord): Byte;
  procedure Memory_WriteByte(address: DWord; value: Byte);
  function Memory_ReadWord(address: DWord): Word;
  procedure Memory_WriteWord(address: DWord; value: Word);
  
  // Memory test
  function Memory_Test(address: DWord; size: Word): Boolean;
  
  // Memory zeroing
  procedure Memory_Zero(address: DWord; size: Word);
  
implementation
  // Platform-specific implementation
end.
```

### 4.2 Memory Detection

**REQUIREMENT:** HAL **MUST** detect memory configuration.

**MEMORY CONFIGURATION:**
- Total memory size
- Bank size (always 64KB for 65C816)
- Number of banks
- Memory type (RAM, ROM, etc.)

**DETECTION FUNCTION:**
```pascal
type
  MemoryConfig = record
    TotalSize: DWord;          // Total memory in bytes
    BankSize: Word;            // Bank size (65536)
    BankCount: Byte;           // Number of banks (256)
    RAMBanks: Byte;            // Number of RAM banks
    ROMBanks: Byte;            // Number of ROM banks
  end;
  
function Memory_DetectConfig(var config: MemoryConfig): Boolean;
```

---

## 5. Interrupt HAL

### 5.1 Interrupt Operations

**REQUIREMENT:** Interrupt HAL **MUST** abstract interrupt operations.

**INTERRUPT OPERATIONS:**
```pascal
unit InterruptHAL;

interface
  // Vector operations
  procedure Interrupt_SetVector(vector: Byte; address: DWord);
  function Interrupt_GetVector(vector: Byte): DWord;
  
  // Interrupt control
  procedure Interrupt_Enable;
  procedure Interrupt_Disable;
  function Interrupt_Enabled: Boolean;
  
  // Interrupt status
  function Interrupt_GetPending: Byte;
  procedure Interrupt_ClearPending(mask: Byte);
  
  // Interrupt masking
  procedure Interrupt_Mask(mask: Byte);
  procedure Interrupt_Unmask(mask: Byte);
  function Interrupt_GetMask: Byte;
  
implementation
  // Platform-specific implementation
end.
```

### 5.2 Interrupt Detection

**REQUIREMENT:** HAL **MUST** detect interrupt capabilities.

**INTERRUPT CAPABILITIES:**
- Number of interrupt sources
- Interrupt controller type
- Priority support
- Masking support

---

## 6. Timer HAL

### 6.1 Timer Operations

**REQUIREMENT:** Timer HAL **MUST** abstract timer operations.

**TIMER OPERATIONS:**
```pascal
unit TimerHAL;

interface
  // Timer configuration
  procedure Timer_SetFrequency(freq_hz: Word);
  function Timer_GetFrequency: Word;
  
  // Timer control
  procedure Timer_Start;
  procedure Timer_Stop;
  procedure Timer_Reset;
  
  // Timer value
  function Timer_GetValue: DWord;
  procedure Timer_SetValue(value: DWord);
  
  // Timer interrupt
  procedure Timer_EnableInterrupt;
  procedure Timer_DisableInterrupt;
  function Timer_InterruptPending: Boolean;
  
implementation
  // Platform-specific implementation
end.
```

### 6.2 Timer Detection

**REQUIREMENT:** HAL **MUST** detect timer availability.

**TIMER DETECTION:**
- Hardware timer available?
- Timer frequency range
- Timer resolution
- Interrupt support

---

## 7. I/O HAL

### 7.1 I/O Port Operations

**REQUIREMENT:** I/O HAL **MUST** abstract I/O port operations.

**I/O OPERATIONS:**
```pascal
unit IOHAL;

interface
  // Port read/write
  function IO_ReadPort(port: Word): Byte;
  procedure IO_WritePort(port: Word; value: Byte);
  function IO_ReadPortWord(port: Word): Word;
  procedure IO_WritePortWord(port: Word; value: Word);
  
  // Port direction
  procedure IO_SetPortDirection(port: Word; direction: Byte);
  function IO_GetPortDirection(port: Word): Byte;
  
  // Port pull-up/pull-down
  procedure IO_SetPullUp(port: Word; mask: Byte);
  procedure IO_SetPullDown(port: Word; mask: Byte);
  
implementation
  // Platform-specific implementation
end.
```

### 7.2 I/O Detection

**REQUIREMENT:** HAL **MUST** detect I/O capabilities.

**I/O CAPABILITIES:**
- Number of I/O ports
- Port width (8-bit, 16-bit)
- Direction control
- Pull-up/pull-down support

---

## 8. Device HAL

### 8.1 Device Operations

**REQUIREMENT:** Device HAL **MUST** abstract device operations.

**DEVICE OPERATIONS:**
```pascal
unit DeviceHAL;

interface
  // Device detection
  function Device_Detect(deviceType: DeviceType): Boolean;
  function Device_GetCount(deviceType: DeviceType): Byte;
  
  // Device configuration
  function Device_Configure(deviceID: Byte; config: DeviceConfig): Boolean;
  function Device_GetConfig(deviceID: Byte; var config: DeviceConfig): Boolean;
  
  // Device status
  function Device_GetStatus(deviceID: Byte): DeviceStatus;
  
implementation
  // Platform-specific implementation
end.
```

### 8.2 Device Detection

**REQUIREMENT:** HAL **MUST** detect available devices.

**DEVICE DETECTION:**
- Video controller
- Keyboard controller
- Serial controller
- Storage controller
- Other devices

---

## 9. Platform Detection

### 9.1 Platform Identification

**REQUIREMENT:** HAL **MUST** identify platform.

**PLATFORM IDENTIFICATION:**
```pascal
type
  PlatformID = (
    PLATFORM_65C816_GENERIC,
    PLATFORM_65C816_CUSTOM,
    PLATFORM_UNKNOWN
  );
  
function HAL_GetPlatformID: PlatformID;
function HAL_GetPlatformName: string;
```

### 9.2 Feature Detection

**REQUIREMENT:** HAL **MUST** detect platform features.

**FEATURE DETECTION:**
```pascal
type
  PlatformFeatures = record
    HasMMU: Boolean;           // Hardware MMU (false for PascalOS)
    HasMemoryGuard: Boolean;    // MemoryGuard support (true)
    HasRTC: Boolean;            // Real-time clock
    HasWatchdog: Boolean;       // Watchdog timer
    HasDMA: Boolean;            // DMA controller
    HasCache: Boolean;          // CPU cache
  end;
  
function HAL_DetectFeatures(var features: PlatformFeatures): Boolean;
```

---

## 10. HAL Initialization

### 10.1 Initialization Sequence

**REQUIREMENT:** HAL **MUST** be initialized before kernel.

**INITIALIZATION:**
1. **Platform Detection:** Identify platform
2. **Feature Detection:** Detect hardware features
3. **CPU HAL:** Initialize CPU HAL
4. **Memory HAL:** Initialize memory HAL
5. **Interrupt HAL:** Initialize interrupt HAL
6. **Timer HAL:** Initialize timer HAL (if available)
7. **I/O HAL:** Initialize I/O HAL
8. **Device HAL:** Initialize device HAL

### 10.2 Initialization Errors

**REQUIREMENT:** HAL initialization **MUST** handle errors.

**ERROR HANDLING:**
- If platform detection fails, use generic platform
- If feature detection fails, assume minimal features
- If HAL init fails, kernel panic (cannot continue)

---

## 11. HAL Interface

### 11.1 Standard Interface

**REQUIREMENT:** HAL **MUST** provide standard interface.

**INTERFACE STRUCTURE:**
```pascal
unit PascalOSHAL;

interface
  // Platform information
  function HAL_GetPlatformID: PlatformID;
  function HAL_GetPlatformName: string;
  function HAL_DetectFeatures(var features: PlatformFeatures): Boolean;
  
  // CPU operations
  procedure HAL_CPU_SwitchToNativeMode;
  procedure HAL_CPU_EnableInterrupts;
  procedure HAL_CPU_DisableInterrupts;
  
  // Memory operations
  procedure HAL_Memory_SetBank(bank: Byte; address: DWord);
  function HAL_Memory_ReadByte(address: DWord): Byte;
  procedure HAL_Memory_WriteByte(address: DWord; value: Byte);
  
  // Interrupt operations
  procedure HAL_Interrupt_SetVector(vector: Byte; address: DWord);
  procedure HAL_Interrupt_Enable;
  procedure HAL_Interrupt_Disable;
  
  // Timer operations
  function HAL_Timer_Available: Boolean;
  procedure HAL_Timer_SetFrequency(freq_hz: Word);
  function HAL_Timer_GetValue: DWord;
  
  // I/O operations
  function HAL_IO_ReadPort(port: Word): Byte;
  procedure HAL_IO_WritePort(port: Word; value: Byte);
  
  // Device operations
  function HAL_Device_Detect(deviceType: DeviceType): Boolean;
  
implementation
  // Platform-specific implementation
end.
```

### 11.2 Platform Implementation

**REQUIREMENT:** Each platform **MUST** implement HAL interface.

**PLATFORM IMPLEMENTATION:**
- Platform-specific code in separate unit
- Implements all HAL functions
- Handles platform-specific hardware
- Optimized for platform

---

## 12. Portability

### 12.1 Kernel Portability

**REQUIREMENT:** Kernel **MUST** use HAL for hardware access.

**PORTABILITY RULES:**
- Kernel code uses HAL functions only
- No direct hardware register access in kernel
- No platform-specific code in kernel
- All hardware access through HAL

### 12.2 Platform Porting

**REQUIREMENT:** Porting **MUST** require only HAL implementation.

**PORTING PROCESS:**
1. Create platform HAL implementation
2. Implement all HAL functions
3. Test HAL implementation
4. Kernel should work without changes

---

## 13. Compliance

### 13.1 Mandatory Requirements

**MUST:**
- ✅ Provide standard HAL interface
- ✅ Abstract all hardware access
- ✅ Detect platform and features
- ✅ Initialize before kernel
- ✅ Enable kernel portability

### 13.2 Optional Requirements

**MAY:**
- Support multiple platforms simultaneously
- Support runtime platform detection
- Support platform-specific optimizations
- Support hardware feature detection

---

## 14. Examples

### 14.1 Using HAL for Memory Access

```pascal
// Kernel code (platform-independent)
procedure ZeroMemory(bank: Byte; offset: Word; size: Word);
var
  address: DWord;
  i: Word;
begin
  address := (bank shl 16) or offset;
  for i := 0 to size - 1 do
  begin
    HAL_Memory_WriteByte(address + i, 0);
  end;
end;
```

### 14.2 Using HAL for Interrupts

```pascal
// Kernel code (platform-independent)
procedure SetupSyscallHandler;
begin
  HAL_Interrupt_SetVector(VECTOR_COP, @SyscallHandler);
  HAL_Interrupt_Enable;
end;
```

### 14.3 Platform Detection

```pascal
var
  platform: PlatformID;
  features: PlatformFeatures;
  
begin
  platform := HAL_GetPlatformID;
  WriteLn('Platform: ', HAL_GetPlatformName);
  
  HAL_DetectFeatures(features);
  WriteLn('RTC: ', features.HasRTC);
  WriteLn('Watchdog: ', features.HasWatchdog);
end;
```

---

## 15. References

- **PascalOS Bootloader:** Hardware initialization
- **PascalOS Interrupt Handling:** Interrupt HAL usage
- **PascalOS MemoryGuard:** Memory HAL usage
- **PascalOS Timer System:** Timer HAL usage

---

**End of Specification**
