- [Provision a virtual machine scale set](#provision-a-virtual-machine-scale-set)
  - [PowerShell](#powershell)
  - [Azure CLI](#azure-cli)

# Provision a [virtual machine scale set](VMSS)
## PowerShell
Variables
```powershell
$rgName = "ExamRefRG"
$location = "WestUS"
$vmSize = "Standard_DS2_V2"
$capacity = 2
```
Create a VMSS with IIS installed from a custom script extension
```powershell
New-AzResourceGroup -Name $rgName -Location $location
```
Create a config object
```powershell
$vmssConfig = New-AzVmssConfig -Location $location -SkuCapacity $capacity -SkuName $vmSize -UpgradePolicyMode Automatic
```
Create a public IP address
```powershell
$publicIP = New-AzPublicIpAddress -ResourceGroupName $rgNAme -Location $locaiton -AllocationMethod Static -Name $publicIPName
```
Create a frontend and backend IP pool
```powershell
$frontendIP = New-AzLoadBalancerFrontendIpConfig -Name "lbFrontEndPool" -PublicIpAddress $publicIP
$backendPool = New-AzLoadBalancerBackendAddressPoolConfig -Name "lbBackEndPool"
```
Create the load balancer
```powershell
$lb = New-AzLoadBalancer -ResourceGroupName $rgName -Name "lbrule" -Location $location -FrontendIPConfiguration $frontendIP -BackendAddressPool $backendPool
```
Create a load balancer rule to distribute traffic on port 80
```powershell
Add-AzLoadBalancerProbeConfig -Name "lbrule" -LoadBalancer $lb -Protocol http -Port 80 -IntervalInSeconds 15 -ProbeCount 2 -RequestPath "/"
Set-AzLoadBalancer -LoadBalancer $lb
```
Reference a VM image from the gallery
```powershell
Set-AzVmssStorageProfile $vmssConfig -ImageReferencePublisher MicrosoftWindowsServer -ImageReferenceOffer WindowsServer -ImageReferenceSku 2016-Datacenter -ImageReferenceVersion latest -OsDiskCreateOption FromImage
```
Set up information for authenticating with the VM
```powershell
Set-AzVmssOsProfile $vmssConfig -AdminUsername "azureuser" -AdminPassword "P@ssword!" -ComputerNamePrefix "ssVM"
```
Create VNet resources
```powershell
$subnet = New-AzVirtualNetworkSubnetConfig -Name "web" -AddressPrefix 10.0.0.0/24
$vnet = New-AzVirtualNetwork -ResourceGroupName $rgName -Name $ssName -Location $location -AddressPrefix 10.0.0.0/16 -Subnet $subnet
$ipConfig = New-AzVmssIpConfig -Name "vmssIPConfig" -LoadBalancerBackendAddressPoolsId $lb.BackendAddressPools[0].Id -SubnetId $vnet.Subnets[0].Id
```
Attach the VNet to the config object
```powershell
Add-AzVmssNetworkInterfaceConfiguration -VirtualMachineScaleSet $vmssConfig -Name "network-config" -Primary $true -IPConfiguration $ipConfig 
```
Create the scale set with the config object
```powershell
New-AzVmss -ResourceGroupName $rgName -Name $scaleSetName -VirtualMachineScaleSet $vmssConfig
```
## Azure CLI
Variables
```bash
rgName="ExamRefRG"
ssName="erscaleset"
userName="azureuser"
password="P@ssword!"
vmPrefix="ssVM"
location="WestUS"
```
Create a VM Scale Set with load balancer, virtual network, and a public IP address
```powershell
az group create --name $rgName --location $location
az vmss create --resource-group $rgName --name $ssName --image UbuntuLTS --authentication-type password --admin-username $userName --admin-password $password
```