- [Configure resource quotas](#configure-resource-quotas)
  - [Portal](#portal)
  - [PowerShell](#powershell)
# Configure resource quotas
## Portal
To view resource quotas for a subscription, go to the subscription in Azure Portal and open the **Usage + quotas** blade. From there you can select resources and then click the **Request Increase** button.
## PowerShell
View current usage of vCPU quotas
```powershell
Get-AzVMUsage
```
View current usage of storage service
```powershell
Get-AzStorageUsage
``` 