# Arduino CBUS® Overview
 
This repository serves as a comprehensive record of my Arduino Nano exploration, specifically in conjunction with the MCP2515 module and the CBUS® protocol. Developed in 2007 and registered by Dr. Mike Bolton, the CBUS® protocol is freely available for both personal and commercial use. Henceforth, I will refer to it simply as CBUS in my documentation.

The CBUS protocol has gained widespread adoption among MERG (Model Electronic Railway Group) members, particularly when used in conjunction with kits featuring PIC microcontrollers. These kits come pre-loaded with code for PICs, and users can employ programs like FCU (FLiM Configuration Utility) or JMRI (Java model railroad interface) node manager to teach these units to respond to specific events transmitted along the Can bus.

Enthusiastic Arduino microcontroller users have been actively working on adopting the CBUS protocol for various Arduino devices. MERG has released an Arduino shield kit intended for use as a development platform, enabling the creation of diverse future kits. This shield provides a more robust connection for the Can interface chip and is compatible with other sensor shields, offering expanded peripheral connectivity. The team has also released basic sketches for testing the kits. It's important to note that this project is in its early stages and utilizes a variety of libraries that interlink with each other.

I initially delved into CBUS around two to three years ago but found it too complicated for adoption at that time. While I enjoy building kits, I felt limited by the available kit range and was more accustomed to crafting my own modules using Arduino and programming them to achieve precise functionalities. This decision was influenced by my passion for programming and the desire to achieve specific results.



