AZ-103 | AZ-104 | Topics
:--- | :--- | :---
[<code>1.3</code>](Azure-exams#13-manage-resource-groups "Manage resource groups") | - | [Resource groups](Resources#resource-groups)

# Tag
## PowerShell
Tag a resource group with no existing tags
```powershell
Set-AzResourceGroup -Name hrgroup -Tag @{CostCode=1001; Environment=Production}
```
Tag a resource group with existing tags
```powershell
$tags = (Get-AzResourceGroup -Name hrgroup).Tags
$tags.Add("Owner", "user@contoso.com")
Set-AzResourceGroup -Tag $tags -Name hrgroup
```
Tag a resource with no existing tags
```powershell
$r = Get-AzResource -ResourceName hrvm1 -ResourceGroupName hrgroup
Set-AzResource -Tag @{ CostCode="1001"; Environment="Production" } -ResourceId $r.ResourceId -Force
```
Tag a resource with existing tags
```powershell
$r = Get-AzResource -ResourceName hrvm1 -ResourceGroupName hrgroup
$r.Tags.Add("Owner", "user@contoso.com")
Set-AzResource -Tag $r.Tags -ResourceId $r.ResourceId -Force
```
Remove tags from a resource group
```powershell
Set-AzResourceGroup -Tag @{} -Name hrgroup
```
Retrieve resource groups with a specific tag
```powershell
(Get-AzResourceGroup -Tag @{ Owner="user@contoso.com" }).ResourceGroupName
```
Retrieve resources with a specific tag
```powershell
(Get-AzResource -Tag @{ Owner="user@contoso.com"}).Name
```
Retrieve resources based on a tag name but no value
```powershell
(Get-AzResource -TagName CostCode).Name
```
# Delete
## PowerShell
```powershell
Remove-AzResourceGroup -Name $resourceGroup
```
## Azure CLI
```sh
az group delete --name $resourceGroup
```