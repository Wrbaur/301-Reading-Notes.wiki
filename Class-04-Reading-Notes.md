# Readings: Routing

# Reading & Resource [VirtualBox Network Settings Guide](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)
# Why is this important?
- Learning how to trouble shoot a network and how to set up a network is vital for understanding how computers talk to each other. 

# Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
- Not Attached

# Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
- Bridged adapter

# What are the three options of promiscuous mode and what does each do?
1. Deny - Any traffic that is not intended to the virtual network adapter of the VM is hidden from the VM. This option is set by default.
2. Allow VMs - All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs.
3. Allow all - There are no restrictions in this mode. A VM network adapter can see all incoming and outgoing traffic.

[source](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)

# What is Port Forwarding?
- When traffic is intercepted on it say to the correct place but also redirect it to different IPs and ports. 

Videos
[Network Topologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/)
[Routing Technologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/)
[Dynamic Routing](https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/)
[Network Switching Overview](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-switching-overview-n10-008/)