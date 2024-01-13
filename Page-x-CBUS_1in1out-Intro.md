## Last updated 13/1/24

Using the example from the Arduino IDE the CBUS_1in1out is a good place to start my journey.

I am using a Arduino Nano clone and shield from [here.](https://www.aliexpress.com/item/1005005389077116.html?spm=a2g0o.productlist.main.69.70c46a9dAL2u4O&algo_pvid=3c2365ac-5341-4dbb-ac49-605a41d14f75&aem_p4p_detail=20231214203450934389565532430000893263&algo_exp_id=3c2365ac-5341-4dbb-ac49-605a41d14f75-34&pdp_npi=4%40dis%21GBP%211.73%210.87%21%21%212.14%21%21%402103081017026148906272055ea6f2%2112000032852433521%21sea%21UK%214596211013%21AB&curPageLogUid=ieMhN62fcRus&search_p4p_id=20231214203450934389565532430000893263_8) and a MCP2515 module from [here.](https://www.aliexpress.com/item/1005005275692318.html?spm=a2g0o.productlist.main.1.26ea3404MHuDWL&algo_pvid=31a9a48c-545a-4c8c-9619-fbd5d30756ee&algo_exp_id=31a9a48c-545a-4c8c-9619-fbd5d30756ee-0&pdp_npi=4%40dis%21GBP%210.82%210.72%21%21%211.02%21%21%402103244817026154284756198efbd9%2112000036214841342%21sea%21UK%214596211013%21AB&curPageLogUid=UxdgqNnSCPtE) for the demonstration.

![Screenshot 2023-12-14 092740](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/assets/60571002/7a373290-6cd2-496a-936c-7bd7908ed617)

- The MCP2515 module requires the following pins 2,10,11,12,and 13 a well as a 5 volt an 1 GND

### The CBUS pins

- Pin 4 this will be for a green led representing SLim mode

- Pin 5 this will be for a yellow LED representing Flim mode

- Pin 6 this is for a push button to switch the module from various conditions set active low.

### Functional pins.

- Pin 7 this will be used for triggering an event on the bus when the button is pressed or released.

- Pin 8 this will have an LED to show when an event is received on the bus that the module has been taught to respond to.

### The Sketch

This sketch is a good starting point for a simple CBUS module to send out a CBUS event when pin 7 state changes, and to react when an event taught to the module will change the state of an LED on pin 8.

- There is a need for users to be prepared to change certain parts of the sketch, depending on the Arduino they use, and if they want to use different pins for the user items. In my case the Can board has a 8 megahertz crystal installed. The sketch has a default value set at 16 megahertz due to the kit design possibly using a 16 megahertz crystal.

- Line 152 change to CBUS.setOscFreq(8000000UL);

- The plan is the user will not need to worry about learning the basics of C++ programming, as they will use tools they will be already use to using, I E the FCU or JMRI node manager.

- If you are like me I want to understand how things work so I can do more with the sketches at a later stage.

### Libraries 

![Screenshot 2023-12-13 082250](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/assets/60571002/28c01a37-b254-49d0-8fe2-f62ffdb2ae25)

As stated on the previous page if you install the CBUS2515 library within the Arduino IDE it will also install the dependency files required. The streaming library can be downloaded using the Arduino Library manager.

- CBUSswitch.h , CBUSLED.h. and CBUSconfig.h while they are included here they could be left out of the sketch, as they are automatically called up by including CBUS2515. However the author prefers to have them included in case they ever get removed from the dependencies of that library.

### CBUSswitch.h 

I have questioned this library as in normal sketches this would throw up an error as the actual library is CBUSSwitch.h, Having looked at the other libraries It seems this is fixed by the CBUS2515 calling for the correct file.

- This does get picked up by the Arduino IDE if you have the preference setup to show all errors including verbose.

![Screenshot 2023-12-13 113837](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/assets/60571002/41d2dc6c-847b-4713-a527-e283ca828b0d)

- The library sets up any user pin declared to use the usual pinMode(pin, OUTPUT_PULLUP) This library gets its value from line 173 moduleSwitch.setPin(7, LOW);

### Video 4 Sketch Introduction

I have released a 4 minute video to cover some of the basics of the sketch and a few basic test that can be carried out once uploaded to the Arduino Nano.

- [Arduino CBUS ® part 4 Arduino Nano 1 In 1 Out Example Part 1](https://youtu.be/BWEl5dWNB-o)

This screen grab shows some of the test results in the serial monitor.

![Screenshot 2023-12-14 121456](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/assets/60571002/176cb68c-a83b-4c05-94ce-c6fcc6b27ff6)

# Next stage of testing

The next stage of testing you will need a CANUSB4 kit from MERG, so we can connect a windows pc to the can bus network. There maybe other options for doing this, however at this stage I am not aware of them. more details can be found [here.](https://www.merg.org.uk/resources/cbus) with the membership and the kit and postage you will be in for about £40 depending on your country.

- You can download a program called FCU to help configuring the modules. This will only work on a windows based machine.

- Alternatively you will need to download JMRI so you can use the MERG node manager.

I will be looking at both methods, but not sure which I will show first.

If you are planning on automation JMRI is a good way to go in my opinion, if you are planning only a simple layout the other can bus series I am working on maybe a better solution for you.

MERG CANUSB4 Unit see [here.](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/wiki/Page-4-MERG-CANUSB4)

For configuration with JMRI see [here.](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/wiki/Page-5-1in1out-Configuration-JMRI)

For configuration with MERG FCU see [here.](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/wiki/Page-6-1in1out-configuration-FCU)