# PascalOS Specification: Configuration System

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the build-time configuration system for PascalOS. The configuration system allows developers to customize kernel features, limits, and target-specific options at compile time, enabling optimized builds for different use cases and hardware configurations.

**Implementation Language:** Configuration system **MUST** generate **SuperPascal configuration headers** (constants and type definitions). Configuration processing, validation, and header generation **MUST** be implemented in the build system (CMake/Python/etc.). Generated configuration **MUST** be available as SuperPascal constants. No assembly code is required.

**Key Concepts:**
- **Build-Time Configuration:** Options set during compilation
- **Feature Flags:** Enable/disable features
- **Limits:** Configurable system limits
- **Target-Specific Options:** Platform-specific settings
- **Generated Headers:** Configuration values in SuperPascal code

**Design Inspiration:** Based on Zeal-8-bit-OS menuconfig system, adapted for PascalOS and CMake.

---

## 2. Configuration Architecture

### 2.1 Configuration Sources

**REQUIREMENT:** Configuration **MUST** come from multiple sources.

**CONFIGURATION SOURCES:**
1. **Default Configuration:** Built-in defaults
2. **Configuration File:** `pascalos.config` (user-provided)
3. **CMake Variables:** Command-line or CMakeCache
4. **Environment Variables:** Optional overrides

**PRIORITY (highest to lowest):**
1. Environment variables
2. CMake variables
3. Configuration file
4. Default values

### 2.2 Configuration File Format

**REQUIREMENT:** Configuration file **MUST** use simple key-value format.

**CONFIGURATION FILE:**
```ini
# PascalOS Configuration File
# Format: KEY=VALUE

# Process Management
CONFIG_MAX_PROCESSES=64
CONFIG_MAX_NESTED_PROGRAMS=4

# Memory Management
CONFIG_MAX_BANKS=256
CONFIG_BANK_SIZE=65536

# VFS Configuration
CONFIG_MAX_OPENED_DEVICES=16
CONFIG_MAX_PATH_LENGTH=256

# IPC Configuration
CONFIG_MAX_MAILBOXES=32
CONFIG_MAX_CHANNELS_PER_MAILBOX=16

# Driver Configuration
CONFIG_MAX_DRIVERS=32

# Feature Flags
CONFIG_ENABLE_LOGGING=1
CONFIG_ENABLE_ROMDISK=1
CONFIG_ENABLE_IPC=1
```

**COMMENTS:**
- Lines starting with `#` are comments
- Blank lines are ignored
- Key-value pairs: `KEY=VALUE`
- Boolean values: `1` = enabled, `0` = disabled

---

## 3. Configuration Categories

### 3.1 Process Management

**CONFIGURATION OPTIONS:**
```ini
# Maximum number of processes
CONFIG_MAX_PROCESSES=64

# Maximum nested program execution depth
CONFIG_MAX_NESTED_PROGRAMS=4

# Process stack size (bytes)
CONFIG_PROCESS_STACK_SIZE=4096

# Process heap size (bytes)
CONFIG_PROCESS_HEAP_SIZE=8192
```

**DEFAULTS:**
- `CONFIG_MAX_PROCESSES=64`
- `CONFIG_MAX_NESTED_PROGRAMS=4`
- `CONFIG_PROCESS_STACK_SIZE=4096`
- `CONFIG_PROCESS_HEAP_SIZE=8192`

### 3.2 Memory Management

**CONFIGURATION OPTIONS:**
```ini
# Maximum number of memory banks
CONFIG_MAX_BANKS=256

# Bank size (bytes, must be 65536 for 65C816)
CONFIG_BANK_SIZE=65536

# Enable MemoryGuard zero-on-alloc
CONFIG_MEMORYGUARD_ZERO_ALLOC=1

# Enable MemoryGuard zero-on-free
CONFIG_MEMORYGUARD_ZERO_FREE=1

# Enable bounds checking
CONFIG_MEMORYGUARD_BOUNDS_CHECK=1

# Enable permission checking
CONFIG_MEMORYGUARD_PERM_CHECK=1
```

**DEFAULTS:**
- `CONFIG_MAX_BANKS=256`
- `CONFIG_BANK_SIZE=65536` (fixed for 65C816)
- `CONFIG_MEMORYGUARD_ZERO_ALLOC=1`
- `CONFIG_MEMORYGUARD_ZERO_FREE=1`
- `CONFIG_MEMORYGUARD_BOUNDS_CHECK=1`
- `CONFIG_MEMORYGUARD_PERM_CHECK=1`

### 3.3 VFS Configuration

**CONFIGURATION OPTIONS:**
```ini
# Maximum opened devices per process
CONFIG_MAX_OPENED_DEVICES=16

# Maximum path length
CONFIG_MAX_PATH_LENGTH=256

# Maximum filename length
CONFIG_MAX_FILENAME_LENGTH=16

# Enable FAT32 filesystem
CONFIG_ENABLE_FAT32=1

# Enable Romdisk filesystem
CONFIG_ENABLE_ROMDISK=1

# Romdisk size (bytes)
CONFIG_ROMDISK_SIZE=65536
```

**DEFAULTS:**
- `CONFIG_MAX_OPENED_DEVICES=16`
- `CONFIG_MAX_PATH_LENGTH=256`
- `CONFIG_MAX_FILENAME_LENGTH=16`
- `CONFIG_ENABLE_FAT32=1`
- `CONFIG_ENABLE_ROMDISK=0` (optional)
- `CONFIG_ROMDISK_SIZE=65536`

### 3.4 IPC Configuration

**CONFIGURATION OPTIONS:**
```ini
# Maximum number of mailboxes
CONFIG_MAX_MAILBOXES=32

# Maximum channels per mailbox
CONFIG_MAX_CHANNELS_PER_MAILBOX=16

# Mailbox buffer space between channels (bytes)
CONFIG_MAILBOX_BUFFER_SPACE=256

# Enable IPC
CONFIG_ENABLE_IPC=1
```

**DEFAULTS:**
- `CONFIG_MAX_MAILBOXES=32`
- `CONFIG_MAX_CHANNELS_PER_MAILBOX=16`
- `CONFIG_MAILBOX_BUFFER_SPACE=256`
- `CONFIG_ENABLE_IPC=1`

### 3.5 Driver Configuration

**CONFIGURATION OPTIONS:**
```ini
# Maximum number of drivers
CONFIG_MAX_DRIVERS=32

# Enable keyboard driver
CONFIG_ENABLE_KEYBOARD=1

# Enable video driver
CONFIG_ENABLE_VIDEO=1

# Enable serial driver
CONFIG_ENABLE_SERIAL=1

# Enable printer driver
CONFIG_ENABLE_PRINTER=0
```

**DEFAULTS:**
- `CONFIG_MAX_DRIVERS=32`
- `CONFIG_ENABLE_KEYBOARD=1`
- `CONFIG_ENABLE_VIDEO=1`
- `CONFIG_ENABLE_SERIAL=1`
- `CONFIG_ENABLE_PRINTER=0`

### 3.6 Feature Flags

**CONFIGURATION OPTIONS:**
```ini
# Enable logging
CONFIG_ENABLE_LOGGING=1

# Enable debugging
CONFIG_ENABLE_DEBUG=0

# Enable profiling
CONFIG_ENABLE_PROFILING=0

# Enable statistics
CONFIG_ENABLE_STATS=0

# Enable cooperative multitasking
CONFIG_ENABLE_MULTITASKING=1

# Enable process isolation
CONFIG_ENABLE_ISOLATION=1
```

**DEFAULTS:**
- `CONFIG_ENABLE_LOGGING=1`
- `CONFIG_ENABLE_DEBUG=0`
- `CONFIG_ENABLE_PROFILING=0`
- `CONFIG_ENABLE_STATS=0`
- `CONFIG_ENABLE_MULTITASKING=1`
- `CONFIG_ENABLE_ISOLATION=1`

### 3.7 Target-Specific Configuration

**CONFIGURATION OPTIONS:**
```ini
# Target platform
CONFIG_TARGET_PLATFORM=65C816

# CPU clock speed (MHz)
CONFIG_CPU_CLOCK=10

# Enable MMU (hardware)
CONFIG_TARGET_HAS_MMU=0

# Enable MemoryGuard (software)
CONFIG_TARGET_HAS_MEMORYGUARD=1

# Kernel stack address
CONFIG_KERNEL_STACK_ADDR=$1000

# Kernel code address
CONFIG_KERNEL_CODE_ADDR=$0000
```

**DEFAULTS:**
- `CONFIG_TARGET_PLATFORM=65C816`
- `CONFIG_CPU_CLOCK=10`
- `CONFIG_TARGET_HAS_MMU=0` (no hardware MMU)
- `CONFIG_TARGET_HAS_MEMORYGUARD=1`
- `CONFIG_KERNEL_STACK_ADDR=$1000`
- `CONFIG_KERNEL_CODE_ADDR=$0000`

---

## 4. Configuration Processing

### 4.1 Configuration Parser

**REQUIREMENT:** Configuration **MUST** be parsed at build time.

**PARSING STEPS:**
1. Load default configuration
2. Load configuration file (if exists)
3. Override with CMake variables
4. Override with environment variables
5. Validate all values
6. Generate configuration header

**VALIDATION:**
- Check numeric ranges
- Check boolean values (0 or 1)
- Check required options
- Warn about invalid values

### 4.2 Generated Configuration Header

**REQUIREMENT:** Configuration **MUST** be available in SuperPascal code.

**GENERATED HEADER:**
```pascal
// Generated configuration header: pascalos_config.pas
// DO NOT EDIT - This file is auto-generated

unit PascalOSConfig;

interface

const
  // Process Management
  CONFIG_MAX_PROCESSES = 64;
  CONFIG_MAX_NESTED_PROGRAMS = 4;
  CONFIG_PROCESS_STACK_SIZE = 4096;
  CONFIG_PROCESS_HEAP_SIZE = 8192;
  
  // Memory Management
  CONFIG_MAX_BANKS = 256;
  CONFIG_BANK_SIZE = 65536;
  CONFIG_MEMORYGUARD_ZERO_ALLOC = True;
  CONFIG_MEMORYGUARD_ZERO_FREE = True;
  CONFIG_MEMORYGUARD_BOUNDS_CHECK = True;
  CONFIG_MEMORYGUARD_PERM_CHECK = True;
  
  // VFS Configuration
  CONFIG_MAX_OPENED_DEVICES = 16;
  CONFIG_MAX_PATH_LENGTH = 256;
  CONFIG_MAX_FILENAME_LENGTH = 16;
  CONFIG_ENABLE_FAT32 = True;
  CONFIG_ENABLE_ROMDISK = False;
  CONFIG_ROMDISK_SIZE = 65536;
  
  // IPC Configuration
  CONFIG_MAX_MAILBOXES = 32;
  CONFIG_MAX_CHANNELS_PER_MAILBOX = 16;
  CONFIG_MAILBOX_BUFFER_SPACE = 256;
  CONFIG_ENABLE_IPC = True;
  
  // Driver Configuration
  CONFIG_MAX_DRIVERS = 32;
  CONFIG_ENABLE_KEYBOARD = True;
  CONFIG_ENABLE_VIDEO = True;
  CONFIG_ENABLE_SERIAL = True;
  CONFIG_ENABLE_PRINTER = False;
  
  // Feature Flags
  CONFIG_ENABLE_LOGGING = True;
  CONFIG_ENABLE_DEBUG = False;
  CONFIG_ENABLE_PROFILING = False;
  CONFIG_ENABLE_STATS = False;
  CONFIG_ENABLE_MULTITASKING = True;
  CONFIG_ENABLE_ISOLATION = True;
  
  // Target-Specific
  CONFIG_TARGET_PLATFORM = '65C816';
  CONFIG_CPU_CLOCK = 10;
  CONFIG_TARGET_HAS_MMU = False;
  CONFIG_TARGET_HAS_MEMORYGUARD = True;
  CONFIG_KERNEL_STACK_ADDR = $1000;
  CONFIG_KERNEL_CODE_ADDR = $0000;

implementation

end.
```

---

## 5. CMake Integration

### 5.1 CMake Configuration

**REQUIREMENT:** Configuration **MUST** integrate with CMake.

**CMake VARIABLES:**
```cmake
# Process Management
set(CONFIG_MAX_PROCESSES 64 CACHE STRING "Maximum processes")
set(CONFIG_MAX_NESTED_PROGRAMS 4 CACHE STRING "Maximum nested programs")

# Memory Management
set(CONFIG_MAX_BANKS 256 CACHE STRING "Maximum banks")
set(CONFIG_BANK_SIZE 65536 CACHE STRING "Bank size")

# VFS Configuration
set(CONFIG_MAX_OPENED_DEVICES 16 CACHE STRING "Maximum opened devices")
set(CONFIG_MAX_PATH_LENGTH 256 CACHE STRING "Maximum path length")

# Feature Flags
option(CONFIG_ENABLE_LOGGING "Enable logging" ON)
option(CONFIG_ENABLE_DEBUG "Enable debugging" OFF)
option(CONFIG_ENABLE_IPC "Enable IPC" ON)
```

**USAGE:**
```bash
# Configure with CMake
cmake -DCONFIG_MAX_PROCESSES=128 -DCONFIG_ENABLE_DEBUG=ON ..

# Or edit CMakeCache.txt
```

### 5.2 Configuration Script

**REQUIREMENT:** Configuration script **MUST** process configuration.

**CONFIGURATION SCRIPT:**
```python
#!/usr/bin/env python3
# config_processor.py

import os
import sys
import configparser

def load_config():
    # Load defaults
    config = load_defaults()
    
    # Load config file
    if os.path.exists('pascalos.config'):
        config.read('pascalos.config')
    
    # Override with CMake variables
    for key in os.environ:
        if key.startswith('CONFIG_'):
            config[key] = os.environ[key]
    
    # Validate
    validate_config(config)
    
    # Generate header
    generate_header(config)
    
    return config
```

---

## 6. Configuration Usage

### 6.1 In SuperPascal Code

**REQUIREMENT:** Code **MUST** use configuration constants.

**USAGE:**
```pascal
uses PascalOSConfig;

var
  processes: array[0..CONFIG_MAX_PROCESSES-1] of Process;
  devices: array[0..CONFIG_MAX_OPENED_DEVICES-1] of DeviceEntry;
  
begin
  if CONFIG_ENABLE_LOGGING then
    Log('System starting');
    
  if CONFIG_ENABLE_IPC then
    InitializeIPC;
end;
```

### 6.2 Conditional Compilation

**REQUIREMENT:** Features **MUST** be conditionally compiled.

**CONDITIONAL COMPILATION:**
```pascal
{$IFDEF CONFIG_ENABLE_LOGGING}
procedure Log(message: string);
begin
  // Logging code
end;
{$ENDIF}

{$IFDEF CONFIG_ENABLE_IPC}
procedure InitializeIPC;
begin
  // IPC initialization
end;
{$ENDIF}
```

---

## 7. Configuration Validation

### 7.1 Value Validation

**REQUIREMENT:** Configuration values **MUST** be validated.

**VALIDATION RULES:**
- Numeric values: Check ranges
- Boolean values: Must be 0 or 1
- String values: Check format
- Dependencies: Check feature dependencies

**VALIDATION EXAMPLES:**
```python
def validate_config(config):
    # Check numeric ranges
    if config['CONFIG_MAX_PROCESSES'] < 1 or config['CONFIG_MAX_PROCESSES'] > 255:
        raise ValueError('CONFIG_MAX_PROCESSES must be 1-255')
    
    # Check boolean values
    if config['CONFIG_ENABLE_LOGGING'] not in [0, 1]:
        raise ValueError('CONFIG_ENABLE_LOGGING must be 0 or 1')
    
    # Check dependencies
    if config['CONFIG_ENABLE_IPC'] == 1 and config['CONFIG_MAX_MAILBOXES'] == 0:
        raise ValueError('IPC requires CONFIG_MAX_MAILBOXES > 0')
```

### 7.2 Dependency Checking

**REQUIREMENT:** Feature dependencies **MUST** be checked.

**DEPENDENCIES:**
- IPC requires multitasking
- VFS requires drivers
- Romdisk requires storage
- Logging requires output device

---

## 8. Configuration Examples

### 8.1 Minimal Configuration

**MINIMAL BUILD:**
```ini
# Minimal PascalOS configuration
CONFIG_MAX_PROCESSES=8
CONFIG_MAX_OPENED_DEVICES=4
CONFIG_ENABLE_LOGGING=0
CONFIG_ENABLE_IPC=0
CONFIG_ENABLE_ROMDISK=0
```

### 8.2 Full Configuration

**FULL BUILD:**
```ini
# Full PascalOS configuration
CONFIG_MAX_PROCESSES=64
CONFIG_MAX_OPENED_DEVICES=16
CONFIG_ENABLE_LOGGING=1
CONFIG_ENABLE_DEBUG=1
CONFIG_ENABLE_IPC=1
CONFIG_ENABLE_ROMDISK=1
```

### 8.3 Debug Configuration

**DEBUG BUILD:**
```ini
# Debug PascalOS configuration
CONFIG_MAX_PROCESSES=32
CONFIG_ENABLE_LOGGING=1
CONFIG_ENABLE_DEBUG=1
CONFIG_ENABLE_PROFILING=1
CONFIG_ENABLE_STATS=1
```

---

## 9. Build Integration

### 9.1 CMake Build Process

**REQUIREMENT:** Configuration **MUST** be processed during build.

**BUILD STEPS:**
1. CMake configuration
2. Load configuration file
3. Process configuration
4. Generate configuration header
5. Compile kernel with configuration

**CMakeLists.txt:**
```cmake
# Process configuration
add_custom_command(
  OUTPUT ${CMAKE_BINARY_DIR}/pascalos_config.pas
  COMMAND python3 ${CMAKE_SOURCE_DIR}/tools/process_config.py
    ${CMAKE_SOURCE_DIR}/pascalos.config
    ${CMAKE_BINARY_DIR}/pascalos_config.pas
  DEPENDS ${CMAKE_SOURCE_DIR}/pascalos.config
)

# Compile kernel
add_library(pascalos_kernel STATIC
  kernel.pas
  ${CMAKE_BINARY_DIR}/pascalos_config.pas
  ...
)
```

### 9.2 Configuration Updates

**REQUIREMENT:** Configuration changes **MUST** trigger rebuild.

**DEPENDENCIES:**
- Configuration file changes trigger header regeneration
- Header regeneration triggers kernel recompilation
- CMake variables trigger configuration reprocessing

---

## 10. Compliance

### 10.1 Mandatory Requirements

**MUST:**
- ✅ Support configuration file format
- ✅ Support CMake variable overrides
- ✅ Generate SuperPascal configuration header
- ✅ Validate configuration values
- ✅ Check feature dependencies
- ✅ Integrate with build system

### 10.2 Optional Requirements

**MAY:**
- Support interactive configuration (menuconfig)
- Support configuration presets
- Support configuration templates
- Support runtime configuration (limited)

---

## 11. References

- **Zeal-8-bit-OS menuconfig:** Design inspiration
- **CMake Documentation:** Build system integration
- **Kconfig (Linux):** Configuration system reference

---

**End of Specification**
