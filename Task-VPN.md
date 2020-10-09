## Azure CLI
Create Local Network Gateway
```bash
az network local-gateway create --gateway-ip-address 53.50.123.195 --name LocalNetGW --resource-group ExamRefRG --local-address-prefixes 10.5.0.0/16
```
Create VPN connection
```bash
az network vpn-connection create --name OnPremConnection --resource-group ExamRefRG --vnet-gateway1 VPNGW1 --location WestEurope --shared-key abc123 --local-gateway2 LocalNetGW
```
## PowerShell
Create local network gateway
```powershell
$localnw = New-AzLocalNetworkGateway -Name LocalNetGW -ResourceGroupName ExamRefRG -Location "West Europe" -GatewayIpAddress "53.50.123.195" -AddressPrefix "10.5.0.0/16" 
```
Get VPN gateway
```powershell
$gateway = Get-AzVirtualNetworkGateway -Name VPNGW1 -ResourceGroupName ExamRefRG
```
Create the connection
```powershell
$conn = New-AzVirtualNetworkGatewayConnection -Name OnPremConnection -ResourceGroupName ExamRefRG -Location 'West Europe' -VirtualNetworkGateway1 $gateway -LocalNetworkGateway2 $localnw -ConnectionType IPsec -SharedKey "abc123"
```