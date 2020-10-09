**Import/Export service** allows the physical shipment of disks to Azure for import.

1. Procure 2.5-inch SATA or 3.5-inch HDD disks.
2. Install **Azure Import/Export tool** on the disks. This requires a Windows computer with .NET Framework and BitLocker. There are two versions: Version 1 is recommended for **blob storage**, and Version 2 is recommended for **Files storage**.
3. Prepare drives using the tool. The first session requires several parameters, including **destination storage account key**, **BitLocker key**, and log directory.
4. Create an import job through Azure portal.. This requires a Windows computer with .NET Framework and BitLocker.
