- [Create subnet](#create-subnet)
  - [PowerShell](#powershell)
  - [Azure CLI](#azure-cli)
- [Peering](#peering)
  - [PowerShell](#powershell-1)
  - [Azure CLI](#azure-cli-1)
- [Configure user-defined routes](#configure-user-defined-routes)
  - [PowerShell](#powershell-2)

# Create subnet
## PowerShell
```powershell
# Create a subnet first, to pass to the VNet upon creation
$subnet = New-AzVirtualNetworkSubnetConfig -Name "subnet1" -AddressPrefix "10.0.0.0/24"
$vnet = New-AzVirtualNetwork -Name "vnet" -ResourceGroupName "RG" -Location "East US" -AddressPrefix "10.0.0.0/16" -Subnet $subnet
```
## Azure CLI
# Peering
## PowerShell
```powershell
$vnet1 = Get-AzVirtualNetwork -ResourceGroupName ExamRefRG -Name VNet1
$vnet2 = Get-AzVirtualNetwork -ResourceGroupName ExamRefRG -Name VNet2
```
Peer Vnet1 to VNet2 (and vice versa)
```powershell
Add-AzVirtualNetworkPeering -Name 'VNet2-to-VNet1' -VirtualNetwork $vnet2 -RemoteVirtualNetworkId $vnet1.Id
Add-AzVirtualNetworkPeering -Name 'VNet1-to-VNet2' -VirtualNetwork $vnet1 -RemoteVirtualNetworkId $vnet2.Id
```
Check the peering status
```powershell
Get-AzVirtualNetworkPeering -ResourceGroupName ExamRefRG -VirtualNetworkName VNet1 |
Format-Table VirtualNetworkName, PeeringState
```
## Azure CLI
Peer VNet1 to VNet2
```bash
az network vnet peering create --name VNet1-to-VNet2 --resource-group ExamRefRG --vnet-name VNet1 --allow-vnet-access --remote-vnet VNet2
```
Peer VNet2 to VNet1
```bash
az network vnet peering create --name VNet2-to-VNet1 --resource-group ExamRefRG --vnet-name VNet2 --allow-vnet-access --remote-vnet VNet1
```
Check the peering status
```bash
az network vnet peering list --resource-group ExamRefRG --vnet-name VNet1 -o table
az network vnet peering list --resource-group ExamRefRG --vnet-name VNet2 -o table
```

# Configure user-defined routes
First, create the route table resource, then add routes 
## PowerShell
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