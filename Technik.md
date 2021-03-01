## Hier wird die Techink hinter der Bibliothek erklärt


***
### Einstieg
Da der Arduino über einen AVR-Mikrocontroller verfügt, kann er in AVR C und auch in AVR Assembler programmiert werden, was effizienter als die Arduino IDE ist (Der code der IDE wird ja in AVR C umgewandelt).

Eine Sache ist dabei besonders verlockend:\
**Man kann einen ganzen Port (8 gruppierte Pins) mit einem einzigen Assemblerbefehl ansteuern**

Der WS2812B LED-Streifen weist auch eine Besonderheit auf:\
**Die Daten werden seriell über eine einzelne Leitung übertragen**

Jedoch kommt damit auch große Limitationen einher:
* Man kann die Frequenz mit der die Daten übertragen werden nicht umstellen: sie ist Fix (und sehr schnell)
* Der Code für die Übertragung der Daten **muss** in Assembler geschrieben werden, was die ganze Sache kompliziert, aber auch schnell macht
* Umso länger der Streifen wird, desto länger dauert die Übertragung
* Man muss, sofern man mehrere Streifen ansteuern will, alle nacheinander aktualisieren\

### Das Grundprinzip
Würde man Streifen auf einem Port gruppieren, so könnte man mehrere Streifen gleichzeitig ansteuern.\
Jedoch müsste man dafür einiges an Verarbeitung für Daten machen, denn jedes Bit der Übertragung wird in 3 Phasen aufgeteilt:
1. Bei 1 und 0 immer HIGH
2. Bei 1 HIGH, bei 0 schon LOW
3. Bei 1 und 0 immer LOW

Für mehr Informationen hier ein Link zu einem [Datenblatt](https://www.digikey.com/en/datasheets/parallaxinc/parallax-inc-28085-ws2812b-rgb-led-datasheet).

### Ausführung
Wenn man also nun immer den 2. Schritt für alle Streifen in einem Byte-Array zusammenfassen würde, könnte man dieses Problem lösen und somit mehrere Streifen gleichzeitig ansteuern. Man muss aber diese Verarbeitung vorher durchführen und dann alles übertragen. Der Stolperstein liegt im reset: Ist das signal eine zu lange Zeit auf 0V, so werden die Daten an die LED geschrieben und die übertragung fängt von Vorne an. Ausserdem ist das Timing sehr kurz gehalten - bei einem Mikrokontroller mit 16MhZ hat man pro Bit nur an die 30 Taktzyklen zur verfügung, wobei man dann die drei Zustände innerhalb dieser Zeit ziemlich präzise gezeitet auf den Port ausgeben muss. Es bleibt ja nicht nur dabei, man muss noch einige Berechnungen vornehmen und den "roten Faden" für die Werte darf das Programm auch nicht verlieren.

Für mehr Informationen -> docs/