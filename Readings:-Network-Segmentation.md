[CIDR Block Notation Explained in 2 Minutes](https://medium.com/@acropoiesis/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15)

1. What is CIDR notation? a CIDR block?
- CIDR notation is a way of representing a CIDR block, which is simply a range of IP addresses. When you create a network, the aim is to make sure there are enough available IP addresses for your use case, without making the CIDR block too large and wasteful.

2.How many octets are found in an IPv4 address?
4 octets

3. Setting binary aside and using the decimal system, what is the range of numbers found in an octet?
Say we have the CIDR block 10.0.0.0/16. What this effectively means is that half of the available bits for the mask are being used (32 x .5 = 16). Since masking is left-aligned, this gives us the range 10.0.0.0–10.0.255.255. As you can see, the first two octets (adding up to 16 bits) are masked and therefore do not change. So this particular CIDR block gives us a range of 65,536 (or 2¹⁶) IP addresses.

4. What does the final digit after the “/” represent in an IPv4 address?


5. How many IP addresses are in the CIDR block 10.0.0.0/24?
The final digit after the “/” represents how many bits make up the mask.

[What Is Network Segmentation and Why It Matters?](https://www.comptia.org/blog/security-awareness-training-network-segmentation)

1. In your own words, describe network segmentation.
network segmentation is divided up by devices, such as firewalls, switches and routers. sao it pretty much is dividing the network up

2. Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not? I think its important cause you could have less fail point. like if one rooter goes down that segment is only down not the whole network


3. What is a screened subnet?
network security design that involves the use of two firewalls to protect an internal network from external threats.

4.Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?
physical security