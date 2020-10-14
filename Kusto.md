# Kusto Query Language
:point_right: [Azure Data Explorer documentation](https://docs.microsoft.com/en-us/azure/data-explorer/)]
- Explore tutorials

Kusto is a case-sensitive query language used with Azure Log Analytics and Azure Data Explorer.

Select columns to include, rename, or drop
```kusto
T
| project
    X=C,                       // Rename column C to X
    A=2*B,                     // Calculate a new column A from the old B
    C=strcat("-",tostring(C)), // Calculate a new column C from the old C
    B=2*B                      // Calculate a new column B from the old B
```
## Examples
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
Movies | project title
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