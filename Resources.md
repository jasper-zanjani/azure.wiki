- [Notes](#notes)
  - [Resource groups](#resource-groups)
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

# Notes
- App Service SSL certificates need to be deleted from each App Service before moving it to a new resource group.
- VNet peering has to be disabled before moving a VNet, and a VNet can **only** be moved within the same subscription.

## Resource groups
A **resource group** is a container that holds related resources for an Azure solution.
- A resource may only be contained within a single resource group. 
- A resource group may not contain another resource group. 
- Resources from different resource groups can interact with one another. 
- Resource groups can be used to scope both access control and policy. 
- Finally, a resource group is created in a location, which specifies where its metadata is stored. 


# Tasks
- :point_right: [Manage Azure Resource Manager resource groups by using Azure PowerShell](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-powershell)
- :point_right: [Manage Azure Resource Manager resource groups by using Azure CLI](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-cli)

## Create
#### PowerShell
```powershell
New-AzResourceGroup -Name rg -Location westus
```
#### Azure CLI
```sh
az group create --name rg --location westus
```
## Read
#### PowerShell
```powershell
Get-AzResourceGroup

# Just one
Get-AzResourceGroup -Name rg
```
#### Azure CLI
```sh
az group list

# Just one
az group show --name rg
```
## Delete
#### PowerShell
```powershell
Remove-AzResourceGroup -Name $resourceGroup
```
#### Azure CLI
```sh
az group delete --name $resourceGroup
```