# Cost center quotas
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

# Create a budget
## Portal
To create a budget, open **Cost Management + Billing**, then **Subscriptions**, select a subscription, then click **Budgets**. Then click **+ Add**, which produces a Create budget blade. The created budget can be seen in the **Budgets** blade. PowerShell commands used with budgets:
- `Get-AzResourceGroup` retrieve Resource Group object
- `Set-AzResourceGroup` apply a tag to a resource group with **no preexisting tags**
- `.Tags` method that retrieves Tag collection from a resource group
- `.Add()` method used to add tags to a resource group that **already has** tags.

