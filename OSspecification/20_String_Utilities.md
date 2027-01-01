# PascalOS Specification: String Utilities

**Version:** 1.0  
**Date:** December 2024  
**Status:** Formal Specification

---

## 1. Overview

This specification defines the string utility functions for PascalOS. These utilities provide essential string manipulation, parsing, formatting, and character classification functions used throughout the kernel and user programs.

**Implementation Language:** All string utility functions **MUST** be implemented in **SuperPascal**. String manipulation, parsing, formatting, and character classification **MUST** all be in SuperPascal. Functions **MAY** use 65C816-specific optimizations (e.g., inline assembly for critical loops), but all logic **MUST** be in SuperPascal. No standalone assembly code is required.

**Key Concepts:**
- **Null-Terminated Strings:** Standard C-style strings
- **Character Encoding:** ASCII (primary), UTF-8 (optional)
- **Memory Safety:** All operations use OSPointer for bounds checking
- **Efficiency:** Optimized for 65C816 architecture
- **SuperPascal Integration:** Native SuperPascal functions

**Design Inspiration:** Based on Zeal-8-bit-OS string utilities, adapted for SuperPascal and MemoryGuard.

---

## 2. String Representation

### 2.1 String Format

**REQUIREMENT:** Strings **MUST** be null-terminated.

**STRING FORMAT:**
- Null-terminated byte sequences
- ASCII encoding (primary)
- UTF-8 encoding (optional, future)
- Maximum length: 65535 bytes (Word)

**STRING TYPE:**
```pascal
type
  PChar = OSPointer[Char];  // Pointer to null-terminated string
  String = record
    Data: OSPointer[Char];
    Length: Word;  // Current length (excluding null terminator)
    Capacity: Word;  // Maximum capacity
  end;
```

### 2.2 Memory Safety

**REQUIREMENT:** All string operations **MUST** use OSPointer for memory safety.

**BOUNDS CHECKING:**
- Validate OSPointer before use
- Check string length against OSPointer.Length
- Prevent buffer overflows
- Return errors on invalid operations

---

## 3. Core String Functions

### 3.1 String Length

**FUNCTION:** `StrLen`

**DESCRIPTION:** Get length of null-terminated string.

**SIGNATURE:**
```pascal
function StrLen(str: PChar): Word;
```

**BEHAVIOR:**
- Counts characters until null terminator
- Returns 0 for empty string
- Returns 0 for nil pointer
- Validates OSPointer bounds

**ERRORS:**
- Returns 0 if OSPointer invalid
- Returns 0 if string not null-terminated within bounds

### 3.2 String Copy

**FUNCTION:** `StrCpy`

**DESCRIPTION:** Copy null-terminated string.

**SIGNATURE:**
```pascal
function StrCpy(dest: PChar; src: PChar): Boolean;
```

**BEHAVIOR:**
- Copies characters from src to dest
- Includes null terminator
- Validates both OSPointers
- Checks destination capacity

**ERRORS:**
- Returns False if OSPointers invalid
- Returns False if destination too small
- Returns False if source not null-terminated

**FUNCTION:** `StrNCpy`

**DESCRIPTION:** Copy N characters.

**SIGNATURE:**
```pascal
function StrNCpy(dest: PChar; src: PChar; count: Word): Word;
```

**BEHAVIOR:**
- Copies up to count characters
- Pads with nulls if source shorter
- Does not null-terminate if count reached
- Returns number of characters copied

### 3.3 String Comparison

**FUNCTION:** `StrCmp`

**DESCRIPTION:** Compare two strings.

**SIGNATURE:**
```pascal
function StrCmp(str1: PChar; str2: PChar): Integer;
```

**RETURNS:**
- `< 0` if str1 < str2
- `0` if str1 = str2
- `> 0` if str1 > str2

**BEHAVIOR:**
- Lexicographic comparison
- Case-sensitive
- Stops at first difference or null terminator

**FUNCTION:** `StrNCmp`

**DESCRIPTION:** Compare first N characters.

**SIGNATURE:**
```pascal
function StrNCmp(str1: PChar; str2: PChar; count: Word): Integer;
```

**BEHAVIOR:**
- Compares up to count characters
- Returns same as StrCmp

### 3.4 String Concatenation

**FUNCTION:** `StrCat`

**DESCRIPTION:** Concatenate strings.

**SIGNATURE:**
```pascal
function StrCat(dest: PChar; src: PChar): Boolean;
```

**BEHAVIOR:**
- Appends src to dest
- Adds null terminator
- Validates capacity

**ERRORS:**
- Returns False if destination too small
- Returns False if OSPointers invalid

**FUNCTION:** `StrNCat`

**DESCRIPTION:** Concatenate N characters.

**SIGNATURE:**
```pascal
function StrNCat(dest: PChar; src: PChar; count: Word): Word;
```

**BEHAVIOR:**
- Appends up to count characters
- Always null-terminates
- Returns total length

---

## 4. String Manipulation

### 4.1 String Trimming

**FUNCTION:** `StrLTrim`

**DESCRIPTION:** Trim leading whitespace.

**SIGNATURE:**
```pascal
function StrLTrim(str: PChar): PChar;
```

**BEHAVIOR:**
- Removes leading spaces, tabs, newlines
- Returns pointer to first non-whitespace
- Modifies string in-place
- Returns nil if all whitespace

**FUNCTION:** `StrRTrim`

**DESCRIPTION:** Trim trailing whitespace.

**SIGNATURE:**
```pascal
function StrRTrim(str: PChar): PChar;
```

**BEHAVIOR:**
- Removes trailing whitespace
- Null-terminates at new end
- Returns original pointer
- Modifies string in-place

**FUNCTION:** `StrTrim`

**DESCRIPTION:** Trim both ends.

**SIGNATURE:**
```pascal
function StrTrim(str: PChar): PChar;
```

**BEHAVIOR:**
- Trims leading and trailing whitespace
- Returns pointer to trimmed string

### 4.2 Case Conversion

**FUNCTION:** `StrToLower`

**DESCRIPTION:** Convert string to lowercase.

**SIGNATURE:**
```pascal
function StrToLower(str: PChar): PChar;
```

**BEHAVIOR:**
- Converts all uppercase to lowercase
- Modifies string in-place
- Returns original pointer
- Only affects A-Z

**FUNCTION:** `StrToUpper`

**DESCRIPTION:** Convert string to uppercase.

**SIGNATURE:**
```pascal
function StrToUpper(str: PChar): PChar;
```

**BEHAVIOR:**
- Converts all lowercase to uppercase
- Modifies string in-place
- Returns original pointer
- Only affects a-z

---

## 5. String Search

### 5.1 Character Search

**FUNCTION:** `StrChr`

**DESCRIPTION:** Find first occurrence of character.

**SIGNATURE:**
```pascal
function StrChr(str: PChar; ch: Char): PChar;
```

**RETURNS:**
- Pointer to first occurrence
- nil if not found

**BEHAVIOR:**
- Searches from start
- Case-sensitive
- Stops at null terminator

**FUNCTION:** `StrRChr`

**DESCRIPTION:** Find last occurrence of character.

**SIGNATURE:**
```pascal
function StrRChr(str: PChar; ch: Char): PChar;
```

**BEHAVIOR:**
- Searches from end
- Returns last occurrence
- nil if not found

### 5.2 Substring Search

**FUNCTION:** `StrStr`

**DESCRIPTION:** Find substring.

**SIGNATURE:**
```pascal
function StrStr(haystack: PChar; needle: PChar): PChar;
```

**RETURNS:**
- Pointer to first occurrence
- nil if not found

**BEHAVIOR:**
- Simple substring search
- Case-sensitive
- Returns pointer to start of match

---

## 6. String Tokenization

### 6.1 Token Separation

**FUNCTION:** `StrSep`

**DESCRIPTION:** Tokenize string by delimiter.

**SIGNATURE:**
```pascal
function StrSep(var str: PChar; delimiter: Char): PChar;
```

**BEHAVIOR:**
- Returns next token
- Modifies str to point after token
- Replaces delimiter with null
- Returns nil when no more tokens

**USAGE:**
```pascal
var
  str: PChar;
  token: PChar;
  
begin
  str := GetString();
  token := StrSep(str, ' ');
  while token <> nil do
  begin
    ProcessToken(token);
    token := StrSep(str, ' ');
  end;
end;
```

**FUNCTION:** `StrTok`

**DESCRIPTION:** Tokenize with multiple delimiters.

**SIGNATURE:**
```pascal
function StrTok(str: PChar; delimiters: PChar): PChar;
```

**BEHAVIOR:**
- Uses any character in delimiters
- Maintains internal state
- Thread-unsafe (uses static state)

---

## 7. Character Classification

### 7.1 Character Type Functions

**FUNCTION:** `IsAlpha`

**DESCRIPTION:** Check if character is alphabetic.

**SIGNATURE:**
```pascal
function IsAlpha(ch: Char): Boolean;
```

**BEHAVIOR:**
- Returns True for A-Z, a-z
- Returns False otherwise

**FUNCTION:** `IsDigit`

**DESCRIPTION:** Check if character is digit.

**SIGNATURE:**
```pascal
function IsDigit(ch: Char): Boolean;
```

**BEHAVIOR:**
- Returns True for 0-9
- Returns False otherwise

**FUNCTION:** `IsAlphaNum`

**DESCRIPTION:** Check if character is alphanumeric.

**SIGNATURE:**
```pascal
function IsAlphaNum(ch: Char): Boolean;
```

**BEHAVIOR:**
- Returns True for A-Z, a-z, 0-9
- Returns False otherwise

**FUNCTION:** `IsSpace`

**DESCRIPTION:** Check if character is whitespace.

**SIGNATURE:**
```pascal
function IsSpace(ch: Char): Boolean;
```

**BEHAVIOR:**
- Returns True for space, tab, newline, etc.
- Returns False otherwise

**FUNCTION:** `IsPrint`

**DESCRIPTION:** Check if character is printable.

**SIGNATURE:**
```pascal
function IsPrint(ch: Char): Boolean;
```

**BEHAVIOR:**
- Returns True for printable ASCII (32-126)
- Returns False for control characters

### 7.2 Case Conversion

**FUNCTION:** `ToLower`

**DESCRIPTION:** Convert character to lowercase.

**SIGNATURE:**
```pascal
function ToLower(ch: Char): Char;
```

**BEHAVIOR:**
- Converts A-Z to a-z
- Returns unchanged if not uppercase

**FUNCTION:** `ToUpper`

**DESCRIPTION:** Convert character to uppercase.

**SIGNATURE:**
```pascal
function ToUpper(ch: Char): Char;
```

**BEHAVIOR:**
- Converts a-z to A-Z
- Returns unchanged if not lowercase

---

## 8. Number Parsing

### 8.1 Integer Parsing

**FUNCTION:** `ParseInt`

**DESCRIPTION:** Parse integer from string.

**SIGNATURE:**
```pascal
function ParseInt(str: PChar; var value: Integer): Boolean;
```

**BEHAVIOR:**
- Parses decimal integer
- Handles optional sign (+/-)
- Stops at first non-digit
- Returns True on success

**ERRORS:**
- Returns False if invalid format
- Returns False if overflow

**FUNCTION:** `ParseHex`

**DESCRIPTION:** Parse hexadecimal from string.

**SIGNATURE:**
```pascal
function ParseHex(str: PChar; var value: Word): Boolean;
```

**BEHAVIOR:**
- Parses hexadecimal (0-9, A-F, a-f)
- Optional "0x" prefix
- Returns True on success

**FUNCTION:** `ParseDec`

**DESCRIPTION:** Parse decimal from string.

**SIGNATURE:**
```pascal
function ParseDec(str: PChar; var value: Word): Boolean;
```

**BEHAVIOR:**
- Parses decimal (0-9)
- Returns True on success

### 8.2 Number Formatting

**FUNCTION:** `IntToStr`

**DESCRIPTION:** Convert integer to string.

**SIGNATURE:**
```pascal
function IntToStr(value: Integer; buffer: PChar; size: Word): Boolean;
```

**BEHAVIOR:**
- Converts integer to decimal string
- Handles negative numbers
- Null-terminates result
- Returns True on success

**ERRORS:**
- Returns False if buffer too small

**FUNCTION:** `WordToHex`

**DESCRIPTION:** Convert word to hexadecimal string.

**SIGNATURE:**
```pascal
function WordToHex(value: Word; buffer: PChar; size: Word): Boolean;
```

**BEHAVIOR:**
- Converts to uppercase hex
- No "0x" prefix
- Returns True on success

**FUNCTION:** `ByteToHex`

**DESCRIPTION:** Convert byte to hexadecimal string.

**SIGNATURE:**
```pascal
function ByteToHex(value: Byte; buffer: PChar): Boolean;
```

**BEHAVIOR:**
- Converts to 2-character hex
- Always uppercase
- Null-terminates

---

## 9. String Formatting

### 9.1 Format Function

**FUNCTION:** `StrFormat`

**DESCRIPTION:** Format string with parameters.

**SIGNATURE:**
```pascal
function StrFormat(
  format: PChar;
  buffer: PChar;
  size: Word;
  args: array of const
): Boolean;
```

**FORMAT SPECIFIERS:**
- `%s` - String
- `%d` - Decimal integer
- `%x` - Hexadecimal (lowercase)
- `%X` - Hexadecimal (uppercase)
- `%c` - Character
- `%%` - Literal %

**USAGE:**
```pascal
var
  buffer: PChar;
  result: Boolean;
  
begin
  buffer := BankAlloc(256);
  result := StrFormat('Value: %d, Hex: %X', buffer, 256, [42, $FF]);
  // buffer contains "Value: 42, Hex: FF"
end;
```

**BEHAVIOR:**
- Formats string with parameters
- Validates buffer size
- Returns True on success
- Null-terminates result

**ERRORS:**
- Returns False if buffer too small
- Returns False if invalid format specifier

### 9.2 Simple Formatting

**FUNCTION:** `StrPrintf`

**DESCRIPTION:** Print formatted string (simplified).

**SIGNATURE:**
```pascal
procedure StrPrintf(format: PChar; args: array of const);
```

**BEHAVIOR:**
- Formats and prints to stdout
- Uses VFS write
- No buffer management needed

---

## 10. Memory Operations

### 10.1 Memory Copy

**FUNCTION:** `MemCpy`

**DESCRIPTION:** Copy memory block.

**SIGNATURE:**
```pascal
function MemCpy(dest: OSPointer[Byte]; src: OSPointer[Byte]; count: Word): Boolean;
```

**BEHAVIOR:**
- Copies count bytes
- Validates OSPointers
- Checks bounds
- Returns True on success

### 10.2 Memory Set

**FUNCTION:** `MemSet`

**DESCRIPTION:** Set memory block to value.

**SIGNATURE:**
```pascal
function MemSet(ptr: OSPointer[Byte]; value: Byte; count: Word): Boolean;
```

**BEHAVIOR:**
- Sets count bytes to value
- Validates OSPointer
- Checks bounds
- Returns True on success

### 10.3 Memory Compare

**FUNCTION:** `MemCmp`

**DESCRIPTION:** Compare memory blocks.

**SIGNATURE:**
```pascal
function MemCmp(ptr1: OSPointer[Byte]; ptr2: OSPointer[Byte]; count: Word): Integer;
```

**RETURNS:**
- `< 0` if ptr1 < ptr2
- `0` if ptr1 = ptr2
- `> 0` if ptr1 > ptr2

---

## 11. UTF-8 Support (Optional)

### 11.1 UTF-8 Functions

**FUNCTION:** `UTF8Len`

**DESCRIPTION:** Get UTF-8 string length (characters).

**SIGNATURE:**
```pascal
function UTF8Len(str: PChar): Word;
```

**BEHAVIOR:**
- Counts UTF-8 characters (not bytes)
- Handles multi-byte sequences
- Returns character count

**FUNCTION:** `UTF8Next`

**DESCRIPTION:** Get next UTF-8 character.

**SIGNATURE:**
```pascal
function UTF8Next(var str: PChar): DWord;
```

**BEHAVIOR:**
- Returns Unicode code point
- Advances pointer
- Handles multi-byte sequences

**FUNCTION:** `UTF8ToASCII`

**DESCRIPTION:** Convert UTF-8 to ASCII (lossy).

**SIGNATURE:**
```pascal
function UTF8ToASCII(src: PChar; dest: PChar; size: Word): Boolean;
```

**BEHAVIOR:**
- Converts UTF-8 to ASCII
- Replaces non-ASCII with '?'
- Returns True on success

---

## 12. Implementation Requirements

### 12.1 Memory Safety

**REQUIREMENT:** All functions **MUST** validate OSPointers.

**VALIDATION:**
- Check OSPointer validity
- Check bounds before access
- Prevent buffer overflows
- Return errors on invalid operations

### 12.2 Performance

**REQUIREMENT:** Functions **MUST** be efficient.

**OPTIMIZATION:**
- Use 65C816-specific optimizations
- Minimize memory copies
- Fast paths for common cases
- Inline small functions

### 12.3 Error Handling

**REQUIREMENT:** Functions **MUST** handle errors gracefully.

**ERROR HANDLING:**
- Return error codes or Boolean
- Don't crash on invalid input
- Validate all parameters
- Document error conditions

---

## 13. Compliance

### 13.1 Mandatory Requirements

**MUST:**
- ✅ Implement all core string functions
- ✅ Use OSPointer for all memory operations
- ✅ Validate all OSPointers
- ✅ Check bounds before access
- ✅ Handle null pointers gracefully
- ✅ Return appropriate error codes

### 13.2 Optional Requirements

**MAY:**
- Implement UTF-8 support
- Add additional formatting options
- Optimize for specific use cases
- Add locale support (future)

---

## 14. Examples

### 14.1 Basic String Operations

```pascal
var
  str1, str2: PChar;
  len: Word;
  
begin
  str1 := BankAlloc(64);
  str2 := BankAlloc(64);
  
  // Copy string
  StrCpy(str1, 'Hello');
  StrCpy(str2, 'World');
  
  // Get length
  len := StrLen(str1);  // len = 5
  
  // Concatenate
  StrCat(str1, ' ');
  StrCat(str1, str2);  // str1 = "Hello World"
  
  // Compare
  if StrCmp(str1, str2) = 0 then
    WriteLn('Strings are equal');
    
  BankFree(str1);
  BankFree(str2);
end;
```

### 14.2 String Parsing

```pascal
var
  str: PChar;
  value: Integer;
  token: PChar;
  
begin
  str := BankAlloc(256);
  StrCpy(str, '42 100 255');
  
  // Parse integer
  if ParseInt(str, value) then
    WriteLn('Value: ', value);
    
  // Tokenize
  token := StrSep(str, ' ');
  while token <> nil do
  begin
    WriteLn('Token: ', token);
    token := StrSep(str, ' ');
  end;
  
  BankFree(str);
end;
```

### 14.3 String Formatting

```pascal
var
  buffer: PChar;
  
begin
  buffer := BankAlloc(256);
  
  // Format string
  StrFormat('Value: %d, Hex: %X', buffer, 256, [42, $FF]);
  WriteLn(buffer);  // "Value: 42, Hex: FF"
  
  BankFree(buffer);
end;
```

---

## 15. References

- **Zeal-8-bit-OS String Utilities:** Design inspiration
- **PascalOS MemoryGuard:** OSPointer usage
- **C Standard Library:** Function naming and behavior
- **SuperPascal Language Specification:** Type system

---

**End of Specification**
