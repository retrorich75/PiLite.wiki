This section refers to the Ciseco software that ships with the Pi-Lite.

Once the Pi-Lite is powered up and running you can communicate with it via the serial port. The serial port can be accessed in two different ways:
1. From a serial terminal or program on the Raspberry Pi when plugged into the GPIO
2. From the FTDI connector (described in a following section below).

When plugged into the Raspberry Pi, the serial port is likely to show up as /dev/serial0, but on your specific machine or controller it may be a different port. 

You can use minicom or another similar terminal program to access it:
`minicom -b 9600 -o -D /dev/serial0`

Of course you can also address the serial port from a program you have written on the Pi. See the **Code** pages  on examples for inspiration.

The general rules are as follows:
1. You can send any text, which will be scrolled on the Pi-Lite.
2. When $$$ is received, all scrolling stops and the Pi-Lite enters command mode. See the command reference below. “$$$” will not be output on the scrolling display.
3. Scrolling will start again when a non-command character is received.
4. All control characters, including line feed (<LF>) are ignored at all times. The only exception is carriage return (<CR>) which terminates a command, but is otherwise ignored.
5. Any data received other than commands switches the display to scroll mode and displays the character via scrolling.
Power up sequence
On powerup the Pi-Lite will send identification and version down the serial port
"Pi-Lite version n.n"
Note, this will not show on the LEDs.

The following sequence is then run through:
1. delay for 1 second (0.5 for the Uno bootoloader and an additional 0.5 waiting for $$$ if you wish to silently interupt to avoid the splash screen)
2. scroll a single row down and up
3. scroll a single column right and left
4. Display Pi-Lite Logo with firmware version number (denoted by single LEDs top right)
This sequence can be interrupted by sending a $$$.

**Display lay out**

Pixel (1,1) is upper left and (14,9) is lower right. 
GPIO connector is at the top left hand side.
See main Wiki page for diagram.

**Command mode**

Entering command mode:
When $$$ is received the Pi-Lite responds with “OK” and enters command mode.
All commands must be terminated by a carriage return
<command><CR>
If <command><CR> is not received within a few seconds of $$$, the command terminated and ignored.
After receiving and carrying out a command, the Pi-Lite leaves command mode, and returns to scroll mode.
If invalid data is received whilst expecting a command character then the command is ignored and command mode terminated.
***
SPEED
Set scrolling delay in ms 1 is scrolling very fast, 1000 is scrolling very slow. 
The default speed is 80ms.
***
`SPEED(value)`
`$$$SPEED200[RETURN]`
***
Frame buffer (one digit per pixel - 126 digits in total)
represent each LED state (on or off)
***

`F(value)`
example (pacman) `$$$F000000000000000000000111000011111110011111110111111111111101111111101111011000110011000110000000000000000000000000000000000000`
***
(value) is a 126 character string in ones and zeros to
***
Bargraph
(column) 1 to 14
(value) 0 to 100%
NB these commands do not over write the screen, this is by design to allow mixed modes, if you want a clear screen,issue an `ALL,OFF` first

`B(column),(value)`
examples
`$$$B1,89[RETURN]` - column 1 set to 89%
`$$$B14,20[RETURN]`  - column 14 set to 20%
***
VU meter (horizontal 2 rows) set row r (1-2) to val in (row) 1 or 2
NB these commands do not over write the screen, this is by design to allow mixed modes, if you want a clear screen, issue an `ALL,OFF` first
***
`V(row),(value)`
examples
`$$$V1,89[RETURN] - bar 1 set to 89% (value) 1 to 100%`
`$$$V2,20[RETURN] - bar 2 set to 20%`
***
Pixel set a pixel state
(column) 1 to 14
(row) 1 to 9
(action) ON,OFF,TOGGLE
***
`P(column),(row),(action) `
examples 
`$$$P4,4,ON[RETURN]`
`$$$P4,4,OFF[RETURN]`
`$$$P4,4,TOGGLE[RETURN]`
***
ALL set all the pixels on or off
(value) ON or OFF
***
`ALL,(value) `
examples
`$$$ALL,ON`
`$$$ALL,OFF`
***
Scroll val columns left or right
(value) -1 to -14 will shift to the right
(value) 1 to 14 will shift to the left
Once a pixel is off the display, it wont come back when you scroll back
***
`SCROLL(value)` 
examples 
`$$$SCROLL-4[RETURN]`
***
Text display at location x,y a text character
***
`T(column),(row),(character)`
examples
`$$$T1,1,Z[RETURN]` - display a Z at location 4,4