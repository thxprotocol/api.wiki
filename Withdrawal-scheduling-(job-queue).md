### Order Persistence
Withdrawals are created for `POST /withdrawal`, `POST /rewards/:id/claim` and `POST /rewards/:id/give` requests. These controllers all end with creating a Withdrawal in the database and setting the createdAt property. If gas price conditions are not ok during processing of the job, job will fail and restart with the same order of scheduled withdrawals, but without withdrawals that are already processed. Those 

The job will query for withdrawals with this filter:
```
{ withdrawalId: { $exists: false } }, failReason: { $exists: false } || '' }
```
The job will sort the result with this filter:
```
{ sort: { createdAt: -1 } } 
```
### Job Processor Availability 
One job processor per pool gas admin will solve the issue where one high usage pool blocks withdrawals for other pools

### Concurrency 
* If multiple instances of Agenda exist only one should be allowed to process jobs at a time. Agenda.maxConcurrency is set to `1` for this.
- If the job processor is locked newly scheduled withdrawals will not be part of the running job but instead scheduled (in order) for the next run.
- If the job processor is not locked it should start immediately when a withdrawal is scheduled

### Failed jobs
- If the job processor fails on a run it should store the failReason on the currently processed withdrawal
- If the failReason is not gas pricing related the withdrawal should not be part of the next run
- If the job processor completes it will start again in 5 seconds.

### High processing demand
- If withdrawal processing demand is high, and gas pricing is ok, the list of scheduled withdrawals will be ordered upon request and contain all items that are not processed yet.
- If withdrawal processing demand is high, but gas pricing is not ok, jobs will fail and still not have withdrawalId set. 