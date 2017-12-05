I didn't know much about python before I started this project. So, if it sounds a little amateurish...

The Raspberry Pi uses a Debian version of UNIX. When you log into the pi account on this device you are able to accomplish some things but not all. Many things that you want to accomplish require you to have "Super User" (su) privileges. So you will see me use "sudo" quite a bit. The meaning of sudo is "Super User DO" . At least that is what many people say on the web. Placing "sudo" in front of commands lets you accomplish many things without issue.

In Windows there are libraries that provide reusable code that you can use to accomplish tasks. UNIX has these too. Switchdoc Labs has created a python specific library that you can use to query things. There is a library for the RTC that sits on the weather board. This library is called "SDL_DS3231.py". Using this library you can set the clock and retrieve values from the clock.

Remember, I don't know much about python so what I tell you next is from my limited experience.
Here is a list of the things I believe to be true:
 
- When you write a python program you should add a ".py" to the file name. Example my file for for querying the weather sensors is called "getwthr.py"

- Libraries need to be in the same directory as your main program. Now, this is probably not true, and I'm sure if I researched more I would find a way for this not to be the case.

- Libraries for python need to be written for python and have a ".py" at the end of the file name.

- If you want to know what the library can accomplish for you. Simple read it. Also, look on line for examples of its use. Adafruit.com and switchdoc.com have many examples that you can examine.

- When you wish to execute a python program you type "sudo python program.py".

- Never disconnect power or, abruptly turn off the Raspberry pi. You could corrupt the SD card and lose data.

- Always gently shutdown the Pi using one of these commands: "sudo poweroff" or "sudo shutdown -h now". Then wait for the green activity light to turn off. 

# Other supporting repositories

In addition to this repository. There are two other repositories that support this project. 

- ### WeatherClient 
Is a project that creates a stand alone weather monitor center using an ESP8266 (Arduino) along with an OLED display to report the current weather conditions coming from the Pi Weather Rack..

- ### PC_WeatherClient
Is a project that creates a Windows application that continuously reports the weather coming from the Pi Weather Rack
