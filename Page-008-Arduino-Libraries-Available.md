Page updated 4/10/2024

### Introduction

To move forward with this project I decided to use investigate some ready made library examples, which can be found in the Arduino IDE library manager. My experience with the Arduino mcp_can library. I now felt I was ready to look at the example sketches that are provided with the Arduino IDE.

### CBUS2515 library 

This library by Duncan Greenwood is being used by a number of more experienced programmers within MERG. 

- The library Documentation can be found in this repository under CBUS2515 documentation.
- If you take a look at this short video it shows the setup required to get them [here.](https://youtu.be/7KzJbrHYHvM)
- The library at the start of my journey is at 1.1.19.
- This may get a update in the near future to amend some minor issues.

There are 3 examples that are available.

- Cbus_1in1out
- CBUS_empty
- CBUS_long_message_example
- You will also need 2 other 3rd party libraries to be able to follow along with the examples. ACAN2515 and Streaming

### Conclusion 

I did try the 1in1out example. My lack of understand how this library worked meant, I had a few issues which was a bit off putting at first. Which made me take a break from this project for a short time to reflect on it. After the break I found Martin's version of this sketch which had more documentation which was the icing on the cake for me.

### MergCBUS library

I have also had an experiment with this library initially for servo control. for more details see the page [What Next Servos](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/wiki/Page-013-What-next-Servos)