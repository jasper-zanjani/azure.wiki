AZ-103 | AZ-104 | Topic | Sources
:--- | :--- | :--- | :---
[<code>1.4</code>](AZ-103#14-manage-rbac "Manage RBAC") | [<code>1.2</code>](AZ-104#12-manage-rbac "Manage RBAC") | [RBAC](RBAC) | AZ-103 p. 97

- [Create](#create)
  - [Portal](#portal)
  - [PowerShell](#powershell)
  - [Azure CLI](#azure-cli)
- [Remove](#remove)
  - [Portal](#portal-1)
  - [PowerShell](#powershell-1)
  - [Azure CLI](#azure-cli-1)
- [Configure cost center quotas and tagging](#configure-cost-center-quotas-and-tagging)
  - [PowerShell](#powershell-2)
  - [Azure CLI](#azure-cli-2)
- [Elevate permissions](#elevate-permissions)
  - [Portal](#portal-2)

# Create
Assign the Owner role to a user at the subscription scope <sup>[?](https://docs.microsoft.com/en-us/learn/modules/manage-subscription-access-azure-rbac/3-elevate-your-access-user-access-admin)</sup>
## Portal

Assign a role to a user
- Navigate to resource group > Access Control (IAM) > Role Assignments tab > Add > Add Role Assignment
- Open Subscription > Access Control (IAM) > Add Role Assignment> select a Role > Select target principal

Remove a role assignment
- 

1. **Access control (AIM)** pane > **Add** > **Add role assignment**
2. Select a role in the **Role** dropdown and a user in the **Select** field. Then **Save**

![](img/add-role.png)
## PowerShell
```powershell
New-AzRoleAssignment -SignInName rbacuser@example.com -RoleDefinitionName "Owner" `
    -Scope "/subscriptions/<subscriptionID>"
```
## Azure CLI
```sh
az role assignment create --assignee rbacuser@example.com --role "Owner" --subscription <subscription_name_or_id>
```
# Remove
## Portal
Navigate to resource group > **Access Control (IAM)** > **Role Assignments** tab > Select one or more security principals > **Remove**
## PowerShell
```powershell
Remove-AzRoleAssignment -SignInName $u -ResourceGroupName $rg -RoleDefinitionName "Virtual Machine Contributor" 
```
Azure AD group
```powershell
$g = Get-AzADGroup -SearchString "Cloud Admins"
Remove-AzRoleAssignment -ObjectId $g.Id -ResourceGroupName $rg -RoleDefinitionName "Virtual Machine Contributor" 
```
## Azure CLI
```sh
az role assignment delete --assignee $u --resource-group $rg --role "Virtual Machine Contributor" 
```
Azure AD group
```sh
g=$(az ad group list --query "[?displayName=='Cloud Admins'].objectId" -o tsv)
az role assignment delete --role "Virtual Machine Contributor" -–assignee-object-id $g --resource-group $rg
```

# Configure cost center quotas and tagging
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

# Elevate permissions
For [Azure AD](Azure-AD) Global Administrators who want to temporarily elevate permissions 
## Portal
1. Sign into Azure portal as an Azure AD Global Administrator.<sup>[?](https://docs.microsoft.com/en-us/learn/modules/manage-subscription-access-azure-rbac/4-exercise-elevate-permissions)</sup>
2. Navigate to **Azure Active Directory** > **Properties**. At the bottom of the page, under "Access management for Azure resources" click **Yes** then **Save**.
![](img/aad-elevate.png)
3. Sign out and sign in again.
4. [Assign roles](Assign-roles)
5. Revoke elevated access by returning to **Azure Active Directory** > **Properties** and selecting **No** under "Access management for Azure resources".