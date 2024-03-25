https://www.geeksforgeeks.org/layers-of-osi-model/
Layers of the OSI Model
1. What does “OSI” stand for?
OSI stands for Open Systems Interconnection. It is a 7-layer architecture with each layer having specific functionality to perform. All these 7 layers work collaboratively to transmit the data from one person to another across the globe. OSI model was developed by ISO – ‘International Organization for Standardization‘, in the year 1984.

2. List the 7 layers of the OSI model and what each one is responsible for.
-Physical Layer – Layer 1 It is responsible for the actual physical connection between the devices.
-Data Link Layer (DLL) – Layer 2 The data link layer is responsible for the node-to-node delivery of the message. The main function of this layer is to make sure data transfer is error-free from one node to another, over the physical layer. 
-Network Layer – Layer 3 The network layer works for the transmission of data from one host to the other located in different networks. It also takes care of packet routing i.e. selection of the shortest path to transmit the packet, from the number of routes available. The sender & receiver’s IP addresses are placed in the header by the network layer. 
-Transport Layer – Layer 4
The transport layer provides services to the application layer and takes services from the network layer. The data in the transport layer is referred to as Segments. It is responsible for the end-to-end delivery of the complete message. The transport layer also provides the acknowledgment of the successful data transmission and re-transmits the data if an error is found.
-Session Layer – Layer 5
This layer is responsible for the establishment of connection, maintenance of sessions, and authentication, and also ensures security.
-Presentation Layer – Layer 6
The presentation layer is also called the Translation layer. The data from the application layer is extracted here and manipulated as per the required format to transmit over the network. 
-Application Layer – Layer 7
At the very top of the OSI Reference Model stack of layers, we find the Application layer which is implemented by the network applications. These applications produce the data, which has to be transferred over the network. This layer also serves as a window for the application services to access the network and for displaying the received information to the user. 

3. Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?
-Hardware Layers: These layers involve the physical components of the network infrastructure and are primarily responsible for the transmission and reception of data signals. Hardware layers deal with electrical, mechanical, and optical aspects of networking. The primary hardware layers in the OSI model are:

Physical Layer: This layer deals with the physical transmission of data over the network medium. It includes hardware components such as cables, connectors, network interface cards (NICs), hubs, and repeaters.

Data Link Layer (partly): While the Data Link Layer involves both hardware and software, some of its functions, such as framing and error detection, are implemented in hardware, particularly in network interface cards and switches.

-Software Layers: These layers involve the logical and protocol aspects of networking and are implemented through software running on network devices. Software layers handle tasks such as data formatting, routing decisions, error recovery, and application-level interactions. The primary software layers in the OSI model are:

Network Layer: This layer is responsible for logical addressing, routing, and path determination. It involves software components such as routers, which make forwarding decisions based on logical addresses (e.g., IP addresses).

Transport Layer: The Transport Layer provides end-to-end communication services for applications. Protocols like TCP and UDP operate at this layer, managing data flow, error detection, and reliability. Implementations of these protocols reside in software.

Session Layer: This layer establishes, manages, and terminates connections between applications. It provides services such as session establishment, synchronization, and data exchange coordination, primarily implemented in software.

Presentation Layer: The Presentation Layer is responsible for data translation, encryption, and compression. It ensures that data exchanged between applications can be properly interpreted, primarily through software-based implementations.

Application Layer: The Application Layer provides network services directly to user applications. It encompasses various application-level protocols and services, such as HTTP, FTP, SMTP, and DNS, which are implemented in software.

In summary, hardware layers primarily deal with physical transmission and reception of data, while software layers handle logical and protocol-related functions. The distinction helps in understanding how different network components and protocols are implemented and interact within the OSI model.

4. How can the OSI model be used in troubleshooting?
It standardizes network communications, as each layer has fixed functions and protocols.
Diagnosing network problems is easier with the OSI model.
It is easier to improve with advancements as each layer can get updates separately.


[What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)

Feel free to stop at “How to Use Wireshark”
1.What is Wireshark?
-Wireshark is a network protocol analyzer, or an application that captures packets from a network connection, such as from your computer to your home office or the internet. Packet is the name given to a discrete unit of data in a typical Ethernet network.

2. What is a packet?
Packet is the name given to a discrete unit of data in a typical Ethernet network.

3. What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?
-Packet Capture: Wireshark listens to a network connection in real time and then grabs entire streams of traffic – quite possibly tens of thousands of packets at a time.
-Filtering: Wireshark is capable of slicing and dicing all of this random live data using filters. By applying a filter, you can obtain just the information you need to see.
-Visualization: Wireshark, like any good packet sniffer, allows you to dive right into the very middle of a network packet. It also allows you to visualize entire conversations and network streams.

you could monitor your network and find out the fishy traffic some how.

#things to know.
how to use wire shark. and understand the in and out of network trafic