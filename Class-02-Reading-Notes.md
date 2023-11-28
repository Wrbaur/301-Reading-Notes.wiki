### Readings: Network scanning with NMAP

## Reading and resource [What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques/)

## Why does this matter?
- Knowing what ports do what is one area to check for troubleshooting, and being familiar with what each does can isolate problems quicker

## What is a port? Describe it with an analogy that would help a family member understand.
- Ports are like the doors to a hotel, if the hotel had 131,082 rooms. If you don't have access to any door you don't have a room to stay in. 

## What does a port scanner send to a port to check the current status?
- The scanner sends a request to connect to these ports in order to learn the response of each port. 

## When a port scanner sends a request to connect, what are the three possible responses? Describe them.
1. Open, Accepted: The computer responds and asks if there is anything it can do for you.
2. Closed, Not Listening: The computer responds “This port is currently in use and unavailable at this time.”
3. Filtered, Dropped, Blocked: The computer doesn’t even bother to respond. 
[source](https://www.varonis.com/blog/port-scanning-techniques)
 

## What is the difference between TCP and UDP?
- TCP has an order to it, there are rules to establishing the connection, a request is sent, verified, and then a message is sent back. UDP is just one-way traffic, it doesn't care if it gets a response or not. 

[Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)
List and describe the ports used for the following:
- Telnet - TCP port 23, this protocol establishes a text-based session with another device or server. 
- SSH - TCP Port 22, This is a secure protocol used to remotely access and communicate securely over a network.
- DNS - UDP Port 53, This translates websites into IP addresses. 
- SMTP - TCP port 25, This is the standard for sending emails between servers. 
- HTTP - TCP port 80, This is used to connect to the internet.
- HTTPS - TCP port 443, This port uses encryption to protect anything while it is being transmitted. 
- RDP - TCP port 3389, This port is used to connect to other computers on Windows and interact with them remotely.
- Ping - ICMP, This doesn't have a specific port. 