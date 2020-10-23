- [Azure Data Explorer](#azure-data-explorer)
- [Kusto Query Language](#kusto-query-language)
  - [Syntax](#syntax)
    - [project](#project)
    - [take](#take)
    - [count](#count)
  - [Examples](#examples)
    - [Movies](#movies)
- [Tasks](#tasks)
    - [Create cluster](#create-cluster)
    - [Start new table](#start-new-table)

# Azure Data Explorer
**Azure Data Explorer (ADX)** has two architectural elements
- **Data Management**
- **Engine**

ADX does not hold large tables in a single table, rather it automatically shards them into **Extents**

# Kusto Query Language
- :point_right: [Azure Data Explorer documentation](https://docs.microsoft.com/en-us/azure/data-explorer/)
- :point_right: [How to start with Microsoft Azure Data Explorer](https://app.pluralsight.com/courses/2413d815-291e-4af4-a048-566402102229/table-of-contents)
- :point_right: [KQL quick reference](https://docs.microsoft.com/en-us/azure/data-explorer/kql-quick-reference)
- :point_right: [SQL to Kusto cheat sheet](https://docs.microsoft.com/en-us/azure/data-explorer/kusto/query/sqlcheatsheet)
- :point_right: [Kusto.Explorer](https://docs.microsoft.com/en-us/azure/data-explorer/kusto/tools/kusto-explorer)

Kusto is a case-sensitive query language used with Azure Log Analytics and Azure Data Explorer. In Kusto documentation, "`T`" is a placeholder for a table.

## Syntax
### project
Select columns to include, rename, or drop
```kusto
T
| project
    X=C,                       // Rename column C to X
    A=2*B,                     // Calculate a new column A from the old B
    C=strcat("-",tostring(C)), // Calculate a new column C from the old C
    B=2*B                      // Calculate a new column B from the old B
```
### take
:point_right: [take](https://docs.microsoft.com/en-us/azure/data-explorer/kusto/query/takeoperator)
### count
:point_right: [count](https://docs.microsoft.com/en-us/azure/data-explorer/kusto/query/countoperator)

Shorthand for `summarize count()`
## Examples
### Movies
id    | title               | director        | year | length_minutes
:---  | :---                | :---            | :--- | :---
1     | Toy Story           | John Lasseter   | 1995 | 81
2     | A Bug's Life        | John Lasseter   | 1998 | 95
3     | Toy Story 2         | John Lasseter   | 1999 | 93
4     | Monsters, Inc.      | Pete Docter     | 2001 | 92
5     | Finding Nemo        | Andrew Stanton  | 2003 | 107
6     | The Incredibles     | Brad Bird       | 2004 | 116
7     | Cars                | John Lasseter   | 2006 | 117
8     | Ratatouille         | Brad Bird       | 2007 | 115
9     | WALL-E              | Andrew Stanton  | 2008 | 104
10    | Up                  | Pete Docter     | 2009 | 101
11    | Toy Story 3         | Lee Unkrich     | 2010 | 103
12    | Cars 2              | John Lasseter   | 2011 | 120
13    | Brave               | Brenda Chapman  | 2012 | 102
14    | Monsters University | Dan Scanlon     | 2013 | 110

Find the title of each film
```kusto
Movies 
| project title
```
Number of reporting computers each hour <sup>AZ-103: 53</sup>
```kusto
Heartbeat 
| summarize dcount(ComputerIP) by bin(TimeGenerated, 1h) 
| render timechart
```
List top 10 VMs with most error events over the past day <sup>MeasureUp</sup>
```kusto
Event
| where (EventLevelName == "Error")
| where (TimeGenerated > ago(1days))
| summarize ErrorCount = count() by Computer
| top 10 by ErrorCount desc
```

# Tasks
Kusto clusters can be provisioned and Kusto databases created and manipulated using both PowerShell and Azure CLI.

The Azure CLI `kusto` module will not be supported after 01/01/2021.

```sh
az extension add -n kusto
```

### Create cluster
:point_right: [`New-AzKustoCluster`](https://docs.microsoft.com/en-us/powershell/module/az.kusto/new-azkustocluster?view=azps-4.8.0)
```powershell
New-AzKustoCluster -ResourceGroupName testrg -Name testnewkustocluster -Location 'East US' -SkuName Standard_D11_v2 -SkuTier Standard -EnableDoubleEncryption true
```
:point_right: [`az kusto cluster create`](https://docs.microsoft.com/en-us/cli/azure/kusto/cluster?view=azure-cli-latest#az_kusto_cluster_create)
```sh
az kusto cluster create --name --resource-group --sku
```
:point_right: [`az kusto database`](https://docs.microsoft.com/en-us/cli/azure/kusto/database?view=azure-cli-latest)
```sh
az kusto database create
```
### Start new table
Create table
```
.create table starships (Name:string, Registry:string, Class:string, Crew:int32)
```
Import data
```js
.ingest into table T h'https://website/data.csv' with (ignoreFirstRecord=true)
```
Alternatively, define a new [`datatable`](https://docs.microsoft.com/en-us/azure/data-explorer/kusto/query/datatableoperator?pivots=azuredataexplorer) inline
```js
let starships = datatable(Name:string,Class:string,Registry:string,Crew:int)
[
  "USS Enterprise", "Constitution","NCC-1701",203,
  "USS Constitution","Constitution","NCC-1700",204,
  "USS Defiant","Defiant","NX-74205",50,
  "USS Voyager","Intrepid","NCC-74656",141,
  "USS Enterprise","Galaxy","NCC-1701-D",6000,
  "USS Reliant","Miranda","NCC-1864",35
];
starships | search  "enterprise";
```
