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
- The entered ID is compared with the predefined authorized visitor IDs available in the firmware.
- Unauthorized visitor IDs are rejected.

### 3.2 Visitor Entry Management

- The visitor activates the entry switch (SW1) and enters their authorized visitor ID using the keypad.
- The system checks whether the visitor is already inside.
- If authorized and not already inside, entry is accepted.
- The current RTC timestamp is stored as the entry time.
- The visitor occupancy count is incremented.

### 3.3 Visitor Exit Management

- The visitor activates the exit switch (SW2) and enters their authorized visitor ID using the keypad.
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
| LPC2148 ARM7 Development Board | Main processing and control unit |
| 16×2 LCD | Displays visitor information and system messages |
| 4×4 Matrix Keypad | Accepts visitor IDs and administrator passwords |
| Entry Switch (SW1) | Initiates visitor entry operation |
| Exit Switch (SW2) | Initiates visitor exit operation |
| Admin Switch (SW3) | Triggers administrator access through EINT1 |
| Internal RTC | Maintains date and time information |
| 32.768 kHz Crystal | Provides the RTC clock reference |
| MAX232 | Converts UART logic-level signals to RS232 voltage levels |
| USB Power Supply | Supplies power to the development board |
| LED Indicators | Provides visual indication of system status |

## 5. Software Requirements

| Requirement | Specification |
|---|---|
| Programming Language | Embedded C |
| Microcontroller | LPC2148 |
| Controller Architecture | ARM7TDMI-S |
| IDE | Keil µVision |
| Compiler | ARM Compiler |
| Communication Protocol | UART |
| Serial Interface | UART0 |
| Display Interface | 8-bit LCD interface |
| Input Interface | GPIO and 4×4 Matrix Keypad |
| Interrupt Mechanism | External Interrupt (EINT1) |
| Debugging and Simulation | Keil µVision / Proteus (if used) |

## 6. System Architecture

The LPC2148 ARM7 microcontroller acts as the central processing unit and coordinates all the connected peripherals and system modules.

The 4×4 matrix keypad is used to enter visitor IDs and administrator passwords. Dedicated GPIO switches initiate visitor entry and exit operations, while the external interrupt (EINT1) provides administrator access.

The internal RTC maintains the current date and time, which are used to record visitor entry and exit timestamps and calculate visit durations.

The 16×2 LCD displays system prompts, visitor information, authentication results and occupancy details.

UART0 provides serial communication with an external PC terminal for transmitting visitor transaction information.

**Main System Modules:**

1. LPC2148 Microcontroller
2. Keypad Interface
3. LCD Interface
4. GPIO Interface
5. RTC Module
6. External Interrupt Module
7. UART Communication Module
8. Visitor Database Management

**System Architecture Diagram:**

<img width="1536" height="1024" alt="SmartGate System Architecture Diagram (1)" src="https://github.com/user-attachments/assets/1696af2b-2731-4841-8c3c-3c3134105ba4" />

## 7. Working Principle

### 7.1 System Initialization

When the system is powered ON, the LPC2148 initializes all the required peripherals.

The following modules are initialized:

- GPIO
- LCD
- Keypad
- RTC
- UART0
- External Interrupt (EINT1)
- Timer

After initialization, the LCD displays the project name, current date, time and visitor occupancy count.

### 7.2 Visitor ID Verification

1. The visitor enters their unique ID using the keypad.
2. The entered ID is confirmed using the `#` key.
3. The controller compares the entered ID with the predefined authorized visitor database.
4. If the ID is valid, the system proceeds with the requested visitor operation.
5. If the ID is invalid, access is rejected.

### 7.3 Visitor Entry Process

1. Press the entry switch (SW1).
2. Enter the authorized visitor ID using the keypad.
3. Confirm the entered ID.
4. The controller verifies the visitor's authorization.
5. The system checks whether the visitor is already inside.
6. If the visitor is not inside, the entry is accepted.
7. The current RTC timestamp is stored as the entry time.
8. The visitor status is updated to IN.
9. The occupancy count is incremented.

### 7.4 Visitor Exit Process

1. Press the exit switch (SW2).
2. Enter the authorized visitor ID using the keypad.
3. Confirm the entered ID.
4. The controller verifies the visitor's authorization.
5. The system checks whether the visitor is currently inside.
6. If the visitor is inside, the exit is accepted.
7. The current RTC timestamp is recorded as the exit time.
8. The visit duration is calculated using the entry and exit timestamps.
9. The visitor status is updated to OUT.
10. The occupancy count is decremented.

### 7.5 Administrator Mode

1. The administrator presses the admin switch.
2. An external interrupt (EINT1) is generated.
3. The interrupt service routine sets an administrator request flag.
4. The main program detects the request.
5. The LCD displays the administrator password prompt.
6. The administrator enters the password using the keypad.
7. The controller verifies the entered password.
8. If authentication is successful, administrator mode is enabled.
9. Repeated unsuccessful password attempts result in a temporary access lockout.
10. The administrator can access the RTC configuration options.

### 7.6 Date and Time Configuration

After successful administrator authentication:

- Select option 1 to configure the date.
- Select option 2 to configure the time.
- Enter the required values using the keypad.
- Confirm the entered values.
- The system validates the entered date and time.
- The RTC is updated with the new values.

RTC configuration is restricted when visitors are inside to avoid affecting visit-duration calculations.

### 7.7 Visitor Duration Calculation

1. The entry timestamp is recorded when a visitor enters.
2. The exit timestamp is recorded when the visitor leaves.
3. The system calculates the difference between the two timestamps.
4. The total visitor duration is displayed on the LCD.

## 8. Hardware Connections

The SmartGate system is implemented using the LPC2148 ARM7 development board. Various peripherals are interfaced with the microcontroller to perform visitor identification, entry and exit operations, administrator authentication and date/time management.

### 8.1 LPC2148 Pin Connections

| Peripheral | LPC2148 Pin | Function |
|---|---|---|
| UART0 TX | P0.0 | Serial data transmission |
| UART0 RX | P0.1 | Serial data reception |
| Admin Interrupt | P0.3 / EINT1 | Administrator mode request |
| LCD Data Lines | P0.8–P0.15 | 8-bit LCD data communication |
| LCD RS | P0.16 | Register Select |
| LCD EN | P0.17 | Enable signal |
| Entry Switch (SW1) | P0.18 | Visitor entry operation |
| Exit Switch (SW2) | P0.19 | Visitor exit operation |
| Keypad Rows | P1.16–P1.19 | Keypad row scanning |
| Keypad Columns | P1.20–P1.23 | Keypad column detection |

*Note: Pin assignments should be verified against the final source code and actual trainer-board wiring.*

### 8.2 LCD Interfacing

The 16×2 LCD is used to display system messages, visitor information, administrator authentication prompts and RTC date/time information.

The LCD is interfaced with the LPC2148 using GPIO pins.

**LCD connections:**

- Data pins are connected to GPIO P0.8–P0.15.
- RS is connected to P0.16.
- EN is connected to P0.17.
- RW is connected to GND for write-only operation.

### 8.3 4×4 Matrix Keypad Interfacing

The 4×4 matrix keypad is used for:

- Entering visitor IDs.
- Entering administrator passwords.
- Selecting menu options.
- Configuring RTC date and time.

The keypad uses four row lines and four column lines connected to LPC2148 GPIO pins.

### 8.4 Entry and Exit Switches

Push-button switches are used to initiate visitor entry and exit operations.

- Entry switch (SW1): Initiates visitor entry.
- Exit switch (SW2): Initiates visitor exit.
- Admin switch (SW3): Generates an external interrupt (EINT1) to request administrator access.

### 8.5 UART and MAX232 Interfacing

UART0 provides serial communication between the LPC2148 and an external computer.

The MAX232 IC converts the microcontroller's UART logic-level signals into RS232 voltage levels, allowing communication with an RS232-compatible serial interface.

### 8.6 RTC Interfacing

The internal Real-Time Clock of the LPC2148 maintains the current date and time.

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

The 16×2 LCD provides the user interface for the SmartGate system. It displays prompts, system information and operation results during visitor and administrator activities.

The LCD displays:

- System startup information.
- Visitor ID entry prompt.
- Administrator password prompt and authentication status.
- Current RTC date and time.
- RTC date and time configuration menu.
- Visitor entry and exit status.
- Visitor visit duration.
- Current visitor occupancy count.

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

The SmartGate system uses the LPC2148 External Interrupt (EINT1) to request administrator access.

When the administrator switch (SW3) is pressed, the following sequence takes place:

1. The EINT1 pin detects the external interrupt.
2. The Vectored Interrupt Controller (VIC) handles the interrupt request.
3. The interrupt service routine (ISR) sets an administrator request flag.
4. The interrupt flag is cleared.
5. The main program checks the administrator request flag.
6. The administrator authentication process is initiated.
7. The administrator is prompted to enter the password using the keypad.

**Important Implementation Note:**

The interrupt service routine is kept short. It handles the interrupt event and sets a request flag. Operations such as LCD display updates, keypad scanning and password verification are handled by the main program.

## 12. UART Communication

The SmartGate system uses the UART0 serial communication interface of the LPC2148 microcontroller to transmit system information to an external computer.

The UART interface helps monitor visitor transactions and administrator activities through a serial terminal.

### 12.1 UART0 Configuration

UART0 is used for serial data transmission and reception.

- **TX Pin:** P0.0
- **RX Pin:** P0.1
- **Communication Interface:** UART0
- **External Interface:** MAX232 and PC serial terminal

### 12.2 Purpose of UART Communication

UART communication is used to:

- Display system startup messages.
- Report authorized visitor entry and exit events.
- Report unauthorized visitor ID attempts.
- Monitor administrator authentication events.
- Report RTC configuration updates.
- Provide information for debugging and testing.

### 12.3 UART Monitoring

The transmitted serial information can be viewed using a serial terminal on a connected computer.

This provides an additional monitoring interface alongside the 16×2 LCD.

## 13. Testing and Validation

The SmartGate system is tested to verify the correct operation of visitor identification, entry and exit management, administrator authentication, RTC configuration and UART communication.

The following test cases are used to validate the system:

| Test Case | Expected Result |
|---|---|
| Enter an authorized visitor ID | ID accepted |
| Enter an unauthorized visitor ID | Access rejected |
| Register visitor entry using SW1 | Entry timestamp recorded and occupancy incremented |
| Register duplicate entry | Operation rejected |
| Register exit for an active visitor using SW2 | Exit timestamp and visit duration recorded |
| Register exit for a visitor who is not inside | Operation rejected |
| Press administrator switch (SW3) | Password prompt displayed |
| Enter an incorrect administrator password | Authentication rejected |
| Enter incorrect password three times | Temporary lockout activated |
| Enter the correct administrator password | Administrator access granted |
| Configure an invalid date or time | Invalid input rejected |
| Attempt RTC configuration while visitors are inside | Configuration rejected |
| Configure a valid date and time | RTC updated successfully |
| Monitor UART0 output | System events transmitted to the serial terminal |

The test cases help verify the system's functionality and ensure that invalid visitor operations and unauthorized administrator access are handled correctly.

## 14. Advantages

- **Improved Security:** Allows only visitors with predefined authorized IDs to register entry.
- **Visitor Tracking:** Maintains visitor entry and exit records with timestamps.
- **Accurate Duration Calculation:** Calculates the time spent by each visitor inside the premises.
- **Occupancy Monitoring:** Maintains the current visitor count.
- **Password-Protected Administration:** Restricts system configuration to authenticated administrators.
- **RTC Configuration:** Allows administrators to update the system date and time.
- **Real-Time Display:** Displays visitor information and system status on the LCD.
- **Serial Monitoring:** Uses UART communication to transmit visitor transactions and system events.
- **Modular Implementation:** Separates functionality into individual software modules, making the program easier to maintain and extend.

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

