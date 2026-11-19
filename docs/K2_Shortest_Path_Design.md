# PascalOS on the F256K2: shortest-path design

**Status:** Draft, parked 2026-11-19. Nothing is built yet. See section 10 for where to pick up.
**Goal:** A demonstrable PascalOS on the Foenix F256K2, written in Pascal with an existing compiler. SuperPascal resumes after the demo exists.

**The demo:** boot the K2, start PascalOS from SD, get a shell, run two programs at once in separate address spaces, list them with `ps`, pass a message between them, kill one.

---

## 1. Decisions

| Decision | Choice | Why |
|---|---|---|
| Compiler | Mad Pascal (upstream, `tebe6502/Mad-Pascal`) with the `raw` target, assembled by MADS | Working Pascal-to-6502 compiler, actively maintained (last commit 2026-11-19). An OS wants `raw`: we own origin, zero page and startup. |
| CPU mode | 65C02 code, run by the K2's 65816 in emulation mode | What the stock kernel and Mad Pascal both assume. |
| FPGA core | Classic F256K core (8K MMU blocks) | Matches the README memory model: 64KB logical space in 8KB pages. |
| Base layer | On top of the stock TinyCore MicroKernel | It already provides keyboard, SD/FAT32, IEC, timers, display and networking. |
| Scheduling | Cooperative | As specified in 11_Concurrency_Design. |

Rejected for now: the `scttgs0/Mad-Pascal` fork. It adds an `f256` target with PGX/PGZ output and Foenix libraries, but its last commit is January 2024 and upstream has moved on. Its F256 pieces are about 1,400 lines across nine files and can be lifted as needed (`base/f256/f256.hea` has the register equates).

---

## 2. What the platform gives us

From the MicroKernel's own documentation (`docs/README.md` in `ghackwrench/F256_MicroKernel`, last commit January 2026, includes K2 keyboard and LCD drivers):

- Four concurrent memory maps. Map 0 is the kernel's, map 1 is the FAT32 driver's, **map 3 runs user programs, and map 2 is "potentially reserved for a hypervisor".**
- The kernel uses RAM blocks 6 and 7 only, plus zero page `$F0-$FF` for its argument block. Everything from `$0000` to `$BFFF` belongs to the program.
- `$C000-$DFFF` is the I/O window; `$E000-$FFFF` is the kernel.
- Programs must not disturb map 0, map 1, or RAM at `$C000-$FFFF`, and must call `NextEvent` often.
- I/O is event-driven: keyboard, timers and file operations all complete by posting 8-byte events.
- A program in flash with a `$F2 $56` header is found and started at power-on.

MMU registers (from the fork's `f256.hea`): `$0000` selects the active map and edit mode, `$0001` selects the I/O page, `$0008-$000F` hold the eight block numbers of the map being edited.

---

## 3. Architecture

```
            map 2 (supervisor)              map 3 (current task)
$E000  +---------------------------+  +---------------------------+
       | TinyCore kernel           |  | TinyCore kernel           |
$C000  +---------------------------+  +---------------------------+
       | I/O window                |  | I/O window                |
$A000  +---------------------------+  +---------------------------+
       | window slot: maps a task  |  |                           |
       | block for copy in/out     |  |  task code and data       |
$8000  +---------------------------+  |  (six private 8K blocks,  |
       | supervisor code and data  |  |   48K)                    |
       | (Pascal)                  |  |                           |
$0300  +---------------------------+  +---------------------------+
$0200  | trampoline page (asm)     |  | trampoline page (same)    |
$0100  | supervisor stack          |  | task stack                |
$0000  | supervisor zero page      |  | task zero page            |
       +---------------------------+  +---------------------------+
```

**Supervisor.** PascalOS proper. Lives in map 2. A single-threaded event loop: take the next kernel event, route it, run the next ready task. It owns `NextEvent`; tasks never call the stock kernel directly, because file and keyboard completions arrive on one shared queue.

**Task.** A separately compiled Pascal program with its own 48K: slots 0 to 5 each backed by a private 8K block. Because slot 0 is private, every task has its own zero page and its own hardware stack. The 6502's single 256-byte stack stops being a problem.

**Trampoline page.** About 200 bytes of assembly, copied to the same address in every address space. It is the only code that executes across a map switch. It implements:
- `syscall`: save task registers and stack pointer, select map 2, enter the supervisor dispatcher.
- `resume`: rewrite map 3's six block numbers for the chosen task, select map 3, restore stack pointer and registers, return.

**Context switch cost.** Six MMU writes, one map select and a stack-pointer reload. No memory is copied.

**Syscalls.** A jump table in the trampoline page. Small arguments in A/X/Y; larger ones in a fixed argument block in the task's zero page, which the supervisor reads through its window slot. Initial set: `PutCh`, `PutStr`, `GetEvent`, `Yield`, `Exit`, `Send`, `Recv`, `Open`, `Read`, `Write`, `Close`. The table is capped at about 24 entries; a call is added only when a demo program needs it.

**Fault containment.** A task that exits badly or is killed has its blocks freed and the shell reports it. The supervisor and other tasks carry on. There is no memory protection on this hardware, so a task that writes to the MMU registers can still take the system down; that is accepted for the demo.

**Why static allocation is fine.** Mad Pascal allocates variables statically. That is unsafe if a second task can enter a routine while the first is suspended inside it. Here it cannot happen: each task is its own binary with its own statics, and the supervisor never suspends inside a call. A blocking syscall returns "not ready" to the stub, which yields and retries.

---

## 4. How the existing spec maps on

| Spec | K2 profile |
|---|---|
| 01 HAL | Keep the interface; implement for the F256 MMU, I/O pages and TinyCore calls. |
| 02 Bank sizing | 64KB banks become 8KB blocks. One block table, one byte per block. |
| 03 Pointers / OSPointer | Dropped. Each task sees a flat 16-bit space. Shared data means mapping a shared block. |
| 05 Bootloader | None at first: the stock kernel loads us. Later, a flash header so the K2 boots into PascalOS. |
| 06-08 Exceptions, interrupts | Left to TinyCore. PascalOS runs with interrupts enabled and takes events. |
| 10, 17 Module loading | A program is loaded at a fixed origin into a fresh address space. No relocation needed. |
| 11 Concurrency | Cooperative tasks, round-robin ready queue. |
| 12 Syscalls | Jump table through the trampoline, not COP. |
| 13 Timer | TinyCore timer events. |
| 15, 16 Filesystem, VFS | Pass-through to TinyCore file and directory calls. |
| 18, 19 Drivers, I/O | Console writes the text matrix directly; keyboard arrives as events. |
| 21 IPC | Fixed-size messages in a supervisor queue. |
| 22 Userland | Shell with `ps`, `mem`, `run`, `kill`; two demo programs. |
| 14, 23, 24 | Deferred. |

---

## 5. Gates

Each gate is something you can watch run. No gate is passed on unit tests alone.

| Gate | Outcome | Main risk |
|---|---|---|
| G0 Toolchain and harness | A Pascal hello, built with upstream Mad Pascal `raw` + MADS and wrapped as a PGZ, prints on the board or an F256 emulator. The board harness (section 6) uploads it and reads the screen back, with no human in the loop. | Startup code, PGZ wrapping, and what the debug port allows. |
| G1 Shell | Supervisor event loop, line editor, built-in `ver` and `mem`. | Event handling. |
| G2 Memory | Block allocator, map and unmap through the window slot. | Low. |
| G3 Two spaces | A second task with its own zero page and stack; `Yield` ping-pong through the trampoline. | **Highest.** Interrupts arriving mid-switch; coexistence with TinyCore's use of maps 0 and 1. |
| G4 Loader | `run NAME` loads a program from SD into a new space; syscalls work; `Exit` frees its blocks. | Async file events. |
| G5 Demo | Two programs on screen at once, `ps`, `kill`, one IPC message. | Low. |
| G6 Boot (optional) | Flash image with the `$F2 $56` header; K2 powers up into PascalOS. | Low. |
| G7 Text desktop (optional) | Overlapping text-mode windows with a mouse pointer, in the Turbo Vision style, as the shell's front end. | Redraw speed on a 65C02. |

---

## 6. Test loop

1. **Host.** Mad Pascal aims to be compatible with Free Pascal in Delphi mode, so units with no hardware access (allocator, task table, queues, shell parser) are also compiled natively with FPC and tested on the development machine.
2. **Simulator.** A 65C02 simulator with a small model of the four MMU maps, for the trampoline and context switch. Scriptable, so it runs unattended.
3. **Emulator.** An F256 emulator running the real TinyCore kernel, for G0, G1 and G4.
4. **Board.** A harness tool (`tools/k2`) drives the real K2 over its USB debug port: upload a build, reset, read the text matrix back out of memory as a string, inject input, and compare against an expected screen. This is what lets an agent check its own work on hardware. Built as part of G0.

Every action a human has to take by hand (cabling, DIP switches, flashing a kernel, inserting an SD card) is recorded in `INTERVENTIONS.md` at the repo root, with the date and the reason. Anything that appears there twice gets scripted.

---

## 7. Repository layout

```
src/
  tramp/      trampoline page (asm)
  hal/        MMU, I/O page, TinyCore bindings
  kernel/     supervisor: tasks, blocks, ipc, loader, syscalls
  lib/        user-side runtime: syscall stubs, console
  shell/
programs/     demo programs
tools/        PGZ packer, simulator harness, board harness (k2), build script
tests/        host tests (FPC)
INTERVENTIONS.md   log of every manual human action
```

One build script produces everything; no manual steps.

---

## 8. Not yet verified

- **The toolchain end to end.** Mad Pascal and MADS both build cleanly with FPC 3.2.2, but compiling and running a sample has not been done. G0 exists to prove it.
- **RAM available under the classic core on the K2.** Assume 512KB (64 blocks) until measured.
- **Interrupt behaviour during a map-3 rewrite.** The trampoline will disable interrupts for the six writes; needs proof on G3.
- **Supervisor size.** Mad Pascal's code density is unknown for this workload. Budget is roughly 32K.
- **What the USB debug port supports.** The product page says it gives direct memory access. Whether it can also reset the board and how input is best injected (writing memory, or a test-only syscall) needs checking against the Foenix tooling.
- **Licensing.** TinyCore is GPL-3.0-only. PascalOS only calls it at run time, and its `api.asm` header says it may be distributed with programs that use it, but check this against the licence you want for PascalOS before copying any kernel source.

## 9. Lessons taken from Bevel OS

Bevel OS (https://github.com/andrisgauracs/bevel-os) is a Windows-95-style desktop for an ESP32-S3 driving a VGA monitor. Its README says it was written by an AI coding agent, with a human doing only the physical work. It is the model for how this project should be run, and four of its choices are adopted here:

1. **Stand on an existing base.** Bevel takes its boot chain, USB, FAT and scheduler from ESP-IDF and FreeRTOS and writes only the desktop. PascalOS takes keyboard, storage, timers and display from TinyCore and writes only the supervisor, loader and shell.
2. **Make the board the test rig.** Bevel's `tools/bv.py` is a serial daemon that dumps the framebuffer, injects keyboard and mouse input and uploads files. The K2 equivalent is the `tools/k2` harness in section 6.
3. **Log human interventions.** Bevel records every manual action in `INTERVENTIONS.md`. Same file, same rule here.
4. **Keep the app API small.** Bevel's loadable apps see 24 functions, and a crashing app does not take down the desktop. That sets the size of the syscall table and the fault-containment rule in section 3.

What does not carry over is the demo. Bevel has a dual-core 240 MHz chip with 8 MB of PSRAM; the K2's classic core gives a 65C02 at about 6 MHz with 64KB windows. A pixel desktop is not the shortest path. A text-mode windowed shell (G7) is the comparable ambition and suits a Pascal OS.

## 10. Where we left off

Parked on 2026-11-19 after one design session. State:

- This document is the only artefact. No source code exists in this repo.
- The decision on record: build PascalOS on the K2 by the shortest path, with Mad Pascal. Return to the SuperPascal compiler once there is a demonstrable outcome. The assessment of SuperPascal's state on that date: no 6502 backend, placeholder IR, front end incomplete for systems code.

To resume, in order:

1. Answer the open question: is a K2 on the desk, or does G0 target an emulator first?
2. Do G0. Nothing above it is worth starting until a Pascal hello has run and the harness has read it back.
3. Settle the licensing point in section 8 before any TinyCore source is copied.

## 11. Sources

- Bevel OS: https://github.com/andrisgauracs/bevel-os

- TinyCore MicroKernel: https://github.com/ghackwrench/F256_MicroKernel (`docs/README.md`, `docs/api.asm`)
- Mad Pascal upstream: https://github.com/tebe6502/Mad-Pascal
- Mad Pascal F256 fork: https://github.com/scttgs0/Mad-Pascal
- F256K2 product page: https://c256foenix.com/f256k2/
