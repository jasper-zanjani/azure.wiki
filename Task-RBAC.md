AZ-103 | AZ-104 | Topic
:--- | :--- | :---
[<code>1.4</code>](AZ-103#14-manage-rbac "Manage RBAC") | [<code>1.2</code>](AZ-104#12-manage-rbac "Manage RBAC") | [RBAC](RBAC)

- [Portal](#portal)
- [PowerShell](#powershell)
- [Azure CLI](#azure-cli)

## Portal
Assign a role to a user
- Navigate to resource group > **Access Control (IAM)** > **Role Assignments** tab > **Add** > **Add Role Assignment**
- Open **Subscription** > **Access Control (IAM)** > **Add Role Assignment**> select a **Role** > Select **target principal**

Remove a role assignment
- Navigate to resource group > **Access Control (IAM)** > **Role Assignments** tab > Select one or more security principals > **Remove**

### 1.1b: Configure cost center quotas and tagging
There are 2 types of quota that apply to subscriptions:
1. **Resource quotas** trigger alarms when resource creation and consumption hit a threshold. These are not to be confused with **resource limits** which can stop resources from being created, whereas quotas can not.
2. **Spending quotas** trigger alarms when spending has reached a thresthold.

These are facilitated through the use of tags, which allow categorization of resource groups and resources. 
- Tag **names** have a limit of 512 characters (128 characters for storage accounts) 
- Tag **values** have a limit of 256 characters. 
- Resources and resource groups are limited to **15** tags. 
- VMs cannot exceed 2048 characters for all tag names and values combined. 

## PowerShell
Retrieve the definition of a role
```powershell
Get-AzRoleDefinition -Name "Virtual Machine Contributor" | ConvertTo-Json
```
Retrieve operations that support `DataActions` and `NotDataActions`
```powershell
Get-AzProviderOperation * |? { $_.IsDataAction -eq $true }
```
List roles available for assignment
```powershell
Get-AzRoleDefinition | Where-Object { $_.IsCustom -eq $true }
```
Grant a user RBAC rights
```powershell
New-AzRoleAssignment -SignInName "cloudadmin@opsgility.onmicrosoft.com" -RoleDefinitionName "Virtual Machine Contributor" -ResourceGroupName ExamRefRG
```
Grant a group RBAC rights
```powershell
$group = Get-AzADGroup -SearchString "Cloud Admins"
New-AzRoleAssignment -ObjectId $group.Id -RoleDefinitionName "Virtual Machine Contributor" -ResourceGroupName ExamRefRG
```
Remove RBAC assignments from a user
```powershell
Remove-AzRoleAssignment -SignInName "cloudadmin@opsgility.onmicrosoft.com" -RoleDefinitionName "Virtual Machine Contributor" -ResourceGroupName ExamRefRG
```
Remove RBAC assignments from a group
```powershell
$group = Get-AzADGRoup -SearchString "Cloud Admins"
Remove-AzRoleAssignment -ObjectId $group.Id -RoleDefinitionName "Virtual Machine Contributor" -ResourceGroupName ExamRefRG
```

## Azure CLI
Retrieve the definition of a role
```bash
az role definition list -n "Virtual Machine Contributor"
```
List custom roles available for assignment
```bash
az role definition list --custom-role-only -o table
```
View all role assignments in a subscription
```bash
az role assignment list --all
```
Remove RBAC assignments from a user
```bash
az role assignment delete --role "Virtual Machine Contributor" --assignee "cloudadmin@opsgility.onmicrosoft.com" --resource-group ExamRefRG
```
Remove RBAC assignments from a group
```bash
groupid=$(az ad group list --query "[?displayName=='CloudAdmins'].objectId" -o tsv)
az role assignment delete --role "Virtual Machine Contributor" --assignee-object-id $groupid --resource-group ExamRefRG
```
Grant a user RBAC rights
```bash
az role assignment create --assignee "cloudadmin@opsgility.onmicrosoft.com" --role "Virtual Machine Contributor" --resource-group ExamRefRG
```
Grant a group RBAC rights
```bash
groupid=$(az ad group list --query "[?displayName=='Cloud Admins'].objectId" -o tsv)
az role assignment create --role "Virtual Machine Contributor" --assignee-object-id $groupid --resource-group ExamRefRG
```
