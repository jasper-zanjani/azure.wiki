- [Notes](#notes)
- [Tasks](#tasks)
  - [Create DNS zones and records](#create-dns-zones-and-records)
      - [PowerShell](#powershell)
      - [Azure CLI](#azure-cli)
  - [Configure custom DNS settings](#configure-custom-dns-settings)
      - [PowerShell](#powershell-1)
      - [Azure CLI](#azure-cli-1)

# Notes
Azure DNS supports private zones, which provide name resolution for VMs on a VNet and between VNets without having to create a custom DNS solution.

# Tasks
## Create DNS zones and records
#### PowerShell
Create a DNS zone
```powershell
New-AzDnsZone -Name examref.com -ResourceGroupName ExamRefRG
```
Create a record set containing a single record
```powershell
New-AzDnsRecordSet -Name www -RecordType A -ZoneName examref.com -ResourceGroupName ExamRefRG -Ttl 3600 -DnsRecords (New-AzDnsRecordConfig -IPv4Address "1.2.3.4")
```
Create a record set at the zone apex containing multiple records
```powershell
$records = @()
$records += New-AzDnsRecordConfig -IPv4Address "1.2.3.4"
$records += New-AzDnsRecordConfig -IPv4Address "5.6.7.8"
New-AzDnsRecordSet -Name "@" -RecordType A -ZoneName examref.com -ResourceGroupName ExamRefRG -Ttl 3600 -DnsRecords $records
```
Add a new record to and remove an existing record from an existing record set
```powershell
$recordset = Get-AzDnsRecordSet -Name www -RecordType A -ZoneName examref.com -ResourceGroupName ExamRefRG
Add-AzdnsRecordConfig -RecordSet $recordset -IPv4Address "5.6.7.8"
Remove-AzDnsRecordConfig -RecordSet $recordset -IPv4Address "1.2.3.4"
Set-AzDnsRecordSet -RecordSet $recordset
```
View records
```powershell
Get-AzDnsRecordSet -ZoneName examref.com -ResourceGroupName ExamRefRG
```
#### Azure CLI
Create a DNS zone
```bash
az network dns zone create --name examref.com --resource-group ExamRefRG
```
Create an empty record set of type A
```bash
az network dns record-set a create --name www --zone-name examref.com --resource-group ExamRefRG --ttl 3600
```
Add A records to the above record set
```bash
az network dns record-set a add-record --record-set-name www --zone-name examref.com --resource-group ExamRefRG --ipv4-address 1.2.3.4
az network dns record-set a add-record --record-set-name www --zone-name examref.com --resource-group ExamRefRG --ipv4-address 5.6.7.8
```
Remove an A record from the record set
```bash
az network dns record-set a remove-record --record-set-name www --zone-name examref.com --resource-group ExamRefRG --ipv4-address 1.2.3.4
```
View records
```bash
az network dns record-set list --zone-name examref.com --resource-group ExamRefRG -o table 
```

## Configure custom DNS settings
#### PowerShell
Create a virtual network with custom DNS settings
```powershell
New-AzVirtualNetwork -Name VNet1 -ResourceGroupName ExamRefRG -Location "North Europe" -AddressPrefix 10.1.0.0/16 -DNSServer 10.0.0.4,10.0.0.5 -Subnet (New-AzVirtualNetworkSubnetConfig -Name Default -AddressPrefix 10.1.0.0/24)
```
Modify the DNS server configuration of an existing VNET
```powershell
$vnet = Get-AzVirtualNetwork -Name VNet1 -ResourceGroupName ExamRefRG
$vnet.DhcpOptions.DnsServers.Clear()
$vnet.DhcpOptions.DnsServers.Add("10.10.200.1")
$vnet.DhcpOptions.DnsServers.Add("10.10.200.2")
Set-AzVirtualNetwork -VirtualNetwork $vnet
```
Restart the VMs in the VNet to pick up the DNS change
```powershell
$vm = Get-AzVM -Name VNet1-VM -ResourceGroupName ExamRefRG
Restart-AzVM -ID $vm.Id
```
Update the DNS settings on a NIC
```powershell
$nic = Get-AzNetworkInterface -Name VM1-NIC -ResourceGroupName ExamRefRG
$nic.DnsSettings.DnsServers.Clear()
$nic.DnsSettings.DnsServers.Add("8.8.8.8")
$nic.DnsSettings.DnsServers.Add("8.8.4.4")
```
Commit the DNS change, causing the VM to restart
```powershell
Set-AzNetworkInterface -NetworkInterface $nic
```
#### Azure CLI
Create a virtual network with custom DNS settings
```bash
az network vnet create --name VNet1 --resource-group ExamRefRG --address-prefixes 10.0.0.0/16 --dns-servers 8.8.8.8 8.8.4.4
```
Set custom DNS servers on a VNet
```bash
az network vnet update --name VNet1 --resource-group ExamRefRG --dns-servers 10.0.0.254
```
Remove custom DNS servers from a VNET
```bash
az network vnet update --name VNet1 --resource-group ExamRefRG --remove DHCPOptions.DNSServers
```
Set custom DNS servers on a NIC
```bash
az network nic update --name VM1-NIC --resource-group ExamRefRG --dns-servers 8.8.8.8 8.8.4.4
```