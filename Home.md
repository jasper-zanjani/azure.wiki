# Microsoft Azure
## Tasks
#### Provision a Windows Server Core VM
```powershell
# Create a VNet with a subnet
$subnet = New-AzVirtualNetworkSubnetConfig -Name "subnet1" -AddressPrefix "10.0.0.0/24"
$vnet = New-AzVirtualNetwork -Name "vnet" -ResourceGroupName "RG" -Location "East US" -AddressPrefix "10.0.0.0/16" -Subnet $subnet

# Create a Network Security Group to allow remote PowerShell
$nsgRules = @()
$nsgRules += New-AzNetworkSecurityRuleConfig -Name "AllowingWinRMHTTP" -Description "To Enable PowerShell Remote Access" -Access Allow -Protocol Tcp -Direction Inbound -Priority 103 -SourceAddressPrefix Internet -SourcePortRange * -DestinationAddressPrefix * -DestinationPortRange 5985
$nsgRules += New-AzNetworkSecurityRuleConfig -Name "AllowingWinRMHTTPS" -Description "To Enable PowerShell Remote Access" -Access Allow -Protocol Tcp -Direction Inbound -Priority 104 -SourceAddressPrefix Internet -SourcePortRange * -DestinationAddressPrefix * -DestinationPortRange 5986
$nsg = New-AzNetworkSecurityGroup -Name "wscore-nsg" -ResourceGroupName "RG" -Location "East US" -SecurityRules $nsgRules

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
```sh
az vm create -n Socrates -g RG -l "East US" --image MicrosoftWindowsServer:WindowsServer:2016-Datacenter-Server-Core:2016.127.20190603 --admin-username aztestadmin --admin-password $password --nics socrates-nic
```
#### Create a virtual network with a subnet
```powershell
# Create a subnet first, to pass to the VNet upon creation
$subnet = New-AzVirtualNetworkSubnetConfig -Name "subnet1" -AddressPrefix "10.0.0.0/24"
$vnet = New-AzVirtualNetwork -Name "vnet" -ResourceGroupName "RG" -Location "East US" -AddressPrefix "10.0.0.0/16" -Subnet $subnet
```
#### Create an Azure VM
```powershell
New-AzVM -ResourceGroupName "RG" -Name "VM" -Location "EastUS" -Size "Standard-B2s" -Credential (Get-Credential)
New-AzVM Greeks Socrates $vm
```
#### Modify Network Security Group policies
```powershell
# Open inbound ports are most easily defined at the time of VM creation 
# But this option is not available when using a PSVirtualMachine object created with `New-AzVMConfig`
New-AzVM -VM $vm -Location "East US" -ResourceGroupName "RG" -OpenPorts 5985,5986
```
From **Azure Portal**: Virtual machines > VM to be modified > (Settings) Networking > Network interface > Add inbound port rule button \
In PowerShell, an **inbound security rule** can be created:
```powershell
Get-AzNetworkSecurityGroup -Name NSG -ResourceGroupName 4SysOps | 
Add-AzNetworkSecurityRuleConfig -Name AllowingWinRMHTTP -Description "To Enable PowerShell Remote Access" -Access Allow -Protocol Tcp -Direction Inbound -Priority 103 -SourceAddressPrefix Internet -SourcePortRange * -DestinationAddressPrefix * -DestinationPortRange 5985 | 
Set-AzNetworkSecurityGroup
```
#### Associate a Network Security Group to a Network Interface
```powershell
$nic = Get-AzNetworkInterface -ResourceGroupName "RG" -Name "wscore-nic"
$nsg = Get-AzNetworkSecurityGroup -ResourceGroupName "RG" -Name "wscore-nsg"
$nic.NetworkSecurityGroup = $nsg
Set-AzNetworkInterface -NetworkInterface $nic
```
#### Find a Marketplace image
```powershell
# Produce the publisher (e.g. "MicrosoftWindowsServer") from Location
Get-AzVMImagePublisher

# Produce the offer (e.g. "WindowsServer") from Location and PublisherName
Get-AzVMImageOffer

# Produce the Sku from Location and PublisherName and Offer
Get-AzVMImageSku 

# Requires PublisherName, Offer, Location, Skus, and Version (`-Version *` will produce a list of available version numbers)
Get-AzVMImage 
```
#### Start a VM
```powershell
Start-AzVM Greeks Socrates
```
#### Shut down a VM
```powershell
Stop-AzVM Greeks Socrates
```
#### Connect to VM from a Windows machine
The local Windows workstation must have WinRM up and running:
```powershell
Enable-PSRemoting

# If a network connection is Public, this command will not work
Enable-PSRemoting -SkipNetworkProfileCheck -Force
```
The remote computer must also have WinRM up and running. 
```powershell
# Azure can enable PowerShell on the target machine
Invoke-AzVMRunCommand -AsJob -ResourceGroupName "RG" -VMName "Socrates" -CommandId EnableRemotePS

# Using Azure Cloud PowerShell
Enable-AzVMPSRemoting -Name Socrates -ResourceGroupName "RG"

# WinRM can be enabled from a local command
Enable-PSRemoting
```
```cmd
@ Command-prompt
winrm quickconfig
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
#### Open ports in Windows Firewall 
Ports 5985 and 5986 are used for **WinRM**
```powershell
New-NetFirewallRule -DisplayName "WinRMHTTP" -Direction Inbound -LocalPort 5985 -Protocol TCP -Action Allow
New-NetFirewallRule -DisplayName "WinRMHTTPS" -Direction Inbound -LocalPort 5986 -Protocol TCP -Action Allow
```
```cmd
@ Command-prompt
netsh advfirewall firewall add rule name=WinRMHTTP dir=in action=allow protocol=TCP localport=5985
netsh advfirewall firewall add rule name=WinRMHTTPS dir=in action=allow protocol=TCP localport=5986
```
1.  Connect to the VM's public IP, passing along a previously-stored credential:
#### Connect to VM from a Mac or Linux machine
Using OpenSSH...
#### Invoking a command on a VM
`Invoke-AzVMRunCommand` requires only a single option: `-CommandId`. You can pass along a script containing predefined commands using the named parameter `-ScriptPath`, but the value for `-CommandId` must be `RunPowerShellScript`. Unlike `Invoke-Command, there is no way to define commands inline.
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
## Sources
## Moving resources
- App Service SSL certificates need to be deleted from each App Service before moving it to a new resource group.
- VNet peering has to be disabled before moving a VNet, and a VNet can **only** be moved within the same subscription.
## Storage
#### CDN
There are 4 products available within Azure CDN:
  1. Azure CDN Standard from Microsoft, which does not offer dynamic site acceleration (DSA) (cf. Azure Front Door Service)
  2. Azure CDN Standard from Akamai
  3. Azure CDN Standard from Verizon
  4. Azure CDN Premium from Verizon, for which caching is configured using a rules engine.
#### Import/Export service
Import/Export service allows the physical shipment of disks to Azure for import.
1. Procure 2.5-inch SATA or 3.5-inch HDD disks.
2. Install **Azure Import/Export tool** on the disks. This requires a Windows computer with .NET Framework and BitLocker. There are two versions: Version 1 is recommended for **blob storage**, and Version 2 is recommended for **Files storage**.
3. Prepare drives using the tool. The first session requires several parameters, including **destination storage account key**, **BitLocker key**, and log directory.
4. Create an import job through Azure portal.. This requires a Windows computer with .NET Framework and BitLocker.
#### File Sync
Azure File Sync communicates over TCP 443 over SSL, and **not** IPSec.
**Cloud tiering** is an optional feature inw hich frequently accsesed files are cached locally while all other files are **tiered** to Azure Files based on policy.\
File Sync terminology:
  - **Storage Sync Service** top-level Azure resource for Azure File Sync
  - **Sync group** defines sync topology for a set of files
## Backup
Azure Backup can backup both Azure VMs and on-premises Windows machines

Types of backup agents that can be used with **Azure Backup**
  - Microsoft Azure Recovery Services (MARS) agent
  - DPM protection agent
  - VMSnapshot extension

## Azure blades
Blade                                   | Option                | Topics
:---                                    | :---                  | :---
Alerts                                  | New alert rule        | Create Alerts
                                        | Manage alert rules    | View existing alert rules
Import/Export Jobs                      |                       | Import and export data 
Log Analytics                           | Create                | Configure a new Log Analytics workspace
Metrics                                 | 
Monitor                                 | Alerts                | View alerts, Create Alerts, Manage Alert rules
                                        | Metrics               | View and create charts using metrics
Storage account                         | Firewalls and Virtual Networks |  Storage Firewall, allowing access to virtual networks
                                        | Access keys           | Access storage name and key
Subscription                            | Access Control (IAM)  | Assign subscription administrator permissions, including classic and RBAC roles

## Glossary
Term                                    | Definition  
:---                                    | :---        
append blob                             | blob type optimized for append operations, with no support for modification of existing blob contents, most commonly used for log files [[1](#sources): 130]
Archive                                 | blob storage access tier designed for long-term storage of infrequently-used data that can tolerate several hours of retrieval latency, remaining in the Archive tier for at least 180 days.
async blob copy service                 | server-side based service that can copy files you specify from a source location to a destination in an Azure Storage account [[1](#sources): 124]
availability set                        | feature that offers redundancy for VMs by assigning each instance a fault domain and update domain [[1](#sources): 193]
availability zone                       | feature that offers redundancy for VMs by providing physical and logical separation between VM instances, which will have independent power sources, network, and cooling. [[1](#sources): 191]
Azure Activity Log                      | subscription level log that captures events from operational data to service health events for a subscription [[1](#sources): 119]
Application Insights                    | service that can provide **application metrics**, if enabled and if the applications have been instrumented (now integrated into **Azure Monitor**) [[1](#sources): 44]
Azure Automation                        | allows you to build **runbooks** that execute commands or scripts
Azure Backup                            | service that allows you to backup on-premises servers, cloud-based VMs, and virtualized workloads such as SQL Server and SharePoint to Microsoft Azure. [[1](#sources): 159]
Azure Backup Reports                    | provide data visualization from within Power BI from across Recovery Service vaults and Azure subscriptions to provide insight into backup activity [[1](#sources): 170]
Azure Backup Server                     | stand-alone service that is installed on a Windows Server operating system that stores backup data in a **Microsoft Azure Recovery Vault** [[1](#sources): 169, 271]
Azure Data Box                          | device that Microsoft will send to you that allows you to copy your data to it and then ship back to Microsoft for upload to Azure [[1](#sources): 129]
Azure Data Box Edge                     | edge device that can cache and process IoT data before uploading it to Azure [[F](#sources)]
Azure Dedicated Host                    | service that provides physical servers able to host Azure virtual machines dedicated to the customer [[8]]
Azure File Service                      | fully managed file share service that offers endpoints for **SMB** (**CIFS**) protocol [[1](#sources): 147]
Azure File Sync                         | extends Azure File Service to allow on-premises file server to be extended to Azure [[1](#sources): 152]
Azure File Sync agent                   | software that needs to be deployed on every server to be added to an **Azure File Sync** group [[1](#sources): 152]
Azure Functions                         | 
Azure Import and Export service         | allows you to ship data into or out of an Azure Storage account by physically shipping disks to an Azure datacenter [[1](#sources): 129]
Azure Key Vault                         | helps safeguard cryptographic keys and secrets used by cloud applications and services [[1](#sources): 114]
Azure Log Analytics (OMS) agent)        | agent required to be installed on a machine for it to report telemetry to Azure Log Analytics (previously known as **Microsoft Monitoring Agent**, now integrated into **Azure Monitor**)
Azure Monitor                           | "single pane of glass" to manage **metrics**, **logs**, and **alerts** from multiple subscriptions
Azure Network Performance Monitor (NPM) | network monitorign solution that offers three main services and a dashboard giving an overview of network status [[1](#sources): 368]
Azure Policy                            | service that can create, assign, and manage policies to enforce governance.
Azure Resource Manager                  | service that manages and deploys resources in an Azure subscription, providing consistent capabilities and results across various such as the Portal, PowerShell, Azure CLI, REST APIs, and client SDKs ![Azure Resource Manager](https://docs.microsoft.com/en-us/azure/azure-resource-manager/media/resource-group-overview/consistent-management-layer.png)
Azure Storage Explorer                  | cross-platform application designed to help you quickly manage one or more Azure storage accounts that supports all storage services and CosmosDB and Azure Data Lake Storage services
BlobCache                               | multi-tier caching technology used on Azure VMs with SSDs; uses a combination of the RAM on the VM and local SSD [[1](#sources): 201]
blob storage                            | used for large-scale storage of arbitrary data objects, such as media files, log files, or other objects [[1](#sources): 129]
block blob                              | blob type optimized for efficient uploads and downloads for video, image, and other general-purpose storage [[1](#sources): 130]
bring your own key (BYOK)               | act of importing keys to Azure Key Vault [[1](#sources)]
Cloudyn                                 | service requiring separate registration that can track resource cost for Azure resources and resource usage for AWS and Azure. [[1](#sources): 60]
Connection Monitor                      | a **Network Watcher** feature that provides ongoing connection monitoring between a VM or App Gateway and another endpoint [[1](#sources): 385]
Connection Troubleshoot                 | a **Network Watcher** feature that allows you to test connectivity between a VM or App Gateway and another endpoint [[1](#sources): 384]
container                               | subdivision of a storage account, in which blobs are stored; similar in concept to a hard drive in that they provide a storage space in which blobs can be organized in a directory structure [[1](#sources): 129]
Cool                                    | blob storage access tier optimized for storing large amounts of data that is infrequently accessed and stored for at least 30 days
Dependency Agent                        | one of the two agents required by **Service Map** [[1](#sources): 349]
Desired State Configuration (DSC)       | a common Windows PowerShell extension for configuration management [[1](#sources): 259]
endpoint                                | file servers and paths within the file server you want the sync group to sync with each other [[1](#sources)]
Enterprise Agreement 
ExpressRoute Monitor                    | one of the three **Network Performance Monitor** services that monitors end-to-end connectivity between on-premises network and Azure over ExpressRoute connections [[1](#sources): 369]
forced tunneling                        | practice of overriding the default route sending 0.0.0.0/0-bound traffic to the Internet for the purpose of routing that traffic to an on-premises network security appliance [[1](#sources): 301]
Geographically-redundant storage (GRS)  | Storage replication option that makes 3 local synchronous copies plus 3 additional asynchronous copies (typically within 15 minutes, but no SLA) to a second data center far away from the primary region
Hardware Security Modules (HSM)         | one of the ways keys in **Azure Key Vault** can be protected [[1](#sources)]
Hot                                     | blob storage access tier optimized for the frequent access of objects in the storage account
IP Flow Verify                          | a **Network Watcher** tool that provides a quick and easy way to test if a given network flow will be allowed into or out of a VM [[1](#sources): 376]
key rolling                             | regenerate one access key by switching applications to a second one before regenerating the first [[1](#sources): 114]
Kusto                                   | query language comparable to SQL used by Log Analytics. Kusto queries use the pipe character to separate commands, always begin with a scope, are case-sensitive, and generate read-only requests so log entries are only deleted based on retention policy. [[1](#sources): 53]
large-scale set                         | a **scale set** spanning more than one **placement group** (allowing it to exceed 100 instances) [[1](#sources): 223]
Locally-redundant storage (LRS)         | Storage replication option that makes 3 local synchronous (within a single datacenter) copies 
Log Analytics                           | facilitates collection, correlation, search, and action on log and performance data, organized in **workspaces** (now being called **Azure Monitor logs** [[1](#sources): 47-48]
Log Analytics workspace                 | where logs are collected and aggregated [[1](#sources): 48]
log                                     | numerical data or text [[1](#sources)]
Logic Apps
metrics                                 | numerical values output by resources and services within Azure [[1](#sources): 43]
Microsoft Azure Recovery Services (MARS) agent | stand-alone agent used to protect files and folders; one of the various backup agents that can be used with **Azure Backup** [[1](#sources): 162]
Microsoft Monitoring Agent (MMA)        | one of the two agents required by **Service Map** [[1](#sources): 349]
Network Security Group (NSG)            | allow you to control which network flows are permitted into and out of your virtual networks and virtual machines [[1](#sources): 338]
Network Topology                        | a **Network Watcher** view that provides a diagrammatic view of the resources in a virtual network as a quick and easy way to review network resources and manually check for misconfiguration [[1](#sources): 380]
Network Watcher                         | central hub for a wide range of network monitoring and diagnostic tools [[1](#sources): 375]
Next Hop                                | a **Network Watcher** view that provides a useful way to understand how a VM's outbound traffic is being directed [[1](#sources): 377]
Packet Captures                         | a **Network Watcher** tool that allows you to capture network packets entering or leaving VMs [[1](#sources): 378]
page blob                               | blob type optimized for random-access I/O, typically used to store VHD files when using unmanaged disks [[1](#sources): 130]
Performance Monitor                     | one of the three **Network Performance Monitor** services that monitors connectivity between various points in the network, both in Azure and on-premises; enables monitoring of packet loss and latency between endpoints [[1](#sources): 369]
placement group                         | construct containing a fault and upgrade domain, similar to **availability sets**, used in **scale sets** [[1](#sources): 222]
Read-access geographically redundant storage (RA-GRS) | Storage replication option that makes 3 local synchronous copies plus 3 additional asynchronous copies to a second data center far away from the primary region, which has only read-only access
Recovery Services vault                 | the single resource that is provisioned for either **Azure Backup** or **Azure Site Recovery** [[1](#sources): 160]
Resource                                | single service instance, which can be a virtual machine, a virtual network, a storage account, or any other Azure service [[1](#sources): 62]
resource                                | manageable item that is available through Azure, including virtual machines, storage accounts, web apps, databases, and virtual networks [[1](#sources):|]
resource group                          | logical group of resources, container that holds related resources for an Azure solution [[1](#sources): 63, [D](#sources)]
Resource group template                 | JSON file that allows you to declaratively describe a set of resources [[1](#sources): 100]
resource provider                       | service that supplies Azure resources (e.g. `Microsoft.Compute`, `Microsoft.Insights`, `Microsoft.Storage`) [[1](#sources), [D](#sources)]
role                                    | definition of what action is allowed or denied to a **security principal** [[1](#sources): 85]
security principal                      | entities with access to Azure resources, i.e. users, groups, and service identities [[1](#sources): 85]
Service Connectivity Monitor            | one of the three **Network Performance Monitor** services that monitors outbound connectivity from nodes on the network to any external service with an open TCP port [[1](#sources): 369]
Service Map                             | Log Analytics solution that helps you document network flows from a running application and provides rich reporting of dependencies and network flows; installs two agents on each server: **Microsoft Monitoring Agent** and **Dependency Agent** [[1](#sources): 349]
Shared Access Signature (SAS) token     | query string parameter appended to the full URI of a storage resource [[1](#sources): 118]
soft delete                             | Storage account feature that allows you to save and recover data when blobs or blob snapshots are deleted even in the event of an overwrite [[1](#sources): 135]
VMSnapshot                              | extension automatically deployed by the Azure fabric controller to VMs while configuring backups through Azure Backup [[1](#sources): 270]
VMSnapshotLinux                         | extension automatically deployed by the Azure fabric controller to VMs while configuring backups through Azure Backup [[1](#sources): 270]
VPN Troubleshoot                        | a **Network Watcher** feature that provides automated diagnostics of Azure VPN gateways and connections [[1](#sources): 381]
Zone-redundant storage (ZRS)            | Storage replication option that makes 3 synchronous copies across multiple availability zones; available for general-purpose v2 storage accounts at **Standard** performance tier only.
## Sources
