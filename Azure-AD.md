- [Notes](#notes)
  - [Password writeback](#password-writeback)
  - [B2B](#b2b)
- [Tasks](#tasks)
    - [Bulk adding members](#bulk-adding-members)
    - [Add guest user](#add-guest-user)
    - [Enable MFA](#enable-mfa)

- AZ-103: [<code>5.1</code>](AZ-103#51-manage-azure-ad "Manage Azure AD") [<code>5.2</code>](AZ-103#52-manage-azure-ad-objects "Manage Azure AD objects")
- AZ-104: [<code>1.1</code>](AZ-104#11-manage-azure-ad-objects "Manage Azure AD objects")

# Notes
Azure AD has its own set of roles which apply to Azure AD resources and which are distinct from those of Azure [RBAC](#rbac).
- **Global Administrator** can manage access to administrative features in AAD and can grant administrator roles to other users. An AAD Global Administrator **can also temporarily elevate their own access to the Azure RBAC role of User Access Administrator manage all Azure subscriptions and management groups**. Whoever signs up for the directory is automatically assigned this role.

## Password writeback
In order to make sure AD users can change their password either locally or in the cloud, Azure AD has to be upgraded to **Premium**.
**Enterprise State Roaming** allows users to securely synchronize user settings and application settings to Azure.

## B2B
**Business-to-business (B2B)** collaboration allows you to invite **guest users** into your own ([What is guest user access in Azure Active Directory B2B?](https://docs.microsoft.com/en-us/azure/active-directory/external-identities/what-is-b2b))

# Tasks
### [Bulk adding members](https://docs.microsoft.com/en-us/azure/active-directory/enterprise-users/groups-bulk-import-members)

Import members by first navigating to the group to which they will be added, then importing from a CSV. A template is available.

![](img/az-ad.jpg)
![](img/az-ad-import-1.jpg)
![](img/az-ad-import-2.jpg)
![](img/az-ad-import-3.jpg)
![](img/az-ad-import-5.jpg)

### Add guest user
The only information really needed is an email.

![](img/az-ad.jpg)
![](img/az-ad-guest.jpg)

### Enable MFA
Sources:
- [Tutorial: Secure user sign-in events with Azure Multi-Factor Authentication](https://docs.microsoft.com/en-in/azure/active-directory/authentication/tutorial-enable-azure-mfa)


![](img/az-ad.jpg)

![](img/az-ad-security.jpg)

![](img/az-ad-security-conditional-access.jpg)