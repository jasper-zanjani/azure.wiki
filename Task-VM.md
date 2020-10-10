- [Find Marketplace image](#find-marketplace-image)
  - [PowerShell](#powershell)
- [Windows Server Core](#windows-server-core)
  - [Azure PowerShell](#azure-powershell)
  - [Azure CLI](#azure-cli)
- [WinRM](#winrm)
  - [PowerShell](#powershell-1)
- [Firewall](#firewall)
  - [PowerShell](#powershell-2)
  - [Command-prompt](#command-prompt)
- [Configure a VM for backup](#configure-a-vm-for-backup)
  - [PowerShell](#powershell-3)
- [Invoking a command on a VM](#invoking-a-command-on-a-vm)
  - [PowerShell](#powershell-4)

# Find Marketplace image
## PowerShell
Produce the publisher (e.g. "MicrosoftWindowsServer") from Location
```powershell
Get-AzVMImagePublisher
```
Produce the offer (e.g. "WindowsServer") from Location and PublisherName
```powershell
Get-AzVMImageOffer
```
Produce the Sku from Location and PublisherName and Offer
```powershell
Get-AzVMImageSku 
```
Requires PublisherName, Offer, Location, Skus, and Version (`-Version *` will produce a list of available version numbers)
```powershell
Get-AzVMImage 
```
# Windows Server Core
## Azure PowerShell
Simply:
```powershell
New-AzVM -ResourceGroupName "RG" -Name "VM" -Location "EastUS" -Size "Standard-B2s" -Credential (Get-Credential)
New-AzVM Greeks Socrates $vm
```
The VM's NIC has to be linked to an **NSG**, a **Subnet**, and a **Public IP Address**.
```powershell
# Create a VNet with a subnet
$subnet = New-AzVirtualNetworkSubnetConfig -Name "subnet1" -AddressPrefix "10.0.0.0/24"
$vnet = New-AzVirtualNetwork -Name "vnet" -ResourceGroupName "RG" -Location "East US" -AddressPrefix "10.0.0.0/16" -Subnet $subnet

# Create a Network Interface from the IP and VNet
$ip = New-AzPublicIpAddress -Name "wscore-ip" -ResourceGroupName "RG" -Location "East US" -AllocationMethod Dynamic
$nic = New-AzNetworkInterface -Name "wscore-nic" -ResourceGroupName "RG" -Location "East US" -SubnetId $vnet.Subnets[0].Id -PublicIpAddressId $pip.Id -NetworkSecurityGroupId $nsg.Id
```
```powershell
$vm = New-AzVMConfig -VMName "Socrates" -VMSize "Standard_B1s"
Set-AzVMOperatingSystem -VM $vm -Windows -ComputerName Socrates -Credential $aztestadmin
Set-AzVMSourceImage -VM $vm -PublisherName "MicrosoftWindowsServer" -Offer "WindowsServer" -Skus "2016-Datacenter-Server-Core" -Version 2016.127.20190603
Set-AzVMOSDisk -VM $vm -CreateOption fromImage
Add-AzVMNetworkInterface -VM $vm -NetworkInterface $nic

# No `-Name`, since we set `-VMName` when initializing the PSVirtualMachine object with `New-AzVMConfig`
New-AzVM -AsJob -VM $vm -Location "East US" -ResourceGroupName "RG" 
```

## Azure CLI
```sh
az vm create -n Socrates -g RG -l "East US" --image "MicrosoftWindowsServer:WindowsServer:2016-Datacenter-Server-Core:2016.127.20190603" --admin-username aztestadmin --admin-password $password --nics socrates-nic
```
# WinRM
## PowerShell
```powershell
Enable-PSRemoting
```
If a network connection is Public, this command will not work
```powershell
Enable-PSRemoting -SkipNetworkProfileCheck -Force
```
The remote computer must also have WinRM up and running. Azure can enable PowerShell on the target machine
```powershell
Invoke-AzVMRunCommand -AsJob -ResourceGroupName "RG" -VMName "Socrates" -CommandId EnableRemotePS
```
Using Azure Cloud PowerShell
```powershell
Enable-AzVMPSRemoting -Name Socrates -ResourceGroupName "RG"
```
WinRM can be enabled from a local command
```powershell
Enable-PSRemoting
```
Add the VM's public IP address `$IP` to the trusted hosts of the local workstation (must be run as administrator):
```powershell
Set-Item WSMan:\localhost\Client\TrustedHosts -Value $IP
```
Traffic to ports **5985** and **5986** must be allowed through [Windows firewall](#open-ports-in-windows-firewall) and, if the computer is an Azure VM, the Network Security Group.
```powershell
Enter-PSSession -ComputerName 123.47.78.90 -Credential $cred
etsn 123.45.67.89 -Credential (Get-Credential)
```
# Firewall
## PowerShell
Ports 5985 and 5986 are used for **WinRM**
```powershell
New-NetFirewallRule -DisplayName "WinRMHTTP" -Direction Inbound -LocalPort 5985 -Protocol TCP -Action Allow
New-NetFirewallRule -DisplayName "WinRMHTTPS" -Direction Inbound -LocalPort 5986 -Protocol TCP -Action Allow
```
## Command-prompt
```cmd
netsh advfirewall firewall add rule name=WinRMHTTP dir=in action=allow protocol=TCP localport=5985
netsh advfirewall firewall add rule name=WinRMHTTPS dir=in action=allow protocol=TCP localport=5986
```
# Configure a VM for backup
## PowerShell
```powershell
$t = Get-AzRecoveryServicesVault -Name t1
Set-AzRecoveryServicesBackupProperties -Vault $t -BackupStorageRedundancy GeoRedundant 
```
# Invoking a command on a VM
## PowerShell
`Invoke-AzVMRunCommand` requires only a single option: `-CommandId`. You can pass along a script containing predefined commands using the named parameter `-ScriptPath`, but the value for `-CommandId` must be `RunPowerShellScript`. Unlike `Invoke-Command`, there is no way to define commands inline.
```powershell
Invoke-AzVMRunCommand -ResourceGroupName RG -VMName VM -CommandId 'RunPowerShellScript' -ScriptPath C:\injectedscript.ps1
```