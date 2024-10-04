Page updated 4/10/2024

### Introduction

To move forward with this project I decided to use some ready made library examples which can be found in the Arduino IDE library manager.

Having looked at various source on the internet for some tips. I experimented with the Arduino mcp_can library. Once I felt I had enough experience I started to look at the example sketches that are provided with the Arduino IDE CBUS2515 library by Duncan Greenwood. In the Arduino IDE please install the CBUS2515 library

- If you take a look at this short video it shows the setup [here.](https://youtu.be/7KzJbrHYHvM)

### CBUS2515 library 

- The library at the start of my journey is at 1.1.19

- This may get a update in the near future to amend some minor issues.

There are 3 examples that are available.

- Cbus_1in1out

- CBUS_empty

- CBUS_long_message_example

The documentation for the library can be found [here.](https://github.com/MERG-DEV/CBUS2515)

- Examples have been stable since last year

- The example documentation has not been edited in the last 2 years.

- The has been updates to some of the library dependencies to fix some issues.

- You will also need 2 other 3rd party libraries to be able to follow along with the examples. ACAN2515 and Streaming

With all the libraries available you have a complete CBUS module using the Arduino environment. A minimum of additional code is required to create a fully functional, (FLiM) Full Layout implementation Model compliant module
