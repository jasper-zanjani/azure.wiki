- [Enable WinRM](#enable-winrm)
  - [PowerShell](#powershell)
- [Open ports in Windows Firewall](#open-ports-in-windows-firewall)
  - [PowerShell](#powershell-1)
  - [Command-prompt](#command-prompt)

# Enable WinRM
## PowerShell
```powershell
Enable-PSRemoting
```
If a network connection is Public, this command will not work
```powershell
Enable-PSRemoting -SkipNetworkProfileCheck -Force
```
The remote computer must also have WinRM up and running. Azure can enable PowerShell on the target machine
```powershell
Invoke-AzVMRunCommand -AsJob -ResourceGroupName "RG" -VMName "Socrates" -CommandId EnableRemotePS
```
Using Azure Cloud PowerShell
```powershell
Enable-AzVMPSRemoting -Name Socrates -ResourceGroupName "RG"
```
WinRM can be enabled from a local command
```powershell
Enable-PSRemoting
```
Add the VM's public IP address `$IP` to the trusted hosts of the local workstation (must be run as administrator):
```powershell
Set-Item WSMan:\localhost\Client\TrustedHosts -Value $IP
```
Traffic to ports **5985** and **5986** must be allowed through [Windows firewall](#open-ports-in-windows-firewall) and, if the computer is an Azure VM, the Network Security Group.
```powershell
Enter-PSSession -ComputerName 123.47.78.90 -Credential $cred
etsn 123.45.67.89 -Credential (Get-Credential)
```
# Open ports in Windows Firewall 
## PowerShell
Ports 5985 and 5986 are used for **WinRM**
```powershell
New-NetFirewallRule -DisplayName "WinRMHTTP" -Direction Inbound -LocalPort 5985 -Protocol TCP -Action Allow
New-NetFirewallRule -DisplayName "WinRMHTTPS" -Direction Inbound -LocalPort 5986 -Protocol TCP -Action Allow
```
## Command-prompt
```cmd
netsh advfirewall firewall add rule name=WinRMHTTP dir=in action=allow protocol=TCP localport=5985
netsh advfirewall firewall add rule name=WinRMHTTPS dir=in action=allow protocol=TCP localport=5986
```