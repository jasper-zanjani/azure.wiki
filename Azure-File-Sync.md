- AZ-103: [<code>2.3</code>](AZ-103#23-configure-azure-files "Configure Azure files")
- AZ-104: [<code>2.3</code>](AZ-104#23-configure-azure-files-and-azure-blob-storage "Configure Azure files and Azure blob storage")



Azure File Sync communicates over TCP 443 over SSL, and **not** IPSec.
**Cloud tiering** is an optional feature in which frequently accsesed files are cached locally while all other files are **tiered** to Azure Files based on policy.

File Sync terminology:
- **Storage Sync Service** top-level Azure resource for Azure File Sync
- **Sync group** defines sync topology for a set of files