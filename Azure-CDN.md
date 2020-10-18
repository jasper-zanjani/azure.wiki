# Notes
Azure CDN does not figure prominently in the AZ-104 exam.

Users can use Azure as a CDN cache, reducing load from website. Content is cached by the CDN until its **time-to-live (TTL)** elapses, which can be controlled in the HTTP response from the origin server.

Permanently removing content from the CDN requires it be first removed from the origin servers, meaning if the content is in a storage account it should be set to private or deleted from the storage, or the container itself should be deleted. Cached copies may remain in the CDN endpoint until the TTL has expired, unless it is **purged**.

## Price
There are 4 pricing tiers available within Azure CDN:
1. Azure CDN Standard from Microsoft, which does not offer dynamic site acceleration (DSA) (cf. Azure Front Door Service)
2. Azure CDN Standard from Akamai
3. Azure CDN Standard from Verizon
4. Azure CDN Premium from Verizon, for which caching is configured using a rules engine.

# Tasks
### Create new profile
AZ-103: p. 140

![](img/az-cdn-profile.jpg)

1. Click **Create a resource** 
2. Click **Web**
3. Click **CDN**, opening the CDN profile blade
4. Specify name for the profile, name of the resource group, region, and pricing tier.
5. Click **Create**

### Create endpoint
AZ-103: p. 141

![](az-cdn-endpoint.jpg)

Add an endpoint to a CDN profile (Portal)
1. Open the CDN Profile
2. Click **+ Endpoint** button
3. Specify unique name, configuration for origin settings such as type, host header, and origin port for HTTP and HTTPS.
4. Click **Add** button

### Publish content
Publish content in a CDN endpoint (Portal)
1. Create a new CDN profile
2. Add an endpoint to the profile