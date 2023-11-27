# Readings: Network Traffic Analysis with Wireshark

## Reading & Resources [Layers of OSI Model](https://www.geeksforgeeks.org/layers-of-osi-model/)

## Why is this important 
- This is important to understand as these are the basic parts of network and most modern communication. 

## What does “OSI” stand for?
# List the 7 layers of the OSI model and what each one is responsible for.
7. Application layer - Helps identify the client and synchronize the communication 
6. Presentation Layer - Data is extracted and manipulated to the correct format for transmission. 
5. Session Layer = Establishes the connection, maintains the connection, and authenticates to ensure security 
4. Transport layer - Brings service from the network layer and provides it to the Application layer.
3. Network Layer - Transmission of data from one host to another, located in different networks. 
2. Data Layer - Node to Node Delivery. 
1. Physical Layer - Establishes the Physical connection between the devices 

# Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?
- Network, Data, and Physical are the hardware layers as they have an effect on the physical ability to connect. 
- session, presentation, and application are the - software layers They rely on computation rather than physical transmission 

# How can the OSI model be used in troubleshooting?
- We can determine which layer an error may be occurring, each layer has distinct characteristics of what can go wrong and thus the ability to identify the problem. 

## [What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)

# Feel free to stop at “How to Use Wireshark”

# What is Wireshark?
- A network packet capture tool. 

# What is a packet?
- A unit of data on a network 

# What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?
- Packet Capture: Wireshark listens to a network connection in real-time and then grabs entire streams of traffic – quite possibly tens of thousands of packets at a time.
- Filtering: Wireshark is capable of slicing and dicing all of this random live data using filters. By applying a filter, you can obtain just the information you need to see.
- Visualization: Wireshark, like any good packet sniffer, allows you to dive right into the very middle of a network packet. It also allows you to visualize entire conversations and network streams. [Source](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)