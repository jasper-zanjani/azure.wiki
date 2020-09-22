
Azure methods of administering access to resources can be divided into **two** groups ([Azure AD roles](#azure-ad) has its own roles)
- [**Role-Based Access Controls (RBAC)**](#rabc) allow fine-grained access management
- [**Classic subscription administration roles**](#classic-subscription-administration-roles) include Account Administrator, Service Administrator, and Co-Administrator

## RBAC

RBAC roles are supported only by Azure Portal and the ARM APIs. 

![](img/rbac-scopes.png)

Access is applied to one of **four** levels of **scope**:
- **Management groups** help organizations to group many subscriptions
- **Subscriptions** organize access to Azure resources and determine how resource usage is reported, billed, and paid for. Each subscription can have a different billing and payment arrangement, which allows different offices, departments, and projects to manage their own expenses.
- **Resource groups** are containers that hold related resources for an Azure solution.
- Resources

For example, a policy applied to a subscription is said to be at the "subscription scope". Policy can also be applied to Management Groups, which is an additional scope above subscription. In this way, several subscriptions can inherit a single policy through a Management Group.

There is a built-in role named **Resource Policy Contributor**, which includes access to most Policy operations and should be considered privileged.

RBAC roles can be used to grant rights to 2 types of principals:
  1. **User principal**: identity associated with a user or group of users.
  2. **Service principal**: identity associated with an application.


RBAC roles can also be applied to a subscription through **Management Groups**, which represent the recommended practice for ensuring consistent application of tenant-wide security. Management groups form a hierarchy where each child inherits policy from its single parent while having additional controls. There is a single Management Group at the root of the hierarchy, associated with the Azure AD tenant (which is associated, in turn, with a subscription) that cannot be moved or deleted. 

### RBAC roles
There are more than **seventy** built-in RBAC roles, of which **four** are considered foundational:
- **Owner** has full access to all resources and **can** delegate access. Service Administrator and Co-Administrators are assigned this role at the subscription scope.
- **Contributor** can create and manage all resources, but **cannot** delegate access.
- **Reader** can view resources.
- **User Access Administrator** only manages user access to resources.

#### User Access Administrator
This role grants the following permissions at the subscription scope, which are necessary to assign a user administrative access at the subscription scope: <sup>[?](https://docs.microsoft.com/en-us/learn/modules/manage-subscription-access-azure-rbac/3-elevate-your-access-user-access-admin)</sup>
- `Microsoft.Authorization/roleAssignments/write`
- `Microsoft.Authorization/roleAssignments/delete` 

## [Azure AD](Azure-AD)
Azure AD has its own set of roles which apply to Azure AD resources and which are distinct from those of Azure [RBAC](#rbac).
- **Global Administrator** can manage access to administrative features in AAD and can grant administrator roles to other users. An AAD Global Administrator **can also temporarily elevate their own access to the Azure RBAC role of User Access Administrator manage all Azure subscriptions and management groups**. Whoever signs up for the directory is automatically assigned this role.


## Classic
Classic subscription administrators have full access to a subcription. They can access resources through Azure Portal, ARM APIs (PowerShell and CLI), and classic deployment model APIs. By default, the account that is used to sign up for a subscription is automatically set as both **Account Administrator** and **Service Administrator**. There can only be one Account Administrator per account and only 1 Service Administrator per subscription. **Co-Administrators** have the same access as Service Administrators, and there can be 200 of them per subscription, but cannot change the association of subscriptions to directories.

Current assignments for classic admins can be seen in the **Properties blade** of a subscription in Azure Portal. Co-Administrator assignments can be added by opening the **Access Control (IAM)** blade of a subscription, then clicking the **Add co-administrator** button.