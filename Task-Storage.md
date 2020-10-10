- [Create a storage account](#create-a-storage-account)
  - [Portal](#portal)
  - [PowerShell](#powershell)
  - [Azure CLI](#azure-cli)
- [Create an Azure File Share](#create-an-azure-file-share)
  - [Portal](#portal-1)
  - [PowerShell](#powershell-1)
  - [Azure CLI](#azure-cli-1)
- [Create a storage account and container for logs](#create-a-storage-account-and-container-for-logs)
  - [PowerShell](#powershell-2)
- [Change access tier](#change-access-tier)
  - [PowerShell](#powershell-3)

# Create a storage account
## Portal
Click **Create a resouce**, then **Storage**, then **Storage account**. Choose a **globally** unique name for the account, containing lower-case characters and digits only.
## PowerShell
```powershell
New-AzStorageAccount -ResourceGroupName ExamRefRG -Name mystorage112300 -SkuName Standard_LRS -Location WestUS -Kind StorageV2 -AccessTier Hot
```
## Azure CLI
```bash
az storage account create --name $accountName --resource-group $resourceGroup -location $location --sku $sku
```
# Create an Azure File Share
## Portal
1. Open a standard Azure storage account (not premium)
2. **Files**
3. **+ File Share** button

## PowerShell
```powershell
# Get key of storage account
$storageKey = Get-AzStorageAccountKey -ResourceGroupName $rgName -Name $storageAccount 
# Get context from storage key
$context = New-AzStorageContext -StorageAccountName $storageAccount -StorageAccountKey $storageKey.Value[0]
# Create the file share with the context
New-AzStorageShare -Name $shareName -Context $context
```
## Azure CLI
Create an Azure File Share (CLI)
```powershell
# Get the connection string associated with the account
constring=$(az storage account show-connection-string -n $storageAccountName)
# Create the file share with the connection string
az storage share create --name $shareName --quota 2048 --connection-string $constring
```

# Create a storage account and container for logs
## PowerShell
```powershell
$sa = New-AzStorageAccount -Name examrefstorage -SKU Standard_LRS -ResourceGroupName ExamRefRG -Location WestEurope
Set-AzCurrentStorageAccount -ResourceGroupName $sa.ResourceGroupName -Name $sa.StorageAccountName
$sc = New-AzureStorageContainer -Name logs
```
# Change access tier
## PowerShell
```powershell
Set-AzStorageAccount -ResourceGroupName RG -Name $accountName -AccessTier Cool -Force
```
# Ensure App Services, backup vault, and event hub have access to a storage account
## PowerShell
```powershell
Get-AzVirtualNetwork -ResourceGroupName RG01 -Name VNET01 |
Set-AzVirtualNetworkSubnetConfig -NAme VSUBNET01 -AddressPrefix 10.0.0.0/24 -ServiceEndpoint Microsoft.Storage |
Set-AzVirtualNetwork

$subnet = Get-AzVirtualNetwork -ResourceGroupName RG01 -Name VNET01 |
Get-AzVirtualNetworkSubnetConfig -Name VSUBNET01
Add-AzStorageAccountNetworkRule -ResourceGroupName VNET01 -Name Storage01 -VirtualNetworkResourceId $subnet.Id
Update-AzStorageAccountNetworkRuleSet -ResourceGroupName RG01 -Name STORAGE01 -Bypass Azure.Services
```
# Renew storage account keys
p. 114
## PowerShell
```powershell
New-AzStorageAccountKey
```
## Azure CLI
```sh
az storage account keys renew
```

# Troubleshoot Azure File Sync
Several procedures to be used when Azure File Sync is having issues

Collect logs to troubleshoot issues with Azure File Sync agent installation
```
StorageSyncAgent.msi /l*v AFSInstaller.log
```

Remove the server from registered sync group
Error message "This server is already registered during registration"
```powershell
Import-Module "C:\Program Files\Azure\StorageSyncAgent\StorageSync.Management.ServerCmdlets.dll"
Reset-StorageSyncServer
```