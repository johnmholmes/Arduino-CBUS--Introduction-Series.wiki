## Last updated 8/1/24

### First simple sketch

- The sketch sends two short event on to the can bus. I show these messages being received into JMRI.

- Please note I am not using Duncan Greenwoods libraries for these simple test. These libraries are written to be used in a totally different way from what I am trying to do at this early stage. They are based on following the MERG way of doing things, which means you mimic the previous kit way of using SLIM and FLIM and require 2 extra LEDs and a push button.

- This can be found in the test sketches folder in the repository.

### The Can frame message

Here you can see the output from within JMRI CBUS console window.

![Screenshot 2024-01-07 113918](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/assets/60571002/3788c23d-c791-4a05-a6e5-d3c8c0027657)

- Here you can see, I have highlighted the actual can frame message received. In the brackets you see 382, this comes from the can 11 bit header, I will explain this in more details later.

- The next two digit's, represent the c bus op code, and in this case 99 equals, as of, which is a short event off, and in the second message you see we have 98, which is equal to, as on, which is a short event on.

- The next 4 digits, which are all zero, these get used in c bus to represent the node numbers, which can be used to help you identify which module is sending the events. In short messages we tend to just use event numbers to control things.

- The final 4 digits, represent the event number in the message. so in this case, it is event 2 on the can bus. We can have a total of 65535 events by using just 4 different bits. this would look like FF FF instead of 00 02. which is shown in the hex format.

### The CBUS message window

Here you can see the c bus message window, and it is showing the it is a message from c bus to JMRI.

- Next you will see a time stamp for the message, and also that it is equal to, an off, and its E N or event number of 2

![Screenshot 2024-01-07 120748](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/assets/60571002/bad80170-4a2a-4e6b-b8a2-b5c8f7419ae2)

- The next part you see is just a better description which can be turned on or of using the tick box at the bottom of the window.



