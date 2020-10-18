- AZ-103: [<code>2.4</code>](AZ-103#24-implement-azure-backup "Implement Azure Backup")
- AZ-104: [<code>5.2</code>](AZ-104#52-implement-backup-and-recovery "Implement backup and recovery")

# Notes
**Azure Backup** can backup on-prem servers, cloud-based VMs, and virtualized workloads like SQL Server and Sharepoint. <sup>AZ-103 p. 159</sup>

Types of **backup agents** that can be used with Azure Backup <sup>AZ-103 p. 162</sup>
- **Microsoft Azure Recovery Services (MARS)** agent, available only for Windows
- **DPM protection agent**
- **VMSnapshot extension** or **VMSnapshot-Linux extension** automatically deployed by the Azure fabric controller



# Tasks
## Recovery Services Vault
Create
```powershell
New-AzRecoveryServicesVault -Name 'MyRSVault' -ResourceGroupName 'ExamRefRG' -Location 'WestUS'
```
```sh
az backup vault create --name 'MyRSVault' --resource-group 'ExamRefRG' --Location 'WestUS'
```
## Enable MFA
Enable multi-factor authentication for the Recovery services vault by going to the vault in the Portal, then **Properties** > **Security settings: Update** > Choose **Yes** in the dropdown. An option to generate a security PIN will appear in this same blade.
## Recover files
:point_right: [Restore files from VM](https://docs.microsoft.com/en-us/azure/backup/backup-azure-restore-files-from-vm)

![](img/az-vm-backup.png)

![](img/az-vm-backup-recovery.png)

![](img/file-recovery-blade.png)

Download the executable (for Windows VMs) or PowerShell script (for Linux VMs). A Python script is generated when downloading to a Linux machine.
## Configure Backup reports
:point_right: [Configure Azure Backup reports](https://docs.microsoft.com/en-us/azure/backup/configure-reports)

A Log Analytics workspace must exist.
1. Turn on [diagnostics](Monitoring#logs) in the Recovery Services vault
2. Select Archive to a storage account (**NOT** Send to Log Analytics), providing a storage account to store information needed for report.
3. Select `AzureBackupReport` under log section, which will collect all needed data models and information for the backup report.
4. Connect to Azure Backup in PowerBI using a service content pack.


![](img/az-backup-report.png)