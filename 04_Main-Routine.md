The main routine called "getwthr.py" uses python to:

- Read the time and date from the DS3231 real time clock chip on the switchdoc weather board
- Read the temperature from the BMP280 chip on the switchdoc weather board. This temperature is the "internal equipment box temperature".
- Read the humidity from the AM2315 temperature / humidity sensor (a stand alone probe connected to the I2C buss)
- Read the temperature from the AM2315 temperature / temperature sensor (a stand alone probe connected to the I2C buss). This temperature is the "Outdoor Temperature"
- ****AM2315 note**** The AM2315 manufacturer designed the sensor to go into "sleep mode" to avoid self heating of the sensor. This means you have to read the device twice to get a reading from it (The first read wakes it up and the second read, reads it). The sensor does not respond to an Arduino I2C scan or a Raspberry Pi I2C scan. However, you can run the i2cdetect -y 1 twice quickly and it will often pick the sensor up on the second run.
- Read the atmospheric pressure from the BMP280 chip on the switchdoc weather board
- Read the wind speed from the switchdoc weather board (the wind speed sensor is connected to the weather board)
- Read the wind gust from the switchdoc weather board
- Read the wind direction from the switchdoc  analog to digital converter sitting on the I2C buss (the wind direction sensor is connected to the weather board and the weather board is connected to the ADC)

After reading and storing each of the above values. The routine then "prints" each value onto the terminal screen.

The next task is to open a file called wthrdata.dat and dump the JSON formatted values into the wthrdata.dat file.

Finally we take the wthrdata.dat file and copy it from it's current location into the "/var/www/html" directory on the Pi. This file is then used by "index.html" to display the weather information in a web browser.