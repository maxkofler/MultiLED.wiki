# Einsatz von MultiLED

MultiLED ist eine Bibliothek zum ansteuern von WS2812B (getestet) LED-Streifen.

Die Besonderheit liegt darin, dass 8 Streifen komplett gleichzeitig angesteuert werden können.


Mehr Informationen zur Technik auf der Seite [Technik](https://github.com/maxkofler/MultiLED/wiki/Technik)

Ein Testprogramm kann im Ordner 'examples' oder in der Arduino IDE unter Datei -> Beispiele -> MultiLED gefunden werden:
```c++
#include <MultiLED.h>

//Die Anzahl der LEDs am Streifen
#define ledC 30

//Erstellen eines RGB-Arrays für die LEDs
RGB leds[ledC];

//Erstellen eines Zeigers auf das Objekt
MultiLED *multiLed;

void setup() 
{
  //Port B als Ausgang festlegen (will later be included into the multiled library!)
  DDRB = 0xFF;

  //Die Bibliothek initialisieren
  multiLed = new MultiLED(MULTILED_PORTB);
  
  //Der Bibliothek sagen wie viele Streifen aingebunden werden und wie viele LEDs pro Streifen maximal vorhanden sind
  multiLed->addStrips(1, ledC);

  //Das RGB-Array der Bibliothek übergeben
  multiLed->addRGBArray(0, ledC, leds);

  //Alle LEDs auf Rot setzen: 10, 0, 0 (Format: R, G, B)
  for (int i = 0; i < ledC; i++){
    leds[i] = {10, 0, 0};
  }

  //Interrupts ausschalten (will later be included into the library!)
  noInterrupts();

  //Die Daten an alle Streifen schreiben
  multiLed->show();

  //Interrupts wieder aktivieren
  interrupts();
}

void loop() {
}
```