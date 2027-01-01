# PascalOS Specification: Pointer Specifications

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification  
**References:** SuperPascal Language Specification, Capability-Based Memory Model

---

## 1. Overview

This specification defines the pointer model for PascalOS, based on the SuperPascal language specification. PascalOS implements a **two-tier pointer system** that distinguishes between bare metal (raw pointers) and user mode (capability pointers) execution environments.

**Implementation Language:** Pointer specifications define **SuperPascal language features** and **SuperPascal runtime requirements**. OSPointer operations (`OS_MemRead`, `OS_MemWrite`, bounds checking, capability validation) are **HIGHEST PRIORITY** candidates for assembly optimization because they are called on **every memory access** in user mode (potentially millions of times per second). Initial implementation **SHOULD** be in SuperPascal, but **MUST** be optimized to assembly if performance targets are not met. See 24_Performance_Optimization.md for performance requirements. BankAlloc/BankFree API **MAY** be in SuperPascal (less frequently called). Compiler enforcement **MUST** be part of the SuperPascal compiler.

**Key Concepts:**
- **Raw Pointers (`^T`)**: Direct memory addresses, available only in bare metal mode
- **OSPointer[T]**: Capability-based safe pointers, required in user mode
- **Mode Enforcement**: Compile-time and runtime enforcement of pointer restrictions
- **Memory Safety**: Software-enforced memory protection without hardware MMU

---

## 2. Execution Modes

### 2.1 Bare Metal Mode

**REQUIREMENT:** Code compiled with `{$EXECMODE BAREMETAL}` **MUST** be allowed to use raw pointers.

**ALLOWED OPERATIONS:**
- ✅ Raw pointer declaration (`var p: ^T`)
- ✅ Pointer dereference (`p^`)
- ✅ Address-of operator (`@variable`)
- ✅ Pointer arithmetic (`p + n`, `p - n`)
- ✅ `Ptr(addr)` function to create pointers from addresses
- ✅ Type casting between pointers and integers
- ❌ OSPointer[T] (OS feature, not available in bare metal)

**USE CASES:**
- Operating system kernel
- Device drivers
- Bootloaders
- Bare metal applications (no OS)

**EXAMPLE:**
```pascal
{$EXECMODE BAREMETAL}

var p: ^Integer;
var addr: LongInt;

p := Ptr($00FF1234);  // Create pointer from address
p := p + 5;           // Pointer arithmetic
p^ := 42;             // Direct dereference
```

### 2.2 User Mode

**REQUIREMENT:** Code compiled with `{$EXECMODE USER}` **MUST NOT** be allowed to use raw pointers.

**FORBIDDEN OPERATIONS:**
- ❌ Raw pointer declaration (`var p: ^T`)
- ❌ Pointer arithmetic (`p + n`)
- ❌ Address-of operator (`@variable`) - except internally for OSPointer implementation
- ❌ `Ptr(addr)` function
- ❌ Type casting to/from raw pointers

**REQUIRED OPERATIONS:**
- ✅ OSPointer[T] for all dynamic memory
- ✅ Array indexing `p[i]` (checked access)
- ✅ Runtime bounds checking
- ✅ Permission checking

**USE CASES:**
- Application programs
- User utilities
- Games
- Any code running under PascalOS

---

## 3. OSPointer Type System

### 3.1 OSPointer Definition

**REQUIREMENT:** OSPointer[T] **MUST** be an opaque type that cannot be directly inspected or modified by user code.

**INTERNAL STRUCTURE (Implementation Detail):**
```pascal
type
  OSPointerInternal = record
    BankID: Byte;      // 8-bit bank identifier
    Base: Word;         // 16-bit offset within bank
    Length: Word;       // 16-bit size (bytes or elements)
    Rights: Byte;       // 8-bit permission mask
    Tag: Word;          // 16-bit validation token
  end;  // Total: 8 bytes
```

**USER-VISIBLE INTERFACE:**
- OSPointer[T] is opaque to user code
- User code **MUST NOT** access internal fields
- User code **MUST** use only defined operations (indexing, OS calls)

### 3.2 OSPointer Construction

**REQUIREMENT:** OSPointers **MUST** be created only through OS system calls.

**ALLOWED CONSTRUCTION:**
- `BankAlloc(size)` → Returns `OSPointer[Byte]`
- `OS_MemGrant(...)` → OS grants memory capability
- `OS_MemMap(...)` → OS maps memory region

**FORBIDDEN CONSTRUCTION:**
- ❌ Cannot cast from raw pointer
- ❌ Cannot cast from integer
- ❌ Cannot use `@` operator to create OSPointer
- ❌ Cannot manually construct OSPointer structure

**EXAMPLE:**
```pascal
{$EXECMODE USER}

var buf: OSPointer[Byte];
var intBuf: OSPointer[Integer];

buf := BankAlloc(1024);  // ✅ Allowed - OS call
intBuf := BankAlloc(100 * SizeOf(Integer));  // ✅ Allowed
// p := Ptr($1234);      // ❌ Compile error
```

### 3.3 OSPointer Access

**REQUIREMENT:** OSPointer access **MUST** use array indexing syntax `p[i]`.

**SYNTAX:**
```pascal
value := p[i];        // Read access
p[i] := value;        // Write access
```

**SEMANTICS:**
1. Compiler generates bounds check: `if i >= p.Length then RuntimeError`
2. Compiler generates OS call: `OS_MemRead(p, i)` or `OS_MemWrite(p, i, value)`
3. OS validates capability (bank, bounds, permissions)
4. OS performs actual memory access
5. Returns value or raises error

**FORBIDDEN ACCESS:**
- ❌ Direct dereference `p^` (not supported)
- ❌ Pointer arithmetic `p + i` (not supported)
- ❌ Out-of-bounds access (runtime error)

**EXAMPLE:**
```pascal
{$EXECMODE USER}

var buf: OSPointer[Byte];
var value: Byte;

buf := BankAlloc(1024);
value := buf[5];      // ✅ Allowed - checked access
buf[5] := 42;        // ✅ Allowed - checked access
// buf[2000] := 1;    // ❌ Runtime error - out of bounds
```

### 3.4 OSPointer Type Safety

**REQUIREMENT:** OSPointer types **MUST** be type-safe and non-interchangeable.

**RULES:**
- `OSPointer[Byte]` ≠ `OSPointer[Integer]` (different types)
- Cannot cast between OSPointer types
- Cannot cast OSPointer to raw pointer
- Cannot cast raw pointer to OSPointer

**TYPE PARAMETER:**
- `T` specifies the element type
- Indexing `p[i]` returns value of type `T`
- Length is measured in bytes, but indexing is in elements of type `T`

---

## 4. Memory Management API

### 4.1 Bank Allocation

**REQUIREMENT:** `BankAlloc(size)` **MUST** allocate memory in whole-bank units (64KB).

**SYNTAX:**
```pascal
function BankAlloc(size: Cardinal): OSPointer[Byte];
```

**SEMANTICS:**
1. Request size rounded up to nearest 64KB bank
2. OS finds free bank from free bank list (O(1))
3. OS zeros allocated memory
4. OS creates capability (BankID, Base, Length, Rights, Tag)
5. OS marks bank as allocated in bank table
6. Returns OSPointer[Byte] or `nil` if allocation fails

**ERROR CONDITIONS:**
- No free banks available → Returns `nil`
- Invalid size (0 or too large) → Returns `nil`

**EXAMPLE:**
```pascal
var buf: OSPointer[Byte];

buf := BankAlloc(1024);  // Allocates 1 bank (64KB)
if buf = nil then
  WriteLn('Allocation failed');
```

### 4.2 Bank Deallocation

**REQUIREMENT:** `BankFree(ptr)` **MUST** deallocate memory and zero it.

**SYNTAX:**
```pascal
function BankFree(ptr: OSPointer[Byte]): Boolean;
```

**SEMANTICS:**
1. OS validates capability ownership
2. OS zeros memory in bank
3. OS invalidates capability (marks tag invalid)
4. OS marks bank as free in bank table
5. OS adds bank to free bank list
6. Returns `true` on success, `false` on error

**ERROR CONDITIONS:**
- Invalid capability → Returns `false`
- Not owned by current process → Returns `false`
- Already freed → Returns `false`

**EXAMPLE:**
```pascal
var buf: OSPointer[Byte];

buf := BankAlloc(1024);
// ... use buf ...
if not BankFree(buf) then
  WriteLn('Free failed');
```

### 4.3 Memory Access Operations

**REQUIREMENT:** Memory access **MUST** be mediated through OS system calls.

**OPERATIONS:**
- `OS_MemRead(ptr, index)` → Read value
- `OS_MemWrite(ptr, index, value)` → Write value
- `OS_MemCopy(src, dst, count)` → Copy memory
- `OS_MemSet(ptr, value, count)` → Set memory

**VALIDATION:**
- Bounds checking (index within Length)
- Permission checking (READ/WRITE rights)
- Capability validation (valid tag, owned by process)

---

## 5. Compiler Enforcement

### 5.1 Compile-Time Checks

**REQUIREMENT:** Compiler **MUST** enforce mode restrictions at compile time.

**CHECKS:**
- Raw pointer declaration in USER mode → Compile error
- Pointer arithmetic in USER mode → Compile error
- Address-of operator in USER mode → Compile error (except internal)
- `Ptr()` function in USER mode → Compile error
- OSPointer in BAREMETAL mode → Compile error (OS feature)

**ERROR MESSAGES:**
- Clear indication of mode violation
- Suggestion to use correct mode or OSPointer

### 5.2 Runtime Checks

**REQUIREMENT:** Runtime **MUST** perform bounds and permission checks on every OSPointer access.

**CHECKS:**
- Bounds: `index >= 0 && index < Length`
- Permissions: Capability has required rights (READ/WRITE)
- Validity: Capability tag is valid and owned by process

**ERROR HANDLING:**
- Out of bounds → Runtime error with index and length
- Permission denied → Runtime error with required rights
- Invalid capability → Runtime error with capability info

---

## 6. Implementation Requirements

### 6.1 Capability Representation

**REQUIREMENT:** OSPointer **MUST** use direct capability structure (8 bytes).

**STRUCTURE:**
```pascal
type
  OSPointerInternal = record
    BankID: Byte;      // 8-bit bank identifier
    Base: Word;         // 16-bit offset within bank
    Length: Word;       // 16-bit size (bytes)
    Rights: Byte;       // 8-bit permission mask
    Tag: Word;          // 16-bit validation token
  end;
```

**RATIONALE:**
- Fast access (no table lookup)
- Self-contained (all info in pointer)
- Good for 65C816 (fits in registers)

### 6.2 Bounds Checking Strategy

**REQUIREMENT:** Bounds checking **MUST** be performed by compiler (compile-time) and OS (runtime).

**APPROACH:**
1. Compiler generates bounds check: `if i >= p.Length then RuntimeError`
2. Compiler generates OS call: `OS_MemReadFast(p, i)`
3. OS validates capability (cached validation)
4. OS performs memory access

**PERFORMANCE:**
- Compiler can optimize away known bounds
- OS uses validation caching (epoch-based)
- Minimal overhead for common cases
- **CRITICAL:** OSPointer operations are called on **every memory access** in user mode
- **Performance Target (14 MHz):** < 1 microsecond fast path (< 14 cycles), < 2 microseconds typical path (< 28 cycles)
- **Assembly Optimization:** OSPointer operations are **MANDATORY** for assembly optimization (see 24_Performance_Optimization.md)
- **Performance Impact:** 
  - SuperPascal: 20-40 cycles (1.4-2.9 microseconds) - **2-3x too slow**
  - Assembly: 10-27 cycles (0.7-1.9 microseconds) - **required for acceptable performance**
  - Without assembly: 20-100%+ CPU time consumed by OSPointer overhead in memory-intensive programs
- **Implementation Strategy:** Start in SuperPascal for correctness, measure immediately, optimize to assembly **early** (assembly optimization is mandatory, not optional)

### 6.3 Memory Zeroing

**REQUIREMENT:** Memory **MUST** be zeroed on both allocation and deallocation.

**ALLOCATION:**
- Zero memory before returning OSPointer
- Prevents reading uninitialized data

**DEALLOCATION:**
- Zero memory before freeing bank
- Prevents information leakage
- Prevents use-after-free data access

**IMPLEMENTATION:**
- Block zeroing (256-byte blocks)
- Use 16-bit stores for speed
- Can use DMA if available

---

## 7. Error Conditions

### 7.1 Compile-Time Errors

**REQUIREMENT:** Compiler **MUST** reject invalid pointer operations.

**ERRORS:**
- Raw pointer in USER mode
- Pointer arithmetic in USER mode
- Address-of in USER mode
- OSPointer in BAREMETAL mode

### 7.2 Runtime Errors

**REQUIREMENT:** Runtime **MUST** raise errors for invalid operations.

**ERRORS:**
- Out of bounds access
- Permission denied
- Invalid capability
- Use after free

**ERROR REPORTING:**
- Clear error messages
- Include relevant context (index, length, capability info)
- Line number information (if available)

---

## 8. Compliance

### 8.1 Mandatory Requirements

The following requirements are **MANDATORY**:

1. Two-tier pointer model (raw vs OSPointer)
2. Mode-based enforcement (compile-time and runtime)
3. OSPointer opaque to user code
4. OSPointer construction only via OS calls
5. Array indexing syntax for OSPointer access
6. Bounds checking on every access
7. Permission checking on every access
8. Memory zeroing on alloc/free
9. Compile-time mode restrictions
10. Runtime validation of capabilities

### 8.2 Recommended Practices

The following practices are **RECOMMENDED**:

1. Validation caching (epoch-based)
2. Compiler optimization of known bounds
3. Block zeroing for performance
4. Clear error messages with context

---

## 9. References

- SuperPascal Language Specification: `17_CapabilityBasedMemory.md`
- SuperPascal Language Specification: `03_TypeSystem.md` (Section 4.5)
- SuperPascal Language Specification: `04_Semantics.md` (Section 10.5)
- PascalOS MemoryGuard Specification
- OSPointer Implementation Discussion

---

## 10. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | December 2024 | Initial specification |

---

**End of Specification**
