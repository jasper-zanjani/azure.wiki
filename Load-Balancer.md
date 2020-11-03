- [Notes](#notes)
- [Tasks](#tasks)
    - [Create an Azure load balancer](#create-an-azure-load-balancer)
    - [Add to backend address pool](#add-to-backend-address-pool)

# Notes
**Azure Load Balancer** is used to distribute inbound traffic across a pool of backend servers running in a VNet, available in **Basic** and **Standard** SKUs. <sup>AZ-103: p. 358</sup>

Azure Load Balancers are composed of:
- **Frontend IP** supported in two modes:
  - Internal, where the frontend references a subnet and an IP address from that subnet is allocated statically or dynamicallys
  - Public, where a **Public IP Address** resource is used to receive inbound traffic. If the LB is at Standard SKU, then the IP must also be at Standard.
- **Backend Address Pool**
  - Basic SKU backends must comprise either a single VM, VMs in the same availability set, or a VM scale set
- **Health Probe**, specifying port and interval, can be of types TCP, HTTP, and (Standard SKU only) HTTPS
  - HTTP and HTTPS probes will return an unhealthy status if a HTTP status code other than 200 is received.
- **Load Balancer Rule** connects frontend, backend, and health probe, similar to [**Azure Application Gateway**](Azure-Application-Gateway)

# Tasks
### Create an Azure load balancer
Creating a load balancer in PowerShell requires defining objects for frontend IP, backend address pool, health probe, and a load balancing rule, which are all passed into the `New-AzLoadBalancer` command as objects.

By contrast, in Azure CLI, the load balancer can be defined first with `az network lb create` before adding a probe and rule, passing the name of the load balancer to `--lb-name`.

```powershell
$rgName = "ExamRefRG"
$location = "West Europe"
$publicIP = New-AzPublicIpAddress -Name ExamRefLB-IP -ResourceGroupName $rgNAme -Location $location -AllocationMethod Static 
$frontendIP = New-AzLoadBalancerFrontendIpConfig -Name ExamRefFrontEnd -PublicIpAddress $publicIP
$beAddressPool = New-AzLoadBalancerBackendAddressPoolConfig -Name ExamRefBackEndPool
$healthProbe = New-AzLoadBalancerProbeConfig -Name -RequestPath '/' -Protocol http -Port 80

$lbrule = New-AzLoadBalancerRuleConfig -Name -FrontendIpConfiguration $frontendIP -BackendAddressPool $beAddressPool -Probe $healthProbe -Protocol Tcp -FrontendPort 80 -BackendPort 80
$lb = New-AzLoadBalancer -ResourceGroupName -Name -Location -FrontendIpConfiguration $frontendIP -LoadBalancingRule $lbrule -BackendAddressPool $beAddressPool -Probe $healthProbe
```

```sh
az network public-ip create --name ExamRefLB-IP --resource-group ExamRefRG --location --allocation-method Static
az network lb create --name ExamRefLB --resource-group ExamRefRG --location --backend-pool-name ExamRefBackEndPool --frontend-ip-name ExamRefFrontEnd --public-ip-address ExamRefLB-IP
az network lb probe create --resource-group ExamRefRG --name HealthProbe --lb-name ExamRefLB --protocol http --port 80 --path / --interval 5 --threshold 

az network lb rule create --name ExamRefRule --lb-name ExamRefLB --resource-group ExamRefRG --protocol Tcp --frontend-port 80 --backend-port 80 --frontend-ip-name ExamRefFrontEnd --backend-pool-name ExamRefBackEndPool --probe-name HealthProbe
```
### Add to backend address pool
The process in PowerShell, counterintuitively, is actually to modify the VM's NIC to add a reference to the backend pool. <sup>AZ-103: p. 365</sup>

Get the NIC based on VM ID
```powershell
$vm = Get-AzVM -Name VM1 -ResourceGroupName $rgName
$vmnic = Get-AzNetworkInterface -ResourceGroupName $rgName | where {$_.VirtualMachine.Id -eq $vm.Id}
```
Get the load balancer and backend pool
```powershell
$lb = Get-AzLoadBalancer -Name ExamRefLB -ResourceGroupName $rgName
$backend = Get-AzLoadBalancerBackendAddressPoolConfig -Name ExamRefBackEndPool -LoadBalancer $lb
```
All IP configuration settings of the NIC have to be reapplied, there is no support for incremental changes
```powershell
$ipconfig = Get-AzNetworkInterfaceIpConfig -Name ipconfig1 -NetworkInterface vm1nic
Set-AzNetworkInterfaceIpConfig -Name ipconfig1 -NetworkInterface $vm1nic -SubnetId $ipconfig.Subnet.Id -LoadBalancerBackendAddressPoolId $backend.Id
```
Commit the change
```powershell
Set-AzNetworkInterface -NetworkInterface $vm1nic
```

Azure CLI supports incremental update of the NIC, which makes this command simpler than its PowerShell equivalent.
```sh
az network nic ip-config address-pool add --resource-group ExamRefRG --address-pool ExamRefBackEndPool --lb-name ExamRefLB --nic-name vm1-nic --ip-config-name ipconfig1
```