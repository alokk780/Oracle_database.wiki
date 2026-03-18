# Concept of Stale Stats & Gather Statistics

- stale stats means optimizer has - status (yes/no) if yes that means optimizer has old statistics and based on that stats it may generate bad plans.
- if status no that means optimizer has updated statistics  and based on updated stats it will generates best plan.

## lets do some practicals to demonstrate stale_stats and use of gather statistics.

### create a user , create table and insert values in it as shown bellow-

<img width="757" height="173" alt="1" src="https://github.com/user-attachments/assets/c00808fe-cf25-49e5-9681-45886d81ad51" />

<img width="741" height="217" alt="2" src="https://github.com/user-attachments/assets/fa10da0e-b5d0-4831-9df1-b39ae0c96c53" />
<img width="769" height="223" alt="3" src="https://github.com/user-attachments/assets/3c1f9145-23fa-459a-9b42-6409c3d06cb6" />
<img width="750" height="218" alt="4" src="https://github.com/user-attachments/assets/3d0b99d9-545f-449a-9f3a-19c005e91845" />

- select * from employees;
### check the stale status of the table employees and owner ben

<img width="738" height="251" alt="5" src="https://github.com/user-attachments/assets/a82b4819-7efc-4ea2-8d5b-371a393fc378" />

- here stale status is no that means optimizer has updated statistics.

### now insert values in table employees and again check for stale status 

<img width="780" height="298" alt="6" src="https://github.com/user-attachments/assets/b86e2b78-6b6a-4587-88d2-0d5bd4f16f54" />

### again check the stale status of the table employees and owner ben

<img width="764" height="258" alt="7" src="https://github.com/user-attachments/assets/620e8d61-d662-4fc9-89de-811966b0fc21" />### 

- STALE_STATS Column: Indicates whether the statistics are stale (YES or NO). If statistics are stale, it usually means that the data in the table has changed significantly since the last time statistics were gathered.

- LAST_ANALYZED Column: Provides the date and time when the statistics were last collected.
### gather stats for table employees-

<img width="826" height="138" alt="8" src="https://github.com/user-attachments/assets/78c7cb67-97e1-4fea-b31a-3fe5b987e819" />

### again check the stale status of the table employees and owner ben


<img width="840" height="258" alt="9" src="https://github.com/user-attachments/assets/5f8934b5-eb1d-40c5-b1a7-aa2b555354f3" />

## conclusion - we find that after gathering statistics for table employees optimizer has updated stats and the stale status become NO .

# Concept of Gather stats-( theory)
### optimizer - function - to generate best execution plan
- Oracle optimizer cost model relies on statistics collected about the objects involved in a query. The query optimizer uses these statistics to choose the execution plan with the lowest cost, so up-to-date optimizer statistics is key to optimal SQL execution.
- Stale statistic about Few tables with data frequently changing can cause performance issues.

### TO generate best plan optimizer must khow-
- type of data
- data distribution
- approx no of rows
- null/distinct values
- clustering factors

### and to know all these details of the (table, index, schemas, etc) optimizer must gather statistics , here comes the concept of gather stats 
after gathering stats optimizer is able to -
- generate better plan
- boost query performance
- reduce cost 
- capture better cardinality.
### NOTE- the database automatically runs DBMS_STATS to collect optimizer statistics for all schema objects for which statistics are missing or stale.Oracle strongly recommends not to disable automatic statistics gathering

- Oracle statistics level parameter:

basic   => disable all statistics and advisories

typical => default (few stats not enabled)

all 

<img width="831" height="116" alt="10" src="https://github.com/user-attachments/assets/3aa1409f-6014-4f09-96d7-86a6903d8a7c" />


