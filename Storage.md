- [Notes](#notes)
  - [Performance tiers](#performance-tiers)
  - [Account kinds](#account-kinds)
  - [Replication options](#replication-options)
  - [Blobs](#blobs)
  - [Access tiers](#access-tiers)
      - [2.1a.04:](#21a04)
    - [2.1b: Configure network access to the storage account](#21b-configure-network-access-to-the-storage-account)
      - [2.1b.01:](#21b01)
  - [Keys](#keys)
      - [2.1c.01:](#21c01)
      - [2.1c.02:](#21c02)
      - [2.1c.03:](#21c03)
      - [2.1c.04:](#21c04)
      - [2.1c.05:](#21c05)
      - [2.1c.06:](#21c06)
      - [2.1c.07:](#21c07)
      - [2.1c.08:](#21c08)
      - [2.1c.09:](#21c09)
    - [2.1d: Generate a shared access signature](#21d-generate-a-shared-access-signature)
      - [2.1d.01:](#21d01)
      - [2.1d.02:](#21d02)
    - [2.1e: Monitor activity log by using Log Analytics](#21e-monitor-activity-log-by-using-log-analytics)
      - [2.1e.01:](#21e01)
    - [2.1f: Implement Azure Storage replication](#21f-implement-azure-storage-replication)
      - [2.1f.01:](#21f01)
      - [2.1f.02:](#21f02)
      - [2.1f.03:](#21f03)
      - [2.1f.04:](#21f04)
      - [2.1f.05:](#21f05)
      - [2.1f.06:](#21f06)
    - [2.2: Import and export](#22-import-and-export)
    - [2.2a: Configure and use Azure blob storage](#22a-configure-and-use-azure-blob-storage)
      - [2.2a.01:](#22a01)
      - [2.2a.02:](#22a02)
      - [2.2a.03:](#22a03)
      - [2.2a.04:](#22a04)
      - [2.2a.05:](#22a05)
    - [2.2b: Create export from Azure job](#22b-create-export-from-azure-job)
      - [2.2b.01:](#22b01)
    - [2.2c: Create import into Azure job](#22c-create-import-into-azure-job)
      - [2.2c.01:](#22c01)
      - [2.2c.02:](#22c02)
    - [2.2d: Use Azure Data Box](#22d-use-azure-data-box)
    - [2.2e: Configure Azure content delivery network (CDN) endpoints](#22e-configure-azure-content-delivery-network-cdn-endpoints)
      - [2.2e.01:](#22e01)
      - [2.2e.02:](#22e02)
      - [2.2e.03:](#22e03)
    - [2.3: Configure Azure files](#23-configure-azure-files)
    - [2.3a: Using Azure File Service](#23a-using-azure-file-service)
      - [2.3a.01:](#23a01)
      - [2.3a.04:](#23a04)
      - [2.3a.05:](#23a05)
      - [2.3a.06:](#23a06)
      - [2.3a.07:](#23a07)
      - [2.3a.08:](#23a08)
    - [2.3b: Create Azure File Sync service](#23b-create-azure-file-sync-service)
      - [2.3b.01:](#23b01)
    - [2.3c: Create Azure sync group](#23c-create-azure-sync-group)
      - [2.3c.01:](#23c01)
      - [2.3c.02:](#23c02)
- [Tasks](#tasks)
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
  - [Ensure App Services, backup vault, and event hub have access to a storage account](#ensure-app-services-backup-vault-and-event-hub-have-access-to-a-storage-account)
      - [PowerShell](#powershell-4)
  - [Renew storage account keys](#renew-storage-account-keys)
      - [PowerShell](#powershell-5)
      - [Azure CLI](#azure-cli-2)
  - [Troubleshoot Azure File Sync](#troubleshoot-azure-file-sync)
      - [PowerShell](#powershell-6)

# Notes
- AZ-103: [<code>2.1</code>](AZ-103#21-create-and-configure-storage-accounts "Create and configure storage accounts") 
- AZ-104: [<code>2.1</code>](AZ-104#21-manage-storage-accounts "Manage storage accounts")

4 storage services provided within each storage account:
1. **Blobs** provides a highly scalable service for storing arbitrary data objects, such as text or binary data
2. **Tables** provides a NoSQL-style store for storing structured data. Tables in Azure storage do not require a fixed schema, thus different entries in the same table can have different fields
3. **Queues** provides reliable message queueing between application components
4. **Files** provides managed file shares that can be used by VMs or on-premises servers

Options that must be selected when creating a storage account:
- [Performance tier](#performance-tiers)
- [Account kind](#account-kinds)
- [Replication option](#replication-options)
- Access tier 

## Performance tiers
- **Standard** supports all storage services and uses magnetic disks to provide cost-efficient and reliable storage
- **Premium** only supports page blobs with the locally-redundant (LRS) replication option, uses high-performance SSD disks

## Account kinds
- **General-purpose V2**: only kind to support ZRS
- **General-purpose V1**: does not support various access tiers.
- **Blob storage**: specialized storage account used to store block and append blobs

## Replication options
- **Locally-redundant storage (LRS)** makes 3 local sychronous (within a single datacenter) copies 
- **Zone-redundant storage (ZRS)** makes 3 synchronous copies across multiple availability zones; available for general-purpose v2 storage accounts at **Standard** performance tier only.
- **Geographically-redundant storage (GRS)** makes 3 local synchronous copies plus 3 additional asynchronous copies (typically within 15 minutes, but no SLA) to a second data center far away from the primary region
- **Read-access geographically redundant storage (RA-GRS)** makes 3 local synchronous copies plus 3 additional asynchronous copies to a second data center far away from the primary region, which has only read-only access

## Blobs
Types of storage blobs
1. Block blobs
2. Append blobs
3. Page blobs: used to store VHD files when deploying unmanaged disks (not recommended)

## Access tiers
1. **Hot** blob storage access tier optimized for the frequent access of objects in the storage account
2. **Cool** blob storage access tier optimized for storing large amounts of data that is infrequently accessed and stored for at least 30 days
3. **Archive** blob storage access tier designed for long-term storage of infrequently-used data that can tolerate several hours of retrieval latency, remaining in the Archive tier for at least 180 days. It is stored offline and can take up to 15 hours for it to be "rehydrated" to the Cool or Hot tier before it can be accessed.
4. **Premium** providing high-performance access for frequently-used data on SSD, only available from the **Block Blob** storage account type.

Both Blob and StorageV1 can be upgraded to StorageV2, a process which is irreversible. 

#### 2.1a.04:

### 2.1b: Configure network access to the storage account
Storage accounts are managed through **Azure Resource Manager** and management operations are authenticated and authorized using **Azure Active Directory**. Every storage account service exposes its own Internet-facing endpoint, which must be secured in one of several ways.\
The **storage firewall** controls IP addresses and VNets can access the storage account and applies to all storage account services.\ 
For blob storage only, an additional access control is available. By default, no public read access is enabled for anonymous users, but users with RBAC rights or with the storage account name and key can have access. This can be done through ARM APIs, the Portal, or Azure Storage Explorer. Container access levels:
  - No public read access: container and blobs can only be accessed by storage account owner  (default for new containers)
  - Public read-only access for blobs only (container data is not available, and anonymous clients cannot enumerate the blobs within the container)
  - Full public read-only access: all container and blob data can be read by anonymous requests:
#### 2.1b.01:
Configure service endpoints (Portal)
1. Specify `Microsoft.Storage` in the service endpoint settings of the VNet subnet
2. Configure which VNets can access a particular storage account

## Keys
Access keys grant full access to all data in all services of a storage account and represent the simplest and most powerful control over access. Access keys are typically used by applications for access to Azure storage, either through a **Shared Access Signature (SAS)** token or directly accessing the storage itself with the name and key.


#### 2.1c.01:
Access storage account name and key (Portal)
1. Open storage account
2. Open **Access keys** blade
Renew storage account access keys
```powershell
New-AzStorageAccountKey
```
```bash
az storage account keys renew
```
#### 2.1c.02:
Create an Azure Key Vault (PowerShell)
```powershell
New-AzKeyVault -VaultName $vaultName -Name $keyName -ResourceGroupName $rgName -Location $location
```
#### 2.1c.03:
Store a software managed key in Azure Key Vault (PowerShell)
```powershell
$key = Add-AzKeyVaultKey -VaultName $vaultName -Name $keyName -Destination 'Software'
```
#### 2.1c.04:
Retrieve a storage account key (PowerShell)
```powershell
$storageKey = Get-AzStorageAccountKey -ResourceGroupName $rgName -Name $storageAccount 
```
#### 2.1c.05:
Convert storage account key to secure string
```powershell
$secretvalue = ConvertTo-SecureString $storageKey[0].Value -AsPlainText -Force
```
#### 2.1c.06:
Set secret value to be used in Azure Key Vault (PowerShell)
```powershell
$secret = Set-AzKeyVaultSecret -VaultName $vaultName -Name $secretName -SecretValue $secretvalue
```
#### 2.1c.07:
Create an Azure Key Vault (Azure CLI)
```bash
az keyvault create --name $vaultName --resource-group $rgName --location $location
```
#### 2.1c.08:
Store a software managed key in Azure Key Vault (Azure CLI)
```bash
az keyvault key create --vault-name $vaultName --name $keyName --protection "software"
```
#### 2.1c.09:
Set secret value to be used in Azure Key Vault (Azure CLI)
```bash
az keyvault secret set --vault-name $vaultName --name $secretName --value $secretValue
```
### 2.1d: Generate a shared access signature
Generate SAS tokens using Storage Explorer or the CLI. PowerShell commands:
- `New-AzStorageAccountSASToken`
- `New-AzStorageBlobSASToken`
- `New-AzStorageContainerSASToken`
- `New-AzStorageFileSASToken`
- `New-AzStorageQueueSASToken`
- `New-AzStorageShareSASToken`
- `New-AzStorageTableSASToken`
#### 2.1d.01:
Create a SAS token for a specific storage blob (PowerShell)
```powershell
$storageKey = Get-AzStorageAccountKey -ResourceGroupName $rgName -Name $accountName
$context = New-AzStorageContext -StorageAccountName $accountName -StorageAccountKey $storageKey[0].Value
$startTime = Get-Date
$endTime = $startTime.AddHours(4)

New-AzStorageBlobSASToken -Container $container -Blob $blob -Permission "rwd" -StartTime $startTime -ExpiryTime $startTime.AddHours(4) -Context $context
```
#### 2.1d.02:
Create a SAS token for a specific storage blob (Azure CLI)
```bash
az storage blob generate-sas --account-name "storageAccount" --account-key $storageAccountKey --container-name $container --name $blobName --permissions r --expiry "2019-05-31"
```
### 2.1e: Monitor activity log by using Log Analytics
**Azure Activity log** is a subscription level log that captures events that range from operational data (i.e. resource creation, deletion) to service health events for a subscription.
#### 2.1e.01:
Access Activity Log data (Portal)
1. Find **Management + Governance** in **All Services**
2. Open **Activity Log**
3. Click Logs icon at top of Activity Log view to select an existing Log Analytics (OMS) workspace or create a new one
### 2.1f: Implement Azure Storage replication
Storage accounts can be moved freely between LRS, GRS, and RA-GRS replication modes. The data will be replicated in the background asynchronously as required. But ZRS works differently, and the data should simply be copied to a new storage account if the replication option needs to be changed.
#### 2.1f.01:
Change replication mode of a storage account (PowerShell)
```powershell
Set-AzStorageAccount -ResourceGroupName $resourceGroup -Name $accountName -SkuName $type
```
#### 2.1f.02:
Use async blob copy service to copy a file (PowerShell)
```powershell
$blobCopyState = Start-AzStorageBlobCopy -SrcBlob $blobName -SrcContainer $srcContainer -Context $srcContext -DestContainer $destContainer -DestBlob $vhdName -DestContext $destContext
```
```powershell
# Get storage account keys
$srcStorageKey = Get-AzStorageAccountKey -ResourceGroupName $sourceRGName -Name $srcStorageAccount
$destStorageKey = Get-AzStorageAccountKey -ResourceGroupName $destRGName -Name $destStorageAccount
```
```powershell
# Create storage account contexts
$srcContext = New-AzStorageContext -StorageAccountName $srcStorageAccount -StorageAccountKey $srcStorageKey.Value[0]
$destContext = New-AzStorageContext -StorageAccountNAme $destStorageAccount -StorageAccountKey $destStorageKey.Value[0]
```
```powershell
# Create new container in destination account
New-AzStorageContainer -Name $destContainer -Context $destContext
```
```powershell
# Make the copy
$copiedBlob = Start-AzStorageBlobCopy -SrcBlob $blobName -SrcContainer $srcContainer -Context $srcContext -DestContainer $destContainer -DestBlob $blobName -DestContext $destContext
```
#### 2.1f.03:
Monitor progress of the async blob copy (PowerShell)
```powershell
$copiedBlob | Get-AzStorageBlobCopyState
```
#### 2.1f.04:
Copy a blob from one storage account to another (Azure CLI)
```bash
az storage blob copy start --account-name $destStorageAccount --account-key $destStorageKey --destination-blob $blobName --source-account-name $srcStorageAccount --source-container $srcContainer --source-blob $blobName --source-account-key $srcStorageKey
```
#### 2.1f.05:
Monitor progress of the async blob copy (Azure CLI)
```bash
az storage blob show --account-name $destStorageAccount --account-key $destStorageKey --container-name $destContainer --name $blobName
```
#### 2.1f.06:
Use AzCopy to copy a blob
```cmd
AzCopy /Source:https://sourceblob.blob.core.windows.net/sourcecontainer/ /Dest:https://deststorage.blob.core.windows.net/destcontainer/ /SourceKey:sourcekey /DestKey:destkey /Pattern:disk1.vhd
```
### 2.2: Import and export
### 2.2a: Configure and use Azure blob storage
There can be multiple **containers** within a storage account, and a container can have its own folder structure.\ 
3 types of blob:
  1. **Page blob**
  2. **Block blob**
  3. **Append blob**
#### 2.2a.01:
Create a storage container (PowerShell)
```powershell
# Get account key
$storageKey = Get-AzStorageAccountKey -Name $storageAccount -ResourceGroupName $resourceGroup
```
```powershell
# Create and store the storage context
$context = New-AzStorageContext -StorageAccountName $storageAccount -StorageAccountKey $storageKey.Value[0]
Set-AzCurrentStorageAccount -Context $context
```
```powershell
# Create storage container
New-AzStorageContainer -Name $container -Permission Off
```
```powershell
# Create storage blob
Set-AzStorageBlobContent -File $localFile -Container $container -Blob $blobName
```
#### 2.2a.02:
Create a storage container (Azure CLI)
`az storage container create` parameters:
  - `public-access` used to set permissions: values include 
    - `off` 
    - `blob`
    - `container`
```bash
az storage container create --account-name $storageaccount --name $containername --public-access off
```
#### 2.2a.03:
Upload a file (Azure CLI)
`az storage blob upload` is used to upload a file
```bash
az storage blob upload --container-name $containerName --account-name $accountName --account-key $accountKey --file $file --name $blobName
```
#### 2.2a.04:
Download a blob from a container (AzCopy)
```cmd
AzCopy copy https://storageAccount.blob.core.windows.net/sourceContainer/path/to/blob?SASToken localFilePath
```
#### 2.2a.05:
Upload a blob to a container (AzCopy)
```cmd
AzCopy copy localFilePath https://storageAccount.blob.core.windows.net/destinationContainer/path/to/blob?SASToken
```
### 2.2b: Create export from Azure job
#### 2.2b.01:
Export data (Portal)
1. From **All Services** open **Import/Export Jobs**
2. Open **Create Import/Export Job**
3. Select **Basics** tab
4. Choose **Export From Azure**, specifying job name and resource group to contain the job
5. Select **Job Details** tab
6. Select which storage account to export from and choose blobs to export.
7. Select **Return Shipping Info**
8. Specify carrier information and address for disks to be shipped to
9. Select **Summary** tab
10. Click OK
### 2.2c: Create import into Azure job
#### 2.2c.01:
Import data
1. Install Azure Import/Export tool
2. Prepare drives and copy data to drives. Specify destination storage account key, BitLocker key (available from Portal), and log directory, among other parameters, in the first session
```cmd
WAImportExport.exe PrepImport \
  /j:JournalFile \
  /id:SessionId \
  /logdir:LogDirectory \
  /t:SourceDriveLetter \
  /srcdir/SourceFolder \
  /dstdir:DestinationPath
```
3. Create an import job through the Portal
#### 2.2c.02:
Create an import job (Portal)
1. From **All Services** open **Import/Export Jobs**
2. Open **Create Import/Export Job**
3. Select **Basics** tab
4. Select **Import into Azure**, specifying job name and resource group to contain the job
5. Select **Job Details** tab
6. Choose journal file created with the Import/Export Tool
7. Select **Return Shipping Info**
8. Specify carrier information and return address
9. Select **Summary** tab
10. Click OK
11. Physically ship disks to Microsoft
### 2.2d: Use Azure Data Box
3 variations of Data Box:
  - **Data Box Disk**: up to 35 TB and 1 storage account
  - **Data Box**: up to 80 TB and 10 storage accounts
  - **Data Box Heavy**: up to 800 TB and 10 storage accounts
Workflow of Data Box usage:
  1. Order: Use Portal to order a data box by creating a Data Box resource
  2. Receive: Connect Data Box to network
  3. Copy data: Mount file shares and copy data to the device.
  4. Return: to Microsoft
  5. Upload: Microsoft will upload the data and securely erase it from the device
### 2.2e: Configure Azure content delivery network (CDN) endpoints
Users can use Azure as a CDN cache, reducing load from website. Content is cached by the CDN until its **time-to-live (TTL)** elapses, which can be controlled in the HTTP response from the origin server.\
Permanently removing content from the CDN requires it be first removed from the origin servers, meaning if the content is in a storage account it should be set to private or deleted from the storage, or the container itself should be deleted. Cached copies may remain in the CDN endpoint until the TTL has expired, unless it is **purged**.\
Custom domains can be used by implementing **CNAME** DNS records, which are used in DNS to map alias domain names to the "canonical" name.
#### 2.2e.01:
Publish content in a CDN endpoint (Portal)
1. Create a new CDN profile
2. Add an endpoint to the profile
#### 2.2e.02:
Create a new CDN profile (Portal)
1. Click **Create a resource** 
2. Click **Web**
3. Click **CDN**, opening the CDN profile blade
4. Specify name for the profile, name of the resource group, region, and pricing tier.
5. Click **Create**
#### 2.2e.03:
Add an endpoint to a CDN profile (Portal)
1. Open the CDN Profile
2. Click **+ Endpoint** button
3. Specify unique name, configuration for origin settings such as type, host header, and origin port for HTTP and HTTPS.
4. Click **Add** button
### 2.3: Configure Azure files
**Azure File Service** allows you to create one or more file shares in the cloud (up to 5 TB per share), similar to a regular Windows File Server. It supports SMB protocol, so you can connect directly to a file share from outside of Azure, if traffic to port 445 is allowed through the LAN and ISP. It can also be mapped within Windows.
### 2.3a: Using Azure File Service
Use cases:
  - Replace on-premises file servers
  - Easily replicate data on-premises to make it available during lift-and-shift migrations
  - Simply cloud development and management
#### 2.3a.01:

#### 2.3a.04:
Connect to and mount an Azure File Share (Windows File Explorer)
1. Right-click on **This PC**
2. Click **Map Network Drive** option
3. Specify drive letter to be used 
4. Specify folder: `\\<storageAccount>.files.core.windows.net\<shareName>`
5. Click **Finish**
6. In the dialog box that opens login with the username: `AZURE\<storageName>`
7. Password should be access key for the storage account
#### 2.3a.05:
Connect to and mount an Azure File Share (net use command)
```cmd
net use x \\erstandard01.file.core.windows.net\logs /u:AZURE\erstandard01 <accessKey>
```
#### 2.3a.06:
Connect to and mount an Azure File Share (PowerShell)
`New-PSDrive` maps the drive
```powershell
$storageKey = (Get-AzStorageAccountKey -ResourceGroupName $rgName -Name $storageNAme).Value[0]
$acctKey = ConvertTo-SecureString -String $storageKey -AsPlainText -Force
$credential = New-Object System.Management.Automation.PSCredential -ArgumentList "Azure\$storageName", $acctKey
New-PSDrive -Name "Z" -PSProvider FileSystem -Root "\\$storageName.file.core.windows.net\$shareName" -Credential $credential
```
#### 2.3a.07:
Automatically reconnect after reboot in Windows
```
cmdkey /add:storageAccountName.file.core.windows.net /user:AZURE\storageAccountName /pass:storageAccountKey
```
#### 2.3a.08:
Connect to and mount an Azure File Share (Linux)
Mounting to `/logs`
```bash
sudo mount -t cifs //$storageAccount.file.core.windows.net/logs /logs -o "vers=3.0,username=$storageAccount,password=$storageAccountKey,dir_mode=0777,file_mode=0777,sec=ntlmssp"
```
### 2.3b: Create Azure File Sync service
**Azure File Sync** extends Azure File Service to allow on-premises file services to be extended to Azure while maintaining performance and compatibility.
#### 2.3b.01:
Create the Azure File Sync Service (Portal)
Create a resource **Storage** **Azure File Sync**
### 2.3c: Create Azure sync group
#### 2.3c.01:
Create a sync group (Portal)
Specify name of sync group in dialog after creating an Azure File Sync (2.3b.1)
#### 2.3c.02:
Add endpoints to Azure File Sync Group (Portal)
1. Register a server to the sync group by installing **Azure File Sync agent** on each server. When installing, you sign in with your subscription's credentials, then register the server by providing the Subscription, Resource Group, and Storage Sync Service names.
2. Click **Add Server Endpoint**. This will display a dropdown of all servers with the agent installed and associated with the sync service.

# Tasks
## Create a storage account
#### Portal
Click **Create a resouce**, then **Storage**, then **Storage account**. Choose a **globally** unique name for the account, containing lower-case characters and digits only.
#### PowerShell
```powershell
New-AzStorageAccount -ResourceGroupName ExamRefRG -Name mystorage112300 -SkuName Standard_LRS -Location WestUS -Kind StorageV2 -AccessTier Hot
```
#### Azure CLI
```bash
az storage account create --name $accountName --resource-group $resourceGroup -location $location --sku $sku
```
## Create an Azure File Share
#### Portal
1. Open a standard Azure storage account (not premium)
2. **Files**
3. **+ File Share** button

#### PowerShell
```powershell
# Get key of storage account
$storageKey = Get-AzStorageAccountKey -ResourceGroupName $rgName -Name $storageAccount 
# Get context from storage key
$context = New-AzStorageContext -StorageAccountName $storageAccount -StorageAccountKey $storageKey.Value[0]
# Create the file share with the context
New-AzStorageShare -Name $shareName -Context $context
```
#### Azure CLI
Create an Azure File Share (CLI)
```powershell
# Get the connection string associated with the account
constring=$(az storage account show-connection-string -n $storageAccountName)
# Create the file share with the connection string
az storage share create --name $shareName --quota 2048 --connection-string $constring
```
## Create a storage account and container for logs
#### PowerShell
```powershell
$sa = New-AzStorageAccount -Name examrefstorage -SKU Standard_LRS -ResourceGroupName ExamRefRG -Location WestEurope
Set-AzCurrentStorageAccount -ResourceGroupName $sa.ResourceGroupName -Name $sa.StorageAccountName
$sc = New-AzureStorageContainer -Name logs
```
## Change access tier
#### PowerShell
```powershell
Set-AzStorageAccount -ResourceGroupName RG -Name $accountName -AccessTier Cool -Force
```
## Ensure App Services, backup vault, and event hub have access to a storage account
#### PowerShell
```powershell
Get-AzVirtualNetwork -ResourceGroupName RG01 -Name VNET01 |
Set-AzVirtualNetworkSubnetConfig -NAme VSUBNET01 -AddressPrefix 10.0.0.0/24 -ServiceEndpoint Microsoft.Storage |
Set-AzVirtualNetwork

$subnet = Get-AzVirtualNetwork -ResourceGroupName RG01 -Name VNET01 |
Get-AzVirtualNetworkSubnetConfig -Name VSUBNET01
Add-AzStorageAccountNetworkRule -ResourceGroupName VNET01 -Name Storage01 -VirtualNetworkResourceId $subnet.Id
Update-AzStorageAccountNetworkRuleSet -ResourceGroupName RG01 -Name STORAGE01 -Bypass Azure.Services
```
## Renew storage account keys
p. 114
#### PowerShell
```powershell
New-AzStorageAccountKey
```
#### Azure CLI
```sh
az storage account keys renew
```
## Troubleshoot Azure File Sync
Several procedures to be used when Azure File Sync is having issues

Collect logs to troubleshoot issues with Azure File Sync agent installation
```
StorageSyncAgent.msi /l*v AFSInstaller.log
```
#### PowerShell
Remove the server from registered sync group
Error message "This server is already registered during registration"
```powershell
Import-Module "C:\Program Files\Azure\StorageSyncAgent\StorageSync.Management.ServerCmdlets.dll"
Reset-StorageSyncServer
```