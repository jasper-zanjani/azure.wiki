- [Notes](#notes)
  - [Azure File Service](#azure-file-service)
- [Tasks](#tasks)
  - [Storage account](#storage-account)
    - [Create](#create)
      - [Portal](#portal)
      - [PowerShell](#powershell)
      - [Azure CLI](#azure-cli)
    - [Change access tier](#change-access-tier)
      - [PowerShell](#powershell-1)
    - [Change replication mode](#change-replication-mode)
      - [PowerShell](#powershell-2)
    - [Configure service endpoints](#configure-service-endpoints)
      - [Portal](#portal-1)
  - [Storage account key](#storage-account-key)
    - [Read](#read)
      - [Portal](#portal-2)
    - [Create](#create-1)
      - [PowerShell](#powershell-3)
      - [Azure CLI](#azure-cli-1)
  - [Azure File Share](#azure-file-share)
    - [Create](#create-2)
      - [Portal](#portal-3)
      - [PowerShell](#powershell-4)
      - [Azure CLI](#azure-cli-2)
    - [Mount locally (Windows)](#mount-locally-windows)
      - [GUI](#gui)
      - [Command-prompt](#command-prompt)
      - [PowerShell](#powershell-5)
  - [Azure Key Vault](#azure-key-vault)
    - [Create](#create-3)
      - [PowerShell](#powershell-6)
      - [Azure CLI](#azure-cli-3)
    - [Store a key](#store-a-key)
      - [PowerShell](#powershell-7)
      - [Azure CLI](#azure-cli-4)
  - [Azure sync group](#azure-sync-group)
    - [Create](#create-4)
      - [Portal](#portal-4)
    - [Add endpoints to Azure File Sync Group](#add-endpoints-to-azure-file-sync-group)
      - [Portal](#portal-5)
  - [Blobs](#blobs)
    - [Create](#create-5)
      - [Azure CLI](#azure-cli-5)
      - [Command-prompt](#command-prompt-1)
    - [Read](#read-1)
      - [Command-prompt](#command-prompt-2)
    - [Copy blob between storage accounts using async blob copy service](#copy-blob-between-storage-accounts-using-async-blob-copy-service)
      - [PowerShell](#powershell-8)
      - [Azure CLI](#azure-cli-6)
      - [Command-prompt](#command-prompt-3)
    - [Monitor progress of the async blob copy](#monitor-progress-of-the-async-blob-copy)
      - [PowerShell](#powershell-9)
      - [Azure CLI](#azure-cli-7)
    - [Create SAS token](#create-sas-token)
      - [PowerShell](#powershell-10)
      - [Azure CLI](#azure-cli-8)
  - [Container](#container)
    - [Create](#create-6)
      - [PowerShell](#powershell-11)
      - [Azure CLI](#azure-cli-9)
  - [Ensure App Services, backup vault, and event hub have access to a storage account](#ensure-app-services-backup-vault-and-event-hub-have-access-to-a-storage-account)
      - [PowerShell](#powershell-12)
  - [Renew storage account keys](#renew-storage-account-keys)
      - [PowerShell](#powershell-13)
      - [Azure CLI](#azure-cli-10)
  - [Troubleshoot Azure File Sync](#troubleshoot-azure-file-sync)
      - [Command-prompt](#command-prompt-4)
      - [PowerShell](#powershell-14)
  - [CDN](#cdn)
    - [Publish content](#publish-content)
      - [Portal](#portal-6)
    - [Create profile](#create-profile)
      - [Portal](#portal-7)
    - [Create endpoint](#create-endpoint)
  - [Data](#data)
    - [Export](#export)
      - [Portal](#portal-8)
    - [Import](#import)
      - [Command-prompt](#command-prompt-5)
      - [Portal](#portal-9)
    - [Mount locally (Linux)](#mount-locally-linux)
  - [Monitoring using Log Analytics](#monitoring-using-log-analytics)
      - [Portal](#portal-10)

# Notes
- AZ-103: [<code>2.1</code>](AZ-103#21-create-and-configure-storage-accounts "Create and configure storage accounts") 
- AZ-104: [<code>2.1</code>](AZ-104#21-manage-storage-accounts "Manage storage accounts")

There are **four storage services** provided within each storage account:
1. **Blobs** provides a highly scalable service for storing arbitrary data objects, such as text or binary data. There can be multiple **containers** within a storage account, and a container can have its own folder structure. There are three types of blob: **page**, **block**, and **append** blobs.
2. **Tables** provides a NoSQL-style store for storing structured data. Tables in Azure storage do not require a fixed schema, thus different entries in the same table can have different fields
3. **Queues** provides reliable message queueing between application components
4. **Files** provides managed file shares that can be used by VMs or on-premises servers

Options that must be selected when creating a storage account:
- **Performance tier**
  - Standard supports all storage services and uses magnetic disks to provide cost-efficient and reliable storage
  - Premium only supports page blobs with the locally-redundant (LRS) replication option, uses high-performance SSD disks
- **Account kind**
  - General-purpose V2: only kind to support ZRS
  - General-purpose V1: does not support various access tiers.
  - Blob storage: specialized storage account used to store block and append blobs
- **Replication mode**: Storage accounts can be freely moved between the following replication modes, except ZRS, in which case it is recommended to copy data to a new account.
  - Locally-redundant storage (LRS): makes 3 local sychronous (within a single datacenter) copies 
  - Zone-redundant storage (ZRS): makes 3 synchronous copies across multiple availability zones; available for general-purpose v2 storage accounts at Standard performance tier only.
  - Geographically-redundant storage (GRS): makes 3 local synchronous copies plus 3 additional asynchronous copies (typically within 15 minutes, but no SLA) to a second data center far away from the primary region
  - Read-access geographically redundant storage (RA-GRS): makes 3 local synchronous copies plus 3 additional asynchronous copies to a second data center far away from the primary region, which has only read-only access
- **Access tier**: Both Blob and StorageV1 can be upgraded to StorageV2, a process which is irreversible. 
  - Hot blob storage access tier optimized for the frequent access of objects in the storage account
  - Cool blob storage access tier optimized for storing large amounts of data that is infrequently accessed and stored for at least 30 days
  - Archive blob storage access tier designed for long-term storage of infrequently-used data that can tolerate several hours of retrieval latency, remaining in the Archive tier for at least 180 days. It is stored offline and can take up to 15 hours for it to be "rehydrated" to the Cool or Hot tier before it can be accessed.
  - Premium providing high-performance access for frequently-used data on SSD, only available from the Block Blob storage account type.

Because storage account keys provide write access, a storage account with a [`ReadOnly` resource lock](Locks) will not enumerate its storage account keys, and users with Read permission only will not be able to retrieve the keys either.


## Azure File Service
- AZ-103: [<code>2.3</code>](AZ-103#23-configure-azure-files "Configure Azure files")
- AZ-104: [<code>2.3</code>](AZ-104#23-configure-azure-files-and-azure-blob-storage "Configure Azure files and Azure blob storage")

**Azure File Service** allows you to create one or more file shares in the cloud (up to 5 TB per share), similar to a regular Windows File Server. It supports the SMB protocol, so you can connect directly to a file share from outside of Azure, if traffic to port 445 is allowed through the LAN and ISP. It can also be mapped within Windows.
**Azure File Sync** extends Azure File Service to allow on-premises file services to be extended to Azure while maintaining performance and compatibility.

Use cases:
- Replace on-premises file servers
- Easily replicate data on-premises to make it available during lift-and-shift migrations
- Simply cloud development and management

Storage accounts are managed through **Azure Resource Manager** and management operations are authenticated and authorized using **Azure Active Directory**. Every storage account service exposes its own Internet-facing endpoint, which must be secured in one of several ways.

The **storage firewall** controls IP addresses and VNets can access the storage account and applies to all storage account services.

For blob storage only, an additional access control is available. By default, no public read access is enabled for anonymous users, but users with RBAC rights or with the storage account name and key can have access. This can be done through ARM APIs, the Portal, or Azure Storage Explorer. Container access levels:
  - No public read access: container and blobs can only be accessed by storage account owner  (default for new containers)
  - Public read-only access for blobs only (container data is not available, and anonymous clients cannot enumerate the blobs within the container)
  - Full public read-only access: all container and blob data can be read by anonymous requests:

**Access keys** grant full access to all data in all services of a storage account and represent the simplest and most powerful control over access. Access keys are typically used by applications for access to Azure storage, either through a **Shared Access Signature (SAS)** token or directly accessing the storage itself with the name and key.

Users can use Azure as a CDN cache, reducing load from website. Content is cached by the CDN until its **time-to-live (TTL)** elapses, which can be controlled in the HTTP response from the origin server.

Permanently removing content from the CDN requires it be first removed from the origin servers, meaning if the content is in a storage account it should be set to private or deleted from the storage, or the container itself should be deleted. Cached copies may remain in the CDN endpoint until the TTL has expired, unless it is **purged**.\
Custom domains can be used by implementing **CNAME** DNS records, which are used in DNS to map alias domain names to the "canonical" name.

# Tasks
## Storage account
### Create

Click **Create a resouce**, then **Storage**, then **Storage account**. Choose a **globally** unique name for the account, containing lower-case characters and digits only.

AZ-103: p. 107
```powershell
New-AzStorageAccount -ResourceGroupName ExamRefRG -Name mystorage112300 -SkuName Standard_LRS -Location WestUS -Kind StorageV2 -AccessTier Hot
```

AZ-103: p. 108
```sh
az storage account create --name $accountName --resource-group $resourceGroup -location $location --sku $sku
```
### Change access tier

```powershell
Set-AzStorageAccount -ResourceGroupName RG -Name $accountName -AccessTier Cool -Force
```
### Change replication mode

```powershell
Set-AzStorageAccount -ResourceGroupName $resourceGroup -Name $accountName -SkuName $type
```
### Configure service endpoints

1. Specify `Microsoft.Storage` in the service endpoint settings of the VNet subnet
2. Configure which VNets can access a particular storage account
## Storage account key
### Read

1. Open storage account
2. Open **Access keys** blade
### Create

```powershell
New-AzStorageAccountKey
```

```sh
az storage account keys renew
```
## Azure File Share
### Create

1. Open a standard Azure storage account (not premium)
2. **Files**
3. **+ File Share** button


AZ-103: p. 149
```powershell
$storageKey = Get-AzStorageAccountKey -ResourceGroupName $rgName -Name $storageAccount 
$context = New-AzStorageContext -StorageAccountName $storageAccount -StorageAccountKey $storageKey.Value[0]

New-AzStorageShare -Name $shareName -Context $context
```

AZ-103: p. 149
```powershell
constring=$(az storage account show-connection-string -n $storageAccountName)

az storage share create --name $shareName --quota 2048 --connection-string $constring
```
### Mount locally (Windows)
#### GUI
Connect to and mount an Azure File Share (Windows File Explorer)
1. Right-click on **This PC**
2. Click **Map Network Drive** option
3. Specify drive letter to be used 
4. Specify folder: `\\<storageAccount>.files.core.windows.net\<shareName>`
5. Click **Finish**
6. In the dialog box that opens login with the username: `AZURE\<storageName>`
7. Password should be access key for the storage account

#### Command-prompt
```cmd
net use x \\erstandard01.file.core.windows.net\logs /u:AZURE\erstandard01 <accessKey>
```
Automatically reconnect after reboot in Windows
```
cmdkey /add:storageAccountName.file.core.windows.net /user:AZURE\storageAccountName /pass:storageAccountKey
```

```powershell
$storageKey = (Get-AzStorageAccountKey -ResourceGroupName $rgName -Name $storageNAme).Value[0]
$acctKey = ConvertTo-SecureString -String $storageKey -AsPlainText -Force
$credential = New-Object System.Management.Automation.PSCredential -ArgumentList "Azure\$storageName", $acctKey
New-PSDrive -Name "Z" -PSProvider FileSystem -Root "\\$storageName.file.core.windows.net\$shareName" -Credential $credential
```
## Azure Key Vault
### Create

AZ-103 p. 115
```powershell
New-AzKeyVault -VaultName $vaultName -ResourceGroupName $rgName -Location $location 
$key = Add-AzKeyVaultKey -VaultName $vaultName -Name $keyName -Destination 'Software' 
$storageKey = Get-AzStorageAccountKey -ResourceGroupName $rgName -Name $storageAccount 
$secretvalue = ConvertTo-SecureString $storageKey[0].Value -AsPlainText -Force
$secret = Set-AzKeyVaultSecret -VaultName $vaultName -Name $secretName -SecretValue  $secretvalue
 ```

AZ-103 p. 115
```sh
az keyvault create --name $vaultName --resource-group $rgName --location $location
az keyvault key create --vault-name "$vaultName" --name $keyName --protection "software"
az keyvault secret set --vault-name "$vaultName" --name "$secretName" --value "$secretValue"
```
### Store a key

```powershell
$key = Add-AzKeyVaultKey -VaultName $vaultName -Name $keyName -Destination 'Software'
$storageKey = Get-AzStorageAccountKey -ResourceGroupName $rgName -Name $storageAccount 
$secretvalue = ConvertTo-SecureString $storageKey[0].Value -AsPlainText -Force

$secret = Set-AzKeyVaultSecret -VaultName $vaultName -Name $secretName -SecretValue $secretvalue
```

```sh
az keyvault key create --vault-name $vaultName --name $keyName --protection "software"
az keyvault secret set --vault-name $vaultName --name $secretName --value $secretValue
```
## Azure sync group
### Create

Specify name of sync group in dialog after creating an Azure File Sync
### Add endpoints to Azure File Sync Group

1. Register a server to the sync group by installing **Azure File Sync agent** on each server. When installing, you sign in with your subscription's credentials, then register the server by providing the Subscription, Resource Group, and Storage Sync Service names.
2. Click **Add Server Endpoint**. This will display a dropdown of all servers with the agent installed and associated with the sync service.
## Blobs
### Create

AZ-103: p. 133
```sh
az storage blob upload --container-name $containerName --account-name $accountName --account-key $accountKey --file $file --name $blobName
```
#### Command-prompt
Upload a blob to a container (AzCopy)
```cmd
AzCopy copy localFilePath https://storageAccount.blob.core.windows.net/destinationContainer/path/to/blob?SASToken
```
### Read
#### Command-prompt
Download a blob from a container (AzCopy)
```cmd
AzCopy copy https://storageAccount.blob.core.windows.net/sourceContainer/path/to/blob?SASToken localFilePath
```
### Copy blob between storage accounts using async blob copy service

AZ-103: p. 125
```powershell
$blobCopyState = Start-AzStorageBlobCopy -SrcBlob $blobName -SrcContainer $srcContainer -Context $srcContext -DestContainer $destContainer -DestBlob $vhdName -DestContext $destContext
$srcStorageKey = Get-AzStorageAccountKey -ResourceGroupName $sourceRGName -Name $srcStorageAccount
$destStorageKey = Get-AzStorageAccountKey -ResourceGroupName $destRGName -Name $destStorageAccount
$srcContext = New-AzStorageContext -StorageAccountName $srcStorageAccount -StorageAccountKey $srcStorageKey.Value[0]
$destContext = New-AzStorageContext -StorageAccountNAme $destStorageAccount -StorageAccountKey $destStorageKey.Value[0]

# Create new container in destination account
New-AzStorageContainer -Name $destContainer -Context $destContext

# Make the copy
$copiedBlob = Start-AzStorageBlobCopy -SrcBlob $blobName -SrcContainer $srcContainer -Context $srcContext -DestContainer $destContainer -DestBlob $blobName -DestContext $destContext
```

AZ-103: p. 127
```sh
az storage blob copy start --account-name $destStorageAccount --account-key $destStorageKey --destination-blob $blobName --source-account-name $srcStorageAccount --source-container $srcContainer --source-blob $blobName --source-account-key $srcStorageKey
```
#### Command-prompt
Use AzCopy to copy a blob
```cmd
AzCopy /Source:https://sourceblob.blob.core.windows.net/sourcecontainer/ /Dest:https://deststorage.blob.core.windows.net/destcontainer/ /SourceKey:sourcekey /DestKey:destkey /Pattern:disk1.vhd
```
### Monitor progress of the async blob copy

```powershell
$copiedBlob | Get-AzStorageBlobCopyState
```

```sh
az storage blob show --account-name $destStorageAccount --account-key $destStorageKey --container-name $destContainer --name $blobName
```
### Create SAS token

AZ-103: p. 117
```powershell
$storageKey = Get-AzStorageAccountKey -ResourceGroupName $rgName -Name $accountName
$context = New-AzStorageContext -StorageAccountName $accountName -StorageAccountKey $storageKey[0].Value
$startTime = Get-Date
$endTime = $startTime.AddHours(4)

New-AzStorageBlobSASToken -Container $container -Blob $blob -Permission "rwd" -StartTime $startTime -ExpiryTime $startTime.AddHours(4) -Context $context
```

```sh
az storage blob generate-sas --account-name "storageAccount" --account-key $storageAccountKey --container-name $container --name $blobName --permissions r --expiry "2019-05-31"
```
## Container
### Create

```powershell
$storageKey = Get-AzStorageAccountKey -Name $storageAccount -ResourceGroupName $resourceGroup
$context = New-AzStorageContext -StorageAccountName $storageAccount -StorageAccountKey $storageKey.Value[0]
Set-AzCurrentStorageAccount -Context $context

New-AzStorageContainer -Name $container -Permission Off
```
Upload file as blob to new container
```powershell
Set-AzStorageBlobContent -File $localFile -Container $container -Blob $blobName
```

```sh
az storage container create --account-name $storageaccount --name $containername --public-access off
```
## Ensure App Services, backup vault, and event hub have access to a storage account

```powershell
Get-AzVirtualNetwork -ResourceGroupName RG01 -Name VNET01 |
Set-AzVirtualNetworkSubnetConfig -Name VSUBNET01 -AddressPrefix 10.0.0.0/24 -ServiceEndpoint Microsoft.Storage |
Set-AzVirtualNetwork

$subnet = Get-AzVirtualNetwork -ResourceGroupName RG01 -Name VNET01 |
Get-AzVirtualNetworkSubnetConfig -Name VSUBNET01
Add-AzStorageAccountNetworkRule -ResourceGroupName VNET01 -Name Storage01 -VirtualNetworkResourceId $subnet.Id
Update-AzStorageAccountNetworkRuleSet -ResourceGroupName RG01 -Name STORAGE01 -Bypass Azure.Services
```
## Renew storage account keys
AZ-103 p. 114

```powershell
New-AzStorageAccountKey
```

```sh
az storage account keys renew
```
## Troubleshoot Azure File Sync
Several procedures to be used when Azure File Sync is having issues
#### Command-prompt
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
## CDN
### Publish content

Publish content in a CDN endpoint (Portal)
1. Create a new CDN profile
2. Add an endpoint to the profile
### Create profile

Create a new CDN profile (Portal)
1. Click **Create a resource** 
2. Click **Web**
3. Click **CDN**, opening the CDN profile blade
4. Specify name for the profile, name of the resource group, region, and pricing tier.
5. Click **Create**
### Create endpoint
Add an endpoint to a CDN profile (Portal)
1. Open the CDN Profile
2. Click **+ Endpoint** button
3. Specify unique name, configuration for origin settings such as type, host header, and origin port for HTTP and HTTPS.
4. Click **Add** button
## Data
### Export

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
### Import
#### Command-prompt
Import data
1. Install Azure Import/Export tool
2. Prepare drives and copy data to drives. Specify destination storage account key, BitLocker key (available from Portal), and log directory, among other parameters, in the first session
```cmd
WAImportExport.exe PrepImport /j:JournalFile /id:SessionId /logdir:LogDirectory /t:SourceDriveLetter /srcdir/SourceFolder /dstdir:DestinationPath
```
3. Create an import job through the Portal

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

### Mount locally (Linux)
Mounting to `/logs`
```sh
sudo mount -t cifs //$storageAccount.file.core.windows.net/logs /logs -o "vers=3.0,username=$storageAccount,password=$storageAccountKey,dir_mode=0777,file_mode=0777,sec=ntlmssp"
```
## Monitoring using Log Analytics

Access Activity Log data (Portal)
1. Find **Management + Governance** in **All Services**
2. Open **Activity Log**
3. Click Logs icon at top of Activity Log view to select an existing Log Analytics (OMS) workspace or create a new one
