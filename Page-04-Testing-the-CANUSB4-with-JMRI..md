## Last updated 8/1/24

### First simple sketch

- The sketch sends two short event on to the can bus. I show these messages being received into JMRI.

- Please note I am not using Duncan Greenwoods libraries for these simple test. These libraries are written to be used in a totally different way from what I am trying to do at this early stage. They are based on following the MERG way of doing things, which means you mimic the previous kit way of using SLIM and FLIM and require 2 extra LEDs and a push button.

- This can be found in the test sketches folder in the repository.

### The Can frame message

Here you can see the output from within JMRI CBUS console window.

![Screenshot 2024-01-07 113918](https://github.com/johnmholmes/Arduino-CBUS--Introduction-Series/assets/60571002/3788c23d-c791-4a05-a6e5-d3c8c0027657)

- Here you can see, I have highlighted the actual can frame message received. In the brackets you see 382, this comes from the can 11 bit header, I will explain this in more details later.