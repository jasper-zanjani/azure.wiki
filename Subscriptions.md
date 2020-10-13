- [Notes](#notes)
  - [Cost center quotas](#cost-center-quotas)
- [Tasks](#tasks)
  - [Create a budget](#create-a-budget)
      - [Portal](#portal)
  - [Configure resource quotas](#configure-resource-quotas)
      - [Portal](#portal-1)
      - [PowerShell](#powershell)
  - [Configure Azure subscription policies](#configure-azure-subscription-policies)
      - [Portal](#portal-2)
      - [PowerShell](#powershell-1)
      - [Azure CLI](#azure-cli)

- AZ-103: [<code>1.1</code>](AZ-103#11-manage-azure-subscriptions "Manage Azure subscriptions")
- AZ-104: [<code>1.3</code>](AZ-104#13-manage-subscriptions-and-governance "Manage subscriptions and governance")


# Notes
## Cost center quotas
There are 2 types of quota that apply to subscriptions:
1. **Resource quotas** trigger alarms when resource creation and consumption hit a threshold. These are not to be confused with **resource limits** which can stop resources from being created, whereas quotas can not.
2. **Spending quotas** trigger alarms when spending has reached a thresthold.

These are facilitated through the use of tags, which allow categorization of resource groups and resources. 
- Tag **names** have a limit of 512 characters (128 characters for storage accounts) 
- Tag **values** have a limit of 256 characters. 
- Resources and resource groups are limited to **15** tags. 
- VMs cannot exceed 2048 characters for all tag names and values combined. 

Budgets can be viewed and administered in the **Cost Management + Billing** blade. Users must be at least [**Reader**](RBAC#roles) to a subscription to view, and Contributor to create and manage, budgets. Specialized roles that grant access to Cost Management include
- **Cost Management contributor**
- **Cost Management reader**


# Tasks
## Create a budget
#### Portal
To create a budget, open **Cost Management + Billing**, then **Subscriptions**, select a subscription, then click **Budgets**. Then click **+ Add**, which produces a Create budget blade. The created budget can be seen in the **Budgets** blade. PowerShell commands used with budgets:
- `Get-AzResourceGroup` retrieve Resource Group object
- `Set-AzResourceGroup` apply a tag to a resource group with **no preexisting tags**
- `.Tags` method that retrieves Tag collection from a resource group
- `.Add()` method used to add tags to a resource group that **already has** tags.

## Configure resource quotas
#### Portal
To view resource quotas for a subscription, go to the subscription in Azure Portal and open the **Usage + quotas** blade. From there you can select resources and then click the **Request Increase** button.
#### PowerShell
View current usage of vCPU quotas
```powershell
Get-AzVMUsage
```
View current usage of storage service
```powershell
Get-AzStorageUsage
```
## Configure Azure subscription policies
#### Portal
Create a policy definition (Portal)
- (All Services) > Policy > Definitions: Both builtin and custom policies can be managed here.
#### PowerShell
Create a policy definition
```powershell
New-AzPolicyDefinition -Name 'appendEnvironmentTag' -DisplayName 'Append Environment Tag' -Policy 'AppendDefaultTag.json' -Parameter 'AppendDefaultTagParams.json'
```
```powershell
$scope = '/subscriptions/$subscriptionID'
$policyparam = '{
  "tagName" : {
    "value": "Environment" },
  "tagValue": {
    "value" : "Production" } }'
$assignment = New-AzPolicyAssignment -Name 'append-environment-tag' -DisplayName 'Append Environment Tag' -Scope $scope -PolicyDefinition $definition -PolicyParameter $policyparam
```
Remove policy assignment and definition
```powershell
Remove-AzPolicyAssignment -Id $assignment.ResourceId
Remove-AzPolicyDefinition -Id $definition.ResourceId
```
#### Azure CLI
Register resource provider in subscription
```bash
az provider register --namespace 'Microsoft.PolicyInsights'
```
Define a policy
```bash
az policy definition create --name 'allowedVMs' --description 'Only allow virtual machines in the defined SKUs' --mode ALL --rules '{...}' --params '{...}'
```
Apply policy to a scope
```bash
az policy assignment create --policy allowedVMs --name 'deny-non-compliant-vms' --scope '/subscriptions/<Subscription ID>' -p
```
Delete policy assignment
```bash
az policy assignment delete --name deny-non-compliant-vms
```
