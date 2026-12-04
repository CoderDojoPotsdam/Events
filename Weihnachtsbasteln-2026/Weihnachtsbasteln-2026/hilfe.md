# Hilfe

## Meldungen auf der Webseite

| Meldung | Was tun |
|---|---|
| Das geht nur mit Chrome oder Edge am Computer. | Seite in Chrome oder Edge öffnen. |
| Der Pico ist belegt. Ist Thonny noch offen? | Andere Programme schließen, die den Pico benutzen. Pico kurz ab- und wieder anstecken. |
| Der Pico antwortet nicht. Ist MicroPython drauf? | Mentorin oder Mentor fragen, siehe unten. |
| Fehler auf dem Pico. (…) | Mentorin oder Mentor fragen. |

## Am Rentier

| Problem | Was tun |
|---|---|
| Nase blinkt nach dem Einschalten dreimal | Es ist noch kein Programm drauf. **Auf den Pico** drücken. |
| Nase leuchtet nicht | LED umdrehen: das lange Bein gehört zum Widerstand. |
| Kein Ton | Steuerknopf kurz drücken, vielleicht ist es stumm. Piezo-Kabel prüfen. |
| Servo bewegt sich nicht | Kabel prüfen: rot an 39, braun an 38, orange an 34. |
| Servo zittert | In jede Schleife ein „warte“ oder „gleite“ einbauen. |
| Rentier stößt mit den Hufen an | [Servo einstellen](4-servo.md) wiederholen. |
| Pico startet beim Schwenken neu | Elko prüfen. Anderen USB-Anschluss oder ein stärkeres USB-Netzteil nehmen. |
| Knopf tut nichts | Kabel prüfen, siehe [Stecken](1-stecken.md). |

## Für Mentor:innen: MicroPython aufspielen

Nur nötig, wenn die Meldung „Der Pico antwortet nicht“ kommt.

1. **BOOTSEL**-Knopf am Pico gedrückt halten und per USB anstecken.
2. Die UF2-Datei von <https://micropython.org/download/RPI_PICO2/> auf das neue Laufwerk ziehen.
3. Auf der Webseite wieder **Auf den Pico** drücken. Den Rest spielt die Webseite selbst auf.
