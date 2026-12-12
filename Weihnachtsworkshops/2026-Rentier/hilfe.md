# Hilfe

## Meldungen auf der Webseite

| Meldung | Was tun |
|---|---|
| Das geht nur mit Chrome oder Edge am Computer. | Seite in Chrome oder Edge öffnen. |
| Der Pico ist belegt. Ist Thonny noch offen? | Andere Programme schließen, die den Pico benutzen. Pico kurz ab- und wieder anstecken. |
| Der Pico antwortet nicht. Ist MicroPython drauf? | Mentorin oder Mentor fragen, siehe unten. |
| Fehler auf dem Pico. (…) | Mentorin oder Mentor fragen. |

## Am Rentier

Steckplan: [1. Elektronik](1-elektronik.md)

| Problem | Was tun |
|---|---|
| Nase blinkt nach dem Einschalten dreimal | Es ist noch kein Programm drauf. **Auf den Pico** drücken. |
| Nase leuchtet nicht | Kabel an der LED tauschen: Plus gehört an das lange Bein und in i21. Widerstand j12 bis j21 prüfen. |
| Kein Ton | Steuerknopf kurz drücken, vielleicht ist es stumm. Piezo prüfen: + in d24, Kabel b4 nach b24, Kabel a27 an die untere Minus-Schiene. |
| Servo bewegt sich nicht | Kabel prüfen: braun an obere Minus-Schiene, rot an obere Plus-Schiene, orange in j7. Rotes Kabel in j2 und schwarzes Kabel in j3 prüfen. |
| Servo zittert | In jede Schleife ein „warte“ oder „gleite“ einbauen. |
| Rentier steht schief oder stößt mit den Hufen an | [Servo einstellen](5-servo-einstellen.md) wiederholen. |
| Arm rutscht von der Achse | Arm in derselben Stellung wieder fest aufstecken. |
| Pico startet beim Schwenken neu | Anderen USB-Anschluss oder ein stärkeres USB-Netzteil nehmen. |
| Knopf tut nichts | Kabel in a19 (Modus) oder a20 (Steuer) prüfen. Das andere Kabel muss in der unteren Minus-Schiene an der blauen Linie stecken. Kabel a3 zur Minus-Schiene prüfen. |
