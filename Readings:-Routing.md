[VirtualBox Network Settings Guide](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)

1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
VBoxManage modifyvm command.

2. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
NAT

3. What are the three options of promiscuous mode and what does each do?
-Deny: In this mode, the guest virtual machine is unable to receive frames that are not addressed specifically to it.
-Allow VMs: This mode allows the guest virtual machines to receive frames addressed to other VMs running on the same host.
-Allow All: This mode allows the guest virtual machines to receive all frames, regardless of the intended recipient.

4. What is Port Forwarding?
thsi redirects traffic from on port on the host pc to the guest machine.