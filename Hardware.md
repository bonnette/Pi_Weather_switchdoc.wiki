Look under the code tab in this repository you will find a picture (HW.jpg)

If you open this file you will see the components of the weather station.

At the top of the photo are the wind speed (anemometer) and wind direction sensors. This group of sensors is called the weather rack.

Bottom Left is the Raspberry Pi with its connections to both my computer (for power) via the USB port and the other sensors via the I2C buss and a single pin (connected to the anemometer).

Bottom middle is the Weather Board by Switchdoc Labs. This board provides connections to the weather rack. It also has a temperature sensor and a barometer (BMP280) built into it. There is also an I2C connection on this board. Standing upright on this board it the RTC (Real Time Clock). The clock is on the I2C buss.

To the right of the weather board is the Analog to digital converter (with the blue led on it).  