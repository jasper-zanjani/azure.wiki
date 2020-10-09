# Delete a resource group
AZ-103 | AZ-104 | Tasks
:--- | :--- | :---
[<code>1.3</code>](Azure-exams#13-manage-resource-groups "Manage resource groups") | - | [Task](Task-Delete-RG)

## PowerShell
```powershell
Remove-AzResourceGroup -Name $resourceGroup
```
## Azure CLI
```sh
az group delete --name $resourceGroup
```