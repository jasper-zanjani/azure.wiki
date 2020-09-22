**Web Apps** represent Azure's **PaaS** product. It is part of the **App Service** family, which include:
- Mobile Apps
- API Apps
- Logic Apps

Each App Service resource is associated with a **service plan**, which defines the amount of resources available.\
Service plan tiers:
- **Free/Shared**: uses a shared infrastructure with minimal storage. No options for deploying different staged versions, routing of traffic, or backups
- **Basic**: Dedicated compute for app, including avaiilability of SSL and manual scaling of app instance number.
- **Standard**: Daily backups, automatic scaling of app instances, deployment slots, and user routing with Traffic Manager
- **Premium**: more frequent backups, increased storage, and greater number of deployment slots and instance scaling options.