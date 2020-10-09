AZ-103  | AZ-104  | :hammer_and_wrench: Tasks
:---    | :---    | :---
[<code>4.1</code>](AZ-104#41-implement-and-manage-virtual-networking "Implement and manage virtual networking") | [<code>4.1</code>](AZ-103#41-implement-and-manage-virtual-networking "Implement and manage virtual networking") | 

**Virtual Networks** (VNets) created through Portal require at least one subnet.

## Subnets
Azure uses **Classless Inter-Domain Routing (CIDR)** notation when describing subnets. Subnet names are immutable and must be unique within each VNet, and their IP ranges must be described using CIDR notation. They can only be deleted if empty. 

Azure will reserve **5** IP addresses from each subnet IP range. First and last IP addresses in each subnet are reserved for network identification and broadcast. An additional three addresses at the start (bottom) of the range are reserved. This means the smallest possible subnet is `/29`, providing 3 addresses for use. For example, the first available IP address in range `192.168.1.0/24` is `192.168.1.4`.

