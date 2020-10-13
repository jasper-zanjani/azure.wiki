- [Notes](#notes)
- [Tasks](#tasks)
  - [Create NSG](#create-nsg)
      - [PowerShell](#powershell)
      - [Azure CLI](#azure-cli)
  - [View rules](#view-rules)
      - [PowerShell](#powershell-1)
      - [Azure CLI](#azure-cli-1)

AZ-103 | AZ-104 | :hammer_and_wrench: Tasks
:--- | :--- | :---
[<code>4.4</code>](AZ-103#44-create-and-configure-a-nsg "Create and configure a NSG") | [<code>4.3</code>](AZ-104#43-secure-access-to-virtual-networks "Secure access to virtual networks") | [NSG](Task-NSG)

# Notes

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

# Tasks
## Create NSG
#### PowerShell
```powershell
$nsgRules = @()
$nsgRules += New-AzNetworkSecurityRuleConfig -Name "AllowingWinRMHTTP" -Description "To Enable PowerShell Remote Access" -Access Allow -Protocol Tcp -Direction Inbound -Priority 103 -SourceAddressPrefix Internet -SourcePortRange * -DestinationAddressPrefix * -DestinationPortRange 5985
$nsgRules += New-AzNetworkSecurityRuleConfig -Name "AllowingWinRMHTTPS" -Description "To Enable PowerShell Remote Access" -Access Allow -Protocol Tcp -Direction Inbound -Priority 104 -SourceAddressPrefix Internet -SourcePortRange * -DestinationAddressPrefix * -DestinationPortRange 5986
$nsg = New-AzNetworkSecurityGroup -Name "wscore-nsg" -ResourceGroupName "RG" -Location "East US" -SecurityRules $nsgRules
```
#### Azure CLI
## View rules
#### PowerShell
```powershell
Get-AzEffectiveNetworkSecurityGroup -NetworkInterfaceName examref-vm1638 -ResourceGroupName ExamRefRG
```
#### Azure CLI
```bash
az network nic list-effective-nsg --name examref-vm1638 --resource-group ExamRefRG
```