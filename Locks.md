- [Notes](#notes)
- [Tasks](#tasks)
  - [Create](#create)
      - [PowerShell](#powershell)
      - [Azure CLI](#azure-cli)
  - [Read](#read)
      - [PowerShell](#powershell-1)
      - [Azure CLI](#azure-cli-1)
  - [Delete](#delete)
      - [PowerShell](#powershell-2)
      - [Azure CLI](#azure-cli-2)

:point_right: [Lock resources to prevent unexpected changes](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)

:point_right: AZ-103 p. 76
- AZ-103: [<code>1.3</code>](AZ-103#13-manage-resource-groups "Manage resource groups")

# Notes
Azure **resource locks** are used to apply restrictions across **all users and roles** and can be applied at subscription, resource group, or resource scopes. 
- **CanNotDelete**
- **ReadOnly** effectively restricts all authorized users to the permissions granted by the [**Reader**](RBAC#roles) role
  - Storage account keys of a locked storage account cannot be listed because the list keys operation is handled through a POST request
  - Visual Studio Server Explorer will not be able to display files for a locked App Service resource, because that interaction requires write access
  - VMs in a locked resource group will not be able to be started or restarted, because those operations require a POST request

All child resources of the scope at which a lock is applied inherit the lock. A CanNotDelete lock applied to a DNS A record would also prevent the deletion of the DNS zone that the record resides in, as well as the resource group the zone resides in.

Of the [builtin roles](RBAC#roles), only two have access to the `Microsoft.Authorization/*` or `Microsoft.Authorization/locks/*` actions required to create or delete locks:
- Owner
- User Access Administrator

Resource locks apply to the management plane of Azure, specifically operations sent to https://management.azure.com

Managed applications create two resource groups to implement locks:
- One resource group to contain an overview of the service, which isn't locked
- Another resource group containing the infrastructure for the service, which is locked


# Tasks
## Create
#### PowerShell
```powershell
New-AzResourceLock -ResourceGroupName $rg -ResourceName $r -LockLevel CanNotDelete -ResourceType Microsoft.Web/sites -LockName LockSite
```
Resource group
```powershell
New-AzResourceLock -LockName LockGroup -LockLevel CanNotDelete -ResourceGroupName $rg
```
#### Azure CLI
```sh
az lock create --resource-group $rg --resource-name $r --lock-type CanNotDelete --resource-type Microsoft.Web/sites --name LockSite
```
Resource group
```sh
az lock create --name LockGroup --lock-type CanNotDelete --resource-group $rg
```
## Read
#### PowerShell
```powershell
Get-AzResourceLock -ResourceName $r -ResourceType Microsoft.Web/sites -ResourceGroupName $rg
```
#### Azure CLI
```sh
az lock list --resource-group $rg --resource-name $r --namespace Microsoft.Web --resource-type sites --parent ""
```
## Delete
#### PowerShell
```powershell
$lockId = (Get-AzResourceLock -ResourceGroupName $rg -ResourceName $r -ResourceType Microsoft.Web/sites).LockId
Remove-AzResourceLock -LockId $lockId
```
#### Azure CLI
```sh
lockid=$(az lock show --name LockSite --resource-group $rg --resource-type Microsoft.Web/sites --resource-name $r --output tsv --query id)
az lock delete --ids $lockid
```