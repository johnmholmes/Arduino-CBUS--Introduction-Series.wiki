## Last edited 10/1/24

### Overview

I wanted to add some more events to the producer node, Then this would allow for more realistic testing to take place with the consumer node.

- This was to include having 3 different states for the LED pin 6, on the Arduino Nano.

- This took a little bit of head scratching to get it to work.

- First I tried using a simple delay function, this would not work.

- Second I tried using Millis Function, again this was unsuccessful.

- Third I tried using a for loop. This also failed.

- Finally I settled for using Timer 1, which worked but need me to learn how to use them.

## The sketches


### The producer sketch

Here you can see the Cbus3_enet_producer.ino sketch.

- No changes to this section of the code.

- Since the screen grab I have altered a couple of comments only to reflect the time delays between messages.

![Screenshot 2024-01-09 150804](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/assets/60571002/6b329fc9-613d-40e8-9341-8e3113ec7ef4)

- I have added the lines 38 to 43 to get the extra message data

![Screenshot 2024-01-09 150827](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/assets/60571002/09119847-fa6b-4c12-a24c-73671914284c)

### The consumer sketch


