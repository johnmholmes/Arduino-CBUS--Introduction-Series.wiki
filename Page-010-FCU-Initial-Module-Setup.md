Page updated 30/9/24

Last updated 24/1/24

To be able to use the FCU you will need to join MERG. so you can get the program install files.
- https://merg.org.uk/
- You need a login and password to access the site.
- Link to the page [here](https://merg.org.uk/merg_wiki/doku.php?id=cbus_flim:cbus_flim)

- A short video is now available covering this [here,](https://youtu.be/73BnaEQI6RM)



### Stage 1 renegotiate

- Start the FCU program and have the module connected via a usb lead.
- To add the module to the FCU you will first need to use the Arduino Ide to send a message via the serial monitor. Type "r" in the message window and press enter on the computer keyboard. This is called "renegotiate"

![Screenshot 2024-01-17 215556](https://github.com/johnmholmes/CANmINnOUT/assets/60571002/44fa9d35-25c6-4c8c-85cb-de01be62c48f)

### Stage 2 Node setup FCU

- You will then see a new window appear from the FCU programme.
- Here you can see I have the Node Name as Node 1.
- The Node Number is set as 256.
- Node Type has picked up the Node Type from the 7 digit name given in the main sketch.

![Screenshot 2024-01-17 215831](https://github.com/johnmholmes/CANmINnOUT/assets/60571002/618a9196-6eb5-4dd5-9f63-e1192c9e3c76)

- Click the Ok button and you will see the module appear 

- Click on the file tab and scroll down to save and click save.

### Stage 3 Read properties

![Screenshot 2024-01-17 221650](https://github.com/johnmholmes/CANmINnOUT/assets/60571002/fa5f51f6-633a-4b76-8ffe-b520e455a9a2)

- Next you need to go to the Nodes tab and scroll down to Read Prosperities
- Next select the selected node there is a short cut you could use ALT + S

![Screenshot 2024-01-17 221754](https://github.com/johnmholmes/CANmINnOUT/assets/60571002/8b45331b-a720-4c23-916b-d22761f940e1)

- Here you can see the properties of the node.
- Click close

### Stage 4 Node variables
- In the Nodes Tab and click on the read NVs or Alt + R
- In the nodes Tab select update NVs...

![Screenshot 2024-01-17 222451](https://github.com/johnmholmes/CANmINnOUT/assets/60571002/a08f2c6c-da5d-4b3f-911e-ffb7fad76da5)

- Choose what you want the 6 inputs Node Variables to use from the 5 possible choices. 0 is the default in generic mode of the FCU
- I have set them all to 1 for this example.

![Screenshot 2024-01-17 222845](https://github.com/johnmholmes/CANmINnOUT/assets/60571002/989f22bd-f806-4418-94c5-24ab9baf3bb6)

- Now you will see the Node Variables have been changed.

![Screenshot 2024-01-17 223014](https://github.com/johnmholmes/CANmINnOUT/assets/60571002/587a02ba-9b4c-4a73-b17a-00c19274ff97)

### Stage 5 Test inputs

- Now I have ground out the pins A0 to A5 to create some events.

![Screenshot 2024-01-17 223207](https://github.com/johnmholmes/CANmINnOUT/assets/60571002/6f99eb76-0e15-4992-8c0f-7dbf651e77e6)

- Again click on save before exiting.

You are now ready to teach these events to other Nodes On your Bus.