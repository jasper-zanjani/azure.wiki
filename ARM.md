![](img/arm.png)
**Azure Resource Manager (ARM)** is the interface for managing and organizing cloud resources. <sup>[?](https://docs.microsoft.com/en-us/learn/modules/build-azure-vm-templates/2-define-templates)</sup> 

An ARM **template** is a JSON file that precisely defines all ARM resources in a deployment. An ARM template can be deployed into a resource group as a single operation.

ARM templates are typically adapted from existing **Azure Quickstart** templates, which are contributed by the community and hosted on a [gallery](https://azure.microsoft.com/resources/templates). The **Azure Resource Manager Visualizer** assists users in seeing what the template will do before actually deploying.

The **Custom Script Extension** is a way to run scripts on Azure VMs and represents one of the ways to automate configuration of new deployments. <sup>[?](https://docs.microsoft.com/en-us/learn/modules/build-azure-vm-templates/5-add-a-resource?pivots=windows-cloud)</sup>

## Structure
An ARM template can have the following sections.
- [`resources`](#resources) contains definitions of the deployment's resources
- [`functions`](#functions)
- [`outputs`](#outputs)
- [`parameters`](#parameters)
- [`variables`](#variables) make templates easier to maintain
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
"resources": [
{
  "type": "Microsoft.Network/publicIPAddresses",
  "name": "[variables('publicIPAddressName')]",
  "location": "[parameters('location')]",
  "apiVersion": "2018-08-01",
  "properties": {
    "publicIPAllocationMethod": "Dynamic",
    "dnsSettings": {
      "domainNameLabel": "[parameters('dnsLabelPrefix')]"
    }
  }
}
],
```
### Parameters
```json
"parameters": {
  "adminUsername": {
    "type": "string",
    "metadata": {
      "description": "Username for the Virtual Machine."
    }
  },
  "adminPassword": {
    "type": "securestring",
    "metadata": {
      "description": "Password for the Virtual Machine."
    }
  }
}
```
### Variables
```json
"variables": {
  "nicName": "myVMNic",
  "addressPrefix": "10.0.0.0/16",
  "subnetName": "Subnet",
  "subnetPrefix": "10.0.0.0/24",
  "publicIPAddressName": "myPublicIP",
  "virtualNetworkName": "MyVNET"
}
```
### Functions
Create a globally unique name, useful for some resources that require it. `concat` is a built-in function.
```json
"functions": [
  {
    "namespace": "contoso",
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
          "value": "[concat(toLower(parameters('namePrefix')), uniqueString(resourceGroup().id))]"
        }
      }
    }
  }
],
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