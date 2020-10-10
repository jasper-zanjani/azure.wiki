AZ-103 | AZ-104 | Topic | Sources
:--- | :--- | :--- | :---
[<code>1.3</code>](AZ-103#13-manage-resource-groups "Manage resource groups") | - | [Locks](Locks) | [Lock resources to prevent unexpected changes](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)

- [List](#list)
  - [PowerShell](#powershell)
  - [Azure CLI](#azure-cli)
- [Create](#create)
  - [PowerShell](#powershell-1)
  - [Azure CLI](#azure-cli-1)
- [Delete](#delete)
  - [PowerShell](#powershell-2)
  - [Azure CLI](#azure-cli-2)

# List
## PowerShell
```powershell
Get-AzResourceLock -ResourceName $r -ResourceType Microsoft.Web/sites -ResourceGroupName $rg
```
## Azure CLI
```sh
az lock list --resource-group $rg --resource-name $r --namespace Microsoft.Web --resource-type sites --parent ""
```
# Create
## PowerShell
```powershell
New-AzResourceLock -ResourceGroupName $rg -ResourceName $r -LockLevel CanNotDelete -ResourceType Microsoft.Web/sites -LockName LockSite
```
Resource group
```powershell
New-AzResourceLock -LockName LockGroup -LockLevel CanNotDelete -ResourceGroupName $rg
```
## Azure CLI
```sh
az lock create --resource-group $rg --resource-name $r --lock-type CanNotDelete --resource-type Microsoft.Web/sites --name LockSite
```
Resource group
```sh
az lock create --name LockGroup --lock-type CanNotDelete --resource-group $rg
```

# Delete
## PowerShell
```powershell
$lockId = (Get-AzResourceLock -ResourceGroupName $rg -ResourceName $r -ResourceType Microsoft.Web/sites).LockId
Remove-AzResourceLock -LockId $lockId
```
## Azure CLI
```sh
lockid=$(az lock show --name LockSite --resource-group $rg --resource-type Microsoft.Web/sites --resource-name $r --output tsv --query id)
az lock delete --ids $lockid
```