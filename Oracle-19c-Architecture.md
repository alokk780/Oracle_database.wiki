# **DATABAE & INSTANCE**

 A oracle database consist of -

 -- A DATABASE and at least one INSTANCE.

## DATABASE type based on instance.
 1- single instance database.
 2- multiple instance database (RAC database)

INSTANCE -- consist of memory structure(SGA) and background process.


![SINGLE AND RAC](https://github.com/user-attachments/assets/389fe9a9-1966-46a0-9c30-cc01b7984ea5)
# ORACLE DATABASE ARCHITECTURE DIAGRAM

![oracle architecture1](https://github.com/user-attachments/assets/13bb733c-4660-42ae-861a-16820347e2d0)

## Explanation of each component.
### USER and APPLICATION
user means a human user and application is a software program that connects to Database to send SQL requests and retrieve results
example- SQL*Plus ,SQL Developer ,TOAD, web apps (ERP,banking) etc.
They do not access data files directly, they only communicate with only through the oracle instance.
### How user connects to Oracle-
![oracle_connect](https://github.com/user-attachments/assets/20d5e480-af23-4f30-a172-859123274129)
 
User runs a query requests to oracle listener . Listener creates or assign server process. Server process interacts with SGA and DATA files, Result s return to user.

## Types of user connection (server based).
  1- dedicated server connection.
  2- shared server connection.
### Dedicated server connection-
 1 user = 1 server process
  - faster for individual user
  - more memory use

![dedicated server](https://github.com/user-attachments/assets/6fb7241a-a0e8-48f1-ae4f-539ea155bc35)
### shared server connection-
 many user shares few server process

uses- -dispatcher (Dnnn)
      -shared server (Snnn)
      -saves memory
      -used in high user systems

![shared connection](https://github.com/user-attachments/assets/a3b849bd-b8f6-483b-bcdc-6cf45cfa6bc6)
# USER PROCESS/CLIENT PROCESS
A user process is client side process that runs on the user's machine and requests services from the oracle database server.
It only communicates , it do not process.
![dodont user process](https://github.com/user-attachments/assets/58aac532-cc6f-4553-be25-f3253976376b)

# Server process
A server process is a foreground process on the database server that execute SQL statements on behaf of the user process.
It run on database server.
## What server process do
  * Parses SQL(shared pool)
  * Checks privileges and syntax.
  * Read block from data files.
  * Modifies blocks in buffer cache.
  * Generates redo.

### note- Session is logical and Process is physical.
### What happen when user process dead 
    *PMON cleans dead sessions.
    * releases locks.
    * frees resources.
### What happen when server process dies 
    * User process is terminated.
    * user must reconnect.
### Dispatcher in shared server-
  A dispatcher is foreground process that receives requests from multiple user process and routes them to server process , then send the result back to user.

  Why need dispatcher?

  Many user connects simultaneously ,oracle can't allow every user to talk to shared serves.
  dispatcher acts as traffic controller.

  It run on oracle database server , process names Dnnn (D001,D002 ....)

  dispatcher never execute SQL.

   Dispatcher -- Network handling

   shared server-- SQL execution
 
What happen when Dispatcher fails?

User connection through that dispatcher are dropped , PMON may restart the dispatcher.
to check dispatcher we can use view -- V$dispatcher.

# Classification of different components of oracle database.



![DATBASE STRCUCTURE](https://github.com/user-attachments/assets/506a12d5-1e85-4569-b3d0-3d74a7eae381)
 
## SGA (SYSTEM GLOBAL AREA)

The SGA is a shared memory area that contains data and control information for the Oracle instance. All server and background processes share this memory.

### SGA Components:

•	Database Buffer Cache: Stores copies of data blocks read from datafiles. Uses LRU (Least Recently Used) algorithm. Sized by DB_CACHE_SIZE parameter. Reduces disk I/O by keeping frequently accessed data in memory.

•	Shared Pool: Contains Library Cache (SQL statements, execution plans, PL/SQL code) and Data Dictionary Cache (metadata). Sized by SHARED_POOL_SIZE. Critical for parsing and executing SQL

•	Redo Log Buffer: Circular buffer that stores redo entries (change vectors) before writing to redo log files. Sized by LOG_BUFFER parameter. LGWR writes when buffer is 1/3 full, every 3 seconds, or at commit.

•	Large Pool: Optional area for large memory allocations like RMAN backup/restore operations, I/O server processes, shared server sessions. Sized by LARGE_POOL_SIZE. Relieves pressure on shared pool.

•	Java Pool: Stores Java code and data within JVM. Sized by JAVA_POOL_SIZE. Required if using Java stored procedures.

•	Streams Pool: Used by Oracle Streams for data replication and event management. Sized by STREAMS_POOL_SIZE.

•	Fixed SGA: Contains general information about instance state, process and session information. Size is fixed and determined by Oracle.

## PGA (PROGRAM GLOBAL AREA)










