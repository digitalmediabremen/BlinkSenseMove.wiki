## Recommended Software Toolchain Setup

We recommend the [Arduino IDE][1] plus [Teensyduino][2] as a Developement platform for Blink Sense Move. This Toolchain should work on most Linux, Windows and MacOs systems. While installing Teensyduino ensure that the version you are installing is compatible with your installed Arduino IDE.

[1]: https://www.arduino.cc/en/main/software
[2]: https://www.pjrc.com/teensy/td_download.html

## Writing a sketch
Make sure that the BSM_System.h file is in your sketch folder and include it via `#include "BSM_System.h"`. This file contains all the Pin definitions of the Blink Sense Move board as they are written out on the board. This makes coding your sketch really easy, as i.e. instead of writing out pin numbers, you can just write `digitalWrite(LED01, HIGH);` and `LED01` will light up.

## Recommended Arduino Libraries