[Computer Network - AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
authentication is a process to se who is permitted to use network resources.
authorized - It provides capabilities to enforce policies on network resources after the user has gained access to the network resources through authentication. 
Accounting – It provides means of monitoring and capturing the events done by the user while accessing the network resources.

2.What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
they would boot the local acs severs instead of using external alc

3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
![image](https://github.com/Cody354/ops301reading/assets/153008650/6e0293e8-7493-423f-8227-dcc57df2b8ba)


[RADIUS Concepts](https://archive.is/27Y19)

1. What are the benefits of using RADIUS for authentication and authorization?
its aviable on many OS 

2. What is RADIUS and what does it stand for?
RADIUS (Remote Authentication Dial-In User Service) is a client-server protocol and software that enables remote access servers to communicate with a central server to authenticate dial-in users and authorize their access to the requested system or service.

3. Research: What encryption algorithms does RADIUS use?
When RADIUS messages are transmitted over the network, they can be encapsulated within various protocols, such as UDP or TLS. The encryption and authentication methods applied to these protocols determine the security of RADIUS communications.
https://chat.openai.com/share/3c84dada-cb55-4c60-b015-c068a230ef8d