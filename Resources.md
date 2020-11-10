- [Notes](#notes)
  - [Resource groups](#resource-groups)
  - [Resource providers](#resource-providers)
- [Tasks](#tasks)
    - [Register Provider](#register-provider)
    - [Move resources](#move-resources)

# Notes
Sources: 
- [Manage Azure Resource Manager resource groups by using Azure PowerShell](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-powershell)
- [Manage Azure Resource Manager resource groups by using Azure CLI](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-cli)
- [Resource providers](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/azure-services-resource-providers)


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
The **`type`** is composed of a [**resource provider**](Services) which is associated with a particular Azure Service, followed by a slash and the resource type (plural): i.e. `Microsoft.Storage/storageAccounts`.

- Microsoft.Network
  - [Microsoft.Network/NetworkWatchers](Network-Watcher)
  - Microsoft.Network/publicIPAddresses
- Microsoft.Storage
  - Microsoft.Storage/storageAccounts
- Microsoft.Web
  - Microsoft.Web/sites

# Tasks
### Register Provider

Register resource provider in subscription
```sh
az provider register --namespace 'Microsoft.PolicyInsights'
```
### Move resources
Sources:
- [Move resources to a new resource group or subscription](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/move-resource-group-and-subscription)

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