:point_right: [Manage Azure Resource Manager resource groups by using Azure PowerShell](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-powershell)

:point_right: [Manage Azure Resource Manager resource groups by using Azure CLI](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-cli)

- [Create](#create)
  - [PowerShell](#powershell)
  - [Azure CLI](#azure-cli)
- [Read](#read)
  - [PowerShell](#powershell-1)
  - [Azure CLI](#azure-cli-1)
- [Delete](#delete)
  - [PowerShell](#powershell-2)
  - [Azure CLI](#azure-cli-2)


# Create
## PowerShell
```powershell
New-AzResourceGroup -Name rg -Location westus
```
## Azure CLI
```sh
az group create --name rg --location westus
```
# Read
## PowerShell
```powershell
Get-AzResourceGroup

# Just one
Get-AzResourceGroup -Name rg
```
## Azure CLI
```sh
az group list

# Just one
az group show --name rg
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