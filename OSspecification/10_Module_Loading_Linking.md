# PascalOS Specification: Module Loading and Linking

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the detailed module loading and linking system for PascalOS. This extends the module format specification (17_Kernel_Userland_SD.md) with complete algorithms for loading, relocating, and linking relocatable modules.

**Implementation Language:** All module loading and linking code **MUST** be implemented in **SuperPascal**. Module loading algorithms, relocation processing, symbol resolution, and dependency resolution **MUST** all be in SuperPascal. No assembly code is required for module loading.

**Key Concepts:**
- **Module Loading:** Load module from storage into memory
- **Relocation:** Adjust addresses for module's memory location
- **Symbol Resolution:** Resolve imported symbols
- **Dependency Resolution:** Handle module dependencies
- **Module Caching:** Cache modules in RAM for performance
- **Error Handling:** Handle loading errors gracefully

**Design Inspiration:** Based on OS-9 module system and modern dynamic linking.

---

## 2. Module Loading Algorithm

### 2.1 Loading Process Overview

**REQUIREMENT:** Module loading **MUST** follow standard process.

**LOADING STEPS:**
1. **Locate Module:** Find module file on filesystem
2. **Validate Header:** Check magic number and version
3. **Allocate Memory:** Allocate banks for module
4. **Load Module:** Read module from storage
5. **Relocate:** Adjust addresses for memory location
6. **Resolve Symbols:** Resolve imported symbols
7. **Initialize:** Call module initialization (if any)
8. **Register:** Add module to module directory

### 2.2 Module Location

**FUNCTION:** `ModuleLocate`

**DESCRIPTION:** Locate module file.

**SIGNATURE:**
```pascal
function ModuleLocate(
  name: PChar;
  var path: PChar
): Boolean;
```

**SEARCH ORDER:**
1. Current directory
2. System module directory (`A:/System/Modules/`)
3. User module directory (`B:/Modules/`)
4. Module cache (if enabled)

**RETURNS:**
- True if module found
- False if module not found

### 2.3 Memory Allocation

**REQUIREMENT:** Module loading **MUST** allocate memory banks.

**ALLOCATION PROCESS:**
1. Calculate required banks: `banks = (codeSize + dataSize + stackSize + heapSize + 65535) div 65536`
2. Allocate banks via `BankAlloc`
3. Map banks to module's address space
4. Zero allocated memory (for security)

**ALLOCATION STRUCTURE:**
```pascal
type
  ModuleMemory = record
    CodeBank: Byte;        // First bank for code
    CodeBanks: Byte;       // Number of code banks
    DataBank: Byte;         // First bank for data
    DataBanks: Byte;       // Number of data banks
    StackBank: Byte;        // Stack bank
    HeapBank: Byte;         // Heap bank
  end;
```

---

## 3. Module Relocation

### 3.1 Relocation Table

**REQUIREMENT:** Modules **MUST** include relocation table.

**RELOCATION ENTRY:**
```pascal
type
  RelocType = (
    RELOC_ABSOLUTE_16,    // 16-bit absolute address
    RELOC_ABSOLUTE_24,    // 24-bit absolute address
    RELOC_RELATIVE_16,    // 16-bit relative address
    RELOC_PC_RELATIVE     // PC-relative address
  );
  
  RelocEntry = record
    Offset: DWord;        // Offset in module
    Type: RelocType;      // Relocation type
    SymbolIndex: Word;    // Symbol index (if external reference)
  end;
```

### 3.2 Relocation Algorithm

**REQUIREMENT:** Relocation **MUST** adjust all addresses.

**RELOCATION PROCESS:**
1. Read relocation table from module
2. For each relocation entry:
   - Read value at offset
   - Calculate new address (base + offset)
   - Write new address back
3. Handle different relocation types
4. Resolve external symbols (if any)

**IMPLEMENTATION:**
```pascal
procedure RelocateModule(
  module: OSPointer[Byte];
  baseAddress: DWord;
  relocTable: OSPointer[RelocEntry];
  relocCount: Word
);
var
  i: Word;
  entry: RelocEntry;
  oldValue: DWord;
  newValue: DWord;
begin
  for i := 0 to relocCount - 1 do
  begin
    // Read relocation entry
    entry := relocTable[i];
    
    // Read old value at offset
    oldValue := ReadDWord(module, entry.Offset);
    
    // Calculate new value
    case entry.Type of
      RELOC_ABSOLUTE_16:
        newValue := baseAddress + (oldValue and $FFFF);
      RELOC_ABSOLUTE_24:
        newValue := baseAddress + (oldValue and $FFFFFF);
      RELOC_RELATIVE_16:
        newValue := oldValue;  // Relative addresses don't change
      RELOC_PC_RELATIVE:
        newValue := oldValue;  // PC-relative don't change
    end;
    
    // Write new value
    WriteDWord(module, entry.Offset, newValue);
  end;
end;
```

---

## 4. Symbol Resolution

### 4.1 Symbol Table

**REQUIREMENT:** Modules **MUST** include symbol tables.

**SYMBOL ENTRY:**
```pascal
type
  SymbolType = (SYM_FUNCTION, SYM_VARIABLE, SYM_CONSTANT);
  
  SymbolEntry = record
    Name: string[32];     // Symbol name
    Type: SymbolType;     // Symbol type
    Offset: DWord;        // Offset in module
    Exported: Boolean;     // Is symbol exported?
  end;
```

### 4.2 Import Resolution

**REQUIREMENT:** Imported symbols **MUST** be resolved.

**RESOLUTION PROCESS:**
1. Read import table from module
2. For each imported symbol:
   - Search module directory for symbol
   - Find exporting module
   - Get symbol address
   - Update relocation entry with symbol address
3. Handle unresolved symbols (error)

**RESOLUTION FUNCTION:**
```pascal
function ResolveSymbol(
  symbolName: PChar;
  var address: DWord
): Boolean;
var
  module: ^ModuleEntry;
  symbol: ^SymbolEntry;
begin
  // Search module directory
  module := ModuleDirectory;
  while module <> nil do
  begin
    // Search export table
    symbol := FindSymbolInModule(module, symbolName);
    if symbol <> nil then
    begin
      address := module.BaseAddress + symbol.Offset;
      Result := True;
      Exit;
    end;
    module := module.Next;
  end;
  
  // Symbol not found
  Result := False;
end;
```

### 4.3 Export Registration

**REQUIREMENT:** Exported symbols **MUST** be registered.

**REGISTRATION PROCESS:**
1. Read export table from module
2. For each exported symbol:
   - Add to module's export list
   - Add to global symbol directory
   - Make available for import resolution

---

## 5. Dependency Resolution

### 5.1 Dependency Table

**REQUIREMENT:** Modules **MUST** declare dependencies.

**DEPENDENCY ENTRY:**
```pascal
type
  DependencyEntry = record
    ModuleName: string[16];  // Required module name
    Version: Word;            // Required version (minimum)
  end;
```

### 5.2 Dependency Resolution

**REQUIREMENT:** Dependencies **MUST** be resolved before loading.

**RESOLUTION PROCESS:**
1. Read dependency table from module
2. For each dependency:
   - Check if module is loaded
   - If not loaded, load dependency (recursive)
   - Verify version compatibility
3. Handle missing dependencies (error)
4. Handle version mismatches (error or warning)

**RESOLUTION FUNCTION:**
```pascal
function ResolveDependencies(
  module: ^ModuleHeader;
  var loadedModules: array of ^ModuleEntry
): Boolean;
var
  i: Word;
  dep: DependencyEntry;
  depModule: ^ModuleEntry;
begin
  for i := 0 to module.DependencyCount - 1 do
  begin
    dep := module.Dependencies[i];
    
    // Check if already loaded
    depModule := FindLoadedModule(dep.ModuleName);
    if depModule = nil then
    begin
      // Load dependency (recursive)
      if not LoadModule(dep.ModuleName, depModule) then
      begin
        Result := False;
        Exit;
      end;
    end;
    
    // Verify version
    if depModule.Version < dep.Version then
    begin
      LogError('MODULE', 'Version mismatch: ' + dep.ModuleName);
      Result := False;
      Exit;
    end;
    
    loadedModules[i] := depModule;
  end;
  
  Result := True;
end;
```

---

## 6. Module Caching

### 6.1 Cache Strategy

**REQUIREMENT:** Modules **MAY** be cached in RAM.

**CACHING BENEFITS:**
- Faster loading (no disk access)
- Reduced SD card wear
- Better performance

**CACHING STRATEGY:**
- **Cache Location:** Reserved banks in kernel space
- **Cache Size:** Configurable (default: 4-8 banks)
- **Cache Replacement:** LRU (Least Recently Used)
- **Cache Persistence:** Cache cleared on reboot

### 6.2 Cache Management

**CACHE STRUCTURE:**
```pascal
type
  CachedModule = record
    Name: string[16];
    ModuleData: OSPointer[Byte];
    Size: DWord;
    LastUsed: DWord;  // Timestamp
    AccessCount: Word;
  end;
  
var
  ModuleCache: array[0..MAX_CACHED_MODULES-1] of CachedModule;
  ModuleCacheCount: Byte;
```

**CACHE OPERATIONS:**
- **Add:** Add module to cache
- **Lookup:** Find module in cache
- **Evict:** Remove least recently used module
- **Clear:** Clear entire cache

---

## 7. Module Initialization

### 7.1 Initialization Function

**REQUIREMENT:** Modules **MAY** have initialization function.

**INITIALIZATION:**
- Called after module is loaded and linked
- Called before module is used
- Can fail (return error code)
- Must be idempotent (safe to call multiple times)

**INITIALIZATION FUNCTION:**
```pascal
type
  ModuleInitFunc = function: Boolean;
  
  ModuleHeader = record
    // ... other fields ...
    InitFunc: DWord;  // Offset to initialization function (0 if none)
  end;
```

### 7.2 Initialization Process

**INITIALIZATION STEPS:**
1. Check if module has init function (InitFunc <> 0)
2. Calculate init function address (base + InitFunc)
3. Call init function
4. Check return value
5. If failed, unload module and return error

---

## 8. Module Directory

### 8.1 Directory Structure

**REQUIREMENT:** Kernel **MUST** maintain module directory.

**MODULE DIRECTORY:**
```pascal
type
  ModuleEntry = record
    Name: string[16];
    Type: ModuleType;
    Version: Word;
    BaseAddress: DWord;
    CodeSize: DWord;
    DataSize: DWord;
    EntryPoint: DWord;
    ExportTable: OSPointer[SymbolEntry];
    ExportCount: Word;
    Next: ^ModuleEntry;
  end;
  
var
  ModuleDirectory: ^ModuleEntry;  // Linked list of loaded modules
```

### 8.2 Directory Operations

**OPERATIONS:**
- **Add:** Add module to directory
- **Lookup:** Find module by name
- **Remove:** Remove module from directory
- **List:** List all loaded modules

---

## 9. Error Handling

### 9.1 Loading Errors

**REQUIREMENT:** Module loading **MUST** handle errors gracefully.

**ERROR TYPES:**
- **File Not Found:** Module file doesn't exist
- **Invalid Format:** Module header invalid
- **Version Mismatch:** Module version incompatible
- **Out of Memory:** Not enough banks available
- **Symbol Unresolved:** Imported symbol not found
- **Dependency Missing:** Required module not found
- **Init Failed:** Module initialization failed

**ERROR HANDLING:**
- Return error code
- Log error message
- Clean up allocated resources
- Don't crash system

### 9.2 Error Recovery

**REQUIREMENT:** System **MUST** recover from loading errors.

**RECOVERY PROCESS:**
1. Free allocated banks
2. Remove from module directory (if added)
3. Clear cache entry (if cached)
4. Return error to caller
5. Continue system operation

---

## 10. Performance Considerations

### 10.1 Loading Performance

**OPTIMIZATION:**
- **Caching:** Cache frequently used modules
- **Lazy Loading:** Load modules on demand
- **Batch Loading:** Load multiple modules together
- **Parallel Loading:** Load independent modules in parallel (if supported)

### 10.2 Linking Performance

**OPTIMIZATION:**
- **Symbol Table:** Use hash table for fast lookup
- **Dependency Caching:** Cache resolved dependencies
- **Incremental Linking:** Link only changed modules

---

## 11. Compliance

### 11.1 Mandatory Requirements

**MUST:**
- ✅ Load modules from filesystem
- ✅ Validate module headers
- ✅ Allocate memory for modules
- ✅ Relocate module addresses
- ✅ Resolve imported symbols
- ✅ Handle dependencies
- ✅ Initialize modules
- ✅ Register modules in directory
- ✅ Handle errors gracefully

### 11.2 Optional Requirements

**MAY:**
- Support module caching
- Support lazy loading
- Support module unloading
- Support hot reloading
- Support version checking
- Support symbol versioning

---

## 12. Examples

### 12.1 Loading a Module

```pascal
var
  module: ^ModuleEntry;
  
begin
  // Load module
  if LoadModule('VIDEO.MOD', module) then
  begin
    WriteLn('Module loaded: ', module.Name);
    WriteLn('Base address: $', IntToHex(module.BaseAddress, 6));
  end
  else
  begin
    WriteLn('Failed to load module');
  end;
end;
```

### 12.2 Resolving Dependencies

```pascal
// Module A depends on Module B
// Loading Module A will automatically load Module B
LoadModule('MODULEA.MOD', moduleA);
// Module B is now also loaded
```

### 12.3 Using Exported Symbols

```pascal
var
  videoInit: procedure;
  address: DWord;
  
begin
  // Resolve exported symbol
  if ResolveSymbol('VideoInit', address) then
  begin
    videoInit := address;
    videoInit;  // Call function
  end;
end;
```

---

## 13. References

- **PascalOS Kernel and Userland on SD:** Module format specification
- **PascalOS MemoryGuard:** Memory allocation
- **PascalOS VFS:** File access
- **OS-9 Module System:** Design inspiration

---

**End of Specification**
