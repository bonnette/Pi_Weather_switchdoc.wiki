So I didn't know much about python before I started this project, So, if it sounds a little amateurish...

The Raspberry Pi uses a Debian version of UNIX. When you log into the pi account on this device you are able to accomplish some things but not all. Many things that you want to accomplish require you to have "Super User" (su) privileges. So you will see me use "sudo" quite a bit. The meaning of sudo is "Super User DO" . At least that is what many people say on the web. Placing "sudo" in front of commands lets you accomplish many things without issue.

In Windows there are libraries that provide reusable code that you can use to accomplish tasks. UNIX has these too. Switchdoc Labs has created a python specific library that you can use to query things. There is a library for the RTC that sits on the weather board. This library is called "SDL_DS3231.py". Using this library you can set the clock and retrieve values from the clock.

Remember, I don't know much about python so what I tell you next is from my limited experience.
Here is a list of the things I believe to be true:
 
1 When you write a python program you should add a ".py" to the file name. Example my file for for querying the weather sensors is called "getwthr.py)

