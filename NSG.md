AZ-103 | AZ-104 | :hammer_and_wrench: Tasks
:--- | :--- | :---
[<code>4.4</code>](AZ-103#44-create-and-configure-a-nsg "Create and configure a NSG") | [<code>4.3</code>](AZ-104#43-secure-access-to-virtual-networks "Secure access to virtual networks") | [NSG](Task-NSG)

# Network security groups

NSGs are assocated with **network interfaces** and contain an arbitrary number of **security rules**.

**Service tags** represent a group of IP address prefixes managed by Microsoft available for use in NSG rules:
- **`VirtualNetwork`**: all CIDR ranges defined for the virtual network, all connected on-premises address spaces, peered VNets or VNets connected to a VNET gateway
- **`AzureLoadBalancer`**: Virtual IP address of the host where Azure's health probes originate
- **`Internet`**: IP address space that is outside the virtual network
- **`AzureCloud*`**: IP address space for Azure, including all datacenter public IP addresses
- **`AzureTrafficManager*`**: IP address space for the Azure Traffic Manager probe IP addresses
- **`Storage`**:

Each rule has the following properties:
- **Name**
- **Priority**: number between 100 and 4096, lower numbers indicate a higher priority
- **Source or destination**: IP address, CIDR block, service tag, or application security group
- **Protocol**: `TCP`, `UDP`, `ICMP`, or `Any`
- **Direction**: Inbound or outbound
- **Port range**; 
- **Action**: allow or deny