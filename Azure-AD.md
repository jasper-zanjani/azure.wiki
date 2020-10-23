:point_right: [Azure Active Directory](https://azure.microsoft.com/en-us/services/active-directory/)

- AZ-103: [<code>5.1</code>](AZ-103#51-manage-azure-ad "Manage Azure AD") [<code>5.2</code>](AZ-103#52-manage-azure-ad-objects "Manage Azure AD objects")
- AZ-104: [<code>1.1</code>](AZ-104#11-manage-azure-ad-objects "Manage Azure AD objects")

Azure AD has its own set of roles which apply to Azure AD resources and which are distinct from those of Azure [RBAC](#rbac).
- **Global Administrator** can manage access to administrative features in AAD and can grant administrator roles to other users. An AAD Global Administrator **can also temporarily elevate their own access to the Azure RBAC role of User Access Administrator manage all Azure subscriptions and management groups**. Whoever signs up for the directory is automatically assigned this role.

In order to make sure AD users can change their password either locally or in the cloud, Azure AD has to be upgraded to **Premium**.
**Enterprise State Roaming** allows users to securely synchronize user settings and application settings to Azure.