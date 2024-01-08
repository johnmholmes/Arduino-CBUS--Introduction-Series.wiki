## Last updated 8/1/24

### Overview

I have now added the sketch called can_led1_v1 to the example folder. This just responds to the two messages received from the cbus_01. This was to make sure I had something working with the previous sketch. This to me is like the hello world test.

- We can now toggle an LED.

- If you have any question or suggestions for this sketch please consider emailing me the link is at the bottom of the page.

### The sketch

![Screenshot 2024-01-08 220302](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/assets/60571002/610d8dc4-7e32-4c84-9a9c-afb8f48f1ce1)

- You can see we have an led on pin 6.

- we also have an interrupt to handle the incoming events.

- The void Loop Function has no code in this example.

![Screenshot 2024-01-08 220606](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/assets/60571002/40b0bc2d-7ee1-4689-a2de-a8868808375d)

- This main section of code handles the message and has a lot of serial prints to help with debugging

![Screenshot 2024-01-08 220629](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/assets/60571002/25890e93-7174-4341-9448-2d26fb78dddd)

- This section has the important part which is checking to see if the message has the data we are interested in. 

- It is looking for two different events arriving on the bus.

### Conclusion

- This sketch works to give me some confidence I am going in the right direction with this protocol.

- I will not show this in a video as I have already created a much better test which will be shown in a video in the near future.
