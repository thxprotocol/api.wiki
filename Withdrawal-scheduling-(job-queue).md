One job that processes all scheduled withdrawals and fails and reschedules if pricing is not ok, 
The job will query for withdrawals with a filter that only selects 
```
{ withdrawalId: { $exists: false } }, failReason: { $exists: false } || '' }
```

### Order Persistence
If gas price conditions are not ok, job will fail and restarted with the same order of scheduled withdrawals, but without withdrawals that are already processed. Those 

### Job Processor Availability 
One job processor per pool gas admin will solve the issue where one high usage pool blocks withdrawals for other pools

### Concurrency 
* If multiple instances of Agenda exist only one should be allowed to process jobs at a time
- If the job processor is locked newly scheduled withdrawals will not be part of the running job but instead scheduled (in order) for the next run
- If the job processor is not locked it should start immediately when a withdrawal is scheduled

### Failed jobs
- If the job processor fails on a run it should store the failReason on the currently processed withdrawal
- If the failReason is not gas pricing related the withdrawal should not be part of the next run
- If the job processor completes it will start again in 5 seconds.

### High processing demand
- If withdrawal processing demand is high, and gas pricing is ok, the list of scheduled withdrawals will be ordered upon request and contain all items that are not processed yet.
- If withdrawal processing demand is high, but gas pricing is not ok, jobs will fail and still not have withdrawalId set. 