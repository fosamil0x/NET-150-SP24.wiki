This is my Tech Journal for my labs in this class. \

_**Lab 2-1: Intro to Packet Tracer and Deploying/Pinging Devices**_

**Things to consider** \
_Summary_ \
This lab involved simulating a network with switches and workstations in Packet Tracer. Knowing how to quickly set up a network in Packet Tracer seems like something that I will definitely need to know how to do in the future. That being said, I hope to work with this program more because it seems like a good tool for learning about networking. \
_How do you deploy workstations and switches in Packet Tracer?_ \
The bottom left box is how to navigate all of the things you may want to bring into your workstation. The top row of icons in that box is for categories, and the bottom row is all of the things in whatever category you choose. \
_How do you connect these devices with cables?_ \
The lighting icon is the category for Connections. I don’t know what the purpose of each different type of connection is, but this lab used Copper Straight-through Cables and Copper Cross-Over cables. For this lab, I clicked on the cable that I wanted and then on the workstation that I wanted to connect. A menu popped up asking what type of connection I wanted. I chose the one that I was instructed to use, and then did the same thing but on the switch in the middle of the work station.  \
_How do you access the command-line terminal on a Packet Tracer PC?_ \
After clicking on the workstation that you want to open cmd on, click on the Desktop menu in the top bar of the box that pops up. Command Prompt is one of the first few options in the top bar of the Desktop Screen.  \
_Addition: What are my thoughts on the lab?_ \
I think this lab tied together some of the stuff that we have talked about so far. This lab made it easier for me to visualize what switches do and how they operate. I also like how packet tracer works; for a program with a ton of options, it doesn’t seem difficult to navigate. I look forward to using it more, as well as doing more networking stuff throughout the course. \
 \
 \

_**Lab 2-2: Observing LAN Activity with Wireshark**_ \
**Summary ** \
This lab involved using Wireshark to observe LAN traffic. With the instructions provided, I was able to find my Default Gateway’s IP address, the MAC address of my workstation, the MAC address of my Default Gateway Router Interface, and the IP address of a website. I’ve used wireshark a few times before for other classes and I still have a hard time with it, but I imagine more practice with the program will help me make more sense of it. \
_What is a MAC address? What are its components?_ \
A MAC address is a unique 6 byte address that is assigned by the vendor of a device. The first 3 bytes are used to identify the vendor, while the last 3 bytes are to identify the Network Interface Controller. \
_How to get a MAC address_ \
You can find your MAC address through a few different methods. In this lab, I used Wireshark to find my MAC address by generating traffic in Terminal. I pinged my default gateway and found the MAC address of the source where that ping was coming from. This is the MAC address of my device.  \
_What is Wireshark? How do we use it?_ \
Wireshark is a network traffic analyzer. It is able to detect traffic between a host and the network that it uses. We use Wireshark by starting a capture and seeing what traffic is happening. We can analyze the different protocols that happen to find IP and/or MAC addresses, determine what traffic is happening, as well as a ton of other things. \
_How to find a protocol in Wireshark_ \
Finding a protocol in Wireshark can be done by looking at the protocol column after starting a capture. This will tell you the protocol of a given frame. A brief list of protocols and what they are can be found [here](https://wiki.wireshark.org/InternetProtocolFamily). Additionally, we can filter by protocol using the search bar. \
 \
 \