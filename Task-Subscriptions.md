- [Configure resource quotas](#configure-resource-quotas)
  - [Portal](#portal)
  - [PowerShell](#powershell)
- [Configure Azure subscription policies](#configure-azure-subscription-policies)
  - [Portal](#portal-1)
  - [PowerShell](#powershell-1)
  - [Azure CLI](#azure-cli)

AZ-103 | AZ-104 | Topics
:--- | :---  | :---
[<code>1.1</code>](AZ-103#11-manage-azure-subscriptions "Manage Azure subscriptions") | [<code>1.3</code>](AZ-104#13-manage-subscriptions-and-governance "Manage subscriptions and governance") | [Subscriptions](Subscriptions)

# Configure resource quotas
## Portal
To view resource quotas for a subscription, go to the subscription in Azure Portal and open the **Usage + quotas** blade. From there you can select resources and then click the **Request Increase** button.
## PowerShell
View current usage of vCPU quotas
```powershell
Get-AzVMUsage
```
View current usage of storage service
```powershell
Get-AzStorageUsage
```
# Configure Azure subscription policies
## Portal
Create a policy definition (Portal)
- (All Services) > Policy > Definitions: Both builtin and custom policies can be managed here.
## PowerShell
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
## Azure CLI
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
