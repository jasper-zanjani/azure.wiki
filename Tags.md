- [Notes](#notes)
- [Tasks](#tasks)
  - [List tags](#list-tags)
      - [PowerShell](#powershell)
      - [Azure CLI](#azure-cli)
  - [List by tag](#list-by-tag)
      - [PowerShell](#powershell-1)
      - [Azure CLI](#azure-cli-1)
  - [Apply tags to resource, overwriting](#apply-tags-to-resource-overwriting)
      - [PowerShell](#powershell-2)
      - [Azure CLI](#azure-cli-2)
  - [Apply tags to resource without overwriting](#apply-tags-to-resource-without-overwriting)
      - [PowerShell](#powershell-3)
      - [Azure CLI](#azure-cli-3)
  - [Remove tags](#remove-tags)
      - [PowerShell](#powershell-4)

# Notes
:point_right: [Use tags to organize your Azure resources and management hierarchy](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)

Tags are case-insensitive key-value pairs used to organize Azure resources.

# Tasks
The Az.Resources module offers the new commands `New-AzTag` and `Update-AzTag` since version 1.12.0. :point_right: [Use tags to organize your Azure resources and management hierarchy](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources)
## List tags
#### PowerShell
```powershell
$r = Get-AzResource -Name r -ResourceGroup rg
Get-AzTag -ResourceId $r.id
```
Resource Group
```powershell
$rg = Get-AzResourceGroup -Name rg
Get-AzTag -ResourceId $rg.ResourceId
```
Subscription
```powershell
$s = (Get-AzSubscription -SubscriptionName "Example Subscription").Id
Get-AzTag -ResourceId "/subscriptions/$s"
```
#### Azure CLI
```sh
az resource show -n r -g rg --resource-type "Microsoft.Network/virtualNetworks" --query tags
```
Resource group
```sh
az group show -n rg --query tags
```
## List by tag
#### PowerShell
```powershell
(Get-AzResource -Tag @{ CostCode="1001"}).Name
```
Providing only tag name, with no value
```powershell
(Get-AzResource -TagName CostCode).Name
```
Resource group
```powershell
(Get-AzResourceGroup -Tag @{ CostCode="1001" }).ResourceGroupName
```
#### Azure CLI
```sh
az resource list --tag Dept=Finance
```
Resource group
```sh
az group list --tag CostCode=1001
```
## Apply tags to resource, overwriting
#### PowerShell
```powershell
$tags = @{"Dept"="Finance"; "Status"="Normal"}
New-AzTag -ResourceId $resource.id -Tag $tags
```
```powershell
Set-AzResource -ResourceId $r.ResourceId -Tag @{ CostCode="1001"; Environment="Production" } -Force
```
Resource group
```powershell
Set-AzResourceGroup -Name rg -Tag @{CostCode=1001; Environment=Production}
```
#### Azure CLI
```sh
az resource tag --tags 'Dept=IT' 'Environment=Test' -g examplegroup -n examplevnet --resource-type "Microsoft.Network/virtualNetworks"
```
Resource group
```sh
az group update -n examplegroup --tags 'Environment=Test' 'Dept=IT'
```
```sh
az group update -n rg --set tags.Environment=Production tags.CostCode=1001
```
## Apply tags to resource without overwriting
#### PowerShell
```powershell
$r = Get-AzResource -ResourceName hrvm1 -ResourceGroupName rg
$r.Tags.Add("Owner", "user@contoso.com")
Set-AzResource -Tag $r.Tags -ResourceId $r.ResourceId -Force
```
Resource group
```powershell
$tags = @{"Dept"="Finance"; "Status"="Normal"}
$rg = Get-AzResourceGroup -Name demoGroup
New-AzTag -ResourceId $rg.ResourceId -tag $tags
```
```powershell
$tags = (Get-AzResourceGroup -Name rg).Tags
$tags.Add("Owner", "user@contoso.com")
Set-AzResourceGroup -Tag $tags -Name rg
```
#### Azure CLI
```sh
jsonrtag=$(az group show -n rg --query tags)
rt=$(echo $jsonrtag | tr -d '"{},' | sed 's/: /=/g')
az group update -n rg --tags $rt Owner=user@contoso.com
```
## Remove tags
#### PowerShell
Specific tags
```powershell
$tags = @{"Project"="ECommerce"; "Team"="Web"}
Update-AzTag -ResourceId $resource.id -Tag $tags -Operation Delete
```
Remove all tags
```powershell
$s = (Get-AzSubscription -SubscriptionName "Example Subscription").Id
Remove-AzTag -ResourceId "/subscriptions/$s"
```
```powershell
Set-AzResourceGroup -Tag @{} -Name rg
```