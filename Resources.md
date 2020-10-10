:hammer_and_wrench: Tasks:
- [Tag a RG](Task-RG#tag)
- [Delete a RG](Task-RG#delete)

- App Service SSL certificates need to be deleted from each App Service before moving it to a new resource group.
- VNet peering has to be disabled before moving a VNet, and a VNet can **only** be moved within the same subscription.

## Resource groups
A resource group may not be nested within another, and although a resource may only be associated with a single resource group at a time, they can be moved around at will and resources from different resource groups can interact with one another. Resource groups can also be used to scope both access control and policy. Finally, a resource group is created in a location, which specified where its metadata is stored. Automating the creation and configuration of resources is recommended for consistent environments. To do this, use **Resource Manager templates**, which are JSON files that define the infrastructure and configuration of Azure resources.

Resource Manager template required properties:
  - $schema
  - `contentVersion`
  - `resources`

Optional properties:
  - `parameters`
  - `variables`
  - `functions`
  - `outputs`

