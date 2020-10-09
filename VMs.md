:hammer_and_wrench: Tasks:
- []
- [Provision a Server Core VM](Task-Provision-VM.md)

VMs represent Azure's **IaaS** product.

## Backups
Backups are integrated into Portal and clickable from the VM blade. You have to specify a **Recovery Services vault** and a **Backup policy**. The policy can specify frequency of backups, and other settings.\
Using Backup service costs $10 per VM plus the cost of used storage.\
Enable multi-factor authentication for the Recovery services vault by going to the vault in the Portal, then **Properties** > **Security settings: Update** > Choose **Yes** in the dropdown. An option to generate a security PIN will appear in this same blade.

## Images
VM images are captured from an existing VM that has been prepared (or "generalized"). This removes unique settings (hostname, security IDs, personal information, user accounts, domain join information, etc) but not customizations (software installations, patches, additional files, folders).

2 methods of generalizing a VM:
  1. **sysprep.exe**
  2. **Microsoft Azure Linux Agent (waagent)**

2 types of VM image types
1. **Managed** images (recommended), which remove the dependency of the VM to the image, at least within the same region. Copying a VM to another region still requires the managed image to be copied first.
2. **Unmanaged** images, which required the VM to be created in the same storage account as that of the image. VM copies required the image to be copies first.

## Availability sets and zones
**Availability zones** protect from datacenter-level failures by providing physical and logical separation between VM instances. Zones have independent power sources, network, and cooling, and there are at least 3 zones in every region.

**Availability sets** offer redundancy for VMs in the same application tier, ensuring at least one VM is available in the case of a host update or problem. Each VM is assigned a **fault domain** (representing separate physical racks in the datacenter) and an **update domain** (representing groups of VMs and underlying physical hardware that can be rebooted at the same time for host updates). Every availability set has up to 20 update domains and 3 fault domains available.

A VM joined to an availability zone **may not** be also joined to an **availability set**.

### Scale sets

## Load balancers
Load balancers redistribute traffic from a frontend pool to a backend pool using rules. **Health probes** determine the health of the VMs in the backend pool: if they don't respond then new connections won't be sent. By default, Azure Load Balancer stores rules in a 5-tuple:
  1. Source IP address
  2. Source port
  3. Destination IP address
  4. Destination ports
  5. IP Protocol number\
Azure Load Balancers come in 2 pricing tiers:
  1. **Basic** which is free
  2. **Standard** which is charged based on the number of rules and the data that is processed.

## Dedicated hosts
A **host group** has to be created and placed in a resource group and associated with a location and availability zone and assigned a fault domain. A host then has to be created, a size specified, and associated with a host group. Any VM intended to run on the host has to be created in the same location and availability zone and associated with the host in the **Advanced** tab. [[8](#sources)]


## 3: Deploy and manage virtual machines
### 3.1 Create and configure a VM for Windows and Linux
### 3.1a: Creating virtual machines
3 types of disks avialable to Virtual Machines:
  - Operating System Disk (OS Disk)
  - Temporary Disk
  - Data Disk
#### 3.1a.01:
Create an Azure VM (Portal)
...
#### 3.1a.02:
Create an Azure VM (PowerShell)
```powershell
# Variables
$subnets = @()
$subnet1Name = "Subnet1"
$subnet2Name = "Subnet2"
$subnet1AddressPrefix = "10.0.0.0/24"
$subnet2AddressPrefix = "10.0.1.0/24"
$vnetAddressSpace = "10.0.0.0/16"
$vnetName = "ExamRefVNET"
```
```powershell
# Login to Azure account
Connect-AzAccount
```
```powershell
# Create a new resource group 
New-AzResourceGroup -Name $resourceGroupName -Location $location
```
```powershell
# Create a virtual network
$subnets = @()
$subnets += New-AzVirtualNetworkSubnetConfig -Name $subnet1Name -AddressPrefix $subnet1AddressPrefix
$subnets += New-AzVirtualNetworkSubnetConfig -Name $subnet2Name -AddressPrefix $subnet2AddressPrefix
$vnet = New-AzVirtualNetwork -Name $vnetName -Location $location -AddressPrefix $vnetAddressSpace -Subnet $subnets

# Create a public IP address
$pip = New-AzPublicIpAddress -Name $ipName -ResourceGroupName $rgName -Location $location -AllocationMethod Dynamic -DomainNameLabel $dnsName

# Add a rule to the network security group to allow RDP in
$nsgRules = @()
$nsgRules += New-AzNetworkSecurityRuleConfig -Name "RDP" -Description "RemoteDesktop" -Protocol Tcp -SourcePortRange "*" -DestinationPortRange "3389" -SourceAddressPrefix "*" -DestinationAddressPrefix "*" -Access Allow -Priority 110 -Direction Inbound

# Apply the rules
$nsg = New-AzNetworkSecurityGroup -ResourceGroupName $resourceGroupName -Name "ExamREfNSG" -SecurityRules $nsgRules -Location $location

# Create a network interface
$nic = New-AzNetworkInterface -Name $nicNAme -ResourceGroupName $resourceGroupName -Location $location -SubnetId $vnet.Subnets[0].Id -PublicIpAddressId $pip.Id -NetworkSecurityGroupId $nsg.Id
Add-AzVMNetworkInterface -VM $vm -NetworkInterface $nic
```
```powershell
# Create a virtual machine configuration object with the `New-AzVMConfig` cmdlet
$vm = New-AzVMConfig -VMName $vmName -VMSize $vmSize

# Specify operating system and credentials
Set-AzVMOperatingSystem -Windows -ComputerName $vmName -Credential $cred -ProvisionVMAgent -VM $vm

# Specify the operating system image using `Set-AzVMSourceImage`
Set-AzVMSourceImage -PublisherName $pubName -Offer $offerName -Skus $skuName -Version "latest" -VM $vm
Set-AzVMOSDisk -CreateOption fromImage -VM $vm

# Provision the virtual machine with `New-AzVM`
New-AzVM -ResourceGroupName $resourceGroupName -Location $location -VM $vm
```
#### 3.1a.03:
Create an Azure VM (Azure CLI)
```bash
# Login to Azure account
az login
```
```bash
# Create a new resource group 
az group create --name $rgName --location $location
```
```bash
# Identify available regions
az account list-locations
```
```bash
# Create a simple virtual machine
vmName="myUbuntuVM"
imageName="UbuntuLTS"
az vm create --resource-group $rgName --name $vmName --image $imageName --generate-ssh-keys
```
```bash
# Create a virtual network
vnetName="ExamRefVNET"
vnetAddressPrefix="10.0.0.0/16"
az network vnet create --resource-group $rgName -n ExamRefVNET --address-prefixes $vnetAddressPrefix -l $location
```
```bash
# Create a public IP address
dnsRecord="examrefdns123123"
ipName="ExamRefIP"
az network public-ip create -n $ipName -g $rgName --allocation-method Dynamic --dns-name $dnsRecord -l $location
```
```bash
# Create a network security group
nsgName="webnsg"
az network nsg create -n $nsgName -g $rgName -l $location
```
```bash
# Create a network security group rule to allow SSH in
az network nsg rule create -n SSH --nsg-name ... --priority 100 -g ... --access Allow --description "SSH Access" --direction Inbound --protocol Tcp --destination-address-prefix "*" --destination-port-range 22 --source-address-prefix "*" --source-port-range "*"
```
```bash
# Create a network security group rule to allow HTTP in
az network nsg rule create -n HTTP --nsg-name ... --priority 101 -g ... --access Allow --description "Web Access" --direction Inbound --protocol Tcp --destination-address-prefix "*" --destination-port-range 80 --source-address-prefix "*" --source-port-range "* 
```
```bash
# Create a network interface
nicname="WebVMNic1"
az network nic create -n $nicname -g $rgName --subnet $Subnet1Name --network-security-group $nsgName --vnet-name $vnetName --public-ip-address $ipName -l $location
```
```bash
# Retrieve a list of marketplace images
az vm image list --all
```
```bash
# Retrieve form factors available in each region
az vm list-sizes --location ...
```
```bash
# Create the VM
imageName="Canonical:UbuntuServer:16.04-LTS:latest"
vmSize="Standard_DS1_V2"
user=demouser
vmName="WebVM"
az vm create -n $vmName -g $rgName -l $location --size $vmSize --nics $nicname --image $imageName --generate-ssh-keys
```
#### 3.1a.04:
Capture a managed VM image (Portal)
#### 3.1a.05:
Capture a managed VM image (PowerShell)
```powershell
# Variables
$rgName = "Contoso"
$vmName = "ImageVM"
$location = "WestUS"
$imageName = "WinVMImage"j
```
```powershell
# Set status of VM to "Generalized"
Set-AzVM -ResourceGroupName  $rgName -Name $vmName -Generalized 
```
```powershell
# Create a managed VM from a VM
$vm = Get-AzVM -ResourceGroupName $rgName -Name $vmName
$image = New-AzImageConfig -Location $location -SourceVirtualMachineId $vm.ID 
New-AzImage -Image $image -ImageName $imageName -ResourceGroupName $rgName
```
#### 3.1a.06:
Capture a managed VM image (Azure CLI)
```bash
# Create a managed image
rgName="Contoso"
vmName="ImageVM"
imageName="LinuxImage"
```
```bash
# Deallocate the VM
az vm deallocate --resource-group $rgName --name $vmName
# Set the status of the VM to Generalized
az vm generalize --resource-group $rgName --name $vmName
# Capture managed VM image from generalized VM
az image create --resource-group $rgName --name $imageName --source $vmName 
```
#### 3.1a.07:
Create a VM from an image
#### 3.1a.34:
Specify a legacy unmanaged image for use in a new virtual machine (PowerShell)
```powershell
$osDiskUri = "https://examrefstorage.blob.core.windows.net/vhd/os-disk"
$imageUri = "https://examrefstorage.blob.core.windows.net/images/legacy-image.vhd"
$vm = Set-AzVMOSDisk -VM $vm -Name $osDiskName -VhdUri $osDiskUri -CreateOption fromImage -SourceImageUri $imageUri -Windows
```
#### 3.1a.35:
Specify a legacy unmanaged image for use in a new virtual machine (Azure CLI)
```bash
az vm create --resource-group $rgName --name $vmName --image $osDiskUri --generate-ssh-keys
```
#### 3.1a.36:
Specify a managed image for use in a new virtual machine (PowerShell)
```powershell
$image = Get-AzImage -ImageName $imageName -ResourceGroupName $rgName
$vmConfig = Set-AzVMSourceImage -VM $vmConfig -Id $image.Id
```
#### 3.1a.37:
Specify a managed image for use in a new virtual machine (Azure CLI)
```bash
az vm create -g $rgName -n $vmName --image $imageName
```
### 3.1b: Configuring high availability
**Availability zones** protect from datacenter-level failures by providing physical and logical separation between VM instances. Zones have independent power sources, network, and cooling, and there are at least 3 zones in every region.\
**Availability sets** offer redundancy for VMs in the same application tier, ensuring at least one VM is available in the case of a host update or problem. Each VM is assigned a **fault domain** (representing separate physical racks in the datacenter) and an **update domain** (representing groups of VMs and underlying physical hardware that can be rebooted at the same time for host updates). Every availability set has up to 20 update domains and 3 fault domains available.\
A VM joined to an availability zone **may not** be also joined to an **availability set**.
#### 3.1b.01:
Create an availability set (Portal)
#### 3.1b.02:
Create an availability set (PowerShell)
```powershell
# Variables
$rgName = "ExamRefRG"
$avSetName = "WebAVSet"
$location = "West US"
```
```powershell
# Create an availability set
New-AzavailabilitySet -ResourceGroupName $rgName -Name $avSetName -Location $location -PlatformUpdateDomainCount 10 -PlatformFaultDomainCount 3 -Sku "Aligned"
```
#### 3.1b.03:
Create an availability set (CLI)
```bash
# Variables
rgName="ExamRefRG"
avSetName="WebAVSet"
location="WestUS"
```
```bash
# Create an availability set
az vm availability-set create --name $avSetName --resource-group $rgName --platform-fault-domain-count 3 --platform-update-domain-count 10
```
### 3.1c: Configure virtual machine size
#### 3.1c.01:
Resizing a VM (PowerShell)
```powershell
# Variables
$rgName = "ExamRefRG"
$vmName = "Web1"
$size = "Standard_DS2_V2"
```
```powershell
# View available sizes
Get-AzVMSize -Location $location
```
```powershell
# Change VM to the new size
$vm = Get-AzVM -ResourceGroupName $rgName -VMName $vmNAme
$vm.HardwareProfile.VMSize = "Standard_DS2_V2"
Update-AzVM -VM $vm -ResourceGroupName $rgName
```
#### 3.1c.02:
Resizing a VM (Azure CLI)
```bash
az vm list-vm-resize-options --resource-group $rgName --name $vmName --output table
az vm resize --resource-group $rgName --name $vmName --size Standard_DS3_v2
```
### 3.1d: Authentication options
### 3.1e: Configure storage
#### 3.1e.01:
Modify host cache setting on a virtual HD (Portal)
#### 3.1e.02:
Modify host cache setting on a virtual HD (PowerShell)
```powershell
$vm = Get-AzVM -ResourceGroupName $rgName -Name $vmName
Set-AzVMDataDisk -VM $vm -Lun 0 -Caching ReadOnly
Update-AzVM -ResourceGroupName $rgName -VM $vm
```
#### 3.1e.03:
Modify host cache setting on a managed virtual HD (Azure CLI)
Variables
```bash
rgName="StorageRG"
vmName="StandardVM"
diskName="ManagedDisk"
```
Attach a managed disk
```bash
az vm disk attach --vm-name $vmName --resource-group $rgName --size-gb 128 --disk $diskName --caching ReadWrite -new
```
#### 3.1e.04:
Modify host cache setting on a unmanaged virtual HD (Azure CLI)
```bash
az vm unmanaged-disk attach
```
#### 3.1e.05:
Create a new storage pool using all available disks (PowerShell)
### 3.1f: Configure networking
#### 3.1f.01:
Connecting to a Windows VM with remote desktop
```powershell
# Variables
$rgName = "ExamRefRG"
$vmName = "ExamRefVM"
$Path = "C:\path\to\ExamRefVM.rdp"
```
```powershell
# Use `Launch` param to retrieve .rdp file and immediately open it with a Remote Desktop client
Get-AzRemoteDesktopFile -ResourceGroupName $rgName -Name $vmName -Launch
```
```powershell
# Specify `LocalPath` param to save the .rdp file for later use
Get-AzRemoteDesktopFile -ResourceGroupName $rgName -Name $vmName -LocalPath $path
```
#### 3.1f.02:
Connecting to a Linux virtual machine using SSH
### 3.1g: Configure monitoring
#### 3.1g.01:
Enabling and configuring diagnostics (Windows)
#### 3.1g.02:
Enabling and configuring diagnostics (Linux)
### 3.1h: Deploy and configure scale sets
**VM scale sets (VMSS)** support the ability to dynamically add and remove instances. By default, a VMSS supports up to 100 instances or up to 1000 instances if deployed with the property `singlePlacementGroup` set to false (called a **large-scale set**). A **placement group** is a concept similar to an availability set in that it assigns fualt and upgrade domains. By default, a scale set consists of only a single placement group, but disabling this setting allows the scale set to be composed of multiple placement groups. If a custom image is used instead of one in the gallery, the limit is actually 300 instances.

### 3.2
#### 3.2c.01:
Deploy a template that creates a VM (Portal)
#### 3.2c.02:
Deploy a template that creates a VM (PowerShell)
```powershell
# Variables
$rgName = "ExamRefRG"
$location = "WestUs"
$deploymentName = "simpleVMDeployment"
$templateUri = "https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/101-vm-simple-windows/azuredeploy.json"
```
```powershell
# Create a resource group
New-AzResourceGroup -Name $rgName -Location $location
# Deploy template from GitHub
New-AzResourceGroupDeployment -Name $deploymentName -ResourceGroupName $rgName -TemplateUri $templateUri
```
#### 3.2c.03:
Deploy a template that creates a VM (Azure CLI)
```bash
# Variables
rgName="ExamRefRG"
location="WestUS"
deploymentName="simpleVMDeployment"
templateUri = "https://raw.githubusercontent.com/Azure/azure-quickstart-templates/master/101-vm-simple-windows/azuredeploy.json"
```
```bash
# Create a resource group
az group create --name $rgNAme --location $location
```
```bash
# Deploy template from GitHub
az group deployment create --name $deploymentName --resource-group $rgName --template-uri $templateUri
```
#### 3.2d.01:
Deploy a template in Complete mode
```powershell
New-AzResourceGroupDeployment -Mode Complete -Name simpleVMDeployment -ResourceGroupName ExamRefRG
```
```bash
az group deployment create --name simpleVMDeployment --mode Complete --resource-group ExamRefRG
```
#### 3.2e.01:
Export deployment template (Portal)
#### 3.2e.02:
Access template that represents current state of resource group
#### 3.2e.03:
Export templates
```powershell
Save-AzResourceGroupDeploymentTemplate -ResourceGroupName ExamRefRG -DeploymentName simpleVMDeployment
```
```bash
az group deployment export --name simpleVMDeployment --resource-group ExamRefRG
```
#### 3.2e.04:
Export all resources in a resource group as a template
```powershell
Export-AzResourceGroup -ResourceGroupName ExamRefRG
```
```bash
az group export --name ExamRefRG
```
#### 3.2e.05:
Pass a template file during deployment
```powershell
New-AzResourceGroupDeployment -Name MyDeployment -ResourceGroupName ExamRefRG -TemplateFile C:\MyTemplates\AppTemplate.json
```
```bash
az group deployment create --name MyDeployment --resource-group ExamRefRG --template-file AppTemplate.json --parameters @dev-env.json
```
### 3.3
#### 3.3a.01:
Add a data disk to an existing VM (Portal)
#### 3.3a.02:
Attach a new managed disk to an existing VM
```powershell
# Variables
$dataDiskName = "MyDataDisk"
$location="WestUS"
```
```powershell
# Create the disk configuration
$diskConfig = New-AzDiskConfig -SkuName Premium_LRS -Location $location -CreateOption Empty -DiskSizeGB 128

# Create the disk
$dataDisk1 = New-AzDisk -DiskName $dataDiskName -Disk $diskConfig -ResourceGroupNAme ExamRefRG

# Retrieve the current VM
$vm = Get-AzVM -Name ExamRefVM -ResourceGroupName ExamRefRG

# Attach the disk
$vm = Add-AzVMDataDisk -VM $vm -Name $dataDiskName -CreateOption Attach -ManagedDiskId $dataDisk1.Id -Lun 1

# Update the VM
Update-AzVM -VM $vm -ResourceGroupName ExamRefRG
```
```bash
az vm disk attach -g ExamRefRG --vm-name ExamRefVM --name myDataDisk --new --size-gb 128 --sku Premium_LRS
``` 
#### 3.3b.01:
Add a new network interface to an existing VM
#### 3.3b.02:
Attach a new network interface to an existing VM
```powershell
# Variables
$vnetNAme = "ExamRefVNET"
$subnetName = "Subnet-1"
$rgName = "ExamRefRG"
$vmName = "ExamRefVM"
$nicName = "newnic"
```
```powershell
# Deallocate the VM
Stop-AzVM -Name $vmName -ResourceGroupName $rgName
```
```powershell
# Retrieve the VM configuration
$vm = Get-AzVm -Name ExamRefVM -ResourceGroupName $rgName
```
```powershell
# Get info for the backend subnet
$myVnet = Get-AzVirtualNetwork -ResourceGroupName $rgName -Name $vnetName
$backend = $myVnet.Subnets |? { $_.Name -eq $subnetName }
```
```powershell
# Create a virtual NIC
$newNic = New-AzNetworkInterface -ResourceGroupName $rgName -Name $nicName -Location $location -SubnetId $newNic.Id
```
```powershell
# Get the ID of the new virtual NIC and add to VM
$nicId = (Get-AzNetworkInterface -ResourceGroupName $rgName -Name $nicName).Id
Add-AzVMNetworkInterface -VM $vm -Id $nicId -Primary | Update-AzVm -ResourceGroupName $rgName
```
```bash
# Variables
vnetName="ExamRefVNET"
subnetName="Subnet-1"
rgName="ExamRefRG"
vmName="ExamRefVM"
nicName="newnic"
```
```bash
az network nic create --resource-group $rgName --name $nicName --vnet-name $ExamRefVNET --subnet $subnetName
az vm nic add -g $rgName --vm-name $vmName --nics $nicName --primary-nic
```
#### 3.3c.01:
View all available sizes in a location
#### 3.3c.02:
Change VM to a new size
#### 3.3d.01:
Move a VM to another resource group or subscription (Portal)
#### 3.3d.02:
Move a resource to another resource group or subscription (PowerShell)
```powershell
# Use `Get-AzResource` to identify the resource ID value
$resourceID = Get-AzResource -ResourceGroupName ExamRefRG | Format-Table -Property ResourceId
```
```powershell
# Specify the destination resource group and the resource ID to move
Move-AzResource -DestinationResourceGroupName ExamRefDestRG -ResourceId $resourceID
```
```powershell
# To move to a different subscription, use the `-DestinationSubscriptionId` param
Move-AzResource -DestinationSubscriptionId $subscriptionID -DestinationResourceGroupName ExamRefDestRG -ResourceId $resourceID
```
#### 3.3d.03:
Move a resource to another resource group or subscription (Azure CLI)
```bash
# List resource IDs
az resource list -g ExamRefRG
```
```bash
# Move to a different resource group
az resource move --destination-group ExamRefDestRG --ids $resourceID
```
```bash
# Use the `--subscription-id` parameter to move to a different subscription
az resource move --destination-group ExamrefDestRG --destination-subscription-id $subscriptionID --ids $resourceID
```
#### 3.3e.01:
Redeploy a VM
```powershell
Set-AzVM -Redeploy -ResourceGroupName ExamRefRG -Name ExamRefVM
```
```bash
az vm redeploy --resource-group ExamRefRG --name ExamRefVM
```
### 3.3f: Automate configuration management
Azure VMs have built-in extensions that enable configuration management. 2 most common extensions for configuration management:
- Windows PowerShell **Desired State Configuration (DSC)** allows you to define the state of a VM using **PowerShell Desired State Configuration language** 
#### 3.3f.01:
Package a DSC script into a zip file
```powershell
Publish-AzVMDscConfiguration -ConfigurationPath .\ContosoWeb.ps1 -OutputArchivePath .\ContosoWeb.zip
```
#### 3.3f.02:
Apply the PowerShell Desired State Configuration extension
#### 3.3f.03:
Publish a packaged DSC script to a storage account
```powershell
# Variables
$rgName = "ExamRefRG"
$location =- "WestUS"
$vmName = "ExamRefVM"
$storageName = "dscstorageer1"
$configurationName = "Main"
$archiveBlob = "ContosoWeb.ps1.zip"
$configurationPath = ".\ContosoWeb.ps1"
```
```powershell
# Publish the configuration script into Azure storage
Publish-AzVMDscConfiguration -ConfigurationPath $configurationPath -ResourceGroupName $rgName -StorageAccountName $storageName
```
```powershell
# Set the VM to run the DSC configuration
Set-AzVmDscExtension -Version 2.76 -ResourceGroupName $rgName -VMName $vmName -ArchiveStorageAccountNAme $storageName -ArchiveBlobName $archiveBNlob -AutoUpdate:$false -ConfigurationName $configurationName
```
#### 3.3f.04:
Use the custom script extension
```powershell
# Deploy the Active Directory Domain Services role
Install-WindowsFeature -Name "AD-Domain-Services" -IncludeManagementTools -IncludeAllSubFeature
Install-ADDSForest -DomainName $domain -DomainMode Win2012 -ForestMode Win2012 -Force -SafeModeAdministratorPassword $smPassword
```
```powershell
# Use `Set-AzVMCustomScriptExtension` to run script on a VM
$rgName = "ExamRefRG"
$vmName = "ExamRefVM"
$scriptName = "deploy-ad.ps1"
$domain = "contoso.com"
$extensionName = "installAD"
$location = "WestUS"
$scriptUri = "https://raw.githubusercontent.com/opsgility/lab-support-public/master/script-extensions/deploy-ad.ps1" 
$scriptArgument = "contoso.com $password"
Set-AzVMCustomScriptExtension -ResourceGroupName $rgName -VMName $vmName -FileUri $scriptUri -Argument "$domain $password" -Run $scriptName -Name $extensionName -Location $location
```
```bash
rgName="ExamRefRG"
vmName="LinuxVM"
extensionName="InstallApache"
az vm extension set --resource-group $rgName --vm-name $vmName --name customScript --publisher Microsoft.Azure.Extensions --protected-settings ./cseconfig.json
```
### 3.4
#### 3.4a.01:
Backup a VM with Azure Backup
#### 3.4d.01:
Restore an Azure Backup recovery point as a new VM
#### 3.4d.02:
Restore access to files in Azure Backup
### 3.4a: Manage VM Backups
### 3.4d: Perform VM restore
2 methods to restore data after backing up a VM to Azure Backup:
  1. Restore a recovery point as a new VM
  2. Restore access to files only