#       ORACLE
##  Automatic Storage Management
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

### ASM | DISKGROUPS | REDUNDANCY | REBALANCING

# ASM -

 Oracle Automatic Storage Management (ASM) is a volume manager and file system integrated into the Oracle Database kernel. Introduced in Oracle 10g, ASM provides a high-performance, easy-to-manage storage solution that eliminates the need for third-party volume managers and file systems.

### KEY POINT 
 - ASM is not   just a file system — it is a vertically integrated volume manager + file   system + intelligent storage optimizer designed specifically for Oracle   Database files.

### HISTORICAL BACKGROUND

<img width="1266" height="317" alt="asmhistory" src="https://github.com/user-attachments/assets/f0fc562e-1c75-423d-874b-8e3ae00a6d50" />

### Key Features:
- Disk Group management
- Automatic file distribution (striping)
- Redundancy (Mirroring)
- Online disk addition/removal
- Rebalancing

### Benefits:
- Simplified storage administration
- Improved performance
- High availability
- Managed via SQL and ASMCA

## ASM ARCHITECTURE

### Components:
- ASM Instance: Manages disk groups (separate from DB instance)
- Disk Groups: Logical container of disks
- ASM Files: Datafiles, Control files, Redo logs, Temp files, SPFILE, etc.


<img width="724" height="407" alt="asmarc1" src="https://github.com/user-attachments/assets/6f3f6da3-ce11-46c8-bdea-ca47cbb2391c" />

### 1-ASM Instance:(SGA + Background processes)

The ASM instance is a special Oracle instance with the following characteristics:

- Has its own SGA (System Global Area) — typically smaller than a DB SGA.

- Runs dedicated background processes (RBAL, GMON, MARK, ARBn)

- Does NOT mount or open a database — it manages disk groups.

- Identified by instance name starting with +ASM (e.g., +ASM1, +ASM2 in RAC)

- Uses its own parameter file (init+ASM.ora or spfile+ASM.ora)

- Started before database instances that depend on it.

 ** ASM Background Processes:

<img width="1289" height="294" alt="asmbagroundps" src="https://github.com/user-attachments/assets/1e46766f-d2b9-40de-9bb1-ca1e95da0c3c" />

### 2- ASM DISKGROUPS

- Logical container of disks
- A Disk Group is a collection of ASM disks that ASM manages as a single unit. It is the primary storage unit in ASM. All Oracle files are stored within disk groups, not individual disks.

 - DISK REDUNDENCY

ASM supports three levels of redundancy that control how many copies of data are maintained:

<img width="1230" height="198" alt="asmdisk redun" src="https://github.com/user-attachments/assets/18733730-f1ca-468c-9609-4038ea5f2b9d" />

- ALLOCATION UNITS(AU)

Allocation Unit (AU) is the fundamental unit of storage allocation within a disk group. It is the smallest unit ASM uses when assigning space to files.

- Default AU size: 1 MB (Oracle 10g/11g) or 4 MB (Oracle 12c+).
- Can be set at disk group creation: 1MB, 2MB, 4MB, 8MB, 16MB, 32MB, 64MB.
- Larger AU sizes improve sequential I/O (VLDB, OLAP, DataWarehouse).
- Smaller AU sizes suit OLTP workloads with random I/O.
- Cannot be changed after disk group creation.



### 3- ASM files

ASM implements its own file system layer. Oracle database files stored in ASM are identified by fully qualified ASM file names rather than OS paths.

<img width="1037" height="86" alt="asmfile qly" src="https://github.com/user-attachments/assets/be5f6432-2136-468c-a8cd-c4d073448f7f" />
 
- ASM FILE TYPES

- DATAFILE --- Tablespace data files (e.g., SYSTEM, SYSAUX, USER data)
- ONLINELOG --- Online redo log files (Groups/Members)
- ARCHIVELOG ---Archived redo logs stored in Fast Recovery Area
- CONTROLFILE --- Database control files
- BACKUPSET ---RMAN backup pieces and image copies
- TEMPFILE ---Temporary tablespace files
- PARAMETERFILE ---Server parameter files (SPFILE)
- DATAGUARDCONFIG ---Data Guard broker configuration file
- FLASHBACK ---Flashback log files



# FEATURES OF ASM

## DISK REDUNDANCY | DISK ADDITION | REBALANCING 

### DISK REDUNDANCY

Disk redundancy in Oracle ASM (Automatic Storage Management)
provides data protection against disk failures by automatically mirroring data across different failure groups. It ensures high availability and data integrity by maintaining multiple copies of data, allowing the database to continue operating even if storage devices fail.

- REDUNDANCY LEVELS

ASM supports three levels of redundancy that control how many copies of data are maintained:

1 - External Redundancy: No mirroring; data redundancy is managed by an external storage array. 

2 - High Redundancy (3-way Mirroring): Each extent is mirrored on three different disks, providing protection against two simultaneous disk failures.

3- Normal Redundancy (2-way Mirroring): Each extent is mirrored on two different disks, providing protection against a single disk failure.

### REBALANCING

When disks are added or removed, ASM automatically redistributes data to maintain even distribution across all available storage

 
<img width="697" height="301" alt="asmrebal" src="https://github.com/user-attachments/assets/11642725-c038-4b10-8d58-004a3e0561f3" />
 
 - REBALANCE POWER CONTROL

The ASM_POWER_LIMIT parameter controls rebalancing speed:

<img width="725" height="227" alt="asmrebalpower" src="https://github.com/user-attachments/assets/b47d4b67-3049-4b3f-a306-0f71561efea8" />

- Rebalancing occurs when:

   1- Disk added
   2- Disk dropped
   3- Disk failure
- Manual Rebalance:

 ALTER DISKGROUP DATA REBALANCE POWER 5;

- Key Benefits of rebalancing

   1- Online storage expansion without downtime

   2- Automatic load balancing after configuration changes

   3- Transparent to applications and users

   4- Controllable impact on system performance

Check Rebalance:

SELECT * FROM v$asm_operation;

### DISK ADDITION

- Adding Disks to a Disk Group is done with the “alter diskgroup” command.
- Oracle provides the alter diskgroup command to adding or removing physical disks within SQL*Plus:

### First we identify the ASM diskgroup where we want to add the disk:

<img width="768" height="166" alt="v$asm_diskgroup" src="https://github.com/user-attachments/assets/3a739903-6257-4623-bb66-8e5a41dace60" />

### Next, we identify the disks to see which disk should be added to the diskgroup:

<img width="1341" height="271" alt="v$asm_disk" src="https://github.com/user-attachments/assets/433fe9c2-8e43-4774-a3de-aba3fe794ce0" />

### Now, we can add the disk to the ASM diskgroup:
  
































