Assign the Owner role to a user at the subscription scope <sup>[?](https://docs.microsoft.com/en-us/learn/modules/manage-subscription-access-azure-rbac/3-elevate-your-access-user-access-admin)</sup>
## Azure PowerShell
```powershell
New-AzRoleAssignment `
    -SignInName rbacuser@example.com `
    -RoleDefinitionName "Owner" `
    -Scope "/subscriptions/<subscriptionID>"
```
## Azure CLI
```sh
az role assignment create \
    --assignee rbacuser@example.com \
    --role "Owner" \
    --subscription <subscription_name_or_id>
```
## Azure Portal
1. **Access control (AIM)** pane > **Add** > **Add role assignment**
2. Select a role in the **Role** dropdown and a user in the **Select** field. Then **Save**

![](../img/add-role.png)