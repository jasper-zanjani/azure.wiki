- [Notes](#notes)
- [Tasks](#tasks)
  - [VM extension](#vm-extension)
      - [PowerShell](#powershell)
      - [Azure CLI](#azure-cli)
  - [IP Flow Verify](#ip-flow-verify)
      - [PowerShell](#powershell-1)
      - [Azure CLI](#azure-cli-1)
  - [Next Hop](#next-hop)
      - [PowerShell](#powershell-2)
      - [Azure CLI](#azure-cli-2)
  - [Packet Capture](#packet-capture)
      - [PowerShell](#powershell-3)
      - [Azure CLI](#azure-cli-3)
  - [Use Network Topology](#use-network-topology)
      - [PowerShell](#powershell-4)
      - [Azure CLI](#azure-cli-4)

# Notes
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
## Packet Capture
#### PowerShell
Get the Network Watcher resource
```powershell
$nw = Get-AzResource | Where ResourceType -eq "Microsoft.Network/networkWatchers" -and Location -eq "WestEurope"
$networkWatcher = Get-AzNetworkWatcher -Name $nw.Name -ResourceGroupName $nw.ResourceGroupName
```
Get the storage account to store the capture in
```powershell
$storageAccount = Get-AzStorageAccount -Name examref-storage -ResourceGroupName ExamRefRG
```
Set up filters
```powershell
$filter1 = New-AzPacketCaptureFilterConfig -Protocol TCP -RemoteIPAddress "1.1.1.1-255.255.255.255" -LocalIPAddress "10.0.0.3" -LocalPort "1-65535" -RemotePort "20;80;443"
$filter2 = New-AzPacketCaptureFilterConfig -Protocol UDP
```
Get the VM
```powershell
$vm = Get-AzVM ` -Name VM1 -ResourceGroupName ExamRefRG
```
Start the packet capture
```powershell
New-AzNetworkWatcherPacketCapture -NetworkWatcher $networkWatcher -TargetVirtualMachineId $vm.Id -PacketCaptureName "PacketCaptureTest" -StorageAccountId $storageAccount.id -TimeLimitInSeconds 60 -Filter $filter1, $filter2
```
Check packet capture status
```powershell
Get-AzNetworkWatcherPacketCapture -NetworkWatcher $networkWatcher -PacketCaptureName "PacketCaptureTest"
```
Stop packet capture
```powershell
Stop-AzNetworkWatcherPacketCapture -NetworkWatcher $networkWatcher -PacketCaptureName "PacketCaptureTest"
```
#### Azure CLI
Start packet capture
```sh
az network watcher packet-capture create --name PacketCaptureTest2 --resource-group ExamRefRG --vm VM1 --time-limit 300 --storage-account examref-storage `
  --filters '[ { 
    "protocol": "TCP", 
    "remoteIPAddress": "1.1.1.1-255.255.255.255",
    "localIPAddress":"10.0.0.3", 
    "remotePort":"20" } ]'
```
Get packet capture status
```sh
az network watcher packet-capture show-status --name PacketCaptureTest --location WestEurope
```
Stop packet capture
```sh
az network watcher packet-capture stop --name PacketCaptureTest --location WestEurope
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