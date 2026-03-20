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



***



# SQL Tuning Advisory Report.
### There are two methods to generate sql tuning advisory report 
- 1 using script sqltrpt.sql 
- 2 manual 
###  using script sqltrpt.sql  report generation

- location of sqltrpt.sql
<img width="746" height="142" alt="1" src="https://github.com/user-attachments/assets/d45e6903-7120-4f0b-8502-a404b46a4df7" />

- running the sqltrpt.sql script


<img width="743" height="439" alt="2" src="https://github.com/user-attachments/assets/e0acd075-40e0-4d2c-a4d4-a0897454ed79" />

- output of the report

<img width="523" height="266" alt="3 1" src="https://github.com/user-attachments/assets/d2db6755-62fd-4280-98a6-65e0ee8ed869" />


<img width="743" height="439" alt="2" src="https://github.com/user-attachments/assets/29dc7b46-13d3-40dc-b73f-ecc3002bf3d7" />

<img width="737" height="448" alt="3" src="https://github.com/user-attachments/assets/02eacdd6-54e2-4cd3-9417-c709bc1029af" />


<img width="738" height="350" alt="4" src="https://github.com/user-attachments/assets/7aff4b44-f40c-46ff-9ea9-c11734cb3495" />

<img width="731" height="287" alt="5" src="https://github.com/user-attachments/assets/ec12d237-fc32-4dcd-be0d-8f25639872c8" />

<img width="700" height="411" alt="6" src="https://github.com/user-attachments/assets/774e806c-f231-4ab0-a808-263f64cfd1c3" />

<img width="831" height="467" alt="7" src="https://github.com/user-attachments/assets/87fac29e-8cfe-44d0-a912-97912da5308d" />

<img width="838" height="431" alt="8" src="https://github.com/user-attachments/assets/1027bb32-1d1e-4481-9021-af068a74c420" />



# Manual way to generate sql advisory report.

## lets understand using practicals
### create user , create table and insert some vaues in it as shown 

<img width="848" height="252" alt="m1" src="https://github.com/user-attachments/assets/e937a8de-04bf-4276-9d29-22543c9dcba3" />

<img width="904" height="216" alt="m2" src="https://github.com/user-attachments/assets/8468503e-b808-4523-9df0-731207c5e4f1" />

<img width="809" height="166" alt="m3" src="https://github.com/user-attachments/assets/bad47e81-50d9-4859-920d-ab3aa02a6bda" />
### now retrive some data from table
<img width="805" height="156" alt="m4" src="https://github.com/user-attachments/assets/29a1c79c-080e-4936-945e-4683d259f2b5" />

<img width="833" height="328" alt="m5" src="https://github.com/user-attachments/assets/2d4cf576-2f65-4f74-acc2-31f1bf9e21e6" />

### now check sql id of executed query from v$sql
<img width="805" height="166" alt="m6" src="https://github.com/user-attachments/assets/00c75475-72e7-404c-8a25-5e96bb22ed31" />

<img width="827" height="303" alt="m7" src="https://github.com/user-attachments/assets/22ab1e07-75ce-4470-b877-3e9f7f4bc8a5" />
### create tuning task for the sql is of sql query

<img width="863" height="231" alt="m8" src="https://github.com/user-attachments/assets/8b1d5c91-9c7f-4f9d-9297-aa7f067fe300" />
### now check status of the sql tuning task
<img width="830" height="238" alt="m9" src="https://github.com/user-attachments/assets/707be5d4-7f11-4d13-b227-9ea7547a12b7" />

- INITIAL means task has started and present in cache.
### execute the tuning task
<img width="850" height="128" alt="m10" src="https://github.com/user-attachments/assets/a29d1c76-381a-44d0-b5e5-a4b3027fc1b3" />
### now again check the status of tuning task
<img width="853" height="239" alt="m11" src="https://github.com/user-attachments/assets/eec9eb91-596b-4021-a117-7936e82f01e9" />
- now its completed means oracle has analyzed the sql and genrated recommendations.
### now report the tuning task to view 

<img width="844" height="344" alt="m12" src="https://github.com/user-attachments/assets/71be9749-4af1-4436-b0e6-088f7c2efff8" />

<img width="823" height="461" alt="m13" src="https://github.com/user-attachments/assets/e4ff3c62-4955-4cc1-b6b7-ad21783461b8" />
<img width="847" height="404" alt="m14" src="https://github.com/user-attachments/assets/10457b8d-a334-4d43-96b1-a878bf416258" />

- note we find 1 recommendation to gather the stats
### execute the recommendations 
<img width="831" height="123" alt="m15" src="https://github.com/user-attachments/assets/e82ba623-410b-4145-b60a-15a2a72e8341" />
- now if you report the tuning task you will get old recommendation based on old sql tuning task created
### now drop the sql tuning task
<img width="853" height="134" alt="m16" src="https://github.com/user-attachments/assets/e189903a-73c5-4e55-b9c9-cab373927770" />

### now again create sql tuning task for same sql id , check status and execute the tuning task

<img width="865" height="297" alt="m17" src="https://github.com/user-attachments/assets/1fbd5170-d170-4b99-adf7-9535f2452676" />

### report the sql tuning task 

<img width="837" height="449" alt="m18" src="https://github.com/user-attachments/assets/ea902be1-7b9c-4072-85f4-5fcf675e5672" />
### conclusion - our query has been optimized as there is no recommendations .


***


## other findings while tuning query is sql baseline and sql profile lets discuss on this
# sql baseline and sql profile -

## sql baseline

- A SQL Baseline is a mechanism that forces Oracle to use a known good execution plan for a SQL statement.

### what oracle will do-

  Store one or more accepted execution plans

  Always try to use those plans instead of choosing a new one

### some features of sql baseline-

- Prevents performance regression

- Stores plans in SQL Management Base (SMB)

- Can evolve (accept better plans over time)

- Works even if statistics change



## sql profile
 - A SQL Profile provides additional optimizer information (hints/statistics corrections) to help Oracle choose a better execution plan.
- it improves optimize decision
### some features of sql profile

- Created using SQL Tuning Advisor

- Adjusts cardinality estimates

- Does NOT force a specific plan

- Works dynamically 


### NOTE -SQL Baseline is for plan stability and SQL Profile for improving optimizer decisions.
