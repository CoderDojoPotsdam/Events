# 1. Stecken

![Steckplan](steckplan.svg)

Halte den Pico so, dass die USB-Buchse oben ist. Die Pins zählen links von oben nach unten 1 bis 20, rechts von unten nach oben 21 bis 40.

**Erst stecken, dann Strom.** USB-Kabel ab, Batteriefach aus.

| Bauteil | Kabel | Pin am Pico |
|---|---|---|
| Servo | rot | 39 (VSYS) |
| | braun | 38 (GND) |
| | orange | 34 (GP28) |
| Nase (LED) | langes Bein, über den Widerstand | 29 (GP22) |
| | kurzes Bein | 28 (GND) |
| Piezo | ein Bein | 4 (GP2) |
| | anderes Bein | 3 (GND) |
| Modus-Knopf | ein Kontakt | 19 (GP14) |
| | anderer Kontakt | 18 (GND) |
| Steuerknopf | ein Kontakt | 20 (GP15) |
| | anderer Kontakt | 18 (GND) |
| Batteriefach | rot, über die Diode | 39 (VSYS) |
| | schwarz | 38 (GND) |
| Elko | langes Bein | 39 (VSYS) |
| | Bein am Streifen mit Minus | 38 (GND) |

Achte auf:

- **Diode:** Der helle Ring zeigt zum Pico. Ohne Diode nie Batterie und USB gleichzeitig!
- **Nie an Pin 40 oder 36.**
- **LED nie ohne Widerstand.**

Weiter mit [2. Testen](2-testen.md).
