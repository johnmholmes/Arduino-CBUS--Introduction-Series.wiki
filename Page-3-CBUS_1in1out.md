Using the example from the Arduino IDE the CBUS_1in1out is a good place to start the journey.

I will be using a Arduino Nano and a MCP2515 module for the demonstration

- The MCP2515 module requires the following pins 2,10,11,12,and 13 a well as a 5 volt an 1 GND

### The CBUS side will require the following pins

- Pin 4 this will be for a green led representing SLim mode

- Pin 5 this will be for a yellow led representing Flim mode

- Pin 6 this is for a push button to switch the module from various conditions

### The 1in1out requires a further 2 pins to be used.

- Pin 7 this will be used for triggering an event on the bus when the button is pressed or released.

- Pin 8 this will have an led to show when an event is received on the bus that the module has been taught to respond to.

