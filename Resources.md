- [Notes](#notes)
  - [Resource groups](#resource-groups)
  - [Resource providers](#resource-providers)
  - [Locks](#locks)
- [Tasks](#tasks)
    - [Register provider](#register-provider)
    - [Move resources](#move-resources)
    - [Create lock](#create-lock)
- [Sources](#sources)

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
The **`type`** is composed of a [**resource provider**](Services) which is associated with a particular Azure Service, followed by a slash and the resource type (plural): i.e. `Microsoft.Storage/storageAccounts`.

- Microsoft.Network
  - [Microsoft.Network/NetworkWatchers](Network-Watcher)
  - Microsoft.Network/publicIPAddresses
- Microsoft.Storage
  - Microsoft.Storage/storageAccounts
- Microsoft.Web
  - Microsoft.Web/sites

## Locks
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
### Register provider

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
### Create lock

```powershell
New-AzResourceLock -ResourceGroupName $rg -ResourceName $r -LockLevel CanNotDelete -ResourceType Microsoft.Web/sites -LockName LockSite
```
Resource group
```powershell
New-AzResourceLock -LockName LockGroup -LockLevel CanNotDelete -ResourceGroupName $rg
```

```sh
az lock create --resource-group $rg --resource-name $r --lock-type CanNotDelete --resource-type Microsoft.Web/sites --name LockSite
```
Resource group
```sh
az lock create --name LockGroup --lock-type CanNotDelete --resource-group $rg
```
Display lock
```powershell
Get-AzResourceLock -ResourceName $r -ResourceType Microsoft.Web/sites -ResourceGroupName $rg
```
```sh
az lock list --resource-group $rg --resource-name $r --namespace Microsoft.Web --resource-type sites --parent ""
```
Delete lock
```powershell
$lockId = (Get-AzResourceLock -ResourceGroupName $rg -ResourceName $r -ResourceType Microsoft.Web/sites).LockId

Remove-AzResourceLock -LockId $lockId
```
```sh
lockid=$(az lock show --name LockSite --resource-group $rg --resource-type Microsoft.Web/sites --resource-name $r --output tsv --query id)
az lock delete --ids $lockid
```
# Sources
- [Manage Azure Resource Manager resource groups by using Azure PowerShell](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-powershell)
- [Manage Azure Resource Manager resource groups by using Azure CLI](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-cli)
- [Resource providers](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/azure-services-resource-providers)
- [Lock resources to prevent unexpected changes](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
- AZ-103: [<code>1.3</code>](AZ-103#13-manage-resource-groups "Manage resource groups"), p. 76