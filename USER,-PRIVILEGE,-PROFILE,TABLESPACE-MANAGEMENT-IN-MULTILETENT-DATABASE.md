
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


### Check tablespace usage






***















# 