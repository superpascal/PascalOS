# PascalOS Specification: Timer System

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the timer and time management system for PascalOS. The timer system provides timekeeping, sleep functionality, and date/time management for both kernel and user programs.

**Implementation Language:** All timer system code **MUST** be implemented in **SuperPascal**. Timer abstraction, time calculations, date/time structures, and timer driver interface **MUST** all be in SuperPascal. Timer interrupt handlers **MUST** be SuperPascal procedures (called from assembly interrupt entry code). Hardware timer register access **MAY** use HAL functions or minimal assembly, but all timer logic **MUST** be in SuperPascal.

**Key Concepts:**
- **Driver-Based Abstraction:** Timer functions provided by drivers
- **Hardware/Software Fallback:** Software timer if no hardware available
- **Millisecond Granularity:** Time measured in milliseconds
- **Date/Time Structures:** Separate structures for date and time
- **Multiple Timers:** Support for multiple timer sources

**Design Inspiration:** Based on Zeal-8-bit-OS timer system, adapted for PascalOS and SuperPascal.

---

## 2. Timer Architecture

### 2.1 Timer Abstraction

**REQUIREMENT:** Timer system **MUST** abstract hardware implementation.

**ARCHITECTURE:**
```
User Program / Kernel
    ↓
Timer API (Syscalls)
    ↓
Timer Abstraction Layer
    ↓
    ├──→ Hardware Timer Driver
    │       └──→ Real-time clock, VBLANK, etc.
    │
    └──→ Software Timer (Fallback)
            └──→ CPU cycle counting
```

**BENEFITS:**
- Hardware-agnostic API
- Automatic fallback
- Multiple timer sources
- Driver-based implementation

### 2.2 Timer Initialization

**REQUIREMENT:** Timer drivers **MUST** register with timer system.

**INITIALIZATION:**
```pascal
procedure TimerInit(
  msleep: TimerMsleepFunc;
  settime: TimerSetTimeFunc;
  gettime: TimerGetTimeFunc
);
```

**PARAMETERS:**
- `msleep`: Sleep function (can be nil for default)
- `settime`: Set time function (can be nil)
- `gettime`: Get time function (can be nil)

**BEHAVIOR:**
- Stores function pointers
- Allows nil for optional functions
- Software fallback if nil

---

## 3. Timer Functions

### 3.1 Sleep Function

**SYSCALL:** `TimeSleep`

**DESCRIPTION:** Sleep for specified duration.

**SIGNATURE:**
```pascal
procedure TimeSleep(duration_ms: Word);
```

**PARAMETERS:**
- `duration_ms`: Duration in milliseconds (0-65535, max ~65 seconds)

**BEHAVIOR:**
- Blocks current process
- Yields CPU to scheduler
- Wakes after duration
- Uses hardware timer if available
- Falls back to software timer

**IMPLEMENTATION:**
- Hardware: Uses timer interrupt
- Software: CPU cycle counting
- Cooperative: Process yields during sleep

### 3.2 Get Time

**SYSCALL:** `TimeGet`

**DESCRIPTION:** Get current time.

**SIGNATURE:**
```pascal
function TimeGet(clock_id: Byte; var time_ms: Word): Boolean;
```

**PARAMETERS:**
- `clock_id`: Clock identifier (0 = system clock)
- `time_ms`: Output time in milliseconds

**RETURNS:**
- True on success
- False if timer not available

**BEHAVIOR:**
- Returns elapsed time since boot
- Millisecond granularity
- Wraps after 65535 ms (~65 seconds)
- Uses hardware timer if available

### 3.3 Set Time

**SYSCALL:** `TimeSet`

**DESCRIPTION:** Set time counter.

**SIGNATURE:**
```pascal
function TimeSet(clock_id: Byte; time_ms: Word): Boolean;
```

**PARAMETERS:**
- `clock_id`: Clock identifier (0 = system clock)
- `time_ms`: Time value in milliseconds

**RETURNS:**
- True on success
- False if not supported

**BEHAVIOR:**
- Sets time counter to specified value
- May not be supported by all timers
- Returns False if not implemented

---

## 4. Date/Time Structures

### 4.1 Time Structure

**REQUIREMENT:** Time **MUST** be represented as milliseconds.

**TIME STRUCTURE:**
```pascal
type
  TimeMillis = Word;  // Milliseconds (0-65535, ~65 seconds)
```

**LIMITATIONS:**
- 16-bit: Maximum 65535 ms (~65 seconds)
- Wraps after maximum
- For longer durations, use date

**USAGE:**
- Short delays (sleep)
- Timeouts
- Elapsed time measurement

### 4.2 Date Structure

**REQUIREMENT:** Date **MUST** use BCD format.

**DATE STRUCTURE:**
```pascal
type
  DateStruct = record
    Year: Word;      // BCD: 1970-2999 (e.g., 0x2024 = 2024)
    Month: Byte;     // BCD: 1-12 (e.g., 0x12 = 12)
    Day: Byte;       // BCD: 1-31 (e.g., 0x25 = 25)
    DayOfWeek: Byte; // BCD: 1-7 (Sunday=1, Monday=2, ...)
    Hours: Byte;     // BCD: 0-23 (e.g., 0x14 = 14)
    Minutes: Byte;   // BCD: 0-59 (e.g., 0x30 = 30)
    Seconds: Byte;   // BCD: 0-59 (e.g., 0x45 = 45)
  end;
```

**BCD FORMAT:**
- One digit per nibble
- Example: 2024 = 0x2024 (binary: 0010 0000 0010 0100)
- Efficient for display
- Easy to convert to ASCII

**FIELD RANGES:**
- Year: 1970-2999
- Month: 1-12
- Day: 1-31
- DayOfWeek: 1-7 (Sunday=1)
- Hours: 0-23
- Minutes: 0-59
- Seconds: 0-59

### 4.3 Date Functions

**SYSCALL:** `DateGet`

**DESCRIPTION:** Get current date.

**SIGNATURE:**
```pascal
function DateGet(var date: DateStruct): Boolean;
```

**RETURNS:**
- True on success
- False if date not available

**BEHAVIOR:**
- Returns current date/time
- Requires RTC or date driver
- Returns False if not available

**SYSCALL:** `DateSet`

**DESCRIPTION:** Set current date.

**SIGNATURE:**
```pascal
function DateSet(const date: DateStruct): Boolean;
```

**RETURNS:**
- True on success
- False if not supported

**BEHAVIOR:**
- Sets system date/time
- Requires RTC or date driver
- Validates date values
- Returns False if invalid

---

## 5. Timer Drivers

### 5.1 Hardware Timer Driver

**REQUIREMENT:** Hardware timers **MUST** implement timer interface.

**TIMER DRIVER INTERFACE:**
```pascal
type
  TimerDriver = record
    Name: string[8];
    Msleep: function(duration_ms: Word): Boolean;
    SetTime: function(clock_id: Byte; time_ms: Word): Boolean;
    GetTime: function(clock_id: Byte; var time_ms: Word): Boolean;
    SetDate: function(const date: DateStruct): Boolean;
    GetDate: function(var date: DateStruct): Boolean;
  end;
```

**DRIVER REGISTRATION:**
- Driver calls `TimerInit` at initialization
- Provides function pointers
- Can provide subset of functions (nil for unsupported)

### 5.2 Timer Sources

**SUPPORTED TIMER SOURCES:**
- **Real-Time Clock (RTC):** Hardware RTC chip
- **VBLANK:** Video vertical blanking interrupt
- **System Timer:** Hardware system timer
- **Software Timer:** CPU cycle counting (fallback)

**TIMER SELECTION:**
- RTC preferred (most accurate)
- VBLANK for video-related timing
- System timer for general use
- Software timer as last resort

### 5.3 Software Timer Implementation

**REQUIREMENT:** Software timer **MUST** be available as fallback.

**SOFTWARE TIMER:**
```pascal
function SoftwareMsleep(duration_ms: Word): Boolean;
var
  cycles_per_ms: Word;
  i: Word;
begin
  if duration_ms = 0 then
    Exit;
    
  // Calculate cycles per millisecond
  cycles_per_ms := CPU_FREQ div 1000 div INSTRUCTIONS_PER_LOOP;
  
  // Waste CPU cycles
  for i := 1 to duration_ms do
  begin
    WasteCycles(cycles_per_ms);
    ProcessYield;  // Yield to scheduler
  end;
  
  Result := True;
end;
```

**ACCURACY:**
- Depends on CPU frequency
- Affected by interrupts
- Not precise (approximate)
- Suitable for delays, not timing

---

## 6. Timer Availability

### 6.1 Timer Check

**FUNCTION:** `TimerIsAvailable`

**DESCRIPTION:** Check timer availability.

**SIGNATURE:**
```pascal
function TimerIsAvailable: Byte;
```

**RETURNS:**
- Bit 0: Timer available (1) or not (0)
- Bit 1: Date available (1) or not (0)

**BEHAVIOR:**
- Checks if timer functions registered
- Checks if date functions registered
- Returns availability flags

**USAGE:**
```pascal
var
  available: Byte;
  
begin
  available := TimerIsAvailable;
  if (available and 1) = 0 then
    WriteLn('Timer not available');
  if (available and 2) = 0 then
    WriteLn('Date not available');
end;
```

### 6.2 Boot-Time Warnings

**REQUIREMENT:** Kernel **MUST** warn if timer/date unavailable.

**BOOT BEHAVIOR:**
- Check timer availability at boot
- Print warning if timer unavailable
- Print warning if date unavailable
- Continue boot (timer optional)

---

## 7. Timer Integration

### 7.1 Scheduler Integration

**REQUIREMENT:** Timer **MUST** integrate with scheduler.

**INTEGRATION:**
- Sleep function yields to scheduler
- Timer interrupts can trigger scheduling
- Timeout support for blocking operations
- Process wake-up on timeout

### 7.2 Driver Integration

**REQUIREMENT:** Drivers **MUST** be able to provide timer functions.

**INTEGRATION:**
- Video driver can provide VBLANK timer
- RTC driver can provide date/time
- System timer driver provides general timing
- Multiple timers can coexist

**EXAMPLE (Video Driver):**
```pascal
procedure VideoInit;
begin
  // ... video initialization ...
  
  // Register VBLANK timer
  TimerInit(
    @VideoMsleep,      // Sleep function
    nil,               // Set time (not supported)
    @VideoGetVblank    // Get time function
  );
end;
```

---

## 8. Time Calculations

### 8.1 Time Conversion

**FUNCTION:** `TimeToDate`

**DESCRIPTION:** Convert time to date (if RTC available).

**SIGNATURE:**
```pascal
function TimeToDate(time_ms: Word; var date: DateStruct): Boolean;
```

**BEHAVIOR:**
- Converts milliseconds to date
- Requires RTC or date driver
- Returns False if not available

### 8.2 Date Validation

**FUNCTION:** `DateValidate`

**DESCRIPTION:** Validate date structure.

**SIGNATURE:**
```pascal
function DateValidate(const date: DateStruct): Boolean;
```

**BEHAVIOR:**
- Validates all date fields
- Checks ranges
- Validates day of month
- Returns True if valid

**VALIDATION RULES:**
- Year: 1970-2999
- Month: 1-12
- Day: 1-31 (validated against month)
- Hours: 0-23
- Minutes: 0-59
- Seconds: 0-59

---

## 9. Performance Considerations

### 9.1 Timer Accuracy

**CONSIDERATIONS:**
- Hardware timers: High accuracy
- Software timers: Low accuracy
- Interrupt latency affects accuracy
- Scheduler overhead affects sleep

**RECOMMENDATIONS:**
- Use hardware timers when available
- Software timer for approximate delays
- Don't rely on software timer for precise timing

### 9.2 Timer Overhead

**CONSIDERATIONS:**
- Function call overhead
- Interrupt handling
- Context switching
- Scheduler overhead

**OPTIMIZATION:**
- Inline small functions
- Minimize interrupt overhead
- Efficient context switching
- Fast timer access

---

## 10. Compliance

### 10.1 Mandatory Requirements

**MUST:**
- ✅ Provide timer abstraction layer
- ✅ Support hardware and software timers
- ✅ Implement sleep function
- ✅ Implement get time function
- ✅ Check timer availability
- ✅ Warn if timer unavailable
- ✅ Integrate with scheduler

### 10.2 Optional Requirements

**MAY:**
- Support multiple timers
- Support date functions
- Support set time function
- Support time conversion
- Support high-resolution timers

---

## 11. Examples

### 11.1 Sleep Example

```pascal
begin
  // Sleep for 1 second
  TimeSleep(1000);
  
  // Sleep for 100 milliseconds
  TimeSleep(100);
  
  WriteLn('Slept successfully');
end;
```

### 11.2 Get Time Example

```pascal
var
  time_ms: Word;
  
begin
  if TimeGet(0, time_ms) then
    WriteLn('Time: ', time_ms, ' ms')
  else
    WriteLn('Timer not available');
end;
```

### 11.3 Date Example

```pascal
var
  date: DateStruct;
  
begin
  if DateGet(date) then
  begin
    WriteLn('Date: ', date.Year, '-', date.Month, '-', date.Day);
    WriteLn('Time: ', date.Hours, ':', date.Minutes, ':', date.Seconds);
  end
  else
    WriteLn('Date not available');
end;
```

### 11.4 Timer Driver Example

```pascal
unit RTCDriver;

interface
  // RTC driver interface

implementation
  // RTC driver implementation
  
  function RTCMsleep(duration_ms: Word): Boolean;
  begin
    // Use RTC interrupt for sleep
    // Wait for interrupt duration_ms times
    Result := True;
  end;
  
  function RTCGetTime(clock_id: Byte; var time_ms: Word): Boolean;
  begin
    // Read RTC and convert to milliseconds
    Result := True;
  end;
  
  function RTCGetDate(var date: DateStruct): Boolean;
  begin
    // Read RTC date
    Result := True;
  end;
  
  procedure RTCInit;
  begin
    // Initialize RTC hardware
    // Register timer functions
    TimerInit(
      @RTCMsleep,
      nil,  // Set time not supported
      @RTCGetTime
    );
    
    // Register date functions
    DateInit(
      nil,  // Set date not supported
      @RTCGetDate
    );
  end;
  
  initialization
    RTCInit;
end.
```

---

## 12. References

- **Zeal-8-bit-OS Timer System:** Design inspiration
- **PascalOS Driver Model:** Driver integration
- **PascalOS Syscall Specification:** Syscall interface
- **Real-Time Clock (RTC):** Hardware reference

---

**End of Specification**
