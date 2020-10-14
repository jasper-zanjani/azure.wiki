- [Notes](#notes)
  - [Subnets](#subnets)
- [Tasks](#tasks)
  - [Subnet](#subnet)
      - [PowerShell](#powershell)
      - [Azure CLI](#azure-cli)
  - [Peering](#peering)
    - [Create](#create)
      - [PowerShell](#powershell-1)
      - [Azure CLI](#azure-cli-1)
    - [Check](#check)
      - [PowerShell](#powershell-2)
      - [Azure CLI](#azure-cli-2)
  - [Configure user-defined routes](#configure-user-defined-routes)
      - [PowerShell](#powershell-3)
      - [Azure CLI](#azure-cli-3)

- AZ-103 [<code>4.1</code>](AZ-104#41-implement-and-manage-virtual-networking "Implement and manage virtual networking")
- AZ-104 [<code>4.1</code>](AZ-103#41-implement-and-manage-virtual-networking "Implement and manage virtual networking")

# Notes
**Virtual Networks** (VNets) created through Portal require at least one subnet.

## Subnets
Azure uses **Classless Inter-Domain Routing (CIDR)** notation when describing subnets. Subnet names are immutable and must be unique within each VNet, and their IP ranges must be described using CIDR notation. They can only be deleted if empty. 

Azure will reserve **5** IP addresses from each subnet IP range. First and last IP addresses in each subnet are reserved for network identification and broadcast. An additional three addresses at the start (bottom) of the range are reserved. This means the smallest possible subnet is `/29`, providing 3 addresses for use. For example, the first available IP address in range `192.168.1.0/24` is `192.168.1.4`.

**VNet peering** allows VMs in two separate virtual networks to communicate directly using their private IP addresses.
- No gateways are required for peering, although each peering is one-way.
- Peering between VNets in different regions is called **Global VNet peering**
- Cross-tenant peering is possible via Azure CLI, PowerShell, or ARM templates, but **not** the Portal <sup>AZ-103: 306</sup>
- There is a maximum of 100 peering connections per VNet
- Peerings **cannot** be [moved](Resources#move) to another resource group or subscription, so they must be disabled before moving peered VNets.

# Tasks
## Subnet

```powershell
# Create a subnet first, to pass to the VNet upon creation
$subnet = New-AzVirtualNetworkSubnetConfig -Name "subnet1" -AddressPrefix "10.0.0.0/24"
$vnet = New-AzVirtualNetwork -Name "vnet" -ResourceGroupName "RG" -Location "East US" -AddressPrefix "10.0.0.0/16" -Subnet $subnet
```

## Peering
### Create

```powershell
$vnet1 = Get-AzVirtualNetwork -ResourceGroupName ExamRefRG -Name VNet1
$vnet2 = Get-AzVirtualNetwork -ResourceGroupName ExamRefRG -Name VNet2

Add-AzVirtualNetworkPeering -Name 'VNet2-to-VNet1' -VirtualNetwork $vnet2 -RemoteVirtualNetworkId $vnet1.Id
Add-AzVirtualNetworkPeering -Name 'VNet1-to-VNet2' -VirtualNetwork $vnet1 -RemoteVirtualNetworkId $vnet2.Id
```


Peer VNet1 to VNet2
```sh
az network vnet peering create --name VNet1-to-VNet2 --resource-group ExamRefRG --vnet-name VNet1 --allow-vnet-access --remote-vnet VNet2
az network vnet peering create --name VNet2-to-VNet1 --resource-group ExamRefRG --vnet-name VNet2 --allow-vnet-access --remote-vnet VNet1
```
### Check

```powershell
Get-AzVirtualNetworkPeering -ResourceGroupName ExamRefRG -VirtualNetworkName VNet1 |
Format-Table VirtualNetworkName, PeeringState
```

```sh
az network vnet peering list --resource-group ExamRefRG --vnet-name VNet1 -o table
az network vnet peering list --resource-group ExamRefRG --vnet-name VNet2 -o table
```
## Configure user-defined routes
First, create the route table resource, then add routes 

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

Create route table
```sh
az network route-table create --name rt --resource-group rg 
```
Add route to route table
```sh
az network route-table route create --name Route1 --route-table-name rt --resource-group rg --address-prefix 10.3.0.0/16 --next-hop-type VirtualAppliance --next-hop-ip-address 10.2.20.4
```
Associate route table with subnet
```sh
az network vnet subnet update --name defualt --vnet-name Vnet1 --resource-group rg --route-table rt
```
Get effective routes for NIC
```sh
az network nic show-effective-route-table --name VM1-NIC --resource-group rg
```
