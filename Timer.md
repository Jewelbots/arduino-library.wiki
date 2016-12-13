The `Timer`class constructs an object that allows you to create a delay between other Jewelbot functions.

## **COMPONENT INTIALIZATION**

```js
Timer timer;
//naming the variable type and then the name of variable.
```

## **PARAMETERS**

| Property   | Type   | Value/Description |
| :---:      |:---:   |     :---:         |
| uint32_t | number | Time is milliseconds. It is the time for how long you wish to delay for. |

## **API**

* **.pause(uint32_t milliseconds)**
  This function pauses your Jewelbot.

  ```js
  Timer timer;
  timer.pause(1000); //this pauses your Jewelbot for 1 second.
  ```