# MachXO2 CPLD Hardware Design and Connections

**Version:** 1.0  
**Date:** December 2024  
**Status:** Planning Document

---

## Executive Summary

This document defines the hardware design for the MachXO2 CPLD in the PascalOS system, including all connections to the 65C816 CPU, memory (L2 and L3), RP2350 co-processor, and other system components.

**Key Components:**
- **65C816 CPU:** Main processor (24-bit address, 8-bit data)
- **MachXO2 CPLD:** Hardware MMU and memory controller (MachXO2-2000 recommended)
- **L2 Memory:** 16MB SRAM (active memory, 256 banks × 64KB)
- **L3 Memory:** 128MB DRAM (swap space, 256 banks × 512KB)
- **RP2350:** Raspberry Pi Pico 2 (SD card, I/O, video, sound)
- **VIA Chips:** Optional (if needed for legacy I/O)

**CPLD Functions:**
- Virtual memory MMU (8x expansion: 512KB virtual per 64KB bank)
- Address translation (virtual → physical L2/L3)
- TLB cache (16-32 entries)
- Page fault detection
- Memory controller (L2 and L3 access)
- Address decoding (chip selects)

---

## 1. System Architecture Overview

### 1.1 System Block Diagram

```mermaid
graph TB
    subgraph "CPU Subsystem"
        CPU[65C816 CPU<br/>24-bit Address<br/>8-bit Data]
    end
    
    subgraph "CPLD MMU (MachXO2-2000)"
        CPLD[MachXO2 CPLD<br/>Hardware MMU<br/>Memory Controller]
        TLB[TLB Cache<br/>16-32 entries]
        PageTable[Page Table Logic<br/>Address Translation]
        MemCtrl[Memory Controller<br/>L2/L3 Access]
        CPLD --> TLB
        CPLD --> PageTable
        CPLD --> MemCtrl
    end
    
    subgraph "Memory Subsystem"
        L2RAM[L2 SRAM<br/>16MB<br/>256 banks × 64KB]
        L3RAM[L3 DRAM<br/>128MB<br/>256 banks × 512KB]
    end
    
    subgraph "I/O Subsystem"
        RP2350[RP2350<br/>Pi Pico 2<br/>SD Card, I/O, Video, Sound]
        VIA1[VIA 6522 #1<br/>Optional<br/>Legacy I/O]
        VIA2[VIA 6522 #2<br/>Optional<br/>Legacy I/O]
    end
    
    subgraph "System Support"
        Clock[Clock Generator<br/>14MHz]
        Reset[Reset Circuit]
        ROM[Boot ROM<br/>64KB]
    end
    
    CPU <-->|"Address/Data/Control"| CPLD
    CPLD <-->|"Address/Data/Control"| L2RAM
    CPLD <-->|"Address/Data/Control"| L3RAM
    CPU <-->|"SPI/UART"| RP2350
    CPU <-->|"I/O Bus"| VIA1
    CPU <-->|"I/O Bus"| VIA2
    CPU -->|"Clock"| Clock
    CPU -->|"Reset"| Reset
    CPU -->|"Read"| ROM
    
    style CPU fill:#e1f5ff
    style CPLD fill:#ffe1f5
    style L2RAM fill:#e1ffe1
    style L3RAM fill:#fff5e1
    style RP2350 fill:#f5e1ff
```

### 1.2 Bus Architecture

**Address Bus:**
- **CPU → CPLD:** 24-bit address (A0-A23, with A16-A23 latched)
- **CPLD → L2:** 24-bit address (A0-A23)
- **CPLD → L3:** 28-bit address (A0-A27, for 128MB)

**Data Bus:**
- **CPU ↔ CPLD:** 8-bit data (D0-D7)
- **CPLD ↔ L2:** 8-bit data (D0-D7)
- **CPLD ↔ L3:** 8-bit data (D0-D7)

**Control Signals:**
- **CPU → CPLD:** PHI2, RWB, VDA, VPA, BE, RDY, RESB, IRQB, NMIB
- **CPLD → Memory:** CS (chip select), OE (output enable), WE (write enable)
- **CPLD → CPU:** PAGE_FAULT (interrupt)

---

## 2. 65C816 CPU Connections

### 2.1 CPU Pinout Summary

**Address Bus (24-bit):**
- **A0-A15:** Direct pins (16 pins)
- **A16-A23:** Multiplexed on D0-D7 (latched by CPLD)

**Data Bus (8-bit):**
- **D0-D7:** Bidirectional

**Control Signals:**
- **PHI2:** System clock (14MHz)
- **RWB:** Read/Write (high=read, low=write)
- **VDA:** Valid Data Address
- **VPA:** Valid Program Address
- **BE:** Bus Enable
- **RDY:** Ready (wait states)
- **RESB:** Reset (active low)
- **IRQB:** Interrupt Request
- **NMIB:** Non-Maskable Interrupt
- **ABORTB:** Abort (page fault)

### 2.2 CPU to CPLD Connections

```mermaid
graph LR
    subgraph "65C816 CPU"
        CPU_A[Address Bus<br/>A0-A15]
        CPU_D[Data Bus<br/>D0-D7]
        CPU_CTRL[Control Signals<br/>PHI2, RWB, VDA, VPA, etc.]
    end
    
    subgraph "MachXO2 CPLD"
        CPLD_A[Address Latch<br/>A0-A23]
        CPLD_D[Data Buffer<br/>D0-D7]
        CPLD_CTRL[Control Logic<br/>Address Decode, MMU]
    end
    
    CPU_A -->|"A0-A15"| CPLD_A
    CPU_D <-->|"D0-D7 A16-A23 latched"| CPLD_D
    CPU_CTRL -->|"PHI2, RWB, VDA, VPA"| CPLD_CTRL
    CPLD_CTRL -->|"PAGE_FAULT"| CPU_CTRL
    
    style CPU_A fill:#e1f5ff
    style CPLD_A fill:#ffe1f5
```

**Signal Descriptions:**

| Signal | Direction | Description |
|--------|-----------|-------------|
| **A0-A15** | CPU → CPLD | Lower 16 address bits (direct) |
| **D0-D7** | CPU ↔ CPLD | Data bus + upper address latch (A16-A23) |
| **PHI2** | CPU → CPLD | System clock (14MHz) |
| **RWB** | CPU → CPLD | Read/Write (1=read, 0=write) |
| **VDA** | CPU → CPLD | Valid Data Address |
| **VPA** | CPU → CPLD | Valid Program Address |
| **BE** | CPU → CPLD | Bus Enable (tri-state) |
| **RDY** | CPU ↔ CPLD | Ready (wait states) |
| **RESB** | CPU → CPLD | Reset (active low) |
| **PAGE_FAULT** | CPLD → CPU | Page fault interrupt (to IRQB or ABORTB) |

**Address Latching:**
- CPLD latches A16-A23 from D0-D7 during first half of PHI2
- Full 24-bit address available for translation

---

## 3. CPLD to Memory Connections

### 3.1 L2 Memory (16MB SRAM) Connections

**L2 Memory Specifications:**
- **Type:** SRAM (fast, no refresh)
- **Size:** 16MB (256 banks × 64KB)
- **Address:** 24-bit (A0-A23)
- **Data:** 8-bit (D0-D7)
- **Access Time:** < 100ns (fast enough for 14MHz)

**CPLD to L2 Connections:**

```mermaid
graph LR
    subgraph "MachXO2 CPLD"
        CPLD_L2A[L2 Address<br/>A0-A23]
        CPLD_L2D[L2 Data<br/>D0-D7]
        CPLD_L2CS[L2 Chip Select<br/>CS_L2]
        CPLD_L2OE[L2 Output Enable<br/>OE_L2]
        CPLD_L2WE[L2 Write Enable<br/>WE_L2]
    end
    
    subgraph "L2 SRAM (16MB)"
        L2_A[Address Pins<br/>A0-A23]
        L2_D[Data Pins<br/>D0-D7]
        L2_CS[Chip Select]
        L2_OE[Output Enable]
        L2_WE[Write Enable]
    end
    
    CPLD_L2A -->|"A0-A23"| L2_A
    CPLD_L2D <-->|"D0-D7"| L2_D
    CPLD_L2CS -->|"CS_L2"| L2_CS
    CPLD_L2OE -->|"OE_L2"| L2_OE
    CPLD_L2WE -->|"WE_L2"| L2_WE
    
    style CPLD_L2A fill:#ffe1f5
    style L2_A fill:#e1ffe1
```

**Signal Descriptions:**

| Signal | Direction | Description |
|--------|-----------|-------------|
| **L2_A0-A23** | CPLD → L2 | 24-bit address (256 banks × 64KB) |
| **L2_D0-D7** | CPLD ↔ L2 | 8-bit data bus |
| **L2_CS** | CPLD → L2 | Chip select (active low) |
| **L2_OE** | CPLD → L2 | Output enable (read, active low) |
| **L2_WE** | CPLD → L2 | Write enable (write, active low) |

### 3.2 L3 Memory (128MB DRAM) Connections

**L3 Memory Specifications:**
- **Type:** DRAM (needs refresh, but larger capacity)
- **Size:** 128MB (256 banks × 512KB)
- **Address:** 28-bit (A0-A27, for 128MB)
- **Data:** 8-bit (D0-D7)
- **Access Time:** < 200ns (acceptable for swap operations)

**CPLD to L3 Connections:**

```mermaid
graph LR
    subgraph "MachXO2 CPLD"
        CPLD_L3A[L3 Address<br/>A0-A27]
        CPLD_L3D[L3 Data<br/>D0-D7]
        CPLD_L3CS[L3 Chip Select<br/>CS_L3]
        CPLD_L3OE[L3 Output Enable<br/>OE_L3]
        CPLD_L3WE[L3 Write Enable<br/>WE_L3]
        CPLD_L3RAS[RAS<br/>Row Address Strobe]
        CPLD_L3CAS[CAS<br/>Column Address Strobe]
    end
    
    subgraph "L3 DRAM (128MB)"
        L3_A[Address Pins<br/>A0-A13<br/>Multiplexed]
        L3_D[Data Pins<br/>D0-D7]
        L3_CS[Chip Select]
        L3_RAS[Row Address Strobe]
        L3_CAS[Column Address Strobe]
        L3_WE[Write Enable]
    end
    
    CPLD_L3A -->|"A0-A13 Multiplexed"| L3_A
    CPLD_L3D <-->|"D0-D7"| L3_D
    CPLD_L3CS -->|"CS_L3"| L3_CS
    CPLD_L3RAS -->|"RAS"| L3_RAS
    CPLD_L3CAS -->|"CAS"| L3_CAS
    CPLD_L3WE -->|"WE_L3"| L3_WE
    
    style CPLD_L3A fill:#ffe1f5
    style L3_A fill:#fff5e1
```

**Signal Descriptions:**

| Signal | Direction | Description |
|--------|-----------|-------------|
| **L3_A0-A13** | CPLD → L3 | Address pins (multiplexed row/column) |
| **L3_D0-D7** | CPLD ↔ L3 | 8-bit data bus |
| **L3_CS** | CPLD → L3 | Chip select (active low) |
| **L3_RAS** | CPLD → L3 | Row address strobe |
| **L3_CAS** | CPLD → L3 | Column address strobe |
| **L3_WE** | CPLD → L3 | Write enable (active low) |

**Note:** DRAM requires row/column address multiplexing. CPLD handles this automatically.

---

## 4. CPLD to RP2350 Connections

### 4.1 RP2350 Interface

**RP2350 (Raspberry Pi Pico 2) Functions:**
- SD card interface (FAT32 filesystem)
- Video output (VGA/composite)
- Sound generation
- GPIO expansion
- Serial communication

**Connection Options:**
- **SPI:** Fast serial communication (recommended)
- **UART:** Serial communication (backup)
- **I2C:** Slow but simple (optional)

**CPLD to RP2350 Connections (SPI):**

```mermaid
graph LR
    subgraph "MachXO2 CPLD"
        CPLD_SPI_MOSI[MOSI Master Out]
        CPLD_SPI_MISO[MISO Master In]
        CPLD_SPI_SCK[SCK Clock]
        CPLD_SPI_CS[CS Chip Select]
        CPLD_SPI_INT[INT Interrupt]
    end
    
    subgraph "RP2350 Pi Pico 2"
        RP2350_SPI_MOSI[MOSI]
        RP2350_SPI_MISO[MISO]
        RP2350_SPI_SCK[SCK]
        RP2350_SPI_CS[CS]
        RP2350_GPIO[GPIO Interrupt]
    end
    
    CPLD_SPI_MOSI -->|MOSI| RP2350_SPI_MOSI
    RP2350_SPI_MISO -->|MISO| CPLD_SPI_MISO
    CPLD_SPI_SCK -->|SCK| RP2350_SPI_SCK
    CPLD_SPI_CS -->|CS| RP2350_SPI_CS
    RP2350_GPIO -->|INT| CPLD_SPI_INT
    
    style CPLD_SPI_MOSI fill:#ffe1f5
    style RP2350_SPI_MOSI fill:#f5e1ff
```

**Signal Descriptions:**

| Signal | Direction | Description |
|--------|-----------|-------------|
| **SPI_MOSI** | CPLD → RP2350 | Master Out, Slave In (data to RP2350) |
| **SPI_MISO** | RP2350 → CPLD | Master In, Slave Out (data from RP2350) |
| **SPI_SCK** | CPLD → RP2350 | Serial Clock (up to 10MHz) |
| **SPI_CS** | CPLD → RP2350 | Chip Select (active low) |
| **RP2350_INT** | RP2350 → CPLD | Interrupt (data ready, command complete) |

**Alternative: UART Connection:**

| Signal | Direction | Description |
|--------|-----------|-------------|
| **UART_TX** | CPLD → RP2350 | Transmit (up to 115200 baud) |
| **UART_RX** | RP2350 → CPLD | Receive |
| **UART_RTS** | CPLD → RP2350 | Request to Send (flow control) |
| **UART_CTS** | RP2350 → CPLD | Clear to Send (flow control) |

---

## 5. CPLD to VIA Connections (Optional)

### 5.1 VIA 6522 Interface

**VIA Functions (if still needed):**
- Legacy I/O (if RP2350 doesn't handle all I/O)
- Keyboard interface (PS/2)
- Serial port (if not using RP2350 UART)
- Timer functions (if not using RP2350)

**Note:** With RP2350 handling most I/O, VIA chips may not be needed. Include for compatibility or if RP2350 is not used.

**CPLD to VIA Connections:**

```mermaid
graph LR
    subgraph "MachXO2 CPLD"
        CPLD_VIA_A[Address<br/>A0-A3]
        CPLD_VIA_D[Data<br/>D0-D7]
        CPLD_VIA_CS[CS<br/>Chip Select]
        CPLD_VIA_RW[R/W<br/>Read/Write]
    end
    
    subgraph "VIA 6522"
        VIA_A[Address<br/>A0-A3]
        VIA_D[Data<br/>D0-D7]
        VIA_CS[Chip Select]
        VIA_RW[Read/Write]
        VIA_IRQ[IRQ<br/>Interrupt]
    end
    
    CPLD_VIA_A -->|"A0-A3"| VIA_A
    CPLD_VIA_D <-->|"D0-D7"| VIA_D
    CPLD_VIA_CS -->|"CS_VIA"| VIA_CS
    CPLD_VIA_RW -->|"R/W"| VIA_RW
    VIA_IRQ -->|"IRQ"| CPLD_VIA_CS
    
    style CPLD_VIA_A fill:#ffe1f5
    style VIA_A fill:#e1f5ff
```

**Signal Descriptions:**

| Signal | Direction | Description |
|--------|-----------|-------------|
| **VIA_A0-A3** | CPLD → VIA | Address (selects VIA registers) |
| **VIA_D0-D7** | CPLD ↔ VIA | Data bus |
| **VIA_CS** | CPLD → VIA | Chip select (active low) |
| **VIA_RW** | CPLD → VIA | Read/Write (1=read, 0=write) |
| **VIA_IRQ** | VIA → CPLD | Interrupt request |

**Address Decoding:**
- VIA #1: $DF00-$DF0F (I/O space)
- VIA #2: $DF10-$DF1F (I/O space, if needed)

---

## 6. Complete System Connection Diagram

### 6.1 Full System Block Diagram

```mermaid
graph TB
    subgraph "CPU Section"
        CPU[65C816 CPU<br/>14MHz<br/>24-bit Address<br/>8-bit Data]
    end
    
    subgraph "CPLD MMU Section"
        CPLD[MachXO2-2000 CPLD<br/>Hardware MMU<br/>Memory Controller<br/>Address Decoder]
        
        subgraph "CPLD Internal"
            TLB[TLB Cache<br/>16-32 entries]
            MMU[MMU Logic<br/>Address Translation]
            MemCtrl[Memory Controller<br/>L2/L3 Access]
            AddrDec[Address Decoder<br/>Chip Selects]
        end
        
        CPLD --> TLB
        CPLD --> MMU
        CPLD --> MemCtrl
        CPLD --> AddrDec
    end
    
    subgraph "Memory Section"
        L2[L2 SRAM<br/>16MB<br/>256 banks × 64KB<br/>Active Memory]
        L3[L3 DRAM<br/>128MB<br/>256 banks × 512KB<br/>Swap Space]
        ROM[Boot ROM<br/>64KB<br/>Bank 0xFF]
    end
    
    subgraph "I/O Section"
        RP2350[RP2350<br/>Pi Pico 2<br/>SD Card<br/>Video, Sound, I/O]
        VIA1[VIA 6522 #1<br/>Optional<br/>Legacy I/O]
        VIA2[VIA 6522 #2<br/>Optional<br/>Legacy I/O]
    end
    
    subgraph "System Support"
        Clock[Clock Generator<br/>14MHz]
        Reset[Reset Circuit]
        Power[Power Supply<br/>3.3V/5V]
    end
    
    %% CPU to CPLD
    CPU <-->|"Address Bus A0-A23"| CPLD
    CPU <-->|"Data Bus D0-D7"| CPLD
    CPU -->|"Control Signals"| CPLD
    CPLD -->|"PAGE_FAULT"| CPU
    
    %% CPLD to Memory
    CPLD <-->|"Address/Data/Control"| L2
    CPLD <-->|"Address/Data/Control"| L3
    CPU -->|"Read Only"| ROM
    
    %% CPLD to I/O
    CPLD <-->|"SPI/UART"| RP2350
    CPLD <-->|"I/O Bus"| VIA1
    CPLD <-->|"I/O Bus"| VIA2
    
    %% System Support
    Clock -->|"PHI2"| CPU
    Clock -->|"Clock"| CPLD
    Reset -->|"RESB"| CPU
    Reset -->|"Reset"| CPLD
    Power --> CPU
    Power --> CPLD
    Power --> L2
    Power --> L3
    Power --> RP2350
    
    style CPU fill:#e1f5ff
    style CPLD fill:#ffe1f5
    style L2 fill:#e1ffe1
    style L3 fill:#fff5e1
    style RP2350 fill:#f5e1ff
    style ROM fill:#ffe1e1
```

### 6.2 Address Space Map

```mermaid
graph LR
    subgraph "24-bit Address Space (16MB)"
        Bank00[Bank 0x00<br/>0x000000-0x00FFFF<br/>64KB<br/>Kernel]
        Bank01[Bank 0x01<br/>0x010000-0x01FFFF<br/>64KB<br/>User Process]
        BankFE[Bank 0xFE<br/>0xFE0000-0xFEFFFF<br/>64KB<br/>Available]
        BankFF[Bank 0xFF<br/>0xFF0000-0xFFFFFF<br/>64KB<br/>ROM/BIOS]
    end
    
    subgraph "I/O Space"
        IOReg[I/O Registers<br/>$DF00-$DFFF<br/>4KB<br/>CPLD, VIA, RP2350]
    end
    
    subgraph "Virtual Address Space (per bank)"
        VBank[512KB Virtual<br/>0x00000-0x7FFFF<br/>64 × 8KB pages<br/>Maps to L2 or L3]
    end
    
    Bank00 --> VBank
    Bank01 --> VBank
    BankFE --> VBank
    
    style Bank00 fill:#ffe1e1
    style BankFF fill:#ffe1e1
    style VBank fill:#e1f5ff
```

---

## 7. CPLD Pin Assignments

### 7.1 MachXO2-2000 Pin Assignment

**Recommended Package:** TQFP-144 (144 pins)

**Pin Categories:**
- **Address Bus:** 24 pins (A0-A23)
- **Data Bus:** 8 pins (D0-D7)
- **Control Signals:** 20 pins (PHI2, RWB, VDA, VPA, etc.)
- **Memory Interface:** 30 pins (L2: 5, L3: 8, chip selects: 5)
- **I/O Interface:** 12 pins (SPI: 4, UART: 4, VIA: 4)
- **System:** 10 pins (Clock, Reset, Power, Ground)
- **Unused:** 30 pins (available for future expansion)

**Detailed Pin Assignment:**

| Pin Group | Pins | Function | Direction |
|-----------|------|----------|-----------|
| **CPU Address** | 1-16 | A0-A15 | Input |
| **CPU Data** | 17-24 | D0-D7 (also A16-A23 latch) | Bidirectional |
| **CPU Control** | 25-44 | PHI2, RWB, VDA, VPA, BE, RDY, RESB, IRQB, NMIB, ABORTB | Input/Output |
| **L2 Memory** | 45-49 | L2_A0-A23, L2_D0-D7, L2_CS, L2_OE, L2_WE | Output/Bidirectional |
| **L3 Memory** | 50-57 | L3_A0-A13, L3_D0-D7, L3_CS, L3_RAS, L3_CAS, L3_WE | Output/Bidirectional |
| **RP2350 SPI** | 58-61 | SPI_MOSI, SPI_MISO, SPI_SCK, SPI_CS | Bidirectional |
| **RP2350 UART** | 62-65 | UART_TX, UART_RX, UART_RTS, UART_CTS | Bidirectional |
| **VIA Interface** | 66-69 | VIA_A0-A3, VIA_D0-D7, VIA_CS, VIA_RW | Bidirectional |
| **System** | 70-79 | Clock, Reset, Power (3.3V), Ground | Input/Power |
| **Unused** | 80-144 | Available for expansion | - |

### 7.2 Signal Routing

**Critical Signals (High Speed):**
- **PHI2 (Clock):** Route with controlled impedance, keep short
- **Address/Data Buses:** Route with matched lengths, minimize crosstalk
- **Memory Control:** Route with proper timing constraints

**Power Distribution:**
- **3.3V Power:** Dedicated power planes
- **Ground:** Solid ground plane
- **Decoupling:** 100nF capacitors near each power pin

---

## 8. Memory Controller Timing

### 8.1 L2 Memory Access Timing

**L2 SRAM Timing (Fast Path):**
```
CPU Access → CPLD Translation → L2 Access → Data Return

Timing:
  TLB Lookup: 1-2 cycles (if TLB hit)
  Address Translation: 1 cycle
  L2 Access: 1 cycle (100ns SRAM)
  Data Return: 1 cycle
  Total: 4-5 cycles (~0.29-0.36 μs at 14MHz)
```

**L2 SRAM Timing (TLB Miss):**
```
CPU Access → TLB Miss → RAM PTE Read → L2 Access → Data Return

Timing:
  TLB Miss: 1 cycle
  PTE Read from RAM: 2-3 cycles
  Address Translation: 1 cycle
  L2 Access: 1 cycle
  Data Return: 1 cycle
  Total: 6-7 cycles (~0.43-0.50 μs at 14MHz)
```

### 8.2 L3 Memory Access Timing

**L3 DRAM Timing (Swap Operation):**
```
Page Fault → L3 Read → L2 Write → Update PTE

Timing:
  Page Fault Detection: 2-3 cycles
  L3 Row Address: 1 cycle (RAS)
  L3 Column Address: 1 cycle (CAS)
  L3 Data Read: 8 cycles (8KB page, 8-bit bus)
  L2 Write: 8 cycles (8KB page)
  PTE Update: 1 cycle
  Total: ~2,000-4,000 cycles (~0.14-0.29 ms at 14MHz)
```

---

## 9. Power and Ground

### 9.1 Power Requirements

**MachXO2-2000:**
- **VCC:** 3.3V ±5%
- **Current:** ~50-100mA typical, 200mA maximum
- **Power:** ~165-330mW typical, 660mW maximum

**65C816:**
- **VCC:** 5V ±5% (or 3.3V for 65C816S)
- **Current:** ~50-100mA typical
- **Power:** ~250-500mW typical

**L2 SRAM:**
- **VCC:** 3.3V or 5V (depending on SRAM type)
- **Current:** ~50-100mA typical
- **Power:** ~165-330mW typical

**L3 DRAM:**
- **VCC:** 3.3V
- **Current:** ~100-200mA typical
- **Power:** ~330-660mW typical

**RP2350:**
- **VCC:** 3.3V
- **Current:** ~50-200mA typical
- **Power:** ~165-660mW typical

**Total System Power:**
- **Typical:** ~1-2W
- **Maximum:** ~3-4W

### 9.2 Ground Distribution

**Ground Planes:**
- **Digital Ground:** Separate ground plane for digital signals
- **Analog Ground:** Separate ground plane for analog signals (if any)
- **Ground Stitching:** Multiple vias connecting ground planes

**Decoupling:**
- **CPLD:** 100nF ceramic capacitor per power pin
- **CPU:** 100nF ceramic capacitor per power pin
- **Memory:** 100nF ceramic capacitor per chip
- **Bulk:** 10-100μF electrolytic capacitor per power rail

---

## 10. PCB Layout Considerations

### 10.1 Signal Integrity

**Critical Signals:**
- **Clock (PHI2):** Route with controlled impedance (50Ω), keep short, avoid vias
- **Address/Data Buses:** Route with matched lengths, minimize crosstalk
- **Memory Control:** Route with proper timing constraints

**Routing Guidelines:**
- **Trace Width:** 0.2mm (8 mil) for signal traces
- **Trace Spacing:** 0.2mm (8 mil) minimum between traces
- **Via Size:** 0.3mm (12 mil) drill, 0.6mm (24 mil) pad
- **Layer Stack:** 4-layer minimum (Power, Ground, Signal1, Signal2)

### 10.2 Component Placement

**Placement Strategy:**
1. **CPU:** Center of board
2. **CPLD:** Close to CPU (minimize address/data bus length)
3. **L2 Memory:** Close to CPLD (fast access)
4. **L3 Memory:** Can be further (slower, swap operations)
5. **RP2350:** Separate area (I/O section)
6. **VIA Chips:** I/O section (if used)
7. **Power/Clock:** Central location

---

## 11. Implementation Phases

### 11.1 Phase 1: Basic Memory Controller

**Goal:**
- Basic address translation (no virtual memory)
- L2 memory access
- Address decoding

**CPLD Functions:**
- Address latching (A16-A23)
- Address decoding (chip selects)
- Basic memory controller

**Connections:**
- CPU → CPLD (address, data, control)
- CPLD → L2 (address, data, control)
- CPLD → ROM (chip select)

### 11.2 Phase 2: Virtual Memory MMU

**Goal:**
- Add virtual memory (8x expansion)
- TLB cache
- Page fault handling

**CPLD Functions:**
- TLB cache (16-32 entries)
- Address translation (virtual → physical)
- Page fault detection
- Page table interface

**Connections:**
- Add L3 memory interface
- Add page fault interrupt

### 11.3 Phase 3: I/O Integration

**Goal:**
- Add RP2350 interface
- Add VIA interface (if needed)
- Complete I/O subsystem

**CPLD Functions:**
- SPI/UART interface
- I/O address decoding
- Interrupt routing

**Connections:**
- CPLD → RP2350 (SPI/UART)
- CPLD → VIA (I/O bus, if needed)

---

## 12. Testing and Validation

### 12.1 Hardware Testing

**Basic Tests:**
1. **Power:** Verify all power rails (3.3V, 5V)
2. **Clock:** Verify PHI2 clock (14MHz)
3. **Reset:** Verify reset circuit
4. **Address Latching:** Verify A16-A23 latching
5. **Memory Access:** Verify L2 memory read/write
6. **I/O Access:** Verify RP2350 communication

**Advanced Tests:**
1. **TLB Functionality:** Verify TLB cache operation
2. **Address Translation:** Verify virtual → physical translation
3. **Page Faults:** Verify page fault detection and handling
4. **Memory Swapping:** Verify L2 ↔ L3 swap operations

### 12.2 Software Testing

**Test Programs:**
1. **Memory Test:** Read/write all L2 memory
2. **Virtual Memory Test:** Allocate and access virtual memory
3. **Page Fault Test:** Trigger and handle page faults
4. **Swap Test:** Verify page swapping operations

---

## 13. Bill of Materials (BOM)

### 13.1 Core Components

| Component | Part Number | Quantity | Notes |
|-----------|-------------|----------|-------|
| **CPU** | W65C816S | 1 | 65C816 processor |
| **CPLD** | LCMXO2-2000HC-4TG144C | 1 | MachXO2-2000, TQFP-144 |
| **L2 SRAM** | AS6C62256-55PCN (or similar) | 64 | 256KB × 64 = 16MB |
| **L3 DRAM** | MT48LC16M16A2 (or similar) | 4 | 32MB × 4 = 128MB |
| **Boot ROM** | AT28C256 (or similar) | 1 | 32KB EEPROM |
| **RP2350** | Raspberry Pi Pico 2 | 1 | RP2350 board |
| **VIA** | W65C22 (optional) | 0-2 | VIA 6522, if needed |

### 13.2 Support Components

| Component | Quantity | Notes |
|-----------|----------|-------|
| **Crystal Oscillator** | 1 | 14.31818MHz (or 14MHz) |
| **Reset IC** | 1 | MAX811 or similar |
| **Voltage Regulator** | 2 | 3.3V (1A), 5V (1A) |
| **Decoupling Capacitors** | 50+ | 100nF ceramic |
| **Bulk Capacitors** | 5+ | 10-100μF electrolytic |
| **Resistors** | 20+ | Various values |
| **Connectors** | 10+ | Headers, sockets, etc. |

---

## 14. References

- **65C816 Datasheet:** WDC 65C816 specifications
- **MachXO2 Datasheet:** Lattice MachXO2 family datasheet
- **Virtual Paging Design:** `/PascalOS/docs/AI_Planning/31_MachXO2_Virtual_Paging_8x_Expansion.md`
- **RAM Swap Space:** `/PascalOS/docs/AI_Planning/29_MachXO2_RAM_Swap_Space.md`
- **Super-OS/9 MMU:** [Mike Naberezny's Super-OS/9 MMU](https://mikenaberezny.com/hardware/superpet/super-os9-mmu/)

---

**End of Hardware Design**
