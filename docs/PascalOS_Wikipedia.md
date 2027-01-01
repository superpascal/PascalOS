# PascalOS

**PascalOS** is an educational operating system designed for **8- and 16-bit microcomputer architectures**, most notably systems based on the **MOS Technology 65C816** processor. It is closely associated with **SuperPascal**, a Pascal-derived programming language used as the primary application and systems language for the platform.

PascalOS is intended for use in **offline educational environments**, where transparency, determinism, and inspectability of the computing system are prioritized over compatibility with modern desktop operating systems. The system is designed to support teaching computer science and computer engineering concepts from first principles, including memory management, process isolation, and compiler–operating-system co-design.

---

## Overview

PascalOS provides a minimal, modular operating environment rather than a POSIX-compatible or Unix-like system. It was developed to run on hardware without a memory management unit (MMU) and therefore uses **software-enforced memory isolation techniques** rather than hardware virtual memory.

The operating system is designed to support:

* Single-task and cooperative multitasking execution models
* Banked and pageable memory architectures
* A capability-based memory access model (MemoryGuard)
* Application development in SuperPascal
* Deterministic execution suitable for teaching and debugging

PascalOS does not aim to replicate the functionality of modern multitasking desktop operating systems. Instead, it emphasizes clarity of design and educational value.

---

## Design Goals

The design of PascalOS is guided by the following goals:

* **Transparency:** All system components, including memory layout and scheduling, are explicitly defined and inspectable.
* **Determinism:** System behavior is predictable and repeatable, supporting step-by-step reasoning and debugging.
* **Offline operation:** The system does not depend on network connectivity or external services.
* **Educational suitability:** Concepts such as memory ownership, isolation, and resource management are exposed directly to learners.
* **Hardware realism:** The operating system operates within the constraints of historically accurate 8- and 16-bit hardware.

---

## Architecture

### Target Hardware

PascalOS primarily targets systems built around the **MOS 65C816**, a 16-bit processor with a 24-bit address space. The architecture typically includes:

* Banked or pageable RAM
* ROM-based monitor or bootloader
* Memory-mapped I/O devices
* Peripheral coprocessors for video, sound, and numerical computation

The system does not require a hardware MMU.

---

### Memory Model

PascalOS uses a **banked memory model** in which only a portion of physical memory is visible within the processor’s 64 KB address space at any given time. Memory is divided into banks or pages that can be mapped into predefined address windows under operating system control.

A fixed memory region is reserved for:

* Kernel code and data
* Process control structures
* Interrupt and exception handlers

Additional memory banks are assigned to user processes as code, stack, heap, or data segments.

---

## MemoryGuard

A central feature of PascalOS is **MemoryGuard**, a software-based memory safety and isolation system.

MemoryGuard enforces access rules using **capability-style handles** rather than raw memory addresses. User processes access memory through operating system–issued handles that include:

* Bank identifier
* Offset and length
* Access rights (read, write, execute)

All memory accesses in user mode are mediated by operating system services or compiler-generated checks.

MemoryGuard is designed to prevent accidental memory corruption between processes and to support safe reuse of memory banks through zeroing on allocation or release.

---

## Process Model

PascalOS supports a lightweight process model intended for educational use.

Processes are created by the operating system and are assigned:

* A unique process identifier
* One or more memory banks
* A set of memory capabilities
* An initial execution context

Scheduling is typically cooperative, with optional timer-driven preemption depending on hardware configuration.

PascalOS does not provide full process isolation against malicious code; instead, it focuses on preventing unintentional interference between well-behaved programs.

---

## Programming Model

### SuperPascal Integration

PascalOS is closely integrated with **SuperPascal**, a structured programming language derived from classical Pascal. SuperPascal is used for:

* Application programs
* System utilities
* Selected operating system components

The SuperPascal compiler enforces different pointer and memory access rules depending on whether code is compiled for bare-metal execution or under PascalOS.

---

### Pointer Model

PascalOS distinguishes between two pointer types:

* **Raw pointers**, which directly reference physical memory and are restricted to kernel or bare-metal code.
* **OS-managed pointers**, which represent memory capabilities issued by the operating system and are subject to bounds and access checks.

This distinction allows controlled memory access without requiring hardware memory protection.

---

## Educational Use

PascalOS is designed as part of a multi-year educational curriculum that spans:

* Digital electronics and logic design
* CPU architecture and assembly language
* Memory management and operating systems
* Compiler design and language implementation

The system is commonly used in conjunction with custom-built hardware, enabling students to run programs on machines they have physically assembled.

---

## Comparison with Other Systems

PascalOS is often compared to earlier educational and embedded operating systems, including:

* **UCSD Pascal** (p-code–based system with managed memory)
* **OS-9** (modular real-time operating system for 6809 systems)
* **CP/M** (simple disk-based operating system without memory protection)

Unlike Unix-like systems, PascalOS does not implement a POSIX interface or preemptive multitasking with virtual memory.

---

## Limitations

PascalOS intentionally omits several features found in modern operating systems, including:

* Hardware-enforced memory protection
* Virtual memory and paging to disk
* User-space drivers
* Multi-user security models

These limitations are considered acceptable within the system’s educational scope.

---

## See Also

* SuperPascal
* MOS Technology 65C816
* Bank switching
* Capability-based security
* Educational operating systems

---

## External Links

* SuperPascal project: [https://github.com/superpascal/superpascal](https://github.com/superpascal/superpascal)
* Resistor2Compiler curriculum project

---

## Notes on Notability

As with any Wikipedia article, inclusion requires significant coverage in independent, reliable sources. The above text represents a **draft article** and may require additional citations and third-party references before publication.

