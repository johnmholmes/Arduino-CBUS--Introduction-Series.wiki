My journey into the realm of Arduino, Can bus, and eventually CBUS began during a vacation, away from my layout and hobbies. Fuelled by a desire to keep my mind active and explore new problem solving approaches, I took advantage of having access to a laptop and a pair of Arduino Nanos. Eager to dive into the world of Can bus, I purchased five MCP2515 modules to start my exploration.

Choosing to delve into the Can bus system initially was a deliberate decision. I aimed to establish a foundational understanding of this system before venturing into CBUS, given that CBUS is intricately built around the Can bus system. This sequential approach allowed me to grasp the basics, laying a solid groundwork for my eventual exploration into the more specialized CBUS protocol.

The absence of my usual layout and hobbies provided an ideal opportunity to engage in this educational pursuit, and the journey began with a series focused on understanding and working with the Can bus system. 

The learning of Can can be found [here.](https://github.com/johnmholmes/YouTube-Can-Arduino-Nano)

Having looked at various source on the internet for some tips. I experimented with the Arduino mcp_can library. Once I felt I had enough experience I started to look at the example sketches that are provided with the Arduino IDE CBUS2515 library by Duncan Greenwood. In the Arduino IDE please install the CBUS2515 library

- If you take a look at this short video it shows the setup [here.](7KzJbrHYHvM)

# CBUS2515 library 

-The library at the start of my journey is at 1.1.19 

There are 3 examples that are available.

- Cbus_1in1out

- CBUS_empty

- CBUS_long_message_example

The documentation for the library can be found [here.](https://github.com/MERG-DEV/CBUS2515)

-Examples have been stable since last year

-The example documentation has not been edited in the last 2 years.

-The has been updates to some of the library dependencies to fix some issues.

-You will also need 2 other 3rd party libraries to be able to follow along with the examples. ACAN2515 and Streaming

With all the libraries available you have a complete CBUS module using the Arduino environment. A minimum of additional code is required to create a fully functional, (FLiM) Full Layout implementation Model compliant module

### Cbus Basic Information

To be able to work with CBUS you need to understand a few terms you will come across which can be a little bit strange at first. Here is some of the jargon you will hear being bantered around by people who use it.

- SLiM stands for (simple, layout, implementation, model) One of the starting criteria for CBUS was the ability to set up and use the system without any need for a PC or any similar configuration device using the CBUS itself. Configuration was to be entirely manual using switches on the modules. This use of CBUS modules is called SLiM..



