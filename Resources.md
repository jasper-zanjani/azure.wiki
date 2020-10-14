- [Notes](#notes)
  - [Resource groups](#resource-groups)
  - [Resource providers](#resource-providers)
- [Tasks](#tasks)
  - [Resource groups](#resource-groups-1)
    - [Create](#create)
      - [PowerShell](#powershell)
      - [Azure CLI](#azure-cli)
    - [Read](#read)
      - [PowerShell](#powershell-1)
      - [Azure CLI](#azure-cli-1)
    - [Delete](#delete)
      - [PowerShell](#powershell-2)
      - [Azure CLI](#azure-cli-2)
  - [Provider](#provider)
    - [Register](#register)
      - [Azure CLI](#azure-cli-3)
  - [Resources](#resources)
    - [Move](#move)
      - [PowerShell](#powershell-3)
      - [Azure CLI](#azure-cli-4)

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

## Resource providers
The **`type`** is composed of a [**resource provider**](Services) which is associated with a particular Azure Service, followed by a slash and the resource type (plural): i.e. `Microsoft.Storage/storageAccounts`. <sup>[?](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/azure-services-resource-providers)</sup>

Resource provider   | types
:---                | :---
`Microsoft.Network` | <ul><li>[`networkWatchers`](Network-Watcher)<li>`publicIPAddresses`</li></ul>
`Microsoft.Storage` | `storageAccounts`
`Microsoft.Web`     | `sites`

# Tasks
- :point_right: [Manage Azure Resource Manager resource groups by using Azure PowerShell](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-powershell)
- :point_right: [Manage Azure Resource Manager resource groups by using Azure CLI](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-cli)

## Resource groups
### Create

```powershell
New-AzResourceGroup -Name rg -Location westus
```

```sh
az group create --name rg --location westus
```
### Read

```powershell
Get-AzResourceGroup

# Just one
Get-AzResourceGroup -Name rg
```

```sh
az group list

# Just one
az group show --name rg
```
### Delete

```powershell
Remove-AzResourceGroup -Name $resourceGroup
```

```sh
az group delete --name $resourceGroup
```
## Provider
### Register

Register resource provider in subscription
```sh
az provider register --namespace 'Microsoft.PolicyInsights'
```
## Resources
### Move
:point_right: [Move resources to a new resource group or subscription](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription)
- Some services have limitations or requirements when moving resources between groups (:point_right: [Move operation support for resources](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/move-support-resources))
- Source and destination subscriptions must be within the same AAD tenant
- Destination subscription must be registered for the resource provider of the resource being moved
- Account moving the resources must have at least the following permissions:
  - Microsoft.Resources/subscriptions/resourceGroups/moveResources/action
  - Microsoft.Resources/subscriptions/resourceGroups/write


```powershell
$webapp = Get-AzResource -ResourceGroupName OldRG -ResourceName ExampleSite
$plan = Get-AzResource -ResourceGroupName OldRG -ResourceName ExamplePlan

Move-AzResource -DestinationResourceGroupName NewRG -ResourceId $webapp.ResourceId, $plan.ResourceId
```

```sh
webapp=$(az resource show -g OldRG -n ExampleSite --resource-type "Microsoft.Web/sites" --query id --output tsv)
plan=$(az resource show -g OldRG -n ExamplePlan --resource-type "Microsoft.Web/serverfarms" --query id --output tsv)

az resource move --destination-group newgroup --ids $webapp $plan
```