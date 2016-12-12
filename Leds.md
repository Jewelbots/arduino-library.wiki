The `LED `class constructs objects that represent a single LED attached to the physical Jewelbot. There are 4 LEDs total that are connected to the Jewelbot.

See Also:
* [Led Animations](https://github.com/Jewelbots/arduino-library/wiki/LED-Animations)

## **COMPONENT INTIALIZATION**

```js
LED led;
//naming the variable type and then the name of variable.
```

## **PARAMETERS**

| Property   | Type   | Value/Description |
| :---:      |:---:   |     :---:         |
| LED_Pos    | number | Digital Pin. The Number address of the pin the led is attached to. The number address is referred to by cardinal directions     SE=3, SW=0, NW=1, NE=2|
| ColorLabel | char   | Preset RGB values. RED, GREEN, BLUE, YELLOW, MAGENTA, CYAN, WHITE   |

![LED_Pos Diagram](https://i.gyazo.com/d535253208cf9983bbaa350bd4d1410e.jpg)

## **API**

* **.turnOn(LED_Pos led, ColorLabel color)**

  This function turns on a single LED of the Jewelbot.

  ```js
  LED led;
  led.turnOn(SW, GREEN);
  ```
* **.turnOff(LED_Pos led)**

  This function turns off a single LED of the Jewelbot.

  ```js
  LED led;
  led.turnOff(NE);
  ```
* **.flash(LED_Pos led, ColorLabel color, uint8_t milliseconds)**

  This function turns on the LED for a set amount of time and then turns off.

  ```js
  LED led;
  led.turnOn(SE, BLUE, 1000);
  ```
