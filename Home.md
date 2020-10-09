# Microsoft Azure
# Create an Azure VM
Modify NSG policies
## Portal
From **Azure Portal**: Virtual machines > VM to be modified > (Settings) Networking > Network interface > Add inbound port rule button \
## PowerShell
Open inbound ports are most easily defined at the time of VM creation, but this option is not available when using a PSVirtualMachine object created with `New-AzVMConfig`.
```powershell
New-AzVM -VM $vm -Location "East US" -ResourceGroupName "RG" -OpenPorts 5985,5986
```
In PowerShell, an **inbound security rule** can be created:
```powershell
Get-AzNetworkSecurityGroup -Name NSG -ResourceGroupName 4SysOps | 
Add-AzNetworkSecurityRuleConfig -Name AllowingWinRMHTTP -Description "To Enable PowerShell Remote Access" -Access Allow -Protocol Tcp -Direction Inbound -Priority 103 -SourceAddressPrefix Internet -SourcePortRange * -DestinationAddressPrefix * -DestinationPortRange 5985 | 
Set-AzNetworkSecurityGroup
```
Associate a Network Security Group to a Network Interface
```powershell
$nic = Get-AzNetworkInterface -ResourceGroupName "RG" -Name "wscore-nic"
$nsg = Get-AzNetworkSecurityGroup -ResourceGroupName "RG" -Name "wscore-nsg"
$nic.NetworkSecurityGroup = $nsg
Set-AzNetworkInterface -NetworkInterface $nic
```

# Connect to VM from a Windows machine
The local Windows workstation must have [WinRM](Task-WinRM) up and running:

#### Invoking a command on a VM
`Invoke-AzVMRunCommand` requires only a single option: `-CommandId`. You can pass along a script containing predefined commands using the named parameter `-ScriptPath`, but the value for `-CommandId` must be `RunPowerShellScript`. Unlike `Invoke-Command`, there is no way to define commands inline.
```powershell
Invoke-AzVMRunCommand -ResourceGroupName RG -VMName VM -CommandId 'RunPowerShellScript' -ScriptPath C:\injectedscript.ps1
```
#### Ensure App Services, backup vault, and event hub have access to a storage account
```powershell
Get-AzVirtualNetwork -ResourceGroupName RG01 -Name VNET01 |
Set-AzVirtualNetworkSubnetConfig -NAme VSUBNET01 -AddressPrefix 10.0.0.0/24 -ServiceEndpoint Microsoft.Storage |
Set-AzVirtualNetwork

$subnet = Get-AzVirtualNetwork -ResourceGroupName RG01 -Name VNET01 |
Get-AzVirtualNetworkSubnetConfig -Name VSUBNET01
Add-AzStorageAccountNetworkRule -ResourceGroupName VNET01 -Name Storage01 -VirtualNetworkResourceId $subnet.Id
Update-AzStorageAccountNetworkRuleSet -ResourceGroupName RG01 -Name STORAGE01 -Bypass Azure.Services
```
#### Configure a VM for backup
```powershell
$t = Get-AzRecoveryServicesVault -Name t1
Set-AzRecoveryServicesBackupProperties -Vault $t -BackupStorageRedundancy GeoRedundant 
```
## Moving resources
- App Service SSL certificates need to be deleted from each App Service before moving it to a new resource group.
- VNet peering has to be disabled before moving a VNet, and a VNet can **only** be moved within the same subscription.
## Storage
#### File Sync
Azure File Sync communicates over TCP 443 over SSL, and **not** IPSec.
**Cloud tiering** is an optional feature in which frequently accsesed files are cached locally while all other files are **tiered** to Azure Files based on policy.\
File Sync terminology:
- **Storage Sync Service** top-level Azure resource for Azure File Sync
- **Sync group** defines sync topology for a set of files
