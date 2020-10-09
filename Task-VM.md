- [Find Marketplace image](#find-marketplace-image)
  - [PowerShell](#powershell)
- [Windows Server Core](#windows-server-core)
  - [Azure PowerShell](#azure-powershell)
  - [Azure CLI](#azure-cli)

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