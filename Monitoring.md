- [Notes](#notes)
  - [Logs and metrics](#logs-and-metrics)
    - [Metrics](#metrics)
    - [Logs](#logs)
  - [Log Analytics workspace](#log-analytics-workspace)
  - [Alerts](#alerts)
    - [Actions](#actions)
  - [Create an alert rule](#create-an-alert-rule)
      - [Portal](#portal)
  - [Query against logs](#query-against-logs)
  - [Log Analytics workspace](#log-analytics-workspace-1)
    - [Create](#create)
      - [1.2e.03:](#12e03)
      - [1.2e.04:](#12e04)
    - [1.2f Monitor for unused resources](#12f-monitor-for-unused-resources)
- [Tasks](#tasks)
  - [Diagnostics log collection with a storage account](#diagnostics-log-collection-with-a-storage-account)
      - [Portal](#portal-1)
      - [PowerShell](#powershell)
      - [Azure CLI](#azure-cli)
  - [Diagnostics log streaming to an Event Hub](#diagnostics-log-streaming-to-an-event-hub)
      - [PowerShell](#powershell-1)
      - [Azure CLI](#azure-cli-1)
  - [Diagnostics log collection in a Log Analytics workspace](#diagnostics-log-collection-in-a-log-analytics-workspace)
      - [PowerShell](#powershell-2)
      - [Azure CLI](#azure-cli-2)
  - [Enable Cloudyn](#enable-cloudyn)

AZ-103 | AZ-104 | Tasks
:--- | :--- | :---
[<code>1.2</code>](AZ-103#12-analyze-resource-utilization-and-consumption "Analyze resource utilization and consumption") | - | -

# Notes
A robust monitoring strategy implementing proactive notifications helps to increase uptime and optimize performance. Azure offers **Azure Monitor** and **Azure Advisor**.
- **Azure Monitor** brings a unified alerting experience to Azure, with a single pane of glass for interacting with metrics, the **Activity Log**, **Log Analytics**, service and resource health and service-specific insights. 
  - Alerts can be filtered by subscription (maximum of 5), resource group (maximum of 1), resource type (available selections depend on resources deployed to selected group) time range (past hour, past day, past week, and past 30 days), and other criteria.
  - Azure Monitor can create [**alert rules**](#alerts) that are built on target resources or resource type and that proactively notify you of the health of resources and can also leverage action groups that automate actions to take in certain conditions.
- **Azure Advisor** is a free, personalized guide to Azure best practices that provides recommendations to help you optimize resources. Azure Advisor offers personalized recommendations across 4 domains: High availability, Security, Performance, and Cost

Virtual machines can be one of the most expensive resources in a cloud implementation, and there are several ways to reduce their cost
- Deallocate compute when not needed
- Delete unused virtual machines and allocate them only on demand
- Right-size VMs so that you don't overuse resources\
Advisor can also identify
- ExpressRoute circuits that have been "Not Provisioned" for more than 30 days
- Gateways that have been idle for more than 90 days

## Logs and metrics
Distinction between **metrics** and **logs**:
- Metrics are strictly numerical, while logs can be numerical or textual
- Metrics are continuously collected, while log entries are less predictable

Feature               | Logs                        | Metrics
:---                  | :---                        | :---
**Retention**         | Stored in Log Analytics (2 years) | Stored in Monitor for 93 days, but metrics can be sent to Log Analytics and Storage accounts as well
**Properties**        | Varying properties for each log, with support for rich data types such as date and time | Fixed set of properties (or attributes): time, type, resource, value, and (optionally) dimensions.
**Data availability** | Triggered by an event, requiring time to process before they are available for querying | Gathered at intervals and available for immediate querying.

### Metrics
Metrics are the numerical values output by resources and services within Azure. They are collected a 1-minute intervals, identified by a metric name and namespace (category). Metrics can be one-dimensional or have up to 10 dimensions, and have the following properties:
- **Time** the value was collected
- **Type** of measurement made
- **Resource** associated with value
- **Value**

Metrics can be stored in:
- Azure Monitor for 93 days
- Log Analytics for 2 years
- Storage account, where they are treated according to the retention policy and storage limits of the account.

### Logs
Types of log data:
- **Diagnostics logs** (including **resource logs** and **tenant logs**) are a type of log data that can be configured to send data to other locations, such as a Storage account or **Log Analytics** workspace. Diagnostics logs have to be enabled for each resource to be monitored, and not all resource types support diagnostic logs. Of those that do, not all resources support a retention policy or sending metric data.
- **Azure Activity logs** is a subscription level log that captures events that range from operational data (i.e. resource creation, deletion) to service health events for a subscription, but lacks resource-level detail..
- **Guest telemetry** can relay logs from VMs with the use of diagnostics agents

## Log Analytics workspace
**Log Analytics workspace** is where logs are collected and aggregated. The logs can be queried through Log Analytics or Monitor. Because a workspace is a resource, RBAC can be applied to control access to it. 

A workspace requires:
- **Name** for the workspace
- **Subscription** associated with it
- **Resource group**
- **Location**
- **Pricing tier selection**

## Alerts
Alerts can be created from the Alerts pane in the Monitor blade:
![](img/az-monitor-alerts.png)

Most resource blades also have Alerts in the resource menu under Monitoring.

**Alert rules**, which are used to generate alerts, contain
- **Target resource**, an Azure resource that generates signals, defines the scope and signals available for the alert.
- **Signal** (i.e. metric or Activity Log) emitted by target resource. Signals are of 3 types: 
  1. Metrics
  2. Log search queries 
  3. Activity logs
- **Conditional logic** for alert combines the signal and a logical test to trigger alert.
- **Action Group** determines what will happen when the alert is trigged. Action groups are themselves resources, and thus located in a subscription and resource group, and have:
  - **Name**
  - **Short name** is used to identify the Action Group in emails and notifications and is limited to 12 characters
  - [**Actions**](#actions) define the configuration for a specific action type. 
- Severity (0-4)

Alerts can have 3 states:
- **New** and not reviewed
- **Acknowledged** issue is being actioned by an admin
- **Closed** issue that generated the alerts has been resolved and the alert has been marked as closedAlerts have many notification options, including email, SMS, mobile app, voice, and integration with automation. 

### Actions
A single action group can trigger multiple actions. Available types include: Email/SMS/Push/Voice, Azure Function, Logic App, Webhook, ITSM, and Automation Runbook
- **IT Service Management Connector** up to 10 ITSM actions can be configured with an ITSM connection
  - Supported providers include ServiceNow, System Center Service Manager, Provance, and Cherwell :point_right: [Connect Azure to ITSM tools using ITSMC](https://docs.microsoft.com/en-us/azure/azure-monitor/platform/itsmc-overview)
- Webhook :point_right: [Webhooks](https://docs.microsoft.com/azure/monitoring-and-diagnos-tics/insights-webhooks-alerts)
- Runbook runs in Azure Automation Service [Runbooks](https://azure.microsoft.com/blog/automatically-remediate-azure-vm-alerts-with-automation-run-books/)

## Create an alert rule
:point_right: [Create, view, and manage activity log alerts by using Azure Monitor](https://docs.microsoft.com/en-us/azure/azure-monitor/platform/alerts-activity-log)

![](img/manage-action-groups.png)

![](img/create-new-alert-rule-options.png)

## Query against logs



## Log Analytics workspace
### Create
Create a workspace (PowerShell, CLI)
#### 1.2e.03:
Collect event and performance data from Windows and Linux machines
#### 1.2e.04:
Create alert rules from within query interface
### 1.2f Monitor for unused resources



Cloudyn
Once a workspace is configured, machines can be onboarded. In order to report telemetry to Log Analytics, they must be running the **Azure Log Analytics (OMS) agent**, which needs to have port 443 open for inbound and outbound traffic on telemetered machines.

Log Analytics uses the **Kusto** query language. Kusto queries use the pipe character to separate commands, always begin with a scope, are case-sensitive, and generate read-only requests so log entries are only deleted based on retention policy.
Customers on an **Enterprise Agreement** can add up-front commitments to Azure then be billed annually. If the committed spend is exceeded, the overage is billed at the same EA rate. EA customers can create spending quotas and set notification thresholds through the EA Portal.

3 portals used to manage Azure subscriptions
  1. EA Portal (ea.azure.com) available only to customers with an Enterprise Agreement
  2. Account Portal
  3. Azure Portal, includes Azure Cost Management



# Tasks
## Diagnostics log collection with a storage account

Browse to the resource itself. Alternatively, open **Azure Monitor** and then the **Diagnostics Settings** blade. From there you can view all eligible resouce types and view status of log collection. 

```powershell
$resource = Get-AzResource -Name $resourceName -ResourceGroupName $resourceGroupName
$storage = Get-AzResource -Name $resourceName -ResourceGroupName $resourceGroupName
Set-AzDiagnosticSetting -ResourceId $resource.ResourceId -StorageAccountId $storage.ResourceId -Enabled $true
```

```sh
resourceId=$(az resource show -resource-group $resourceGroupName -name $resourceName --resource-type $resourceType --query id --output tsv)
az monitor diagnostic-settings create --name $diagnosticName --storage-account $storageId --resource $resouceId --resource-group $resourceGroup \
  --logs '[ {
    "category": <categoryName>,
    "enabled": true,
    "retentionPolicy": {
      "days": <numberOfDays>,
      "enabled": true } } ] '
```
## Diagnostics log streaming to an Event Hub

```powershell
$rule = Get-AzServiceBusRule -ResourceGroup $resourceGroupName -Namespace $namespace -Topic $topic -Subscription $subscription -Name $ruleName
Set-AzDiagnosticSetting -ResourceId $resource.ResourceId -ServiceBusRuleId $rule.Id -Enabled $true
```

```sh
resourceId=$(az resource show -resource-group $resourceGroupName -name $resourceName --resource-type $resourceType --query id --output tsv)
az monitor diagnostic-settings create --name $diagnosticName --event-hub $eventHubName --event-hub-rule $eventHubRuleId --resource $resourceId \
  --logs '[{
    "category": <categoryName>,
    "enabled": true }]'
```
## Diagnostics log collection in a Log Analytics workspace

```powershell
$workspace = Get-AzOperationalInsightsWorkspace -Name $workspaceName -ResourceGroupName $resourceGroupName
Set-AzDiagnosticSetting -ResourceId $resource.ResourceId -WorkspaceId $workspace.ResourceId -Enabled $true
```

```sh
az monitor diagnostic-settings create --name $diagnosticName --workspace $logAnalyticsName --resource $resourceId --resouce-group $resourceGroup \
  --logs '[{
    "category": <categoryName>,
    "enabled": true }]'
```
## Enable Cloudyn
1. Open **Cost Management + Billing**
2. Open **Cost Management**
3. Click Cloudyn
4. Register with Cloudyn