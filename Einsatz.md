# Einsatz von MultiLED

MultiLED ist eine Bibliothek zum ansteuern von WS2812B (getestet) LED-Streifen.

Die Besonderheit liegt darin, dass 8 Streifen komplett gleichzeitig angesteuert werden können.


Mehr Informationen zur Technik auf der Seite Technik(WIP)

Ein Testprogramm kann im Ordner 'examples' oder in der Arduino IDE unter Datei -> Beispiele -> MultiLED gefunden werden:
```c++
#include <MultiLED.h>

//The ammount of leds on the strip
#define ledC 30

//Define a RGB array for the LEDs
RGB leds[ledC];

//Create a pointer to our object
MultiLED *multiLed;

void setup() 
{
  //Initializing PORT B (will later be included into the multiled library!)
  DDRB = 0xFF;

  //Initialize the library
  multiLed = new MultiLED(MULTILED_PORTB);
  
  //Commit the library how many strips there will be and what's the max count of leds on a strip
  multiLed->addStrips(1, ledC);

  //Add the RGB array to the library
  multiLed->addRGBArray(0, ledC, leds);

  //Set all leds to red (1, 0, 0) format: R, G, B
  for (int i = 0; i < ledC; i++){
    leds[i] = {10, 0, 0};
  }

  //Remove interrupts (will later be included into the library!)
  noInterrupts();

  //Now write the values to the strip
  multiLed->show();

  //reenable interrupts
  interrupts();
}

void loop() {
}
```