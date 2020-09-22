**Virtual Networks** (VNets) created through Portal require at least one subnet.

## Network security groups
NSGs are assicated with **network interfaces** and contain an arbitrary numberof **security rules**.

**Service tags** represent a group of IP address prefixes managed by Microsoft available for use in NSG rules:
- **`VirtualNetwork`**: all CIDR ranges defined for the virtual network, all connected on-premises address spaces, peered VNets or VNets connected to a VNET gateway
- **`AzureLoadBalancer`**: Virtual IP address of the host where Azure's health probes originate
- **`Internet`**: IP address space that is outside the virtual network
- **`AzureCloud*`**: IP address space for Azure, including all datacenter public IP addresses
- **`AzureTrafficManager*`**: IP address space for the Azure Traffic Manager probe IP addresses
- **`Storage*`**:

Each rule has the following properties:
- **Name**
- **Priority**: number between 100 and 4096, lower numbers indicate a higher priority
- **Source or destination**: IP address, CIDR block, service tag, or application security group
- **Protocol**: `TCP`, `UDP`, `ICMP`, or `Any`
- **Direction**: Inbound or outbound
- **Port range**; 
- **Action**: allow or deny

## Site to site VPN connections
Over IPSec
## Subnets
Subnet names are immutable and must be unique within each VNet, and their IP ranges must be described using CIDR notation. They can only be deleted if empty.\
Azure will reserve **5** IP addresses from each subnet IP range.
  - First and last IP addresses in each subnet are reserved for network identification and broadcast
  - An additional three addresses at the start (bottom) of the range are reserved. (This means the smallest possible subnet is `/29`, providing 3 addresses for use)
  - e.g. the first available IP address in range `192.168.1.0/24` is `192.168.1.4`
