## RADIUS Authentication

## Reading & Resource [Computer Network - AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

## Why is this important?
- This subject is important as it provides different ways users are authenticated for a system and is a form of security for a network.

## Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
1. Authentication - verify a user and their access to the network, This is like giving your ID to get into a work building.
2. Authorization - Now that they have access to the network what are they supposed to have access to? Limiting access within the building to needed spaces.
3. Accounting  - Monitoring of what is happening on a system. This is like the record keeping of when you badge into work. 

## What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
- They should use the local database of devices as a backup in the method list. 

## What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
- This sends the access request to a server for decision and then passes the decision back.
![image](https://github.com/Wrbaur/301-Reading-Notes/assets/146786765/b1e2e2b6-ce43-4edb-ac48-71f951a7714b)


[RADIUS Concepts](https://archive.is/27Y19)

## What are the benefits of using RADIUS for authentication and authorization?
- Centralized management, enhanced security, and scalability. allows for easy implementation of consistent policies making network admin easier. 

## What is RADIUS and what does it stand for?
- Remote Authentication Dial-In User Service. It's a network protocol providing the AAA's who typically connect remotely for services. 

## Research: What encryption algorithms does RADIUS use?
- PAP and Chap versions of password encryption ( password authentication protocol, Challenge handshake authentication protocol) and Transport layer security in the form of EAP-TLS Extensible Authentication Protocol. 

## Videos
[Authentication Methods](https://www.professormesser.com/network-plus/n10-008/n10-008-video/authentication-methods-n10-008/)
[Defense in Depth](https://www.professormesser.com/network-plus/n10-008/n10-008-video/defense-in-depth-n10-008/)
[RADIUS and TACACS](https://www.professormesser.com/security-plus/sy0-401/radius-and-tacacs-2/)
[Kerberos](https://www.professormesser.com/security-plus/sy0-401/kerberos-2/)