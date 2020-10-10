:hammer_and_wrench: Tasks:
- [Tag a RG](Task-RG#tag)
- [Delete a RG](Task-RG#delete)

- App Service SSL certificates need to be deleted from each App Service before moving it to a new resource group.
- VNet peering has to be disabled before moving a VNet, and a VNet can **only** be moved within the same subscription.

## Resource groups
A **resource group** is a container that holds related resources for an Azure solution.
- A resource may only be contained within a single resource group. 
- A resource group may not contain another resource group. 
- Resources from different resource groups can interact with one another. 
- Resource groups can be used to scope both access control and policy. 
- Finally, a resource group is created in a location, which specifies where its metadata is stored. 

