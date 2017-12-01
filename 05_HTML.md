The file "index.html" is placed in the "/var/www/html" directory on the Raspberry Pi.

Each time you visit the web server on the pi. This file is accessed and its contents are executed within the browser.

The first part of the "index.html" file is a java script that reads the contents of "wthrdata.dat" file into a variable.

Next, the java script parses the comma separated data that was extracted from the "wthrdata.dat" file into separate variables such as "Wind Speed", Temperature, Humidity etc.

The last part of the "index.html" file uses HTML5 to display the contents of the variables onto a web page. 