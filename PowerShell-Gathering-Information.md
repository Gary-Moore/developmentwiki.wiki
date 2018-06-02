## Get-Counter
The Get-Counter cmdlet gets live, real-time performance counter data directly from the performance monitoring instrumentation in the Windows family of operating systems. You can use it to get performance data from the local or remote computers at the sample interval that you specify.

Without parameters, this cmdlet gets counter data for a set of system counters.

#### Get all of the counter sets on the local computer
```
Get-Counter -ListSet *
```
#### Get the Memory Performance Counter

```
Get-Counter -ListSet *memory* | where CounterSetName -eq 'Memory'
```
#### Select the Memory Counter Paths
```
Get-Counter -ListSet *memory* | where CounterSetName -eq 'Memory' | select -expand Paths
```
#### Get the Committed Bytes In Use Counter
```
get-counter "\memory\% Committed Bytes In Use"
```

https://docs.microsoft.com/en-gb/powershell/module/Microsoft.PowerShell.Diagnostics/Get-Counter?view=powershell-5.1