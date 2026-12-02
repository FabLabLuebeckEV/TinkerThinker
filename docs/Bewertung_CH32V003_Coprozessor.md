# Bewertung: CH32V003F4P6 als Servo-Coprozessor für die nächste TinkerThinker-Platine

Stand 02.12.2026. Gegenstand ist die Gemini-Session „Alternativen zum PCA9685 für Servos“ (https://share.gemini.google/0iSlFX8i8qeB, erstellt 18.10.2026). Ich habe sie vollständig gelesen und mit Datenblättern, LCSC/JLCPCB und dem V4.7-Stand (`PCB/4.7/`) abgeglichen. An PCB, Firmware und Repo wurde nichts geändert.

## Kurzfazit

**Ändern, dann umsetzen.** Der CH32V003F4P6 ist als Servo- und Mess-Coprozessor eine gute Wahl. Der Plan aus der Gemini-Session hat aber mehrere sachliche Fehler, die vor einem Layout behoben werden müssen:

1. **Flashen:** SWIO (PD1) plus ein vom ESP geschalteter Versorgungsschalter für den CH32, nicht NRST. NRST ist zum Flashen nicht nötig, und zum Wiederbeleben braucht man einen Power-Cycle. Kein Teilen von SDA mit SWIO, kein I2C-Bootloader.
2. **Pins:** Geminis Pin-Tabellen sind teilweise falsch (Timer-Kanäle, Remaps). Mit 6 ADC-Kanälen sind höchstens 6 Servos in echter Hardware-PWM möglich, die anderen 2 laufen per Timer-Interrupt. Korrigierte Belegung siehe Abschnitt 1.
3. **Motorstrom:** Der Tausch des INA2180 gegen günstige OPVs funktioniert, aber nur mit einem echten Rail-to-Rail-Typ. Geminis erste Wahl IDCHIP C395457 ist ein LM358-Klon, genau der Typ, vor dem Gemini selbst warnt. Die Verstärkung muss zu den 200-mΩ-Shunts der V4.7 passen (Faktor ca. 13 statt 16).
4. **Servostrom:** Lieber high-side auf der 6-V-Schiene messen, mit dem vorhandenen INA2180, statt die Servomasse aufzutrennen.
5. **Kosten:** Die angebliche Ersparnis von „2-4 € auf 0,31 €“ stimmt nicht. Die V4.7 hat keinen PCA9685, die Servos laufen über die LEDC des ESP32. Realistisch kosten beide Varianten etwa gleich viel. Der Gewinn liegt woanders: 7 ESP-Pins werden frei, alle 4 Motoren werden gemessen, die Servos messen den Strom.

**Größtes Risiko:** Für den klassischen ESP32 gibt es keinen fertigen SWIO-Programmer. Den muss man aus ch32fun/funprog portieren, Schätzung 1-2 Tage, danach auf Hardware prüfen. Erst wenn das auf einem Steckbrett-Aufbau läuft, lohnt sich das Platinen-Redesign.

---

## Nachtrag 02.12.2026: Entscheidung Marco

Der CH32V003F4P6 wird gekauft. Die Strommessung dient nur der Überlasterkennung, eine grobe Auflösung reicht. Daraus folgt: **kein Verstärker, weder INA2180 noch OPV.**

**Motoren:**
- Die vier ISEN-Shunts (200 mΩ, wie V4.7) gehen direkt über einen RC-Tiefpass an die ADC-Pins des CH32 (PA2, PA1, PC4, PD2, wie in Abschnitt 1.3).
- Pro Motor 1 kΩ in Reihe (C21190) und 100 nF gegen GND (C14663). Beides sind Basic Parts und schon in der BOM. Kosten unter 1 Cent pro Kanal.
- Der 1-kΩ-Widerstand begrenzt auch den Strom, wenn ISEN im Fast Decay leicht negativ wird (Absolutgrenze des AT8833 -0,3 V).
- **Auflösung:** 1 A ergibt 200 mV, das sind 62 LSB bei 3,3 V Referenz. Ein Schritt entspricht also ca. 16 mA.
- **Genauigkeit:** ADC-Gesamtfehler max. 6 LSB [DS Tab. 3-25], das sind ca. ±100 mA. Für eine Überlastschwelle um 0,8-1 A reicht das. Die AT8833 begrenzen ohnehin selbst bei 0,8-1,2 A (VTRIP).
- Der Analog Watchdog des CH32 kann eine Schwelle in Hardware überwachen und sofort melden, etwa über eine Interrupt-Leitung an PC7 oder ein I2C-Statusregister.
- Wie heute gilt beim Slow Decay: Der Mittelwert am Shunt ist ca. Tastgrad × Strom. Bei blockiertem Motor und hoher Ansteuerung ist das kaum ein Unterschied.

**Ersparnis:**
- INA2180 ($0,49), Teiler R46-R51 und C28 entfallen. Ein Extended Part weniger, kein neuer kommt dazu.
- Die OPVs aus Abschnitt 4.2 entfallen.

**Servos:**
- **Ohne Servostrommessung:** PD5 und PD6 werden frei, das ergibt bis zu 10 Servos (8 + 2 per Interrupt).
- **Mit grober Servo-Überlast (ein Gesamtwert):**
  - Ein Shunt von 50 mΩ (1206, mindestens 0,5 W) in die Servo-Masse. 3 A ergeben 150 mV, das sind ca. 46 LSB, also ca. 65 mA pro Schritt.
  - Dafür muss die Servo-Masse getrennt geführt werden. Servos, die über SEVO-OPT oder eine externe Versorgung anders Masse bekommen, umgehen den Shunt.
  - Alternative ohne Zusatzchip: den internen OPA des CH32 (OPP0/OPN0 an PA2/PA1 oder OPP1/OPN1 an PD7/PD0, Ausgang immer PD4) mit zwei Widerständen als Verstärker. Das belegt drei Pins und kostet Motorkanäle oder Servos. Nicht empfohlen.

---

## 0. Ausgangslage V4.7 (aus Schaltplan, BOM, PickAndPlace)

| ESP32-GPIO | Funktion V4.7 |
|---|---|
| 13, 33, 17 | Servo 1-3 (Header 1-3, Pegelwandler Q7-Q9 auf 5 V) |
| 23, 19, 18, 5 | SPI-Header MOSI/MISO/SCK/CS0 (Q3-Q6). Die Firmware nutzt sie als Servo 4-7 |
| 21, 22 | I2C, Pull-ups 10 k auf 3,3 V (R3/R5), Pegelwandler Q1/Q2 zum 5-V-Header |
| 16, 25, 27, 32 / 4, 12, 14, 15 | AT8833 U5 / U6 (AIN1/AIN2/BIN1/BIN2) |
| 26 | nSLEEP beider AT8833, EN-LED, 6-V-Schalter Q11 |
| 34, 36 | INA2180-Ausgänge über Teiler 2,2 k / (2,2 k + 1 k) |
| 35 | Akkuspannung (470 k / 470 k) |
| 39 | MODE-Taster |
| 0, 1, 3, 2 | Boot, UART, WS2812/ACT-LED |

- Freie GPIOs: **keine**.
- Strommessung:
  - R42/R43 (200 mΩ, 1206) an U5 AISEN/BISEN gehen über den INA2180A1 (C2058454) an GPIO34/36.
  - R44/R45 an U6 werden **nicht gemessen**. Sie lassen sich mit den Jumpern SENS-C/SENS-D überbrücken.
- Chopping-Grenze der AT8833: VTRIP / R = 200 mV / 0,2 Ω = **1,0 A** pro Brücke (VTRIP min/typ/max 160/200/240 mV, also 0,8-1,2 A). Quelle: AT8833-Datenblatt https://www.lcsc.com/datasheet/C575404.pdf, DRV8833 https://www.ti.com/lit/ds/symlink/drv8833.pdf
- Die Platine ist ca. 81 × 61 mm groß, alle SMD-Teile sitzen unten.

---

## 1. Pin-Tabelle gegen Datenblatt und Reference Manual

Quellen:
- **[DS]** CH32V003 Datasheet V1.8, Tab. 2-1/2-2 (Spiegel https://www.electrokit.com/upload/quick/97/f1/422a_41036464-tds.pdf, offiziell http://www.wch-ic.com/downloads/CH32V003DS0_PDF.html)
- **[RM]** Reference Manual V1.5, S. 55-56 und 61-62 (Spiegel https://components101.com/sites/default/files/component_datasheet/CH32V003RM.PDF)

### 1.1 Wo Gemini falsch liegt (erste Pin-Tabelle der Session)

| Pin | Gemini | Richtig laut [DS]/[RM] |
|---|---|---|
| 2 PD5 | ADC5 / TIM2_CH2 | ADC5 stimmt. TIM2_CH2 ist **falsch**: PD5 ist TIM2_CH4 nur mit Remap TIM2_RM=11 |
| 3 PD6 | ADC6 / TIM2_CH3 | TIM2_CH3 **nur mit Remap** TIM2_RM=11. Default-CH3 liegt auf PC0 |
| 5 PA1 | ADC1 / „TIM2_UP“ | **Falsch**: UP ist ein internes Ereignis, keine Pinfunktion. PA1 ist TIM1_CH2, OPN0 |
| 6 PA2 | ADC0 / TIM2_CH4 | **Falsch**: PA2 ist TIM1_CH2N, OPP0 |
| 10 PC0 | TIM1_CH3 | Default ist **TIM2_CH3**. TIM1_CH3 nur mit TIM1_RM=01 |
| 15 PC5 | TIM1_CH4 | **Falsch**: PC5 ist SCK/T1ETR. TIM1_CH3 nur mit TIM1_RM=11. TIM1_CH4 liegt auf PC4 |
| 16 PC6 | TIM1_CH1 | Nur mit Remap TIM1_RM=01. Default-CH1 ist PD2 |
| 17 PC7 | TIM1_CH2 | Nur mit Remap TIM1_RM=01/11 |
| 14 PC4 | ADC2 | Stimmt, dazu kommt TIM1_CH4 (Default) |
| 19 PD2 | ADC3 | Stimmt, dazu kommt TIM1_CH1 (Default) |
| 4 PD7 | NRST | Stimmt, dazu kommen TIM2_CH4 (Default) und OPP1 |

Richtig sind: Pin 1 PD4 (ADC7, TIM2_CH1), Pin 8 PD0 (TIM1_CH1N), Pin 11/12 PC1/PC2 (SDA/SCL), Pin 13 PC3 (TIM1_CH3), Pin 18 PD1 (SWIO), Pin 20 PD3 (ADC4, TIM2_CH2), VSS Pin 7, VDD Pin 9.

Weitere Fehler in der Session:
- **„8 Servos komplett in nativer Hardware“ passt nicht zu Geminis eigener Belegung.**
  - Von deren Servo-Pins (PD0, PC0, PC3, PC5, PC6, PC7, PD2, PD3) haben ohne Konflikt nur 4 einen eigenen Timerkanal. PD0 ist nur der Komplementärausgang von CH1 auf PD2.
  - Geminis Firmware toggelt deshalb ohnehin alle 8 Pins per Software im Timer-Interrupt.
- **„Der CH32V003 hat keinen internen OPV“ ist falsch.**
  - Es gibt einen OPA (auch als Komparator nutzbar) mit OPP0=PA2, OPP1=PD7, OPN0=PA1, OPN1=PD0, OPO=PD4. Offset typ. ±3 mV, max. ±13 mV [DS 1.4.17, Tab. 3-26].
  - Einen PGA im ADC gibt es tatsächlich nicht.
- **„ADC bis 1 MSPS, strikt linear“ ist zu optimistisch.**
  - Bei 3,3 V sind maximal 857 kS/s möglich (fADC 12 MHz).
  - Gesamtfehler typ. 2, max. 6 LSB, INL max. 2,5 LSB [DS Tab. 3-23/3-25].
  - Für Strom- und Spannungsmessung reicht das völlig und ist besser als der ESP32-ADC, aber nicht „strikt linear“.

### 1.2 Was mit I2C auf PC1/PC2 und SWIO auf PD1 wirklich geht

- **TIM2:** Jedes Remap außer 00 belegt PC1 oder PC2. Damit bleibt nur TIM2_RM=00: CH1 PD4, CH2 PD3, CH3 PC0, CH4 **PD7**.
- **TIM1:** RM=00: CH1 PD2, CH2 PA1, CH3 PC3, CH4 PC4. Alternativ CH1N auf PD0, CH2N auf PA2.
- **Acht echte Hardware-PWM-Kanäle gibt es nur, wenn NRST per Option Byte abgeschaltet ist** (RST_MODE=11, PD7 als GPIO). Ab Werk ist NRST aktiv [RM Tab. 16-4]. Mit aktivem NRST bleiben 7 Kanäle.
- Diese Timer-Pins liegen größtenteils auf ADC-Pins (PD2, PA1, PC4, PD4, PD3). **Gemini will 6 ADC-Kanäle und 8 Servos, beides zusammen in Hardware geht nicht.**
- Beide Timer schaffen 50 Hz bei 1 µs Auflösung (PSC 47, ARR 19999, 16 Bit).

### 1.3 Korrigierter Belegungsvorschlag

Annahmen: 8 Servos, 4 Motorströme, 2 Servoblöcke, NRST aus (wegen Abschnitt 2 ohnehin nicht gebraucht).

| Pin | Port | Funktion | Art |
|---|---|---|---|
| 1 | PD4 | Servo 1 | TIM2_CH1, Hardware-PWM |
| 20 | PD3 | Servo 2 | TIM2_CH2, Hardware-PWM |
| 10 | PC0 | Servo 3 | TIM2_CH3, Hardware-PWM |
| 4 | PD7 | Servo 4 | TIM2_CH4, Hardware-PWM (RST_MODE=11) |
| 13 | PC3 | Servo 5 | TIM1_CH3, Hardware-PWM |
| 8 | PD0 | Servo 6 | TIM1_CH1N, Hardware-PWM (CH1 selbst bleibt aus, PD2 ist ADC) |
| 15 | PC5 | Servo 7 | GPIO, Flanke im TIM1-CC2-Interrupt |
| 16 | PC6 | Servo 8 | GPIO, Flanke im TIM1-CC4-Interrupt |
| 6 | PA2 | Motor 1 Strom | A0 |
| 5 | PA1 | Motor 2 Strom | A1 |
| 14 | PC4 | Motor 3 Strom | A2 |
| 19 | PD2 | Motor 4 Strom | A3 |
| 2 | PD5 | Servoblock A Strom | A5 |
| 3 | PD6 | Servoblock B Strom | A6 |
| 11 / 12 | PC1 / PC2 | I2C SDA / SCL | 5-V-tolerant (FT) |
| 18 | PD1 | SWIO | zum ESP32 |
| 17 | PC7 | frei | Reserve (z. B. Fault-LED, Interrupt-Leitung zum ESP) |

- Servo 7 und 8 laufen auf derselben 20-ms-Periode von TIM1. Der Interrupt setzt die Pins beim Update und löscht sie bei Compare. Bei höchster Interrupt-Priorität ist ein Jitter unter 1 µs zu erwarten (Schätzung, auf Hardware messen).
- Wenn NRST doch bleiben soll: Servo 4 wandert auf PC7 per Interrupt (dann 5 Hardware- und 3 Software-Kanäle).

---

## 2. Live-Flashen durch den ESP32

### 2.1 Fertige Projekte

| Projekt | Programmer | Klassischer ESP32? |
|---|---|---|
| ch32fun `minichlink/funprog`, portabler Flash-Kern, ca. 800 Zeilen, MIT https://github.com/cnlohr/ch32fun/tree/master/minichlink/funprog | Ports für ESP32-S2, CH32V003, CH570 | Port nötig (3 Dateien: Config, Port, Bitbang) |
| esp32s2-cookbook `ch32v003programmer`, MIT https://github.com/cnlohr/esp32s2-cookbook/tree/master/ch32v003programmer | ESP32-S2 | Vorlage für den Bitbang-Port |
| Gist monte-monte `ch32v003_swio.h` https://gist.github.com/monte-monte/93ed992b8e96dd4345cc7e4ec1891141 | ESP32-S2/C3/C6 | Port wahrscheinlich klein |
| Bit Pirate https://juju.nz/michaelh/post/2026/bitpirate-ch32v/ | ESP32 mit RMT | Zeigt: Bitbang war „too variable“, RMT funktioniert |
| PicoRVD https://github.com/aappleby/picorvd | RP2040 PIO | Nur Timing-Referenz |

**Ergebnis:** Eine fertige Lösung für den ESP32-WROOM gibt es nicht. Machbar ist es, mit funprog als Flash-Logik und eigenem SWIO-Treiber per RMT oder IRAM-Bitbang bei gesperrten Interrupts. Geschätzter Aufwand: 1-2 Tage plus Hardwaretest.

**Geminis „100 % Live-Update-Zuverlässigkeit (Hard-Wire)“ ist unbelegt.** funprog verifiziert nicht. Ein CRC-Rücklesen muss man selbst einbauen.

### 2.2 Timing und Beschaltung

- **Pulsbreiten:** 1-Bit 250 ns low, 0-Bit 1 µs low, Leseabtastung bei ca. 625 ns. Quelle: PicoRVD https://raw.githubusercontent.com/aappleby/picorvd/master/src/singlewire.pio
- **Interrupts:** Sie müssen pro Transaktion gesperrt sein, der Code muss im IRAM liegen. Wi-Fi und BT laufen auf Core 0 weiter. Das ist eine Ableitung und muss mit aktivem Wi-Fi und BT getestet werden.
- **Bus:** Open-Drain mit **Pull-up 1-2,2 kΩ** an der CH32-Versorgung.
- **PD1 nie floaten lassen:** Sonst gab es zufällige Resets. https://www.eevblog.com/forum/microcontrollers/ch32v003-warning-dont-leave-swiopd1-floating!/
- **Dauer für 16 KB:** Geschätzt 2-4 s plus Verify. Flash in 64-Byte-Seiten, ca. 3 ms pro Operation laut funprog-Kommentar.

### 2.3 Die zwei ESP-Pins: SWIO und Versorgung, nicht NRST

- **NRST ist zum Flashen nicht nötig.** ch32fun: „Not needed, defaults as GPIO in some configurations“ https://github.com/cnlohr/ch32fun
- **Unbrick braucht einen Power-Cycle.** Der minichlink-Unbrick (`-u`, „by power off“) schaltet 3,3 V ca. 300 ms aus. Danach schreibt er in einer Schleife alle 10 µs Halt-Befehle, bis der Debug-Core antwortet. Das klappt auch, wenn die Firmware PD1 umkonfiguriert oder schläft. Quelle: https://raw.githubusercontent.com/cnlohr/ch32fun/master/minichlink/minichlink.c
- **NRST lässt sich per Option Byte abschalten.** Damit kann eine fehlerhafte Firmware NRST wertlos machen. Ob NRST allein bei umkonfiguriertem PD1 reicht, ist nirgends belegt.
- **Empfehlung:**
  - ESP-GPIO 1 = SWIO.
  - ESP-GPIO 2 = Gate eines P-MOSFET High-Side-Schalters für VDD des CH32. Der 20P09L (C21882490) ist schon in der BOM.
  - Nebeneffekt: Der ESP kann einen hängenden CH32 jederzeit hart zurücksetzen, auch wenn der SDA blockiert.
- **Rückspeisung beachten:**
  - Ein abgeschalteter CH32 kann über Pull-ups an nicht 5-V-toleranten Pins halb versorgt werden. Betroffen sind SWIO-Pull-up, 3,3-V-Pull-ups der Servo-Pegelwandler und OPV-Ausgänge.
  - Gegenmaßnahme: Diese Pull-ups und die OPVs an die geschaltete CH32-Schiene hängen.
  - PC1/PC2 (I2C) sind FT-Pins und damit unkritisch [DS Tab. 2-1].
  - Auf dem Prototyp messen.
- **ESP-Pin-Wahl:**
  - Keine Strapping-Pins (0, 2, 5, 12, 15), keine Input-only-Pins (34-39).
  - Vorschlag: GPIO33 = SWIO, GPIO17 = CH32-Power. Beide werden frei, weil die Servos wegfallen.

### 2.4 Geminis Alternativen

- **„Werkseitiger Bootloader über I2C“ ist falsch.**
  - Der System-Flash (1920 B, 0x1FFFF000) enthält einen UART-ISP-Bootloader. Das WCH-Beispiel IAP läuft auf PD5/PD6 mit 460800 Baud. Quellen: https://github.com/openwch/ch32v003/blob/main/CH32V003_IAP_Use_Introduction.pdf, https://raw.githubusercontent.com/ch32-rs/wchisp/main/README.md
  - Einen fertigen I2C-Bootloader für den CH32V003 gibt es nicht. tinyboot (https://github.com/OpenServoCore/tinyboot) kann nur UART/RS-485.
  - Ein eigener Bootloader wäre machbar, deckt sich aber nicht selbst ab. Wenn SWIO ohnehin verdrahtet ist, lohnt er sich nicht.
- **„Methode 3: SDA über 1 k an SWIO, 0 Pins“ nicht machen.**
  - Der Debug-Core lauscht auf SWIO, und jeder I2C-Verkehr liegt dann auf PD1.
  - PD1 ist dann für nichts anderes nutzbar.
  - Ein Unbrick ohne Power-Cycle geht trotzdem nicht.

---

## 3. Wie viele Servos gehen jitterfrei, was bringt Multiplexing?

- **Hardware-PWM ist jitterfrei.** Die Flanken entstehen im Timer, unabhängig von CPU und I2C. Mit I2C auf PC1/PC2 sind maximal 8 Kanäle möglich, nur mit NRST aus. Mit den 6 gewünschten ADC-Kanälen bleiben 6 Hardware-Kanäle (Abschnitt 1.3).
- **Multiplexing (Pulse nacheinander im Timer-Interrupt):**
  - Ein Timer schafft pro 20-ms-Rahmen höchstens 20 ms / 2,5 ms = 8 Servos, bei maximal 2 ms Puls 10.
  - Es spart Timer, **aber keine Pins**. Bei Geminis Plan sind die Pins der Engpass (18 I/O minus I2C, SWIO, 6 ADC = 9). **Multiplexing bringt hier also keinen einzigen Servo mehr.**
  - 12-14 Servos gehen nur, wenn keine ADC-Kanäle gebraucht werden.
- **„0 % Jitter“ bei Geminis Firmware ist falsch.**
  - Die Flanken kommen aus der Interrupt-Routine. Der Jitter entspricht der Interrupt-Latenz und hängt davon ab, ob gerade der I2C-Interrupt läuft.
  - Die Firmware setzt keine Prioritäten.
  - Mit höchster Priorität für den Timer und Interrupt-Nesting sind < 1 µs realistisch (Schätzung). Die Totzone üblicher Servos liegt bei ca. 1-8 µs.
- **Neuer, von Gemini nicht genannter Punkt: Taktgenauigkeit.**
  - Der interne HSI hat nach Kalibrierung -1,2 bis +1,6 % (0-70 °C) bzw. ±2,2 % (-40 bis 85 °C) Toleranz [DS Tab. 3-11].
  - 1,5 % auf 1500 µs sind ca. 22 µs, also einige Grad Servo-Versatz.
  - Abhilfe ohne Hardware: Der ESP liest über I2C zweimal im Abstand von 1 s einen freilaufenden 1-MHz-Zähler des CH32. Daraus ergibt sich der Fehler gegen den Quarz des ESP, und der ESP schreibt einen Korrekturfaktor zurück.
- **Fehler in Geminis Firmware, die vor dem Einsatz behoben werden müssen:**
  1. Alle Servos starten sofort auf 1500 µs. Ein Roboterarm würde beim Einschalten losfahren. Die Ausgänge müssen aus bleiben, bis der ESP Werte geschrieben hat. Die TinkerThinker-Firmware setzt beim Boot je nach Modus eigene Startwinkel.
  2. Es gibt keinen I2C-Watchdog. Stürzt der ESP ab, halten die Servos ihre Position. Besser ist ein Timeout mit Ausgang aus oder halten, konfigurierbar.
  3. 16-Bit-Pulswerte werden byteweise beschrieben. Der Timer-Interrupt kann einen halb geschriebenen Wert lesen (Glitch). Abhilfe: Doppelpuffer oder Übernahme erst beim STOP.
  4. Es fehlt ein Versions- und CRC-Register, damit der ESP beim Boot entscheiden kann, ob er neu flashen muss.

---

## 4. INA2180 und LMV321 am ASEN

### 4.1 Aussagen geprüft

| Gemini-Aussage | Bewertung |
|---|---|
| INA2180A1: Gain 20, Offset ≤ 100 µV, Gleichtakt -0,2 bis 26 V | Weitgehend richtig. Vos ±25 µV typ, ±150 µV max (bei 0 V Gleichtakt). Gain-Fehler max. ±1 %, 350 kHz. Quelle: https://www.ti.com/lit/ds/symlink/ina2180.pdf |
| INA2180 kostet 0,80-1,20 € | **Falsch.** LCSC C2058454: 150+ $0,49, 500+ $0,48. In der V4.7-BOM steht $0,619 |
| An ASEN liegen max. 150-200 mV | Richtig. VTRIP 160/200/240 mV |
| Ohne Verstärker ist eine Strommessung „unmöglich“ | **Übertrieben.** Bei 200 mΩ und 1 A liegen 200 mV an, also 62 LSB, ca. 16 mA/LSB. Für eine Blockiererkennung um 1 A reicht das, für Telemetrie nicht |
| „LMV321 übernimmt exakt dieselbe Funktion“ | **Nur eingeschränkt.** Offset günstiger RRIO-Typen max. 3,5 mV (Gainsil), also ×13 ≈ 45 mV ≈ 14 mA. Ein negativer Offset erzeugt eine Totzone um 0 mA. Für Blockiererkennung und Anzeige genügt das |
| IDCHIP LMV358 C395457 als erste Wahl | **Falsch gewählt.** Laut Datenblatt kein Rail-to-Rail, Ausgang bis V+ - 1,5 V (≈ 1,8 V an 3,3 V), Ib 45 nA. Das ist ein LM358-Klon. https://www.lcsc.com/datasheet/C395457.pdf |
| 3PEAK LMV358TP C89703 als Qualitätsalternative | Nicht lieferbar (LCSC „Not available“, JLCPCB 0 Stück) |
| Verstärkung 16 | **Passt nicht zur V4.7.** Bei 200 mΩ und VTRIP max. 240 mV kommen 3,84 V heraus, der ADC übersteuert. Besser Faktor ca. 13: 1 + 27 k / 2,2 k = 13,3 ergibt 3,18 V bei 1,2 A. Beide Werte sind schon in der BOM (C22967, C4190) |
| Shunt auf 0,1 Ω (C1378) ändern | **C1378 existiert nicht.** Außerdem verdoppelt ein kleinerer Shunt die Chopping-Grenze auf 2 A. Das ist eine Änderung am Motorverhalten, nicht nur an der Messung. Die 200 mΩ beibehalten |
| „Der OPV verstärkt den echten Mittelwert des Motorstroms“ | **Falsch** für den Slow-Decay-Betrieb der Firmware. In der Bremsphase fließt der Kreisstrom über beide Low-Side-FETs am ISEN-Knoten und nicht durch den Shunt. Der Mittelwert am Shunt ist ca. Tastgrad × Motorstrom (abgeleitet aus der Brückentopologie, kein Datenblatt sagt es wörtlich). Das gilt genauso für den INA2180 heute |
| Passive C-Nummern | **Teilweise falsch.** C22944 ist 2,74 kΩ (nicht 150 k), C23046 ist 4,99 kΩ (nicht 330 k), C22975 ist 2 kΩ (nicht 220 Ω). In der V4.7-BOM: 150 k = C22807 |

### 4.2 Lohnt sich der Tausch?

| | Heute (V4.7) | Vorschlag |
|---|---|---|
| Motorstrom | INA2180 ($0,49), nur Motor 1+2 | 2× Gainsil LMV358 C362274 (RRIO, $0,09 bei 150+), alle 4 Motoren, Gain 13,3, RC 1 k / 100 nF vor dem Eingang |
| Servostrom | keiner | INA2180 (vorhanden, $0,49) **high-side** auf der 6-V-Servoschiene, 2 Blöcke, Shunts 20 mΩ C601099 ($0,044) |
| Coprozessor | keiner | CH32V003F4P6 C5187096 ($0,21 bei 150+) |

- **Ja, wenn der CH32 ohnehin kommt.** Für etwa $0,30 Aufpreis gegenüber heute bekommt man 4 statt 2 Motorströme, Servostrom in 2 Blöcken und 8 Servos ohne ESP-Pins.
- **Allein lohnt der OPV-Tausch nicht.** Der ESP hat keine freien ADC-Pins für 4 Kanäle, und die Ersparnis liegt bei ca. $0,30.
- **Warum der Servostrom high-side gemessen werden sollte:**
  - Low-side müsste die Servomasse vom GND getrennt werden.
  - Jeder Servo, der über einen anderen Weg Masse bekommt, umgeht den Shunt: SEVO-OPT-Header, externe Versorgung, Gehäuse.
  - Genau dafür ist der INA2180 gebaut (Gleichtakt bis 26 V). Er wechselt also nur den Platz.
- **JLCPCB-Rüstkosten:**
  - CH32V003, LMV358, INA2180 und der 20-mΩ-Shunt sind alle Extended Parts. Neu hinzu kommen 3 Extended-Typen (CH32, LMV358, Shunt).
  - Laut JLCPCB-Preismodell kostet jeder Extended-Typ ca. $3 pro Auftrag (nicht neu geprüft). Bei 300 Platinen sind das ca. 3 Cent pro Platine.

---

## 5. Abgleich mit V4.7: was frei wird, was dazukommt

**Frei am ESP32:**
- GPIO 13, 33, 17, 23, 18, 19, 5: 7 bidirektionale Pins.
- GPIO 34, 36: Input-only, wenn die Motorstrommessung auf den CH32 wandert.
- Davon kosten SWIO und CH32-Power 2 Pins. **Netto 5 bidirektionale und 2 Eingangspins frei.**
- Der SPI-Header wird wieder echtes SPI.

**Entfällt:**
- U7 bleibt als INA2180, wandert aber an die Servoschiene.
- Die Teiler R46-R51 (6 Stück) entfallen.
- Die Pegelwandler Q3-Q6 am SPI-Header bleiben für SPI.

**Kommt dazu (Richtwerte bei 150+ Stück):**

| Bauteil | LCSC | Preis | Typ |
|---|---|---|---|
| CH32V003F4P6, TSSOP-20 | C5187096 | $0,21 | Extended, ca. 16.000 auf Lager |
| 2× LMV358 RRIO (Gainsil) | C362274 | 2× $0,09 | Extended, JLCPCB ca. 25.000 |
| 2× Shunt 20 mΩ 1 W 1206 (Servoblöcke) | C601099 | 2× $0,044 | Extended |
| P-MOSFET CH32-Versorgung | C21882490 (20P09L) | $0,06 | schon in BOM |
| 8× Servo-Pegelwandler 2N7002 + 2× 10 k | C8545, C25804 | je ca. $0,02 | schon in BOM (heute 3 für Servos) |
| Pull-up SWIO 1 k-2,2 k, RC-Filter 4× 1 k / 100 nF, Gain 4× 27 k / 2,2 k, Abblock-C | C21190, C14663, C22967, C4190 | < $0,05 gesamt | Basic bzw. schon in BOM |

- Zum Vergleich PCA9685PW (C2678753): $1,92. Der CH32 ist also tatsächlich deutlich günstiger als ein PCA9685, nur steckt keiner in der V4.7.
- Pegel: Den CH32 mit 3,3 V betreiben, damit SWIO und I2C direkt zum ESP passen. Die Servo-Signale wie heute über 2N7002 auf 5 V heben. Die 3,3-V-Pull-ups dieser Wandler an die geschaltete CH32-Schiene legen (Abschnitt 2.3).

---

## 6. Empfehlung und Risiken

**Empfehlung: umsetzen, aber mit diesen Änderungen gegenüber Gemini.**
1. SWIO + CH32-Versorgungsschalter statt SWIO + NRST. NRST per Option Byte aus, PD7 wird Servo 4.
2. Pin-Belegung nach Abschnitt 1.3 (6 Hardware-PWM + 2 per Interrupt, 6 ADC).
3. Motorstrom mit 2× Gainsil LMV358 (C362274), Gain ca. 13, Shunts 200 mΩ unverändert.
4. Servostrom high-side mit dem vorhandenen INA2180 an der 6-V-Schiene, 2 Blöcke.
5. CH32-Firmware: Ausgänge aus bis zur ersten Vorgabe, I2C-Timeout, atomare Pulswerte, Versions- und CRC-Register, HSI-Korrektur über den ESP.
6. ESP-Firmware: Flashen beim Boot, wenn die Version abweicht, mit CRC-Rücklesen. Das CH32-Image steckt in der ESP-Firmware, CI baut beides.

**Reihenfolge vor dem Redesign:**
1. Ein CH32V003-Devboard (z. B. WeAct CH32V003F4P6) an einen TinkerThinker V4.7 hängen, über I2C-Header und zwei freie Servo-Pins.
2. Den funprog-Port für den ESP32 bauen.
3. Flashen bei laufendem Wi-Fi/BT testen, 50 Durchläufe mit CRC.
4. Servo-Jitter mit dem Oszilloskop messen.
5. Erst danach das Layout.

**Risiken:**

| Risiko | Bewertung | Gegenmaßnahme |
|---|---|---|
| Kein fertiger SWIO-Programmer für den klassischen ESP32 | hoch (Aufwand) | funprog portieren, RMT statt Bitbang, Steckbrett-Test vor dem Redesign |
| SWIO-Timing stört oder wird gestört durch Wi-Fi/BT | mittel | Interrupts nur kurz sperren, Code im IRAM, Retry plus CRC |
| Rückspeisung bei abgeschaltetem CH32 | mittel | Pull-ups und OPVs an die geschaltete Schiene, messen |
| HSI-Drift verschiebt Servowinkel um einige Grad | mittel | Kalibrierung über den I2C-Zähler gegen den ESP-Quarz |
| Zweite Firmware muss gepflegt werden (RISC-V-Toolchain in der CI) | mittel | ch32fun als Submodul, Build im bestehenden Workflow |
| Slow Decay: Shunt misst Tastgrad × Strom, nicht den Motorstrom | gering (schon heute so) | Firmware-Logik wie heute, Schwellen neu kalibrieren |
| Extended Parts, Lieferbarkeit | gering | Bestand bei allen Teilen > 10.000 (Stand 02.12.2026) |

## Quellen (Auswahl)

- CH32V003 Datasheet V1.8: https://www.electrokit.com/upload/quick/97/f1/422a_41036464-tds.pdf
- CH32V003 Reference Manual V1.5: https://components101.com/sites/default/files/component_datasheet/CH32V003RM.PDF
- WCH IAP-Hinweis: https://github.com/openwch/ch32v003/blob/main/CH32V003_IAP_Use_Introduction.pdf
- ch32fun / minichlink / funprog: https://github.com/cnlohr/ch32fun
- esp32s2-cookbook ch32v003programmer: https://github.com/cnlohr/esp32s2-cookbook/tree/master/ch32v003programmer
- PicoRVD (SWIO-Timing): https://github.com/aappleby/picorvd
- Bit Pirate SWIO per RMT: https://juju.nz/michaelh/post/2026/bitpirate-ch32v/
- tinyboot: https://github.com/OpenServoCore/tinyboot
- INA2180: https://www.ti.com/lit/ds/symlink/ina2180.pdf
- LMV358 TI: https://www.ti.com/lit/ds/symlink/lmv358.pdf, Gainsil: https://www.lcsc.com/datasheet/C362274.pdf, IDCHIP: https://www.lcsc.com/datasheet/C395457.pdf
- AT8833: https://www.lcsc.com/datasheet/C575404.pdf, DRV8833: https://www.ti.com/lit/ds/symlink/drv8833.pdf
- LCSC-Produktseiten (abgerufen 02.12.2026): C5187096, C2058454, C575404, C362274, C395457, C601099, C2678753, C22944, C23046, C22975
