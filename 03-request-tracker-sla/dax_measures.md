# DAX measures (Request Tracker)

All measures sit on the `Requests` table, which loads only valid records (`Valid_Record = Y`, 390 of 400 rows).

```
Total Requests = COUNTROWS(Requests)
Open Requests = CALCULATE([Total Requests], Requests[Status] = "Open")
Closed Requests = CALCULATE([Total Requests], Requests[Status] = "Closed")
Overdue Open = SUM(Requests[Overdue_Flag])
SLA Met = CALCULATE([Total Requests], Requests[SLA_Result] = "Met")
SLA Breached = CALCULATE([Total Requests], Requests[SLA_Result] = "Breached")
SLA Compliance % = DIVIDE([SLA Met], [SLA Met] + [SLA Breached], 0)
Avg Days To Close = CALCULATE(AVERAGE(Requests[Elapsed_Days]), Requests[Status] = "Closed")
```

SLA compliance counts only requests that are already Met or Breached. Requests still open and not yet due are left out.
