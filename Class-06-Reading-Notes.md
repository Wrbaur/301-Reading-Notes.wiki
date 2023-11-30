# Readings: Network Address Translation

# Reading & Resource [Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)

# Why is this important?
- NAT helps with translating IPs to words and helps with IP conservation. it can also cause network hiccups 

# What is the main purpose for implementing NAT on a network?
- It helps conserve public IPs by allowing private networks to reuse these IPs on their own networks. 

# At what layer of the OSI model does NAT happen?
- Layer 3

# What happens to packets when NAT runs out of addresses in the pool of available IPs?
- The packets will be dropped and you'll get the ICMP host unreachable error

# What disadvantage does using NAT pose for routers?
- It can cause routing delays and performance issues, it may also affect certain applications as well. 

Videos
[Network Address Translation (NAT)](https://www.professormesser.com/network-plus/n10-007/network-address-translation-3/)
[Common Network Types](https://www.professormesser.com/network-plus/n10-007/common-network-types/)
[IPv4 and IPv6 Addressing](https://www.professormesser.com/network-plus/n10-007/ipv4-and-ipv6-addressing/)