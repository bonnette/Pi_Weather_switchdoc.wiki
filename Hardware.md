Look under the code tab in this repository you will find a picture (HW.jpg)

If you open this file you will see the components of the weather station.

At the top of the photo are the wind speed (anemometer) and wind direction sensors. This group of sensors is called the weather rack.

Bottom Left is the Raspberry Pi with its connections to both my computer (for power) via the USB port and the other sensors via the I2C buss and a single pin (connected to the anemometer).

Bottom middle is the Weather Board by Switchdoc Labs. This board provides connections to the weather rack. It also has a temperature sensor and a barometer (BMP280) built into it. The temperature sensor will be used as a monitor for the temperature inside the equipment box. There is also an I2C connection on the weather board. The BMP280 can be queried using the I2C buss. 
Standing upright on the weather board is the RTC (Real Time Clock). The clock is on the I2C buss.

To the right of the weather board is the Analog to digital converter (with the blue led on it). This board is used to take the analog data from the wind direction sensor and convert it to a digital signal that can be used to calculate the direction of the wind.

Just below the ADC is the AM2315 temperature and humidity sensor (grey cigar shaped). This sensor sits on the I2C buss. The sensor will be used to provide "Outside Temperature" and humidity. 

Finally the small board on its side on the right side of the picture (just to the left of the AM2315) is a "grove" I2C buss. It is used to extend the I2C buss. There are no active components on this board. It is used to allow more components to be connected to the I2C buss using "grove" connectors.