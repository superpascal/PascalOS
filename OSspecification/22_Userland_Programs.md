# PascalOS Specification: Userland Programs

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification  
**References:** OS-9, ZealOS, Historical Educational Operating Systems

---

## 1. Overview

This specification defines the required and recommended userland programs for PascalOS. The userland is designed to provide a **simple, usable operating system** for educational use, inspired by OS-9 and ZealOS but adapted for SuperPascal and the 65C816 platform.

**Implementation Language:** All userland programs **MUST** be implemented in **SuperPascal**. No assembly code is required for userland programs. Programs access system services via syscalls (SuperPascal runtime stubs). All program logic, data structures, and algorithms **MUST** be in SuperPascal.

**Design Principles:**
- **Minimal but Complete:** Essential utilities only
- **Educational Value:** Programs demonstrate OS concepts
- **SuperPascal Native:** All programs written in SuperPascal
- **Modular Design:** Programs are separate modules
- **Extensible:** Users can add their own programs

---

## 2. Base Userland Requirements

### 2.1 Essential Programs

**REQUIREMENT:** PascalOS **MUST** include the following essential programs.

**CORE PROGRAMS:**
1. **SHELL** - Command-line shell (interactive command processor)
2. **EDIT** - Text editor (basic line or screen editor)
3. **LIST** - File lister (display file contents)
4. **COPY** - File copier (copy files)
5. **DELETE** - File deleter (delete files)
6. **RENAME** - File renamer (rename files)
7. **MKDIR** - Directory creator (create directories)
8. **RMDIR** - Directory remover (remove directories)
9. **DATE** - Date/time utility (display/set date and time)
10. **HELP** - Help system (display help information)

**RATIONALE:**
- Minimum set for usable system
- Covers basic file operations
- Provides interactive shell
- Educational value (demonstrates OS concepts)

### 2.2 Recommended Programs

**REQUIREMENT:** PascalOS **SHOULD** include the following recommended programs.

**ADDITIONAL PROGRAMS:**
1. **CAT** - Concatenate files (display multiple files)
2. **ECHO** - Echo text (display text to console)
3. **TYPE** - Type file (display file contents, alias for LIST)
4. **DIR** - Directory lister (list directory contents)
5. **PWD** - Print working directory (display current directory)
6. **CD** - Change directory (change current directory)
7. **PROCS** - Process lister (list running processes)
8. **KILL** - Process killer (terminate process)
9. **FREE** - Memory display (show free memory)
10. **VER** - Version display (show OS version)

**RATIONALE:**
- Enhanced usability
- System information utilities
- Process management
- Common Unix-like commands (familiar to users)

---

## 3. Program Specifications

### 3.1 SHELL - Command Shell

**PURPOSE:** Interactive command-line interface.

**FEATURES:**
- Command prompt
- Command parsing
- Command execution
- Input/output redirection (optional)
- Pipes (optional, advanced)
- Command history (optional)

**USAGE:**
```
PascalOS> help
PascalOS> dir
PascalOS> edit test.txt
PascalOS> list test.txt
```

**IMPLEMENTATION:**
- Read command from console
- Parse command and arguments
- Look up command in command table
- Execute command (spawn process or built-in)
- Display results
- Loop

**BUILT-IN COMMANDS:**
- `cd` - Change directory
- `pwd` - Print working directory
- `exit` - Exit shell
- `help` - Display help

### 3.2 EDIT - Text Editor

**PURPOSE:** Basic text editor for creating and editing files.

**FEATURES:**
- Line editor or screen editor (simple)
- Open file
- Insert text
- Delete text
- Save file
- Quit editor

**USAGE:**
```
PascalOS> edit filename.txt
[Editor opens]
[Edit text]
[Save and quit]
```

**IMPLEMENTATION:**
- Load file into buffer (OSPointer[Char])
- Display text
- Handle input (insert, delete, cursor movement)
- Save buffer to file
- Simple interface (educational)

### 3.3 LIST - File Lister

**PURPOSE:** Display file contents.

**FEATURES:**
- Display file to console
- Line numbers (optional)
- Paging (optional, for long files)

**USAGE:**
```
PascalOS> list filename.txt
[File contents displayed]
```

**IMPLEMENTATION:**
- Open file
- Read file line by line
- Display to console
- Close file

### 3.4 COPY - File Copier

**PURPOSE:** Copy files.

**FEATURES:**
- Copy source to destination
- Overwrite protection (optional)
- Progress indication (optional)

**USAGE:**
```
PascalOS> copy source.txt dest.txt
File copied successfully.
```

**IMPLEMENTATION:**
- Open source file
- Create destination file
- Read source, write destination
- Close both files

### 3.5 DELETE - File Deleter

**PURPOSE:** Delete files.

**FEATURES:**
- Delete file
- Confirmation prompt (optional)

**USAGE:**
```
PascalOS> delete filename.txt
File deleted.
```

**IMPLEMENTATION:**
- Call file system API
- Delete file
- Report success/failure

### 3.6 RENAME - File Renamer

**PURPOSE:** Rename files.

**USAGE:**
```
PascalOS> rename old.txt new.txt
File renamed.
```

**IMPLEMENTATION:**
- Call file system API
- Rename file
- Report success/failure

### 3.7 MKDIR - Directory Creator

**PURPOSE:** Create directories.

**USAGE:**
```
PascalOS> mkdir newdir
Directory created.
```

**IMPLEMENTATION:**
- Call file system API
- Create directory
- Report success/failure

### 3.8 RMDIR - Directory Remover

**PURPOSE:** Remove directories.

**FEATURES:**
- Remove directory
- Must be empty (or recursive option)

**USAGE:**
```
PascalOS> rmdir olddir
Directory removed.
```

**IMPLEMENTATION:**
- Check if directory is empty
- Call file system API
- Remove directory
- Report success/failure

### 3.9 DATE - Date/Time Utility

**PURPOSE:** Display or set system date and time.

**FEATURES:**
- Display current date/time
- Set date/time (if privileged)

**USAGE:**
```
PascalOS> date
2024-12-15 14:30:00

PascalOS> date 2024-12-15 14:30:00
Date set.
```

**IMPLEMENTATION:**
- Read system clock (if available)
- Display or set date/time
- Format output

### 3.10 HELP - Help System

**PURPOSE:** Display help information.

**FEATURES:**
- List available commands
- Display command help
- General help

**USAGE:**
```
PascalOS> help
Available commands:
  shell, edit, list, copy, delete, ...

PascalOS> help edit
Edit - Text editor
Usage: edit filename
```

**IMPLEMENTATION:**
- Command database
- Search for command
- Display help text

---

## 4. Program Structure

### 4.1 Module Format

**REQUIREMENT:** All userland programs **MUST** be in module format.

**STRUCTURE:**
- Module header
- Code section
- Data section
- Entry point: `Main` procedure

**ENTRY POINT:**
```pascal
procedure Main(args: array of string);
begin
  // Program logic
end;
```

### 4.2 Command Registration

**REQUIREMENT:** Programs **MUST** be registered with shell.

**REGISTRATION:**
- Programs stored in `/System/Userland/`
- Shell searches this directory for commands
- Or: Command table in system configuration

**COMMAND TABLE:**
```pascal
type
  CommandEntry = record
    Name: string;
    ModuleFile: string;
    Description: string;
  end;
```

---

## 5. Advanced Programs (Optional)

### 5.1 Development Tools

**RECOMMENDED:** Development tools for advanced users.

**TOOLS:**
- **COMPILE** - SuperPascal compiler (if space allows)
- **ASM** - Assembler (if space allows)
- **LINK** - Linker (if space allows)
- **DEBUG** - Debugger (advanced)

**RATIONALE:**
- Self-hosting capability
- Educational value
- Advanced feature

### 5.2 System Utilities

**RECOMMENDED:** System information and management utilities.

**UTILITIES:**
- **SYSINFO** - System information
- **MEMINFO** - Memory information
- **MODINFO** - Module information
- **FSCHECK** - Filesystem check

**RATIONALE:**
- System debugging
- Educational value
- System administration

### 5.3 Games and Demos

**RECOMMENDED:** Simple games and demonstrations.

**EXAMPLES:**
- **HELLO** - Hello world program
- **CALC** - Calculator
- **GAME** - Simple game (e.g., Snake, Pong)

**RATIONALE:**
- Educational examples
- Entertainment
- Demonstrate SuperPascal capabilities

---

## 6. Program Implementation Guidelines

### 6.1 SuperPascal Requirements

**REQUIREMENT:** All programs **MUST** be written in SuperPascal.

**CONSTRAINTS:**
- Use `{$EXECMODE USER}` mode
- Use OSPointer for dynamic memory
- No raw pointers
- Use file system API
- Use I/O API

### 6.2 Error Handling

**REQUIREMENT:** Programs **MUST** handle errors gracefully.

**ERROR HANDLING:**
- Check return values
- Display error messages
- Exit cleanly on error
- No crashes or hangs

### 6.3 User Interface

**REQUIREMENT:** Programs **SHOULD** have simple, clear interfaces.

**GUIDELINES:**
- Clear prompts
- Helpful error messages
- Consistent command syntax
- Educational value (show what's happening)

---

## 7. Compliance

### 7.1 Mandatory Requirements

The following requirements are **MANDATORY**:

1. SHELL program
2. EDIT program
3. LIST program
4. COPY program
5. DELETE program
6. RENAME program
7. MKDIR program
8. RMDIR program
9. DATE program
10. HELP program
11. All programs in module format
12. All programs written in SuperPascal

### 7.2 Recommended Practices

The following practices are **RECOMMENDED**:

1. Additional utilities (CAT, ECHO, DIR, etc.)
2. Development tools
3. System utilities
4. Games and demos
5. Consistent user interface
6. Good error handling

---

## 8. References

- OS-9 User's Manual
- ZealOS Documentation
- Historical Educational Operating Systems

---

## 9. Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | December 2024 | Initial specification |

---

**End of Specification**
