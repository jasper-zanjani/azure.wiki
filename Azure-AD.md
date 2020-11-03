- [Notes](#notes)
  - [Password](#password)
  - [B2B](#b2b)
- [Tasks](#tasks)
    - [Add guest user](#add-guest-user)
    - [Add users in bulk](#add-users-in-bulk)
    - [Licenses](#licenses)
    - [Enable MFA](#enable-mfa)
    - [Add custom domain name](#add-custom-domain-name)

- AZ-103: [<code>5.1</code>](AZ-103#51-manage-azure-ad "Manage Azure AD") [<code>5.2</code>](AZ-103#52-manage-azure-ad-objects "Manage Azure AD objects")
- AZ-104: [<code>1.1</code>](AZ-104#11-manage-azure-ad-objects "Manage Azure AD objects")

# Notes
Azure AD has its own set of roles which apply to Azure AD resources and which are distinct from those of Azure [RBAC](#rbac).
- **Global Administrator** can manage access to administrative features in AAD and can grant administrator roles to other users. An AAD Global Administrator **can also temporarily elevate their own access to the Azure RBAC role of User Access Administrator manage all Azure subscriptions and management groups**. Whoever signs up for the directory is automatically assigned this role.

## Password
In order to make sure AD users can change their password either locally or in the cloud, Azure AD has to be upgraded to **Premium**. **Enterprise State Roaming** allows users to securely synchronize user settings and application settings to Azure.

**Self-Service Password Reset (SSPR)** is supported for all users. SSPR registration can be configured by group or for all domain users, but **not** individual users.

## B2B
**Business-to-business (B2B)** collaboration allows you to invite **guest users** into your own ([What is guest user access in Azure Active Directory B2B?](https://docs.microsoft.com/en-us/azure/active-directory/external-identities/what-is-b2b))

# Tasks
### Add guest user
Sources:
- [Portal](https://docs.microsoft.com/en-us/azure/active-directory/external-identities/b2b-quickstart-add-guest-users-portal#add-a-new-guest-user-in-azure-ad)
- [PowerShell](https://docs.microsoft.com/en-us/powershell/module/azuread/new-azureadmsinvitation?view=azureadps-2.0)

The only information really needed is an email.

![](img/az-ad.jpg)
![](img/az-ad-guest.jpg)

```powershell
New-AzureADMSInvitation -InvitedUserEmailAddress someexternaluser@externaldomain.com -SendInvitationMessage $True -InviteRedirectUrl "http://myapps.onmicrosoft.com"
```

### Add users in bulk
Sources:
- [Bulk create users in Azure Active Directory](https://docs.microsoft.com/en-us/azure/active-directory/enterprise-users/users-bulk-add)
- [Bulk add group members in Azure Active Directory](https://docs.microsoft.com/en-us/azure/active-directory/enterprise-users/groups-bulk-import-members)

Import members by first navigating to the group to which they will be added, then importing from a CSV. A template is available.

![](img/az-ad.jpg)
![](img/az-ad-import-1.jpg)
![](img/az-ad-import-2.jpg)
![](img/az-ad-import-3.jpg)
![](img/az-ad-import-5.jpg)

### Licenses
Sources
- [Assign or remove licenses in the Azure Active Directory Portal](https://docs.microsoft.com/en-us/azure/active-directory/fundamentals/license-users-groups)
- [Configure Microsoft 365 user account properties with PowerShell](https://docs.microsoft.com/en-us/microsoft-365/enterprise/configure-user-account-properties-with-microsoft-365-powershell?view=o365-worldwide)

Note: The user to be licensed must first have a **Usage location** set.
![](img/az-ad.jpg)
![](img/az-ad-users.jpg)
![](img/az-ad-users-usage-location-1.jpg)
![](img/az-ad-users-usage-location-2.jpg)
![](img/az-ad-users-usage-location-3.jpg)

Use the ISO 3166-1 A2 two-letter country or region code to set this value in PowerShell
```powershell
Set-AzureADUser -UsageLocation 'US'
```
![](img/az-ad.jpg)
![](img/az-ad-licenses.jpg)
![](img/az-ad-licenses-all-products.jpg)
![](img/az-ad-licenses-all-products-1.jpg)
![](img/az-ad-licenses-all-products-2.jpg)
![](img/az-ad-licenses-all-products-3.jpg)

### Enable MFA
Sources:
- [Tutorial: Secure user sign-in events with Azure Multi-Factor Authentication](https://docs.microsoft.com/en-in/azure/active-directory/authentication/tutorial-enable-azure-mfa)

Create a **Conditional Access policy** to enforce MFA with specified users.

![](img/az-ad.jpg)
![](img/az-ad-security.jpg)
![](img/az-ad-cap-0.jpg)
![](img/az-ad-cap-1.jpg)
![](img/az-ad-cap-2.jpg)
![](img/az-ad-cap-3.jpg)
![](img/az-ad-cap-4.jpg)

### Add custom domain name
AZ-103: 410
![](img/az-ad-domain-name.jpg)