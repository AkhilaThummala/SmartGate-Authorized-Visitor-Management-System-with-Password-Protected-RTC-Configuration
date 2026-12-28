# SmartGate – Authorized Visitor Management System

**An Embedded C and ARM7-based Visitor Management System using LPC2148**

SmartGate is an embedded systems project developed using the **LPC2148 ARM7 microcontroller** to manage visitor entry and exit operations. The system validates predefined visitor IDs, records entry and exit timestamps, tracks current occupancy, and calculates visit duration.

It also includes a password-protected administrator interface that allows authorized users to configure the Real-Time Clock (RTC).

The system uses a 16×2 LCD for displaying information, a 4×4 keypad for user interaction, GPIO switches for entry and exit operations, and UART communication for serial monitoring.

## Project Objectives

- Authenticate visitors using predefined IDs stored in Flash memory.
- Register visitor entry and exit operations.
- Prevent duplicate entries and invalid exit operations.
- Maintain real-time visitor occupancy.
- Calculate individual visitor stay duration.
- Implement password-protected administrator access.
- Allow secure RTC date and time configuration.
- Display system status and errors on a 16×2 LCD.
- Transmit timestamped transaction logs through UART0.

## Hardware Components

| Component | Purpose |
|---|---|
| LPC2148 ARM7 | Main microcontroller |
| 16×2 LCD | Display and monitoring |
| 4×4 Keypad | Visitor ID and admin input |
| GPIO Switches | Entry and exit control |
| Admin Switch (EINT1) | Administrator access request |
| RTC | Date and time management |
| MAX232 | UART communication |
| PC Serial Terminal | Monitoring transaction logs |

## Technologies Used

- Embedded C
- ARM7 (LPC2148)
- Keil µVision IDE
- GPIO Programming
- External Interrupts (EINT1)
- VIC (Vectored Interrupt Controller)
- Real-Time Clock (RTC)
- UART Serial Communication
- LCD Interfacing
- Matrix Keypad Interfacing

## System Architecture

The system integrates the keypad, GPIO switches, RTC, LCD and UART peripherals with the LPC2148 microcontroller.

**Working flow:**

1. The visitor enters a predefined ID using the keypad.
2. The system validates the ID against the Flash database.
3. The visitor presses the entry switch to register entry.
4. The RTC timestamp is recorded and occupancy is updated.
5. During exit, the system records the exit timestamp and calculates visit duration.
6. The administrator can request configuration access using the EINT1 switch.
7. After successful password authentication, the administrator can modify RTC settings.
8. All important events are transmitted through UART0.

   
<img width="1536" height="1024" alt="SmartGate System Architecture Diagram (1)" src="https://github.com/user-attachments/assets/9a0090e0-3763-435f-a305-271fb53eafe4" />



## Administrator Authentication

SmartGate includes a password-protected administrator configuration mode.

- Administrator access is requested using an external interrupt (EINT1).
- Password input is masked on the LCD.
- Three incorrect attempts trigger a temporary lockout.
- Successful authentication enables RTC configuration.
- RTC updates are permitted only when visitor occupancy is zero.
- Invalid date and time values are rejected.
- Administrator activity and RTC changes are recorded through UART.

## Key Hardware Connections

| Interface | LPC2148 Pins |
|---|---|
| Entry Switch | P0.18 |
| Exit Switch | P0.19 |
| Admin Switch / EINT1 | P0.3 |
| Keypad Rows | P1.16–P1.19 |
| Keypad Columns | P1.20–P1.23 |
| UART0 TX / RX | P0.0 / P0.1 |
| LCD Data D0–D7 | P0.8–P0.15 |
| LCD RS / EN | P0.16 / P0.17 |

## Project Demonstration

Hardware implementation and output photographs are included below.

### Hardware Setup

<!-- Add hardware setup photograph here -->

### LCD Output

<!-- Add LCD output photographs here -->

### Keypad and Visitor Authentication

<!-- Add keypad operation photographs here -->

### Visitor Entry and Exit

<!-- Add entry and exit output photographs here -->

### Administrator Authentication and RTC Configuration

<!-- Add administrator mode photographs here -->

### UART Serial Monitoring

<!-- Add UART terminal output screenshot here -->

## Testing and Validation

The following operations are considered during system validation:

- Authorized visitor ID acceptance.
- Unauthorized visitor ID rejection.
- Successful visitor entry and exit.
- Duplicate entry prevention.
- Invalid exit prevention.
- Administrator password validation.
- Temporary lockout after incorrect password attempts.
- RTC date and time validation.
- RTC configuration restriction during active occupancy.
- Timestamped UART event logging.

## Advantages

- Provides automated visitor entry and exit management.
- Prevents unauthorized IDs from being accepted.
- Tracks visitor occupancy and visit duration.
- Provides administrator-controlled RTC configuration.
- Supports standalone operation without internet connectivity.
- Provides real-time monitoring through LCD and UART.

## Limitations

- Visitor IDs are predefined in Flash memory.
- Visitor records are maintained in RAM and are lost after reset.
- Administrator credentials are predefined.
- Historical logs require PC-side serial capture.
- The system does not provide remote administration.

## Future Enhancements

- Add EEPROM for persistent visitor records.
- Implement dynamic visitor registration and deletion.
- Add RFID-based visitor authentication.
- Integrate ESP8266 for Wi-Fi connectivity.
- Develop a cloud-based visitor monitoring dashboard.
- Implement remote administrator access.
- Add cloud synchronization and historical reports.

## Learning Outcomes

Through this project, I gained practical experience in:

- ARM7 microcontroller programming.
- Embedded C development.
- Peripheral interfacing and register-level programming.
- GPIO and external interrupt configuration.
- RTC and timer programming.
- UART serial communication.
- Hardware debugging and system integration.

## Project Information

**Project Name:** SmartGate – Authorized Visitor Management System  
**Microcontroller:** LPC2148 (ARM7)  
**Programming Language:** Embedded C  
**Development Environment:** Keil µVision  
**Category:** Embedded Systems / Microcontrollers

---

**Note:** This project is intended for educational and laboratory demonstration purposes. The predefined credentials are demonstration credentials and are not suitable for production security systems.
