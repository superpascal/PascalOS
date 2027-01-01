# PascalOS MemoryGuard: Memory Isolation and Safety for a 65C816 Educational Computer

**Table of Contents**  
1\. **Introduction** - _System overview, motivation, and design goals_  
2\. **SuperPascal Pointer Model Specification** - _Language rules for raw pointers vs. OS-managed pointers_  
\- 2.1. Raw Pointers (^T) in Bare Metal Mode  
\- 2.2. OSPointer&lt;T&gt;: Capability Pointers in User Mode  
\- 2.3. Allowed vs. Disallowed Operations by Mode  
\- 2.4. Compile-Time Enforcement Rules  
\- 2.5. Runtime Enforcement Expectations  
3\. **PascalOS Memory API Specification** - _System calls and semantics for memory management_  
\- 3.1. Process Lifecycle (Spawn, Terminate, Yield)  
\- 3.2. Bank/Page Management (Alloc, Free, Grant, Revoke)  
\- 3.3. Memory Capability Handles (OSPointer structure and rights)  
\- 3.4. Safe Memory Operations (Read/Write, Copy, Set, etc.)  
\- 3.5. Error Handling and Violation Responses  
\- 3.6. System Call Invocation (Software interrupts / call conventions)  
4\. **Compiler Lowering and Code Generation for OSPointer** - _How the compiler transforms high-level pointer operations_  
\- 4.1. Safe Memory Access Transformation (p\[i\] reads/writes)  
\- 4.2. Preventing Raw Pointer Leakage  
\- 4.3. Trusted vs. User Unit Compilation Modes  
\- 4.4. Using Bank Registers and Memory Windows  
\- 4.5. Pseudocode for OSPointer Access Lowering  
5\. **Example SuperPascal Code (Bare Metal vs. PascalOS)** - _Side-by-side usage examples_  
\- 5.1. Bare Metal Example - Direct Hardware Access with Raw Pointers  
\- 5.2. PascalOS Example - Safe Memory Access with OSPointer  
\- 5.3. Bank Allocation and Safe Buffer Usage Example  
\- 5.4. Out-of-Bounds Access Violation Example  
6\. **Threat Model and Guarantees** - _Assumptions, protections, and security analysis_  
\- 6.1. What MemoryGuard Protects Against  
\- 6.2. What It Does Not Protect (Out-of-Scope Threats)  
\- 6.3. Environmental Assumptions (Educational Use)  
\- 6.4. Safety Guarantees and Invariants  
\- 6.5. Design Rationale and Alternatives Considered  
7\. **Glossary** - _Definitions of key terms (bank, page, capability, etc.)_

## 1\. Introduction

**System Overview:** _PascalOS MemoryGuard_ is a memory isolation and safety model designed for a **retro-modern educational computer** based on the WDC 65C816 8/16-bit CPU. The 65C816 processor extends the 6502 architecture to a 24-bit address bus, allowing up to 16 MB of addressable RAM divided into 256 banks of 64 KB each[\[1\]](https://en.wikipedia.org/wiki/WDC_65C816#:~:text=The%2065%20in%20the%20part%27s,for%20improved%20system%20hardware%20management). The system lacks a modern Memory Management Unit (MMU) - there is **no hardware-enforced memory protection** or virtual memory. Instead, memory is bank-switched and addressed via a combination of a bank number and a 16-bit offset. In this environment, PascalOS (an educational operating system) and the _SuperPascal_ language/toolchain work together to provide _memory protection-like safety_ within the constraints of 1980s-era hardware.

**Motivation:** The goal of MemoryGuard is to prevent **accidental memory corruption** in student programs while keeping the system **deterministic**, **transparent for teaching**, and maintainable over a long term (10-20 years). We cannot achieve the same level of isolation as a modern OS with an MMU - there is no privilege level or true hardware-enforced memory access control. However, by leveraging language restrictions, compiler instrumentation, and OS-managed memory **capabilities**, MemoryGuard offers _best-effort protection_ to catch out-of-bounds accesses, use-after-free, and other common bugs. This is crucial in an educational setting to avoid one student program crashing the whole system or corrupting others. We explicitly do **not** attempt to match full POSIX/Unix semantics or security; instead, we focus on a simpler model suitable for single-board educational computers and game consoles of the 8/16-bit era.

**Design Strategy:** MemoryGuard introduces a **two-tier pointer model** in the SuperPascal language, distinguishing _bare-metal_ programs from _PascalOS-managed_ user programs. In _Bare Metal Mode_, a program can use raw memory addresses freely (much like traditional Pascal or C on microcontrollers). In contrast, in _PascalOS User Mode_, programs cannot directly manipulate addresses; they must use opaque handles (capabilities) provided by the OS for any memory beyond their automatic (stack) variables. The compiler and OS enforce that _user-mode programs operate only within memory regions (banks) assigned to them_ by PascalOS. All memory accesses in user mode are either checked at compile-time, checked at runtime, or mediated via OS system calls.

To illustrate the memory layout concept, consider a simplified memory map for the 65C816 system under PascalOS:

Example Memory Map (24-bit address space, 16MB):  
\- Bank \$00 \[0x000000-0x00FFFF\]: PascalOS Kernel (OS code, kernel data, I/O buffers)  
\- Bank \$01 \[0x010000-0x01FFFF\]: Process 1 Memory (code, stack, heap)  
\- Bank \$02 \[0x020000-0x02FFFF\]: Process 1 Extra Allocation (e.g., large buffer)  
\- Bank \$03 \[0x030000-0x03FFFF\]: Process 2 Memory (code, stack, heap)  
\- ...  
\- Bank \$FE \[0xFE0000-0xFEFFFF\]: (Available for allocation or special use)  
\- Bank \$FF \[0xFF0000-0xFFFFFF\]: System ROM / BIOS

Each _bank_ is a 64 KB region. PascalOS assigns one or more banks to each process (student program) for its exclusive use. For example, Process 1 above has Banks \$01 and \$02. The OS kernel resides in Bank \$00 (and possibly in high ROM). Without an MMU, these banks are not truly off-limits to a malicious program - the CPU can technically address any bank if instructed. MemoryGuard's approach is to ensure that well-behaved student programs **never receive an instruction or pointer that would target memory outside their banks**. By construction of the language and OS, student code has no means to generate an out-of-bounds address except by violating the rules (e.g., via rogue assembly), which is outside our threat model.

**Design Goals:**

- **Safety through Capabilities:** Introduce an _OSPointer_ capability type that encapsulates a memory region (with a base address, length, and access permissions). User code cannot forge or manipulate addresses; it can only use OSPointers granted by the OS. This is conceptually similar to capabilities in secure systems: each reference has an associated bounds and access rights[\[2\]](https://en.wikipedia.org/wiki/Capability_Hardware_Enhanced_RISC_Instructions#:~:text=A%20CHERI%20system%20operates%20at,would%20simply%20use%20an%20address). The OS and compiler ensure any memory load/store uses a capability authorizing that access.
- **Dual Operating Modes:** Support _Bare Metal Mode_ for low-level programming and OS development (where raw pointers and direct hardware access are allowed), and _User Mode_ for application programs (where MemoryGuard's restrictions apply). This two-tier model ensures the system is versatile: advanced students or system programmers can drop down to "unsafe" mode when needed (e.g., to write device drivers or bare-metal games), whereas typical users operate in a safe sandbox. The language explicitly differentiates these modes (e.g., via compiler directives), making the distinction clear and preventing accidental misuse.
- **Deterministic and Educational:** The model avoids overly complex runtime mechanisms like JIT recompilation or dynamic binary translation. All checks and enforcements are designed to be as deterministic as possible. For instance, bounds checks occur in a predictable way, and errors result in well-defined traps or exceptions. The simplicity of the mechanism (bank registers, explicit checks) aligns with the pedagogical goal - students can understand _how_ and _why_ their memory access is controlled, and even inspect the compiler output or OS behavior for learning purposes.
- **Clear Best-Effort vs. True Security:** We acknowledge that _MemoryGuard is a best-effort software protection._ It is not intended to secure against malicious adversaries who deliberately try to break isolation by writing assembly or manipulating hardware directly. Instead, it's meant to prevent _accidental errors and bugs_. The design explicitly documents its assumptions (see Section 6) so that the limitations are clear. In a supervised educational setting, these assumptions hold (students are not adversaries), making MemoryGuard an effective solution.

In the following sections, we present the detailed design of PascalOS MemoryGuard. Section 2 specifies the SuperPascal language extensions and restrictions for pointers in both modes. Section 3 defines the PascalOS memory management API - the system calls, capability format, and semantics that implement MemoryGuard. Section 4 describes how the compiler lowers high-level pointer operations into checked operations or OS calls, including sample pseudocode generation. Section 5 provides concrete examples contrasting bare metal and user-mode code. Section 6 discusses the threat model, guarantees, and design rationale, including alternatives considered and why the capability-based approach was chosen. Finally, Section 7 is a glossary of key terms used throughout the document for clarity.

## 2\. SuperPascal Pointer Model Specification

This section formally defines the pointer model in the extended SuperPascal language, distinguishing **raw pointers** (classic machine addresses) from **OS pointers** (capability handles). It enumerates what operations are legal or illegal in each compilation mode, and how the compiler enforces these rules both at compile time and runtime.

SuperPascal, as originally designed by Brinch Hansen, omitted pointers entirely for safety[\[3\]](https://en.wikipedia.org/wiki/SuperPascal#:~:text=down%20and%20produce%20meaningless%20results.,6). In PascalOS, we reintroduce pointers in a _controlled fashion_: raw pointers (^T types) are permitted only in trusted, low-level code, whereas user programs use a safe pointer type called OSPointer\[T\]. Below we define these concepts and the associated rules.

### 2.1 Raw Pointers (^T) in Bare Metal Mode

A **raw pointer** in SuperPascal is denoted with the traditional Pascal syntax ^T (pointer to type T). Raw pointers represent **physical memory addresses** (24-bit addresses on the 65C816). They behave similarly to pointers in Turbo Pascal or C: the pointer value directly corresponds to a memory address, and dereferencing it accesses that memory location. However, raw pointers are a **privileged feature** in our design and are **allowed only in Bare Metal Mode or in OS/Kernel code**.

- **Bare Metal Mode:** A source file or module compiled with {\$MODE BAREMETAL} (or an equivalent compiler switch) indicates that it is allowed to use raw pointers and other low-level operations. This mode is intended for system software (PascalOS itself, device drivers, and special "bare metal" programs that run without the OS). In this mode, the programmer is responsible for ensuring memory correctness; MemoryGuard imposes minimal restrictions.
- **Kernel/Trusted Units:** Certain library units or OS internal modules are marked as _trusted_. Trusted code can also use raw pointers (even if compiled in a standard mode) because it is part of the OS or runtime implementation. The compiler may allow ^T types in these units based on an annotation (e.g., a compiler directive {&trusted} or by recognizing the unit as part of the PascalOS codebase).

**Raw Pointer Operations:** In contexts where raw pointers are allowed, the following operations are defined: - **Declaration and Dereference:** One can declare variables of type "^T" (pointer to T). Dereferencing (p^) yields a variable of type T stored at the address contained in p. For example, if p: ^Integer, then p^ is an Integer at the address p points to. The compiler generates direct memory load/store instructions for p^ with no runtime checks in bare metal mode. - **Address-of Operator:** The @ operator can produce a raw pointer to a variable or array element (e.g., q := @X where X is a variable, then q is of type pointer to X's type). This is allowed in bare metal/trusted code, enabling creation of pointers to existing data. - **Pointer Arithmetic:** Standard Pascal does not define pointer arithmetic, but low-level code may emulate it by casting pointers to integers, adding an offset, and casting back. In Bare Metal Mode, such casts are permitted (see 2.3 for restrictions). Additionally, we provide a built-in function or pseudo-cast Ptr(addr: LongInt): ^Byte to obtain a pointer to a physical address (similar to older Pascal dialects). This allows, for instance, p := Ptr(\$00FF1234) to assign p the address 0xFF1234 in memory. Bare metal programs can manipulate pointer values freely, incrementing addresses or offsetting them, since they might need to traverse buffers or memory-mapped hardware registers. - **Type Casting:** Converting between pointer types and integers (and vice versa) is allowed in bare mode. For example, a LongWord (32-bit) or LongInt value can be cast to a pointer type to treat it as an address, and a pointer can be cast to an integer to do arithmetic or bitwise operations on the address. These operations are inherently unsafe and thus disallowed in user mode.

**Limitations in Bare Mode:** Even though raw pointers are allowed, the compiler still enforces some constraints for consistency: - Only 24-bit significant address values should be used (the top 8 bits of a 32-bit pointer might be ignored or must be zero, since addresses are 24-bit). The compiler **MUST** ensure that any constant pointer values fit in 24 bits, and may warn if casting larger integers to pointers. - Alignment: The 65C816 allows unaligned access for 8-bit values; 16-bit accesses might require alignment depending on implementation. The compiler will follow standard Pascal alignment rules for records, etc., but bare-metal code must handle alignment manually if needed. - No automatic bounds checking: In bare mode, array indexing and pointer dereferences do **not** get PascalOS safety checks. This is the "unsafe" world by design.

### 2.2 OSPointer\[T\]: Capability Pointers in User Mode

In PascalOS user mode, direct use of ^T pointers is **forbidden**. Instead, programs use **OSPointer** - a parametric, opaque pointer type managed by the OS. OSPointer\[T\] can be thought of as a _safe handle_ or _capability_ referring to a memory region that holds objects of type T (or an array of T). Unlike a raw pointer, an OSPointer does not directly expose a numeric address to the user program. It encapsulates: - A **Bank identifier** (which bank of memory the pointer refers to), - A **base offset** within that bank (the start of the memory region for this pointer), - A **length/size** (the extent of the memory region accessible through this pointer, measured in units of T or bytes), - An access **permissions mask** (indicating allowed operations: read, write, execute, etc.).

This design mirrors the concept of a capability in secure systems: a reference that includes authority (bounds and rights) to a memory region[\[2\]](https://en.wikipedia.org/wiki/Capability_Hardware_Enhanced_RISC_Instructions#:~:text=A%20CHERI%20system%20operates%20at,would%20simply%20use%20an%20address). In implementation, an OSPointer might be represented as a small record or index into an internal OS table. To user code, however, it is an **opaque type**. The program cannot see or manipulate the fields directly - it can only use the pointer via defined operations (like indexing or passing it to OS routines).

**Construction of OSPointers:** Regular user code **cannot manufacture an OSPointer on its own**. The only way to obtain an OSPointer is by calling PascalOS APIs that return them (for example, a memory allocation call that returns an OSPointer\[Byte\] pointing to a new buffer, or perhaps receiving an OSPointer via a message from another process if sharing is allowed). There is no equivalent of @ (address-of) that yields an OSPointer - taking the address of a variable results in a raw pointer, which is not allowed in user mode. Similarly, there is no Ptr() function to make an OSPointer from an integer address. OSPointers can also not be type-cast to or from integers or raw pointers by user code.

**Dereference and Indexing:** Because OSPointer is opaque, the language does not allow p^ dereference on it as if it were a normal pointer. Instead, _we define array-indexing syntax for OSPointer._ If p is of type OSPointer\[T\], a user can write p\[i\] to access the _i_\-th element of type T in the referenced memory region. Index i is zero-based (i.e., p\[0\] refers to the start of the region). This is analogous to treating p as a pointer to an array of T of length equal to the allocation size. Under the hood, the compiler will translate p\[i\] into a checked operation (as detailed in Section 4). Importantly: - The index i **must be within bounds**. If i is negative or >= length (number of T elements allocated), the access is invalid. - If T is larger than 1 byte (e.g., T is Integer which might be 16 bits on this platform), the index is scaled accordingly (i.e., p\[i\] refers to offset i \* sizeof(T) bytes from the base address). The capability's length is stored in a consistent unit (likely bytes, or elements of T - but the compiler/OS will coordinate this). - Writing to p\[i\] is allowed only if the OSPointer's permissions include WRITE; reading is allowed only if READ permission is present. (By default, memory allocated for a process will have read/write permission for that process's pointer.)

**No Pointer Arithmetic:** Unlike raw pointers, OSPointers do not support pointer arithmetic. One cannot do p + n or increment an OSPointer. The only way to traverse memory is by using the indexing as described or by requesting the OS to split/offset a pointer via an API. For example, if a user wants to advance a pointer by _n_ elements, they must either use p\[i+n\] in an array context or call an OS service to create a sub-region pointer. This design ensures the OS remains in control of what memory region is referenced; the program cannot inadvertently step out of bounds by naive arithmetic.

**No Arbitrary Casting:** OSPointer types are _not compatible_ with other pointer types or integers. The type system (and compiler) will prevent: - Casting an OSPointer\[T\] to a raw ^U pointer (or to an integer). There is simply no language syntax to do this in user mode. - Casting a raw address or integer to OSPointer\[T\] (since user code cannot even name the internal structure of OSPointer). - Converting between OSPointers of different element types (except perhaps through defined OS calls). For instance, you cannot directly treat an OSPointer\[Integer\] as an OSPointer\[Byte\] to read byte-wise - you would need an OS function call to reinterpret or it must be allocated that way to begin with. This prevents type punning that could confuse the bounds (ensuring type safety on top of memory safety).

**Lifetime and Ownership:** OSPointers are tied to resources managed by PascalOS. A user program holding an OSPointer is essentially holding a _capability_ for a certain memory bank or region. When the program is finished with that memory, it must return it (e.g., by calling a free function). After memory is freed, any OSPointer pointing to it becomes invalid. The language and runtime will try to prevent use of invalid pointers: - The compiler and OS do not allow arithmetic on OSPointers that could create an invalid pointer, but after freeing, a program might still have a copy of an OSPointer. If it tries to use it, the OS can detect that the memory is no longer owned (perhaps via a generation count or by marking the pointer invalid) and raise an error. - There is no automatic garbage collection in this design (given the era of hardware), so it's the programmer's responsibility to free allocations. However, once freed, the pointer should not be used again - MemoryGuard will treat any attempt to use an expired OSPointer as a violation.

### 2.3 Allowed vs. Disallowed Operations by Mode

The table below summarizes which pointer operations are **allowed (✓)** or **forbidden (✗)** in each mode:

| **Operation** | **Bare Metal Mode** | **PascalOS User Mode** |
| --- | --- | --- |
| Define raw pointer type ^T | ✓ Allowed (any type) | ✗ **Forbidden** |
| Dereference raw pointer p^ | ✓ Allowed | ✗ **Forbidden** |
| Take address of variable (@var) | ✓ Allowed (yields ^) | ✗ **Forbidden** (no raw pointers) |
| Cast pointer to integer (and vice versa) | ✓ Allowed | ✗ **Forbidden** |
| Ptr(int) to make pointer to address | ✓ Allowed | ✗ **Forbidden** |
| Arithmetic on pointer (via integer) | ✓ Allowed | ✗ **Forbidden** |
| Use assembly to manipulate addresses | ✓ Allowed (inline asm) | ✗ **Forbidden** (no inline asm in user mode) |
| Define OSPointer\[T\] variable | ✗ (Not needed) | ✓ Allowed |
| Indexing p\[i\] if p is OSPointer | (Not applicable) | ✓ Allowed (checked access) |
| Passing OSPointer to OS calls | (Not applicable) | ✓ Allowed |
| OSPointer implicit dereference p^ | (Not applicable) | ✗ Not a valid syntax |
| Converting OSPointer to raw or int | (Not applicable) | ✗ **Forbidden** |

**Explanation:** - In Bare Metal Mode, the programmer has full freedom as in a low-level language. The model assumes they know what they are doing (or accepts the risk). Thus, all low-level pointer operations are allowed. The trade-off is no safety net: a misused pointer can crash the system or corrupt memory. - In PascalOS User Mode, all operations that could yield an unchecked or forged address are disallowed. The only pointer form permitted is OSPointer, and the only way to use it is through safe indexing or via OS-provided routines. There is **no way for user code to obtain a raw address** or to perform pointer math that isn't checked.

**Array and String Operations:** Standard Pascal arrays (on stack or global) in user mode will still have index bounds checking (as per Pascal semantics). We ensure the compiler's native array bounds check is enabled in user mode (and perhaps can be disabled in bare mode for speed). For OSPointer-based "arrays", the bounds checking is part of the semantics of p\[i\]. Strings in Pascal (if supported as a type) are typically treated as arrays of char - they will be either on stack or in an allocated buffer. If on stack, normal rules apply. If dynamically allocated, they would likely be handled via OSPointer under the hood (for example, an OS call to allocate a string buffer). In any case, MemoryGuard does not allow writing past the end of a string or array - either the compiler inserts checks or the OS calls will catch it.

### 2.4 Compile-Time Enforcement Rules

The compiler serves as the first line of defense in MemoryGuard. It enforces the pointer model by rejecting code that violates the rules above when in the wrong mode, and by restricting the set of operations available in user programs.

**Mode Identification:** Each compilation unit (program or module) is compiled in either _User mode (PascalOS mode)_ or _BareMetal mode_. By default, user code is compiled in the restricted mode suitable for PascalOS processes. To compile in BareMetal mode, the source must include an explicit directive {\$MODE BAREMETAL} at the top (or be passed a compiler flag). The compiler **MUST** treat the entire unit's mode consistently: - If in user mode (the default), the presence of any raw pointer syntax or unsafe operation results in a **compile-time error**. For example, if a student attempts var p: ^Integer; in their program (without baremetal mode), the compiler will produce an error like "Raw pointers are not allowed in PascalOS user mode." - If in bare metal mode, the compiler allows raw pointers and disables certain runtime checks, but may still emit warnings for potentially dangerous casts or operations (to aid debugging).

**Scope of Enforcement:** The compiler's checks are applied to user application code and untrusted library code. The OS code itself and a set of trusted libraries are compiled with more privileges. We maintain a clear separation: - **User Modules:** All student-submitted code and high-level application code is compiled under the user mode rules by default. - **Trusted Modules:** The PascalOS kernel, low-level hardware interface units, and any special libraries (perhaps a graphics or IO library that needs direct memory access) are marked trusted and compiled in baremetal mode (or with selective exemptions). The build system or module metadata will identify these. - **Link-time Enforcement:** If a user module tries to link/call a function from a unit that is baremetal-only (and not meant to be called by user code), the system either will not expose that call or the call will be treated as an OS call requiring a trap. For instance, there might be an internal routine to convert an OSPointer to a raw address for the OS's use - this routine would not be directly linkable in user programs.

**Specific Compile-Time Rules (User Mode):**

- **No ^ declarations:** The grammar for type definitions or variable declarations excludes pointer types when in user mode. If encountered, an error is raised. The same for @ operator usage.
- **No inline assembly:** User mode code is not allowed to include inline assembly blocks, since that could be used to manually set registers or memory beyond the compiler's knowledge. The compiler will error if an {asm ...} block or similar is used outside trusted code.
- **No unsafe typecasts:** Many Pascals allow casting any pointer to any other pointer or to integer using {\$T+} or untyped var parameters, etc. In our dialect, such features are disallowed in user mode. For example, assigning to a pointer via move() or abusing variant records to reinterpret bits would be caught either by the type system or additional static analysis. The compiler **MUST** reject code that attempts to circumvent type safety to get at addresses. (We may implement a simple flow analysis to catch obvious cases if needed.)
- **OSPointer usage:** OSPointer is treated as a distinct generic type. The compiler knows that indexing an OSPointer is a special operation. We might build in recognition of OSPointer as a keyword or treat it as a predeclared generic record with overloaded \[\]. In any case, the compiler will generate appropriate code for p\[i\] (instead of the usual array code) only when p's type is OSPointer\[...\]. If a user attempts to do something unsupported with an OSPointer - e.g., arithmetic or passing it to a var parameter expecting a different type - the compiler stops it or at least issues a warning.
- **Module Interfaces and Imports:** We anticipate that some library units might expose certain functionality to user programs but internally use raw pointers. For example, a graphics library might allow a user to draw to a screen buffer without exposing the raw address of the video memory. That library internally might have a raw pointer to video memory, but it provides an API like PutPixel(x, y, color) rather than giving out the pointer. The compiler should allow this because the user code never handles the raw pointer directly. To implement this, the library's interface might use opaque types or OSPointer for the buffer. The user just sees an OSPointer\[Byte\] for the screen which the OS granted with appropriate permissions (maybe read/write but not execute).

The compile-time rules ensure that _if_ a raw pointer exists in a library, it doesn't leak into the user's namespace. If a library attempted to return a raw ^T to the user, that would violate the policy - such a function would either be disallowed to call from user mode or need to be redesigned to return an OSPointer instead. We enforce that any API crossing from OS to user space uses safe types (like integers, OSPointer, or other opaque handles) rather than raw addresses.

**Summary:** The compiler _statically_ separates the two worlds of pointers. By refusing to compile dangerous constructs in user mode, it ensures that a correct user program cannot even express an illegal memory access. Only through the controlled gates (OSPointer indexing and syscalls) can user code interact with memory outside its immediate stack, and those gates will have checks.

### 2.5 Runtime Enforcement Expectations

While compile-time checks prevent a lot of errors, some issues can only be detected or handled at runtime. MemoryGuard relies on a combination of compiler-inserted runtime checks and OS checks during system calls to enforce safety.

**Bounds Checking on OSPointer Access:** Whenever a user program uses p\[i\] on an OSPointer, the compiler will generate code (or a call) to ensure the index is within the valid range. At runtime, if an index is out of bounds, the access **must not be performed**. Instead, a defined error handling mechanism triggers. This could be: - Raising a runtime error/exception within the program (if the language supports exceptions or a runtime error code). - Invoking a trap to the OS (like a software interrupt) that will terminate the program or signal a memory violation. - Returning a special error code if the access was via an OS routine (for example, if p\[i\] compiled down to an OS call, that call could return an error which the runtime could convert to an exception).

The exact policy is defined in Section 3.5 (Error Model), but the key point is that _an out-of-bounds or otherwise invalid access is caught and handled in a defined way._ There should be no silent wraparound or random memory access.

**Null/Nil Pointers:** If the concept of a "nil" OSPointer exists (perhaps OSPointer variables default to a nil state when not initialized), the runtime will treat any attempt to use a nil pointer as an error as well. Raw pointers in bare mode can be nil (0) which if dereferenced will likely hit a reserved region (in many systems, bank 0 offset 0 might be a vector table or invalid area). In user mode, we can define that an OSPointer has an .isValid flag internally and using an invalid pointer triggers a runtime fault.

**Capability Integrity:** The OS should enforce that an OSPointer passed into a syscall is one that was actually issued by the OS and currently valid. For example, if user code somehow tries to fabricate an OSPointer (which it can't through language, but imagine memory corruption or a bug), the OS can verify the authenticity by checking a hidden field or using it as an index into a table of valid handles. If the pointer is not recognized or has been revoked, the OS will reject the operation. We may implement a simple tagging scheme: e.g., every OSPointer includes a checksum or magic number that the OS can validate. If a pointer fails validation, it's treated as invalid. This is a **best-effort** measure: it guards against accidental misuse or simple malicious attempts, but not against someone with full knowledge forging a perfectly matching pointer (which is unlikely in a supervised setting, and can be mitigated by using obscure or large random tags).

**Enforcement of Permissions:** If an OSPointer does not have write permission and the program attempts p\[i\] := value, the runtime/OS must block it. Likely the compiler will not know at compile time which pointers are read-only (since that could be dynamic, e.g., sharing a read-only memory). So this check is done at runtime by the OS on a MemWrite operation. Similarly, if execute permissions are encoded (for future use where maybe code could be in an OSPointer), the OS or runtime would ensure a user can't jump to an address via an OSPointer unless explicitly allowed (in practice, user code won't do arbitrary jumps, but if there were a feature to call through a function pointer handle, it would be checked).

**Process Isolation via Bank Registers:** The 65C816 has a Data Bank Register (DBR) that points to the bank for data accesses (for direct and absolute addressing modes) and a Program Bank Register (PBR) for code. PascalOS can use these registers to help isolate memory. For example, when running a user process, PascalOS may load the DBR with that process's base data bank (e.g., bank \$01 for Process 1). This means most of the program's direct memory references (like global variables, stack, etc.) automatically stay in that bank. The OS might also use the 65C816's capability to do _long addressing_ for cross-bank access only when needed. At context switch, the OS will set PBR/DBR to the new process's banks. **However**, since a user could in theory use long addressing to reach other banks, the compiler avoids generating such instructions in user mode. All user memory accesses are either relative (within the same bank via normal instructions) or explicit OS-mediated calls for different banks. Thus, the hardware registers combined with restricted instruction usage create a _soft partitioning_ of memory by banks.

**Zeroing and Cleaning:** As an extra safety measure, PascalOS **zero-fills memory banks when allocating or releasing them**. When a new bank is assigned to a process, the OS will fill it with 0s (or some benign pattern) before handing out an OSPointer to it. Likewise, on Free (when a process releases a bank or terminates), the OS may wipe the bank's content. This prevents one process from seeing leftovers of a previous process's data (ensuring confidentiality) and mitigates use-after-free issues because any stale OSPointer would point to a region of zeroes (which might trigger a fault on use if we treat freed pointers as invalid). In secure systems, _zero-on-free_ is a recommended practice to reduce data lifetime[\[4\]](https://forums.raspberrypi.com/viewtopic.php?t=340626#:~:text=%3E%20%20,fully%20overwritten%20by%20new%20data). We adopt it here to maintain clean state between runs. The implementation must ensure the zeroing is done efficiently (perhaps using 16-bit stores or DMA if available, since 65C816 is relatively slow at bulk memory operations).

**Handling of Stale Pointers:** Suppose a process frees a memory region and later (due to a bug) tries to use the old OSPointer. Because we zero memory on free and ideally mark the handle as invalid, two scenarios: - If the pointer still carries a tag or handle ID, the OS can detect it's freed (e.g., a generation counter mismatch or table entry marked free) and then immediately raise a runtime fault for use-after-free. - If somehow the pointer is treated like an array still, the contents will be zeros and likely not meaningful. In a robust mode, we'd still want to catch it. So the OS might intentionally poison the pointer's metadata (set length to 0 or move it to a "freed" list). Any subsequent call with that pointer will fail validation.

**Run-Time vs Compile-Time Responsibilities:** To summarize: - The _compiler_ prevents creation of invalid references in user code (no raw pointers, enforce index checks). - The _OS runtime_ double-checks any memory operation at the boundary (on syscalls) and global conditions (like cross-process access). - If a violation occurs, the system's response is predefined (no silent corruption). Typically, the offending process will be terminated or an error will be reported, rather than allowing memory corruption to propagate.

Next, we detail the OS API that underpins these runtime behaviors.

## 3\. PascalOS Memory API Specification

PascalOS provides a set of _system calls_ (or API routines) to manage processes and memory in accordance with the MemoryGuard model. This section specifies those calls and their semantics, including how memory banks are allocated, how capabilities (OSPointers) are represented and passed, what operations programs can request on memory, and how errors are handled. It also describes the mechanism for invoking syscalls (since 65C816 has no user/privileged mode separation, we simulate a syscall via software interrupts or call gates).

### 3.1 Process Lifecycle and Scheduling

PascalOS is a simple operating system that supports multiple _processes_ (or threads) in a cooperative multitasking environment (suitable for an educational setting). The relevant API calls for process management include:

- **ProcessSpawn(entryPoint: Pointer; bankAlloc: Word): PID** - _Spawn a new process_. This call creates a new process that begins execution at the given entry point (address of a procedure or code in memory) with a fresh memory bank (or banks) allocated. bankAlloc specifies how many 64KB banks to allocate for the process's memory (or a specific size in bytes, which the OS rounds up to whole banks). The OS returns a process identifier (PID) or handle. The new process's code can be loaded into the allocated bank, and its stack initialized. This call is typically used by the OS or a supervisor program; user programs might not arbitrarily create new processes unless concurrency is part of the curriculum (SuperPascal historically had parallel processes). If parallel processes are allowed from user code (via language parallel or spawn constructs), the compiler will translate those into calls to ProcessSpawn or similar OS routines.
- **ProcessYield()** - _Yield execution._ This is called by a running process to voluntarily give up the CPU so that another process can run. Since we assume cooperative multitasking, a process must yield periodically (or during I/O waits) to allow others to progress. This call saves the CPU state and schedules the next process. MemoryGuard doesn't directly affect yield, except that on a context switch, the OS will swap bank registers and other context so that the next process runs in its own memory banks.
- **ProcessTerminate(exitCode: Integer)** - _Terminate the current process._ This call stops the process and frees all resources. All memory banks owned by the process are freed (and zeroed). Any OSPointer held by other processes that referred to this process's memory (if sharing was allowed) would be revoked (see below). The OS cleans up and may notify other processes (if waiting on this one). After termination, the scheduler will not resume this process. In an educational single-user scenario, termination might simply return control to the OS or monitor.
- **Implicit Process Termination:** If a process violates memory safety (e.g., attempts an out-of-bounds write that is not handled gracefully), PascalOS _may terminate it_. This is akin to a segmentation fault in a modern OS. The MemoryGuard philosophy is that a buggy program should not be allowed to corrupt others, so the safest response is to stop it. The OS might provide debugging info (like "Process X was killed due to memory violation at address Y"). Alternatively, if exceptions are implemented, a memory violation could raise an exception that the program could catch; but initially, a simpler approach is to terminate.
- **Scheduling:** The specifics of scheduling (round-robin, etc.) are beyond MemoryGuard's scope, but it's assumed that when switching tasks, the OS sets up the CPU such that the new task can only access its own banks. For example, OS sets DBR and stack pointer to the new task's memory. This ensures one task doesn't accidentally carry over access to another's memory space.

### 3.2 Bank and Memory Region Management

Memory in PascalOS is managed in units of _banks_ or _pages_. (We use "bank" to emphasize 64KB segments aligned to the 16-bit address boundary, and "page" interchangeably if a smaller unit is used; for 65C816, a bank is the natural segment.) The following system calls manage allocation and sharing of memory banks:

- **BankAlloc(numBytes: Cardinal): OSPointer\[Byte\]** - Allocate a block of memory of the requested size and return a handle (OSPointer) to it. The OS will find one or more free banks to satisfy the allocation. If numBytes > 64KB, multiple banks may be allocated contiguously (contiguous in logical address, not necessarily in physical since each is a separate bank - but PascalOS could present them as a single OSPointer spanning them). Typically, numBytes will be rounded up to the nearest bank size (unless fragmentation within a bank is handled, but simplest is one allocation = one or more whole banks). The returned OSPointer\[Byte\] has length = numBytes (or the actual allocated size, which may be a bit more due to rounding). The pointer has READ and WRITE rights for the calling process. The memory is guaranteed to be zero-initialized (MemoryGuard **MUST** zero-fill new allocations). If allocation fails (e.g., out of memory), a nil OSPointer or special error code is returned.
- **BankFree(ptr: OSPointer\[Byte\]) -> Boolean** - Free a previously allocated memory region. The OSPointer must be one obtained from BankAlloc (or from other alloc calls). On call, the OS verifies that the pointer is valid and owned by the calling process. If valid, the OS releases the underlying bank(s) back to the pool and wipes the memory (zero-on-free). After this, the OSPointer is invalid; the OS may mark it so (perhaps setting an internal flag or putting it in a "freed" state). If an invalid pointer is passed to BankFree, the OS returns false or an error (the calling process attempting to free memory it doesn't own or already freed is an error). If successful, returns true. Note: we might integrate this with a simple garbage collection or reference count for shared memory, but by default, memory is not shared (except explicitly via BankGrant).
- **BankGrant(ptr: OSPointer\[Byte\]; targetPID: PID; rights: Byte): Boolean** - Grant access to a memory region to another process. This is a mechanism for inter-process communication or shared memory. The current owner process calls BankGrant, providing an OSPointer it owns and the target process's ID, plus the access rights to grant (READ and/or WRITE, maybe EXEC). The OS will then create a corresponding OSPointer for the target process that refers to the same physical memory. For example, if process A has an OSPointer to bank \$02, it can grant it to process B as read-only by specifying rights. Process B would then receive an OSPointer (perhaps via some message or a special receive call) that allows it to read from that memory. The OS keeps track of how many processes hold references to that bank and what rights each has.
- **BankRevoke(ptr: OSPointer\[Byte\]; targetPID: PID): Boolean** - Revoke a previously granted access. If process A wants to revoke B's access to a shared memory, it calls BankRevoke with the pointer and B's PID. The OS will invalidate B's handle to that memory (any further use by B would cause an error). Revocation might not reclaim memory if the original owner still holds it; it just removes one reference. If B was the last holder besides A, it simply removes B. If A itself calls revoke on its own memory for B, fine. If A frees memory that was granted to B, the OS should implicitly revoke B's access as well (and ideally notify B or simply cause B's next use to fault).
- **Memory Ownership and Reference Count:** Each bank (or allocation) has an _owner_ (the process that allocated it) and possibly a list of other processes that have been granted access. The OS maintains a reference count or list of PIDs for each allocated bank. When a process terminates, the OS frees all banks it owns and automatically revokes them from others. If two processes share a memory region and one terminates, if that one was the owner, presumably the memory is freed entirely (and the other process's pointer becomes invalid - a design choice might allow transferring ownership, but that complicates things, so we assume only owner can free). If a non-owner terminates, the OS just removes that reference from the list.
- **Bank = 64KB vs Sub-bank allocation:** We assume bank granularity for simplicity. However, BankAlloc(numBytes) could allocate less than 64KB if smaller allocations are needed. In that case, the OS might still allocate a whole bank behind the scenes but manage subdivisions (like a heap within a bank). This is an implementation detail; for the spec, we can say the OS may allocate at bank granularity to simplify fragmentation issues. It might internally treat each bank as a unit or maintain a heap for large allocations across banks. The returned OSPointer length will reflect the actual bytes requested (so bounds checking works precisely).
- **Zero-on-Alloc and Free:** As stated, the OS **MUST** set all bytes of a newly allocated memory to zero (or a defined pattern). On free, the OS **SHOULD** wipe the memory (this is a security measure; in our scenario security is not paramount, but it's good hygiene and aids debugging - e.g., freed memory might be filled with 0x00 or a known invalid pattern so that use-after-free is quickly obvious when you see all zeros or a specific trap value). We note that zero-on-free can help detect use-after-free by checking that memory is still zero when reallocated[\[4\]](https://forums.raspberrypi.com/viewtopic.php?t=340626#:~:text=%3E%20%20,fully%20overwritten%20by%20new%20data), but on 65C816 with no background thread, we simply do immediate zeroing.
- **Memory Map and Physical Allocation:** The OS might maintain a bitmap of free banks (e.g., an array of 256 booleans for each possible bank in 16MB). Bank 0 and bank 255 might be reserved (for OS and ROM). The rest can be allocated to processes. When multiple banks are needed, the OS can try to find contiguous bank numbers (not that contiguity matters much without an MMU, but perhaps for ease of calculation). If not contiguous, the OS might give a segmented pointer (in future we could allow OSPointer that spans nonadjacent banks, but that complicates the single base/length concept - likely, for >64KB allocations, we require contiguous bank numbers to keep it one continuous block).

### 3.3 Memory Capability and Handle System

**OSPointer Representation:** While the OSPointer is opaque to user programs, we specify its logical content as seen by the OS: - struct OSPointer { BankID: Byte; Base: Word; Length: Word; Rights: Byte } (plus possibly an internal tag or ID). This is 1 + 2 + 2 + 1 = 6 bytes of metadata, which might be stored in a table rather than carried in full by the user. In many cases, Base will be 0 (meaning the pointer starts at the beginning of the bank) if whole banks are allocated. Length could be up to 65535 (0xFFFE in bytes, leaving maybe 0xFFFF to indicate full bank of 65536 bytes if we allow that number). Rights is a bit mask: bit0 = READ, bit1 = WRITE, bit2 = EXEC, bit3 = maybe SHARE (ability to grant further), etc.

- **Handle vs Direct:** We have two design options:
- **Direct Capability Structure:** The OSPointer given to user code is actually a small record or structured value containing the above fields (possibly with some encoding). The compiler knows its layout to enforce type, but doesn't let user inspect fields. When passing it to OS calls or using in p\[i\], the compiler extracts the fields to do checks.
- **Handle (Index into Table):** The OSPointer is an index (e.g., a small integer or a pointer to an entry in an OS-managed table). The OS maintains a table of active memory regions per process (like a descriptor table). The OSPointer index might be the table slot number. The advantage is smaller size and quick validation (the OS can check if the slot is valid and maybe each entry has a random "key" to prevent spoofing). The disadvantage is an extra lookup on each access.

For 65C816 with limited speed, we might lean to option 1 (store info in the pointer itself to avoid table lookups on every access). But storing full 24-bit addresses plus length in user space could be misused if user could alter it. However, since user can't legally alter it (no pointer arithmetic on it), it might be okay. Perhaps we choose a hybrid: the pointer has BankID and offset and a handle ID for lookup of length/rights in the OS table. That way user can't change length without OS noticing. Yet, since user can't anyway due to type safety, we can simply trust the pointer content as provided by OS (assuming no memory corruption).

For spec, we say: _An OSPointer can be thought of as a capability record containing (Bank, Base, Length, Rights). The OS either encodes this directly or via an indirection handle._ The design ensures that even if a user tries to forge one, the OS will validate it.

- **Rights Model:**
- **READ (R):** allows reading from the memory region.
- **WRITE (W):** allows writing to it.
- **EXEC (X):** allows executing code from it (jumping/calling). In our current PascalOS, user programs do not execute code from arbitrary allocations by default - code is loaded in designated code banks which could be marked exec. We include this for completeness if later supporting dynamically loaded code or self-modifying code. An OSPointer to code could be marked RX (read-exec, no write) to enforce a sort of W^X policy by software (i.e., you never give a pointer that is both W and X to user).
- **SHARE (S) or grant permission:** A flag indicating the holder is allowed to re-grant this pointer to other processes. The owner obviously has this by default. If the owner grants memory to another, by default the other might not be allowed to further share it (unless we want to allow nested sharing). We can keep it simple: only the original owner or OS can grant.

The rights are set when a pointer is created. BankAlloc returns a pointer with at least RW for the owner. The owner can restrict rights if needed (though not common in a simple system). BankGrant explicitly sets rights for the recipient, which must be a subset of the granter's rights (the OS will ensure you can't give more rights than you have).

- **OSPointer Validity and Tags:** Each OSPointer might include an internal **ID** or **tag** not exposed to user. For instance, a 16-bit unique identifier that the OS also stores with the allocation. If the user passes a pointer back, the OS compares the ID to ensure it wasn't altered. Alternatively, if using a handle table, the index inherently refers to an entry which contains a matching pointer, and that entry can have a "valid" flag or generation count to detect stale references.

For example, OS could maintain DescriptorTable\[PID\]\[index\] = {Bank, Base, Length, Rights, Gen}. An OSPointer given to user could be a 16-bit value where high byte = index, low byte = Gen (generation). If the user uses it after free, the Gen in table will have incremented or changed, so OS sees mismatch and invalidates. This is just one possible scheme (inspired by kernel object handles in some OSes).

The spec requirement: **The OS MUST detect invalid or stale OSPointer handles** to the best of its ability and refuse operations on them. This ensures use-after-free doesn't lead to cross-access.

- **Memory Map and Execution:** Code memory vs data memory could be separate capabilities. When a process is loaded, the OS might mark one bank as containing code (and possibly data constants) and give the process an execute-rights on that bank (so it can run). But the process should never need to get an OSPointer to its own code in normal use (it doesn't need to manipulate its code memory via pointer). If self-modifying code is not allowed, we might mark code bank RX and not give a W pointer to it. The process's stack could be in the same bank as data or a separate one; typically stack is small so same bank as data segment is fine. We just ensure stack is confined to that bank by checking overflow maybe.

### 3.4 Memory Access Operations (Safe Syscalls)

User mode programs perform actual memory reads/writes either through language constructs (which the compiler lowers to checks) or by explicitly calling OS routines for bulk operations. Here we define the key operations:

- **MemRead8(ptr: OSPointer\[Byte\]; index: Word): Byte** - Read a byte from the memory referenced by ptr at the given index. The index is an offset in bytes from the pointer's base. The OS will verify that index < ptr.Length and that the pointer has READ permission. If checks pass, it calculates the physical address = ptr.BankID : (ptr.Base + index) and reads the byte from there, returning it. If out of bounds or no read permission, it triggers an error (for instance, returns an error code or generates a fault). This call corresponds to what the compiler might use for p\[i\] when p is OSPointer\[Byte\]. For other types, see MemRead16/32.
- **MemRead16(ptr: OSPointer\[any\]; index: Word): Word** - Read a 16-bit word. If the OSPointer's type base is 2 bytes (e.g., OSPointer\[Integer\] where Integer=16-bit), the index is in units of that type. Alternatively, we could treat index always in element count: for OSPointer\[T\], index n means offset = n \* sizeof(T). The OS would then do similar checks (with index \* sizeof(T) < Length logic internally). For simplicity, MemRead16 can assume the pointer given is aligned and intended for 16-bit data. The OS might check alignment if necessary (or define that unaligned access is handled by doing two byte reads). There would similarly be MemRead32 for 32-bit (if the language has LongInt or if reading 4 bytes is needed, even if the CPU might have to do it in parts).
- **MemWrite8(ptr: OSPointer\[Byte\]; index: Word; value: Byte): Boolean** - Write a byte value to the pointer at offset. The OS checks bounds and that WRITE permission is present. If okay, writes the byte to memory. Possibly returns a Boolean or 0/1 for success/failure (or could be void and just trap on failure). We define success as true and failure as false (with maybe an error code set somewhere). Similarly MemWrite16(ptr; index; value: Word) and MemWrite32.
- **Block operations:**
- **MemCopy(dest: OSPointer\[Byte\]; src: OSPointer\[Byte\]; count: Cardinal): Boolean** - Copy count bytes from the memory pointed by src to the memory pointed by dest. The OS will ensure both pointers are valid for the ranges \[src, src+count) and \[dest, dest+count), and that src has READ, dest has WRITE. If any check fails, it aborts (and returns false or error). If passes, it performs the copy. This is much safer and likely faster than doing byte-by-byte reads/writes via individual calls from user space. The compiler or user can use MemCopy for bulk moves (e.g., moving an array). Under the hood, the OS might optimize this with 16-bit moves if possible.
- **MemSet(dest: OSPointer\[Byte\]; value: Byte; count: Cardinal): Boolean** - Set count bytes starting at dest to the given byte value. Requires dest WRITE permission and bounds. This is for efficiently initializing or clearing memory (though if clearing, OS might just zero more directly, but MemSet is generic for any pattern).
- We may also provide higher-level safe string or memory functions like SafeStrLen(ptr: OSPointer\[Byte\]) that returns length of a null-terminated string within that memory, ensuring not to run past the end of the allocation. Or MemCompare(p, q, count) safely. These are optional utilities to ease programming without needing raw pointers.
- **Memory-Mapped I/O:** In an OS, interacting with hardware (like video memory or IO registers) might normally require raw pointers. In user mode, we do not allow arbitrary access to memory-mapped I/O. Instead, the OS could expose certain safe interfaces. For example, a video framebuffer could be exposed as an OSPointer of bytes that the OS grants read/write to for a process (if we want the process to draw directly). Or more controlled: OS provides drawing syscalls, not direct pointer. But if we _do_ give an OSPointer to hardware memory, the OS will treat it specially (the pointer might correspond to a bank that is actually mapped to device memory). The rights can include maybe no allocate/free (since it's fixed mapping), and perhaps some restrictions on usage (for example, writing to certain addresses might trigger device functions, which is intended).

The key is, from the user program's perspective, it's just another OSPointer. MemoryGuard doesn't distinguish if bank \$FD is a video RAM - it will still do bounds checking. But presumably, the OS won't allow a user to have an OSPointer to, say, the kernel memory or critical registers. Only to those memory-mapped regions deemed safe for user to use (maybe frame buffer, sound buffer, etc., if any).

- **Software Interrupt vs. Direct Call:** On a system with no privilege separation, a "syscall" can be implemented by a software interrupt (65C816 has BRK and COP instructions which trigger an interrupt vector). We can designate, for example, COP (Co-Processor instruction) to be our system call trap. The idea:
- The user program sets up registers (A, X, Y, maybe a specific convention: e.g., A = syscall number, X/Y = parameters or pointer to parameter block in its memory).
- Executes COP or BRK. The CPU vector transfers control to the OS interrupt handler.
- OS reads the syscall number and arguments, performs the requested operation (with interrupts disabled or in a critical section).
- OS then returns (RTI) to the user program, with result in registers or in a known memory location.

This method ensures a clear boundary crossing and that the OS can validate everything in a single place (the trap handler).

Alternatively, since everything is running in the same CPU mode, we could implement the OS calls as normal procedures in a system unit that the user code calls. But that means user code is jumping into OS code directly. We can still enforce checks in those routines, but a malicious user might try to jump into the middle of an OS routine or something if they find addresses. Using an interrupt/trap adds a layer of indirection and makes it easier to later enforce privileges (like one day adding an MPU).

We define that **syscalls are invoked via a software interrupt (trap)**. Each syscall has a number. For convenience in programming, our compiler's runtime provides stubs: e.g., a Pascal procedure function MemRead8(ptr: OSPointer\[Byte\]; index: Word): Byte; assembler; that internally does the trap call. So the student just calls MemRead8(p, i) and doesn't know it was an interrupt.

The calling convention could be: - A (accumulator) holds the syscall number. - X and Y registers (16-bit each in native mode) carry perhaps two parameters, or a pointer to a parameter block if more are needed. For instance, for MemRead8, A = SYS_memread8 number, X = low 16 bits of ptr handle, Y = index (or part of ptr if need pass whole 6 bytes? Possibly too many to fit in regs, so likely we pass a pointer to the pointer struct in user memory). - Alternatively, since the OS can peek into user memory anyway, we could simply put the OSPointer (6 bytes) at a known location in zero page and pass its address via X, and index in A or Y.

Implementation details aside, the spec states: **PascalOS uses a software interrupt mechanism for syscalls, ensuring control passes to a validated OS handler.** This allows the OS to perform necessary permission checks before fulfilling the request.

- **Return values and errors:** For calls like MemRead8, the returned byte can be given in the accumulator register on return. For calls that might fail (like BankAlloc could fail), we may set a carry flag or use a special value (e.g., return 0 and a flag or an error code in a register). Another approach is that all OS calls set a global status variable (like the C errno). But in Pascal, perhaps better to return a structured result or have an out parameter for status.

We design the API to be Pascal-friendly: e.g., function BankAlloc(n: Cardinal): OSPointer\[Byte\] returns a pointer; if it fails, perhaps the returned pointer has Length=0 or a nil indicator internally, and an OS function GetLastError() could give the reason. Or we throw a runtime error if out-of-memory (depending on how exceptions are handled).

For simplicity in this spec: _calls that can fail will return a boolean or special value and not crash._ E.g., BankAlloc returns an OSPointer; the OSPointer might be nil (we define nil for OSPointer as a Length=0 handle) on failure. BankFree returns false if you pass an invalid pointer. MemRead/Write might trap on error since they're usually used in-line. Alternatively, we can say they return 0 and set an error flag if ptr invalid, but likely it's fatal anyway. We will clarify in error handling section.

### 3.5 Error Handling and Violation Semantics

The MemoryGuard system must define what happens when a safety check fails. Here we describe the error model:

- **Synchronous Traps vs. Error Codes:** For debugging and determinism, it's often better to stop a program at the exact point of error (synchronous trap) rather than let it continue with an error code it might ignore. However, abruptly killing programs makes it harder to handle recoverable errors like "out of memory". We differentiate:
- _Memory safety violations_ (bounds errors, invalid pointer use) are treated as **fatal errors** by default. The OS will terminate the offending process or raise a runtime exception. These are considered bugs that shouldn't be silently handled in normal execution.
- _Resource errors_ (out-of-memory, invalid parameters to syscalls) are reported as **return error codes**, since a well-written program might handle them (e.g., if BankAlloc fails, a program might try a smaller allocation or inform the user).

For example, an attempt to write via an OSPointer beyond its length will cause a **MemoryFault** trap. The OS prints/logs an error like "Runtime Error: Memory access out of bounds in Process X" and kills the process. On the other hand, calling BankAlloc( huge ) that cannot be satisfied simply returns a nil pointer and sets an error status indicating out-of-memory, which the program can check.

- **Runtime Exceptions:** If our Pascal variant supports exceptions or at least a structured error handling (like setjmp/longjmp or a predefined RuntimeError procedure), we could map memory errors to an exception. This would allow a user program to catch, say, an EMemoryViolation exception in a protected block, if we wanted to allow recovery. For a simpler educational approach, we might not introduce full exception handling; instead, we stop the program with an error code. The design is open to either; we lean towards simplicity: abort on memory fault.
- **Process Termination on Fault:** When a process is terminated due to a memory fault, PascalOS will:
- Free all memory held by that process.
- Close any I/O or other resources (if applicable).
- Possibly generate a core dump or debug output (for debugging in advanced scenarios).
- Mark the process as finished with a special exit code indicating it was a fault (so if another process was waiting or if this is the main program, one knows it crashed).

The termination is done in the context of the OS (via the fault handler). Because there's no hardware isolation, the OS must be careful to not be corrupted by the fault - but since we intercept the fault via our checks, this is manageable.

- **Error Codes and Reporting:** We define a small set of error codes for MemoryGuard:
- ERR_OK = 0 (no error)
- ERR_OOM = 1 (out of memory)
- ERR_INVALID_HANDLE = 2 (passed an invalid or revoked OSPointer)
- ERR_BOUNDS = 3 (out-of-bounds access attempt)
- ERR_NO_RIGHTS = 4 (violated permissions, e.g., writing to read-only)
- ERR_PROTECTION = 5 (general protection fault, maybe used if a raw pointer somehow used in user mode)

These codes might be stored in a global location (like an OS status register or memory) after a syscall. For instance, PascalOS could maintain a thread-local variable OS.errorCode that gets set on any call. User code could query it if a function returns an indicative value. For example:

buf := BankAlloc(n);  
if buf = nil then  
writeln('Allocation failed, code=', OS.GetLastError());

where GetLastError would retrieve the error code.

In many cases, though, user code might not check, and that's fine if it's fatal (e.g., MemRead out-of-bounds might just kill the process anyway).

- **Violations in Bare Metal Mode:** If a program is running in bare metal mode (like OS code or a driver) and it does something invalid (like truly out-of-bounds on a raw pointer), there is no automatic MemoryGuard intervention - it may just cause memory corruption. Bare metal is unsafe by design. However, some minimal debugging support might be present (like optional bounds-checking in debug mode, or hardware traps like if accessing an unmapped area). But since no MMU, likely it just goes wrong. PascalOS might still catch certain obvious errors (like if an OS call is made with an invalid pointer from bare metal code, it can detect that and maybe panic the OS).

The distinction is that MemoryGuard's runtime enforcement is focused on user mode. Trusted code is assumed correct or at least any errors there are system-critical.

- **System Stability:** The OS itself must be robust against user errors. A user process crashing should not crash PascalOS. This means all OS calls carefully validate inputs before use. For instance, if a pointer is invalid, the OS should not attempt to use its BankID blindly (which could be out of range or point to OS memory) - it should detect and handle gracefully (likely by killing the process). We treat these validations as part of error handling: if any OS API is given bad inputs by a process, the OS either returns an error or kills the process if it's a severe violation.

### 3.6 System Call Invocation Mechanism

As mentioned, we simulate privileged operations via software interrupts or a call gate mechanism, since the 65C816 does not have user/supervisor modes. Here is the calling convention design:

- **Software Interrupt (BRK/COP):** We reserve one of the 65C816 software interrupt vectors for OS calls. For example, we use the COP (Co-Processor) instruction, since it's not otherwise used in our system. The COP vector in the 65C816's vector table will point to the PascalOS syscall handler routine.
- **Register Convention:**
- The accumulator (A) 8-bit or 16-bit mode can be set to carry a syscall number. We will operate in 16-bit register mode typically (since our OSPointer indices might be larger than 8 bits). So let's say A (16-bit) = syscall number.
- The X and Y index registers (16-bit each) can carry additional parameters. For instance:
  - For calls like MemRead/Write that need an OSPointer and index, we could pass the pointer handle in X (low 16 bits of some representation) and Y = the index or value. If OSPointer is an index handle (like 16-bit id), then X could just hold that id. If OSPointer is a full 32-bit or 48-bit structure, we might instead pass a pointer to it in zero-page.
  - For simpler calls like Yield or Terminate, no extra parameters needed; for BankAlloc, maybe A=call#, X=low word of size, Y=high word of size (to pass a 24-bit or 32-bit size).

Because the number of parameters can vary and 65816 is limited in registers, some calls might expect the program to prepare a block of parameters in a known memory location. For example, for BankGrant, we need to pass two OSPointers and a PID and rights - too much for registers. Instead, we can set X = pointer to a parameter block in the calling process's memory (like in zero page of that process) that the OS will read. The OS knows the calling process's context so it can read from its memory safely (since no MMU, it's just memory, but OS must be careful if the addresses could point anywhere - however, we design that parameter blocks are placed in the calling process's own bank, which OS can access by switching bank registers or using long addressing).

- **Stack Convention:** The 65C816, on a BRK or COP, pushes the processor status and program counter on the stack (always the hardware stack in bank 0). We must ensure the stack is correct. Each process might use the same system stack for traps (if we run traps on a system stack) or we switch to a kernel stack in bank 0. One approach: dedicate part of bank 0 for OS stack and use a fixed stack pointer for OS routines. On COP entry, we quickly switch stack pointer to a safe location to avoid using the user's stack (which could be in a bank not accessible if DBR changes).

This is an implementation detail but can be mentioned: **On a syscall trap, the OS switches to a kernel stack in bank 0 to execute the handler, then switches back on return**. This prevents messing up user stack and ensures OS has a safe space to work.

- **Returning to User:** The OS will set the result in registers as agreed (for example, for MemRead8, the result byte in low A, for BankAlloc the pointer handle in X or a known global). It will then use the RTI (Return from Interrupt) instruction to pop back to user context. The user code resumes after the COP instruction, with registers loaded with results.
- **Direct Call Alternative:** We could have chosen to link the OS calls as library calls (like how DOS interrupts were sometimes wrapped in functions). We might still provide library stubs, but under the hood they do the COP. This indirection also eases porting if we later change mechanism.
- **Security of Syscall Mechanism:** Since there's no true privilege mode, what prevents user from jumping to arbitrary OS code? In our model, we rely on not providing any addresses of OS routines to the user. The OS code is likely in a different bank (e.g., bank 0 or F0 for ROM). The user's PBR (program bank register) is set to their code bank, so they cannot just call into bank 0 code unless they somehow set PBR to 0 and jump, which they cannot do in user mode because:
- The compiler will not generate instructions that set PBR or do long jumps to OS addresses.
- If a user tries to manufacture a far call via data (impossible without pointers).
- If user uses COP, it goes to vector which we control.

In essence, we rely on the cooperative contract. This is why threat model excludes malicious actions. If someone did find an OS routine address and executed a jump instruction to it, nothing in hardware stops them, but the language tries to make that impossible. For instance, no function pointers that could contain an OS address are given. So the syscall/trap is the only _official_ way in.

- **Software Interrupt Numbers:** We can define a set: e.g., 0x00 = Yield, 0x01 = Terminate, 0x10 = BankAlloc, 0x11 = BankFree, 0x12 = BankGrant, 0x13 = BankRevoke, 0x20 = MemRead8, 0x21 = MemWrite8, etc. This numbering can be arbitrary but should be documented. Possibly align them with some scheme (e.g., high nibble for category: 2x = memory ops, 3x = process ops, etc).

Below is a **sequence diagram** illustrating a typical memory access via a system call in PascalOS MemoryGuard:
```mermaid
sequenceDiagram  
participant UserProgram  
participant PascalOS as PascalOS Kernel  
UserProgram->>PascalOS: (COP interrupt) Request MemWrite(ptr, i, value)  
activate PascalOS  
PascalOS->>PascalOS: Validate OSPointer (exists, owned, rights)  
PascalOS->>PascalOS: Check bounds (i < Length)  
alt Valid Access  
PascalOS->>PascalOS: Perform write to \[Bank:Offset\]  
PascalOS-->>UserProgram: Return success (carry=0)  
else Violation  
PascalOS->>PascalOS: Abort operation  
PascalOS-->>UserProgram: (RTI to user) Terminate process (or raise error)  
end  
deactivate PascalOS
```
In summary, the PascalOS Memory API defines how processes allocate and share memory banks, what a safe pointer (OSPointer) contains, how user code performs reads/writes through OS-mediated calls, and how errors are handled. With this API in place, we turn to how the compiler targets it in practice.

## 4\. Compiler Lowering and Code Generation for OSPointer

The SuperPascal compiler is modified to support MemoryGuard by translating high-level pointer operations into the appropriate low-level sequence (either inline checks and instructions or OS calls). This section details how OSPointer usage is lowered, how raw pointer leakage is prevented in generated code, and how the compiler distinguishes trusted vs. untrusted code during code generation. We also describe how bank registers and memory windows are utilized to implement efficient access, accompanied by pseudocode and sample assembly snippets to illustrate the transformation.

### 4.1 Safe Memory Access Transformation

When a user program uses an OSPointer, the compiler will transform operations on it into calls to the PascalOS API or inline checks:

- **Reading from an OSPointer:** Consider an assignment x := p\[i\] where p: OSPointer\[T\] and x: T. The compiler will generate code roughly equivalent to:
- // Pseudocode for x := p\[i\]  
    if i &lt; 0 or i &gt;= p.Length then  
    raise BoundsError; // or call OS to handle error  
    else  
    x := OS_MemRead(p, i);
- where OS_MemRead is a placeholder for the mechanism to read. We have options:
- **OS Call method:** The compiler emits a COP syscall to perform the read (e.g., load registers A with code for MemRead16 if T is 2 bytes, X/Y with pointer and index, then COP, result in A or a register, move to x).
- **Inline method:** The compiler knows the bank and base from the pointer (since pointer is a structured value). It could emit assembly to do the read directly: load Y with index, set DBR (Data Bank Register) to p.BankID, then do an LDA \[base+Y\] (taking into account maybe long addressing mode). It will need to ensure DBR is restored if it was using something else.

In our design, to keep things simple and uniform, we assume the compiler uses OS calls for most pointer operations. This centralizes the check in the OS, at the cost of performance. However, one could imagine an optimization where small loops are inlined. For now: - The first version of the compiler will transform p\[i\] into a call to a runtime library function that wraps the COP syscall for MemRead. That runtime call will handle passing the pointer and index via registers and invoking the trap. - Example: x := p\[i\] (where T = Integer, 16-bit) could become:

```asm
; assume p is in zero page memory for fast access  
LDY i ; Y = index (assuming i is a 16-bit index)  
LDA p.Length ; compare i with Length  
CMP Y ; (actually need to compare properly 16-bit, do high byte too)  
BCS OOB_error ; if i >= Length, branch to out-of-bounds handler  
; bounds ok:  
LDA #SYS_MEMREAD16 ; load syscall number for 16-bit read  
XBA ; (perhaps use 16-bit A, or need 8-bit? Might put in 8-bit A low)  
LDX p.HandleLow ; X = low part of OSPointer handle (or base address pointer)  
LDY p.HandleHigh ; Y = high part (or index, if not passed directly)  
COP #\$FF ; trigger OS call (we might use immediate value to differentiate syscalls, details omitted)  
; On return, let's say A has the 16-bit result  
ST A, x ; store result into x
```

The above is conceptual; actual implementation depends on how exactly we pass the pointer. If pointer is an index handle, LDX could load that index, and OS knows the rest.

- If using inline without OS call:
```asm
    LDY #i  
    CPY p.LengthLo ; compare low word  
    LDA p.LengthHi  
    SBC p.LengthHi ; etc. If out of bounds, jump to error handling  
    LDA p.Base ; base offset low  
    CLC  
    ADC Y ; add index \* sizeof(T). If T is larger, do ADC with scaled index or use X as offset if needed.  
    TAX ; put effective offset in X  
    LDA p.BankID  
    PHB ; push current Data Bank  
    PLB ; set Data Bank to p.BankID  
    LDA \[X\] ; load data from \[Bank:offset\] using X  
    PHA ; save result  
    PLB ; restore old Data Bank  
    PLA  
    STA x ; store to x
```

- This shows how the compiler could directly manipulate the bank register to get the value. This approach is faster (no trap overhead) but requires the compiler to generate more code and deal with bank switching carefully. It also must ensure interrupts or other code don't assume DBR constant (but since in user mode, maybe OS or interrupts won't run, or we disable interrupts in that tiny window? It complicates it a bit).

Initially, we favor the OS call approach for simplicity. In a later, optimized version, we might implement inline expansions for performance-critical cases (like tight loops doing lots of pointer accesses could be recognized and optimized).

- **Writing to an OSPointer:** Similarly, 
```pascal
p\[i\] := x (with p: OSPointer\[T\]) is compiled as:
```
- if i &lt; 0 or i &gt;= p.Length then raise BoundsError;  
    OS_MemWrite(p, i, x);
- The MemWrite call will also enforce that p has write permission. The compiler itself might not know if p is writable (though typically it is, unless we implement const memory handles). So it will always call the OS which checks. The generated code might look like a stub that loads registers and calls COP with a MemWrite code. The OS will return a status (maybe carry flag or a register). The compiler could ignore the status if we decide violations trap anyway. Or it could check and handle it (but likely not needed for a single assignment).
- **Pointer arithmetic attempts:** Since user code cannot do p + 1, we don't have to compile such. If they attempted to misuse indexing like p\[i+j\] it's fine, it just compiles as two additions for the index then same logic. The key is they cannot form a new pointer variable by arithmetic. So no lowering needed for that scenario.
- **Pointer comparison:** If we allow comparing OSPointer values (perhaps for equality to check if two handles refer to the same region), the compiler can implement if p = q then ... by comparing the internal fields (e.g., BankID, Base, Length must all match for two capabilities to be equal). Most likely we define OSPointer equality as "points to the exact same allocation". If pointer handles are indices, equality is just compare the index (and maybe generation). We'll implement that as needed - possibly an OS call if we worry about stale pointers (like OS might say a pointer equals another only if both currently valid and same ref). But that's a minor detail.
- **Subroutine calls with pointer parameters:** If a user function takes an OSPointer\[T\] as parameter, the compiler passes it by value (since it's a small record or handle). The callee can use it normally with indexing. No special handling besides it being an opaque type.
- **Example Lowering:** For concreteness, consider a small code snippet and how it lowers:
```pascal
    var p: OSPointer\[Byte\];  
    i: Integer;  
    b: Byte;  
    begin  
    p := BankAlloc(100); // allocate 100 bytes, returns OSPointer  
    p\[10\] := \$FF; // write 0xFF at offset 10  
    b := p\[10\]; // read it back into b  
    BankFree(p);  
    end;
```
- Lowering might produce (in pseudo-assembly):
```asm ; p := BankAlloc(100)  
    LDA #SYS_BANKALLOC  
    LDX #100 ; low part of size  
    LDY #0 ; high part of size (if 100 fits in 16-bit, Y=0)  
    COP ; call OS  
    ; OS returns pointer in some registers or memory. Assume it returns in a global pointer struct for p.  
    STZ p.BankID ; clear p (placeholder, actually OS would fill p via a known area)  
    ; Actually, likely the OS routine will directly store the new pointer in the variable p via known pointer.  
    <br/>; p\[10\] := \$FF  
    LDY #10  
    LDA #\$FF  
    LDX p.HandleLow ; assume p handle low part  
    LDY p.HandleHigh ; Y now overwritten, so use another reg for index, slight adjust: maybe pass index in A and value in another? Or use a param block:  
    ; Better: prepare param block:  
    STY Param.index ; store 10 in Param  
    STA Param.value ; store \$FF in Param  
    LDA p.HandleLow  
    STA Param.ptrLo  
    LDA p.HandleHigh  
    STA Param.ptrHi  
    LDA #SYS_MEMWRITE8  
    LDX #<Param ; X = low address of param block  
    LDY #>Param ; Y = high address (bank) of param (likely within process memory, which OS will access accordingly)  
    COP  
    ; (Check carry or result if needed)  
    <br/>; b := p\[10\]  
    LDY #10  
    LDA p.HandleLow  
    STA Param.ptrLo  
    LDA p.HandleHigh  
    STA Param.ptrHi  
    STY Param.index ; Y had 10  
    LDA #SYS_MEMREAD8  
    LDX #<Param  
    LDY #>Param  
    COP  
    ; On return, let's say A holds the byte  
    STA b  
    <br/>; BankFree(p)  
    LDA p.HandleLow  
    STA Param.ptrLo  
    LDA p.HandleHigh  
    STA Param.ptrHi  
    LDA #SYS_BANKFREE  
    LDX #<Param  
    LDY #>Param  
    COP  
    ; maybe carry set if error (like double free), which we ignore here.
```
- This is one possible calling convention. It shows that for each call we prepared a small parameter block. We might allocate a fixed ZP (zero page) block for parameters to avoid repeatedly computing addresses.

While verbose, the above ensures the OS gets all it needs. In optimization, the compiler could also place certain parameters in registers directly as much as possible to reduce memory usage.

### 4.2 Preventing Raw Pointer Leakage

One of the compiler's critical responsibilities is to ensure that **no raw pointer or unchecked address escapes into user code** when compiled in user mode. This involves both language rule enforcement (as in section 2.4) and being careful in code generation.

**Avoiding Raw Addresses in User Context:** - The compiler will never generate an instruction that uses an absolute address outside the process's own memory for user mode code, except via an OS call. For example, it won't emit LDA \$00FF0000 (a 24-bit absolute load to some OS memory) in user code. All such needs are delegated to OS. - If the user calls a library function that internally uses raw pointers, that function is compiled in trusted mode and likely resides in the OS or a special segment. The user code's view is just a normal call. The compiler ensures that such calls are handled like black boxes (no inlining of raw pointer manipulations into user code). - The compiler _does not expose addresses of sensitive data_. For instance, the address of the OS call table or kernel data are never inserted into user code. If an address constant from a trusted unit is needed in user mode, the compiler will instead call an OS routine to retrieve or use it. e.g., a constant hardware register address might be hidden behind an OS pointer given to user rather than compiling it directly.

**Temporal safety (Use-after-free):** The compiler itself cannot fully prevent use-after-free; that's a runtime matter. But it can make it less likely for mistakes: - After a BankFree(p), if the language allows, we could automatically set p to nil (zero out the handle) so that further use will likely trigger an error (since nil is recognizable by OS). In Pascal, if p is a value, and BankFree is a procedure, it doesn't automatically nil it. We could provide BankFree as a function returning nil, e.g. p := BankFree(p), which assigns nil to p (clever, but maybe too implicit). Alternatively, simply document that after free, the pointer shouldn't be used. - The compiler might issue a warning if it detects a variable is used after being freed (though that analysis is limited).

**Pointer conversions:** In user mode, the compiler will reject any attempt to bypass type safety: - If someone tries to abuse variant records or absolute addressing of variables, those features can be restricted. For example, Pascal's absolute keyword (to overlay variables) could be disabled in user mode to stop someone from aliasing an OSPointer with a raw pointer representation. - If the user tries to use system calls incorrectly (like passing a manipulated pointer to MemRead), the OS will catch it. But the compiler could also enforce types: e.g., MemRead expects an OSPointer param, so you can't call MemRead with a random integer.

**Trusted Functions and Leakage:** Suppose there's a trusted function that returns an address (for instance, an OS call that returns a raw address of a hardware register). If such existed, it would break the model by giving user a raw pointer. We ensure the API design doesn't do that - instead it would return an OSPointer to that hardware register (maybe as OSPointer\[Byte\] of length 1). The compiler will treat that like any other OSPointer, which is fine. Therefore, the API design and compiler enforcement go hand-in-hand to avoid leaks.

**Inline Assembly Removal:** We have disabled inline assembly in user mode, so user cannot manually output machine code that, say, loads a bank register or accesses memory arbitrarily.

**Code Generation in Mixed Modules:** If a module is compiled in trusted mode (like part of OS) but linked into a user program, how to prevent misuse? The model is that such mixing doesn't happen arbitrarily. We may decide that user programs can only link against an approved set of library interfaces that are designed for user mode. If a library has two parts (safe interface + unsafe implementation), the unsafe part is not directly linked in user space, it runs in OS context or has been vetted. - The compiler or linker might enforce that certain object modules compiled with BAREMETAL are only linkable by the OS build, not by user builds. - Another approach: capabilities: require that any routine compiled with BAREMETAL that we allow in user space must not expose its raw pointer usage. The burden is on the library developer.

In summary, the compiler ensures that when building user mode programs, the generated code has _no direct memory instructions_ outside its allocated memory and does _no pointer manipulation_ that isn't checked. All potentially dangerous operations are funneled through controlled channels (calls or checks), thus preventing the user from gaining access to raw addresses or to memory outside their rights.

### 4.3 Trusted vs. User Unit Compilation

We have essentially two "worlds" of compilation. The compiler may have a mode switch or separate profiles: - **User Mode Compilation:** default, safe subset, no raw pointers or assembly. It links against the PascalOS API stubs rather than direct hardware. It possibly inserts extra runtime checks for arrays and such (to be safe). - **Trusted/Kernel Compilation:** an unrestricted mode with access to hardware and raw pointers, used for OS and low-level libraries.

The build system likely invokes the compiler with different flags for different code. For example, the OS might be built with -kernel flag enabling certain segments of code or including special units.

**How the Compiler Separates Code:** - Via the {\$MODE BAREMETAL} directive. When the parser sees this at the top of a unit, it toggles an internal flag that allows ^ pointers, etc. If absent, those syntaxes produce errors. - Possibly via separate compiler binaries or config files (less likely, we prefer one compiler that can do both via option). - The compiler might also define a symbol for user mode vs kernel mode which can be used in conditional compilation sections if needed.

**Library Interface Considerations:** Some library units might have an interface part compiled in user mode (for user to include) but an implementation part compiled in kernel mode. How to manage that? One way: - Provide a clean interface with only safe constructs. The implementation could actually be separate in OS and the interface functions are basically wrappers that call syscalls or OS internal functions. - Alternatively, mark certain procedures as "system" such that the compiler knows calls to them should be treated specially (like not inlined, and maybe they do a trap).

**Example:** A Graphics unit might have a procedure PlotPixel(x, y, color: Byte). The implementation might directly poke the video memory. If it's compiled in bare mode, it uses a raw pointer to video memory. If we link that into user program, then user program has raw memory instructions (though inside that function). But as long as the function is provided in a compiled form and the user can't modify it, is it a violation? Possibly not, since it's analogous to a system call but inlined. However, if the user does something unintended like passing invalid values that cause it to write out of screen bounds, that library function might misbehave (so it should do its own checks). But crucially, a user could not repurpose that pointer beyond the function's scope. So it might be acceptable.

We likely avoid this complexity by simply making such functions OS calls as well. e.g., an OS call for PlotPixel that does the raw memory write in OS context. That's simplest to ensure all raw writes happen in OS context.

So, the **two-tier toolchain** strategy is: - For system-level code (PascalOS, drivers), programmers have the freedom (and responsibility) to use raw pointers and assembly as needed. - For application code, programmers are constrained but also protected by the compiler/OS.

We document this explicitly so there's no confusion: The compiler's user mode is like a sandboxed subset of Pascal. The existence of a "trusted mode" is not something normal students use unless they are specifically working on the OS or low-level tasks.

**Memory Windows usage in Codegen:** As mentioned earlier, the compiler could leverage the 65C816's bank registers: - **Direct Page relocation:** The 65C816 allows the zero-page (direct page) base to be moved (DP register). PascalOS might use this to situate the process's global or frequently accessed data conveniently. Possibly each process could have its direct page set to the start of its data segment for quick access to its global variables by 8-bit addresses. That's an optimization not directly related to memory protection, but good for performance. - **Stack in Bank0:** The 65C816 stack pointer always refers to bank 0 in native mode (unless we use stack relative modes with a different direct page, but normally it's fixed to bank 0). This means all processes share a single stack memory region in bank 0 _unless_ we change the definition by software. Actually, the 65816 has only one stack pointer register S, which points into bank 0. So by hardware, all stacks are in bank 0. To isolate stacks, PascalOS could allocate a portion of bank 0 for each process's stack and change the S register on context switch (which it would do anyway). But one process could potentially overflow its stack into another's since they're in same bank. MemoryGuard doesn't directly prevent that beyond normal Pascal stack overflow checks (if any). We can mitigate by: - Reserving distinct ranges in bank 0 for each process's stack and maybe putting guard gaps (unused space) between them. If a stack grows beyond its limit, hopefully it hits a guard region that triggers some fault (not hardware-enforced, but maybe a known pattern or hitting an unmapped IO region in bank 0 could cause something). - The compiler can also insert a stack limit check at entry of functions (like comparing SP with a limit in a global var). If we set up each process's stack with a limit value, we could catch overflow in software (this is an optional feature, but could be done).

This stack issue is a side channel: it's part of memory safety but not OSPointer-related. We mention it in threat model perhaps (MemoryGuard doesn't fully guard against stack overflow corruption due to hardware limits, but we take some measures).

- **Code bank (PBR):** Each process's code runs in its own bank or banks. The compiler and linker need to locate code such that it doesn't conflict. If a program is larger than 64KB, it might have to use multiple code banks (rare in our educational context, but possible for large games). That complicates calls (far calls needed). But okay, that's a known problem in segmented architectures.
- **Relocation of pointers:** If the OS moves memory banks (unlikely, since no MMU, memory locations are fixed unless we swap banks out via hardware registers in a custom way), the OSPointer values would need updating. We currently assume no dynamic relocation of physical memory - once allocated, a bank stays at a fixed address.

**Summation:** The compiler effectively produces two kinds of binaries. When producing user programs, it ensures all memory accesses are either within the same bank (for normal variables/stack) or go through the OS for other banks. When producing system binaries, it can produce cross-bank accesses freely. This separation is absolute and maintained by compile-time flags and careful linking.

### 4.4 Using Bank Registers and Memory Windows

This section covers how the compiler might use the 65C816's bank switching capabilities to implement memory accesses efficiently:

- **Data Bank Register (DBR):** The DBR is automatically used for direct addressing of data in assembly instructions that don't specify a bank (e.g., LDA \$1234 uses DBR for the bank). PascalOS can set DBR to the base bank of the process's data. For instance, if process 1 uses bank \$01 for its static data and heap, the OS will set DBR=\$01 when running that process. This way, any normal variable access in the code (like a global or local) which the compiler addresses by a 16-bit address will be in bank \$01 by default. This is good because it confines the default data accesses to the process's own memory.
- If the process has multiple data banks, the compiler has to handle that. Perhaps a large heap allocation could be in bank \$02, but the program can only access it via an OSPointer (which will involve possibly temporarily changing DBR to \$02 for that access if doing inline).
- The stack is in bank 0 due to hardware, so local variables on stack are actually in bank 0. That means without an MMU, a bug in one process that underflows its stack could theoretically write into another's stack if adjacent. We'll discuss that in threat model. The compiler can't change that bank for stack, it's fixed.
- **Program Bank Register (PBR):** This register holds the bank of the currently executing code (the program counter is effectively 24-bit via PBR:PC). Each process's code resides in some bank(s). The OS loads PBR accordingly on context switch (which is done simply by JML or setting K register on RTI). The user process cannot change PBR itself except by doing far calls (JSR to a long address) which it typically wouldn't unless calling its own routines in other banks. So normally, the process executes in its own code bank. It can't easily execute code from another bank because it has no pointers to those addresses (unless it had an OSPointer with exec permission and some mechanism to call through it, which we do not provide to user).
- **Moving Data Between Banks:** If the compiler chooses not to use OS calls for every cross-bank data access, it might do something like:
- Save current DBR (push to stack or a scratch reg),
- Load DBR with target bank,
- Access memory (via direct or indexed addressing),
- Restore DBR.

This is what the pseudo-assembly earlier in 4.1 showed. This approach is viable for isolated accesses. But if a loop is accessing a large array (all in one bank), constantly switching DBR each iteration is inefficient. In such cases, maybe it's better to do one OS call to copy the whole array or a chunk. Or, if performance is key, allow temporarily setting DBR once and doing multiple accesses, then restoring it. But one must ensure no interruption or other memory accesses intermix incorrectly.

Possibly the compiler could detect sequences and optimize, but that's advanced. Given the educational context, clarity and correctness trump raw speed for now.

- **Memory "Window":** Some 8-bit systems with banked memory have the concept of a window where you map a bank into a certain address range. The 65C816 doesn't need that to see different banks (it has full addressing), but if physical memory is smaller and reused by switching, that's hardware-specific. If our hardware had, say, only 512KB physical and reused banks by mapping them into a window in bank \$01 (like some schemes do), the OS would have to manage that. We won't dive deep, as the question suggests the existence of a banked window but not specifics. Possibly the example memory map in Introduction shows specific windows (like \$012000-\$013FFF for extended RAM with 8KB pages via PIA control[\[5\]](https://65xx.unet.bz/mb01/map16.php#:~:text=%24012000%20%24013FFF%20RAM%2FExtended%20RAM%20Window,Full%20available%20for%20any%20purpose)). That suggests maybe a smaller chunk mapping. If that's part of our hardware, the OS memory calls (BankAlloc etc.) would include toggling those control registers. From a compiler perspective, that's transparent - it just does calls.

If a memory window register must be set for a given bank to be accessible in CPU's address space, the OS might do that contextually. For instance, maybe only one extra bank can be "visible" at a time through a window. The OS could switch the window to the bank needed each time a different memory region is accessed (which is similar to switching DBR, but at hardware mapping level). This would slow things down but is manageable if not too frequent.

Given no details, we assume a simpler model: full 16MB present or sequential banks.

- **Interrupt Handling and Banks:** If an interrupt (like a timer or input) occurs while DBR is changed by user code or while in user memory, the interrupt handler (part of OS in bank0 perhaps) might get wrong DBR. Ideally, on interrupt entry, OS should set DBR to 0 or its own as part of prologue. The 65C816's interrupt mechanism will not change DBR automatically, only PBR to vector's bank (if vector is in FFFE0-FFFE2 or similar high mem). So OS must be mindful: the user could have left DBR as something when it yields or gets interrupted. OS should explicitly set DBR to bank0 (kernel data) during its execution. We likely do that on context switch: when entering OS (via COP or IRQ), first instruction sets DBR to 0 (where OS data is).

The compiler doesn't handle that, the OS code does.

**Putting it together:** The code generation ensures that: - Regular accesses (local and global variables) use direct addressing relative to fixed known banks (0 for stack, or DBR for statics). - OSPointer accesses either go through OS calls or use explicit bank switching sequence around the actual load/store. - The generated code around OS calls follows the calling convention established (put args in regs/memory, do COP). - The compiler aligns data and chooses addressing modes to minimize overhead. E.g., put as much important data in direct page (which could be relocated per process) to speed up access and implicitly confine addresses (since DP offset is combined with DBR, actually DP always uses bank 0 if not changed? Wait, direct page always uses bank 0 by default, but 65816 allows DP to be moved within bank 0 only? Actually D register is 16-bit, its high byte is bank, low is base offset in bank 0? Need recall: The direct page register allows the base of zero page to be moved anywhere in bank 0, not to another bank. So direct page always resides in bank 0.)

That means any variable the compiler puts in "zero page" is actually in bank 0, which is global. That is unfortunate from isolation perspective: if two processes both use ZP extensively, they are actually using the same memory area in bank0 (just different addresses allocated by OS per process). Possibly OS gives each process a unique chunk of ZP via the D register offset (the D register sets the base address in bank0 that instructions using direct page will reference). Yes, the D register can offset zero page addressing by up to 64KB (so direct page can start at any address in bank0, not necessarily at 0x0000). So OS could allocate 256 bytes of bank0 to each process as "its zero page" and set D accordingly on context switch. Then the user's zero-page variables actually map to different physical addresses for different processes, isolating them. This is a clever trick to isolate the fast-access variables.

We'll mention this: **PascalOS uses the 65C816 direct page register (D) to give each process a private zero-page area** for its frequently used variables. This is an enhancement where the OS sets D to point to that process's zero page slot in bank 0. That way, instructions using direct addressing only operate within that slot.

- **Pseudocode IR for Lowering Example:** To fulfill the requirement, let's present a minimal IR-like sequence for a pointer access: For p\[i\] := x (with p: OSPointer\[T\]):
```Pseudocode 
- IR:  
    t_index := i (ensure i in a register or temp)  
    t_ptr := p (the pointer handle)  
    if t_index >= t_ptr.length:  
    call runtime_error("BoundsError")  
    t_addr := t_ptr.base + (t_index \* sizeof(T))  
    t_bank := t_ptr.bank  
    // Now perform memory write  
    save_reg := DBR  
    DBR := t_bank  
    MEM\[ t_addr \] := x // assuming x is in a register matching size T  
    DBR := save_reg
- This IR shows the logic with an inline approach. If using OS call:
- if i >= p.length: trap BoundsError  
    syscall MemWrite, (p.handle, i, x)
- Where p.handle encapsulates bank, base, etc.
```
We can also illustrate how the compiler deals with an ordinary array vs an OSPointer array:
```Pseudocode 
var arr: array\[0..9\] of Byte;  
p: OSPointer\[Byte\];  
j: Integer;  
...  
arr\[j\] := 1; // compiled with built-in range check if {\$R+}  
p\[j\] := 1; // compiled with explicit MemoryGuard check and call

The arr case likely becomes:

if j > 9 then runtime_error("Range check error")  
else MEM\[arr_base + j\] := 1 ; (arr_base known at compile time or a register)
```
The p case as above with bank switching or call.

### 4.5 Pseudocode for OSPointer Access Lowering

We now provide a final pseudocode example that captures the lowering rules in a concise form, demonstrating the transformation of user code to low-level operations. This pseudocode can be seen as an intermediate representation that the compiler might use:

- **Lowering rule for assignment y := p\[i\]:**
```Pseudocode 
// High-level: y := p\[i\]  
def load_OSPointer_element(target_var, pointer_var, index_expr):  
// Evaluate index and pointer (assuming side-effect free here)  
idx = evaluate(index_expr)  
cap = pointer_var // cap is a structure with (bank, base, length, rights)  
// Bounds check  
if idx &lt; 0 or idx &gt;= cap.length:  
trap("BoundsError") // or call OS to raise error/terminate  
// Permission check (read)  
if !(cap.rights & READ):  
trap("ReadAccessError")  
// Compute physical address  
phys_addr = (cap.bank << 16) | (cap.base + idx \* sizeof(cap.T))  
// Perform the load  
target_var = MEM\[phys_addr\] // fetch from memory (one or two bytes depending on type T)
```
- **Lowering rule for assignment p\[i\] := y:**
```Pseudocode 
def store_OSPointer_element(pointer_var, index_expr, value_expr):  
idx = evaluate(index_expr)  
val = evaluate(value_expr)  
cap = pointer_var  
if idx &lt; 0 or idx &gt;= cap.length:  
trap("BoundsError")  
if !(cap.rights & WRITE):  
trap("WriteAccessError")  
phys_addr = (cap.bank << 16) | (cap.base + idx \* sizeof(cap.T))  
MEM\[phys_addr\] = val // store value to memory
```
These pseudocode functions illustrate the logic inserted. In actual compiled form: - The trap("BoundsError") would be compiled to a branch to a runtime error handler or an OS call that terminates the process. - The memory access MEM\[...\] would either compile to an actual machine instruction using the bank register or become a call to a routine that does it (depending on strategy).

**Example combined flow:**

Suppose we have:
```Pseudocode 
p: OSPointer\[Integer\]; { length = L elements }  
for j := 0 to L-1 do  
sum := sum + p\[j\];

At a high level, the compiler might translate this to IR like:

for j in 0..L-1:  
if j >= p.length: trap("BoundsError") // (could omit due to loop bounds known, but let's say not optimized)  
if !(p.rights & READ): trap("ReadAccessError")  
addr = p.base + j\*2  
bank = p.bank  
// Inline assembly:  
push(DBR)  
DBR = bank  
temp = MEM\[addr\] + (MEM\[addr+1\] << 8) // 16-bit load  
pop(DBR)  
sum = sum + temp
```
This shows how in a loop scenario, repeating push/pop each iteration is inefficient. The compiler could hoist push(DBR) out of the loop if it knows p.bank stays same (which it does), set DBR once, loop doing direct indexed accesses (with X or Y indexing through the bank), then restore DBR. That's a possible optimization:
```Pseudocode 
push(DBR)  
DBR = p.bank  
for j in 0..L-1:  
if j >= p.length: trap(...) // (we could omit if we trust L-1 is safe by loop design)  
temp = MEM\[p.base + j\*2\]\_16bit  
sum += temp  
pop(DBR)
```
But such micro-optimizations aside, the general lowering logic remains as specified by the pseudocode.

The compiler's correctness is paramount: it must ensure every use of OSPointer translates to the above pattern, leaving no gaps.

Finally, after ensuring the design of language, OS, and compiler, we can demonstrate some concrete examples of usage.

## 5\. Example SuperPascal Code (Bare Metal vs PascalOS)

In this section, we present side-by-side examples of code in bare metal mode (using raw pointers with no safety net) versus code in PascalOS user mode (using OSPointer and safe APIs). We also show how one would allocate memory and handle errors, and what happens in case of a violation.

Each example is annotated to highlight how MemoryGuard changes the programming model.

### 5.1 Bare Metal Example - Direct Hardware Access with Raw Pointers

_Scenario:_ Toggling an LED at a memory-mapped I/O address and filling a buffer in memory (without protection).
```pascal
{\$MODE BAREMETAL}  
program BareMetalDemo;  
const  
LED_PORT_ADDR = \$00FD20; { hypothetical memory-mapped I/O port for an LED }  
BUFFER_START = \$020000; { assume buffer at bank \$02 physical start }  
var  
ledPort: ^Byte;  
buf: ^Byte;  
i: Integer;  
begin  
ledPort := Ptr(LED_PORT_ADDR); { obtain raw pointer to LED port }  
buf := Ptr(BUFFER_START); { raw pointer to buffer in bank \$02 }  
ledPort^ := 1; { turn on LED (write directly to I/O) }  
for i := 0 to 65535 do begin { fill 64KB buffer with a pattern }  
buf^ := i mod 256; { write byte pattern }  
Inc(buf); { pointer arithmetic: move to next byte }  
end;  
ledPort^ := 0; { turn off LED }  
end.
```
**Explanation (Bare Metal):** In this raw mode program, we directly use Ptr() to convert numeric addresses to pointers. ledPort points to a hardware register (within bank 0's I/O space, e.g., \$00FD20), and we write 1 to it to turn on an LED. Then we set buf to the start of a buffer in bank \$02 and proceed to write 65536 bytes (one full bank) with a repeating pattern. We use Inc(buf) to move the pointer (this is allowed in bare metal mode; it's essentially pointer arithmetic). There are **no checks** here: if the buffer size was smaller or if we miscomputed addresses, this code could write to unintended memory or device registers. If i looped beyond 65535, it would wrap around and buf would overflow into the next bank, corrupting data. Bare metal programming gives complete control and requires caution.

### 5.2 PascalOS Example - Safe Memory Access with OSPointer

_Scenario:_ The equivalent actions in a PascalOS managed program, using safe pointers and OS services.
```pascal
program UserModeDemo;  
import PascalOS; { assume this provides OSPointer, BankAlloc, etc. }  
var  
led: OSPointer\[Byte\];  
buf: OSPointer\[Byte\];  
i: Integer;  
begin  
led := PascalOS.MapIO(5);  
{ Request a handle to IO region 5 (hypothetical: LED port),  
returns an OSPointer\[Byte\] of length 1 with write permission. }  
buf := BankAlloc(65536);  
if buf = nil then begin  
WriteLn('Error: Out of memory!');  
Halt(1);  
end;  
<br/>led\[0\] := 1; { turn on LED via safe pointer (index 0 of length-1 region) }  
for i := 0 to 65535 do begin  
buf\[i\] := i mod 256; { safe buffered write; will be checked each iteration }  
end;  
led\[0\] := 0; { turn off LED }  
<br/>BankFree(buf);  
end.
```
**Explanation (User Mode):** Here led and buf are OSPointers. We obtain led by calling an OS function MapIO(5) (the specifics of this are hypothetical - perhaps the OS has a function to get handles to device registers by index). The OS returns an OSPointer\[Byte\] representing the LED port; it likely has length = 1 and is writeable. We allocate buf by calling BankAlloc(65536) (which requests 64KB). We check if buf is nil to handle out-of-memory (in a small system, if no bank was free, this would catch it). Assuming success, buf now points to a zeroed 64KB memory region.

We then write to led\[0\] to turn on the LED. Under the hood, this triggers a check that index 0 is within bounds (length is 1, so 0 is valid) and that led has write permission. Then the OS writes to the actual LED port address. Next, we loop from 0 to 65535 writing into buf. For each buf\[i\] := ..., the compiler/OS will perform a bounds check (i must be < 65536). Here, since the loop exactly matches the buffer size, all indices are valid. If our loop went to 70000, the moment i becomes 65536, a bounds check would fail and likely raise a runtime error or kill the program - thus preventing overflow. The OS pointer ensures we cannot write beyond the allocated buffer or into another bank. After the loop, we turn off the LED and free the buffer. BankFree(buf) informs the OS we're done; the OS will zero out the memory and reclaim the bank.

Comparing to the bare metal version: the logic is similar, but now every memory access is controlled. The cost is some overhead on each pointer access (for checking) and possibly slower execution due to traps. The benefit is robustness: in user mode, the buffer loop could never corrupt memory outside the buffer. If an indexing bug occurred, the program would be stopped with an error rather than silently writing wrong memory.

### 5.3 Bank Allocation and Safe Buffer Usage Example

Now let's show a more elaborate example where a function is used to fill an allocated buffer and handle errors. This demonstrates typical usage patterns.
```pascal
program BufferDemo;  
import PascalOS;  
var  
buf: OSPointer\[Integer\];  
i, n: Integer;  
<br/>procedure FillBuffer(p: OSPointer\[Integer\]; len: Integer; value: Integer);  
var j: Integer;  
begin  
for j := 0 to len-1 do  
p\[j\] := value; { fill each element with the given value }  
end;  
<br/>begin  
Write('How many integers to allocate? ');  
ReadLn(n);  
buf := BankAlloc(n \* SizeOf(Integer));  
if buf = nil then begin  
WriteLn('Allocation failed.');  
Halt(1);  
end;  
FillBuffer(buf, n, 42);  
{ At this point, buf\[0..n-1\] are all 42. }  
<br/>{ Deliberate violation: attempt to access out of bounds }  
WriteLn('The next line will attempt an out-of-range access...');  
WriteLn('buf\[', n, '\] = ', buf\[n\]); { this index is invalid }  
<br/>BankFree(buf);  
end.
```
**Explanation:** We ask the user for a number n, allocate a buffer for n integers, and then use a procedure FillBuffer to set all elements to 42. In FillBuffer, the parameter p is an OSPointer\[Integer\] and we use it as an array inside the loop. The compiler will insert checks in that loop to ensure 0 <= j < len (where len is passed as the known length). If len correctly matches the allocated size n, all those accesses are valid. If we accidentally passed a len larger than allocated, some iteration would trigger a bounds error - but here we use it properly.

After filling, we intentionally illustrate a violation: accessing buf\[n\] (which is one past the last element) and printing it. At runtime, this line will cause a bounds check failure because valid indices are 0..n-1. The OS will likely intercept this buf\[n\] access. Depending on implementation, it might raise an exception or immediately terminate the program. In our design, it would terminate execution before WriteLn can actually output a value. For demonstration, one could imagine the runtime prints something like "**Runtime Error: Memory access out of bounds at index n**" and halts. The BankFree(buf) would then not be reached (if the process is killed). If exceptions were available, that line could raise and be caught, but in this simple program we did not wrap it, so it just shows what a violation would do.

Thus, this example shows normal usage (which works safely) and an erroneous usage (which MemoryGuard catches to prevent harm).

### 5.4 Out-of-Bounds Access Violation Example

To explicitly show the behavior on violation, consider a smaller self-contained program:
```pascal
program ViolationDemo;  
import PascalOS;  
var  
p: OSPointer\[Byte\];  
begin  
p := BankAlloc(10);  
WriteLn('Allocated 10 bytes.');  
WriteLn('Attempting to write beyond allocation...');  
p\[12\] := 7; { this is out of bounds, since valid indices 0-9 }  
WriteLn('This line will not be reached if MemoryGuard works.');  
BankFree(p);  
end.
```
**Expected Behavior:** The write p\[12\] := 7 is invalid. When the program runs: - It will successfully allocate 10 bytes (probably in a bank). - When it tries p\[12\] := 7, the compiler/OS check sees index 12 >= length 10, and triggers the violation mechanism. MemoryGuard will likely output an error message or signal. If implemented as a fatal error, the program will be terminated immediately. Thus, "This line will not be reached..." indeed won't be reached, demonstrating that the out-of-bounds write was prevented. The OS would reclaim p upon process termination automatically, so the explicit BankFree(p) is moot in this scenario (it wouldn't run).

In a classroom or debug environment, PascalOS might print something like:

MemoryGuard Violation: Write to address \[Bank X, Offset Y\] outside allowed range. Process aborted.

This feedback helps the student identify the bug (using index 12 when only 10 bytes allocated).

Through these examples, we see the contrast: bare metal code can do anything (and thus can fail spectacularly if misused), whereas PascalOS MemoryGuard imposes constraints that prevent common errors, at the expense of requiring use of its APIs and some performance overhead.

## 6\. Threat Model and Guarantees

In designing PascalOS MemoryGuard, it is crucial to articulate what security and safety assumptions we are making, what kinds of issues the system is intended to prevent, and what is explicitly _out of scope_. This section lays out the threat model and the guarantees provided by MemoryGuard, as well as its limitations. It also discusses why this model is appropriate given our constraints, and reviews alternative approaches considered and why they were not chosen.

### 6.1 What MemoryGuard Protects Against

MemoryGuard is primarily aimed at **preventing accidental memory errors** in an educational setting. The guarantees it provides include:

- **Spatial Memory Safety:** A user-mode program cannot read or write memory outside of the regions explicitly allocated to it by the OS. All pointer accesses in user mode are checked against bounds. Buffer overflows and underflows are caught and do not overwrite other data. For example, writing past the end of an array allocated via BankAlloc will trigger a trap before it can corrupt anything.
- **Use-After-Free Protection:** Once memory is freed (returned to the OS), any stale OSPointer becomes invalid. If a program erroneously keeps an old pointer and tries to use it, the OS will detect that the allocation is no longer valid (either via a handle check or because that bank has been zeroed and marked free) and will prevent access. This stops use-after-free errors from causing undefined behavior or cross-contamination between processes. Essentially, MemoryGuard ensures that _dangling pointers_ in user mode are harmless - at worst, they cause a runtime error, not silent corruption.
- **Isolation Between Processes:** Each process has its own set of memory banks. One process cannot directly access another process's memory unless explicitly allowed via a shared capability (BankGrant). There is no way for a process to obtain an OSPointer to another process's memory unless the OS mediates it. Even if two processes both misbehave, they cannot intrude on each other's memory space through normal PascalOS interfaces. This isolation means a crash or bug in one student's program should not corrupt another student's program or the OS. It also means that secrets or data in one process are not visible to another by default (address space separation on a cooperative basis).
- **Prevention of Unauthorized I/O or Device Access:** In user mode, programs can only perform I/O through OS-provided pointers or syscalls. They cannot, for instance, poke an arbitrary I/O address to toggle hardware unless the OS provided a capability for that. This prevents accidental (or intentional) misuse of hardware by user programs. For instance, a user program cannot disable interrupts or remap memory hardware registers because it simply has no access to those addresses - it doesn't even know them, and if it did, it has no means to write to them without raw pointers (which it doesn't have).
- **Deterministic Behavior:** MemoryGuard contributes to making program execution more deterministic by eliminating wild writes and reads. If a program has a bug, it will consistently trap at the point of violation rather than causing random downstream effects. This is pedagogically useful - students get a clear indication of the error (like a runtime bounds error at a specific line), instead of mysterious crashes later. Also, since we don't have pre-emptive scheduling (only cooperative via yield), the execution order is more predictable, aiding reproducibility of bugs and preventing certain race conditions (though not strictly a MemoryGuard feature, it's part of the OS design).
- **Clearing of Sensitive Data:** By zeroing memory on allocation and/or free, MemoryGuard ensures that one process does not see leftover data from a previous process. This is a confidentiality measure. E.g., if Process A allocates a buffer, writes some data, then frees it and Process B allocates memory, B's memory starts cleared so it cannot recover A's old data. This also helps avoid confusing uninitialized data issues - any memory read that occurs without initialization will yield zero rather than arbitrary junk, which is easier to reason about.
- **Controlled Sharing:** If processes do share memory (via BankGrant), MemoryGuard can enforce the specified permissions. So if A grants B read-only access to a buffer, B's OSPointer to that buffer will be marked read-only; any attempt by B to write through it will be trapped. This allows safe sharing where needed (for example, a teacher's code providing a large read-only dataset to student programs, or two student threads sharing a buffer in a controlled way) without compromising overall safety.

In summary, MemoryGuard protects against the **common mistakes** in systems programming: buffer overflows, invalid pointer dereferences, memory leaks turning into crashes, etc., _as long as the code is written in high-level SuperPascal_. It turns what would be insidious memory corruption bugs into catchable errors.

### 6.2 What It Does Not Protect (Out-of-Scope Threats)

It is equally important to state what MemoryGuard is _not_ designed to handle. We explicitly do not cover:

- **Malicious or Adversarial Attacks:** If a user is deliberately trying to subvert the system (rather than just writing buggy code), MemoryGuard is not a strong security barrier. An advanced user with assembly knowledge could, for example, write machine code bytes into an allocated buffer and jump to it, potentially doing unchecked operations. Since the CPU has no privileged mode, once code is executing, it can do anything the hardware allows if it finds a way. We assume in our educational context users are not adversaries looking to exploit the system; they are cooperating by using the provided language and OS calls. If someone actively tries to break MemoryGuard (e.g., by exploiting a bug in the OS or crafting an exploit payload), the system could be compromised because there's no hardware enforcement.

Specifically, MemoryGuard doesn't stop: - Deliberate assembly insertion (though we disallow inline assembly, one could still put machine code in an array and typecast to a function pointer in a lax language, etc.). - Someone with physical access using an emulator or debugger to alter memory. - Timing or side-channel attacks (like deducing information by measuring performance or shared resource usage).

- **Hardware Attacks:** Physical memory reads/writes via hardware not going through CPU (DMA from devices, for example) are not controlled by MemoryGuard. If our system had a DMA-capable device, a malicious use of it could bypass CPU checks. Our design likely avoids giving user direct control of such features, but it's a general note: hardware-level attacks or glitches are out of scope.
- **Privilege Escalation via OS calls:** We assume the OS calls themselves are correctly implemented and do not have vulnerabilities. MemoryGuard does not protect against logic errors in the OS. For instance, if the MapIO call incorrectly granted write access to a sensitive register, MemoryGuard wouldn't magically prevent that - it's a flaw in the OS policy itself. We trust the OS code (written in trusted mode) to enforce the rules. If there's a bug in the OS that, say, frees the wrong bank or mis-validates a pointer, that could break isolation. These are not prevented by MemoryGuard; they must be eliminated by careful design and testing of PascalOS.
- **Stack Overflows and Non-heap Memory Corruption:** Our model mostly focuses on dynamic (heap) memory and explicit pointers. It does not fully prevent a process from misusing _its own_ stack or global variables in unsafe ways. For instance, a recursive function with no base case could still overflow the stack and potentially clobber adjacent data in bank 0. While we could employ some mitigations (stack limit checks, guard regions), in current scope stack overflow is not intercepted by MemoryGuard. Similarly, writing to an array on the stack is checked by Pascal's normal range checking if enabled, but if range checking is off and it's a local array, that could cause trouble. However, those errors remain process-local in effect (corrupting its own execution) and should not harm the OS or others unless extreme (maybe a stack overflow could hit OS data if not separated enough). In threat modeling, we accept that a badly programmed process can crash itself in ways MemoryGuard doesn't catch (like infinite recursion), but it still shouldn't corrupt _other processes or the OS code_.
- **Concurrent Data Races:** MemoryGuard is about memory safety, not concurrency correctness. If we later introduce parallel processes or threads that share a memory region, MemoryGuard ensures they don't step outside that region, but it doesn't prevent logical race conditions on shared data within the allowed region. Those are beyond its scope (that's a classic concurrency problem, not memory safety per se). Our threat model assumes either cooperative scheduling (so less race issues) or that concurrency issues are handled at the application level or via other synchronization primitives.
- **Denial of Service (DoS) by Resource Exhaustion:** A user program could allocate all available memory banks via BankAlloc and not free them, thereby preventing others from running or causing the system to run out of memory. MemoryGuard doesn't stop this - it's a policy matter. In an educational setting, we might accept this risk or mitigate by quotas (not in current design). Similarly, a program could forget to yield and hog the CPU in a tight loop (we rely on cooperative multitasking discipline to avoid that). These are not memory _safety_ issues but can impact system availability.
- **Attacks via Shared Channels:** If sharing is enabled (BankGrant), a malicious process could attempt to use shared memory to corrupt another process that trusts it. MemoryGuard's perspective is that once you deliberately share memory with write permission, you're allowing that possibility. We ensure the mechanics (bounds, etc.) still apply, but if Process A grants W access to B, and B writes bad data that A reads, that's intended by the share (not prevented). MemoryGuard won't stop logical errors like a producer-consumer mismatch or a sender intentionally giving bad data - it only ensures the memory accesses stay in the designated area.

To summarize, MemoryGuard does not turn our system into a high-security environment. It assumes _non-adversarial, cooperating users_ (students) and focuses on preventing accidents. It doesn't handle cases where someone is actively trying to break it or where hardware-level protections would be needed.

### 6.3 Assumptions (Educational Environment)

We make several key assumptions in our design, aligning with the context of a classroom or educational lab:

- **Users are Students, not Attackers:** The primary users are students writing programs in SuperPascal. They are assumed to follow the intended use of the language and OS. They are not attempting to write self-replicating viruses or rootkits; any "malicious" behavior would itself be an accident or curiosity rather than a concerted attack. This justifies not hardening the system against every possible exploit (which would be infeasible on this hardware anyway).
- **Controlled Software Stack:** We control the compiler and the runtime. Students are not injecting arbitrary binaries or using other compilers. This means we can rely on the compiler to enforce rules - we're not dealing with untrusted compiled code. If a program is loaded, we assume it was compiled by our SuperPascal compiler in user mode, thereby already vetted for no raw pointer usage. We do not have to sandbox binary machine code because it's not allowed/available to them.
- **Physical Access but Good Intent:** Students may have physical access to the device (if it's a kit or console), but we assume they won't use hardware debuggers or modifications to break memory rules. The threat model doesn't consider an evil actor with an oscilloscope or someone deliberately shorting address lines. We focus on logical correctness at the software level.
- **Single User or Cooperative Users:** Typically one program runs at a time or multiple programs all belonging to the teacher/student context. We are not in a multi-user environment with untrusting parties. Thus, for example, we don't consider one user trying to steal data from another user's process; the isolation is more to prevent accidental interference or to partition tasks in a project.
- **Availability of Minimal Hardware Features:** We assume the 65C816 system has some means for the OS to regain control (like timer interrupt or cooperative yield). We assume the existence of a BRK/COP interrupt for syscalls, and that hardware doesn't enforce memory protection (which it doesn't). We also assume enough RAM and the bank-switching mechanism described (the design is tuned for 16MB or a subset with banks). If actual RAM is smaller, OS must handle mapping, but from viewpoint of processes, 16MB space logically.
- **Longevity and Maintenance:** We intend this design to be maintainable for 10-20 years. This assumes that future maintainers will stick to these interfaces. The design avoids overly complex or trendy features that could become unsupported. We assume future educators or developers can read and understand this specification to extend or fix MemoryGuard without needing an MMU. (This is an assumption about environment stability, not threat, but it guides our design simplicity.)

### 6.4 Safety Guarantees and Invariants

Given the above assumptions, MemoryGuard can make strong guarantees: - **Memory Access Invariant:** At any time, for any user process, any memory address that the process can successfully read or write either: 1. belongs to that process's own allocated memory banks, or 2. was explicitly shared with it by another process with appropriate permission, or 3. is an OS-provided memory-mapped resource the process has an OSPointer for (e.g., a device region).

Any attempt to access an address outside these categories will fail (result in a trap or error). This is the core invariant: no silent out-of-bounds access.

- **Null/Invalid Pointer Invariant:** A well-defined representation of a "null" pointer (OSPointer with length 0 perhaps) will never point to valid memory. The OS will never allocate a region corresponding to the null handle. Thus if an OSPointer is uninitialized or explicitly nil, any use of it is guaranteed to fault, not access random memory. This prevents usage of uninitialized pointer variables from doing harm beyond immediate termination.
- **No Overlap Invariant:** The OS will not assign the same memory bank (or overlapping memory) to two processes unless a share is set up. This means there is a clear ownership for each address. (This is important even though no hardware enforcement; it's a design invariant to avoid confusion and ensure if something's written, only one party should have had rights unless share.)
- **Temporal Allocation Invariant:** A memory bank freed by one process will not be reallocated to another process until it has been thoroughly wiped (zeroed) and any lingering pointers in the original process are considered invalid. Furthermore, if reallocated, the handle given to the new process will be different (if using ID tagging, the generation number changes, etc.). This ensures no process can ever legitimately access data from a previous occupant of a memory region.
- **Deterministic Cleanup:** On process termination, all its resources are freed and returned to a known state. There will be no stray references to the terminated process's memory remaining in the system (OS cleans up any shared references etc.). So a process exit cannot leave behind a "dangling allocation" that another could accidentally access.
- **Deterministic Access Results:** If a process has a valid OSPointer and an index within bounds, the read/write will always go to the intended memory location. (This sounds obvious, but it is contrasting with scenarios on systems with virtual memory or caching issues or if one process could reorder memory of another - which cannot happen here given single CPU sequential execution and no MMU remapping mid-run.)
- **System Integrity:** MemoryGuard's enforcement means that a user process cannot corrupt the OS kernel's code or critical data structures. Since user processes have no direct access to the kernel memory banks (which are not allocated to them or shared), the only way the kernel could be corrupted is by the kernel misusing itself or via a faulty OS call that writes to kernel memory incorrectly. We assume the latter doesn't happen (OS code is correct). Therefore, we guarantee that _user programs cannot overwrite OS code or data structures._ This is a best-effort software guarantee; it holds under the condition that the OS API is implemented correctly.
- **Zeroing Hygiene:** After any allocation or deallocation event, the memory is clean (zeroed). Specifically, when a process starts, all its memory is zero (except loaded code, of course, but its uninitialized data/bss are zero). When it ends, no stray sensitive data remains in RAM that could leak into another process's space. This also helps in reproducibility - a program run fresh sees a consistent initial memory state (no junk from previous runs), reducing flakiness from uninitialized reads.
- **No Execution of Non-Executable Memory:** By controlling rights, if we mark memory as non-executable (though currently we may not heavily enforce X vs W), we could guarantee that user can't run code from data memory if that matters. In our simple OS, this is not strongly enforced beyond convention. But we could assert: any memory allocated via BankAlloc is by default _not_ marked executable, so a user can't inadvertently jump into it unless OS explicitly allowed it (which it doesn't in user mode). This provides a mitigation against some attack like injecting code. However, since we don't truly enforce X at hardware, this is more a policy - in practice, a user could use a pointer to jump (if they had a means to do far jumps on data, which normal Pascal doesn't expose). So this guarantee is weaker and depends on environment (the language doesn't have function pointers, and we're not exposing any call-by-address, so effectively user can't execute data because they have no mechanism to call an arbitrary address).

### 6.5 Design Rationale and Alternatives Considered

Finally, let us reflect on _why_ we chose this capability-based, software-enforced model and not other potential strategies. We considered the following alternatives:

**1\. Rely on a hardware MMU or full virtual memory system:**  
This was not possible because the target CPU (65C816) has no built-in MMU and adding an external one would vastly complicate the hardware design. Implementing true virtual memory would require mapping 24-bit addresses through page tables, etc., which is both hardware-intensive and beyond the scope (and era) of our educational computer. We also want students to learn about low-level programming; introducing an MMU might obscure the transparency of hardware. Our best approximation is using the bank segmentation as a coarse MMU - which is exactly what MemoryGuard leverages. In short, _we rejected full MMU because of hardware limitations and complexity_. Instead, we accept a "best-effort" software isolation.

**2\. A separate memory process or hypervisor (like an emulator or VM):**  
Another idea might be to run user programs inside an emulator that checks every memory access (like a software CPU interpreter or a WebAssembly-style sandbox). This would provide safety but at a huge cost: it would be much slower and more complex to implement. It would also detract from the experience of programming the actual hardware - it's no longer bare-metal if everything is going through an emulator. For a retro-computer meant to be hands-on, that solution is too "opaque". Also, writing a full emulator with checks is as much work as the OS itself. We decided to implement safety directly in the OS/compiler to let programs run natively on the 65C816. Thus, _software sandboxing via emulation was rejected due to performance and pedagogical transparency issues_[\[6\]](https://en.wikipedia.org/wiki/SuperPascal#:~:text=SuperPascal%20is%20secure%20in%20that,6) (Brinch Hansen's philosophy with original Pascal was also to keep it close to real machine but safe).

**3\. Pure software discipline with raw pointers (no enforcement):**  
The simplest approach would have been: give students raw pointers and just educate them to be careful. Essentially, like programming in C on a microcontroller - you can do it, and you learn from mistakes. However, one goal of SuperPascal and our system is to provide a more forgiving environment for learning. We want to catch mistakes early and make debugging easier. Letting every memory bug potentially crash the whole system or corrupt weirdly is not ideal for learning (especially since multiple processes and an OS adds complexity). We wanted the benefits seen in modern languages (like Java or Python) where out-of-bounds are caught, at least in an educational subset. So, _relying solely on students to avoid mistakes was deemed too fragile._ Our capability model automates the discipline - pointers with length are essentially what a careful programmer would do (carry size info and check every access), but we do it systematically so novices don't have to manually code checks.

**4\. Dedicated hardware for memory protection (custom solution):**  
We could imagine designing a custom hardware circuit that does memory protection, e.g., a comparator that blocks addresses outside a range for user processes, or using the 65816's segmented nature to our advantage by physically mapping banks only when allowed. For instance, maybe one could use bank switching logic so that when in user mode, only that process's bank is mapped to the 64K addressable space. However, the 65816 always can address 24-bit if using long addressing, so unless we physically cut off address lines or similar, hardware solutions are limited. Perhaps one could put each process's memory in a region and use the MMU of a companion chip or the fact that certain addresses could trap (like unmapped memory causing an abort if accessed). But building such mechanisms was beyond our scope and would complicate the hardware quite a bit. Instead, we chose to implement protection in _software, using existing CPU features (like bank registers) as aids but not requiring new hardware._ This is more flexible and easier to change if needed.

**5\. Capabilities vs. simpler bounds checking without capabilities:**  
We chose a _capability-based design_ (explicit OSPointer type) rather than, say, just globally tracking bounds of each dynamic allocation and doing checks on raw pointers. Another approach could have been to instrument all pointer usage with checks by the compiler (like how some languages do fat pointers or how AddressSanitizer works with metadata). But since original SuperPascal had no pointers, introducing them in a safe way was easiest via a distinct type. Capabilities are conceptually clean - an OSPointer is basically a fat pointer with authority, aligning with known secure system principles. This also made it easier to restrict their creation (only OS can make them). The alternative of letting any pointer exist and doing global lookup on each use (like maintaining a map of valid address ranges) would be slower and more complex at runtime. Capabilities bundle the info with the pointer, making checks local. This design is reminiscent of CHERI capabilities in modern research[\[2\]](https://en.wikipedia.org/wiki/Capability_Hardware_Enhanced_RISC_Instructions#:~:text=A%20CHERI%20system%20operates%20at,would%20simply%20use%20an%20address), but implemented in software. Given our constraints, capabilities struck the best balance between safety and overhead.

**6\. Concurrent multi-user OS vs. simple cooperative environment:**  
We considered whether to treat processes as potentially hostile (like a full multi-user OS would) and require strict preemption, memory quotas, etc. That approach would require more robust protection and recovery strategies. We decided that the educational goal is better served by a simpler cooperative model where processes yield and trust the OS (and the OS trusts processes not to do insane things). We retain isolation so that bugs don't propagate, but we don't, for example, implement time slices with forced context switches that might catch a process in the middle of an OS call. This simplifies implementation on 65C816 and matches the spirit of older systems and structured concurrent programming in SuperPascal[\[7\]](https://en.wikipedia.org/wiki/SuperPascal#:~:text=down%20and%20produce%20meaningless%20results.,6) (which emphasized deterministic parallelism over preemptive). So, we deliberately did _not_ pursue a full preemptive, multi-user OS approach due to complexity - instead, we moderate the environment assumptions to keep it simpler.

In conclusion, the chosen design of PascalOS MemoryGuard - based on _capabilities (OSPointer)_, _software-enforced checks_, and _leveraging the 65C816 bank architecture_ - is the most feasible and educationally sound approach given our platform. It provides a strong safety net for students to learn systems programming without the constant threat of mysterious crashes, yet it does so in a way that is transparent (you can literally see the OS calls being made, and reason about banks) and in line with the limitations of the hardware.

This model is a compromise that brings many of the benefits of memory protection into a low-cost 1980s-style environment: - It teaches students about the idea of pointers with bounds (an important concept in modern safe languages and OS design), - It forces a structure (two modes) that illuminates the difference between kernel and user responsibilities, - And it keeps the system maintainable by clearly delineating which parts of code can do what (trusted vs untrusted).

We believe this design will stand the test of time in our educational context, providing safety and clarity for both users (students) and maintainers (educators and system developers) for years to come.

## 7\. Glossary

**65C816** - The WDC 65C816 microprocessor, a 16-bit extension of the 6502, capable of addressing 24-bit (16 MB) memory but without modern MMU/protection features[\[8\]](https://en.wikipedia.org/wiki/WDC_65C816#:~:text=the%20816%20signifies%20that%20the,for%20improved%20system%20hardware%20management).

**Bank (Memory Bank)** - A 64 KB region of memory identified by an 8-bit bank number on the 65C816 (the high byte of a 24-bit address). Bank 0x00 covers addresses 0x000000-0x00FFFF, bank 0x01 covers 0x010000-0x01FFFF, etc. Banks are the unit of memory allocation in PascalOS; processes are assigned whole banks (or multiples) for their use.

**Bank Switching** - The act of changing which memory bank is accessible or active in a given address window. On the 65C816, this can refer to changing the data bank register (to access a different bank for data) or using external hardware to map banks into a fixed address space. In PascalOS, bank switching mainly refers to software using the CPU registers to access different banks.

**Capability** - In security/OS context, a token or handle that grants access rights to a resource[\[2\]](https://en.wikipedia.org/wiki/Capability_Hardware_Enhanced_RISC_Instructions#:~:text=A%20CHERI%20system%20operates%20at,would%20simply%20use%20an%20address). Here, OSPointer is a capability for memory: it carries the authority (base address, bounds, rights) to access a memory region. A process must hold a capability to legally access that memory.

**Handle** - A generic term for an abstract reference to a resource. Similar to capability, but often handle implies an index or opaque ID used to refer to an object (like a file handle). OSPointers serve as memory handles in PascalOS.

**OSPointer\[T\]** - The safe pointer type introduced by PascalOS MemoryGuard. It refers to a memory region containing type T elements (or bytes for T=Byte). It is opaque to user programs; operations on it are mediated by the OS or compiler-inserted checks. Think of it as a "pointer with bounds and permissions".

**Raw Pointer (^T)** - The traditional pointer type in Pascal, representing a memory address of a value of type T. In PascalOS, raw pointers are only allowed in bare metal or trusted code, not in user code, due to their lack of safety checks.

**User Mode / PascalOS User Mode** - The restricted execution mode for ordinary programs under PascalOS. Not a hardware CPU mode, but a set of enforced rules (via language/compiler/OS) that prohibit direct memory access and other unsafe operations. User mode programs use the PascalOS APIs for memory and I/O.

**Bare Metal Mode** - The execution/compilation mode without OS safety restrictions. Code running "on the metal" can use raw pointers, access hardware directly, and isn't under MemoryGuard's checks. Typically used for OS code or standalone programs when safety is either not needed or must be sacrificed for control.

**Trusted Unit/Code** - Modules or code that are part of the OS or designated as low-level, which are allowed to bypass some or all safety restrictions. Trusted code can do things like use raw pointers or manipulate hardware, because it's written carefully and considered part of the system's implementation. It should not be directly accessible by untrusted code except through controlled interfaces.

**Process** - In this context, a running program under PascalOS, which has its own memory banks and execution flow. Processes here are cooperatively scheduled (or run one at a time) rather than preemptively. Each process is isolated in terms of memory.

**Spawn** - To create a new process. PascalOS can spawn a new process either at the request of a running program or as part of system startup, giving it a separate bank of memory and independent execution context.

**Yield** - An operation where a process voluntarily gives up the CPU to allow the OS scheduler to run another process. In cooperative multitasking, processes must yield periodically; there's no timer forcing them to.

**Bounds Check** - A runtime check to ensure an index or address is within allowed bounds of a memory region. MemoryGuard employs bounds checks on all OSPointer accesses.

**Rights (Read/Write/Exec)** - Permissions associated with a memory capability. Read allows viewing the memory, write allows modification, exec would allow execution of code from that memory. PascalOS tracks these in OSPointer rights field.

**Zero-on-Alloc / Zero-on-Free** - Memory initialization policies: zero-on-alloc means when memory is allocated, it's filled with zeros first[\[4\]](https://forums.raspberrypi.com/viewtopic.php?t=340626#:~:text=%3E%20%20,fully%20overwritten%20by%20new%20data); zero-on-free means when freeing, the memory is wiped to zeros. Both ensure no residual data persists.

**Memory Window** - A portion of address space that can be dynamic or bank-switched. Some systems have a fixed window (like 16KB) into which different banks can be mapped. In our context, we mention a "window in the 64KB address space" meaning effectively the whole 64KB can be seen as a window into the larger 16MB, adjustable by bank registers.

**MemoryGuard** - The overall mechanism in PascalOS providing memory safety. It's not a physical guard but the combination of language rules, pointers, and OS checks described in this document.

**Segmentation Fault** - A term from larger OSes for when a program accesses memory it shouldn't (out of its segment). We don't use this term in UI to students, but internally, MemoryGuard's trap on out-of-bounds is analogous to a segmentation fault in Unix (except we handle it gracefully within our controlled environment).

**Deterministic Parallelism** - A concept from original SuperPascal (and CSP/OCCAM influences) meaning parallel execution that does not have race conditions, typically achieved via structured communication or disjoint memory. We note that our system leans toward deterministic behavior by design (cooperative scheduling and memory isolation), though full parallel features are minimal.

With this specification and rationale, PascalOS MemoryGuard defines a clear blueprint for adding memory safety to a retro-computing environment. By combining language-level restrictions with OS-level enforcement, it achieves a robust solution suitable for education - preventing most accidental errors while maintaining enough of the "bare metal" feel to teach low-level programming concepts.

[\[1\]](https://en.wikipedia.org/wiki/WDC_65C816#:~:text=The%2065%20in%20the%20part%27s,for%20improved%20system%20hardware%20management) [\[8\]](https://en.wikipedia.org/wiki/WDC_65C816#:~:text=the%20816%20signifies%20that%20the,for%20improved%20system%20hardware%20management) WDC 65C816 - Wikipedia

<https://en.wikipedia.org/wiki/WDC_65C816>

[\[2\]](https://en.wikipedia.org/wiki/Capability_Hardware_Enhanced_RISC_Instructions#:~:text=A%20CHERI%20system%20operates%20at,would%20simply%20use%20an%20address) Capability Hardware Enhanced RISC Instructions - Wikipedia

<https://en.wikipedia.org/wiki/Capability_Hardware_Enhanced_RISC_Instructions>

[\[3\]](https://en.wikipedia.org/wiki/SuperPascal#:~:text=down%20and%20produce%20meaningless%20results.,6) [\[6\]](https://en.wikipedia.org/wiki/SuperPascal#:~:text=SuperPascal%20is%20secure%20in%20that,6) [\[7\]](https://en.wikipedia.org/wiki/SuperPascal#:~:text=down%20and%20produce%20meaningless%20results.,6) SuperPascal - Wikipedia

<https://en.wikipedia.org/wiki/SuperPascal>

[\[4\]](https://forums.raspberrypi.com/viewtopic.php?t=340626#:~:text=%3E%20%20,fully%20overwritten%20by%20new%20data) Security Hardening - Memory Allocation, File System, Kernel - GrapheneOS style? - Raspberry Pi Forums

<https://forums.raspberrypi.com/viewtopic.php?t=340626>

[\[5\]](https://65xx.unet.bz/mb01/map16.php#:~:text=%24012000%20%24013FFF%20RAM%2FExtended%20RAM%20Window,Full%20available%20for%20any%20purpose) 65C816 Memory Map

<https://65xx.unet.bz/mb01/map16.php>
