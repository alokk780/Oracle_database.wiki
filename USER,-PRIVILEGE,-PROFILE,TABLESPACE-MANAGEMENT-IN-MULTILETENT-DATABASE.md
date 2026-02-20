
# CONNECTING TO CDB AND PDB
### Show current container
<img width="705" height="111" alt="CON_NAME" src="https://github.com/user-attachments/assets/1f7453c0-95fe-479c-a271-8feb8697d7c5" />

### SHOW PDBS

<img width="715" height="129" alt="SHOW_PDBS" src="https://github.com/user-attachments/assets/bb66ef90-32b8-4066-bfbf-045ca14d1cc3" />

### Switch to a PDB ( in my case its only one pdb asmdbpdb)

<img width="716" height="181" alt="login to pdb" src="https://github.com/user-attachments/assets/46dff1d0-2063-475d-babd-1b0f6c4788e7" />

### now we an se that we are login in pdb in mount state, we can alter the database to open mode ( ready to use database read-write)

<img width="718" height="182" alt="pdb open mode" src="https://github.com/user-attachments/assets/67d84cb9-dba5-406c-b7b9-bc0e28a85a4e" />

### Switch back to CDB root
<img width="717" height="190" alt="login cdb 2" src="https://github.com/user-attachments/assets/57d6cac9-c6c7-4baf-85bf-9e4420564b58" />

# TABLESPACE MANAGEMENT

- In a multitenant architecture, tablespace management spans both the Container Database (CDB) and its Pluggable Databases (PDBs). Each PDB has its own set of tablespaces, isolated from other PDBs.

### OVERVIEW
- CDB (Container Database): Root container (CDB$ROOT) + Seed (PDB$SEED) + PDBs
- PDB (Pluggable Database): Isolated, self-contained database within the CDB.
- Tablespaces in CDB$ROOT: SYSTEM, SYSAUX, UNDO, TEMP, USERS.
- Each PDB has its own: SYSTEM, SYSAUX, TEMP, and user-defined tablespaces.

### creating tablespace in pdb (OMF-oracle managed files):

<img width="1275" height="213" alt="cretablesps" src="https://github.com/user-attachments/assets/d5b0710c-8064-461e-a5ef-d2e80b7dbea4" />

 - adding datafile to sha01 tablespace

<img width="781" height="135" alt="tblspalter" src="https://github.com/user-attachments/assets/4e4cbd96-e137-4d4e-a994-2df01e20d613" />

- now  we can verify that two datafiles 1- sha01.276.1225651175 2- sha01.277.1225651967  in tablespace sha01 are present.

<img width="703" height="363" alt="tablesps view" src="https://github.com/user-attachments/assets/39c9c2e1-5820-4b5c-8b2e-98a0670ba90f" />

### Droping Tablespace sha01

<img width="769" height="111" alt="tablespsdrop" src="https://github.com/user-attachments/assets/64c72579-6fd4-49ae-a664-3c31500366b2" />


### Usefull tablespace views

<img width="998" height="323" alt="tableviews" src="https://github.com/user-attachments/assets/ef0ef4f5-c012-46f7-ad53-fedeebe5951e" />


### Check tablespace usage-

SET LINES 132 PAGES 100

COL con_name FORM A15 HEAD "Container|Name"

COL tablespace_name FORM A15

COL fsm FORM 999,999,999,999 HEAD "Free|Space Meg."

COL apm FORM 999,999,999,999 HEAD "Alloc|Space Meg."

COMPUTE SUM OF fsm apm ON REPORT

BREAK ON REPORT ON con_id ON con_name ON tablespace_name
WITH x AS (SELECT c1.con_id, cf1.tablespace_name, SUM(cf1.bytes)/1024/1024 fsm

FROM cdb_free_space cf1,v$containers c1 WHERE cf1.con_id = c1.con_id GROUP BY c1.con_id, cf1.tablespace_name),

y AS (SELECT c2.con_id, cd.tablespace_name, SUM(cd.bytes)/1024/1024 apm FROM cdb_data_files cd ,v$containers c2 WHERE cd.con_id = c2.con_id GROUP By 

c2.con_id ,cd.tablespace_name)

SELECT x.con_id, v.name con_name, x.tablespace_name, x.fsm, y.apm

FROM x, y, v$containers v

WHERE x.con_id = y.con_id

AND x.tablespace_name = y.tablespace_name

AND v.con_id = y.con_id

UNION

SELECT vc2.con_id, vc2.name, tf.tablespace_name, null, SUM(tf.bytes)/1024/1024

FROM v$containers vc2, cdb_temp_files tf

WHERE vc2.con_id = tf.con_id

GROUP BY vc2.con_id, vc2.name, tf.tablespace_name

ORDER BY 1, 2; 


<img width="747" height="382" alt="tablespace uses" src="https://github.com/user-attachments/assets/4997dd62-3853-48e9-9251-5b53c5c48322" />








***








# USER MANAGEMENT

In Oracle Multiletant Database user are categorized into common users ( existing across  the root and all PDBS) and local users ( restricted to a single PDB) Common users (prefixed with C##) are used for administration, while local users (e.g., HR) Key Differences and Characteristics:

   ###  Common Users:
       - Scope: Present in the root (CDB$ROOT) and all Pluggable Databases (PDBs).
       - Creation: Created in the root using CONTAINER=ALL.
       - Naming: Must start with a designated prefix (e.g., C##).
       - Purpose: Database administration, monitoring, and managing multiple PDBs.
   ###  Local Users:
        - Scope: Exists only within a specific PDB.
        - Creation: Created while connected to a specific PDB (CONTAINER=CURRENT).
        - Naming: No specific prefix requirements.
        - Purpose: Application-specific tasks within a single tenant

- COMMON_USER_PREFIX parameter in an Oracle Container Database (CDB) defines the prefix (default C## or c##) required for creating common user accounts. It ensures unique identification of administrative users across all Pluggable Databases (PDBs) and the root container, enforcing naming conventions for database-wide security.
<img width="724" height="136" alt="cdbuser" src="https://github.com/user-attachments/assets/8a6eae10-e992-40b8-880f-ce787f372566" />

### Creating user in CDB.
<img width="708" height="115" alt="cdbuser1" src="https://github.com/user-attachments/assets/81ba39e8-fc8f-45b3-9dfe-3bdee084aa5b" />

- verify useing view cdb_users for cdb users.(C##ben)
<img width="712" height="133" alt="cdb_user1" src="https://github.com/user-attachments/assets/987c6f4a-52f9-469d-b1a3-e2b86fa47690" />
<img width="745" height="141" alt="cdb_user2" src="https://github.com/user-attachments/assets/2872773c-7a70-4b95-b9dc-ef7a5467dd85" />

- login to pdb and verify that  user C##BEN is replicated to pdb or not . 
- using view dba_users bellow image shows that user is replicated to my pdb (asmdbpdb).
<img width="725" height="102" alt="dbs_users1" src="https://github.com/user-attachments/assets/91db701e-39ba-472b-afa1-6cdcbb9ac153" />
<img width="721" height="172" alt="dba_user2" src="https://github.com/user-attachments/assets/5b77fb84-ebeb-404c-8347-6bf7ae3810b3" />

 - creating user in pdb.
while creating user in pdb you will find that it is in only in same pdb where you have created user , it will not replicate to cdb.
you can veriy by login to cdb and use view cdb_users.
<img width="716" height="115" alt="pdb user create" src="https://github.com/user-attachments/assets/86711591-b098-4ded-9fed-b34bfbbee333" />

- creating user using CONTAINER=ALL option - this option hepls to replicate user or privilege to all the existing PDBS from CDB
<img width="745" height="111" alt="contain=all" src="https://github.com/user-attachments/assets/9fcb5f16-37b8-4f7c-8c21-bf8f75bab14b" />

### NOTE user creation in PDBS is similar to normal standalone oracle databases.



***


# Privilege and Role Management

- Oracle privileges control what users can do. There are two types of privilege

  1 - system privilege-allow users to perform specific actions
  2 - object privilege-allow access to specific database objects

### NOTE - granting privilege to user  in CBB  will not replicate in PDBS users . TO have same privilege for PDBS as user in CDB use CONTAINER=ALL option.

### granting system privilege to C##BEN from CDB.
 
<img width="735" height="193" alt="grant cre1" src="https://github.com/user-attachments/assets/af681a53-51e6-4547-b685-15c68b39e0fd" />

### now checking wheather it is common for both CDB & PDB

<img width="1045" height="153" alt="vie common" src="https://github.com/user-attachments/assets/8c961870-ff32-4374-98a1-5cd70da77fec" />
 - you can see is not common. it means it is for CDB user ony.

###  granting system privilege to user with container=all option  .
<img width="720" height="108" alt="con=all" src="https://github.com/user-attachments/assets/0a0a20fb-66e8-4479-a80a-1fc2c3924013" />

### now validating that it is common to cdb & pdb.
<img width="1000" height="199" alt="conn=all vri" src="https://github.com/user-attachments/assets/9ff0d65e-043a-426c-a656-01f50ae49a5b" />
- here we can see tha create session is for both cdb and PDB.

### revoking the privilege without container=all option. only non common  create session privilege will be revoked

<img width="992" height="225" alt="revoke priv" src="https://github.com/user-attachments/assets/06f924f3-5ae0-40aa-9d06-96464d75e739" />

### revoking privilege with container=all option, common create session privilege will be revoked.

<img width="994" height="187" alt="rev con=all" src="https://github.com/user-attachments/assets/9be62852-5dac-4b73-9cb5-cf2924a0cb3e" />


# ROLES

### Roles are named groups of privileges that simplify privilege management.
### create role in cdb.


<img width="319" height="122" alt="role cre cdb" src="https://github.com/user-attachments/assets/186ac903-0dae-4cf7-9338-497966e20400" />

### NOTE-CONTAINER=ALL only valid for common users/roles
<img width="664" height="190" alt="rollcomm1" src="https://github.com/user-attachments/assets/8202333f-29cb-453f-96b7-8e565f008674" />
<img width="689" height="156" alt="rollcomm2" src="https://github.com/user-attachments/assets/6eaf1ac4-d6fa-4766-95c6-52eff8b3d5b3" />
### grant privilege to role and assign role to user .

<img width="662" height="137" alt="grancre 11" src="https://github.com/user-attachments/assets/0b597e84-53f2-4716-8715-98aaef898c4e" />

<img width="430" height="138" alt="grancre12" src="https://github.com/user-attachments/assets/8092b507-d651-488d-9e39-ffc41b2d6e7c" />
### this role is not common 
<img width="945" height="148" alt="rolecommnot" src="https://github.com/user-attachments/assets/bbc0ee45-2a7a-49d6-89ba-2a98746d6827" />
### granting role to user with containeer=all option

<img width="447" height="113" alt="rollgran coll -all" src="https://github.com/user-attachments/assets/646a5685-5138-4de4-9fe0-b45079c15555" />

### checking weather it is common i.e role is granted to cdb and pdb both
<img width="964" height="192" alt="cdb+all" src="https://github.com/user-attachments/assets/3ce96427-a9b7-4cc1-868a-5f37c80f262f" />




***


# Lockdown Profile

- Lockdown Profiles (introduced in Oracle 12.2) restrict operations that local users and common users can perform within a PDB. They are defined in CDB$ROOT and applied to individual PDBs for fine-grained security hardening.

### What Lockdown Profile Do

- Restrict SQL features (e.g., ALTER SYSTEM, CREATE PLUGGABLE DATABASE)
- Disable specific database options (e.g., Java, XDB, Oracle Text)
- Control network access from within PDB (UTL_TCP, UTL_HTTP, UTL_SMTP, etc.)
- Restrict administrative commands (STARTUP, SHUTDOWN, ALTER DATABASE)
- Prevent certain privilege 

### Creating lockdown profile

- Must be connected to CDB$ROOT

<img width="449" height="126" alt="lodkdown1" src="https://github.com/user-attachments/assets/b6967236-4410-4855-a020-76d4f16d71ec" />

## Adding Restrictions to a Lockdown Profile

### giving restriction to profile
<img width="1053" height="135" alt="lockdown2" src="https://github.com/user-attachments/assets/df54665c-6a4b-48f1-a026-b0fbef19c744" />



### view to check lockdown profile

<img width="1292" height="185" alt="lockdown3" src="https://github.com/user-attachments/assets/b571f42c-b9e4-4212-b8cb-7605afc5faeb" />







