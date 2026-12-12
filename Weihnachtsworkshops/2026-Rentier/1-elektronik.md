# 1. Elektronik

![Steckplan](Bilder/steckplan.png)

Die Löcher im Breadboard haben Namen: Buchstabe für die Reihe, Zahl für die Spalte. j7 ist also Reihe j, Spalte 7. Oben und unten sind lange Schienen, an der blauen Linie ist Minus, an der roten Plus.

Das USB-Kabel bleibt ab, bis alles steckt.

1. Breadboard in die Mitte vom Boden kleben. Die USB-Buchse vom Pico zeigt zu der Wand, wo das Kabel später rausgeht.
2. Widerstand von j12 nach j21 stecken.
3. Rotes Kabel von der oberen Plus-Schiene nach j2, schwarzes Kabel von der oberen Minus-Schiene nach j3.
4. Schwarzes Kabel von a3 zur unteren Minus-Schiene.
5. Piezo mit dem +-Bein in d24, das andere Bein in d27. Dann ein Kabel von b4 nach b24 und eins von a27 zur unteren Minus-Schiene.
6. Knöpfe in die Löcher im Holz stecken. Modus-Knopf an a19, Steuerknopf an a20, das andere Kabel jeweils an die untere Minus-Schiene. Welcher Kontakt wohin kommt, ist egal.
7. Zwei Kabel an die LED: eins ans lange Bein (Plus), eins ans kurze (Minus). Die Beine dürfen sich nicht berühren.
8. Plus von der LED nach i21, Minus an die obere Minus-Schiene.

In i1, j1, i5 und j5 kommt nichts rein. Die untere Plus-Schiene bleibt leer.

Weiter mit [2. Servo](2-servo.md).
