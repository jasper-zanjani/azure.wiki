AZ-103 | AZ-104 | Topics
:--- | :--- | :---
[<code>4.4</code>](AZ-103#44-create-and-configure-a-nsg "Create and configure a NSG") | [<code>4.3</code>](AZ-104#43-secure-access-to-virtual-networks "Secure access to virtual networks") | [NSG](NSG)

- [Create NSG](#create-nsg)
  - [PowerShell](#powershell)
  - [Azure CLI](#azure-cli)
- [View effective security rules](#view-effective-security-rules)
  - [PowerShell](#powershell-1)
  - [Azure CLI](#azure-cli-1)

# Create NSG
## PowerShell
```powershell
$nsgRules = @()
$nsgRules += New-AzNetworkSecurityRuleConfig -Name "AllowingWinRMHTTP" -Description "To Enable PowerShell Remote Access" -Access Allow -Protocol Tcp -Direction Inbound -Priority 103 -SourceAddressPrefix Internet -SourcePortRange * -DestinationAddressPrefix * -DestinationPortRange 5985
$nsgRules += New-AzNetworkSecurityRuleConfig -Name "AllowingWinRMHTTPS" -Description "To Enable PowerShell Remote Access" -Access Allow -Protocol Tcp -Direction Inbound -Priority 104 -SourceAddressPrefix Internet -SourcePortRange * -DestinationAddressPrefix * -DestinationPortRange 5986
$nsg = New-AzNetworkSecurityGroup -Name "wscore-nsg" -ResourceGroupName "RG" -Location "East US" -SecurityRules $nsgRules
```
## Azure CLI
# View effective security rules
## PowerShell
```powershell
Get-AzEffectiveNetworkSecurityGroup -NetworkInterfaceName examref-vm1638 -ResourceGroupName ExamRefRG
```
## Azure CLI
```bash
az network nic list-effective-nsg --name examref-vm1638 --resource-group ExamRefRG
```