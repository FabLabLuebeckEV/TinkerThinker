# CH32V003-Coprozessor (nächste Platine nach V4.7)

Arbeitsstand des Branches `feature/ch32-coprocessor`. Die Herleitung, Quellen und Fehler der ursprünglichen Gemini-Planung stehen in [`docs/Bewertung_CH32V003_Coprozessor.md`](../docs/Bewertung_CH32V003_Coprozessor.md).

## Entscheidungen (Marco, 02.12.2026)

- Coprozessor: **WCH CH32V003F4P6**, TSSOP-20, LCSC C5187096.
- Aufgaben des CH32: Servo-PWM (8, optional 10), Motorstrom aller 4 Motoren für die Überlasterkennung, Notabschaltung der Servos, wenn der ESP schweigt.
- **Kein Strommess-Verstärker.** Der INA2180 entfällt ersatzlos. Die 200-mΩ-Shunts an AISEN/BISEN gehen über 1 kΩ / 100 nF direkt an den CH32-ADC. Auflösung ca. 16 mA pro Stufe, Genauigkeit ca. ±100 mA. Das reicht für Überlast.
- Daten über den vorhandenen I2C-Bus. **SWIO nur zum Flashen.**
- Der ESP32 flasht den CH32 selbst. Kein Flashen bei der Bestückung, kein externer Programmer.
- ESP-Pins: maximal 2, nämlich SWIO und ein Schalter für die CH32-Versorgung (kein NRST).

## Hardware-Schnittstelle (Entwurf)

### ESP32

| GPIO | Funktion | Hinweis |
|---|---|---|
| 21 / 22 | I2C SDA / SCL | Bus wie V4.7, 10 k Pull-ups auf 3,3 V |
| 33 | SWIO | Open-Drain, Pull-up 1-2,2 kΩ an die **geschaltete** CH32-Versorgung |
| 17 | CH32_PWR | Gate P-MOSFET 20P09L (C21882490), High-Side-Schalter für VDD des CH32 |

Durch den Wegfall der Servo-Pins werden außerdem GPIO 13, 23, 18, 19 und 5 frei, durch den Wegfall des INA2180 noch GPIO 34 und 36 (nur Eingang). Der SPI-Header wird wieder echtes SPI.

### CH32V003F4P6

| Pin | Port | Funktion | Peripherie |
|---|---|---|---|
| 1 | PD4 | Servo 1 | TIM2_CH1 |
| 20 | PD3 | Servo 2 | TIM2_CH2 |
| 10 | PC0 | Servo 3 | TIM2_CH3 |
| 4 | PD7 | Servo 4 | TIM2_CH4, NRST per Option Byte aus (RST_MODE=11) |
| 13 | PC3 | Servo 5 | TIM1_CH3 |
| 8 | PD0 | Servo 6 | TIM1_CH1N (CH1 aus, PD2 ist ADC) |
| 15 | PC5 | Servo 7 | GPIO, Flanke im TIM1-CC2-Interrupt |
| 16 | PC6 | Servo 8 | GPIO, Flanke im TIM1-CC4-Interrupt |
| 2 | PD5 | Servo 9 (optional) | GPIO, Interrupt |
| 3 | PD6 | Servo 10 (optional) | GPIO, Interrupt |
| 6 | PA2 | Strom Motor 1 (U5 AISEN) | ADC A0 |
| 5 | PA1 | Strom Motor 2 (U5 BISEN) | ADC A1 |
| 14 | PC4 | Strom Motor 3 (U6 AISEN) | ADC A2 |
| 19 | PD2 | Strom Motor 4 (U6 BISEN) | ADC A3 |
| 11 / 12 | PC1 / PC2 | I2C SDA / SCL | I2C1 ohne Remap, 5-V-tolerant |
| 18 | PD1 | SWIO | nie als GPIO umbelegen |
| 17 | PC7 | Reserve | z. B. Status-LED |
| 9 / 7 | VDD / VSS | 3,3 V geschaltet / GND | 100 nF direkt am Pin |

- TIM1 und TIM2 laufen mit 1 MHz (PSC 47) und einer Periode von 20 ms (ARR 19999).
- Die Servo-Signale gehen wie heute über 2N7002-Pegelwandler auf 5 V. Deren 3,3-V-Pull-ups hängen an der geschalteten CH32-Versorgung, damit ein abgeschalteter CH32 nicht über die Pins rückgespeist wird.

## I2C-Registertabelle (Entwurf)

- Slave-Adresse: Vorschlag **0x2A** (kollidiert nicht mit PCA9685/INA219 auf 0x40, OLED 0x3C, MPU 0x68, BME 0x76/0x77, VL53L0X 0x29). Sie steht im Build fest.
- Alle Werte sind Little Endian.

| Adresse | Größe | R/W | Name | Inhalt |
|---|---|---|---|---|
| 0x00 | 2 | R | `ID` | fest 0x5454 („TT“) |
| 0x02 | 2 | R | `FW_VERSION` | Firmware-Version |
| 0x04 | 4 | R | `FW_CRC32` | CRC32 des laufenden Images |
| 0x08 | 2 | R | `STATUS` | Bit 0-3 Überlast Motor 1-4, Bit 8 Servos aktiv, Bit 9 I2C-Timeout ausgelöst |
| 0x0A | 2 | W | `CONTROL` | Bit 0 Servo-Ausgänge freigeben, Bit 1 Überlast-Flags löschen |
| 0x0C | 2 | R/W | `TIMEOUT_MS` | Servo-Notabschaltung ohne I2C-Schreibzugriff, 0 = aus |
| 0x0E | 2 | R/W | `TIMEOUT_MODE` | 0 = Ausgänge aus, 1 = Position halten |
| 0x10 | 20 | R/W | `SERVO_US[10]` | Pulsbreite in µs, 0 = Kanal aus, sonst 500-2500 |
| 0x30 | 8 | R | `MOTOR_ADC[4]` | gefilterte Rohwerte 0-1023 |
| 0x38 | 8 | R/W | `OVERLOAD_RAW[4]` | Schwelle pro Motor (Rohwert), 0 = aus |
| 0x40 | 2 | R/W | `OVERLOAD_MS` | Mindestdauer über der Schwelle |
| 0x44 | 4 | R | `TICK_US` | freilaufender 1-MHz-Zähler für die Takt-Kalibrierung |
| 0x48 | 2 | R/W | `CLOCK_PPM` | Korrektur des HSI in ppm (int16), vom ESP berechnet |

Regeln für die Firmware:
- Nach dem Start sind alle Servo-Ausgänge aus, bis `CONTROL` Bit 0 gesetzt ist. So fährt beim Einschalten kein Arm los.
- Servowerte werden doppelt gepuffert und erst beim I2C-STOP übernommen. So liest der Timer nie halb geschriebene 16-Bit-Werte.
- Die Überlast setzt nur ein Flag. Den Motor schaltet der ESP ab, denn er steuert die AT8833.

## Flash-Ablauf (ESP-Seite)

1. Das CH32-Image (`.bin`) wird beim Build in die ESP-Firmware eingebettet, mit Version und CRC32.
2. Beim Start liest der ESP über I2C `ID`, `FW_VERSION` und `FW_CRC32`.
3. Weicht ein Wert ab oder antwortet der CH32 nicht, flasht der ESP über SWIO neu:
   1. Versorgung aus, 300 ms warten, wieder ein.
   2. Halt-Schleife (wie minichlink-Unbrick).
   3. Option Bytes setzen (RST_MODE=11).
   4. Löschen, schreiben.
   5. Zurücklesen und den CRC prüfen.
4. Schlägt die Prüfung fehl, versucht er es höchstens dreimal. Danach meldet er einen Fehler im Log und in der Web-UI. Kein stilles Weiterlaufen.

## Arbeitspakete

Aufwände sind Schätzungen.

### Phase 1: Steckbrett (ESP32-DevKit + CH32V003-Devboard, z. B. WeAct)
- [ ] ch32fun als Submodul unter `coprocessor/ch32v003/ch32fun`, Build per Makefile/CI (0,5 Tag).
- [ ] CH32-Firmware: I2C-Slave mit Registertabelle, TIM1/TIM2-PWM, Interrupt-Kanäle, ADC mit Filter und Überlast, Timeout (1-2 Tage).
- [ ] SWIO-Treiber für den klassischen ESP32. Vorlage: `cnlohr/esp32s2-cookbook/ch32v003programmer` und `ch32fun/minichlink/funprog`. RMT oder IRAM-Bitbang (1-2 Tage).
- [ ] Testprogramm ESP: 50-mal flashen mit CRC bei aktivem Wi-Fi und BT, Fehlerrate protokollieren.
- [ ] Servo-Jitter und Pulsbreiten mit dem Oszilloskop messen, HSI-Kalibrierung über `TICK_US` prüfen.

### Phase 2: Integration in die Firmware
- [ ] `main/Ch32Flasher.*` (SWIO, Versionsprüfung, Update beim Boot).
- [ ] `main/CoprocessorClient.*` (Registerzugriff, Status-Polling ca. 20 Hz).
- [ ] `ServoController`: Backend LEDC oder CH32 je nach Board-Variante (Config-Schlüssel, Default wie V4.7).
- [ ] Motorstrom und Überlast aus `MOTOR_ADC` bzw. `STATUS` statt GPIO34/36.
  - Basis dafür ist der Stall-Schutz aus `feature/bt-coex`, den `main` noch nicht hat. Vor Phase 2 klären, auf welchen Branch das aufsetzt.
- [ ] Web-UI: Coprozessor-Status (Version, Flash-Ergebnis, Überlast) auf der Konfigurationsseite.

### Phase 3: Platine
- [ ] Schaltplan nach der Tabelle oben, INA2180 und R46-R51 raus, 8 bis 10 Servo-Header.
- [ ] Prototyp bestücken, Rückspeisung bei abgeschaltetem CH32 messen.

## Offene Punkte

- Ob der Boot-Bereich (1920 B) später für einen eigenen Bootloader gebraucht wird: aktuell nein, SWIO reicht.
- Servo 9/10 nur, wenn kein Servostrom gemessen wird. Entscheidung offen.
- I2C-Adresse 0x2A gegen die tatsächlich genutzten Sensoren prüfen.
