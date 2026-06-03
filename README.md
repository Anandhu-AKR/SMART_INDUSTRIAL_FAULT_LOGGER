# 🏭 Industrial Fault Logger

> Advanced Embedded Systems Project using PIC18F4580, I2C EEPROM, UART CLI, ADC Monitoring, and PWM-Based Preventive Maintenance

![Embedded](https://img.shields.io/badge/Embedded-Systems-blue)
![MCU](https://img.shields.io/badge/Microcontroller-PIC18F4580-green)
![Protocol](https://img.shields.io/badge/Communication-I2C-orange)
![Language](https://img.shields.io/badge/Language-Embedded%20C-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 🎯 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Hardware Requirements](#-hardware-requirements)
- [Getting Started](#-getting-started)
- [Usage & Commands](#-usage--commands)
- [Technical Details](#-technical-details)
- [Contributing](#-contributing)
- [License](#-license)

---

## 📌 Project Overview

The **Industrial Fault Logger** is an industry-style embedded monitoring system designed for:

- **Persistent fault storage** using non-volatile EEPROM memory
- **Machine health monitoring** via temperature and load sensing
- **Preventive maintenance** logic with automated warnings
- **Real-time telemetry** through UART serial interface
- **Technician diagnostics** via command-line interface

Unlike beginner embedded projects, this system permanently stores critical fault information even after complete power loss, making it suitable for industrial applications.

### 📷 System Schematic

![Industrial Machine Control Schematic](industrial_machine_control.jpeg)

---

## ✨ Key Features

### 💾 Non-Volatile Fault Logging

Utilizes an external **24C04 EEPROM** to persistently store:
- Peak temperature readings
- Fault conditions and timestamps
- Overload events
- Maintenance warnings

**Advantage:** Data persists even after complete power loss—critical for industrial diagnostics.

### 🛠️ UART Technician CLI

Technicians interact with the system via serial commands through:
- Proteus Virtual Terminal
- USB-UART Converters
- Serial Monitors

**Supported Commands:**

| Command | Function |
|---------|----------|
| `L` | Read stored logs from EEPROM |
| `C` | Clear all logged data |

### 🛡️ Preventive Maintenance Logic

Continuous monitoring of:
- Temperature via LM35 sensor
- PWM fan load and speed
- Continuous high-speed operation duration

**Automatic Response:** If cooling fan operates at maximum duty cycle for extended periods, the system triggers maintenance warnings and logs the event to EEPROM.

### 🚨 Emergency Shutdown System

External interrupt using **RB0 (INT0)** provides:
- Instant motor shutdown
- Alarm activation
- Emergency safety response

---

## 🔌 Hardware Mapping

| Component | PIC18F4580 Pin | Function |
|-----------|----------------|----------|
| LM35 Temperature Sensor | RA0 (AN0) | Thermal Monitoring |
| Load Sensor / Potentiometer | RA1 (AN1) | Load Simulation |
| Emergency Stop Button | RB0 (INT0) | Instant Shutdown |
| Buzzer | RC0 | Alarm Indicator |
| Cooling Fan Motor | RC2 (CCP1) | PWM Speed Control |
| EEPROM SCL | RC3 | I2C Clock Line |
| EEPROM SDA | RC4 | I2C Data Line |
| UART TX | RC6 | Serial Transmission |
| UART RX | RC7 | Serial Reception |
| LCD Data Bus | PORTD | LCD Interface (8-bit) |
| LCD Control Signals | RE0 / RE1 | LCD RS/EN |

---

## 📦 EEPROM Specifications

### 24C04 EEPROM

| Specification | Value |
|---------------|-------|
| Memory Capacity | 512 Bytes |
| Communication Protocol | I2C |
| Interface Pins | 2 (SCL, SDA) |
| Write Endurance | ~1 Million Cycles |
| Data Retention | >200 Years |

---

## 📐 System Architecture

```
                     INDUSTRIAL FAULT LOGGER
                    ==========================

                         +----------------------+
                         |     PIC18F4580       |
                         |   (20MHz Oscillator) |
                         |                      |
 LM35 Sensor ----------> | RA0 (AN0)            |
 Load Sensor ----------> | RA1 (AN1)            |
                         |                      |
 E-Stop Button --------> | RB0 (INT0)           |
                         |                      |
 Buzzer <--------------> | RC0                  |
 Fan Motor <-----------> | RC2 (CCP1 PWM)       |
 EEPROM SCL <----------> | RC3                  |
 EEPROM SDA <----------> | RC4                  |
 UART TX ------------->  | RC6                  |
 UART RX <-------------  | RC7                  |
 LCD Data ------------>  | PORTD (8-bit)        |
 LCD RS/EN --------->    | RE0 / RE1            |
                         +----------------------+
```

---

## 🛠️ Requirements & Components

### Software Requirements

- **XC8 Compiler** (Microchip)
- **Proteus 8.x** (for simulation)
- **Serial Terminal Software** (PuTTY, TeraTerm, or VS Code)

### Hardware Components (for Proteus Simulation)

| Component | Quantity | Purpose |
|-----------|----------|---------|
| PIC18F4580 | 1 | Main Microcontroller |
| 24C04 EEPROM | 1 | Non-volatile Storage |
| LM35 Temperature Sensor | 1 | Temperature Monitoring |
| LM016L LCD (16x2) | 1 | Display Output |
| DC Motor + L293D Driver | 1 | Fan Motor Control |
| Pushbutton Switch | 1 | Emergency Stop |
| Potentiometer (10kΩ) | 1 | Load Simulation |
| Resistor (4.7kΩ) | 2 | I2C Pull-ups (SCL, SDA) |
| Buzzer | 1 | Alarm Indicator |
| Capacitors (ceramic) | 2 | Decoupling (100nF) |

---

## ⚠️ Critical: I2C Pull-Up Resistors

**MANDATORY for I2C Communication:**

Connect pull-up resistors to RC3 and RC4:
```
RC3 (SCL) ──[4.7kΩ]──> +5V
RC4 (SDA) ──[4.7kΩ]──> +5V
```

**Without pull-up resistors:**
- SDA/SCL lines remain stuck LOW
- I2C communication fails
- EEPROM unresponsive

---

## 🚀 Getting Started

### 1. Setup Proteus Schematic

1. Create a new Proteus project
2. Place components as shown in the schematic diagram
3. Add 4.7kΩ pull-up resistors to I2C lines (SCL & SDA)
4. Connect a Virtual Terminal to UART lines (RC6/RC7)

### 2. Compile Firmware

```bash
# Open newmain.c in MPLAB X IDE
# Select XC8 Compiler
# Build Project
```

### 3. Load into Proteus

1. Navigate to the compiled `.hex` file
2. Double-click PIC18F4580 in Proteus
3. Paste hex file path in "Program Memory"
4. Run simulation (Ctrl+Alt+P)

### 4. Interact via Serial Terminal

Open your terminal program at **9600 baud**:
```
Send 'L' → Display peak temperature
Send 'C' → Clear all logged data
Send 'L' → Verify data cleared
```

---

## 📊 Usage & Commands

### Serial Commands

**Read Logs:**
```
User Input:  L
Output:      Peak Temp: 42 C
```

**Clear Logs:**
```
User Input:  C
Output:      LOGS CLEARED
```

### System Behavior

1. **Temperature Monitoring**
   - Reads LM35 sensor every 500ms
   - Stores if reading exceeds previous peak
   - Sends notification over UART

2. **Fan Speed Control**
   - If temp > 40°C: Fan runs at maximum speed (PWM = 1023)
   - If temp ≤ 40°C: Fan runs at reduced speed (PWM = 400)

3. **Emergency Stop**
   - RB0 interrupt triggers immediate motor shutdown
   - Activates buzzer alarm
   - Sets shutdown flag

---

## 🧠 Technical Details

### Understanding EEPROM

**What is EEPROM?**

> **Electrically Erasable Programmable Read-Only Memory**

Key characteristics:
- Retains data after power OFF (non-volatile)
- Electrically erasable and reprogrammable
- Suitable for long-term data storage
- Write cycle limited (~1 million cycles)

**Industrial Applications:**
- Fault and error logging
- Calibration constants storage
- Password and credential storage
- Runtime statistics
- Configuration parameters

### I2C Communication Protocol

I2C (Inter-Integrated Circuit) is a synchronous serial communication protocol using 2 lines:

| Line | Purpose |
|------|---------|
| **SCL** | Serial Clock (master-driven) |
| **SDA** | Serial Data (bidirectional) |

**I2C Transaction Sequence:**
```
1. START condition
2. Device address (7-bit) + R/W bit
3. ACK from slave
4. Memory address (1-2 bytes)
5. ACK from slave
6. Data byte(s)
7. ACK/NAK handshake
8. STOP condition
```

### EEPROM Device Addressing

The 24C04 uses different addresses for read/write operations:

| Operation | Address | Binary |
|-----------|---------|--------|
| Write Cycle | `0xA0` | 10100000 |
| Read Cycle | `0xA1` | 10100001 |

### I2C Baud Rate Configuration

For PIC18F4580 with 20MHz oscillator and 100kHz I2C speed:

```
SSPADD = ((FOSC / 4) / I2C_SPEED) - 1
SSPADD = ((20,000,000 / 4) / 100,000) - 1
SSPADD = 49 (decimal)
```

### MSSP Register Configuration

| Register | Value | Purpose |
|----------|-------|---------|
| SSPSTAT | 0x80 | Enable SMBus/I2C mode, enable input thresholds |
| SSPCON1 | 0x28 | I2C Master Mode |
| SSPCON2 | 0x00 | Clear all control bits |
| SSPADD | 49 | Baud rate for 100kHz |

---

## ⚠️ Common I2C Mistakes & Solutions

### ❌ Issue: SDA/SCL Stuck LOW

**Symptoms:**
- EEPROM not responding
- I2C bus stalled
- No ACK from slave

**Solutions:**
1. Add 4.7kΩ pull-up resistors
2. Verify resistor placement
3. Check for short circuits on I2C lines

### ❌ Issue: Data Corruption

**Causes:**
- Not waiting for I2C bus state
- Improper START/STOP conditions
- Missing ACK handling

**Solution:**
Always call `I2C_Wait()` before each operation:
```c
void I2C_Wait() {
    while((SSPSTAT & 0x04) || (SSPCON2 & 0x1F));
}
```

### ❌ Issue: Wrong Address Byte

**Correct Addressing:**
```c
// Write to EEPROM
I2C_Write(0xA0);  // Device address + Write bit

// Read from EEPROM
I2C_Write(0xA1);  // Device address + Read bit
```

---

## 🔄 Firmware Code Structure

### Main Program Flow

```c
void main() {
    I2C_Init();      // Initialize I2C master
    UART_Init();     // Initialize serial communication
    ADC_Init();      // Initialize analog-to-digital converter
    PWM_Init();      // Initialize PWM for fan control
    
    peak_temp = EEPROM_Get();  // Load previous peak
    
    while(1) {
        // 1. Read temperature
        temp = ADC_Read(0) / 2;
        
        // 2. Log if exceeds peak
        if(temp > peak_temp) {
            peak_temp = temp;
            EEPROM_Log(peak_temp);
            UART_Send_String("NEW PEAK RECORDED\r\n");
        }
        
        // 3. Process UART commands
        if(PIR1bits.RCIF) {
            char cmd = RCREG;
            // Handle 'L' (logs) or 'C' (clear)
        }
        
        // 4. Control fan speed
        if(temp > 40) PWM_Set_Duty(1023);
        else PWM_Set_Duty(400);
        
        __delay_ms(500);
    }
}
```

### Key Functions

**I2C Master Driver:**
- `I2C_Init()` - Configure MSSP module
- `I2C_Wait()` - Wait for bus ready
- `I2C_Start()` - Generate START condition
- `I2C_Stop()` - Generate STOP condition
- `I2C_Write()` - Send byte on SDA
- `I2C_Read()` - Receive byte from SDA

**EEPROM Interface:**
- `EEPROM_Log(val)` - Write to address 0x01
- `EEPROM_Get()` - Read from address 0x01

**Analog Acquisition:**
- `ADC_Init()` - Configure ADC module
- `ADC_Read(ch)` - Read from channel (RA0 or RA1)

**PWM Motor Control:**
- `PWM_Init()` - Configure CCP1 for PWM
- `PWM_Set_Duty(duty)` - Set fan speed (0-1023)

**UART Communication:**
- `UART_Init()` - Configure UART at 9600 baud
- `UART_Send_Char()` - Send single character
- `UART_Send_String()` - Send null-terminated string

---

## 📚 Datasheet References

To deepen understanding, search these terms in the **PIC18F4580 datasheet:**

- **MSSP Module** - I2C Master/Slave configuration
- **I2C Master Mode** - Protocol timing and state machine
- **SSPADD Register** - Baud rate calculation
- **CCP1 Module** - PWM configuration (RC2)
- **ADCON0** - ADC channel selection
- **SCL/SDA Timing** - I2C bus timing specifications
- **Interrupt Priority** - INT0 handling

---

## 🎓 Skills Learned

This project teaches:

- ✅ **Embedded C Programming** - Register-level control
- ✅ **I2C Communication** - Master mode, timing, protocol
- ✅ **EEPROM Interfacing** - Non-volatile storage
- ✅ **UART Serial Communication** - Data transmission
- ✅ **PWM Motor Control** - Speed regulation
- ✅ **ADC Interfacing** - Analog sensor reading
- ✅ **Interrupt Handling** - Emergency systems
- ✅ **Datasheet Reading** - Microcontroller documentation
- ✅ **Industrial Embedded Design** - Fault logging patterns
- ✅ **Proteus Simulation** - Circuit testing

---

## 📋 Project Structure

```
SMART_INDUSTRIAL_FAULT_LOGGER/
├── newmain.c                         # Main firmware source code
├── industrial_machine_control.jpeg   # System schematic diagram
├── README.md                         # This file
└── LICENSE                           # Project license (MIT)
```

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. **Fork** this repository
2. **Create a feature branch** (`git checkout -b feature/improvement`)
3. **Commit changes** (`git commit -m 'Add feature'`)
4. **Push to branch** (`git push origin feature/improvement`)
5. **Open a Pull Request**

Possible improvements:
- Enhanced temperature logging with timestamps
- Data visualization dashboard
- Real-time trending and alerts
- Extended EEPROM support (24C256+)
- Graphical LCD interface upgrade
- Wireless IoT integration (WiFi/Bluetooth)

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

**MIT License Summary:**
- ✅ Free to use, modify, and distribute
- ✅ Must include license and copyright notice
- ⚠️ Provided AS-IS with no warranty

---

## 📧 Contact & Support

For questions, bug reports, or suggestions:
- Open an issue on GitHub
- Check existing issues first

---

## 🙏 Acknowledgments

This project demonstrates real-world embedded systems concepts used in industrial:
- Predictive maintenance systems
- Equipment monitoring
- Fault diagnostics
- Safety systems

Perfect for learning advanced microcontroller programming!

---

**Last Updated:** June 2026  
**Status:** ✅ Complete and documented
