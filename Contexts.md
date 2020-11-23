There are several services that use the concept of a **Context**
- [Recovery services vault](#recovery-services-vault)
- [Storage](#storage)

Whereas `Set-AzRecoveryServicesVaultContext` appears to set a context that is saved in the PowerShell session, `New-AzStorageContext` returns an object that can be stored in a variable.
### Recovery services vault
> Warning: This cmdlet is being deprecated in a future breaking change release. There will be no replacement for it. Please use the `-VaultId` parameter in all Recovery Services commands going forward.
```powershell
Get-AzRecoveryServicesVault -Name $v | Set-AzRecoveryServicesVaultContext
```
### Storage
```powershell
$storageKey = Get-AzStorageAccountKey -ResourceGroupName $rgName -Name $accountName
$context = New-AzStorageContext -StorageAccountName $accountName -StorageAccountKey $storageKey[0].Value
```