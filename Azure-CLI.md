- [Querying command output](#querying-command-output)
- [Invoke a command on a VM](#invoke-a-command-on-a-vm)
- [Install DevOps CLI](#install-devops-cli)
- [Display help for Azure Devops extension](#display-help-for-azure-devops-extension)
- [Display help for a command group](#display-help-for-a-command-group)
- [Create a pipeline interactively](#create-a-pipeline-interactively)

#### Querying command output
Use `--query` to execute a **JMESPath** query on the results of commands. 
#### Invoke a command on a VM
```sh
# Run a shell script, `$script` can be supplied inline
az vm run-command invoke --command-id RunShellScript --scripts $script

# Parameters can be passed to the script argument
az vm run-command invoke --command-id RunShellScript --scirpts 'echo $1 $2' --parameters hello world

# Run a PowerShell script
az vm run-command invoke --command-id RunPowerShellScript -n Socrates -g RG 

# Run a script file
az vm run-command invoke --command-id RunPowerShellScript -n Socrates -g RG --scripts @script.ps1 --parameters 'arg1=somefoo' 'arg2=somebar'
```
Available values for **command-id** can be enumerated:
```sh
az vm run-command list
```
#### Install DevOps CLI
```sh
az extension add --name azure-devops
```
#### Display help for Azure Devops extension
```sh
az devops -h
```
#### Display help for a command group
```sh
az pipelines --help
```
#### Create a pipeline interactively
This command will produce interactive prompts to fill in parameters.
```sh
az pipelines create --name "Express.CI"
```