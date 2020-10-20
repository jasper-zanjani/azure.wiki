# Tasks
### List available runtimes

```sh
az webapp list-runtimes --linux
```
### Create new Azure App Service plan
:point_right: [`New-AzAppServicePlan`](https://docs.microsoft.com/en-us/powershell/module/az.websites/new-azappserviceplan?view=azps-4.8.0)
```powershell
New-AzAppServicePlan -ResourceGroupName "Default-Web-WestUS" -Name "ContosoASP" -Location "West US" -Tier "Basic" -NumberofWorkers 2 -WorkerSize "Small"
```
:point_right: [`az appservice plan create`](https://docs.microsoft.com/en-us/cli/azure/appservice/plan?view=azure-cli-latest#az_appservice_plan_create)
```sh
az appservice plan create -g $g -n $p --is-linux
```
### Create new web app
```powershell
New-AzWebApp -Name $n -Location $l -ResourceGroupName $g -AppServicePlan $p
```
```sh
az webapp create -n $n -g $g --plan $p
```
### Deploy image from [ACR](Azure-Container-Registry)
:point_right: [Tutorial: build and run a custom image in Azure App Service](https://docs.microsoft.com/en-us/azure/app-service/tutorial-custom-container?pivots=container-linux)
```sh
az webapp create --name $n --resource-group $g --plan $p --deployment-container-image-name $registry.azurecr.io/$image:latest
az webapp config appsettings set -n $n -g $g --settings "WEBSITES_PORT=8000"

# Service principal ID
$p = az webapp identity assign -n $n -g $g --query principalId -o tsv
$s = az account show --query id --output tsv

# Grant web app permission to access the container registry
az role assignment create --assignee $p --scope /subscriptions/$s/resourceGroups/$g/provides/Microsoft.ContainerRegistry/registries/$registry
```
Deploy image (note that `$registry` is specified twice in this command)
```sh
az webapp config container set -n $n -g $g --docker-custom-image-name $registry.azurecr.io/$image:latest --docker-registry-server-url https://$registry.azurecr.io
```
Restart web app after making changes
```sh
az webapp restart -n $n -g $g
```