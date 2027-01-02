# SmartGate – Authorized Visitor Management System

## 1. Project Overview

SmartGate is an embedded-based Authorized Visitor Management System developed using the **LPC2148 ARM7 microcontroller** and Embedded C.

The project aims to provide a secure and organized approach to visitor management by validating visitor IDs and recording entry and exit timestamps using the LPC2148 internal Real-Time Clock (RTC).

The system integrates various hardware peripherals, including a 4×4 matrix keypad, 16×2 LCD, GPIO switches and UART communication interface.

An administrator can access protected system configuration options through password authentication using the external interrupt (EINT1).

The project demonstrates the practical implementation of embedded systems concepts, including GPIO interfacing, keypad scanning, LCD interfacing, RTC programming, UART communication and interrupt handling.

## 2. Objectives

- To develop a secure and reliable visitor entry and exit management system.
- To identify visitors using unique identification numbers.
- To prevent unauthorized visitor access.
- To record visitor entry and exit timestamps using the RTC.
- To calculate the total duration of each visitor's stay.
- To maintain the current visitor occupancy count.
- To implement password-protected administrator authentication.
- To provide administrator-controlled RTC date and time configuration.
- To display visitor information and system status through an LCD.
- To implement interrupt-based administrator access using EINT1.
- To enable serial communication for visitor transaction logging using UART0.

## 3. Features

### 3.1 Visitor Identification

- Visitors enter their unique ID using a 4×4 matrix keypad.
- The entered ID is compared with predefined authorized visitor IDs stored in Flash memory.
- Unauthorized visitor IDs are rejected.

### 3.2 Visitor Entry Management

- The visitor enters their ID and activates the entry switch.
- The system checks whether the visitor is already inside.
- If authorized and not already inside, entry is accepted.
- The current RTC timestamp is stored as the entry time.
- The visitor occupancy count is incremented.

### 3.3 Visitor Exit Management

- Visitors enter their ID before exiting.
- The system checks whether the visitor has previously entered.
- If the visitor is inside, the exit is accepted.
- The exit timestamp is recorded.
- The visitor's total duration is calculated.
- The occupancy count is decremented.

### 3.4 Administrator Authentication

- Administrator mode is requested using an external interrupt switch.
- The system prompts the administrator to enter a password.
- Only authenticated administrators can access configuration options.
- Unauthorized password attempts are rejected.
- Administrator access is temporarily locked after repeated failed attempts.

### 3.5 RTC Configuration

- Displays the current date and time.
- Allows the administrator to configure the date.
- Allows the administrator to configure the time.
- Updates the LPC2148 internal RTC.
- Validates the entered date and time before updating.

### 3.6 Visitor Duration Calculation

- Records the visitor's entry timestamp.
- Records the visitor's exit timestamp.
- Calculates the difference between entry and exit times.
- Displays the total visitor duration.

### 3.7 UART Communication

- Uses UART0 for serial communication.
- Sends visitor transaction information to a PC terminal.
- Uses MAX232 for RS232-level voltage conversion.
- Supports timestamped event logging.

## 4. Hardware Components

| Component | Purpose |
|---|---|
| LPC2148 ARM7 | Main microcontroller |
| 16×2 LCD | Displays visitor information |
| 4×4 Matrix Keypad | Visitor ID and password input |
| Entry Switch (SW1) | Visitor entry operation |
| Exit Switch (SW2) | Visitor exit operation |
| Admin Switch (SW3) | Administrator access |
| RTC | Date and time management |
| 32.768 kHz Crystal | RTC clock source |
| MAX232 | UART to RS232 conversion |
| USB Power Supply | Provides board power |
| LED Indicators | Visual hardware indication |

## 5. Software Requirements

- Programming Language: Embedded C
- Microcontroller: LPC2148
- Controller Architecture: ARM7
- IDE: Keil µVision
- Compiler: ARM Compiler
- Communication Protocol: UART
- Display Interface: 8-bit LCD interface
- Input Interface: GPIO and 4×4 Matrix Keypad
- Interrupt: External Interrupt EINT1

## 6. System Architecture

The LPC2148 microcontroller acts as the central processing unit and controls all the connected peripherals.

The keypad is used to enter visitor IDs and administrator passwords. The entry and exit switches initiate visitor transactions.

The RTC provides date and time information, while the LCD displays system prompts and transaction results.

UART communication is used to transmit visitor information to an external PC terminal.

**Main system modules:**

1. LPC2148 Microcontroller
2. Keypad Interface
3. LCD Interface
4. GPIO Interface
5. RTC Module
6. External Interrupt Module
7. UART Communication Module
8. Visitor Database Management

<img width="1536" height="1024" alt="SmartGate System Architecture Diagram (1)" src="https://github.com/user-attachments/assets/1696af2b-2731-4841-8c3c-3c3134105ba4" />

## 7. Working Principle

### 7.1 System Initialization

When the system is powered ON, the LPC2148 initializes the required peripherals.

The following modules are initialized:

- GPIO
- LCD
- Keypad
- RTC
- UART0
- External Interrupt
- Timer

After initialization, the LCD displays the project name, time, date and visitor count
<!--
<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/5039f707-a3bd-4be4-8c0a-793eaf86379b"
           width="450" height="280" style="object-fit: contain;">
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/dc7f17a3-8e51-4a72-9eae-daf7f959eb91"
           width="450" height="280" style="object-fit: contain;">
    </td>
  </tr>
</table>

-->
### 7.2 Visitor ID Verification

1. The visitor enters their ID using the keypad.
2. The entered ID is confirmed using the `#` key.
3. The controller compares the ID with the predefined visitor database.
4. If the ID is valid, the system allows the visitor transaction.
 
6. If the ID is invalid, access is rejected.

### 7.3 Visitor Entry Process

1. Press the entry switch (SW1).
2. Enter the visitor ID. <!-- <img width="519" height="279" alt="when_Entry_switch_pressed" src="https://github.com/user-attachments/assets/621118c1-58b9-4ce2-ac57-59a0ab4f1b45" />   -->
3. The controller checks the visitor's authorization.
4. The system checks whether the visitor is already inside.
5. If the visitor is not inside, the entry is accepted.
6. The current RTC timestamp is stored.
7. The visitor status is updated to IN.
8. The occupancy count is incremented.
  
### 7.4 Visitor Exit Process

1. Enter the visitor ID.
2. Press the exit switch (SW2).
3. The controller verifies the visitor's current status.
4. If the visitor is inside, the exit is accepted.
5. The current RTC timestamp is stored as the exit time.
6. The visit duration is calculated.
   <!-- <img width="524" height="274" alt="visitor_duration_after_exit" src="https://github.com/user-attachments/assets/3679468e-ff89-4ba7-96aa-d347cb7a25c5" />   -->
7. The visitor status is updated to OUT.
  <!--
   <img width="550" height="262" alt="after_exit_ok" src="https://github.com/user-attachments/assets/82f1b7e5-54b4-499a-a024-3f3ab71dca8c" />   -->
8. The occupancy count is decremented.

### 7.5 Administrator Mode

1. The administrator presses the admin switch.
2. An external interrupt (EINT1) is generated.
3. The LCD displays the administrator password prompt.
4. The administrator enters the password using the keypad.
5. The controller verifies the password.
6. If authentication is successful, administrator mode is enabled.
<!--
   <table>
  <tr>
    <td align="center">
      <img width="578" height="281" alt="when Admin switch pressed" src="https://github.com/user-attachments/assets/d0a50558-9270-4469-80c9-0ea71b587179" />
    </td>
    <td align="center">
      <img width="507" height="275" alt="admin_mode_menu" src="https://github.com/user-attachments/assets/b4202764-ffe4-4393-9636-6879b6f97157" />
    </td>
  </tr>
</table>

    -->
7. The administrator can access RTC configuration options.

### 7.6 Date and Time Configuration

After successful administrator authentication:

- Select option 1 to configure the date.
- Select option 2 to configure the time.
- Enter the required values using the keypad.
- Confirm the entered values.
- The RTC is updated with the new date or time.

RTC configuration is restricted when visitors are inside to avoid affecting visit-duration calculations.

## 8. Hardware Connections

The SmartGate system is implemented using the LPC2148 ARM7 development board. Various peripherals are interfaced with the microcontroller to perform visitor identification, entry and exit operations, administrator authentication and date/time management.

### 8.1 LPC2148 Pin Connections

| Peripheral | LPC2148 Pin | Function |
|---|---|---|
| UART0 TX | P0.0 | Serial data transmission |
| UART0 RX | P0.1 | Serial data reception |
| Admin Interrupt | P0.3 / EINT1 | Administrator mode request |
| LCD Data Lines | P0.8–P0.15 | LCD data communication |
| LCD RS | P0.16 | Register Select |
| LCD EN | P0.17 | Enable signal |
| Entry Switch (SW1) | P0.18 | Visitor entry operation |
| Exit Switch (SW2) | P0.19 | Visitor exit operation |
| Keypad Rows | P1.16–P1.19 | Keypad row scanning |
| Keypad Columns | P1.20–P1.23 | Keypad column detection |

*Note: Verify these pin assignments against the final source code and actual trainer-board wiring before using this table as a circuit specification.*

### 8.2 LCD Interfacing

The 16×2 LCD is used to display system messages, visitor information, administrator authentication prompts and RTC date/time information.

The LCD is interfaced with the LPC2148 using GPIO pins.

**LCD connections:**

- Data pins are connected to the configured GPIO data lines.
- RS is used to select command or data mode.
- EN is used to enable LCD operations.
- RW is connected to GND for write-only operation.

### 8.3 4×4 Matrix Keypad Interfacing

The 4×4 matrix keypad is used for:

- Entering visitor IDs.
- Entering administrator passwords.
- Selecting menu options.
- Configuring RTC date and time.

The keypad uses four row lines and four column lines connected to the LPC2148 GPIO pins.

### 8.4 Entry and Exit Switches

Push-button switches are used to initiate visitor entry and exit operations.

- Entry switch (SW1): Initiates visitor entry.
- Exit switch (SW2): Initiates visitor exit.
- Admin switch (SW3): Generates an external interrupt to request administrator mode.

### 8.5 UART and MAX232 Interfacing

UART0 provides serial communication between the LPC2148 and a computer.

The MAX232 IC converts the UART logic-level signals into RS232 voltage levels, allowing communication through the serial port.

### 8.6 RTC Interfacing

The internal Real-Time Clock of the LPC2148 is used to maintain the current date and time.

A 32.768 kHz crystal provides the RTC clock reference.

The RTC is used for recording visitor entry timestamps, exit timestamps and calculating visitor duration.

### 8.7 Hardware Implementation

The complete project is assembled on an LPC2148 ARM7 development board.

The development board provides the necessary interfaces for:

- LCD display.
- 4×4 matrix keypad.
- Push-button switches.
- LED indicators.
- UART communication.
- Microcontroller GPIO connections.

## 9. LCD Display Operations

The 16×2 LCD is used to display the following information:

- Initial system menu.
- Visitor ID entry prompt.
- Administrator password prompt.
- Administrator access granted message.
- RTC date and time.
- Date and time configuration menu.
- Visitor entry confirmation.
- Visitor exit confirmation.
- Visitor duration.
- Current visitor occupancy.

## 10. Hardware Implementation and Demonstration

This section contains the actual hardware implementation and LCD output photographs of the SmartGate system.

### 10.1 LPC2148 Development Board Setup

The project is implemented using an LPC2148 ARM7 development board. The board contains GPIO switches, LEDs, a keypad interface, an LCD interface and serial communication support.

<img width="1108" height="850" alt="Total_ckt" src="https://github.com/user-attachments/assets/e0625499-d544-4c38-a796-5b293648e46c" />


### 10.2 Visitor ID Entry

The LCD prompts the visitor to enter their identification number. After pressing the Entry or Exit switch, the system prompts the visitor to enter their password for authentication before processing the operation

<img width="519" height="279" alt="when_Entry_switch_pressed" src="https://github.com/user-attachments/assets/9bea4f1b-61ba-463d-ad86-761b375660bd" />


### 10.3 Administrator Password Authentication

The administrator is required to enter the configured password using the keypad.

<img width="500" height="253" alt="admin_password" src="https://github.com/user-attachments/assets/da033bc9-f19a-44d8-b8c7-a86ec00da720" />

### 10.4 Administrator Access Granted

After successful password verification, the LCD displays the administrator access confirmation.

<img width="500" height="253" alt="amin_mode_granted" src="https://github.com/user-attachments/assets/ff966a1e-104e-4c4b-a52f-4ae93558c09a" />

### 10.5 RTC Date and Time Display

The internal RTC of the LPC2148 maintains the current date and time, which are displayed on the LCD.

<img width="600" height="372" alt="time_initialization" src="https://github.com/user-attachments/assets/0629e64f-019c-4494-8358-861de7cfae3a" />

### 10.6 RTC Configuration Menu

After successful authentication, the administrator can select the date or time configuration option.

<img width="507" height="275" alt="admin_mode_menu" src="https://github.com/user-attachments/assets/cf456c58-6c82-41ff-828d-1151f8db82d8" />


### 10.7 Date Configuration

The administrator can enter the required date through the keypad.

<img width="470" height="260" alt="date_set" src="https://github.com/user-attachments/assets/9e7fae06-019b-4df3-809c-738d1dbe9153" />

### 10.8 Visitor Duration Display

The system calculates and displays the total time spent by the visitor inside the premises.

<img width="524" height="274" alt="visitor_duration_after_exit" src="https://github.com/user-attachments/assets/fd6b6c8b-363b-4f20-afea-6833e31b9d52" />

## 11. Interrupt Handling

The project uses the LPC2148 External Interrupt (EINT1) to request administrator mode.

When the administrator switch is activated:

1. EINT1 generates an external interrupt.
2. The interrupt is handled through the VIC (Vectored Interrupt Controller).
3. The interrupt service routine sets an administrator request flag.
4. The interrupt flag is cleared.
5. The main program detects the request.
6. The administrator authentication process begins.

The interrupt service routine should remain short. LCD operations and keypad processing should be performed in the main program.

## 12. UART Communication

UART0 is used for serial communication between the LPC2148 and an external computer.

The MAX232 IC converts the voltage levels between the microcontroller UART and RS232 interface.

**UART Configuration:**

| Parameter | Configuration |
|---|---|
| Baud Rate | 9600 |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |
| Mode | Asynchronous |
| Interface | UART0 |

UART communication can be used to monitor visitor transactions and transmit timestamp information.

## 13. Testing and Validation

The following test cases can be used to validate the system.

| Test Case | Expected Result |
|---|---|
| Enter valid visitor ID | ID accepted |
| Enter invalid visitor ID | Access rejected |
| Valid visitor entry | Entry recorded |
| Duplicate visitor entry | Entry rejected |
| Valid visitor exit | Exit recorded |
| Exit without entry | Exit rejected |
| Press administrator switch | Password prompt displayed |
| Enter incorrect password | Access denied |
| Enter correct password | Admin mode enabled |
| Update RTC date | Date updated |
| Update RTC time | Time updated |
| Configure RTC while visitors are inside | Configuration rejected |

## 14. Advantages

- Provides organized visitor management.
- Reduces manual visitor record maintenance.
- Prevents duplicate entry transactions.
- Maintains visitor entry and exit timestamps.
- Calculates visitor stay duration automatically.
- Provides password-protected administrator access.
- Uses an embedded RTC for time management.
- Demonstrates GPIO, UART and interrupt programming.

## 15. Limitations

- Visitor information is predefined in the microcontroller firmware.
- Adding new visitors requires updating the stored database.
- RAM-based visitor records may be lost after a power reset.
- The basic implementation does not provide cloud connectivity.
- Hardcoded passwords are not suitable for production security.
- The system does not independently verify the physical identity of a visitor.

## 16. Future Enhancements

- Integration of RFID-based visitor identification.
- External EEPROM for permanent visitor records.
- Wi-Fi connectivity for remote monitoring.
- Cloud-based visitor management dashboard.
- SMS or email notifications for visitor entry.
- Advanced administrator authentication.
- Automatic visitor reports and analytics.
- Integration with a centralized security management system.

## 17. Applications

- Office buildings.
- Educational institutions.
- Corporate organizations.
- Industrial facilities.
- Laboratories.
- Residential communities.
- Restricted-access premises.

## 18. Skills and Concepts Implemented

This project demonstrates practical implementation of the following embedded systems concepts:

- ARM7 LPC2148 microcontroller programming.
- Embedded C programming.
- GPIO configuration and interfacing.
- Matrix keypad interfacing.
- LCD interfacing.
- RTC programming.
- UART serial communication.
- External interrupt handling.
- Vectored Interrupt Controller (VIC).
- Timer programming.
- Password-based authentication.
- Embedded system debugging.

## 19. Repository Structure

The repository contains the project documentation, hardware implementation photographs, and Embedded C source and header files.

```text
SmartGate/
│
├── README.md
│
├── images/
│   ├── system-setup.jpg
│   ├── visitor-id-entry.jpg
│   ├── admin-password.jpg
│   ├── admin-access-granted.jpg
│   ├── rtc-display.jpg
│   ├── rtc-configuration.jpg
│   ├── date-configuration.jpg
│   └── visitor-duration.jpg
│
├── main.c
│
├── database.c
├── database.h
│
├── declarations.h
├── defines.h
├── types.h
│
├── delay.c
├── delay.h
│
├── gpio.c
├── gpio.h
│
├── interrupt.c
├── interrupt_p.h
│
├── keypad.c
├── keypad.h
│
├── lcd.c
├── lcd.h
├── lcd_defines.h
│
├── menu.c
├── menu.h
│
├── rtc.c
├── rtc.h
│
├── timer.c
├── timer.h
│
├── uart.c
├── uart.h
│
├── visitor.c
└── visitor.h
```

### Source Code Description

| File | Description |
|---|---|
| `main.c` | Main program execution and peripheral initialization |
| `database.c/.h` | Visitor ID validation |
| `declarations.h` | Common function declarations |
| `defines.h` | General system definitions |
| `types.h` | Custom data type definitions |
| `delay.c/.h` | Software delay functions |
| `gpio.c/.h` | GPIO configuration and switch interfacing |
| `interrupt.c` | EINT1 external interrupt handling |
| `interrupt_p.h` | External interrupt declarations |
| `keypad.c/.h` | 4×4 matrix keypad interfacing |
| `lcd.c/.h` | LCD initialization and display operations |
| `lcd_defines.h` | LCD commands and configuration |
| `menu.c/.h` | Administrator authentication and RTC configuration menu |
| `rtc.c/.h` | RTC initialization, date and time operations |
| `timer.c/.h` | Timer initialization and timing operations |
| `uart.c/.h` | UART0 serial communication |
| `visitor.c/.h` | Visitor entry, exit, occupancy and duration management |

*The source files are organized according to their respective hardware interfaces and system functionalities.*

## 20. Conclusion

The SmartGate Authorized Visitor Management System demonstrates the practical application of ARM7-based embedded system development using the LPC2148 microcontroller.

The project integrates visitor identification, entry and exit management, RTC-based timestamp recording, visitor duration calculation and password-protected administrator access.

By combining GPIO, keypad, LCD, UART and interrupt peripherals, the system provides an organized approach to visitor management while demonstrating important embedded C programming concepts.


## Author
**Thummala Akhila**

