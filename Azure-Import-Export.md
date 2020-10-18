**Import/Export service** allows the physical shipment of disks to Azure for import.

1. Procure 2.5-inch SATA or 3.5-inch HDD disks. SAS is not acceptable.
2. Connect the disks to a Windows machine.
3. Create a volume and encrypt it using BitLocker
4. Install **Azure Import/Export tool** on the disks. This requires a Windows computer with .NET Framework and BitLocker. There are two versions: 
   - Version 1 is recommended for **blob storage**
   - Version 2 is recommended for **Files storage**.

