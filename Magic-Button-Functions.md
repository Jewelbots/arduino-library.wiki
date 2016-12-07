There are three `Magic Button` functions that allows you to change the events of certain button presses. These three functions available are for pressing the Magic Button unplugged, pressing the Magic Button plugged, and pressing the Magic Button for 2 seconds.

You can use any of these functions independently or all together. 

See Also:
* [Leds](https://github.com/Jewelbots/arduino-library/wiki/Leds)
* [Led Animations](https://github.com/Jewelbots/arduino-library/wiki/LED-Animations)
* [Buzzer](https://github.com/Jewelbots/arduino-library/wiki/Buzzer)


## **COMPONENT INITIALIZATION**

```js
// To use the Magic Button in Arduino,
// use the following functions to define what happens
extern "C" {
  void button_press(void){
    // Define what happens when the Magic Button is pressed quickly
    // (when the Jewelbot is not plugged into power)
  }
  void button_press_long(void) {
    // Define what happens when the Magic Button is held for 2 seconds
    // (when the Jewelbot is not plugged into power)
  }
  void charging_button_press(void) {
    // Define what happens when the Magic Button is pressed quickly
    // (when the Jewelbot is plugged into power)
  }
}
```


## **API**
* button_press(void)
  ```js
  LED led;
  
  extern "C" {
    void button_press(void){
      led.turnOn(2, GREEN);
  }
  ```

* button_press_long(void)
  ```js
  LED led;
  
  extern "C" {
    void button_press_long(void){
      led.turnOn(1, YELLOW);
  }
  ```

* charging_button_press(void)
  ```js
  LED led;
  
  extern "C" {
    void charging_button_press(void){
      led.turnOn(0, BLUE);
  }
  ```


 