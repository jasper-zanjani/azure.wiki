### Configure cost center quotas
Budgets can be viewed and administered in the **Cost Management + Billing** blade. Users must be at least Reader to a subscription to view, and Contributor to create and manage, budgets. Specialized roles that grant access to Cost Management include
  - **Cost Management contributor**
  - **Cost Management reader**
To create a budget, open **Cost Management + Billing**, then **Subscriptions**, select a subscription, then click **Budgets**. Then click **+ Add**, which produces a Create budget blade. The created budget can be seen in the **Budgets** blade. PowerShell commands used with budgets:
  - `Get-AzResourceGroup` retrieve Resource Group object
  - `Set-AzResourceGroup` apply a tag to a resource group with **no preexisting tags**
  - `.Tags` method that retrieves Tag collection from a resource group
  - `.Add()` method used to add tags to a resource group that **already has** tags.

### 1.1c: Configure Azure subscription policies
**Azure Policy** is a service that can create, assign, and manage policies to enforce governance. Policy definitions, authored in JSON, implement policy by describing desired behavior for Azure resources when they are created or updated.\
To implement policy, a **policy definition** is created first, then a **policy assignment** assigns it to a scope. Policy definitions can be packaged together using **initiative definitions** and applied to a scope using **initiative assignments**
Comparison of Azure Policy and RBAC roles:
  - **RBAC roles** 
    - Control individual user and group access at specific scopes
    - Deny by default, allow explicitly
  - **Azure Policy** 
    - Allows environment to be governed for all users at a specific scope.
    - Allow by default, deny explicitly\
Azure Policy definition schema elements:
  - `mode`: which resources are scoped
    - `all`: both resource groups and all resources (default for policies defined in Portal)
    - `indexed`: only resource types that support tags and location (not all of them do)
  - `policyRule`
    - `if` block defines one or more conditions with logical operators
      - `field`: `type` represents type of resource being created based on the resource provider it belongs to
    - `then`: action to be taken
      - `effect` can have several values
        - `deny` generate an event in the activity log and fail the request
        - `audit` generate a warning event in the activity log but do not fail the request
        - `append` adds defined set of fields to the request
        - `auditifnotexists` enables auditing if a resource doesn't exist
        - `deployifnotexists` deploy a resource if it doesn't already exist
        - `disabled` don't evaluate resources for compliance to policy
      - `details`
  - `parameters`: make policy definitions reusable
    - name: i.e. `listOfAllowedSKUs`
      - `type` can be `string` or `array`
      - `metadata` is used by the Portal to display information for parameters; includes sub-properties `displayName`, `description`, and optionally `strongType`. `strongType` will produce a context menu of selections available populated by resources matching the value (i.e. if `vmSKUs` is the value it will produce a list of VMs when applying the policy)
      - `defaultValue`
      - `allowedValues`
## Portal
Create a policy definition (Portal)
**All Services** > **Policy** > **Definitions** blade. Both builtin and custom policies can be managed here.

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
## PowerShell
Create a policy definition
```powershell
New-AzPolicyDefinition
  -Name 'appendEnvironmentTag'
  -DisplayName 'Append Environment TAg'
  -Policy 'AppendDefaultTag.json'
  -Parameter 'AppendDefaultTagParams.json'
```
```powershell
$scope = '/subscriptions/$subscriptionID'
$policyparam = '{
  "tagName" : {
    "value": "Environment" },
  "tagValue": {
    "value" : "Production" } }'
$assignment = New-AzPolicyAssignment
  -Name 'append-environment-tag'
  -DisplayName 'Append Environment Tag'
  -Scope $scope 
  -PolicyDefinition $definition
  -PolicyParameter $policyparam
```
Remove policy assignment and definition
```powershell
Remove-AzPolicyAssignment -Id $assignment.ResourceId
Remove-AzPolicyDefinition -Id $definition.ResourceId
```