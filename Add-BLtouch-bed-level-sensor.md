## 1.wiring <br>
![wiring to board](https://github.com/hackaday3D/marlin_stm32/raw/master/image/BLtouch.jpg)

## 2.edit Configuration.h file:<br>

### 1)edit <br>
`//#define BLTOUCH`<br>
 to <br>
`#define BLTOUCH`<br>

### 2)edit <br>
`#define Z_MIN_ENDSTOP_INVERTING true//false // set to true to invert the logic of the endstop.`<br>
to<br>
`#define Z_MIN_ENDSTOP_INVERTING  false // set to true to invert the logic of the endstop.`<br>