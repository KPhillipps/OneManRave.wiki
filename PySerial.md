Send data from Python ESP32 by USB.

`pip3 install pyserial`

## Code
``` Python
#SeriaPort class to comunicate Python with ESP32

import serial

class SerialPort:
    def _init(self, port, baudrate):
        self._esp32=serial.Serial(port, baudrate)

    def sendData(self,data):
        self._esp32.write(data)

    def disconect(self):
        self._esp32.close()
```

