# Configure user-defined routes
## Azure CLI
Create route table
```bash
az network route-table create --name RouteTable1 --resource-group ExamRefRG 
```
Add route to route table
```bash
az network route-table route create --name Route1 --route-table-name RouteTable1 --resource-group ExamRefRG --address-prefix 10.3.0.0/16 --next-hop-type VirtualAppliance --next-hop-ip-address 10.2.20.4
```
Associate route table with subnet
```bash
az network vnet subnet update --name defualt --vnet-name Vnet1 --resource-group ExamRefRG --route-table RouteTable1
```
Get effective routes for NIC
```bash
az network nic show-effective-route-table --name VM1-NIC --resource-group ExamRefRG
```