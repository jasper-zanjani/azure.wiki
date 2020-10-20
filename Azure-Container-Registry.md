# Tasks
:point_right: [Migrate custom software to Azure App Service using a custom container](https://docs.microsoft.com/en-us/azure/app-service/tutorial-custom-container?pivots=container-linux)
### Create new registry
:point_right: [`New-AzContainerRegistry`](https://docs.microsoft.com/en-us/powershell/module/az.containerregistry/new-azcontainerregistry?view=azps-4.8.0)
```powershell
New-AzContainerRegistry -ResourceGroupName $rg -Name $registry -Sku "Basic" -EnableAdminUser
```
```sh
az acr create --name $registry --resource-group $rg --sku Basic --admin-enabled true
```
### Display repositories in a given registry
```sh
az acr repository list -n $registry
```