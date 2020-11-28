
Azure was announced in 2008 and publicly released in 2010 after earlier experiments in cloud computing like Whitehorse and RedDog. In fact, references to the "classic" model predating the Azure Resource Manager (ARM) actually refer to RedDog: the "classic" portal was also known as "RedDog Front-End".

A pattern common to Azure is that of a service being implemented in two resource types, one of which determines important configuration settings shared by all instances of the service which are contained within it.

Service | Meta-resource | Inner resource | Description
--- | --- | --- | ---
Dedicated Host | Host group | Host | **Dedicated hosts** are implemented in **host groups**, which determine available fault domains, availability zones, and other options for **hosts**.
App Service | App Service Plan | App Service (Web App)
Backup | Recovery Services Vault | Backup items | 

# Sources
- [Linux administration in Azure](https://azure.microsoft.com/en-us/resources/hands-on-linux-administration-on-azure/)

## To-do
- Complete the documentation on setting up [MFA](Azure-AD#enable-mfa).
  - Successfully started trial and assigned license to a Global Administrator, but still not able to start a Conditional Access policy, as directed by the [documentation](https://docs.microsoft.com/en-in/azure/active-directory/authentication/tutorial-enable-azure-mfa#create-a-conditional-access-policy)
  - Still need to try enabling MFA for [Azure Backup](Azure-Backup#enable-mfa)
