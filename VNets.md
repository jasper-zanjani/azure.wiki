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

## 4: Configure and manage virtual networks
### 4.1
Azure uses **Classless Inter-Domain Routing (CIDR)** notation when describing subnets.
### 4.1d: Configure network routes
#### 4.1d.01:
Configure user-defined routes (Portal)
First, create the route table resource, then add routes 
#### 4.1d.02:
Configure user-defined routes (PowerShell)
Create the route table resource
```powershell
$rt = New-AzRouteTable -Name RouteTable1 -ResourceGroupName ExamRefRG
```
Add a route to route table
```powershell
Add-AzRouteConfig -RouteTable $rt -Name Route1 -AddressPrefix 10.3.0.0/16 -NextHopType VirtualAppliance -NextHopIpAddress 10.2.20.4
Set-AzRouteTable -RouteTable $rt
```
Find the VNet and subnet
```powershell
$vnet = Get-AzVirtualNetwork -Name VNet1 -ResourceGroupNAme ExamRefRG 
$subnet = $vnet.Subnets | where {$_.Name -eq "Default"}
```
Update the subnet to specify the route table
```powershell
Set-AzVirtualNetworkSubnetConfig -VirtualNetwork $vnet -Name Default -AddressPrefix $subnet.AddressPrefix -RouteTable $rt
```
Commit the VNet back to Azure
```powershell
Set-AzVirtualNetwork -VirtualNetwork $vnet
```
Get effective routes for a NIC
```powershell
Get-AzEffectiveRouteTable -NetworkInterfaceName VNet1-VM -ResourceGroupName ExamRefRG
```
#### 4.1d.03:
Configure user-defined routes (Azure CLI)
```bash
# Create route table
az network route-table create --name RouteTable1 --resource-group ExamRefRG 
```
```bash
# Add route to route table
az network route-table route create --name Route1 --route-table-name RouteTable1 --resource-group ExamRefRG --address-prefix 10.3.0.0/16 --next-hop-type VirtualAppliance --next-hop-ip-address 10.2.20.4
```
```bash
# Associate route table with subnet
az network vnet subnet update --name defualt --vnet-name Vnet1 --resource-group ExamRefRG --route-table RouteTable1
```
```bash
# Get effective routes for NIC
az network nic show-effective-route-table --name VM1-NIC --resource-group ExamRefRG
```
### 4.2
### 4.2a
#### 4.2a.01:
Creating a VNet peering (Portal)
#### 4.2a.02:
Creating a VNet peering (PowerShell)
```powershell
$vnet1 = Get-AzVirtualNetwork -ResourceGroupName ExamRefRG -Name VNet1
$vnet2 = Get-AzVirtualNetwork -ResourceGroupName ExamRefRG -Name VNet2
```
```powershell
# Peer Vnet1 to VNet2 (and vice versa)
Add-AzVirtualNetworkPeering -Name 'VNet2-to-VNet1' -VirtualNetwork $vnet2 -RemoteVirtualNetworkId $vnet1.Id
Add-AzVirtualNetworkPeering -Name 'VNet1-to-VNet2' -VirtualNetwork $vnet1 -RemoteVirtualNetworkId $vnet2.Id
```
```powershell
# Check the peering status
Get-AzVirtualNetworkPeering -ResourceGroupName ExamRefRG -VirtualNetworkName VNet1 |
Format-Table VirtualNetworkName, PeeringState
```
#### 4.2a.03:
Creating a VNet peering (Azure CLI)
```bash
# Peer VNet1 to VNet2
az network vnet peering create --name VNet1-to-VNet2 --resource-group ExamRefRG --vnet-name VNet1 --allow-vnet-access --remote-vnet VNet2
```
```bash
# Peer VNet2 to VNet1
az network vnet peering create --name VNet2-to-VNet1 --resource-group ExamRefRG --vnet-name VNet2 --allow-vnet-access --remote-vnet VNet1
```
```bash
# Check the peering status
az network vnet peering list --resource-group ExamRefRG --vnet-name VNet1 -o table
az network vnet peering list --resource-group ExamRefRG --vnet-name VNet2 -o table
```
### 4.2b
#### 4.2b.01:
Creating a VPN gateway and VNet-to-VNet connection (Portal)
#### 4.2b.02:
Creating a VPN gateway and VNet-to-VNet connection (PowerShell)
```powershell
# Create gateway subnets in VNet2 and VNet3
$vnet2 = Get-AzVirtualNetwork -Name VNet2 -ResourceGroupName ExamRefRG
$vnet2.Subnets += New-AzVirtualNetworkSubnetConfig -Name GatewaySubnet -AddressPrefix 10.2.1.0/27
$vnet2 = Set-AzVirtualNetwork -VirtualNetwork $vnet2
$vnet3 = Get-AzVirtualNetwork -Name VNet3 -ResourceGroupName ExamRefRG
$vnet3.Subnets += New-AzVirtualNetworkSubnetConfig -Name GatewaySubnet -AddressPrefix 10.3.1.0/27
$vnet3 = Set-AzVirtualNetwork -VirtualNetwork $vnet3
```
```powershell
# Create VPN gateway in VNet2
$gwpip2 = New-AzPublicIpAddress -Name VNet2-GW-IP -ResourceGroupName ExamRefRG -Location $vnet2.Location -AllocationMethod Dynamic
$gwsubnet2 = Get-AzVirtualNetworkSubnetConfig -Name 'GatewaySubnet' -VirtualNetwork $vnet2
$gwipconf2 = New-AzVirtualNetworkGatewayIpConfig -Name GwIPConf2 -Subnet $gwsubnet2 -PublicIpAddress $gwpip2
$vnet2gw = New-AzVirtualNetworkGateway -Name VNet2-GW -ResourceGroupNAme ExamRefR -Location $vnet2.Location -IpConfigurations $gwipconf2 -GatewayType Vpn -VpnType RouteBased -GatewaySku VpnGw1
```
```powershell
# Create VPN gateway in VNet3
$gwpip3 = New-AzPublicIpAddress -Name VNet3-GW-IP -ResourceGroupName ExamRefR -Location $vnet3.Location -AllocationMethod Dynamic
$gwsubnet3 = Get-AzVirtualNetworkSubnetConfig -Name 'GatewaySubnet' -VirtualNetwork $vnet3
$gwipconf3 = New-AzVirtualNetworkGatewayIpConfig -Name GwIPConf3 -Subnet $gwsubnet3 -PublicIpAddress $gwpip3
$vnet3gw = New-AzVirtualNetworkGateway -Name VNet3-GW -ResourceGroupNAme ExamRefRG -Location $vnet3.Location -IpConfigurations $gwipconf3 -GatewayType Vpn -VpnType RouteBased -GatewaySku VpnGw1
```
```powershell
# Create connections
New-AzVirtualNetworkGatewayConnection -Name VNet2-to-VNet3 -ResourceGroupName ExamRefRG -Location $vnet2.Location -VirtualNetworkGateway1 $vnet2gw -VirtualNetworkGateway2 $vnet3gw -ConnectionType VNet2VNet -SharedKey "secretkey123"
New-AzVirtualNetworkGatewayConnection -Name VNet3-to-VNet2 -ResourceGroupName ExamRefRG -Location $vnet3.Location -VirtualNetworkGateway1 $vnet3gw -VirtualNetworkGateway2 $vnet2gw -ConnectionType VNet2VNet -SharedKey "secretkey123"
```
#### 4.2b.03:
Creating a VPN gateway and VNet-to-VNet connection
```bash
# Create gateway subnets in VNet2 and VNet3
az network vnet subnet create --name GatewaySubnet --vnet-name VNet2 --resource-group ExamRefRG --address-prefixes 10.2.1.0/27
az network vnet subnet create --name GatewaySubnet --vnet-name VNet3 --resource-group ExamRefRG --address-prefixes 10.3.1.0/27
```
```bash
# Create public IP addresses for use by VPN gateways
az network public-ip create --name VNet2-GW-IP --resource-group ExamRefRG --location NorthEurope
az network public-ip create --name VNet3-GW-IP --resource-group ExamRefRG --location WestEurope
```
```bash
# Create VPN gateways in VNet2 and VNet 3
az network vnet-gateway create --name VNet2-GW --resource-group ExamRefRG --gateway-type vpn --sku VpnGw1 --vpn-type RouteBased --vnet VNet2 --public-ip-addresses VNet2-GW-IP --location NorthEurope
az network vnet-gateway create --name VNet3-GW --resource-group ExamRefRG --gateway-type vpn --sku VpnGw1 --vpn-type RouteBased --vnet VNet3 --public-ip-addresses VNet3-GW-IP --location WestEurope
```
```bash
# :Create connections between VPN gateways
az network vpn-connection create --name VNet2-to-VNet3 --resource-group ExamRefRG --vnet-gateway1 VNet2-GW --vnet-gateway2 VNet3-GW --shared-key secretkey123 --location NorthEurope
az network vpn-connection create --name VNet3-to-VNet2 --resource-group ExamRefRG --vnet-gateway1 VNet3-GW --vnet-gateway2 VNet2-GW --shared-key secretkey123 --location WestEurope
```
### 4.3
#### 4.3a.01:
Creating DNS zones and DNS records (Portal)
#### 4.3a.02:
Creating DNS zones and DNS records (PowerShell)
```powershell
# Create a DNS zone
New-AzDnsZone -Name examref.com -ResourceGroupName ExamRefRG
```
```powershell
# Create a record set containing a single record
New-AzDnsRecordSet -Name www -RecordType A -ZoneName examref.com -ResourceGroupName ExamRefRG -Ttl 3600 -DnsRecords (New-AzDnsRecordConfig -IPv4Address "1.2.3.4")
```
```powershell
# Create a record set at the zone apex containing multiple records
$records = @()
$records += New-AzDnsRecordConfig -IPv4Address "1.2.3.4"
$records += New-AzDnsRecordConfig -IPv4Address "5.6.7.8"
New-AzDnsRecordSet -Name "@" -RecordType A -ZoneName examref.com -ResourceGroupName ExamRefRG -Ttl 3600 -DnsRecords $records
```
```powershell
# Add a new record to and remove an existing record from an existing record set
$recordset = Get-AzDnsRecordSet -Name www -RecordType A -ZoneName examref.com -ResourceGroupName ExamRefRG
Add-AzdnsRecordConfig -RecordSet $recordset -IPv4Address "5.6.7.8"
Remove-AzDnsRecordConfig -RecordSet $recordset -IPv4Address "1.2.3.4"
Set-AzDnsRecordSet -RecordSet $recordset
```
```powershell
# View records
Get-AzDnsRecordSet -ZoneName examref.com -ResourceGroupName ExamRefRG
```
#### 4.3a.03:
Creating DNS zones and DNS records (Azure CLI)
```bash
# Create a DNS zone
az network dns zone create --name examref.com --resource-group ExamRefRG
```
```bash
# Create an empty record set of type A
az network dns record-set a create --name www --zone-name examref.com --resource-group ExamRefRG --ttl 3600
```
```bash
# Add A records to the above record set
az network dns record-set a add-record --record-set-name www --zone-name examref.com --resource-group ExamRefRG --ipv4-address 1.2.3.4
az network dns record-set a add-record --record-set-name www --zone-name examref.com --resource-group ExamRefRG --ipv4-address 5.6.7.8
```
```bash
# Remove an A record from the record set
az network dns record-set a remove-record --record-set-name www --zone-name examref.com --resource-group ExamRefRG --ipv4-address 1.2.3.4
```
```bash
# View records
az network dns record-set list --zone-name examref.com --resource-group ExamRefRG -o table 
```
#### 4.3b.01:
Configure custom DNS settings (Portal)
#### 4.3b.02:
Configure custom DNS settings (PowerShell)
```powershell
# Create a virtual network with custom DNS settings
New-AzVirtualNetwork -Name VNet1 -ResourceGroupName ExamRefRG -Location "North Europe" -AddressPrefix 10.1.0.0/16 -DNSServer 10.0.0.4,10.0.0.5 -Subnet (New-AzVirtualNetworkSubnetConfig -Name Default -AddressPrefix 10.1.0.0/24)
```
```powershell
# Modify the DNS server configuration of an existing VNET
$vnet = Get-AzVirtualNetwork -Name VNet1 -ResourceGroupName ExamRefRG
$vnet.DhcpOptions.DnsServers.Clear()
$vnet.DhcpOptions.DnsServers.Add("10.10.200.1")
$vnet.DhcpOptions.DnsServers.Add("10.10.200.2")
Set-AzVirtualNetwork -VirtualNetwork $vnet
```
```powershell
# Restart the VMs in the VNet to pick up the DNS change
$vm = Get-AzVM -Name VNet1-VM -ResourceGroupName ExamRefRG
Restart-AzVM -ID $vm.Id
```
```powershell
# Update the DNS settings on a NIC
$nic = Get-AzNetworkInterface -Name VM1-NIC -ResourceGroupName ExamRefRG
$nic.DnsSettings.DnsServers.Clear()
$nic.DnsSettings.DnsServers.Add("8.8.8.8")
$nic.DnsSettings.DnsServers.Add("8.8.4.4")
```
```powershell
# Commit the DNS change, causing the VM to restart
Set-AzNetworkInterface -NetworkInterface $nic
```
#### 4.3b.03:
Configure custom DNS settings (Azure CLI)
```bash
# Create a virtual network with custom DNS settings
az network vnet create --name VNet1 --resource-group ExamRefRG --address-prefixes 10.0.0.0/16 --dns-servers 8.8.8.8 8.8.4.4
```
```bash
# Set custom DNS servers on a VNet
az network vnet update --name VNet1 --resource-group ExamRefRG --dns-servers 10.0.0.254
```
```bash
# Remove custom DNS servers from a VNET
az network vnet update --name VNet1 --resource-group ExamRefRG --remove DHCPOptions.DNSServers
```
```bash
# Set custom DNS servers on a NIC
az network nic update --name VM1-NIC --resource-group ExamRefRG --dns-servers 8.8.8.8 8.8.4.4
```
#### 4.3c.01:
Create private DNS zones
### 4.4
### 4.4a
#### 4.4a.01
Create an NSG using the Azure Portal\
1. Create a resource
2. Networking
3. Network Security Group
4. 
### 4.4c
#### 4.4c.01:
Implement Service Map (Portal)
#### 4.4c.02:
Install Dependency Agent
#### 4.4c.03:
Register a resource provider (PowerShell)
```powershell
Register-AzResourceProvider -ProviderNamespace Microsoft.Insights
```
#### 4.4c.04:
Register a resource provider (Azure CLI)
```bash
az provider register --namespace Microsoft.Insights
```
### 4.4d
#### 4.4d.01:
View effective security rules (Portal)
#### 4.4d.02:
View effective security rules for a network interface (PowerShell)
```powershell
Get-AzEffectiveNetworkSecurityGroup -NetworkInterfaceName examref-vm1638 -ResourceGroupName ExamRefRG
```
#### 4.4d.03:
View effective security rules for a network interface (Azure CLI)
```bash
az network nic list-effective-nsg --name examref-vm1638 --resource-group ExamRefRG
```
### 4.5
#### 4.5a.01:
Create an Azure load balancer (Portal)
#### 4.5a.02:
Create an Azure load balancer (PowerShell)
```powershell
# Variables
$rgName = "ExamRefRG"
$location = "West Europe"
```
```powershell
# Create Public IP
$publicIP = New-AzPublicIpAddress -Name ExamRefLB-IP -ResourceGroupName $rgNAme -Location $location -AllocationMethod Static 
```
```powershell
# Create frontend IP configuration
$frontendIP = New-AzLoadBalancerFrontendIpConfig -Name ExamRefFrontEnd -PublicIpAddress $publicIP
```
```powershell
# Create backend pool
$beAddressPool = New-AzLoadBalancerBackendAddressPoolConfig -Name ExamRefBackEndPool
```
```powershell
# Create HTTP Probe
$healthProbe = New-AzLoadBalancerProbeConfig -Name -RequestPath '/' -Protocol http -Port 80
```
```powershell
# Create load balancer rule
$lbrule = New-AzLoadBalancerRuleConfig -Name -FrontendIpConfiguration $frontendIP -BackendAddressPool $beAddressPool -Probe $healthProbe -Protocol Tcp -FrontendPort 80 -BackendPort 80
```
```powershell
# Create load balancer
$lb = New-AzLoadBalancer -ResourceGroupName -Name -Location -FrontendIpConfiguration $frontendIP -LoadBalancingRule $lbrule -BackendAddressPool $beAddressPool -Probe $healthProbe
```
#### 4.5a.03:
Create an Azure load balancer (Azure CLI)
```bash
#Create Public IP
az network public-ip create --name ExamRefLB-IP --resource-group ExamRefRG --location --allocation-method Static
```
```bash
# Create load balancer
az network lb create --name ExamRefLB --resource-group ExamRefRG --location --backend-pool-name ExamRefBackEndPool --frontend-ip-name ExamRefFrontEnd --public-ip-address ExamRefLB-IP
```
```bash
# Create HTTP Probe
az network lb probe create --resource-group ExamRefRG --name HealthProbe --lb-name ExamRefLB --protocol http --port 80 --path / --interval 5 --threshold 
```
```bash
# Create load balancer rule
az network lb rule create --name ExamRefRule --lb-name ExamRefLB --resource-group ExamRefRG --protocol Tcp --frontend-port 80 --backend-port 80 --frontend-ip-name ExamRefFrontEnd --backend-pool-name ExamRefBackEndPool --probe-name HealthProbe
```
#### 4.5a.04:
Add VMs to the backend pool of a load balancer (PowerShell)
The process in PowerShell is actually to add a reference to the backend pool to the NIC of each VM.
```powershell
# Variables
$rgName = "ExamRefRG"
```
```powershell
# Get the NIC based on VM ID
$vml = Get-AzVM -Name VM1 -ResourceGroupName $rgName
$vmlnic = Get-AzNetworkInterface -ResourceGroupName $rgName | where {$_.VirtualMachine.Id -eq $vml.Id}
```
```powershell
# Get the load balancer and backend pool
$lb = Get-AzLoadBalancer -Name ExamRefLB -ResourceGroupName $rgName
$beAddressPool = Get-AzLoadBalancerBackendAddressPoolConfig -Name ExamRefBackEndPool -LoadBalancer $lb
```
```powershell
# All IP configuration settings of the NIC have to be reapplied, there is no support for incremental changes
$ipconfig = Get-AzNetworkInterfaceIpConfig -Name ipconfig1 -NetworkInterface vm1nic
Set-AzNetworkInterfaceIpConfig -Name ipconfig1 -NetworkInterface $vm1nic -SubnetId $ipconfig.Subnet.Id -LoadBalancerBackendAddressPoolId $beAddressPool.Id
```
```powershell
# Commit the change
Set-AzNetworkInterface -NetworkInterface $vm1nic
```
#### 4.5a.05:
Add VMs to the backend pool of a load balancer (Azure CLI)
Azure CLI supports incremental update of the NIC, which makes this command simpler than its PowerShell equivalent.
```bash
az network nic ip-config address-pool add --resource-group ExamRefRG --address-pool ExamRefBackEndPool --lb-name ExamRefLB --nic-name vm1-nic --ip-config-name ipconfig1
```
#### 4.5b.01:
Enable basic-tier load-balancer logs
### 4.6
### 4.6a: Monitor on-premises connectivity
3 services provided by NPM:
  - Performance Monitor
  - Service Connectivity Monitor
  - ExpressRoute
#### 4.6a.01:
Install Network Performance Monitor (Portal)
#### 4.6a.02:
Install Network Performance Monitor on a VM (Portal)
#### 4.6a.03:
Connect on-premises server to Log Analytics
#### 4.6a.04:
Configure Performance Monitor
#### 4.6a.05:
Configure Service Connectivity Monitor
#### 4.6a.06:
Configure ExpressRoute Monitor
### 4.6c: Use Network Watcher
Network Watcher monitoring and diagnostic tools:
  - IP Flow Verify
  - Next Hop
  - Packet Capture
  - Network Topology
#### 4.6c.01:
Install Network Watcher VM extension (PowerShell)
```powershell
Set-AzVMExtension -ResourceGroupName ExamRefRG -Location "West Europe" -VMName VM1 -Name networkWatcherAgent -Publisher Microsoft.Azure.NetworkWatcher -Type NetworkWatcherAgentWindows -TypeHandlerVersion 1.4
```
#### 4.6c.02:
Install Network Watcher VM extension (Azure CLI)
```bash
az vm extension set --vm-name VM1 --resource-group ExamRefRG --publisher Microsoft.Azure.NetworkWatcher --version 1.4 --name NetworkWatcherAgentWindows --extension-instance-name NetworkWatcherAgent
```
#### 4.6c.03:
Use IP Flow Verify (Portal)
#### 4.6c.04:
Use IP Flow Verify (PowerShell)
```powershell
Test-AzNetworkWatcherIPFlow
```
#### 4.6c.05:
Use IP Flow Verify (Azure CLI)
```bash
az network watcher test-ip-flow
```
#### 4.6c.06:
Use Next Hop (Portal)
#### 4.6c.07:
Use Next Hop (PowerShell)
```powershell
Get-AzNetworkWatcherNextHop
```
#### 4.6c.08:
Use Next Hop (Azure CLI)
```bash
az network watcher show-next-hop
```
#### 4.6c.09:
Use Packet Capture (Portal)
#### 4.6c.10:
Use Packet Capture (PowerShell)
```powershell
# Get the Network Watcher resource
$nw = Get-AzResource | Where ResourceType -eq "Microsoft.Network/networkWatchers" -and Location -eq "WestEurope"
$networkWatcher = Get-AzNetworkWatcher -Name $nw.Name -ResourceGroupName $nw.ResourceGroupName
```
```powershell
# Get the storage account to store the capture in
$storageAccount = Get-AzStorageAccount -Name examref-storage -ResourceGroupName ExamRefRG
```
```powershell
# Set up filters
$filter1 = New-AzPacketCaptureFilterConfig -Protocol TCP -RemoteIPAddress "1.1.1.1-255.255.255.255" -LocalIPAddress "10.0.0.3" -LocalPort "1-65535" -RemotePort "20;80;443"
$filter2 = New-AzPacketCaptureFilterConfig -Protocol UDP
```
```powershell
# Get the VM
$vm = Get-AzVM ` -Name VM1 -ResourceGroupName ExamRefRG
```
```powershell
# Start the packet capture
New-AzNetworkWatcherPacketCapture -NetworkWatcher $networkWatcher -TargetVirtualMachineId $vm.Id -PacketCaptureName "PacketCaptureTest" -StorageAccountId $storageAccount.id -TimeLimitInSeconds 60 -Filter $filter1, $filter2
```
```powershell
# Check packet capture status
Get-AzNetworkWatcherPacketCapture -NetworkWatcher $networkWatcher -PacketCaptureName "PacketCaptureTest"
```
```powershell
# Stop packet capture
Stop-AzNetworkWatcherPacketCapture -NetworkWatcher $networkWatcher -PacketCaptureName "PacketCaptureTest"
```
#### 4.6c.11:
Use Packet Capture (Azure CLI)
```bash
# Start packet capture
az network watcher packet-capture create --name PacketCaptureTest2 --resource-group ExamRefRG --vm VM1 --time-limit 300 --storage-account examref-storage `
  --filters '[ { 
    "protocol": "TCP", 
    "remoteIPAddress": "1.1.1.1-255.255.255.255",
    "localIPAddress":"10.0.0.3", 
    "remotePort":"20" } ]'
```
```bash
# Get packet capture status
az network watcher packet-capture show-status --name PacketCaptureTest --location WestEurope
```
```bash
# Stop packet capture
az network watcher packet-capture stop --name PacketCaptureTest --location WestEurope
```
#### 4.6c.12:
Use Network Topology (Portal)
#### 4.6c.13:
Use Network Topology (PowerShell)
```powershell
Get-AzNetworkWatcherTopology
```
#### 4.6c.14:
Use Network Topology (Azure CLI)
```bash
az network watcher show-topology
```
#### 4.6d.01:
Use VPN Troubleshoot (Portal)
#### 4.6d.02:
Use VPN Troubleshoot (PowerShell)
```powershell
# Get the Network Watcher resource
$nw = Get-AzResource | Where ResourceType -eq Microsoft.Network/networkWatchers -and Location -eq WestEurope
$networkWatcher = Get-AzNetworkWatcher -Name $nw.Name -ResourceGroupName $nw.ResourceGroupName
```
- [Task-SA](Task-SA)
```powershell
# Get the connection to troubleshoot
$connection = Get-AzVirtualNetworkGatewayConnection -Name Vnet1-to-Vnet2 -ResourceGroupName ExamRefRG
```
```powershell
# Start VPN Troubleshoot
Start-AzNetworkWatcherResourceTroubleshooting -NetworkWatcher $networkWatcher -TargetResourceId $connection.Id -StorageId $sa.Id -StoragePath "$($sa.PrimaryEndpoints.Blob)$($sc.name)"
```
#### 4.6d.03:
Use VPN Troubleshoot (Azure CLI)
```bash
# Crate a storage account and container for logs
az storage account create --name examrefstorage --location westeurope --resource-group ExamRefRG --sku Standard_LRS
az storage account keys list --resource-group ExamRefRG --account-name examrefstorage
az storage container create --account-name examrefstorage --account-key {storageAccountKey} --name logs
```
```bash
# Start VPN Troubleshoot
az network watcher troubleshooting start --resource-group ExamRefRG --resource Vnet1-to-Vnet2 --resource-type vpnConnection --storage-account examrefstorage --storage-path https://examrefstorage.blob.core.windows.net/logs --output json
```
#### 4.6e.01:
Use Connection Troubleshoot (Portal)
#### 4.6e.02:
Use Connection Troubleshoot (PowerShell)
#### 4.6e.03:
Use Connection Troubleshoot (Azure CLI)
#### 4.6e.04:
Use Connection Monitor (Portal)
### 4.7
#### 4.7a.01
Create a VPN Gateway (Portal)
#### 4.7a.02
Create a VPN Gateway (PowerShell)
```powershell
$rg = ExamRefRG
```
Create gateway subnet in VNet1
Gateway subnets are normal subnets with the name "GatewaySubnet"
```powershell
$vnet1 = Get-AzVirtualNetwork -Name VNet1 -ResourceGroupName $rg
$vnet1.Subnets += New-AzVirtualNetworkSubnetConfig -Name GatewaySubnet -AddressPrefix 10.1.1.0/27
$vnet1 = Set-AzVirtualNetwork -VirtualNetwork $vnet1
```
Create VPN gateway in VNet1
```powershell
$gwpip = New-AzPublicIpAddress -Name VNet1-GW-IP -ResourceGroupName $rg -Location 'North Europe' -AllocationMethod Dynamic
$gwsubnet = Get-AzVirtualNetworkSubnetConfig -Name 'GatewaySubnet' -VirtualNetwork $vnet1
$gwipconf = New-AzVirtualNetworkGatewayIpConfig -Name GwIPConf -Subnet $gwsubnet -PublicIpAddress $gwpip
$vnet1gw = New-AzVirtualNetworkGateway -Name VNet1-GW -ResourceGroupName $rg -Location 'North Europe' -IpConfigurations $gwipconf -GatewayType Vpn -VpnType RouteBased -GatewaySku VpnGw1
```
#### 4.7a.03
Create a VPN Gateway (Azure CLI)
```bash
# Create gateway subnets in VNet2 and VNet3
az network vnet subnet create --name GatewaySubnet --vnet-name VNet1 --resource-group ExamRefRG --address-prefixes 10.1.1.0/27
```
```bash
# Create public IP addresses for use by VPN gateway
az network public-ip create --name VNet1-GW-IP --resource-group ExamRefRG --location NorthEurope
```
```bash
# Create VPN gateway in VNet1
az network vnet-gateway create --name VNet1-GW --resource-group ExamRefRG --gateway-type vpn --sku VpnGw1 --vpn-type RouteBased --vnet VNet1 --public-ip-addresses VNet1-GW-IP --location NorthEurope
```
