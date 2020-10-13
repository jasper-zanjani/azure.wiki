- [Notes](#notes)
- [Tasks](#tasks)
  - [VM extension](#vm-extension)
      - [PowerShell](#powershell)
      - [Azure CLI](#azure-cli)
  - [Packet Capture](#packet-capture)
    - [Create](#create)
      - [PowerShell](#powershell-1)
      - [Azure CLI](#azure-cli-1)
    - [Check status](#check-status)
      - [PowerShell](#powershell-2)
      - [Azure CLI](#azure-cli-2)
    - [Stop](#stop)
      - [PowerShell](#powershell-3)
      - [Azure CLI](#azure-cli-3)
  - [IP Flow Verify](#ip-flow-verify)
      - [PowerShell](#powershell-4)
      - [Azure CLI](#azure-cli-4)
  - [Next Hop](#next-hop)
      - [PowerShell](#powershell-5)
      - [Azure CLI](#azure-cli-5)
  - [Use Network Topology](#use-network-topology)
      - [PowerShell](#powershell-6)
      - [Azure CLI](#azure-cli-6)

# Notes
Network Watcher appears like a normal resource in a resource group, but it is deployed as a single instance per Azure region.

Network Watcher monitoring and diagnostic tools:
- [IP Flow Verify](Task-Network-Watcher#ip-flow-verify)
- [Next Hop](Task-Network-Watcher#next-hop)
- [Packet Capture](Task-Network-Watcher#packet-capture)
- [Network Topology](Task-Network-Watcher#network-topology)

# Tasks
## VM extension
#### PowerShell
```powershell
Set-AzVMExtension -ResourceGroupName ExamRefRG -Location "West Europe" -VMName VM1 -Name networkWatcherAgent -Publisher Microsoft.Azure.NetworkWatcher -Type NetworkWatcherAgentWindows -TypeHandlerVersion 1.4
```
#### Azure CLI
```sh
az vm extension set --vm-name VM1 --resource-group ExamRefRG --publisher Microsoft.Azure.NetworkWatcher --version 1.4 --name NetworkWatcherAgentWindows --extension-instance-name NetworkWatcherAgent
```
## Packet Capture
### Create
#### PowerShell
Get the Network Watcher resource
```powershell
$nw = Get-AzResource | Where ResourceType -eq "Microsoft.Network/networkWatchers" -and Location -eq "WestEurope"
$networkWatcher = Get-AzNetworkWatcher -Name $nw.Name -ResourceGroupName $nw.ResourceGroupName
$storageAccount = Get-AzStorageAccount -Name examref-storage -ResourceGroupName ExamRefRG

$filter1 = New-AzPacketCaptureFilterConfig -Protocol TCP -RemoteIPAddress "1.1.1.1-255.255.255.255" -LocalIPAddress "10.0.0.3" -LocalPort "1-65535" -RemotePort "20;80;443"
$filter2 = New-AzPacketCaptureFilterConfig -Protocol UDP
$vm = Get-AzVM ` -Name VM1 -ResourceGroupName ExamRefRG

New-AzNetworkWatcherPacketCapture -NetworkWatcher $networkWatcher -TargetVirtualMachineId $vm.Id -PacketCaptureName "PacketCaptureTest" -StorageAccountId $storageAccount.id -TimeLimitInSeconds 60 -Filter $filter1, $filter2
```
#### Azure CLI
Start packet capture
```sh
filter='[ { "protocol": "TCP", "remoteIPAddress": "1.1.1.1-255.255.255.255", "localIPAddress":"10.0.0.3", "remotePort":"20" } ]'
az network watcher packet-capture create --name PacketCaptureTest2 --resource-group ExamRefRG --vm VM1 --time-limit 300 --storage-account examref-storage --filters $filter
```
### Check status
#### PowerShell
```powershell
Get-AzNetworkWatcherPacketCapture -NetworkWatcher $networkWatcher -PacketCaptureName "PacketCaptureTest"
```
#### Azure CLI
```sh
az network watcher packet-capture show-status --name PacketCaptureTest --location WestEurope
```
### Stop
#### PowerShell
```powershell
Stop-AzNetworkWatcherPacketCapture -NetworkWatcher $networkWatcher -PacketCaptureName "PacketCaptureTest"
```
#### Azure CLI
Stop packet capture
```sh
az network watcher packet-capture stop --name PacketCaptureTest --location WestEurope
```
## IP Flow Verify
#### PowerShell
```powershell
Test-AzNetworkWatcherIPFlow
```
#### Azure CLI
```sh
az network watcher test-ip-flow
```
## Next Hop
#### PowerShell
```powershell
Get-AzNetworkWatcherNextHop
```
#### Azure CLI
```sh
az network watcher show-next-hop
```
## Use Network Topology
#### PowerShell
```powershell
Get-AzNetworkWatcherTopology
```
#### Azure CLI
```sh
az network watcher show-topology
```