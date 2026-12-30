import os, shutil, zipfile, textwrap

base = "/mnt/data"
out = os.path.join(base, "smartgate-github-starter")
img_dir = os.path.join(out, "images")
docs_dir = os.path.join(out, "docs")
os.makedirs(img_dir, exist_ok=True)
os.makedirs(docs_dir, exist_ok=True)

image_map = {
    "SG_home.webp": "01-system-home-menu.webp",
    "when_Entry_switch_pressed.webp": "02-visitor-id-entry-prompt.webp",
    "when Admin switch pressed.webp": "03-admin-mode-access.webp",
    "admin_password.webp": "04-admin-password-prompt.webp",
    "time_initialization.webp": "05-rtc-date-time-display.webp",
    "admin_mode_menu.webp": "06-admin-rtc-menu.webp",
    "after_date_set.webp": "07-date-configuration.webp",
    "amin_mode_granted.webp": "08-admin-access-granted.webp",
    "after_visitor_went_inside.webp": "09-visitor-entry-status.webp",
    "after_exit_ok.webp": "10-visitor-exit-confirmation.webp",
    "visitor_duration_after_exit.webp": "11-visit-duration-display.webp",
}
for src, dst in image_map.items():
    shutil.copy2(os.path.join(base, src), os.path.join(img_dir, dst))

pdf_src = os.path.join(base, "SmartGate - Authorized Visitor Management System with Password-Protected RTC Configuration (2).pdf")
shutil.copy2(pdf_src, os.path.join(docs_dir, "SmartGate-Project-Specification.pdf"))

readme = r"""# SmartGate – Authorized Visitor Management System

An embedded visitor entry and exit management system developed using the **LPC2148 ARM7 microcontroller**. SmartGate validates predefined visitor IDs, records entry and exit events, calculates visit duration, maintains the current occupancy count, and provides password-protected administrator access for configuring the Real-Time Clock (RTC).

The system uses a 4×4 keypad and a 16×2 LCD for local interaction. UART0 can transmit timestamped event logs to a PC terminal.

> **Project status:** Hardware demonstration photographs are included in this repository. Add the tested Keil µVision project and source files to the repository before describing the project as a fully reproducible software build.

## Features

- Validates visitor IDs against a predefined list stored in Flash program memory.
- Registers visitor entry and exit using GPIO switches.
- Prevents duplicate entry and rejects exit attempts for visitors who are not currently inside.
- Maintains the number of visitors currently inside.
- Uses the LPC2148 internal RTC to timestamp visitor transactions.
- Calculates and displays visit duration after exit.
- Provides administrator access through an external interrupt (EINT1).
- Protects RTC date and time configuration with a keypad-entered administrator password.
- Displays prompts, results, and errors on a 16×2 LCD.
- Sends timestamped event information through UART0 to a PC serial terminal.

## Hardware Used

| Component | Purpose |
|---|---|
| LPC2148 ARM7 development board | Main controller |
| 16×2 LCD | Prompts, menus, date/time and visitor status |
| 4×4 matrix keypad | Visitor ID, administrator password and RTC input |
| SW1 | Visitor entry |
| SW2 | Visitor exit |
| SW3 / EINT1 | Administrator-mode request |
| 32.768 kHz RTC crystal | RTC time base |
| UART0 and MAX232 | Serial communication with a PC |
| Regulated power supply | Board power |

## Pin Configuration

| Interface | LPC2148 pin | Function |
|---|---|---|
| Entry switch (SW1) | P0.18 | GPIO input |
| Exit switch (SW2) | P0.19 | GPIO input |
| Admin switch (SW3) | P0.3 / EINT1 | Falling-edge interrupt |
| Keypad rows | P1.16–P1.19 | GPIO outputs |
| Keypad columns | P1.20–P1.23 | GPIO inputs |
| UART0 TX | P0.0 | Serial transmit |
| UART0 RX | P0.1 | Serial receive |
| LCD data D0–D7 | P0.8–P0.15 | 8-bit LCD data |
| LCD RS | P0.16 | LCD register select |
| LCD EN | P0.17 | LCD enable |
| LCD RW | GND | Write-only LCD operation |
| RTC | Internal LPC2148 RTC | Date and time |

Check the actual trainer-board wiring and the source-code pin definitions before using this table as a wiring guide.

## How It Works

### 1. System initialization
The controller initializes the LCD, GPIO, keypad, RTC, timers, EINT1/VIC and UART0. The LCD displays the current date/time and visitor occupancy.

### 2. Visitor identification
The visitor enters a four-digit ID using the 4×4 keypad and confirms it with `#`. The controller checks the ID against the predefined Flash database. Unknown IDs are rejected.

### 3. Visitor entry
After a valid ID is entered, the entry switch (SW1) is pressed. If the visitor is not already inside, the system records the RTC entry timestamp, marks the visitor as inside and increments the occupancy count.

### 4. Visitor exit
The visitor enters the ID and presses the exit switch (SW2). If that visitor is currently inside, the controller records the exit timestamp, calculates the visit duration and decrements occupancy. An invalid exit is rejected.

### 5. Administrator authentication and RTC configuration
The administrator switch (SW3) requests administrator mode through EINT1. The LCD prompts for a password. After successful authentication, the administrator can select date or time configuration and enter the new value using the keypad.

RTC changes should be validated before being applied. The project specification restricts RTC editing to periods when occupancy is zero, so that visit-duration calculations are not affected.

## Keypad Controls

| Key | Action |
|---|---|
| `0–9` | Enter visitor ID, password, date or time |
| `#` | Confirm input |
| `*` | Clear or cancel input |
| `1` / `2` in admin menu | Select date / time |
| `D` | Exit administrator mode |

## Communication and Development Details

- Controller: LPC2148 (ARM7)
- Development environment: Keil µVision
- Language: Embedded C (register-level programming)
- CCLK: 60 MHz
- PCLK: 15 MHz
- UART0: 9600 baud, 8 data bits, no parity, 1 stop bit (8N1)
- Interrupt: EINT1, falling-edge triggered

Keep the EINT1 interrupt service routine short: set a request flag, clear the interrupt and acknowledge the VIC. Handle LCD, keypad, RTC and UART operations in the main program loop.

## Hardware Demonstration

The following photographs show the SmartGate trainer-board setup and example LCD states captured during the demonstration.

### System board and initial menu

The LPC2148 development board is connected to the LCD, keypad and GPIO controls. The initial LCD menu provides date, time and exit options.

![SmartGate board and home menu](images/01-system-home-menu.webp)

### Visitor ID input

The LCD prompts the user to enter a visitor ID before an entry or exit transaction is processed.

![Visitor ID entry prompt](images/02-visitor-id-entry-prompt.webp)

### Administrator access

The administrator switch requests the protected administrator mode. The LCD shows the access/password flow.

![Administrator mode access](images/03-admin-mode-access.webp)

![Administrator password prompt](images/04-admin-password-prompt.webp)

### RTC display and configuration

The LCD displays the RTC date and time. The administrator menu provides options to configure the date and time.

![RTC date and time display](images/05-rtc-date-time-display.webp)

![Administrator RTC menu](images/06-admin-rtc-menu.webp)

![Date configuration screen](images/07-date-configuration.webp)

![Administrator access granted](images/08-admin-access-granted.webp)

### Visitor entry and exit results

These photographs show example visitor status and exit feedback on the LCD, including the visit-duration display.

![Visitor entry status](images/09-visitor-entry-status.webp)

![Visitor exit confirmation](images/10-visitor-exit-confirmation.webp)

![Visit duration display](images/11-visit-duration-display.webp)

## Suggested Software Structure

Organize the Keil project into reusable modules:

```text
SmartGate/
├── README.md
├── docs/
│   └── SmartGate-Project-Specification.pdf
├── images/
│   ├── 01-system-home-menu.webp
│   ├── 02-visitor-id-entry-prompt.webp
│   └── ...
└── source/
    ├── main.c
    ├── lcd.c
    ├── lcd.h
    ├── gpio.c
    ├── gpio.h
    ├── keypad.c
    ├── keypad.h
    ├── rtc.c
    ├── rtc.h
    ├── timer.c
    ├── timer.h
    ├── interrupt.c
    ├── interrupt.h
    ├── uart.c
    ├── uart.h
    ├── database.c
    ├── database.h
    ├── visitor.c
    ├── visitor.h
    ├── menu.c
    └── menu.h
```

This is a suggested organization based on the project specification. Include only files that actually exist in your implementation.

## Validation Checklist

| Test | Expected behaviour |
|---|---|
| Authorized visitor ID | Accepted |
| Unknown visitor ID | Rejected |
| Valid ID followed by SW1 | Entry recorded |
| Duplicate entry | Rejected |
| Visitor inside followed by SW2 | Exit and duration recorded |
| Visitor not inside followed by SW2 | Rejected |
| Administrator switch | Password prompt displayed |
| Incorrect administrator password | Access denied |
| Repeated failed passwords | Temporary lockout |
| Correct administrator password | RTC menu enabled |
| Invalid date/time | Rejected without changing RTC |
| RTC edit while visitors are inside | Rejected |
| Valid RTC edit | New date/time applied and logged |

## Limitations

- Visitor IDs are fixed in Flash and require firmware changes to add or remove IDs.
- The demonstration administrator password is stored in firmware; this is not suitable for production security.
- Visitor transaction records held in RAM are lost after reset.
- Historical logs need to be captured by a connected PC.
- An accepted visitor ID does not independently verify a person's identity.
- The basic version does not provide remote administration.

## Future Improvements

- Add external EEPROM for persistent visitor records and transaction history.
- Support administrator-managed visitor registration and password changes.
- Add Wi-Fi connectivity for authenticated cloud synchronization.
- Build a dashboard for live occupancy and visitor reports.
- Add RFID or individual credentials for stronger identity verification.
- Add authenticated network time synchronization.

## Repository Contents

- `README.md` – project overview, hardware details, working principle and demonstration photographs.
- `images/` – LCD and hardware demonstration photographs.
- `docs/` – project specification PDF.
- `source/` – add the actual Keil µVision project and Embedded C source files here.

## Safety and Security Note

The example credentials in the project specification are for laboratory demonstration only. Do not use hardcoded demonstration credentials or the basic RAM-only record design in a real access-control deployment.

## License

Add a license if you want others to reuse, modify or distribute this project. Until a license is added, do not assume that the repository grants reuse rights.
"""
with open(os.path.join(out, "README.md"), "w", encoding="utf-8") as f:
    f.write(readme)

zip_path = os.path.join(base, "SmartGate-GitHub-Starter.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for root, dirs, files in os.walk(out):
        for name in files:
            full = os.path.join(root, name)
            arc = os.path.relpath(full, out)
            z.write(full, arc)

readme_path = os.path.join(out, "README.md")
print("Created:", readme_path)
print("Created:", zip_path)
print("Images:", len(image_map))
