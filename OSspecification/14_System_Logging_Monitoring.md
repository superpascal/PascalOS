# PascalOS Specification: System Logging and Monitoring

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the system logging and monitoring system for PascalOS. The logging system provides mechanisms for recording system events, errors, and diagnostic information, while the monitoring system tracks system health, performance, and resource usage.

**Implementation Language:** All logging and monitoring code **MUST** be implemented in **SuperPascal**. Logging API, log formatting, log file management, system metrics collection, and health monitoring **MUST** all be in SuperPascal. No assembly code is required for logging or monitoring.

**Key Concepts:**
- **Log Levels:** Debug, Info, Warning, Error, Fatal
- **Log Destinations:** Console, file, serial, null
- **Log Format:** Structured log format with timestamps
- **System Metrics:** CPU usage, memory usage, process count
- **Resource Tracking:** Bank allocation, device usage
- **Health Monitoring:** System health checks and alerts

**Design Inspiration:** Based on Zeal-8-bit-OS logging and modern OS logging practices.

---

## 2. Logging System

### 2.1 Log Levels

**REQUIREMENT:** Logging **MUST** support multiple log levels.

**LOG LEVELS:**
```pascal
type
  LogLevel = (
    LOG_DEBUG,    // Debug information (development only)
    LOG_INFO,     // Informational messages
    LOG_WARNING,  // Warning messages
    LOG_ERROR,    // Error messages
    LOG_FATAL     // Fatal errors (system may crash)
  );
```

**LEVEL USAGE:**
- **DEBUG:** Detailed debugging information (disabled in release)
- **INFO:** Normal operational messages
- **WARNING:** Warning conditions (non-fatal)
- **ERROR:** Error conditions (recoverable)
- **FATAL:** Fatal errors (system may halt)

### 2.2 Log Format

**REQUIREMENT:** Log entries **MUST** follow standard format.

**LOG ENTRY FORMAT:**
```
[YYYY-MM-DD HH:MM:SS.mmm] [LEVEL] [COMPONENT] Message
```

**EXAMPLE:**
```
[2024-12-15 10:30:45.123] [INFO] [KERNEL] System initialized
[2024-12-15 10:30:45.456] [ERROR] [VFS] Failed to open file: test.txt
[2024-12-15 10:30:45.789] [WARNING] [MEMORY] Low memory: 10 banks free
```

**LOG ENTRY STRUCTURE:**
```pascal
type
  LogEntry = record
    Timestamp: DWord;      // Milliseconds since boot
    Level: LogLevel;
    Component: string[8];  // Component name (KERNEL, VFS, etc.)
    Message: string[128];  // Log message
  end;
```

### 2.3 Log Destinations

**REQUIREMENT:** Logging **MUST** support multiple destinations.

**LOG DESTINATIONS:**
- **Console:** Video/text output
- **File:** Log file on SD card
- **Serial:** Serial port output
- **Null:** Discard logs (disable logging)

**DESTINATION CONFIGURATION:**
```pascal
type
  LogDestination = (LOG_CONSOLE, LOG_FILE, LOG_SERIAL, LOG_NULL);
  
var
  LogDestinations: set of LogDestination;
```

**MULTIPLE DESTINATIONS:**
- Can log to multiple destinations simultaneously
- Each destination can have different log level filter
- Console: Always enabled (if video available)
- File: Optional (if filesystem available)
- Serial: Optional (if serial available)

---

## 3. Logging API

### 3.1 Core Logging Functions

**FUNCTION:** `LogDebug`

**DESCRIPTION:** Log debug message.

**SIGNATURE:**
```pascal
procedure LogDebug(component: string; message: string);
```

**FUNCTION:** `LogInfo`

**DESCRIPTION:** Log informational message.

**SIGNATURE:**
```pascal
procedure LogInfo(component: string; message: string);
```

**FUNCTION:** `LogWarning`

**DESCRIPTION:** Log warning message.

**SIGNATURE:**
```pascal
procedure LogWarning(component: string; message: string);
```

**FUNCTION:** `LogError`

**DESCRIPTION:** Log error message.

**SIGNATURE:**
```pascal
procedure LogError(component: string; message: string);
```

**FUNCTION:** `LogFatal`

**DESCRIPTION:** Log fatal error message.

**SIGNATURE:**
```pascal
procedure LogFatal(component: string; message: string);
```

### 3.2 Generic Log Function

**FUNCTION:** `Log`

**DESCRIPTION:** Log message with specified level.

**SIGNATURE:**
```pascal
procedure Log(level: LogLevel; component: string; message: string);
```

**BEHAVIOR:**
- Formats log entry
- Filters by log level (if level < configured minimum, skip)
- Writes to all enabled destinations
- Adds timestamp

### 3.3 Formatted Logging

**FUNCTION:** `LogFormat`

**DESCRIPTION:** Log formatted message.

**SIGNATURE:**
```pascal
procedure LogFormat(
  level: LogLevel;
  component: string;
  format: string;
  args: array of const
);
```

**USAGE:**
```pascal
LogFormat(LOG_INFO, 'VFS', 'Opened file: %s, handle: %d', ['test.txt', handle]);
```

---

## 4. Logging Configuration

### 4.1 Log Level Filter

**REQUIREMENT:** Logging **MUST** support log level filtering.

**CONFIGURATION:**
```pascal
var
  MinLogLevel: LogLevel = LOG_INFO;  // Minimum level to log
```

**BEHAVIOR:**
- Messages below minimum level are discarded
- Reduces log volume
- Improves performance

**CONFIGURATION:**
- **Release Build:** LOG_INFO (no debug messages)
- **Debug Build:** LOG_DEBUG (all messages)
- **Runtime:** Can be changed (if config persistence supported)

### 4.2 Component Filtering

**REQUIREMENT:** Logging **MAY** support component filtering.

**COMPONENT FILTER:**
```pascal
var
  LogComponents: set of string[8];  // Components to log
```

**BEHAVIOR:**
- Only log messages from enabled components
- Reduces log volume
- Focus on specific components

---

## 5. Log File Management

### 5.1 Log File Location

**REQUIREMENT:** Log files **MUST** be stored on SD card.

**LOG FILE:**
- **Path:** `A:/System/pascalos.log`
- **Format:** Text file, one entry per line
- **Rotation:** Rotate when file exceeds size limit

### 5.2 Log Rotation

**REQUIREMENT:** Log files **MUST** support rotation.

**ROTATION STRATEGY:**
- **Size Limit:** 64KB per log file
- **Rotation:** Rename current to `.old`, create new
- **Retention:** Keep only current and previous
- **Automatic:** Rotate automatically on size limit

**ROTATION PROCESS:**
1. Check log file size
2. If size > limit, close current file
3. Rename `pascalos.log` to `pascalos.log.old`
4. Delete old `pascalos.log.old` (if exists)
5. Create new `pascalos.log`
6. Continue logging

---

## 6. System Monitoring

### 6.1 System Metrics

**REQUIREMENT:** System **MUST** track system metrics.

**SYSTEM METRICS:**
```pascal
type
  SystemMetrics = record
    Uptime: DWord;              // Milliseconds since boot
    ProcessCount: Word;         // Number of running processes
    FreeBanks: Word;             // Number of free memory banks
    AllocatedBanks: Word;       // Number of allocated banks
    CPUUsage: Byte;              // CPU usage percentage (0-100)
    MemoryUsage: Byte;           // Memory usage percentage (0-100)
    OpenDevices: Word;           // Number of open devices
    MailboxCount: Word;          // Number of active mailboxes
  end;
```

### 6.2 Metrics Collection

**FUNCTION:** `GetSystemMetrics`

**DESCRIPTION:** Get current system metrics.

**SIGNATURE:**
```pascal
function GetSystemMetrics(var metrics: SystemMetrics): Boolean;
```

**BEHAVIOR:**
- Collects current system state
- Calculates usage percentages
- Returns metrics structure
- Returns True on success

### 6.3 Resource Tracking

**REQUIREMENT:** System **MUST** track resource usage.

**RESOURCE TRACKING:**
- **Memory Banks:** Track allocation/free
- **Processes:** Track process count
- **Devices:** Track open devices
- **Mailboxes:** Track active mailboxes
- **Drivers:** Track loaded drivers

**TRACKING FUNCTIONS:**
```pascal
function GetMemoryUsage(var free: Word; var total: Word): Boolean;
function GetProcessCount: Word;
function GetDeviceCount: Word;
function GetMailboxCount: Word;
```

---

## 7. Health Monitoring

### 7.1 Health Checks

**REQUIREMENT:** System **MAY** perform health checks.

**HEALTH CHECKS:**
- **Memory:** Check for memory leaks
- **Processes:** Check for hung processes
- **Devices:** Check device status
- **Filesystem:** Check filesystem health

**HEALTH CHECK FUNCTION:**
```pascal
type
  HealthStatus = (HEALTH_OK, HEALTH_WARNING, HEALTH_ERROR);
  
function CheckSystemHealth: HealthStatus;
```

### 7.2 Alerts

**REQUIREMENT:** System **MAY** generate alerts.

**ALERT TYPES:**
- **Low Memory:** Free banks below threshold
- **High CPU:** CPU usage above threshold
- **Device Error:** Device operation failed
- **Process Hung:** Process not responding

**ALERT FUNCTION:**
```pascal
procedure Alert(level: LogLevel; message: string);
```

---

## 8. Performance Monitoring

### 8.1 Performance Metrics

**REQUIREMENT:** System **MAY** track performance metrics.

**PERFORMANCE METRICS:**
- **Syscall Count:** Number of syscalls
- **Syscall Time:** Average syscall time
- **Context Switches:** Number of context switches
- **Interrupt Count:** Number of interrupts
- **I/O Operations:** Number of I/O operations

### 8.2 Performance Tracking

**FUNCTION:** `GetPerformanceMetrics`

**DESCRIPTION:** Get performance metrics.

**SIGNATURE:**
```pascal
function GetPerformanceMetrics(var metrics: PerformanceMetrics): Boolean;
```

**USAGE:**
- Development: Identify performance bottlenecks
- Debugging: Understand system behavior
- Optimization: Measure optimization impact

---

## 9. Logging Implementation

### 9.1 Logging Initialization

**REQUIREMENT:** Logging **MUST** be initialized at boot.

**INITIALIZATION:**
1. Set default log level (LOG_INFO)
2. Enable console logging (if video available)
3. Enable file logging (if filesystem available)
4. Enable serial logging (if serial available)
5. Open log file (if file logging enabled)

### 9.2 Logging Performance

**REQUIREMENT:** Logging **MUST** be efficient.

**OPTIMIZATION:**
- **Conditional Compilation:** Remove debug logs in release
- **Async Logging:** Queue logs for background writing (if supported)
- **Buffering:** Buffer logs before writing
- **Minimal Formatting:** Fast formatting for common cases

---

## 10. Compliance

### 10.1 Mandatory Requirements

**MUST:**
- ✅ Support multiple log levels
- ✅ Support multiple log destinations
- ✅ Format log entries consistently
- ✅ Add timestamps to log entries
- ✅ Support log level filtering
- ✅ Track system metrics
- ✅ Initialize logging at boot

### 10.2 Optional Requirements

**MAY:**
- Support log rotation
- Support component filtering
- Support health monitoring
- Support performance monitoring
- Support async logging
- Support log buffering

---

## 11. Examples

### 11.1 Basic Logging

```pascal
begin
  LogInfo('KERNEL', 'System starting');
  LogWarning('MEMORY', 'Low memory: 10 banks free');
  LogError('VFS', 'Failed to open file: test.txt');
  LogFatal('KERNEL', 'Kernel panic: unrecoverable error');
end;
```

### 11.2 Formatted Logging

```pascal
LogFormat(LOG_INFO, 'VFS', 'Opened file: %s, handle: %d', ['test.txt', 3]);
LogFormat(LOG_ERROR, 'MEMORY', 'Allocation failed: requested %d banks, %d available', [5, 2]);
```

### 11.3 System Metrics

```pascal
var
  metrics: SystemMetrics;
  
begin
  if GetSystemMetrics(metrics) then
  begin
    WriteLn('Uptime: ', metrics.Uptime, ' ms');
    WriteLn('Processes: ', metrics.ProcessCount);
    WriteLn('Free banks: ', metrics.FreeBanks);
    WriteLn('CPU usage: ', metrics.CPUUsage, '%');
  end;
end;
```

---

## 12. References

- **Zeal-8-bit-OS Logging:** Design patterns
- **PascalOS Timer System:** Timestamp source
- **PascalOS VFS:** Log file storage
- **PascalOS Configuration:** Log level configuration

---

**End of Specification**
