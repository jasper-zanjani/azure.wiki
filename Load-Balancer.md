- [Tasks](#tasks)
  - [Create an Azure load balancer](#create-an-azure-load-balancer)
      - [PowerShell](#powershell)
      - [Azure CLI](#azure-cli)
  - [Modify existing load balancer](#modify-existing-load-balancer)
      - [PowerShell](#powershell-1)
      - [Azure CLI](#azure-cli-1)

# Tasks
## Create an Azure load balancer
#### PowerShell
Variables
```powershell
$rgName = "ExamRefRG"
$location = "West Europe"
```
Create Public IP
```powershell
$publicIP = New-AzPublicIpAddress -Name ExamRefLB-IP -ResourceGroupName $rgNAme -Location $location -AllocationMethod Static 
```
Create frontend IP configuration
```powershell
$frontendIP = New-AzLoadBalancerFrontendIpConfig -Name ExamRefFrontEnd -PublicIpAddress $publicIP
```
Create backend pool
```powershell
$beAddressPool = New-AzLoadBalancerBackendAddressPoolConfig -Name ExamRefBackEndPool
```
Create HTTP Probe
```powershell
$healthProbe = New-AzLoadBalancerProbeConfig -Name -RequestPath '/' -Protocol http -Port 80
```
Create load balancer rule
```powershell
$lbrule = New-AzLoadBalancerRuleConfig -Name -FrontendIpConfiguration $frontendIP -BackendAddressPool $beAddressPool -Probe $healthProbe -Protocol Tcp -FrontendPort 80 -BackendPort 80
```
Create load balancer
```powershell
$lb = New-AzLoadBalancer -ResourceGroupName -Name -Location -FrontendIpConfiguration $frontendIP -LoadBalancingRule $lbrule -BackendAddressPool $beAddressPool -Probe $healthProbe
```
#### Azure CLI
Create Public IP
```bash
az network public-ip create --name ExamRefLB-IP --resource-group ExamRefRG --location --allocation-method Static
```
Create load balancer
```bash
az network lb create --name ExamRefLB --resource-group ExamRefRG --location --backend-pool-name ExamRefBackEndPool --frontend-ip-name ExamRefFrontEnd --public-ip-address ExamRefLB-IP
```
Create HTTP Probe
```bash
az network lb probe create --resource-group ExamRefRG --name HealthProbe --lb-name ExamRefLB --protocol http --port 80 --path / --interval 5 --threshold 
```
Create load balancer rule
```bash
az network lb rule create --name ExamRefRule --lb-name ExamRefLB --resource-group ExamRefRG --protocol Tcp --frontend-port 80 --backend-port 80 --frontend-ip-name ExamRefFrontEnd --backend-pool-name ExamRefBackEndPool --probe-name HealthProbe
```
## Modify existing load balancer
#### PowerShell
The process in PowerShell is actually to add a reference to the backend pool to the NIC of each VM.

Variables
```powershell
$rgName = "ExamRefRG"
```
Get the NIC based on VM ID
```powershell
$vml = Get-AzVM -Name VM1 -ResourceGroupName $rgName
$vmlnic = Get-AzNetworkInterface -ResourceGroupName $rgName | where {$_.VirtualMachine.Id -eq $vml.Id}
```
Get the load balancer and backend pool
```powershell
$lb = Get-AzLoadBalancer -Name ExamRefLB -ResourceGroupName $rgName
$beAddressPool = Get-AzLoadBalancerBackendAddressPoolConfig -Name ExamRefBackEndPool -LoadBalancer $lb
```
All IP configuration settings of the NIC have to be reapplied, there is no support for incremental changes
```powershell
$ipconfig = Get-AzNetworkInterfaceIpConfig -Name ipconfig1 -NetworkInterface vm1nic
Set-AzNetworkInterfaceIpConfig -Name ipconfig1 -NetworkInterface $vm1nic -SubnetId $ipconfig.Subnet.Id -LoadBalancerBackendAddressPoolId $beAddressPool.Id
```
Commit the change
```powershell
Set-AzNetworkInterface -NetworkInterface $vm1nic
```
#### Azure CLI
Azure CLI supports incremental update of the NIC, which makes this command simpler than its PowerShell equivalent.
```bash
az network nic ip-config address-pool add --resource-group ExamRefRG --address-pool ExamRefBackEndPool --lb-name ExamRefLB --nic-name vm1-nic --ip-config-name ipconfig1
```