- [Notes](#notes)
    - [1.2a: Configure diagnostic settings on resources](#12a-configure-diagnostic-settings-on-resources)
      - [1.2a.1](#12a1)
      - [1.2a.2](#12a2)
      - [1.2a.3](#12a3)
      - [1.2a.4](#12a4)
      - [1.2a.5](#12a5)
      - [1.2a.6](#12a6)
      - [1.2a.7](#12a7)
      - [1.2a.8](#12a8)
    - [1.2b: Create and test alerts](#12b-create-and-test-alerts)
      - [1.2b.01](#12b01)
    - [1.2c: Analyze alerts across subscriptions](#12c-analyze-alerts-across-subscriptions)
    - [1.2e Utilize log search query functions](#12e-utilize-log-search-query-functions)
      - [1.2e.01](#12e01)
      - [1.2e.02](#12e02)
      - [1.2e.03:](#12e03)
      - [1.2e.04:](#12e04)
    - [1.2f Monitor for unused resources](#12f-monitor-for-unused-resources)

AZ-103 | AZ-104 | Tasks
:--- | :--- | :---
[<code>1.2</code>](AZ-103#12-analyze-resource-utilization-and-consumption "Analyze resource utilization and consumption") | - | -

# Notes
A robust monitoring strategy implementing proactive notifications helps to increase uptime and optimize performance. Azure offers **Azure Monitor** and **Azure Advisor**.
- **Azure Monitor** provides a single point of contact for both metrics and logs. 
- **Azure Advisor** is a free, personalized guide to Azure best practices that provides recommendations to help you optimize resources.

**Azure Activity log** is a subscription level log that captures events that range from operational data (i.e. resource creation, deletion) to service health events for a subscription.

Distinction between **metrics** and **logs**:
- Metrics are strictly numerical, while logs can be numerical or textual
- Metrics are continuously collected, while log entries are less predictable

Azure Monitor can create **alert rules** that are built on target resources or resource type and that proactively notify you of the health of resources and can also leverage action groups that automate actions to take in certain conditions.

### 1.2a: Configure diagnostic settings on resources
**Diagnostics logs** are a type of log data that can be configured to send data to other locations, such as a Storage account or **Log Analytics** workspace. Diagnostics logs have to be enabled for each resource to be monitored. Settings can be configured through Portal, ARM APIs, or the Azure Monitor REST APIs. **Azure Activity logs** are another type of data that is surfaced at the subscription level, but lacks resource-level detail.
#### 1.2a.1
Enable diagnostics log collection with a storage account (Portal)
Browse to the resource itself. Alternatively, open **Azure Monitor** and then the **Diagnostics Settings** blade. From there you can view all eligible resouce types and view status of log collection. 
#### 1.2a.2
Enable diagnostics log collection with a storage account (PowerShell)
`Set-AzDiagnostic-Setting` requires resource ID of resource being enabled (can be found with `Get-AzResource`) and resource ID of storage account (passed to `StorageAccountId` parameter).
```powershell
$resource = Get-AzResource -Name $resourceName -ResourceGroupName $resourceGroupName
$storage = Get-AzResource -Name $resourceName -ResourceGroupName $resourceGroupName
Set-AzDiagnosticSetting -ResourceId $resource.ResourceId -StorageAccountId $storage.ResourceId -Enabled $true
```
#### 1.2a.3
Enable diagnostics log streaming to an Event Hub (PowerShell) 
```powershell
$rule = Get-AzServiceBusRule -ResourceGroup $resourceGroupName -Namespace $namespace -Topic $topic -Subscription $subscription -Name $ruleName
Set-AzDiagnosticSetting -ResourceId $resource.ResourceId -ServiceBusRuleId $rule.Id -Enabled $true
```
#### 1.2a.4
Enable diagnostics logs collection in a Log Analytics workspace (PowerShell)
```powershell
$workspace = Get-AzOperationalInsightsWorkspace -Name $workspaceName -ResourceGroupName $resourceGroupName
Set-AzDiagnosticSetting -ResourceId $resource.ResourceId -WorkspaceId $workspace.ResourceId -Enabled $true
```
#### 1.2a.5
Obtain resource ID (Azure CLI)
`az monitor diagnostic-settings create` to enable diagnostic logs. `az resource show` to obtain resource ID.
```sh
resourceId=$(az resource show -resource-group $resourceGroupName -name $resourceName --resource-type $resourceType --query id --output tsv)
```
#### 1.2a.6
Enable diagnostics log collection with a storage account (Azure CLI)
```sh
az monitor diagnostic-settings create --name $diagnosticName --storage-account $storageId --resource $resouceId --resource-group $resourceGroup \
  --logs '[ {
    "category": <categoryName>,
    "enabled": true,
    "retentionPolicy": {
      "days": <numberOfDays>,
      "enabled": true } } ] '
```
#### 1.2a.7
Enable diagnostics log streaming to an Event Hub (Azure CLI)
```sh
az monitor diagnostic-settings create --name $diagnosticName --event-hub $eventHubName --event-hub-rule $eventHubRuleId --resource $targetResourceId \
  --logs '[{
    "category": <categoryName>,
    "enabled": true }]'
```
#### 1.2a.8
Enable diagnostics logs collection in a Log Analytics workspace (Azure CLI)
```sh
az monitor diagnostic-settings create --name $diagnosticName --workspace $logAnalyticsName --resource $resourceId --resouce-group $resourceGroup \
  --logs '[{
    "category": <categoryName>,
    "enabled": true }]'
```
### 1.2b: Create and test alerts
> Task: 1.2b.1 Create an alert rule (Portal)

**Azure Monitor** brings a unified alerting experience to Azure, with a single pane of glass for interacting with metrics, the **Activity Log**, **Log Analytics**, service and resource health and service-specific insights. Alerts have many notification options, including email, SMS, mobile app, voice, and integration with automation. Alerts are centered on but distinct from **alert rules**, which contain:
  - **Name and description**
  - **Target resource**, an Azure resource that generates signals, defines the scope and signals available for the alert.
  - **Signal** (i.e. metric or Activity Log) emitted by target resource. Signals are of 3 types: 
    1. Metrics
    2. Log search queries 
    3. Activity logs
  - **Conditional logic** for alert combines the signal and a logical test to trigger alert.
  - **Action Group** determines what will happen when the alert is trigged. Action groups are themselves resources, and thus located in a subscription and resource group, and have:
    - **Name**
    - **Short name** is used to identify the Action Group in emails and notifications and is limited to 12 characters
    - **Actions** define the configuration for a specific action type. Available types includ:
      - Email/SMS/Push/Voice
      - Azure Function
      - Logic App
      - Webhook
      - ITSM
      - Automation Runbook
  - Severity (0-4)
#### 1.2b.01
Create an alert rule (Portal)
1. **Alerts**
2. **New Alert Rule** button

### 1.2c: Analyze alerts across subscriptions 

Alerts can have 3 states:
- **New** and not reviewed
- **Acknowledged** issue is being actioned by an admin
- **Closed** issue that generated the alerts has been resolved and the alert has been marked as closed

These are changed by admins, not by the Azure platform.

Metrics are the numerical values output by resources and services within Azure. They are collected a 1-minute intervals, identified by a metric name and namespace (category). Metrics can be one-dimensional or have up to 10 dimensions, and have the following properties:
  - **Time** the value was collected
  - **Type** of measurement made
  - **Resource** associated with value
  - **Value**
Metrics can be stored in:
  - Azure Monitor for 93 days
  - **Log Analytics** for 2 years
  - Storage account, where they are treated according to the retention policy and storage limits of the account.
### 1.2e Utilize log search query functions 
Comparison of logs and metrics

Feature               | Logs                        | Metrics
:---                  | :---                        | :---
**Retention**         | Stored in Log Analytics (2 years) | Stored in Monitor for 93 days, but metrics can be sent to Log Analytics and Storage accounts as well
**Properties**        | Varying properties for each log, with support for rich data types such as date and time | Fixed set of properties (or attributes): time, type, resource, value, and (optionally) dimensions.
**Data availability** | Triggered by an event, requiring time to process before they are available for querying | Gathered at intervals and available for immediate querying.

**Log Analytics workspace** is where logs are collected and aggregated. The logs can be queried through Log Analytics or Monitor. Because a workspace is a resource, RBAC can be applied to control access to it. 

A workspace requires:
- **Name** for the workspace
- **Subscription** associated with it
- **Resource group**
- **Location**
- **Pricing tier selection**
#### 1.2e.01
Create a workspace
#### 1.2e.02
Create a workspace (PowerShell, CLI)
#### 1.2e.03:
Collect event and performance data from Windows and Linux machines
#### 1.2e.04:
Create alert rules from within query interface
### 1.2f Monitor for unused resources

**Azure Advisor** offers personalized recommendations across 4 domains:
  - High availability
  - Security
  - Performance
  - Cost\
Virtual machines can be one of the most expensive resources in a cloud implementation, and there are several ways to reduce their cost
  - Deallocate compute when not needed
  - Delete unused virtual machines and allocate them only on demand
  - Right-size VMs so that you don't overuse resources\
Advisor can also identify
  - ExpressRoute circuits that have been "Not Provisioned" for more than 30 days
  - Gateways that have been idle for more than 90 days

Cloudyn
Once a workspace is configured, machines can be onboarded. In order to report telemetry to Log Analytics, they must be running the **Azure Log Analytics (OMS) agent**, which needs to have port 443 open for inbound and outbound traffic on telemetered machines.\
Log Analytics uses the **Kusto** query language. Kusto queries use the pipe character to separate commands, always begin with a scope, are case-sensitive, and generate read-only requests so log entries are only deleted based on retention policy.
Customers on an **Enterprise Agreement** can add up-front commitments to Azure then be billed annually. If the committed spend is exceeded, the overage is billed at the same EA rate. EA customers can create spending quotas and set notification thresholds through the EA Portal.\
3 portals used to manage Azure subscriptions
  1. EA Portal (ea.azure.com) available only to customers with an Enterprise Agreement
  2. Account Portal
  3. Azure Portal, includes Azure Cost Management

Enable Cloudyn (Portal)
1. Open **Cost Management + Billing**
2. Open **Cost Management**
3. Click Cloudyn
4. Register with Cloudyn