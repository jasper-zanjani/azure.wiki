![](img/arm.png)
**Azure Resource Manager (ARM)** is the interface for managing and organizing cloud resources. <sup>[?](https://docs.microsoft.com/en-us/learn/modules/build-azure-vm-templates/2-define-templates)</sup> 

An ARM **template** is a JSON file that precisely defines all ARM [resources](Resources) in a deployment. An ARM template can be deployed into a [resource group](Resources#resource-groups) as a single operation.

ARM templates are typically adapted from existing **Azure Quickstart** templates, which are contributed by the community and hosted on a [gallery](https://azure.microsoft.com/resources/templates). The **Azure Resource Manager Visualizer** assists users in seeing what the template will do before actually deploying.

The **Custom Script Extension** is a way to run scripts on Azure VMs and represents one of the ways to automate configuration of new deployments. <sup>[?](https://docs.microsoft.com/en-us/learn/modules/build-azure-vm-templates/5-add-a-resource?pivots=windows-cloud)</sup>

## Structure
A template **must** have at least the following sections.
- `$schema`
- `contentVersion`
- [`resources`](#resources "Contains definitions of the deployment's resources")

A template may have the following optional sections
- [`parameters`](#parameters)
- [`variables`](#variables "Make templates easier to maintain")
- [`functions`](#functions)
- [`outputs`](#outputs)

```json
{
  "$schema": "http://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json#",
  "contentVersion": "",
  "parameters": {  },
  "variables": {  },
  "functions": [  ],
  "resources": [  ],
  "outputs": {  }
}
```


### Resources
Create a public IP address.
```json
{ "type": "Microsoft.Network/publicIPAddresses",
  "apiVersion": "2018-08-01",
  "name": "[variables('publicIPAddressName')]",
  "location": "[parameters('location')]",
  "properties": {
    "publicIPAllocationMethod": "Dynamic",
    "dnsSettings": {
      "domainNameLabel": "[parameters('dnsLabelPrefix')]" } } }
```
```json
{ "type": "Microsoft.Storage/storageAccounts",
  "apiVersion": "2019-06-01",
  "name": "[variables('storageAccountName')]",
  "location": "[parameters('location')]",
  "sku": {
    "name": "[parameters('storageAccountType')]"
  },
  "kind": "StorageV2",
  "properties": {} }
```
### Parameters
```json
"adminUsername": {
  "type": "string",
  "metadata": {
    "description": "Username for the Virtual Machine." }},
"adminPassword": {
  "type": "securestring",
  "metadata": {
    "description": "Password for the Virtual Machine." }}
```

[Simple storage account](https://github.com/Azure/azure-quickstart-templates/blob/master/101-storage-account-create/azuredeploy.json#L27)
```json
{ "storageAccountType": {
    "type": "string",
    "defaultValue": "Standard_LRS",
    "allowedValues": [
      "Standard_LRS",
      "Standard_GRS",
      "Standard_ZRS",
      "Premium_LRS" ],
    "metadata": {
      "description": "Storage Account type" }},
  "location": {
    "type": "string",
    "defaultValue": "[resourceGroup().location]",
    "metadata": {
      "description": "Location for all resources." }}}
```
### Variables
```json
{ "nicName": "myVMNic",
  "addressPrefix": "10.0.0.0/16",
  "subnetName": "Subnet",
  "subnetPrefix": "10.0.0.0/24",
  "publicIPAddressName": "myPublicIP",
  "virtualNetworkName": "MyVNET" }
```
[Simple storage account](https://github.com/Azure/azure-quickstart-templates/blob/master/101-storage-account-create/azuredeploy.json#L27)
```json
{ "storageAccountName": "[concat('store', uniquestring(resourceGroup().id))]" },
```
### Functions
Create a globally unique name, useful for some resources that require it. `concat` is a built-in function.
```json
[ 
  { "namespace": "contoso",
    "members": {
      "uniqueName": {
        "parameters": [
          {
            "name": "namePrefix",
            "type": "string"
          }
        ],
        "output": {
          "type": "string",
          "value": "[concat(toLower(parameters('namePrefix')), uniqueString(resourceGroup().id))]" }}}}
]
```
### Outputs
```json
"outputs": {
  "hostname": {
    "type": "string",
    "value": "[reference(variables('publicIPAddressName')).dnsSettings.fqdn]"
  }
}
```
[Standard storage account](https://github.com/Azure/azure-quickstart-templates/tree/master/101-storage-account-create)
```json
{
  "$schema": "http://schema.management.azure.com/schemas/2015-01-01/deploymentTemplate.json#",
  "contentVersion": "",
  "parameters": {  },
  "variables": {  },
  "functions": [  ],
  "resources": [  ],
  "outputs": {
    "storageAccountName": {
      "type": "string",
      "value": "[variables('storageAccountName')]"
    }
  }
}
```
