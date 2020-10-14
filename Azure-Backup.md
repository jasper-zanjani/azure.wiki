**Azure Backup** can backup on-prem servers, cloud-based VMs, and virtualized workloads like SQL Server and Sharepoint. <sup>AZ-103 p. 159</sup>

Types of **backup agents** that can be used with Azure Backup <sup>AZ-103 p. 162
- [**Microsoft Azure Recovery Services (MARS)** agent](Task-Backup#download-mars-agent), available only for Windows
- **DPM protection agent**
- **VMSnapshot extension** or **VMSnapshot-Linux extension** automatically deployed by the Azure fabric controller

# Tasks
## Enable MFA
Enable multi-factor authentication for the Recovery services vault by going to the vault in the Portal, then **Properties** > **Security settings: Update** > Choose **Yes** in the dropdown. An option to generate a security PIN will appear in this same blade.